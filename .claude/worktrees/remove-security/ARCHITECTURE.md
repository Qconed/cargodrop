# CargoDrop Architecture

A local-network file transfer tool (AirDrop-style) written in Rust. BLE for discovery, TCP for transfer, CLI today and GUI tomorrow.

## High-level Design

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────────────────┐
│   User      │────▶│  CLI/GUI     │────▶│  App (implements AppUseCases)│
└─────────────┘     └──────────────┘     └─────────────────────────────┘
                                                    │
          ┌─────────────────────────────────────────┼──────────────────┐
          │                                         │                  │
          ▼                                         ▼                  ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  ┌──────────────┐
│  rendezvous/     │  │  network/        │  │  user_info/  │  │  ui/         │
│  BLE advertise   │  │  TCP client      │  │  config      │  │  CliHandler  │
│  BLE discover    │  │  TCP server      │  │  IP detect   │  │  (traits)    │
└──────────────────┘  └──────────────────┘  └──────────────┘  └──────────────┘
```

Two traits define the boundaries:
- **`AppUseCases`** (`src/use_cases.rs`) — kernel API: `send`, `receive`, `discover`, `advertise`, etc.
- **`InteractionHandler`** (`src/ui/interaction.rs`) — UI contract: display peers, select peer, update progress.

The kernel never prints; the UI never knows about BLE or TCP.

## Module Responsibilities

| Module | Job | Key Types |
|--------|-----|-----------|
| `src/main.rs` | Composition root. Builds `App`, wires traits, runs the CLI. |
| `src/use_cases.rs` | `AppUseCases` trait definition. |
| `src/cli.rs` | `clap` parser. Maps subcommands to `AppUseCases` methods. |
| `src/rendezvous/` | Discovery & advertising. |
| ↳ `ble_rendezvous/advertise.rs` | BLE peripheral. Payload: `[4B IPv4][2B port][1B len][username]` ≤ 32 bytes, base64url. |
| ↳ `ble_rendezvous/discover.rs` | BLE central. Scans app UUID, decodes payload, heartbeat (5 s tick, 20 s timeout). |
| `src/network/` | The pipe. |
| ↳ `tcp_client.rs` | Sender. JSON handshake → 1 MB chunked stream. `std::thread` for progress. |
| ↳ `tcp_server.rs` | Receiver. Accepts, prompts user (y/N), writes to `dirs::download_dir()`. |
| ↳ `file_transfer.rs` | Framing (u32-length JSON), chunking, byte formatting. |
| `src/user_info/` | Persistent config (`~/.cargodrop/config.json`): username, port. Auto IP detection. |
| `src/ui/` | `InteractionHandler` trait + `CliHandler` (terminal implementation). |

## Flows

### Interactive Send (`cargo run -- send --file X`)
1. `App::interactive_send` clears peer map, runs `discover` for **20 s** (timeout).
2. `BleRendezvous` scans, decodes advertisements into `PeerMap`, fires `NewPeer` events.
3. After timeout, user selects from list via `handler.select_peer()`.
4. `App::send` connects TCP, exchanges `TransferRequest/Response`, streams file in 1 MB chunks with progress via `mpsc` + `handler.update_progress()`.

### Receive (`cargo run -- receive`)
1. Spawns `advertise` in background (BLE peripheral), then runs `receive`.
2. `TcpServer` binds, accepts, spawns thread per connection.
3. Connection: read request, `confirm_transfer()` (prompts y/N), write response, receive bytes to downloads folder.

## State & Concurrency

- **`PeerMap`** (`Arc<RwLock<HashMap<String, Peer>>>`) — shared between BLE discovery and use cases.
- **Concurrency model**: tokio for BLE/UI, `std::thread` for TCP hot path. They meet at `mpsc` progress channels and `Arc<dyn InteractionHandler>`.

## Notes

- **Security layer removed** (commit `071bca5`): The previous ED25519/X25519/AES-GCM implementation was never wired to the actual byte stream. Starting from a clean base to rebuild properly.
- **BLE payload limit**: 32 bytes raw; usernames truncated to fit.
- **No tests yet**: `cargo test` is empty; validation is via `cargo build` and manual runs.

## See Also

- `README.md` — user guide
- `CLAUDE.md` — conventions for Claude Code
- `doc/network_protocol_recap.md` — BLE payload layout details
