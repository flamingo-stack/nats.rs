
# Development Environment Setup

This guide walks through setting up a local development environment for `flamingo-stack/nats.rs`, the Flamingo-maintained fork of the Rust NATS client. It covers the Rust toolchain, a local NATS server, recommended editor configuration, and the environment variables relevant to building, testing, and debugging the crates in this workspace.

> For an architectural overview of how the crates fit together, see [`../../reference/architecture/overview.md`](../../reference/architecture/overview.md). For the ecosystem view (what this repository publishes and who consumes it), see [`../../reference/architecture/ecosystem.md`](../../reference/architecture/ecosystem.md).

## Repository Shape

The workspace root `Cargo.toml` declares two active members and excludes the legacy crate:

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

| Crate | Path | Role |
|---|---|---|
| `async_nats` | `async-nats/` | The actively developed, Tokio-based async client (publishes `async_nats` 0.53.1) |
| `nats_server` | `nats-server/` | Dev/test-only helper that spawns a real `nats-server` binary for integration tests and benches |
| `nats` | `nats/` | Deprecated legacy synchronous client (publishes `nats` 0.26.0), excluded from the default workspace build |
| `nats_test_server` | `nats/nats_test_server/` | Fault-injection test server used by the legacy `nats` crate's own test suite |

Because `nats` and `nats/nats_test_server` are excluded from the workspace, commands run with `--workspace` only touch `async-nats` and `nats-server`. To build or test the legacy crate you must point `cargo` at its manifest directly (see below).

According to the ecosystem graph, `async_nats` is consumed downstream by the OpenFrame OSS Frontend and OpenFrame OSS Library repositories (the latter pinned at exactly 0.53.1), which makes every public symbol in `async-nats/src/**` a cross-repository API surface — keep that in mind while developing locally.

## Required Development Tools

| Tool | Why you need it | Notes |
|---|---|---|
| Rust toolchain (`rustc`/`cargo`) | Builds and tests every crate | `async-nats/Cargo.toml` pins `rust-version = "1.89.0"`; install via `rustup` so you can match this minimum |
| `nats-server` binary | Integration tests and benches spawn a real server process | Required on `$PATH` for `cargo test` in `async-nats` and `nats` |
| Git | Clone and manage the repository | Standard |
| `cargo-hack` (optional) | Feature-powerset testing | Referenced in `async-nats/Cargo.toml` under `[package.metadata.cargo-hack]` |

### Installing Rust

Use `rustup` to install and manage the Rust toolchain so you can match the pinned `rust-version`:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup default stable
rustc --version
```

### Installing a Local NATS Server

Most of the integration test suites (`async-nats/tests/*.rs`, `nats/tests/*.rs`) and the `nats-server` helper crate need a real `nats-server` binary available at test time. Install one of:

```bash
# macOS
brew install nats-server
```

```bash
# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

Verify it resolves on your `$PATH`:

```bash
nats-server --version
```

### Cloning the Fork

Always clone this fork, not the upstream `nats-io/nats.rs` project referenced in the crates' `repository` metadata:

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
```

### Building the Workspace

```bash
cargo build --workspace
```

This builds `async-nats` and `nats-server`. To build the legacy `nats` crate (excluded from the workspace), build it by manifest path:

```bash
cargo build --manifest-path nats/Cargo.toml
```

## Environment Variables for Development

The crates here are libraries with no application-level `.env` file; the environment variables that matter during development are the ones that control the Rust toolchain, logging, and CI-equivalent lint strictness.

| Variable | Purpose | Example |
|---|---|---|
| `RUST_LOG` | Controls `tracing`/`log` verbosity when running tests or examples. `async-nats` uses `tracing`; `nats` uses `log` | `RUST_LOG=async_nats=debug` |
| `RUSTFLAGS` | CI enforces `-D warnings` globally — set this locally before pushing to catch warnings early | `RUSTFLAGS="-D warnings"` |
| `SSL_CERT_FILE` | The `async-nats` dev-dependency on `rustls-native-certs` 0.8.3 reads **only** this variable when set (it no longer falls back to the platform trust store); `async-nats/tests/root_certificates.rs` relies on this behavior | `SSL_CERT_FILE=/path/to/ca.pem` |

Export these in your shell profile or set them inline per command:

```bash
export RUST_LOG=async_nats=debug
export RUSTFLAGS="-D warnings"
```

Run a test with verbose protocol logging and captured output:

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

> `SSL_CERT_FILE` matters specifically for TLS-related tests in `async-nats/tests/root_certificates.rs` and `async-nats/tests/tls_tests.rs`. If it is unset, the `native-certs` feature falls back to the platform trust store instead, which can mask or alter TLS test behavior.

## Feature Flags Relevant to Local Development

`async-nats/Cargo.toml` exposes many feature flags. The default set is already broad:

```toml
default = ["server_2_10", "server_2_11", "server_2_12", "server_2_14", "service", "ring", "jetstream", "nkeys", "crypto", "object-store", "kv", "websockets", "nuid", "native-certs"]
```

When developing against a specific server capability, build or test with the matching `server_2_NN` feature explicitly, since the active code rules (`NATSRS-006`, `NATSRS-007-2`, `NATSRS-007-3`) require any server-version-dependent code in `async-nats/src/**/*.rs` to be gated behind the corresponding flag:

```bash
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10
```

Two flags worth knowing for local crypto/TLS work:

- `ring` (default) vs `aws-lc-rs`: selects the SHA-256 backend in `async-nats/src/crypto.rs`. These are mutually exclusive in intent — enabling both compiles both backends but only one is used by the FIPS build path.
- `chrono` vs the default `time` backend: enabling `chrono` anywhere in the dependency graph switches the `DateTime` type alias in `async-nats/src/datetime.rs` for the **whole** build, due to Cargo feature unification. Keep this in mind if a dependent crate in your workspace enables it transitively.

## Running Tests and Benches

```bash
# Full async-nats test suite (requires nats-server on $PATH)
cargo test --manifest-path async-nats/Cargo.toml

# Whole workspace
cargo build --workspace

# Criterion benches (async-nats/benches/main.rs wires up core_nats and jetstream groups)
cargo bench --manifest-path async-nats/Cargo.toml
```

The legacy `nats` crate has its own bench target and dev-dependencies (`criterion`, `historian`, `smol`, `quicli`, `structopt`) declared in `nats/Cargo.toml`; run its suite by manifest path since it is excluded from the workspace:

```bash
cargo test --manifest-path nats/Cargo.toml
```

More detail on running and structuring tests belongs in the testing guide (see [`../testing/README.md`](../testing/README.md)); this document only covers what is needed to get a working local environment.

## IDE Recommendations and Setup

Any editor with solid `rust-analyzer` support works well with this workspace. The repository has no editor-specific config files checked in, so the recommendations below are general Rust tooling good practice rather than repository-mandated settings.

### Recommended IDEs

| IDE | Notes |
|---|---|
| Visual Studio Code | Widely used for Rust; pair with the `rust-analyzer` extension |
| JetBrains RustRover / IntelliJ IDEA with the Rust plugin | Built-in Cargo integration, good for navigating a multi-crate workspace |
| Neovim / Vim with a language-server client | Works well with `rust-analyzer` for a lighter-weight setup |

Because the workspace mixes an active crate (`async-nats`), a test-helper crate (`nats-server`), and an excluded legacy crate (`nats`), make sure your IDE's Rust plugin is configured to load the workspace root `Cargo.toml` so cross-crate navigation (for example, `nats-server`'s dev-dependency on `async-nats`) resolves correctly. For the excluded `nats` crate, you may need to open `nats/Cargo.toml` as a separate project or add it as an extra linked project in your IDE's Rust settings, since standard workspace discovery will skip it.

### Editor Extensions and Plugins

| Extension | Purpose |
|---|---|
| `rust-analyzer` | Core language server: inline type hints, go-to-definition, inline errors, Cargo diagnostics |
| `crates` (VS Code) or built-in Cargo.toml support | Inline version/update hints when editing `Cargo.toml` dependency lists |
| `Even Better TOML` (VS Code) | Syntax highlighting and validation for the several `Cargo.toml` manifests in this repo |
| `CodeLLDB` (VS Code) or your IDE's native debugger | Source-level debugging of tests and examples |
| A Markdown linter/previewer | Useful when editing documentation under `docs/` |

Configure `rust-analyzer` to check the whole workspace (including `nats-server`'s dev-dependency on `async-nats`) and, if your editor supports per-project overrides, add an extra linked project for `nats/Cargo.toml` so the excluded legacy crate also gets diagnostics.

### Suggested Editor Settings

- Format on save using `cargo fmt` conventions (the repository is plain `rustfmt`-formatted Rust, 2021/2018 editions per crate).
- Enable clippy-on-save or run clippy manually before committing, since CI denies all clippy lints across benches, tests, examples, and all features:

```bash
cargo clippy --all-targets --all-features --workspace -- --deny clippy::all
```

- Treat compiler warnings as errors locally to match CI, which sets `RUSTFLAGS: "-D warnings"` globally:

```bash
RUSTFLAGS="-D warnings" cargo build --workspace
```

> Per the active code rule `NATSRS-008-3`, all code must compile without warnings and clippy must pass with `--deny clippy::all` across `--benches --tests --examples --all-features`. Do not suppress warnings with `#[allow(...)]` without a code comment explaining why.

## Code Style and Authoring Conventions to Know Before You Start

A few active repository rules shape how you should write code from the very first commit, so it is worth internalizing them during environment setup rather than discovering them in review:

- Every `.rs` file must begin with the standard NATS Authors Apache-2.0 copyright header (`NATSRS-008`).
- Public fallible APIs in `async-nats/src/**` must return `Result<T, Error<SomethingErrorKind>>` using the generic `Error<Kind>` wrapper in `async-nats/src/error.rs`, paired with a dedicated `*ErrorKind` enum (`NATSRS-001`, `NATSRS-001-2`).
- Errors wrapping an underlying cause must use `Error::with_source(kind, cause)`, not `Error::new(kind)` (`NATSRS-002`).
- `*ErrorKind` enums must implement `Display` with lowercase, punctuation-free, human-readable messages (`NATSRS-002-2`).
- `Option<T>` and default-valued fields in serializable structs need `#[serde(skip_serializing_if = ...)]` guards (`NATSRS-003`).
- `Duration` fields use the `serde_nanos` adapter; `time::OffsetDateTime` fields use `time::serde::rfc3339` (`NATSRS-004`, `NATSRS-005`, `NATSRS-005-2`).
- Every public method in `async-nats/src/**` should carry a doc comment with a runnable `# Examples` block (`NATSRS-008-2`), checked by the `check_docs` CI job.

These rules are enforced on `async-nats/src/**/*.rs` (and some on `nats/src/**/*.rs`); your IDE's clippy/rustfmt integration will not catch all of them automatically, so review them before opening a pull request. The fuller contribution workflow, including how to propose changes without GitHub Issues, is covered in [`../contributing/guidelines.md`](../contributing/guidelines.md).

## Where to Go Next

Once your toolchain, `nats-server` binary, and editor are set up, continue with [`./local-development.md`](./local-development.md) for day-to-day workflows (running examples, iterating on a single crate, debugging a failing integration test). For how the crates relate to each other and to the JWT-refresh behavior that distinguishes this fork from upstream, see [`../architecture/README.md`](../architecture/README.md) and [`../../reference/architecture/overview.md`](../../reference/architecture/overview.md).
