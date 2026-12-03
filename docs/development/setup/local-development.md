
# Local Development

This guide covers cloning this repository, building the workspace, running the crates locally against a real `nats-server`, iterating with a watch loop, and configuring a debugger — specifically for `flamingo-stack/nats.rs`, the Flamingo-maintained fork of the Rust NATS client.

This repository is a **library** workspace (cargo, Rust and bash), not a runnable service. "Running locally" here means running examples, tests and benches against a local NATS server, since the published crates (`async_nats`, `nats`, `nats-server`, `nats_test_server`) are consumed by other repositories — notably [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) and [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), both of which pin `async_nats` — rather than deployed on their own.

## Prerequisites

Before starting, make sure your machine satisfies the baseline toolchain and server requirements described in ../../getting-started/prerequisites.md. At minimum you need:

- A Rust toolchain matching the workspace's `rust-version` (`1.89.0`, pinned in `async-nats/Cargo.toml`).
- A `nats-server` binary on your `$PATH`. The test and bench helper crate (`nats-server/src/lib.rs`) shells out to the `nats-server` command directly — if it is missing, `cargo test` fails with a message pointing at the NATS installation docs.

Install `nats-server` locally:

```bash
# macOS
brew install nats-server

# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

Verify it resolves on your `$PATH`:

```bash
nats-server --version
```

For a first end-to-end walkthrough once the environment is ready, see ../../getting-started/quick-start.md and ../../getting-started/first-steps.md. Environment-variable-level configuration (such as `NATS_URL`) is covered in ./environment.md.

## Clone And Setup

Clone the fork directly — never the upstream `nats-io/nats.rs` repository:

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
```

### Workspace Layout

The root `Cargo.toml` defines a Cargo workspace with resolver `"2"`:

```toml
[workspace]
resolver = "2"
members = [
  "async-nats",
  "nats-server"
]
exclude = [
  "nats",
  "nats/nats_test_server"
]
```

In practice this means:

| Crate | Path | Role |
|---|---|---|
| `async_nats` | `async-nats/` | Primary, actively developed async client — the crate most downstream consumers pin |
| `nats-server` | `nats-server/` | Dev/test-only helper crate that spawns a real `nats-server` process for integration tests and benches (`run_basic_server`, `run_server`, `run_cluster`) |
| `nats` | `nats/` | Deprecated legacy synchronous client, excluded from the default workspace build |
| `nats_test_server` | `nats/nats_test_server/` | An intentionally buggy NATS server for fault-injection testing of the legacy `nats` crate |

Because `nats` and `nats/nats_test_server` are excluded from the workspace, a plain `cargo build` at the repository root only builds `async-nats` and `nats-server`. To build or test the legacy `nats` crate you must point `--manifest-path` at it explicitly (see below).

### Build The Workspace

```bash
cargo build --workspace
```

This compiles `async-nats` (with its default feature set — `server_2_10`, `server_2_11`, `server_2_12`, `server_2_14`, `service`, `ring`, `jetstream`, `nkeys`, `crypto`, `object-store`, `kv`, `websockets`, `nuid`, `native-certs`, as declared in `async-nats/Cargo.toml`) and `nats-server`.

To build the deprecated `nats` crate on its own:

```bash
cargo build --manifest-path nats/Cargo.toml
```

## Running Locally

Because this is a client library, "running" it locally means one of three things: running the examples against a real server, running the integration test suite, or running the Criterion benches. All three need `nats-server` on your `$PATH`.

### Start A Local NATS Server

For manual example runs, start a server in one terminal:

```bash
nats-server
```

By default this listens on `nats://localhost:4222`, which matches the fallback used throughout the examples, e.g. in `async-nats/examples/docs_learn_jetstream_subject_mapping_republish.rs`:

```rust
let nats_url = env::var("NATS_URL").unwrap_or_else(|_| "nats://localhost:4222".to_string());
let client = async_nats::connect(nats_url).await?;
```

Set `` `NATS_URL` `` to point at a different server/port if needed; full variable-level detail lives in ./environment.md.

### Run An Example

With a server running, execute any example under `async-nats/examples/` by name, for instance the getting-started publish/subscribe pair:

```bash
cargo run --manifest-path async-nats/Cargo.toml --example docs_getting_started_publish
cargo run --manifest-path async-nats/Cargo.toml --example docs_getting_started_subscribe
```

Other representative examples worth exploring while developing against the client: `pub.rs`, `sub.rs`, `multiple_subs.rs`, `json.rs`, `kv.rs`, `jetstream_pull.rs`, `jetstream_push.rs`, and the full `docs_learn_jetstream_*` set that backs the published JetStream guides (streams, consumers, KV, Object Store, subject mapping, worker pools).

The legacy `nats` crate ships its own examples, runnable via its manifest path, including a small CLI (`nats/examples/nats-box/main.rs`) that supports `pub`, `sub`, `request` and `reply` subcommands against any NATS server:

```bash
cargo run --manifest-path nats/Cargo.toml --example nats-box -- --server demo.nats.io pub greet.joe hello
```

### Run The Test Suite

Most integration tests under `async-nats/tests/` spawn their own ephemeral `nats-server` process per test via `nats_server::run_basic_server()` (defined in `nats-server/src/lib.rs`), so you do not need to start a server manually first — the helper launches one with a dynamic port and tears it down (and cleans up its JetStream store directory) when the test's `Server` handle drops.

Run the full `async-nats` suite:

```bash
cargo test --manifest-path async-nats/Cargo.toml
```

Run with a specific server-version feature enabled, matching one of the `server_2_NN` feature flags:

```bash
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10
```

Run with debug-level tracing printed to the test output:

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

A compatibility-focused subset (gated behind the `compatibility_tests` feature, exercised by `async-nats/tests/compatibility.rs`) is what the Docker-based CI path runs — see `async-nats/tests/configs/docker/Dockerfile`, which builds on `rust:1.82` and runs:

```bash
cargo test --features compatibility_tests --no-run
```

followed by the compatibility tests themselves against `NATS_URL=localhost:4222`. You can reproduce the same check locally with a server already running on port 4222 instead of building the Docker image.

To test the legacy `nats` crate:

```bash
cargo test --manifest-path nats/Cargo.toml
```

Some tests are deliberately slow (timing-sensitive checks like consumer heartbeats) and are gated behind the `slow_tests` feature; enable it only when you need that coverage:

```bash
cargo test --manifest-path async-nats/Cargo.toml --features slow_tests
```

### Run The Benches

Benchmarks live under `async-nats/benches/` (`main.rs`, `core_nats.rs`, `jetstream.rs`) and `nats/benches/nats_bench.rs`, built on Criterion:

```bash
cargo bench --manifest-path async-nats/Cargo.toml
```

`async-nats/benches/main.rs` wires both benchmark groups together with `criterion_main!(core_nats::core_nats, jetstream::jetstream)`, so this single command runs both the Core NATS and JetStream publish/subscribe/request throughput benches.

## Hot Reload / Watch Mode

This is a Rust crate workspace with no bundler or dev server, so there is no framework-level hot reload. The idiomatic equivalent is `cargo watch`, which reruns a cargo command whenever a source file changes. It is not vendored in this repository, so install it once via cargo:

```bash
cargo install cargo-watch
```

Then drive the feedback loop you care about. For continuous compile-checking while editing `async-nats`:

```bash
cargo watch -x "check --manifest-path async-nats/Cargo.toml"
```

For continuous re-running of the integration test suite on save:

```bash
cargo watch -x "test --manifest-path async-nats/Cargo.toml"
```

For continuous re-running of a single example while iterating on client behavior (make sure a `nats-server` is already running in another terminal, as described above):

```bash
cargo watch -x "run --manifest-path async-nats/Cargo.toml --example pub"
```

Because several integration tests spawn their own `nats-server` subprocess per test, a watch loop driving `cargo test` can spawn and tear down many short-lived server processes in quick succession; narrow the watched test target with cargo's standard test-name filter when iterating on one area, for example:

```bash
cargo watch -x "test --manifest-path async-nats/Cargo.toml basic_pub_sub"
```

## Debug Configuration

### Logging As The First Debug Tool

The client instruments itself with the `tracing` crate (a direct dependency of `async-nats`, see `async-nats/Cargo.toml`). The fastest way to see what the client and connector are doing — reconnect attempts, auth handshakes, dropped messages — is to raise the log level via the standard `RUST_LOG` environment variable, as already shown above:

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

Several tests already wire a `tracing-subscriber` (listed as a dev-dependency of `async-nats`) to print spans to the terminal; combining that with `--nocapture` on `cargo test` surfaces it in your terminal rather than being swallowed by the test harness.

For example binaries, set the same variable before `cargo run`:

```bash
RUST_LOG=async_nats=trace cargo run --manifest-path async-nats/Cargo.toml --example sub
```

### Debugging With Lldb / Gdb Or An IDE Debugger

Because this is a plain Cargo workspace (no custom build scripts or application bootstrapping), any standard Rust debugging workflow applies unmodified:

- **VS Code / `CodeLLDB`**: attach a launch configuration with `"cargo": { "args": ["test", "--no-run", "--manifest-path", "async-nats/Cargo.toml"] }` (or `"args": ["build", "--example", "<name>"]` for an example), then let the extension resolve the compiled test/example binary automatically.
- **CLion / RustRover**: the bundled Cargo integration discovers workspace members (`async-nats`, `nats-server`) directly from the root `Cargo.toml`; running or debugging an individual `#[tokio::test]` from the gutter works without extra configuration, as does debugging an `[[example]]` or `[[bench]]` target.
- **Command line (`rust-lldb` / `rust-gdb`)**: build the target without running it, then launch the debugger against the resulting binary, for example:

```bash
cargo test --manifest-path async-nats/Cargo.toml --no-run
rust-lldb target/debug/deps/client_tests-<hash>
```

Because integration tests under `async-nats/tests/` (for example `client_tests.rs`, `server_pool_tests.rs`, `discovered_servers.rs`) start real `nats-server` subprocesses and real TCP listeners, breakpoints inside a test should be set after the server-spawn lines (`nats_server::run_basic_server()`, or the hand-rolled `FakeServer`/`canary` helpers in `discovered_servers.rs`) complete, so the socket is already bound when you step through client connect logic.

### Debugging Reconnect And Auth Behavior

Several tests exist specifically to exercise reconnect, server-pool and discovered-server logic end-to-end: `async-nats/tests/server_pool_tests.rs`, `async-nats/tests/server_pool_parity_tests.rs`, and `async-nats/tests/discovered_servers.rs`. These are a good starting point when debugging connection-level issues, since they already construct an `event_callback` that reports `Event::Connected` / `Event::Disconnected` transitions — wiring the same callback into your own repro and logging it with `println!` or a `tracing` subscriber is usually faster than stepping through the full reconnect state machine by hand.

### Known Debug-Affecting Feature Flags

A few Cargo features change which code path actually runs, which matters when a bug only reproduces under one of them:

| Feature | Effect |
|---|---|
| `ring` (default) | SHA-256 via the `ring` crate (`async-nats/src/crypto.rs`) |
| `aws-lc-rs` | SHA-256 via AWS-LC (FIPS-compatible) backend instead |
| `chrono` | Switches the `DateTime` type alias from `time::OffsetDateTime` to `chrono::DateTime<Utc>` across the whole build |
| `websockets` | Enables the WebSocket transport via `tokio-websockets`; several `discovered_servers.rs` tests are `#[cfg(feature = "websockets")]`-gated |
| `server_2_10` / `server_2_11` / `server_2_12` / `server_2_14` | Gate APIs that require matching NATS Server versions |

When a test or example behaves differently than expected, check whether it depends on a non-default feature combination before assuming a regression; cross-reference the enabled set with `async-nats/Cargo.toml`.

## Where To Go Next

Once your local loop (build, run an example or test, watch, debug) feels solid, ../architecture/README.md explains how the pieces — `ConnectOptions`, `Connector`, `Connection`, `Client`, and the JetStream/KV/Object Store contexts layered on top — fit together, and ../../reference/architecture/overview.md and ../../reference/architecture/ecosystem.md describe how this crate's public surface is consumed by OpenFrame OSS Frontend and OpenFrame OSS Library. Review and contribution conventions are covered in ../contributing/guidelines.md, and the testing-specific rules (feature gating, server-version requirements) are detailed in ../testing/README.md.
