# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Bitkey is a bitcoin self-custody product: a hardware device, mobile apps, and the
server that supports them. `README.md` covers what Bitkey is, the licensing, and
the security reporting policy; this file covers how to work in the code.

## A monorepo of independent projects

Each top-level directory is its own project with its own language, build system,
and pinned toolchain. There is **no repo-wide build/test/lint command** — always
work from inside the project directory.

| Directory   | What it is                                                                          | Task runner            |
| ----------- | ----------------------------------------------------------------------------------- | ---------------------- |
| `app/`      | Mobile apps: Kotlin Multiplatform shared code + Android (Compose) + iOS + Rust crates | Gradle, driven by `just` |
| `server/`   | `fromagerie` (the API server — called **f8e** in app code) and WSM (Wallet Security Module) | Cargo, driven by `just` |
| `core/`     | Rust libraries shared across server/app/firmware (crypto, device-attestation, wsm-grant, picocert) | Cargo                  |
| `firmware/` | Device firmware (C, FreeRTOS, Meson)                                                 | `invoke` (`inv`)       |
| `proto/`    | Shared protobufs                                                                     | `buf`, driven by `just` |
| `terraform/`| Infrastructure as code                                                               | Terragrunt, driven by `just` |

This checkout is a published subset of the internal repo. `README.md`'s table
lists `nodes/`, `app/docs` is a symlink to a `docs/` tree, and several READMEs
link to `docs/docs/...` or `docs.wallet.build` — none of that is present here.
Expect dangling doc links and don't chase them. `.github/workflows/` is
referenced from `.buildkite/pipeline.sh` but is also unpublished, so CI behavior
can only be inferred from `.buildkite/`, the `justfile`s, and
`.known_test_flakes.yaml`.

## Toolchain: activate Hermit first, then use `just`

Every pinned tool (JDK, Gradle, cargo, node, protoc, ktlint, maestro, buf, aws,
gh, …) is provided by [Hermit](https://cashapp.github.io/hermit/) from `bin/`,
not by the system. Nothing builds correctly without activating it:

```bash
source bin/activate-hermit          # root env — covers app/, server/, core/, proto/
source firmware/activate            # firmware has its own env (plus pyenv bootstrap)
source terraform/bin/activate-hermit
```

`app/bin` is a symlink to the root `bin/`. Once activated, `just` is the entry
point in every project that has a `justfile` — run `just` with no arguments to
list recipes for that directory. Recipes cross-call each other (`app`'s
`start-backend` delegates to `server`'s), so prefer a recipe over reconstructing
its command by hand.

Firmware and some app builds need submodules: `git submodule update --init --recursive`.

### Use `bin/ai-gradle` instead of `gradle` directly

`bin/ai-gradle` is a wrapper that exists specifically for agents: it runs Gradle
with `--console=plain`, writes the full log to `app/.gradle-logs/`, and prints
only a success line or the last ~40 lines of failure to stdout. Gradle output in
this repo is enormous; use the wrapper and read the log file when you need more.

## Common commands

```bash
# app/ — see `just` for the full list
just test-unit-jvm                 # fastest unit loop (JVM target)
just test-unit-all                 # jvmTest + testDebugUnitTest + iosTest + SqlDelight schema checks
just test-integration-jvm          # needs a running backend: just start-backend
just detekt / just ktlint-format   # Kotlin static analysis / formatting
just android-app-install           # build + install debug Android app
just xcodegen                      # regenerate ios/Wallet.xcodeproj (required after project.yml or KMP API changes)
just pr-ready                      # the full pre-merge gate (slow; runs everything below)

# server/
just run-integration               # whole local cluster (api + wsm + sidecars) via goreman
just sidecars                      # dynamodb-local, mysql, jaeger, bitcoind regtest, treasury setup
just test                          # cargo nextest, starts sidecars first
just test-some <filter>            # single test / module
just fmt                           # cargo fmt + clippy --fix

# firmware/
inv --list                         # all tasks
inv test                           # unit tests
inv snapshot.verify                # UI snapshot tests

# proto/
just lint                          # buf lint
```

Single Gradle test: `bin/ai-gradle :domain:account:impl:jvmTest --tests '*AccountServiceImplTests*'`.

`just pr-ready` (in `app/`) is the authoritative definition of "green": detekt,
both lockfile verifications, all unit tests, Android + iOS snapshot verification,
and integration tests against a started backend. It requires Docker running and
Xcode closed.

## `app/` architecture — the part that needs explaining

### Layering

```
libs/      infrastructure, domain-agnostic (encryption, sqldelight, ktor-client, platform, stdlib)
domain/    business logic (account, wallet, recovery, mobile-pay, f8e-client, inheritance, …)
ui/        presentation, design system, feature UI
android/   Android app shell + Compose UI
ios/       iOS app shell (mostly UIKit, some SwiftUI)
shared/    app-component (the DI graph root), xc-framework (iOS umbrella framework), integration-testing
rust/      Rust crates + FFI wrappers consumed by the KMP code
```

`libs/` must not depend on `domain/` or `ui/`; `domain/` must not depend on `ui/`.
Each layer's `README.md` states its rule.

### Module triads: `public` / `impl` / `fake` / `testing`

A feature is a directory containing several Gradle modules, e.g.
`domain/account/{public,impl,fake}`. `public` holds interfaces and data types;
`impl` holds implementations; `fake`/`testing` hold test doubles.
`gradle/build-logic/.../structure/ModuleStructure.kt` enforces and automates
this: `impl`, `fake`, and `testing` automatically get an `api` dependency on
their sibling `public`, and consumers should depend on `public` — depending on
another feature's `impl` is the smell this structure exists to prevent.

Dependencies are declared with type-safe project accessors derived from the
directory path: `projects.domain.bitkeyPrimitivesPublic`,
`projects.libs.stdlibPublic`. `settings.gradle.kts` pins `rootProject.name` so
those accessors stay stable.

### Dependency injection

kotlin-inject + anvil, with a repo-specific shorthand: annotate an implementation
with `@BitkeyInject(AppScope::class)` (see `libs/di-scopes`) and it is bound as a
singleton for every supertype it implements. Scopes are `AppScope` and
`ActivityScope`. `shared/app-component` is the graph root. Codegen lives in
`gradle/di-codegen` (KSP), so adding a binding means a KSP run, not manual wiring.

### State machines produce platform-agnostic models

Business logic is written as `StateMachine<Props, Model>` implementations
(`libs/state-machine`) whose `model()` is a `@Composable` using **Compose runtime**
(not Compose UI) for state and effects. The output is a plain data model. Android
renders that model tree with Compose UI; iOS consumes the same models via
`modelFlow` and renders them natively. A state machine is composable — parents
parameterize children through `Props`. Keep platform types out of models; that is
what lets one implementation serve both apps.

### Rust in the app

`app/rust` holds crates (`wca`, `frost`, `core-ffi`, `firmware-ffi`, `bdk-ffi`, …),
some shared with the server. Two binding pipelines exist: Android/JVM go through
the custom `KotlinMultiplatformRustPlugin` (UniFFI; see
`gradle/build-logic/README.md` for its task naming and the
`-Pbuild.wallet.rust.androidTargets=arm64` escape hatch to avoid building every
ABI locally), while iOS uses the gobley KMP flow instead.

### Databases

SqlDelight, with `.sq`/`.sqm` files. Schema and migrations are verified, not just
compiled: `just verify-db-schema` (`verifySqlDelightMigration` +
`…ForeignKeyCheck`) runs as part of `test-unit-all`, so any schema edit needs a
migration that passes it.

### Testing conventions

Kotest `FunSpec` throughout, `shouldBe`-style matchers, Turbine for flow
assertions. Tiers matter:

- `commonTest` → `jvmTest` / `testDebugUnitTest` / `iosTest` — pure unit tests.
- `jvmIntegrationTest` — real component graph via `AppTester.launchNewApp()`,
  needs the backend running. Tests tagged `IsolatedTest` must run single-threaded
  and have their own recipes (`test-integration-jvm-isolated`).
- Snapshot tests: Paparazzi on Android (`recordPaparazziDebug` /
  `verifyPaparazziDebug`), swift-snapshot-testing on iOS. PNGs are stored in Git
  LFS. **Never commit locally recorded iOS snapshots** — the recipes say so
  because local renders differ from CI's simulator.
- `maestro-test/` holds end-to-end flows (`just maestro ios|android`).
- `.known_test_flakes.yaml` is the allowlist of known-flaky tests; add here
  rather than disabling a test outright.

### Locked dependencies

Both Gradle and SwiftPM dependencies are locked and verified in CI. Changing a
dependency requires regenerating the lockfile: `just update-gradle-lockfile` or
`just update-ios-lockfile` (and `just verify-…` to check). `ios/Package.lock` is
copied into the generated Xcode project by `just xcodegen` — edit the lock, not
the copy.

## `server/`

Rust workspace under `server/src`, split into `api` (fromagerie: axum handlers,
one crate per bounded context — `account`, `recovery`, `mobile_pay`,
`notification`, …) and `wsm` (the Wallet Security Module, which runs inside an
AWS Nitro enclave; `wsm-enclave` is built into an EIF image). Rocket is still the
config layer — `ROCKET_PROFILE` and `src/api/Rocket.toml` select environment
config even though routing is axum. Endpoints are documented with `utoipa`
annotations and must be registered in the crate's `ApiDoc` (see `server/README.md`).

Local development runs against docker sidecars: dynamodb-local, mysql, jaeger
(traces at `localhost:16686`), and a bitcoind regtest node whose treasury wallet
the `just` recipes create and mine to. `just get-regtest-funds <address> <amount>`
funds a wallet from it.

## `firmware/`

Meson build wrapped by `invoke` tasks in `firmware/tasks/`. Layout is
`app/` (per-product firmware: `w1`, `w3-*`), `lib/` (portable logic), `hal/`
(hardware abstraction), `mcu/`, `config/` (platform + partition definitions).
External parties cannot build the full firmware — a proprietary fingerprint
matching library is withheld — but tests and fuzzers do build. App↔device comms
are protobufs over APDUs ("WCA", `firmware/lib/wca`); NDEF is reserved for
firmware update.

## Cross-cutting conventions

- **Formatting/linting is per-language**: ktlint + detekt (Kotlin, config in
  `app/.editorconfig` and `app/detekt`), swiftformat (Swift), `cargo fmt` +
  clippy (Rust), clang-format (firmware C), taplo (TOML).
- **Git LFS** holds snapshot PNGs, prebuilt `bdk-ffi` static libs, and media
  assets — see `.gitattributes`. `git lfs install --local` (or
  `just install-git-lfs`) before touching them.
- **Versioning** is driven by `bumpver`/`bumpver.json`, which rewrites versions
  across the Android Gradle file, iOS `project.yml`, and CLI crates together —
  don't hand-edit one of them.
- `.git-blame-ignore-revs` exists; large reformat commits are excluded from blame.
- Add a Rust dependency and you may also need to allowlist it:
  `allow-rust-packages.yaml`, `allow-gradle-packages.yaml`, `allow-spm-packages.yaml`.
