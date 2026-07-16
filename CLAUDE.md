# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

CargoDrop is a Rust CLI/peer-to-peer file-transfer tool modeled after Apple AirDrop. It uses **Bluetooth Low Energy (BLE)** for peer discovery and **TCP** for bulk file transfer, with **ED25519 + X25519 + AES-256-GCM** for identity, key agreement, and encryption. See `ARCHITECTURE.md` for the full architecture and `README.md` for the user-facing overview.

## Build & Run

Prerequisites: `libdbus-1-dev pkg-config` on Debian/Ubuntu; stable Rust via `rustup`.

```bash
cargo build --release           # build
cargo run -- info               # show local user/port/IP
cargo run -- receive            # start receiver (advertise + listen)
cargo run -- send --ip <IP> --port 8080 --file <PATH>   # direct send
cargo run -- send --file <PATH> # interactive send (BLE discovery, ~20 s scan)
cargo run -- setname <NAME>     # change display name (max 14 chars)
cargo run -- setport <PORT>     # change default TCP port
cargo run -- help               # list all subcommands
```

## Tests & Lints

There is no `cargo test` suite today. `src/examples/test.rs` is a runnable security smoke test (not wired into the workspace), runnable manually:

```bash
# examples/test.rs is not declared in Cargo.toml as a binary; treat it as a reference test
cargo build                     # primary verification: project must compile cleanly
cargo clippy                    # recommended lint pass
```

When adding tests: prefer a `#[cfg(test)]` module inside the relevant file (e.g. `security/handshake.rs`) and keep them pure to avoid BLE/DBus dependencies in CI.

## Architectural Boundaries (do not violate)

- **`src/use_cases.rs` defines the trait `AppUseCases`** — this is the single public surface of the "kernel". CLI and (future) GUI both call it via `App` in `main.rs`. New end-user capabilities = new method on this trait, then implement on `App` and wire a `clap` variant in `src/cli.rs`.
- **`src/ui/interaction.rs` defines `trait InteractionHandler`** — *every* user-facing message (peer events, advertising, progress, selection) must go through this trait. **Do not `println!` from `rendezvous/`, `network/`, or `security/`** — pass the data and let `CliHandler` (or a future `GuiHandler`) render it.
- **`src/rendezvous/`** dispatches between BLE and LAN via `RendezvousManager` and the `RendezvousTrait`. The current implementation is BLE-only (`RendezvousImpl::Bluetooth`); LAN is a stub.
- **`src/security/`** holds all crypto: `identity.rs` (ED25519 keys/fingerprint), `handshake.rs` (X25519 ECDH + HKDF-SHA256), `encryption.rs` (AES-256-GCM block cipher with sequence-number nonces and a DoS cap at `MAX_BLOC_SIZE`). It exposes a single `SecureSession` orchestrator in `security/mod.rs`.
- **`src/network/`** does framing only. `file_transfer.rs` provides length-prefixed JSON over TCP plus 1 MB chunked byte streaming. `tcp_client.rs` and `tcp_server.rs` use `std::thread` (not tokio tasks) for the transfer hot path; tokio is reserved for BLE / rendezvous / UI.
- **BLE advertisement layout** (see `src/rendezvous/ble_rendezvous/advertise.rs` and `discover.rs`): the device-name field carries `URL_SAFE_NO_PAD(base64( [4B IPv4][2B port BE][1B username_len][N bytes username] ))`, total ≤ `MAX_RAW_PAYLOAD_BYTES` (32). The discovery service is filtered on app service UUID `d59218d6-6b22-4a0b-9ba7-70e28148b488`. Lost-peer detection uses a 5 s tick with a 20 s heartbeat timeout.
- **Global `SECURE_SESSION`** is a `lazy_static` `Arc<Mutex<Option<SecureSession>>>` in `main.rs`. It is intentionally process-global so that `advertise`/`discover`/`send`/`receive` can share a single identity without threading state through every function. Acquire → use → drop the lock as fast as possible (the existing code already releases it across awaits; preserve that pattern).

## Key Conventions

- Edition `2024`, all errors propagated as `Result<_, Box<dyn Error>>` at the use-case boundary.
- `tokio::sync::RwLock` for shared in-memory state (e.g. `PeerMap`); `tokio::sync::Mutex` for `SECURE_SESSION`; never hold either across blocking I/O.
- Username is hard-truncated to **14 chars** in `user_info::truncate_username` (legacy BLE payload limit). The BLE layer enforces a separate per-payload budget of `MAX_RAW_PAYLOAD_BYTES - USERNAME_OFFSET` bytes.
- Progress UI uses `\r` carriage-return redraws in `CliHandler::update_progress`; do not introduce `println!` between progress ticks.
- The security module is **mostly French-named** (`chiffrer`, `dechiffrer`, `GestionnaireIdentite`, `InitiateurPoigneeDeMain`); keep new symbols in French to stay consistent with the existing public surface unless touching `pub use` re-exports in `security/mod.rs`.
- The CLI comments above each `Commands` variant in `src/cli.rs` are clap's help text — do not delete them.

## Things to Watch For

- The `interactive_send` flow in `main.rs` runs a 20 s discovery then loops on user selection. Any change to peer discovery cadence must not break this fixed-budget initial scan.
- `tcp_server::confirm_transfer` reads from stdin; running multiple receivers on one TTY is unsupported.
- `App` in `main.rs` is already flagged in `doc/architecture_report.md` as a "God object" growing too large — when adding more use cases, prefer extracting a `src/app.rs` module rather than further expanding `main.rs`.
- `Peer` (rendezvous layer, has `[u8; 4]` IP) and `PeerInfo` (network layer, has `String` IP) are intentionally separate today; converting between them is hand-rolled. Don't unify them as part of unrelated refactors — see the open critique in `doc/architecture_report.md`.
- The `received/` and `airdrop/` directories at the repo root are local artifacts (downloaded test files / a previous build target). They are not part of the source tree; they are gitignored or transient.
