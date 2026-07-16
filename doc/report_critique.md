J'ai assez d'éléments vérifiés pour livrer l'analyse. Le second agent (sécurité) tourne encore, mais j'ai confirmé moi-même les deux findings les plus critiques. Voici le diagnostic.

---

# Diagnostic de CargoDrop — problèmes d'architecture

Sur le papier, l'architecture est saine : un *kernel* (`AppUseCases`) + une *voix* (`InteractionHandler`), conçus pour CLI/GUI interchangeables. Dans le code, ces frontières sont systématiquement transgressées. Voici les taches, des plus graves aux plus cosmétiques.

## 🔴 Critique — la sécurité est une vitrine

**Le chiffrement n'est jamais branché sur le transfert.** `SecureSession.chiffrer/dechiffrer` n'est appelé que dans `src/examples/test.rs:58,73`. Le chemin réel :
- `tcp_client.rs:74` → `FileTransfer::send_file_bytes` écrit le **fichier en clair** sur le socket ;
- `tcp_server.rs:129` → `FileTransfer::receive_file_bytes` lit le **flux en clair**.

Tout le ballet `initier_handshake` → `activer_chiffrement` (`main.rs:94-99` et `130-138`) dérive une clé AES-256… qui n'est jamais utilisée. Le README/`ARCHITECTURE.md` annoncent du « AES-256-GCM end-to-end » qui n'existe pas sur le fil. C'est trompeur et dangereux.

**Bug latent dans le déchiffreur (si on le branchait).** `encryption.rs:79` — `DecipherManager::nouveau` fixe `random_prefix: [0u8; 4]` et ne reçoit jamais le préfixe aléatoire de l'expéditeur (`CipherManager` le tire au hasard, `encryption.rs:23`). Les nonces n'étant pas reconstruits à l'identique, **tout déchiffrement échouerait**. Le préfixe doit être transmis en clair (en-tête de session) avant le premier bloc.

**Bug d'identité : le pair broadcasté ≠ identité de session.** `main.rs:57-63` construit le fingerprint depuis `SECURE_SESSION`. Mais `advertise.rs:162` crée un `GestionnaireIdentite::nouveau()` **tout neuf** pour bâtir le `device_name` diffusé en BLE. Deux identités distinctes pour la même instance → le fingerprint annoncé ne correspond pas à la clé réellement utilisée pour le (futur) chiffrement. La couche BLE devrait recevoir l'identité, pas la recréer.

**`handshake.rs:101`** — `.expect("Erreur HKDF…")` : un `panic!` dans une couche crypto. Remonter une `Result` à la place.

## 🟠 Structure — le « God object » et le « God trait »

**`App` dans `main.rs`** (267 lignes) concentre 14 use cases : transport, glue crypto, persistance `UserInfo`, rendezvous, et 12 `println!` directs. CLAUDE.md lui-même le signale comme god object en croissance.

**`AppUseCases`** (`use_cases.rs`) mélange 3 familles orthogonales (violation ISP) : transfert (6 méthodes), identité (4), config port (3), info (1). Une GUI n'a que faire de `set_port_default`. À splitter en `FileTransferUseCases`, `IdentityUseCases`, `ConfigUseCases`.

**`interactive_send`** (`main.rs:162-197`) n'est pas un use case mais un orchestrateur (discovery 20 s + UI + boucle de retry) déguisé en méthode atomique.

## 🟠 La « voix » est trop étriquée → prolifération de `println!`

`InteractionHandler` (`interaction.rs`) n'a **aucune méthode de log/erreur** (`on_info`, `on_error`). Conséquence directe : tout le monde `println!` en direct, violant la règle n°1 documentée dans CLAUDE.md. Compté : **30+ `println!` dans `security/`** (les « 🔐 ÉTAPE X » de `security/mod.rs:22-126` et la boîte ASCII de `identity.rs:86-94`), ~15 dans `network/`, ~10 dans `rendezvous/`. C'est la racine de la dette : sans sink de log, la couche crypto « dessine » des boîtes ASCII.

**UI dans la couche réseau** : `tcp_server.rs:154-172` `confirm_transfer` lit `stdin` (prompt y/N). Le réseau ne devrait pas connaître le terminal → déplacer vers `handler.confirm_transfer(...)`.

**UI appelle le réseau** : `cli_handler.rs` importe `network::file_transfer::{FileTransfer, PeerInfo}` et utilise `FileTransfer::percentage/timestamp/human_bytes` (lignes 201-218). Inversion de dépendance : ces helpers de présentation n'ont rien à faire dans `network/`.

## 🟡 Duplication & couplage

- **Deux types « pair »** : `rendezvous::Peer` (`[u8;4]` IP) vs `network::PeerInfo` (`String` IP), 90% identiques, mapping manuel dans `main.rs:176-180` et `cli_handler.rs:101-103,117-119`.
- **Format IP** `format!("{}.{}.{}.{}", …)` copié 3× (→ `impl Display for Peer`).
- **Construction du display_name** (empreinte+identifiant_court) dupliquée à l'identique entre `main.rs:58-63` et `advertise.rs:131-134` (→ méthode `GestionnaireIdentite::display_name`).
- **Deux politiques de troncature username** : 14 chars (`user_info/mod.rs:92`) « héritée » vs ~25 chars (`advertise.rs`) — contradictoires.
- **Lock dance `SECURE_SESSION`** copié-collé entre `send` (`main.rs:86-99`) et `receive` (`main.rs:115-140`) avec deux styles différents.

## 🟡 Configuration éparpillée

Magic numbers dispersés : port défaut, timeout 20 s (`main.rs:171`), répertoire `received/`, `MAX_RAW_PAYLOAD_BYTES`, `MAX_BLOC_SIZE`. CLAUDE.md et le rapport existant recommandent un `src/config.rs` / `Settings` injecté dans `App`.

## ⚪ Mineur / hygiène

- Aucun `#[cfg(test)]` dans le code ; seul `examples/test.rs` (non câblé dans `Cargo.toml`). Zéro couverture.
- `impl Future<Output=...> + Send` répété 14× (`use_cases.rs`) — `async fn` en trait est stable (Rust 1.75, edition 2024).
- `cli_handler.rs` : `Mutex::lock().unwrap()` (lignes 57, 150) non gérés, largeurs de colonnes hardcodées (65-67), code ANSI en dur.
- `advertise.rs:179-181` : boucle infinie `sleep(3600)` pour « garder le process en vie » — anti-pattern, devrait retourner ou être `spawn`-ée.
- `lan_rendezvous` est un stub vide qui `println!` et retourne `Ok(())` — `#[allow(dead_code)]` trompeur.
- Marqueurs `//securite` parsemés dans `main.rs` (lignes 7-141) : trace de greffage tardif, à retirer après refactor.

---

# Plan de refactor priorisé

Je propose 5 phases, ordonnées par *valeur sécurité/architecture / effort*. Chaque phase est autonome et livrable.

### Phase 0 — Fondations : `InteractionHandler` + types partagés (fait débloquer tout le reste)
C'est le levier le plus rentable. Sans lui, la Phase 2 (silence des modules) est impossible.
1. Ajouter au trait `on_info(&str)`, `on_error(&str)`, `on_transfer_event(...)`, `confirm_transfer(&TransferRequest) -> bool`.
2. Créer `src/domain/peer.rs` : `Peer` canonique unique avec `impl Display` (IP string), supprimer la conversion manuelle. Migrer `PeerInfo` en alias ou wrapper.
3. Créer `src/config.rs` (`Settings` : port, timeout, dir, constantes) injecté dans `App`.
4. Déplacer `timestamp/human_bytes/percentage` de `network/file_transfer.rs` vers `ui/format.rs`.

### Phase 1 — Extraire le kernel hors de `main.rs`
1. Créer `src/app.rs` : déplacer `struct App` + `impl AppUseCases`. `main.rs` ne garde que `Cli::parse()` + `App::new()`.
2. Splitter `AppUseCases` en `FileTransferUseCases`, `IdentityUseCases`, `ConfigUseCases` (ISP).
3. Passer `async fn` en trait (supprimer les 14 `impl Future + Send`).
4. Déplacer `confirm_transfer` de `tcp_server.rs` vers le handler.

### Phase 2 — Silence des couches basse (appliquer la règle n°1)
1. Remplacer **tous** les `println!`/`eprintln!` de `security/`, `network/`, `rendezvous/` par des appels `handler.on_info/on_error`. Commencer par `security/mod.rs` (le plus bruyant) et `identity.rs` (boîte ASCII → rendu UI).
2. Sortir `UserInfo::display()` du modèle → handler.
3. Supprimer les `println!` de `App::advertise/send/receive/...` (`main.rs`).

### Phase 3 — Sécurité réelle (corriger le trompe-l'œil)
1. **Brancher le chiffrement** : `send_file_bytes`/`receive_file_bytes` doivent chiffrer/déchiffrer bloc par bloc via `SecureSession`, ou introduire un `EncryptedFileTransfer` qui enveloppe le framing.
2. **Corriger le nonce** : transmettre `random_prefix` du cipher au decipher dans l'en-tête de session.
3. **Unifier l'identité** : `advertise.rs` reçoit l'identité de `SECURE_SESSION` au lieu de `GestionnaireIdentite::nouveau()`. Ajouter un vrai handshake d'authentification mutuelle (vérification de signature + fingerprint) avant le transfert.
4. Remplacer `handshake.rs:101` `.expect` par `?`.
5. Timeouts + limites côté serveur sur `read_json_message` (le `payload_len` u32 n'est pas plafonné → allocation DoS potentielle, `file_transfer.rs:69`).

### Phase 4 — Robustesse & tests
1. Remplacer `unwrap()` dangereux (`discover.rs:52`, `cli_handler.rs:57,150`) par gestion explicite.
2. Ajouter des `#[cfg(test)]` : `encryption.rs` (round-trip, out-of-order, DoS), `file_transfer.rs` (framing), `handshake.rs`.
3. Rendre `advertise` non-bloquant (retour / spawn) au lieu de `sleep(3600)`.
4. Décider du sort de `lan_rendezvous` : implémenter ou supprimer (ne pas laisser le stub `#[allow(dead_code)]`).

---

**Recommandation de séquence** : 0 → 1 → 2 → 3 → 4. Les phases 0 et 1 sont du pur reformatage sans risque fonctionnel et débloquent tout le reste. La phase 3 est la plus délicate (touche au wire format — rétro-compatibilité à casser sciemment) et doit venir *après* la 2 pour bénéficier des handlers de log. Si tu veux un périmètre plus court, je peux détailler n'importe quelle phase en tâches atomiques, ou commencer par la Phase 0 dans un worktree.


----
----

Le second audit (sécurité/erreurs) vient de finir. Il confirme mes findings et en ajoute **quatre critiques** que je n'avais pas repérées — elles re-prioritisent la Phase 3.

## ➕ Ajouts critiques à la Phase 3 (sécurité)

**Path traversal sur le fichier reçu — CRITIQUE, exploitable à distance**
`tcp_server.rs:114` : `download_dir.join(&request.file_header.filename)`. Le `filename` vient du JSON envoyé par le pair, **sans aucune authentification ni sanitisation**. Un pair malveillant peut envoyer `../../.ssh/authorized_keys` et **écraser un fichier arbitraire** de l'utilisateur courant. À corriger en priorité absolue : `Path::file_name()` + refus de tout chemin contenant `/` ou `..`, ou canonicalisation puis vérification que le résultat reste dans `download_dir`.

**Allocation réseau non bornée — DoS mémoire trivial, CRITIQUE**
`file_transfer.rs:69-71` : `read_json_message` lit un `u32` BE depuis le réseau puis `vec![0; payload_len]` **sans plafond**. Un attaquant envoie `len = 0xFFFFFFFF` → alloue 4 GiB et bloque le thread. Ajouter une borne (ex. 1 MiB) avant l'alloc.

**Aucune vérification de signature — MITM complet, CRITIQUE**
`identity.rs:64` définit `verifier_signature` mais elle **n'est jamais appelée** dans le handshake. `deriver_secret_partage` (`handshake.rs:87-93`) calcule le secret DH à partir d'une clé publique éphémère reçue **sans vérifier** qu'elle appartient à l'identité annoncée. Résultat : authentification mutuelle inexistante, MITM trivial, l'attaquant connaît la clé AES. Le handshake actuel est décoratif.

**Identité non persistée**
`identity.rs:21-32` : `GestionnaireIdentite::nouveau()` régénère des clés ED25519 à **chaque appel**. L'empreinte change à chaque run → l'utilisateur ne peut jamais vérifier la continuité d'un pair. Couplé au bug d'identité dupliquée (`advertise.rs:162` recrée une autre identité), le modèle de sécurité est incohérent.

**TCP sans timeouts ni rate-limit (HAUT)**
Aucun `set_read_timeout`/`set_write_timeout` (`tcp_server.rs:33`, `tcp_client.rs:41`), pas de limite de connexions (`tcp_server.rs:41` accepte tout). Un pair ouvre une connexion et reste muet → thread monopolisé indéfiniment ; mille connexions → épuisement.

## Impact sur le plan

Ces findings confirment que **le module `security/` est aujourd'hui non fonctionnel** : la crypto est préparée mais ni connectée au transfert, ni authentifiée, et le récepteur est vulnérable au path traversal et au DoS mémoire. Ma priorisation tient — la Phase 3 monte clairement en urgence, avec deux correctifs *quick-win* à faire **avant** tout refactor architectural :

1. **Sanitisation du `filename`** (`tcp_server.rs:114`) — 3 lignes, corrige une écriture de fichier arbitraire.
2. **Plafond `payload_len`** (`file_transfer.rs:69`) — 1 ligne, corrige un DoS mémoire à distance.

Ces deux-là peuvent être patchés immédiatement, indépendamment du reste. Le branchement du chiffrement + vérification de signature + persistance d'identité restent dans la Phase 3 (après les Phases 0-2 qui nettoient le cloisonnement).

Veux-tu que je commence par ces deux correctifs de sécurité *quick-win* dans un worktree, ou que je détaille une phase complète en tâches atomiques ?

result: Audit livré — 4 problèmes critiques (chiffrement non branché, path traversal, DoS mémoire, absence de vérif de signature/MITM) + plan de refactor en 5 phases (0: InteractionHandler+types, 1: extraction kernel, 2: silence println, 3: sécurité réelle, 4: robustesse/tests), avec 2 quick-wins de sécurité isolables immédiatement.