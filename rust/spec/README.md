# KiteProxy Rust backend (`kited`) — interface specification

Phase 1 of replacing the Go host `netproxyd` (`src/netproxyd`) with a Rust host
`kited`, while the Kotlin Compose Multiplatform managers (`src/manager`) stay
unchanged. **This directory contains specification only — no implementation code.**

The goal is a source-grounded description of every interface that the new host
must reproduce (or knowingly drop), so that `kited` can be validated against the
real Kotlin client and against contract tests ported from the Go suite.

## Scope

In scope:

* The management HTTP API on `/api/v1` (default `127.0.0.1:9090`) and the SSE
  stream `/api/v1/events` that the managers (Android APK, Wasm web panel,
  desktop) speak to.
* Persistent data layout and file formats under the NetProxy Home
  (`/data/adb/netproxy` on Android) and the transient state directory
  (`/dev/netproxy` on Android).
* Host lifecycle: boot / action / resume / stop, Magisk/KernelSU/APatch
  scripts, install modes, config transactions, reset, locking, core supervision,
  Android network events and vendor fixes, the `android-platform.dex` helper.
* Everything the host currently needs from sing-box (child process + Go option
  types + the gRPC-web "Service API"), and the equivalent found in concord.
* What concord exposes for embedding (crates `embed`, `engine`, `ffi`,
  `controller`, `api`, `config`, `inbound`, `tun`, `bins/android`).
* Test oracle: Go tests that encode contracts and can become conformance tests.

Out of scope / dropped:

* **Telemetry** (`src/netproxyd/internal/telemetry`, ~610 lines): anonymous
  device statistics with its own state file
  (`internal/paths/paths.go:131-135`, `TelemetryState`/`TelemetryLock`). It is
  not part of the public API (no route registers it, see `http-api.md`) and will
  be removed in `kited`. It is mentioned only where it holds a lock that the
  installer also takes (`src/packaging/android/customize.sh:191-192`).
* Windows MSI / Linux packages — documented only where the shared code branches
  by platform, because the Rust host targets Android first.

## Files

| File | Content |
|---|---|
| [`http-api.md`](http-api.md) | Every route netproxyd serves, auth, strictness, envelope, errors, per-route schemas, platform differences, manager callers |
| [`events-sse.md`](events-sse.md) | `/api/v1/events`: topics, frames, payloads, ordering, heartbeat, epochs/instance identity |
| [`models.md`](models.md) | Home layout, every persistent file and its field-level schema, locks, pid/ready files |
| [`lifecycle.md`](lifecycle.md) | Host & core state machines, scripts, install/upgrade, transactions, reset, locks, network events, vendor fixes, Android helper DEX |
| [`core-coupling.md`](core-coupling.md) | What netproxyd needs from sing-box and the concord equivalent for each item |
| [`concord-embed.md`](concord-embed.md) | concord's embeddable surface, Android binding, build requirements, in-process viability |
| [`manager-usage.md`](manager-usage.md) | The Kotlin client: classes, endpoints, fields, error handling, connection settings |
| [`test-oracle.md`](test-oracle.md) | Go tests usable as conformance tests and what each asserts |

## Source baselines

| Repo | Commit | Notes |
|---|---|---|
| `koko123as/KiteProxy` (fork of `NetProxy-Project/NetProxy` v9.2.3) | `1d1f35f3238d9e5dcb01dccb8365b9e9efc47f1a` | `VERSION` = 9.2.3 |
| `concord-net/concord` | `7305c410cbba7d09e75aef7f9e74c8cf85f375c3` (2026-12-25) | workspace version 0.1.1 |

## Citation conventions

* Every statement cites its source as `path:line` or `path:start-end`, relative
  to the KiteProxy repo root at the baseline commit above, e.g.
  `src/netproxyd/internal/httpapi/server.go:326`.
* Where a line range would be unstable or a whole declaration is meant, the form
  `path` + symbol is used, e.g. `src/netproxyd/internal/serviceapi/client.go` `Client.Ready`.
* concord sources are prefixed `concord:`, e.g. `concord:crates/embed/src/lib.rs:12`,
  relative to the concord repo root at the baseline commit above.
* `docs/public/openapi.json` is cited by JSON pointer, e.g.
  `openapi.json#/paths/~1configs~1{target}/put`. It is a first-class source here:
  its route set is checked against the real router by
  `src/netproxyd/internal/httpapi/openapi_test.go:19-68` (`TestPublicContract`), and
  `docs/scripts/check-api.mjs:54-93` validates real Go HTTP responses and SSE frames
  recorded from the httpapi tests against its schemas (CI: `.github/workflows/docs.yml:60`).
  Where code and OpenAPI disagree, code wins and the discrepancy is listed.
* `ARCHITECTURE.md` (Chinese) is the project's own normative design document. It is
  cited as secondary evidence; behaviour is always confirmed in code.
* Anything that could not be determined from source is listed under an explicit
  **Open questions** heading in the relevant file instead of being guessed.

## Terminology

* **Home** – persistent data directory (`paths.Layout.Home`).
* **StateRoot** – transient state directory (`paths.Layout.StateRoot`).
* **InstallRoot** – read-only program directory (`/data/adb/modules/netproxy`).
* **Core** – the proxy engine (sing-box today, concord tomorrow).
* **Service API** – sing-box (reF1nd fork) gRPC-web control service `services[type=api]`,
  used by netproxyd for live state (`src/netproxyd/internal/serviceapi/client.go:20-31`).
* **Catalog** – persistent store of node groups / subscriptions under `data/catalog`.
* **Envelope** – the `{schema, ok, code, message, data}` JSON result object.

## Key open questions (cross-file index)

Details and evidence are in each file's own **Open questions** section.

| ID | Question | Where |
|---|---|---|
| Q-CC-1 | **Config model.** concord reads mihomo YAML; netproxyd and the *unchanged manager* read/write sing-box JSON through `/configs` (policy groups, rules with `clash_mode`, Tailscale endpoints, nodes). Translate sing-box JSON → mihomo inside `kited`, or change the user-facing format (requires manager changes)? Blocks most of config generation. | `core-coupling.md`, `manager-usage.md` §5 |
| Q-CC-2 | Custom `clash_mode` names vs concord's fixed `rule/global/direct`. | `core-coupling.md` |
| Q-CC-12 / Q-CC-13 | concord TUN ignores `*-uid-range` and `include-android-user`; no eBPF — replacement (UID expansion, TProxy) or drop. | `core-coupling.md` |
| Q-CE-1 | Static `aarch64-unknown-linux-musl` build viability on Android (recommended target; core-owned TUN only exists on `linux_host`). | `concord-embed.md` |
| Q-CE-3 | Tailscale (Go/cgo `tsnet`) on a static musl binary. | `concord-embed.md` |
| Q-CE-4 | In-process engine vs `concord` child process over IPC (crash isolation / watchdog). | `concord-embed.md` |
| Q-MU-2 | Hiding Tailscale / TUN entirely needs new capability flags in the manager. | `manager-usage.md` |
| Q-TO-1 | Conformance harness: Rust tests vs. a language-neutral HTTP suite run against both hosts. | `test-oracle.md` |

Resolved while writing phase 1:

* **Connection ids** (part of Q-CC-3): the manager treats ids as opaque `String`
  (`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/activity/data/ActivityRepository.kt:16,97-100`),
  so concord's `u64` ids work if serialised as JSON strings; no manager change needed.
* **Core instance identity**: concord `EngineStatus` has no start time
  (`concord:crates/proto/src/types/live.rs:364-372`); `kited` mints its own identity (`core-coupling.md` §1).
* **Clash controller port**: concord has no default `external-controller` (empty,
  `concord:crates/config/src/general.rs:141`); a conflict with `kited`'s 9090 arises only if the profile
  sets it, so `kited` must strip/override that key (`core-coupling.md` §6).
* **Unsupported routes**: the manager requires the `{schema:1,…}` envelope on every error
  (`manager-usage.md` §3); `kited` must answer hidden features with an error envelope, never a bare 404/501.
