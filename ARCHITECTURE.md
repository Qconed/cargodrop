# ARCHITECTURE.md — CargoDrop

## What is CargoDrop?

CargoDrop is a decentralized, peer-to-peer file transfer tool for the local network, written in Rust. It is modeled on Apple AirDrop: nearby devices discover each other automatically, the user picks one from a list, and the file moves directly between the two machines — no server, no cloud, no account.

The project started as a student project ("an AirDrop for Rust") and has grown into a small but real system with:

- **Hybrid transport** — Bluetooth Low Energy (BLE) for discovery and advertising, plain TCP for the actual file bytes. The two media carry different payloads but cooperate as one protocol.
- **Authenticated encryption** — every peer has an ED25519 identity, the two sides run an X25519 ECDH handshake, derive an AES-256-GCM key with HKDF-SHA256, and encrypt at the block level with sequence-number nonces.
- **Decoupled UI** — the core logic is wired through two traits (`AppUseCases` and `InteractionHandler`) so the same kernel can serve today's CLI and tomorrow's GUI without forking the business code.

> **Note:** CargoDrop assumes both peers are on the same IP subnet (common WiFi/LAN). It does **not** implement Wi-Fi Direct / ad-hoc; that is a deliberate scoping decision explained in `README.md`.

---

## High-level shape

```mermaid
graph TD
    User([User]) --> CLI[cargodrop CLI]
    CLI --> CliMod[src/cli.rs]
    CliMod -->|call| UC[AppUseCases trait<br/>src/use_cases.rs]
    UC -.implemented by.- App[App struct<br/>src/main.rs]

    subgraph Kernel
        App --> Rendezvous[rendezvous/]
        App --> Network[network/]
        App --> Security[security/]
        App --> UserInfo[user_info/]
    end

    Rendezvous -->|BLE GATT| BlePeripheral[ble-peripheral-rust]
    Rendezvous -->|BLE scan| Btleplug[btleplug]
    Network -->|std::net| TcpSockets[TCP sockets]
    Security --> Crypto[ed25519-dalek / x25519-dalek / aes-gcm / hkdf]
    UserInfo -->|fs| Disk[~/.cargodrop/config.json]

    App -->|injects| Handler[InteractionHandler trait<br/>src/ui/interaction.rs]
    Handler -.implemented by.- CliHandler[CliHandler<br/>src/ui/cli_handler.rs]
```

The dependency arrows only go **toward the kernel**, never sideways from kernel to UI. That single rule is what makes the GUI swap possible.

---

## The two contracts

Everything else in the codebase is in service of these two traits.

### `AppUseCases` — the kernel's public API

Defined in `src/use_cases.rs`. Each method is a high-level capability the user can ask for: `send`, `receive`, `discover`, `advertise`, `interactive_send`, `get_ip`, `set_name`, …

`App` in `src/main.rs` is the *only* implementation today. `Cli` in `src/cli.rs` accepts a `&T: AppUseCases` and dispatches each `clap` subcommand to one method. When a GUI is added, it will receive the same `App` and call the same methods — no business logic duplicated.

### `InteractionHandler` — the kernel's voice

Defined in `src/ui/interaction.rs`. It exposes the operations the kernel needs a UI to perform: render a peer table, announce a new/lost peer, prompt the user to pick a peer, draw progress bars, report advertising state.

`CliHandler` in `src/ui/cli_handler.rs` implements it with terminal escape codes (in-place redraw, `\r` progress bars, ANSI colors). The BLE discovery service, the TCP sender, the TCP receiver, and the use cases all hold an `Arc<dyn InteractionHandler>` — they call into it instead of `println!`. That is why a future `GuiHandler` can be dropped in without touching the rendezvous or network code.

---

## Module walkthrough

| Module | Responsibility | Notes |
| --- | --- | --- |
| `src/main.rs` | Composition root. Builds the `App` (peer map, UI handler, persisted `UserInfo`), wires `AppUseCases`, runs the CLI. | Houses a process-global `SECURE_SESSION: Arc<Mutex<Option<SecureSession>>>` so all use cases can share one identity. |
| `src/cli.rs` | `clap` parser + dispatcher. Each `Commands` variant maps 1:1 to an `AppUseCases` method. | The `///` doc comments above each variant are the help text — keep them. |
| `src/use_cases.rs` | Defines `AppUseCases`. | 17 methods; adding a feature starts here. |
| `src/rendezvous/` | Discovery and advertising. | Dispatches via `RendezvousManager` between `BleRendezvous` (active) and `LanRendezvous` (stub). |
| ↳ `ble_rendezvous/advertise.rs` | Starts a BLE peripheral carrying a custom payload in the device-name field. | Layout: `[4B IPv4][2B port BE][1B username_len][N bytes username]`, total ≤ 32 bytes, base64url no-pad. |
| ↳ `ble_rendezvous/discover.rs` | Scans, decodes the payload, tracks heartbeats, fires peer-found / peer-lost events. | 5 s tick, 20 s heartbeat → lost. App service UUID `d59218d6-6b22-4a0b-9ba7-70e28148b488`. |
| `src/network/` | The "pipe". | Raw TCP, length-prefixed JSON handshake, 1 MB chunked byte streaming. |
| ↳ `tcp_client.rs` | Sender. `connect → TransferRequest → TransferResponse → stream file → progress via mpsc`. | Uses `std::thread` for the progress reporter, not tokio. |
| ↳ `tcp_server.rs` | Receiver. `accept → TransferRequest → prompt user (y/n) → write file → progress`. | Files land in `dirs::download_dir()` (fallback: `./received`). |
| ↳ `file_transfer.rs` | Shared framing, chunked I/O, byte/percent formatting. | The `CHUNK_SIZE` (1 MB) and progress helpers live here. |
| `src/security/` | The crypto box. | All public API re-exported through `security/mod.rs`. |
| ↳ `identity.rs` | `GestionnaireIdentite`: in-process ED25519 keypair, SHA-256 fingerprint, short 4-char ID. | `afficher_empreinte_locale()` prints the verification code. |
| ↳ `handshake.rs` | `InitiateurPoigneeDeMain`: X25519 ECDH + HKDF-SHA256 key derivation (info = `"cargodrop-aes256-gcm"`). | Returns the AES-256 key. |
| ↳ `encryption.rs` | `CipherManager` / `DecipherManager`: AES-256-GCM with 4-byte random prefix + 8-byte block counter as nonce. | `MAX_BLOC_SIZE` (65 544) is a deliberate DoS guard. |
| ↳ `mod.rs` | `SecureSession`: orchestrates identity, handshake, cipher/decipher. | The only thing the use-case layer touches. |
| `src/user_info/` | Persisted user config (username, port) + automatic local IP detection via UDP socket trick. | Stored at `~/.cargodrop/config.json`. |
| `src/ui/` | `InteractionHandler` trait + the terminal `CliHandler`. | Future `GuiHandler` will live here. |
| `src/examples/test.rs` | Standalone runnable security walkthrough. | Not wired into `Cargo.toml`; reference test only. |

---

## End-to-end flows

### Interactive send (`cargo run -- send --file X`)

1. `cli.rs` sees no `--ip`, calls `App::interactive_send`.
2. `App` clears the peer map, then calls `App::discover` for **20 s** under a `tokio::time::timeout`.
3. `App::discover` creates a `SecureSession`, then runs `RendezvousManager::discover_manage` → `BleRendezvous::discover`.
4. `BleDiscoveryService` opens a `btleplug` adapter, subscribes to events, scans filtered on the app service UUID.
5. For each advertisement, it decodes the base64 payload into a `Peer { ip, port, username }`, inserts it into the shared `PeerMap`, and calls `handler.handle_peer_event(NewPeer)` + `display_peers_list`.
6. After 20 s, control returns to `App::interactive_send`, which snapshots the `PeerMap` into `Vec<PeerInfo>` and asks the user to pick one via `handler.select_peer`.
7. With the chosen peer, `App::send` is invoked: it (re)uses `SECURE_SESSION`, runs `initier_handshake` → `activer_chiffrement`, builds a `PeerInfo`, and hands off to `TcpClient::send_file`.
8. `TcpClient` opens a TCP connection, exchanges `TransferRequest` / `TransferResponse`, then streams the file in 1 MB chunks. Each chunk fires a progress event through an `mpsc` channel consumed by a dedicated thread that calls `handler.update_progress`.
9. On EOF, the sender prints a transfer summary (elapsed time, MB/s).

### Receive (`cargo run -- receive`)

1. `cli.rs` calls `App::advertise_and_receive`, which:
   - Spawns `App::advertise` on a tokio task (this creates a separate `SecureSession` for the advertiser and starts a long-lived `BleRendezvous::advertise`).
   - Awaits `App::receive` on the main task.
2. `App::receive` ensures `SECURE_SESSION` is initialized, performs a one-shot `initier_handshake` + `activer_chiffrement`, then builds a `TcpServer` on the configured port and calls `start`.
3. `TcpServer` binds `0.0.0.0:<port>`, accepts connections in a loop, and spawns one `std::thread` per connection running `handle_connection`.
4. Each connection: read `TransferRequest`, prompt the user with `confirm_transfer` (y/N), reply with `TransferResponse`, then `FileTransfer::receive_file_bytes` writes to `dirs::download_dir()`.
5. Progress events go through an `mpsc` channel to a reporter thread, exactly like on the sender side.

> The encryption layer is **plumbed** through the use cases (the session is created, the handshake runs, the key is set) but the TCP byte stream is not yet wrapped by it. The cryptographic primitives are in place; the final integration into the wire format is the next milestone.

---

## Cross-cutting concerns

### Shared state

Two pieces of state cross module boundaries:

- **`PeerMap`** (`Arc<RwLock<HashMap<String, Peer>>>`) — the single source of truth for discovered peers. The BLE discovery service writes; the use cases read.
- **`SECURE_SESSION`** (`Arc<Mutex<Option<SecureSession>>>`) — a process-global identity shared between the use cases so the same ED25519 keypair is used for advertise, discover, send, and receive. The existing code releases the mutex across awaits — preserve that pattern when adding code around it.

### Concurrency model

- **tokio** owns the discovery/advertising path and the CLI process loop.
- **`std::thread`** owns the TCP transfer hot path and the progress reporter.
- The two worlds meet at the `mpsc` channels used to deliver progress events and at the `Arc<dyn InteractionHandler>` shared by both.

### Persistence

- User config: `~/.cargodrop/config.json` (JSON: `{username, port}`). Read at startup, rewritten on every `set-name` / `set-port`.
- Security keys: **not persisted**. Each `SecureSession::new` generates a fresh in-memory ED25519 keypair. This is a deliberate scope choice — see the open critique in `doc/architecture_report.md`.

---

## Known architectural debts

These are tracked in `doc/architecture_report.md` and worth repeating so they are visible at the root:

1. **`App` is a God object** — `main.rs` already holds state, formatting, orchestration, and security wiring. Move it to `src/app.rs` before adding more use cases.
2. **`Peer` vs `PeerInfo` duplication** — the rendezvous layer and the network layer have ~90 %-identical types with different IP representations (`[u8; 4]` vs `String`). Unify behind a single `Peer` type once the GUI introduces a third consumer.
3. **Magic numbers** — default port, 20 s discovery budget, 1 MB chunk size, 14-char username cap, 5 s/20 s heartbeat windows. Promote them to a `config.rs` once a second use case needs to override them.
4. **Encryption is plumbed but not wired into the TCP stream** — closing this loop is a security-sensitive change; treat the PR as design-review-required.
5. **No `cargo test` suite** — `src/examples/test.rs` is a runnable walkthrough but is not registered. Either wire it as an `[[example]]` or replace it with proper `#[cfg(test)]` modules in the security module (the natural starting point).

---

## Further reading

- `README.md` — user-facing overview, install, usage.
- `doc/RAPPORT_ARCHITECTURE.md` (French) — narrative architecture report using a "team roles" metaphor.
- `doc/architecture_report.md` (English) — the original architecture report with the architectural critique section this doc distills.
- `doc/testing_ble.md` — how to test the BLE rendezvous with a phone scanner.
