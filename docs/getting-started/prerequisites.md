#  Prerequisites

This page lists everything you need installed and configured before working with **NATS Rust Client** (`flamingo-stack/nats.rs`), the Flamingo-maintained fork of the Rust client libraries for the [NATS.io](https://nats.io) messaging system. The repository is a **library** (Rust workspace, a few helper bash scripts) — it publishes crates that other services consume, rather than running as a standalone server. Read this before `./introduction.md` examples or the `./quick-start.md` walkthrough, since both assume the tools below are already on your `$PATH`.

> **Scope:** this document covers what you need to build, test, and run the examples in this repository itself. If you are integrating `async_nats` into another service (for example OpenFrame OSS Library or OpenFrame OSS Frontend, both of which depend on `async_nats` per the ecosystem graph), consult that service's own prerequisites as well.

---

## 1. Required Software And Versions

| Tool | Minimum Version | Why It's Needed | Verify With |
|---|---|---|---|
| Rust toolchain (`rustc` / `cargo`) | `1.89.0` | `async-nats/Cargo.toml` pins `rust-version = "1.89.0"`; the workspace will not compile on an older toolchain | `rustc --version` |
| Cargo | Bundled with Rust | Builds all workspace members and runs tests/benches | `cargo --version` |
| `nats-server` binary | 2.10+ (2.11/2.12/2.14 features optionally used) | Integration tests, benches, and examples connect to a real NATS server; `async-nats/tests/` and `async-nats/benches/` spawn it via the `nats-server` helper crate | `nats-server --version` |
| Git | Any recent version | Cloning the repository and submitting pull requests | `git --version` |
| Docker (optional) | Any recent version | Running the compatibility test container described in `async-nats/tests/configs/docker/Dockerfile` | `docker --version` |

> **Note on editions:** the `nats` crate (legacy, deprecated synchronous client) targets Rust `2018` edition, while `async-nats` and `nats-server` target `2021`. A single up-to-date toolchain satisfies both; `nats` and `nats/nats_test_server` are excluded from the default workspace build (see `exclude` in the root `Cargo.toml`) and must be built explicitly if you need them.

### Workspace Layout Relevant to Setup

The root `Cargo.toml` defines the default workspace:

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

`cargo build --workspace` from the repository root therefore builds `async-nats` (the primary, actively developed crate) and `nats-server` (a test-helper crate that spawns a real `nats-server` process for integration tests, per `nats-server/src/lib.rs`). The legacy `nats` crate and its `nats_test_server` dev-dependency are excluded and are built only when you `cd nats` or pass `--manifest-path nats/Cargo.toml` explicitly.

---

## 2. System Requirements

| Resource | Requirement |
|---|---|
| Operating System | Linux, macOS, or Windows — the crate supports all three; `nats/Cargo.toml` has `cfg(unix)` and `cfg(windows)` target-specific dependencies (`libc` on Unix, `winapi` on Windows) |
| CPU / RAM | No unusual requirements beyond a normal Rust development machine; `cargo build` for the full workspace plus running `nats-server` locally is lightweight |
| Network | Outbound access to crates.io for dependency resolution, and local loopback access for `nats-server` during tests (default test URL `localhost:4222`, see `async-nats/tests/configs/docker/Dockerfile`) |
| Disk | Enough free space for the Cargo registry cache and target directory (`target/`) — typical Rust workspace sizes apply |

> On macOS, enabling the `native-certs` feature (on by default for `async-nats`) links against `Security.framework` for the platform root certificate store, which requires a macOS SDK if you are cross-compiling for macOS from another platform.

---

## 3. Account / Access Requirements

This repository does not require any cloud account, API key, or hosted service to build, test, or run its examples locally:

- **No GitHub Issues / Discussions.** This project does not use GitHub Issues or GitHub Discussions. All community discussion, questions, and support happen on the OpenMSP Slack community — join at [openmsp.ai](https://www.openmsp.ai/) or via the [Slack invite link](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA).
- **Contributions** are proposed as pull requests directly against [flamingo-stack/nats.rs](https://github.com/flamingo-stack/nats.rs/pulls) — no special write access is needed to open a PR from a fork.
- **NATS server access.** Examples such as `nats/examples/nats-box/main.rs` and `nats/examples/serde-json/main.rs` connect by default to the public `demo.nats.io` server, which requires no account. For local development and the full integration test suite, you run your own `nats-server` instance (see Verification Commands below) — no credentials are required unless you are specifically exercising authentication paths (NKey, JWT, or username/password), in which case you supply your own test credentials file (`.creds`) as described by `async-nats/src/auth_utils.rs`.
- **JWT auth-refresh callback.** This fork adds an `auth_url_callback` option on `ConnectOptions` (see `async-nats/src/options.rs`) that lets a connecting client fetch a fresh JWT from an external auth endpoint — typically the OpenFrame Auth API in Flamingo deployments — whenever the server reports an Authorization Violation. This is only relevant if you configure it yourself; it requires no account to build or test the crate itself.
- **crates.io access.** A normal, unauthenticated network connection to crates.io is needed for `cargo build` to resolve dependencies; no crates.io account is required unless you intend to publish a release.

---

## 4. Environment Variables

| Variable | Used By | Purpose |
|---|---|---|
| `NATS_URL` | `async-nats/tests/configs/docker/Dockerfile` | Points the compatibility test suite at a running NATS server, defaults to `localhost:4222` in the Docker test image |
| `RUST_LOG` | Any `tracing`/`env_logger`-based example or test | Controls log verbosity, for example `async_nats=debug` to see connection and reconnect activity |

> Outside of `NATS_URL` in the Docker-based compatibility tests, the workspace does not require any `.env` file or mandatory environment variable to build or run its own test suite — `nats-server` is normally launched as a child process by the test/bench harness rather than discovered through configuration.

If you are integrating `async_nats`'s `auth_url_callback` into your own application (as OpenFrame-based consumers do), you will define whatever environment variables your own auth-endpoint client needs — those are specific to your application, not to this repository.

---

## 5. Verification Commands

Run through this checklist from the repository root after cloning:

```bash
git clone https://github.com/flamingo-stack/nats.rs.git
cd nats.rs
```

### Check The Rust Toolchain

```bash
rustc --version
cargo --version
```

Confirm `rustc` reports `1.89.0` or newer (required by `async-nats/Cargo.toml`'s `rust-version` field).

### Check `nats-server` Is Installed

```bash
nats-server --version
```

If it is missing, install it:

```bash
# macOS
brew install nats-server
```

```bash
# Linux — adjust version/arch as needed
curl -L https://github.com/nats-io/nats-server/releases/download/v2.10.4/nats-server-v2.10.4-linux-amd64.tar.gz | tar xz
sudo mv nats-server-v2.10.4-linux-amd64/nats-server /usr/local/bin/
```

### Build The Workspace

```bash
cargo build --workspace
```

This should build the `async-nats` and `nats-server` crates with no errors — a clean build is the strongest signal your toolchain and dependencies are correctly set up.

### Run The Test Suite

```bash
cargo test --manifest-path async-nats/Cargo.toml
```

The `async-nats` integration tests (under `async-nats/tests/`, for example `client_tests.rs`, `jetstream_tests.rs`, `kv_tests.rs`) spawn their own `nats-server` processes via the `nats-server` helper crate, so having the binary on `$PATH` is required for this command to pass.

To exercise a specific server-version feature gate:

```bash
cargo test --manifest-path async-nats/Cargo.toml --features server_2_10
```

To see connection-level activity (including the JWT refresh path) while testing:

```bash
RUST_LOG=async_nats=debug cargo test --manifest-path async-nats/Cargo.toml -- --nocapture
```

### Optional: Docker-Based Compatibility Tests

If you have Docker installed, the compatibility test image described in `async-nats/tests/configs/docker/Dockerfile` builds the crate with `--features compatibility_tests` and runs it against a `nats-server` reachable at the `NATS_URL` it sets (`localhost:4222`).

```bash
docker --version
```

### Optional: Build The Legacy `nats` Crate

The legacy `nats` crate is excluded from the default workspace build. To verify it separately:

```bash
cargo build --manifest-path nats/Cargo.toml
```

---

## What's Next

Once every command above succeeds, continue to `./quick-start.md` to send your first publish/subscribe message, or `./first-steps.md` for a guided walkthrough. For a deeper look at how `ConnectOptions`, `Client`, and the JetStream/KV/Object Store contexts fit together, see `../reference/architecture/overview.md` and the dependency graph in `../reference/architecture/ecosystem.md`. Contributors should also review `../development/contributing/guidelines.md` and the local build instructions in `../development/setup/local-development.md` before opening a pull request.
