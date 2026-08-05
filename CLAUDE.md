# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Bitkey is Block's self-custody bitcoin wallet: a mobile app, a hardware device, and a server. This
is a monorepo of **independent projects**, each with its own build system, toolchain, and language.
There is no top-level build — always work from the relevant project directory.

| Directory   | What it is                                                    | Build system            |
|-------------|---------------------------------------------------------------|-------------------------|
| `app/`      | Kotlin Multiplatform app + Android/iOS/desktop shells         | Gradle (`just`)         |
| `core/`     | Rust crates shared between app and server                     | Cargo workspace         |
| `server/`   | f8e API server ("fromagerie") + WSM (Wallet Security Module)   | Cargo workspace (`just`)|
| `firmware/` | Bitkey hardware device firmware (C, ARM)                      | Meson (`invoke`/`inv`)  |
| `proto/`    | Shared protobufs                                              | `buf` (`just`)          |
| `terraform/`| Infrastructure as code                                        | Terragrunt (`just`)     |
| `automation/feedback-loop/` | Python CLI turning merged-PR review feedback into guidance proposals | Python |

The repo is published for auditing; `docs/`, `nodes/`, and `.github/workflows/` are **not** included
in the public tree, so `app/docs` is a broken symlink and references to `docs/docs/...` or
`docs.wallet.build` point at content that isn't here.

## Toolchain: Hermit

All toolchains are pinned via [Hermit](https://github.com/cashapp/hermit). There are several
independent Hermit environments — `bin/`, `app/bin/`, `app/ios/bin/`, `firmware/bin/`, `terraform/bin/`.
Either activate one or call the binaries by path:

```bash
. bin/activate-hermit          # root env: gradle, cargo, just, node, python, protoc, terraform, ...
cd firmware && source activate # firmware env: arm-none-eabi-*, meson, ninja (also writes .clangd)
```

Never install these tools globally — use the `bin/` shims. Rust is pinned to 1.91.1 by
`rust-toolchain.toml` in both `core/` and `server/`.

Git submodules (firmware third-party deps) must be initialized: `git submodule update --init --recursive`.
Snapshot PNGs, `bdk-ffi` prebuilt libs, and firmware update videos are stored in **Git LFS**.

## App (`app/`)

### Commands

Run from `app/`. `just` with no args lists all recipes.

```bash
just test-unit-all             # jvmTest + testDebugUnitTest + iosTest + SqlDelight migration checks
just test-unit-jvm             # fastest unit test loop
just test-integration-jvm      # integration tests (needs backend: just start-backend)
just detekt                    # static analysis (custom `bitkey` ruleset)
just ktlint-format             # format Kotlin
just android-app-install       # build + install debug Android app
just xcodegen                  # generate ios/Wallet.xcodeproj (required before opening Xcode)
just pr-ready                  # everything CI checks, in order
```

Gradle directly (module `:domain:account:impl` becomes Gradle project `:domain:account-impl`):

```bash
../bin/gradle :domain:account-impl:jvmTest --tests "build.wallet.account.AccountServiceImplTests"
../bin/gradle :domain:account-impl:jvmIntegrationTest --tests "*AccountRepositoryImplComponentTests"
```

**Prefer `bin/ai-gradle` over `bin/gradle`.** It writes full output to `app/.gradle-logs/` and prints
only a short summary, which keeps Gradle's very verbose output out of context. It requires Hermit
to be activated.

Backend for integration tests: `just start-backend` / `just stop-backend` (delegates to
`server/justfile`, pulls prebuilt images from ECR). `just test-integration-container` runs
everything in Docker instead, which is what CI does.

Snapshot tests: Paparazzi on Android (`just android-snapshots-record` / `-verify`),
swift-snapshot-testing on iOS (`just ios-snapshots-record` / `-verify`). Both are generated from
annotated presentation models by `app/gradle/snapshot-generator`.

### Architecture

Almost all logic lives in shared Kotlin Multiplatform code; `android/` and `ios/` are thin
rendering shells.

**Three layers, strictly ordered** (each documented in its own README):

- `libs/` — infrastructure, domain-agnostic (money, encryption, sqldelight, ktor-client, platform…).
  May depend only on other `libs/`.
- `domain/` — business logic (account, recovery, inheritance, mobile-pay, f8e-client…).
  May depend on `domain/` and `libs/`, never on UI.
- `ui/` — presentation logic, features, design system. May depend on everything below.

**Module type suffixes.** Each module splits into `public/` (interfaces, models), `impl/`
(implementations, not depended on directly except by the DI graph), `fake/` (fakes for tests of
*other* modules), and `testing/` (test utilities). Declared in `settings.gradle.kts` via the
`module(":domain:wallet:impl")` helper, referenced as `projects.domain.walletImpl`. Create new ones
with `scripts/create_module.sh` — it scaffolds the directories, build files, README, and updates
`settings.gradle.kts`.

**State machines.** Business and presentation logic are `StateMachine<PropsT, ModelT>`
implementations (`libs/state-machine`) whose `@Composable model(props)` uses **Compose Runtime**
(not Compose UI) to manage state and produce platform-agnostic model objects. State machines compose
by calling child state machines' `model()`. Android renders those models with Compose UI; iOS renders
them with SwiftUI. The root state machine is hosted by `MainActivity` (the app's only Activity) on
Android.

**Dependency injection.** kotlin-inject + Anvil, driven by a custom KSP processor
(`app/gradle/di-codegen`). Annotate implementations with `@BitkeyInject(AppScope::class)` — this
binds the class as a singleton to all of its supertypes in that scope. `ActivityScope` is a subscope
of `AppScope` that exists for the Android Activity lifecycle; **all UI state machine implementations
belong in `ActivityScope`**. The graph's entry point is `shared/app-component`. The `build.wallet.di`
Gradle plugin wires KSP into a module.

**Rust interop.** `app/rust/` crates (plus `core/` crates wrapped by `*-ffi`) are exposed through
UniFFI. Android/JVM go through the custom `KotlinMultiplatformRustPlugin`
(`build.wallet.kmp.rust`, see `app/gradle/build-logic/README.md`); iOS uses the gobley KMP flow.
Local Rust ABI builds can be narrowed with `-Pbuild.wallet.rust.androidTargets=arm64`.

**Server communication.** `domain/f8e-client` is the Ktor client for f8e. Endpoints are JSON;
definitions are in the server's Swagger UI.

**Persistence.** SqlDelight (`.sq`/`.sqm` files). Schema changes require
`just generate-db-schema` and pass `just verify-db-schema`.

### Conventions

Enforced by the custom detekt ruleset in `app/gradle/detekt-rules` (id `bitkey`):

- Use `com.github.michaelbull.result.Result` (`Ok`/`Err`), **never `kotlin.Result`** — it can't carry
  custom failure types and swallows `CancellationException`.
- DAOs must not import service packages; put orchestration in a service that uses the DAO.
- No focused Kotest tests (`f`-prefixed) committed.
- Feature flags must be registered in the feature flag list.
- `collectAsState` must be `remember`ed.

Tests use **Kotest** (`FunSpec`), named `*Tests.kt`, with Turbine for flows. Integration tests live
in `src/jvmIntegrationTest/`; `IsolatedTest`-tagged tests run single-threaded. When adding a
non-isolated JVM integration test, assign it to a shard in
`app/scripts/jvm-integration-test-shards/` — `run validate` fails CI otherwise.

Dependency locking is on. After changing dependencies run `just update-gradle-lockfile`; after
changing iOS SPM packages run `just update-ios-lockfile`.

## Server (`server/`)

Run from `server/`:

```bash
just build                     # cargo build --features partnerships
just sidecars                  # dynamodb-local, jaeger, mysql, bitcoind regtest + treasury wallet
just test                      # starts sidecars, then cargo nextest run --all-features
just test-some <filter>        # single test / filtered subset
just run-integration           # full local cluster (api + wsm-api + wsm-enclave) via goreman
just fmt                       # cargo fmt + clippy --fix
```

Integration tests need the cluster running (`just run-integration` in another terminal).
Jaeger traces at http://localhost:16686.

### Architecture

A Cargo workspace where each API domain is its own crate under `src/api/` (`account`, `recovery`,
`mobile_pay`, `notification`, `partnerships`, `privileged_action`, `transaction_verification`, …).
The `server` crate (`src/api/server/src/lib.rs`) composes all of their axum routers, middleware
(auth, OTel, metrics), and Swagger endpoints into the deployed binary. Crates follow a
`repository` (DynamoDB) → `service` → `routes` shape. Config comes from `Rocket.toml` profiles
selected by `ROCKET_PROFILE`.

**WSM** (`src/wsm/`) is a separate trust boundary: `wsm-api` runs on the host and `wsm-enclave` runs
inside an AWS Nitro Enclave, communicating over vsock. Key material never leaves the enclave.
`core/wsm-grant`, `core/wsm-integrity`, and `core/enclave-tools` support it.

**OpenAPI:** annotate handlers with `utoipa::path`, register them in the crate's `ApiDoc`, and for a
new crate implement `From<RouteState> for SwaggerEndpoint` and register it in
`src/api/server/src/lib.rs`.

Only one `opentelemetry` crate version may exist in `Cargo.lock` (`just cargo-lock-check`).

## Core (`core/`)

Cargo workspace of Rust crates shared by app, server, and firmware tooling: `crypto`,
`action-proof`, `device-attestation`, `picocert`, `wsm-grant`, `wsm-integrity`, `enclave-tools`.
Standard `cargo build` / `cargo test`. Changes here can break both `app/` and `server/`.

## Firmware (`firmware/`)

Meson build with an [invoke](https://www.pyinvoke.org/) wrapper. External parties cannot build the
full firmware (proprietary fingerprint-matching library is withheld), but tests and fuzzers build.

```bash
./bootstrap.sh                 # one-time: pip requirements, criterion
source activate                # hermit + generate .clangd
inv --list                     # all tasks
inv build --platform w1        # build a platform (w1, w3-core, w3-uxc — see config/platforms.yaml)
inv test                       # build + run unit tests (meson test)
inv test --target <name>       # single test target
inv snapshot.verify            # UI snapshot tests
inv clean build flash          # tasks chain
```

Device targets are named `<partitions>-<rev>-<image>-<slot>-<variant>`, e.g. `w1a-evt-app-a-dev`;
`inv build --target ...` infers the platform from the prefix.

App↔firmware communication uses two NFC application layers: **NDEF** (firmware update only) and
**WCA** — protobufs over APDUs, documented in `firmware/lib/wca`.

## Cross-cutting

- **Formatting:** `.clang-format` (firmware), `ktlint` + `app/.editorconfig` (Kotlin),
  `cargo fmt` (Rust), `taplo` for `Cargo.toml` (`.taplo.toml`, reorders keys/arrays),
  `swiftformat` (`just swiftformat`).
- **Protos:** `cd proto && just lint` (buf).
- **Versioning:** `./bumpver` drives version numbers across `app/android/app/build.gradle.kts`,
  `app/ios/project.yml`, and `bumpver.json`.
- **Known-flaky tests** are listed in `.known_test_flakes.yaml`.
- **Blox workstations** (Linux dev VMs): `just blox-setup`, `Brewfile.linux`, `.env.blox`,
  `just android-emulator` for a headless emulator.
