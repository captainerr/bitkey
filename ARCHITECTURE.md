# Architecture

Bitkey is a self-custody bitcoin wallet built from three parts — a mobile app, a hardware device,
and a server — arranged so that no single one of them can move funds. Nearly every design decision
in this repository follows from that constraint.

This document describes **what the system is**. `CLAUDE.md` describes **how to work in the code**
(toolchains, build commands, module conventions); the two are complementary.

| Part | What it is | Directory |
| --- | --- | --- |
| Mobile app | Kotlin Multiplatform shared core + Android/iOS shells | `app/` |
| Hardware device | Fingerprint-gated signing device, FreeRTOS | `firmware/` |
| Server | `fromagerie` (called **f8e** in app code) + WSM | `server/` |
| Shared Rust | Crypto and attestation used by all three | `core/` |

---

## The organizing idea: 2-of-3 multisig

Each wallet is a 2-of-3 multisig descriptor over three independently held keys. The threshold is
not a policy layered on top of the product — it is declared once and inherited by every flow
downstream, in `DescriptorKeyset::into_multisig_descriptor`
(`server/src/api/bdk_utils/src/lib.rs`):

```rust
Descriptor::<DescriptorPublicKey>::new_wsh_sortedmulti(2, vec![self.app, self.hw, self.server])
```

```mermaid
flowchart TD
    A["A · App key<br/>phone keystore, backed up to cloud"]
    H["H · Hardware key<br/>Bitkey device, gated by fingerprint"]
    S["S · Server key<br/>WSM Nitro Enclave, never leaves"]
    W["wsh_sortedmulti(2, [A, H, S])<br/>any two signatures satisfy the script"]
    A --> W
    H --> W
    S --> W
```

Because the server holds only one of three keys, it is always one signature short on its own.
Self-custody here is enforced by the script rather than promised by a policy.

Which *pair* is used determines what is possible:

| Pair | What it unlocks | What has to be true first |
| --- | --- | --- |
| A + H | Ordinary spending | A fingerprint match on the device. The server is not consulted. |
| A + S | Mobile Pay; lost-hardware recovery | Every spend rule passes, or a notification delay elapses. |
| H + S | Lost-phone recovery | A notification delay elapses without the owner cancelling. |

The app-side aggregate is `Keybox`
(`app/domain/bitkey-primitives/.../bitkey/keybox/Keybox.kt`): the active `SpendingKeyset` plus
historical ones, the app and hardware key bundles, and `appGlobalAuthKeyHwSignature` — the app auth
key signed by hardware, used to prove authenticity to Recovery Contacts.

### Account types

Defined in `app/domain/bitkey-primitives/public/src/commonMain/kotlin/build/wallet/bitkey/account/`:

- **`FullAccount`** — the hardware-backed 2-of-3 keybox described above.
- **`LiteAccount`** — holds *no wallet at all*, only a recovery auth key. It exists so a person can
  serve as someone else's Recovery Contact or inheritance beneficiary without owning a Bitkey.
- **`SoftwareAccount`** — FROST threshold signing (`core/crypto/src/frost/`), no hardware.

`LiteAccount` is the non-obvious one, and it is what lets social recovery and inheritance involve
people who are not themselves Bitkey customers.

---

## Spending: two routes to the second signature

The app always signs first. What differs is who supplies the second signature, and what each
requires before agreeing to.

```mermaid
flowchart TD
    APP["App builds PSBT via BDK, signs with A"] --> Q{"Within Mobile Pay limits?"}
    Q -->|No| NFC["NFC · WCA<br/>protobuf over ISO7816 APDU"]
    NFC --> DEV["Device: fingerprint match<br/>signs with H"]
    Q -->|Yes| RULES["f8e spend rules"]
    RULES -->|all rules pass| API["wsm-api, on the host"]
    API -->|vsock · trust boundary| ENC["wsm-enclave<br/>signs with S"]
    DEV --> OUT["2-of-3 satisfied → broadcast"]
    ENC --> OUT
```

Server co-signing is gated by individually checked rules in
`server/src/api/mobile_pay/src/spend_rules/`. The directory holds six rule concepts, but they are
composed into different sets — see the `SpendRuleSet` constructors in `mod.rs` rather than reading
the file listing as a rule list:

| Rule | Mobile Pay | Sweep |
| --- | --- | --- |
| `AddressScreeningRule` | ✅ | ✅ |
| `AllPsbtInputsBelongToWalletRule` | ✅ | ✅ |
| `DailySpendingLimitRule` | ✅ | — |
| `NoPsbtOutputsBelongToWalletRule` | ✅ | — |
| `TransactionVerificationRule` | ✅ | — |
| `AllPsbtOutputsBelongToWalletRule` | — | ✅ |

Mobile Pay checks five; sweep checks three. Each set has a parallel `_v2` constructor selecting V2
rule variants for private (chaincode-delegated) keysets, so there are eleven `impl Rule` blocks for
six concepts — `AddressScreeningRule` is the one without a V2.

The two output rules are inverses, and shouldn't be read as a group: `NoPsbtOutputsBelongToWalletRule`
rejects self-sends on Mobile Pay (`is_addressed_to_self`), while `AllPsbtOutputsBelongToWalletRule`
requires every output to belong to the destination wallet during a sweep.
`DailySpendingLimitRule` is checked against a `DailySpendingRecord` whose window rolls at 3AM, so
yesterday's record is often still live.

Only once every rule passes is the PSBT handed to WSM. `signing_processor.rs` is a typestate
(`Initialized → Validated → Signed`), so "sign" is unreachable without passing validation.

---

## Recovery: three independent mechanisms

Because two keys suffice, losing any single factor leaves a working pair. These are parallel
mechanisms, not a fallback chain — which applies depends on what was lost and who else is involved.

**Delay & Notify** (`server/src/api/recovery/src/routes/delay_notify.rs`) — the server imposes a
delay and sends notifications throughout it, so a thief-initiated recovery is visible to the real
owner with time left to cancel. The app splits by lost factor into `LostHardwareRecoveryService`
and `LostAppAndCloudRecoveryService`.

**Social recovery** (`app/domain/relationships/`) — Recovery Contacts endorse the recovery. SPAKE2
(`core/crypto/src/spake2.rs`) turns a short shared code into an authenticated channel, so an
out-of-band conversation is enough to vouch. A contact needs only a `LiteAccount`.

**Inheritance** (`server/src/api/recovery/src/service/inheritance/`) — a benefactor's wallet passes
to a beneficiary through an explicit lifecycle: `create → lock → complete`, plus `cancel` and
`shorten_delay`.

None of these weakens the 2-of-3. Each is a different way of establishing that the person asking is
the owner, with enough elapsed time and notification for a wrongful attempt to be caught.

---

## Privacy: chaincode delegation

A conventional 2-of-3 has a side effect: the co-signer must derive the wallet's addresses in order
to sign, and therefore learns them. Chaincode delegation removes that without removing the server
from the quorum.

```mermaid
flowchart LR
    subgraph std["Standard keyset"]
        A1["App · PSBT"] --> S1["Server holds chaincode,<br/>derives every address"]
        S1 --> V1["Sees the whole wallet"]
    end
    subgraph del["Delegated keyset · private wallet"]
        A2["App · PSBT + per-input tweaks"] --> S2["Server holds custodian key only"]
        S2 --> V2["Sees only the input it signs"]
    end
```

The app applies per-input tweaks that travel as PSBT proprietary keys, so the server produces a
valid signature while learning neither the chaincode nor any address.

- Shared crypto: `core/crypto/src/chaincode_delegation/`
- Enclave signer: `server/src/wsm/wsm-enclave/src/chaincode_delegation.rs` (`ChaincodeDelegateSigner`)
- App: `app/libs/chaincode-delegation/`
- Existing wallets migrate via `PrivateWalletMigrationUiStateMachine`; `Keybox.isPrivateWallet`
  marks the resulting state.

---

## WSM: the server's trust boundary

The server key is never held by the API. WSM splits into two processes:

- **`wsm-api`** — runs on the host, reachable from f8e
- **`wsm-enclave`** — runs inside an AWS Nitro Enclave, built into an EIF image, reached over vsock

Supporting crates in `core/`: `wsm-grant` (grants for fingerprint reset and transaction
verification), `wsm-integrity`, `device-attestation`, `enclave-tools`, `picocert`.

This is why "the server co-signs" is not the same as "the server has your key" — compromising the
API host does not yield signing capability.

---

## The device

FreeRTOS firmware (`firmware/lib/`) providing BIP32 derivation, PSBT signing, fingerprint auth
(`auth`, `bio-flash-storage`), `secure-channel`, `grant_protocol`, and `fwup` for updates.

Two NFC application layers:

- **WCA** — protobufs over ISO7816 APDUs, used for all app↔device communication
- **NDEF** — reserved for firmware update

External parties cannot build the full firmware (a proprietary fingerprint-matching library is
withheld), though tests and fuzzers do build.

---

## How the code is organized

**App** — layered `libs/` (infrastructure) → `domain/` (business logic) → `ui/`, each feature split
into `public` / `impl` / `fake`. Logic is written as `StateMachine<Props, Model>` on **Compose
Runtime** — not Compose UI — emitting platform-agnostic models that Android renders with Compose UI
and iOS renders natively. Bitcoin and cryptography come from Rust through UniFFI.
`domain/f8e-client` is the Ktor client for the server.

**Server** — a Rust workspace with one crate per bounded context under `src/api/`, each shaped
`repository` (DynamoDB) → `service` → `routes`, composed into a single binary in
`src/api/server/src/lib.rs`. Routing is axum; Rocket remains the configuration layer.

**Core** — the Rust genuinely shared across app, server, and firmware tooling. Chaincode delegation,
FROST, and attestation live here precisely because both sides of every exchange must compute them
identically.

---

## Verifying these claims

Structure can be re-checked directly:

```bash
rg "new_wsh_sortedmulti" server/src/api/bdk_utils/src/lib.rs
ls server/src/api/mobile_pay/src/spend_rules/
ls app/domain/bitkey-primitives/public/src/commonMain/kotlin/build/wallet/bitkey/account/
ls server/src/api/recovery/src/routes/
rg "ChaincodeDelegateSigner" server/src/wsm/wsm-enclave/src/
```

Behavior is exercised end-to-end by running the local cluster and the app's integration suite:

```bash
cd server && just run-integration     # api + wsm + bitcoind regtest
cd app    && just test-integration-jvm
```

This document describes structure read from source. It is not a verification that these flows
behave correctly at runtime — that is what the integration suite is for.
