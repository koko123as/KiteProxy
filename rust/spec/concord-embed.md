# concord as a library inside `kited`

What concord offers for being embedded, what a root daemon would use, build requirements, the
recommended target, and a viability verdict. **Code reading only — nothing was built or run.**
Baselines and citation rules: [`README.md`](README.md). See [`core-coupling.md`](core-coupling.md)
for the per-feature mapping.

## 1. Layers available to an embedder

| Layer | Entry point | Notes |
|---|---|---|
| Engine | `concord_engine::Engine::new(EngineConfig{sink, host: HostProfile, platform})` (used at `concord:crates/embed/src/lib.rs:64-68`, `concord:bins/desktop/src/main.rs:124-128`) | data plane; `HostProfile::native()` = `Platform::TARGET`, `loopback_guard: true` (`concord:crates/engine/src/host.rs:131-138`); `HostProfile::android()` = `Platform::Android`, `loopback_guard: false` (`host.rs:140-147`). |
| Control | `concord_api::Control::new(engine, bus, ControlOptions{privileged, capabilities, build, profile_controller})` (`concord:crates/api/src/control.rs:36,78`) | implements `ControlService` — every method of `concord:crates/proto/src/registry.rs:125-213` as an async Rust call (`control.rs:324`). `Control::shutdown()` at `control.rs:146`. Extra non-RPC helpers used by hosts: `set_started_from` (`concord:crates/api/src/control/config.rs:59`), `reload_profile_as` (`config.rs:74`). |
| Clash REST | `concord_controller::serve(control, CancellationToken)` | serves only if the profile sets `external-controller` (default empty, `concord:crates/config/src/general.rs:141`); routes `concord:crates/controller/src/routes.rs:37-90`. |
| RPC / C ABI | `concord_rpc::Server`, `concord_ffi::Hub` | JSON frames over a session; used by the embed crate and Android ABI. Not needed in-process. |
| `concord-embed` | `concord_embed::Core::new(EmbedOptions, on_thread_start, platform, bind)` (`concord:crates/embed/src/lib.rs:31-98`); `Process<T>::start` (`:113-160`) | Builds a tokio multi-thread runtime (`:49-60`), Engine, Control, spawns the Clash controller (`:86-89`) and a `Hub` (`:91`). **Hard-codes `privileged: false`** (`:75`). `Core` exposes only `hub()` (`:100-102`); the `control` field is private, so a Rust host cannot call `Control` directly through this crate — it is designed for C-ABI hosts. `Process::start` installs a global panic hook, ignores SIGPIPE, raises the fd limit, installs the tracing→`log.watch` bridge and the ffi hub (`:140-160`). |

### What `privileged` changes

`ControlOptions.privileged` feeds `CallerScope::embedded(home, privileged)` (`control.rs:116`):
when elevated, caller-supplied file paths are confined inside the home directory via handle-relative
I/O, and fail closed if no home is set; unprivileged keeps ordinary reads
(`concord:crates/platform/src/home/mod.rs:30-55`). The elevated check also ORs in
`HomeDir::process_is_elevated()` (doc comment `home/mod.rs:37-41`), so a root `kited` is confined
even through the embed crate's `privileged:false`. Consequence for `kited`: every profile and
provider path handed to concord (`config.apply` `Whole{path}`, `concord:crates/proto/src/types/config.rs:322-333`)
must live under the concord home.

## 2. Root template: `bins/desktop`

The desktop binary is the closest template for a root daemon:

* `control()` (`concord:bins/desktop/src/main.rs:119-139`): `EventBus::new()`, `LogBridge` as the
  global tracing subscriber, `Engine::new(HostProfile::native(), NativePlatform::new())`,
  `Control::new(…privileged: is_privileged()…)` where `is_privileged()` is `geteuid() == 0` on
  unix (`main.rs:195-198`).
* Standalone start (`concord run`, `concord:bins/desktop/src/standalone.rs:107-141`): spawn
  `concord_controller::serve`; then `start()` (`:143-171`): create home → `log.watch` →
  `core_init{home, sdk_int: None}` → CLI watchdog options → `set_started_from(config)` (`:173-177`)
  → `load()` = `reload_profile_as(Origin::Host, Reload::Started)` (`:187-220`; a profile that
  loads but cannot be built falls back to the built-in default, `:196-211`) → `engine_start`.
* Reload: SIGHUP re-runs `load()` (`:222-244`; Hangup at `:280-292`); a rejected reload leaves
  the running config untouched (`:185-186`).
* Stop: cancel controller, then `shut_down` = `control.shutdown()` bounded by 3 s
  (`main.rs:23,141-148`); the runtime is shut down with the same timeout (`main.rs:108-113`).
* Alternative "embedded" mode: the `concord` binary dials a host socket, authenticates with a
  token read from stdin and serves the control protocol as length-prefixed JSON frames
  (`main.rs:1-5,150-179`). This allows `kited` to keep the **child-process** model it has
  today with sing-box (crash isolation, killable pid) while using the same `ControlService`
  methods over IPC (crate `concord-ipc`, not in the sparse checkout; not read).
* setuid builds refuse standalone modes (`main.rs:52-55`).

Mapping onto `kited` (in-process): `kited` builds its own tokio runtime, calls
`control()`-equivalent code, then `core_init(home)` once, and for each netproxyd "start"/"reload"
calls `config.apply{Whole{path, sha256}}` (Serial) followed by `engine.start`; "stop" =
`engine.stop`; process exit = `control.shutdown()`.

## 3. `bins/android` (VpnService ABI) — unsuitable as-is

* `libconcord.so` built by the app with the NDK (`concord:docs/usage.md:27`).
* `Core::new` uses `HostProfile::android()` and capabilities `tun.inherited`, `host.protect`,
  `host.resolveUid` (`concord:bins/android/src/core.rs:8,18-28`).
* C ABI: `concord_start(on_thread_start, context)` (`concord:bins/android/src/abi.rs:109`),
  `concord_set_platform_host(host)` (`abi.rs:137`) — the host supplies `protect` and
  connection-owner callbacks from a `VpnService`.
* The TUN is always inherited from the VPN service on Android targets (§4).

A root daemon has no `VpnService`, no JVM and no `protect()` need (it uses routing marks/UID
rules), so this binding is the wrong shape. `kited` should link `concord-engine` +
`concord-api` directly like `bins/desktop`, not `concord-embed`/`bins/android`.

## 4. Target choice: `aarch64-linux-android` vs `aarch64-unknown-linux-musl`

| Aspect | `aarch64-linux-android` (NDK, bionic) | `aarch64-unknown-linux-musl` |
|---|---|---|
| In `rust-toolchain.toml` | yes (`concord:rust-toolchain.toml:7`) | no — `rustup target add` needed (`concord:docs/compatibility.md:968-971`) |
| `Platform::TARGET` | `Android` (`concord:crates/config/src/report/cause.rs:25-26`) | `Linux` (`cause.rs:35-36`) |
| `linux_host` cfg | **off** (`concord:crates/tun/build.rs:5-8`, `concord:crates/platform/build.rs:3-7`) | on |
| TUN creation | `TunDevice::create` → `Unsupported`, must adopt a descriptor (`concord:crates/tun/src/device/hosted.rs:14-20`; selection `device/mod.rs:27-37`). `kited` would have to open `/dev/tun`, set addresses, routes and ip rules itself, then `tun.start{source: Inherited{handle}}` (`concord:crates/proto/src/types/live.rs:395-405,485-493`). | core creates device and routes (`device/created.rs`, `concord:crates/tun/src/route/linux.rs`); `auto-route`, UID filters and `auto-redirect` (Linux only, `concord:crates/config/src/tun.rs:316,413`) available. |
| System DNS / default interface | `NativePlatform` has no data off `linux_host`; `Platform` defaults say "an app on a phone names none" (`concord:crates/platform/src/lib.rs:130-148`) → `kited` pushes `network.update{dns_servers}` | reads `/etc/resolv.conf` (`concord:crates/platform/src/netinfo/mod.rs:60`) — absent on Android; still needs `network.update`. Default interface via `/proc` route table (`netinfo/route_proc.rs`). |
| Firewall helpers (`Firewall`, `runs_as_root`) | not exported | exported (`concord:crates/platform/src/lib.rs:79-80`) |
| Android-specific behaviour | yes (e.g. TCP keep-alive off on Android, `concord:docs/compatibility.md:90`) | none; behaves as desktop Linux |
| libc | bionic, matches the device; DNS/`getaddrinfo` behave natively | musl; Android has no musl loader, so the binary must be **statically** linked. Official musl releases link musl *dynamically* to load the Tailscale library (`compatibility.md:960-961`) → a static build likely loses Tailscale (Q-CE-3). |
| Allocator | system | `mallocng` cannot return memory after reloads unless `--features jemalloc` (`compatibility.md:963-966`; jemalloc arm64 defaults to 64 KiB pages, `:984-988`). |

**Recommendation:** `aarch64-unknown-linux-musl`, statically linked, `--features jemalloc`,
because it is the only target on which concord's own TUN creation, auto-route, UID filtering and
nftables auto-redirect code is compiled in (`linux_host`); on the Android target `kited` would
have to reimplement the whole TUN/route side that sing-box does today. Costs: musl target not in
the pinned toolchain; static linking of the C/C++ deps (aws-lc, BoringSSL, QuickJS) must be
proven; Tailscale probably unavailable; Android-specific tweaks (keep-alive) lost; `kited` still
pushes DNS servers and handles Android network events. If static musl proves impractical, the
fallback is the Android target with `kited` owning the TUN fd and routes (Q-CE-1).

## 5. Build requirements (as stated in source)

* Rust **1.100.0** pinned (`concord:rust-toolchain.toml:2`); workspace `rust-version = "1.100"` (`concord:Cargo.toml:47`).
* Vendored `[patch.crates-io]` forks: cpufeatures, gotatun, h3, h3-quinn, boring, h2, tun-rs, quinn, quinn-proto, shadowsocks, mio, **tokio**, rustls, plus easytier-proto (`concord:Cargo.toml:346-363`; excluded from the workspace at `:42`). A `kited` workspace that depends on concord crates must carry the same patches (Cargo applies `[patch]` only from the root workspace) — Q-CE-2.
* TLS/crypto: `aws-lc-rs` with `aws-lc-sys` + `prebuilt-nasm` (`Cargo.toml:123`), `boring`/`boring-sys` 5.4 (`:128-130`) — C/C++ toolchain, CMake; Windows notes `concord:docs/usage.md:14-19`.
* jemalloc optional on musl (`compatibility.md:958-985`).
* Android NDK for Android builds (`concord:docs/usage.md:27`).
* Tailscale (`crates/tsnet`): a Go library built with cgo, Go version from `crates/tsnet/go/go.mod`; without Go the build warns and runs without Tailscale (`concord:docs/usage.md:22-25`).
* `concord-desktop` features: `jemalloc`, `debug`; depends on `concord-engine` with `script` (`concord:bins/desktop/Cargo.toml`).

## 6. Viability verdict

**Viable with significant host work; not a drop-in replacement for sing-box.** The control
surface needed for live state (§1 of `core-coupling.md`) exists and is callable in-process with
the `bins/desktop` pattern. The blockers are not in embedding but in coupling: (1) concord reads
mihomo profiles, not sing-box JSON (Q-CC-1); (2) no eBPF; (3) Android-target TUN is
host-owned, so the musl target is preferred but unproven for static linking; (4) no
core-instance identity; (5) UID-range/Android-user filters ignored. A child-process deployment
(`concord` binary + IPC, §2) is the lower-risk first step because it keeps netproxyd's process
supervision semantics.

## Open questions

* **Q-CE-1** Does a static `aarch64-unknown-linux-musl` build of concord (aws-lc, BoringSSL, QuickJS, jemalloc) link and run on Android kernels? Needs a build spike.
* **Q-CE-2** `kited` as a separate workspace depending on concord crates vs. living inside the concord workspace (patch inheritance, toolchain pin).
* **Q-CE-3** Tailscale on a static musl binary (tsnet is a Go cgo shared library) — keep, drop, or ship a dynamic loader?
* **Q-CE-4** In-process vs child-process (`concord` embedded-IPC mode): crash isolation and watchdog vs. one binary. `concord-ipc` was not read.
* **Q-CE-5** `concord-embed` is unusable from Rust as-is (private `control`, forced controller spawn, `privileged:false`); propose an upstream accessor or bypass it entirely (recommended).
