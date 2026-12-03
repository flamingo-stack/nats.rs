## Overview

This repository (`flamingo-stack/nats.rs`) is the Flamingo-maintained fork of the Rust client for NATS.io. It is a pure library workspace — there is no application server to boot — so "testing" here means the crate-level unit, integration, documentation and benchmark suites that run against a real `nats-server` process spawned per test. The workspace publishes four cargo artifacts (`async_nats` 0.53.1, `nats` 0.26.0, `nats_server` 0.1.0, `nats_test_server` 0.3.0), and because `async_nats` is pinned directly by [OpenFrame OSS Frontend](https://github.com/flamingo-stack/openframe-oss-frontend) and [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), any test you touch that exercises a public API (`Client`, `ConnectOptions`, `auth_url_callback`, JetStream contexts, `HeaderMap`, `Subject`, …) is effectively guarding a cross-repository contract, not just this crate.

> Coverage of the repository ecosystem graph is **partial**: one consumer repository is not currently visible to the graph, so an empty list of callers for a symbol never proves nobody downstream depends on it. Treat every public symbol as potentially load-bearing before changing its test coverage or its signature.

## Test Structure and Organization

The workspace root `Cargo.toml` defines two members, `async-nats` and `nats-server`, plus two excluded crates maintained separately, `nats` (the deprecated legacy sync client) and `nats/nats_test_server` (a fault-injecting test server used only by `nats`'s own suite).

```text
nats.rs/
├── async-nats/              # primary async crate (async_nats)
│   ├── src/                 # library source (client.rs, options.rs, jetstream/, ...)
│   ├── tests/                # integration tests, one binary per file
│   ├── benches/              # Criterion benchmarks (core_nats, jetstream)
│   └── examples/             # runnable usage examples, also compiled by CI
├── nats-server/              # test-helper crate (nats_server)
│   └── src/lib.rs             # run_basic_server / run_server / run_cluster
├── nats/                    # legacy sync crate (nats), excluded from the workspace
│   ├── src/
│   ├── tests/
│   └── nats_test_server/      # fault-injecting NATS test server (nats_test_server)
└── Cargo.toml                 # workspace manifest ([workspace] members)
```

### Where tests live

| Location | What it covers |
|---|---|
| `async-nats/tests/*.rs` | Integration tests for the primary crate — one file per concern, each compiled as its own test binary |
| `async-nats/src/**/*.rs` (inline `#[cfg(test)]`) | Unit tests colocated with implementation, e.g. the `datetime::` tests referenced by the `check_lint` CI job |
| `nats-server/src/lib.rs` | The `nats_server` crate itself: `run_basic_server`, `run_server`, `run_cluster` helpers every other test suite depends on |
| `nats/tests/*.rs` | Integration tests for the deprecated legacy `nats` crate |
| `async-nats/benches/*.rs`, `nats/benches/nats_bench.rs` | Criterion benchmarks, not run in the normal test pass |
| `async-nats/examples/*.rs`, `nats/examples/*.rs` | Example programs; compiled (not executed) by the `check_examples` CI job as a compile-time smoke test |

Representative integration test files in `async-nats/tests/`:

| File | Focus |
|---|---|
| `client_tests.rs` | Core pub/sub, request/reply, queue groups, unsubscribe semantics, force-reconnect |
| `jetstream_tests.rs` | Stream/consumer creation, publishing, replicas, direct-get |
| `jetstream_api_timeout_tests.rs` | Context vs. connection request-timeout precedence across every JetStream request path |
| `kv_tests.rs` | Key-Value bucket create/put/get/update/delete/purge/history |
| `object_store.rs` | Object Store put/get/link/watch semantics |
| `jwt_tests.rs` | `.creds`-based JWT auth and reconnect across multiple servers |
| `nkey_tests.rs` | NKey-based authentication |
| `tls_tests.rs`, `tls_options.rs`, `root_certificates.rs` | TLS handshake, certificate loading, platform root store behavior |
| `discovered_servers.rs`, `server_pool_tests.rs`, `server_pool_parity_tests.rs` | Cluster discovery (`connect_urls`), server pool bookkeeping, reconnect-to-server callback |
| `info_handling.rs` | INFO frame parsing before/after the first PONG, lame-duck-mode detection |
| `connection_failure_log.rs` | Tracing output on a failed WebSocket upgrade |
| `abandoned_request_tests.rs` | Heap growth of abandoned/timed-out requests, using a custom counting global allocator — this binary intentionally holds no other tests, because it measures process-wide heap bytes |
| `service_tests.rs` | NATS Service API (`$SRV`) |
| `compatibility.rs` | Cross-client-library compatibility suite, gated behind the `compatibility_tests` feature and an external `nats-server` |

Each `#[tokio::test]` function in these files is an independent test; most spin up their own ephemeral `nats-server` process via the `nats-server` crate (see Writing New Tests below) so tests can run in parallel without port collisions.

## Running Tests

All commands below assume `nats-server` (the Go binary, not the Rust test-helper crate of the same name) is installed and on `$PATH` — CI installs it with `go install github.com/nats-io/nats-server/v2@main`, as seen in `.github/workflows/test.yml`.

### Full suite (as CI runs it)

```bash
cd async-nats
cargo build --all-targets
cargo test --features slow_tests,websockets -- --nocapture
```

This mirrors the `test_matrix` job in `.github/workflows/test.yml`, which runs on `ubuntu-latest`, `macos-latest` and `windows-latest`.

### A single test file or test

```bash
# Run only client_tests.rs
cargo test --manifest-path async-nats/Cargo.toml --test client_tests

# Run one test function by name, with output
cargo test --manifest-path async-nats/Cargo.toml --test client_tests basic_pub_sub -- --nocapture
```

### With debug logging

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

### The `nats-server` crate's own tests

```bash
cd nats-server
cargo test --lib -- --test-threads=1 --nocapture
```

CI runs this single-threaded (`nats_server_tests` job) because these tests exercise process-spawning helpers shared by every other suite.

### TLS-specific matrix

The `tls_tests` CI job runs three TLS backends (`ring`, `aws-lc-rs`, `fips`) against a named set of binaries:

```bash
cd async-nats
cargo test --test tls_options --test tls_tests --test websocket_test --test discovered_servers \
  --test info_handling --test root_certificates \
  --no-default-features \
  --features jetstream,kv,object-store,service,nkeys,nuid,crypto,websockets,native-certs,ring,server_2_12 \
  -- --nocapture
```

Binaries are named explicitly rather than matched by a "tls" substring, so a new TLS test file must be added to this `--test` list by hand for the CI job to pick it up.

### Against a pinned server version

The `server_2_11_tests` job installs `nats-server v2.11.9` specifically (instead of `@main`) and runs:

```bash
cd async-nats
cargo test --no-default-features \
  --features jetstream,kv,object-store,service,nkeys,nuid,crypto,websockets,native-certs,ring,server_2_10,server_2_11
```

This guards that feature-gated code behind `server_2_10`/`server_2_11` still works against that exact server release.

### Slow and compatibility-only tests

Two feature flags exist specifically to keep the default `cargo test` fast:

- `slow_tests` — time-sensitive checks (consumer heartbeats, longer timeouts). Enabled explicitly in CI (`--features slow_tests,websockets`).
- `compatibility_tests` — the cross-client-library suite in `compatibility.rs`, which expects an externally running server at `NATS_URL` (defaults to `localhost:4222`) rather than spawning its own.

```bash
# Only when you need the slow, time-sensitive suite
cargo test --manifest-path async-nats/Cargo.toml --features slow_tests

# Compatibility suite against a server you started yourself
NATS_URL=localhost:4222 cargo test --manifest-path async-nats/Cargo.toml --features compatibility_tests
```

### Feature-flag combinations

`async-nats/Cargo.toml` defines a large feature matrix (`jetstream`, `kv`, `object-store`, `service`, `websockets`, `nkeys`, `crypto`, `native-certs`, `chrono`, `ring`/`aws-lc-rs`, `server_2_10`..`server_2_14`, `experimental`). The `check_features` CI job uses `cargo-hack` to check the whole powerset:

```bash
cargo install cargo-hack
bash .cargo-hack-check.sh
```

Run this before changing anything in the `[features]` table of `async-nats/Cargo.toml` — a new feature or a changed dependency gate can silently break a combination `cargo test` alone never builds.

### Datetime backend unit tests

`async-nats/src/datetime.rs` switches its `DateTime` type between `time::OffsetDateTime` (default) and `chrono::DateTime<Utc>` behind the `chrono` feature. Because feature unification means enabling `chrono` anywhere in the build graph selects it everywhere, its unit tests are run explicitly against that backend:

```bash
cargo test --manifest-path async-nats/Cargo.toml --lib "datetime::" --features chrono
```

### Benchmarks (not part of the test pass)

```bash
cd async-nats
cargo bench nats
```

`async-nats/benches/main.rs` wires both `core_nats` and `jetstream` Criterion groups together; the `benchmark` CI job (`.github/workflows/main.yml`) runs this on pushes to `main` and uploads the `target/criterion` report as an artifact. Benchmarks are not assertions — they do not gate CI pass/fail, only collect timing data.

### Lint and format checks that accompany testing

```bash
# Format check (nightly toolchain, rustfmt)
cargo fmt -- --check

# Clippy, all features
cd async-nats
cargo clippy --benches --tests --examples --all-features -- --deny clippy::all

# Clippy, default (time) backend
cargo clippy --benches --tests --examples -- --deny clippy::all

# Clippy, without native-certs
cargo clippy --benches --tests --examples --no-default-features \
  --features jetstream,kv,object-store,service,nkeys,nuid,crypto,websockets,ring,server_2_10,server_2_11,server_2_12,server_2_14 \
  -- --deny clippy::all
```

CI sets `RUSTFLAGS: "-D warnings"` globally (`.github/workflows/test.yml`), so any new compiler warning fails the build, not just clippy's own `--deny clippy::all` pass.

### License check

```bash
cargo deny check licenses
```

Run by the `check_licenses` job via `EmbarkStudios/cargo-deny-action`.

## Writing New Tests

### Spawn servers only through the `nats-server` crate

Every integration test that needs a live server must obtain one from the `nats-server` crate's helpers — never by hard-coding an address or managing a process by hand. This is an **enforced, error-severity** active rule (`NATSRS-010-3`) on every path matching `**/*test*.rs`, `**/tests/**/*.rs` and `nats-server/src/**/*.rs`:

```rust
// Spawn an ephemeral server on a dynamically assigned port
let server = nats_server::run_basic_server();
let client = async_nats::connect(server.client_url()).await.unwrap();

// Or with a specific config file (dynamic port allocation via -1 inside the config)
let server = nats_server::run_server("tests/configs/jetstream.conf");

// Or a small cluster
let cluster = nats_server::run_cluster("tests/configs/jetstream.conf");
```

The returned `Server`/`Cluster` handle implements `Drop`, killing the process and cleaning up any JetStream storage directories automatically — you never need (and must not add) manual cleanup code for this.

### Follow the existing file-per-concern layout

New integration tests should live in a new or existing file under `async-nats/tests/`, named for what they cover (the TLS job in `test.yml` names test binaries explicitly, e.g. `--test tls_tests --test discovered_servers`, rather than matching a glob). If you add a new file that must run as part of an existing CI job's targeted `--test` list (for example the `tls_tests` job), add it to that job's command in `.github/workflows/test.yml` as well, or it will silently not run there.

### Use `#[tokio::test]` and standard async patterns

Almost every test is `async fn` under `#[tokio::test]`. Keep assertions and `.await` points cancellation-safe; the `claude.yml` review workflow's focus areas explicitly call out "correct async/await patterns (missing `.await`, blocking in async context, proper cancellation safety)" as a review criterion for this repository.

### Regex values

Any `Regex` you add anywhere in the codebase — tests included — must be constructed once in a `static` via `once_cell::sync::Lazy` or `lazy_static!`, never built inline inside a function body on every call (`NATSRS-009`, warn severity).

### License header

Every new `.rs` file, test files included, must start with the standard Apache-2.0 NATS Authors header block (`NATSRS-008`, warn severity) — copy the header from an existing file such as `async-nats/tests/client_tests.rs` or `async-nats/tests/abandoned_request_tests.rs` rather than writing it from scratch.

### Gate server-version-dependent behavior

If a test exercises a feature that only exists on a given `nats-server` release (KV compression, per-key TTL, consumer pause, etc.), gate it behind the matching `server_2_NN` Cargo feature, matching the pattern already used throughout `async-nats/tests/jetstream_tests.rs` (`#[cfg(feature = "server_2_10")]`, `#[cfg(feature = "server_2_11")]`). This keeps the `server_2_11_tests` CI job (pinned to `nats-server v2.11.9`) and the default job (`@main`) each exercising only the behavior their server actually supports.

### Avoid new compiler warnings

`RUSTFLAGS=-D warnings` is enforced globally in CI (`NATSRS-008-3`, error severity). Do not suppress a warning with `#[allow(...)]` without a comment explaining why the suppression is justified — an unexplained `#[allow]` is itself something a reviewer will flag.

### Example of the shape to follow

A minimal new integration test, following the conventions above:

```rust
// Copyright 2026 The NATS Authors
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// ... (full Apache-2.0 header, see an existing tests/*.rs file)

#[tokio::test]
async fn publishes_and_receives_a_message() {
    let server = nats_server::run_basic_server();
    let client = async_nats::connect(server.client_url()).await.unwrap();

    let mut subscriber = client.subscribe("greet").await.unwrap();
    client.publish("greet", "hello".into()).await.unwrap();
    client.flush().await.unwrap();

    let message = subscriber.next().await.unwrap();
    assert_eq!(message.payload, bytes::Bytes::from("hello"));
}
```

### Allocator-sensitive tests are special-cased

`async-nats/tests/abandoned_request_tests.rs` installs a custom counting `#[global_allocator]` to measure heap growth of abandoned requests. Because tracing's callsite interest and the global allocator are process-wide state, this file intentionally holds no other, unrelated tests — follow that isolation pattern if you add another allocator- or process-global-sensitive test rather than adding cases to this file.

## Coverage Requirements

This repository does not define a numeric code-coverage percentage gate in the material available (no `grcov`/`tarpaulin`/`codecov` configuration is present in the workspace manifests or workflows shown). Instead, coverage is enforced structurally through the CI jobs in `.github/workflows/test.yml` and `.github/workflows/main.yml`, all of which must pass before a pull request can merge:

| Job | What it guards |
|---|---|
| `test_matrix` (3 OSes) | The full `async-nats` test suite with `slow_tests,websockets` features |
| `nats_server_tests` | The `nats-server` crate's own library tests |
| `tls_tests` (3 TLS backends) | TLS handshake and lockfile isolation (no stray `tokio-websockets`/`webpki-roots` when `websockets` is off, no stray platform root-store crates when `native-certs` is off) |
| `server_2_11_tests` | Feature-gated behavior against a pinned older `nats-server` release |
| `check_format` | `cargo fmt -- --check` |
| `check_lint` | `clippy --deny clippy::all` across three feature combinations, plus the `datetime::` chrono unit tests and a `chrono`-without-`jetstream`/`service` dead-code check |
| `check_features` | The full feature powerset via `cargo-hack` (`.cargo-hack-check.sh`) |
| `check_docs` | `cargo doc --no-deps --all-features` builds cleanly |
| `check_licenses` | `cargo deny check licenses` |
| `check_msrv` | `cargo check` on the minimum supported Rust version (`1.89.0`, per `rust-version` in `async-nats/Cargo.toml`) |
| `check_examples` | Every file under `async-nats/examples/` and `nats/examples/` compiles |

In addition, the automated review configured in `.github/workflows/flamingo-code-review.yml` applies the active repository rules on every pull request, including `NATSRS-010-3` (server-spawning helper usage) and `NATSRS-008-3` (no new warnings) listed above — a change that adds a test without following these patterns is flagged there even if `cargo test` itself passes.

Because this crate's public surface is consumed directly by OpenFrame OSS Frontend and OpenFrame OSS Library, the practical coverage expectation is behavioral rather than a line-percentage target: any new or changed public API (on `Client`, `ConnectOptions`, the `jetstream` module, `HeaderMap`, `Subject`, or the Service/KV/Object-Store contexts) should ship with an integration test in `async-nats/tests/` that exercises it against a real spawned `nats-server`, not only a unit test against mocked internals.

For repository setup needed to run any of the above locally (Rust toolchain, Go toolchain for `nats-server`, Deno for service tests), see `../setup/local-development.md` and `../setup/environment.md`. For the project's broader architecture this test suite exercises, see `../architecture/README.md` and `../../reference/architecture/overview.md`.
