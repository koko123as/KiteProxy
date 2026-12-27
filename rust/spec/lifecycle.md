# Host and core lifecycle

Covers process entry points, the Android module scripts, install/upgrade, the resident host, core supervision,
config transactions, reset, locking, network events, vendor fixes and the Android helper DEX.

## 1. Entry points (`netproxyd` CLI)

`main()` → `run(ctx, args)` (`src/netproxyd/cmd/netproxyd/main.go:26-158`, `host_other.go:20`).

| Invocation | Behaviour | Source |
|---|---|---|
| `install-preserve` | check existing Home (schema marker + required files) | `main.go:37-38`, `install.go:15-22` |
| `install-upgrade` | check existing Home, then create `Home/.upgrade-start` (desktop) | `main.go:39-43`, `upgrade.go:27-45` |
| `install-stage-preserve` | check `$NETPROXY_HOME` as install candidate | `main.go:44-45`, `install.go:41-46` |
| `install-stage-fresh` | build a fresh Home under `InstallRoot/.home-stage-*`, rename to `InstallRoot/.home.pending` | `main.go:46-47`, `install.go:23-31`, `:69-80` |
| `install-commit-stage` | verify `.home.pending`, rename to `InstallRoot/.home` | `main.go:48-49`, `install.go:33-39` |
| `check` | verify schema marker, then `host.CheckService` (full config check in a temp runtime dir, no start) | `main.go:64-68`, `host/lifecycle.go:471-506` |
| `stop` | stop the resident host (`worker.Stop`: SIGTERM, wait ≤ 11 min), take `daemon.pid.flock`, remove `daemon.pid` and `.ready`, then `ManageService("stop")` (stops the core) | `main.go:69-82`, `worker/process.go:126-142` |
| *(no args)* | resident host; behaviour depends on env `NETPROXY_START` (read and unset) | `main.go:84-157` |
| anything else | usage error | `main.go:84-86` |

Before every non-install command: `prepareHome` validates the three roots are absolute, activates a pending
`InstallRoot/.home` (live module only, start mode only) and creates `Home` (0700, not a symlink)
(`initialize.go:17-36`, `:110-155`).

### 1.1 `NETPROXY_START` modes

| Value | Set by | Meaning | Source |
|---|---|---|---|
| `boot` | `service.sh` | Android boot: wait for `sys.boot_completed`, start core iff `auto_start`; Google-firewall watcher with 1-minute initial delay | `src/packaging/android/service.sh:5`, `host/lifecycle.go:509-559`, `main.go:151` |
| `action` | `action.sh` | **not** a resident host: toggles via the running host's HTTP API (see §1.2) | `src/packaging/android/action.sh:8`, `main.go:89-95` |
| `resume` | installer after hot update (`PROXY_WAS_RUNNING`) / desktop upgrade marker | start the core (trigger `recovery`) if not already running | `customize.sh:115-120`, `lifecycle.go:544-557`, `upgrade.go:47-69` |
| `idle` | installer, `action` cold start | resident host, do not start the core | `customize.sh:117`, `action.go:96` |
| empty / other | — | like `idle` (only `boot` reads `auto_start`, only `resume` starts) | `lifecycle.go:544-557` |

### 1.2 `action.sh` (module "Action" button)

`runModuleAction` (`src/netproxyd/cmd/netproxyd/action.go:40-88`):
1. Take `daemon.pid.action.flock` non-blocking, else "已有模块操作正在执行".
2. Try `daemon.pid.flock`: if free → no host running: release it, spawn self detached with `NETPROXY_START=idle`,
   wait ≤ 45 s for `HostReady` (`daemon.pid.ready == daemon.pid` and the PID is a netproxyd process), action = `start`
   (`action.go:51-60`, `:90-117`).
3. If busy → host running: require `HostReady`; action = `stop` if the core process is running, else `start`.
4. `POST /api/v1/service/<action>` through `LocalRequest` with the configured secret, 125 s timeout; print a one-line result.
So the core is always started/stopped *inside* the resident host, keeping the Service API endpoint and SSE coherent
(`action.go:72`).

## 2. Android module scripts

| Script | Behaviour | Source |
|---|---|---|
| `service.sh` | no args only; `NETPROXY_START=boot bin/netproxyd` in background, stdio to /dev/null | `src/packaging/android/service.sh:1-5` |
| `action.sh` | `NETPROXY_START=action exec bin/netproxyd` | `action.sh:1-8` |
| `uninstall.sh` | `netproxyd stop` (must succeed); then if `/dev/netproxy` exists take `daemon.pid.flock` and `service.lock.flock` non-blocking, require no `daemon.pid`, delete `service.json`, `wifi_state`, `daemon.pid.ready`, `subscriptions/`. Lock files are kept. User data `/data/adb/netproxy` is **not** removed. | `uninstall.sh:1-21` |
| `customize.sh` | installer (§3) | `customize.sh:1-363` |
| `module.prop` | `id=netproxy`, `updateJson=https://github.com/NetProxy-Project/NetProxy/releases/latest/download/update.json` (Lite builds add `lite=true`) | `src/packaging/android/module.prop`, `customize.sh:339-340` |

## 3. Install and hot update (`customize.sh`)

Install modes (`choose_install_mode`, `customize.sh:47-55`): **`preserve`** when `/data/adb/netproxy` is a directory,
**`fresh`** when it does not exist (and is not a symlink); anything else aborts. No other mode exists in the current
source (the task brief's "nodes" mode does not appear; see Open questions).

Foreground (installer process):
1. Refuse if Home or live dir is a symlink, if `LIVE_DIR/.home` exists (previous install unfinished), or if the live
   module dir contains `config/` or `data/` (`customize.sh:36-43`).
2. Unzip, require `NetProxy.apk` unless Lite, `validate_stage` checks required files (`bin/netproxyd`, `bin/sing-box`,
   `bin/android-platform.dex`, `service.sh`, `webroot/index.html`, defaults…) (`customize.sh:85-94`, `:336-346`).
3. `synchronize_user_data` under the user-data locks (§8): preserve → `netproxyd install-stage-preserve` then
   `netproxyd check` against the real Home with an isolated state dir; fresh → `install-stage-fresh`,
   `check` on `.home.pending`, `install-commit-stage` (`customize.sh:134-212`).
4. Permissions: root:root, `system_file` context, 0755/0644, 0700/0600 for `.home` and `tmp`; executables 0755
   (`customize.sh:61-81`).
5. Full build: `pm install -r NetProxy.apk` (failure does not abort), APK deleted (`customize.sh:292-306`).
6. If booted (`BOOTMODE=true`) schedule the background hot update via a detached `su` shell reading the script on
   stdin; else "reboot required" (`customize.sh:283-288`, `:356-363`).

Background hot update (`--apply-update <installerPid> <MODPATH> <LIVE_DIR> <mode>`, `customize.sh:21-28`, `:264-279`):
wait ≤ 60 s (240×0.25 s) for the installer to exit and the manager to write `LIVE_DIR/update` and `module.prop`;
re-validate; `stop_proxy_if_running` (remember whether `bin/sing-box` was running, `netproxyd stop`); take
`daemon.pid.flock`; preserve → re-run `synchronize_user_data`; swap `LIVE_DIR` ↔ `MODPATH` via a backup dir;
then `restore_live_service`: start `NETPROXY_START=resume|idle` and wait ≤ 30 s for `daemon.pid.ready == daemon.pid`
(`customize.sh:99-129`, `:238-258`). Failures are logged to `service.log` in the canonical format and leave
`modules_update` for the manager on next boot (`customize.sh:225-233`, `:317-325`).

The host side of a fresh install: on first start `activateHome` moves `InstallRoot/.home` to Home under
`daemon.pid.flock`, refusing if a config transaction exists; an existing Home is moved into a
`.netproxy-backup-*` sibling (`initialize.go:110-155`).

## 4. Resident host

`worker.RunProcess` (`src/netproxyd/internal/worker/process.go:21-97`):
1. Android: `chdir("/")`, `GOMEMLIMIT` default 64 MiB (`process.go:22-29`, `:99-102`).
2. Single instance: `daemon.pid.flock` (TryAcquire) then write `daemon.pid` (`process.go:33-42`, `worker.go:621-643`).
3. Signals: SIGTERM/SIGINT → shutdown; **SIGUSR1 → wake** (re-read config: API listener, Wi-Fi watcher, scheduler)
   (`worker/signals_unix.go:12-37`). `worker.Wake` sends SIGUSR1 to the registered host
   (`process.go:118-123`); it is called after every committed `netproxy.json` change (`host/config.go:493-498`).
4. `Initialize` (`main.go:104-118`): `recoverReset`, `initializeHome` (schema marker, tmp, `data/singbox`, seed
   default catalog group and default config files unless a config transaction exists), desktop upgrade marker,
   then `host.InitializeHost(reason)`:
   * Android+`boot`: `resetprop -w sys.boot_completed 0` (`lifecycle.go:510-514`, `:819-821`);
   * under the lifecycle lock: clean `tmp/check-*`/`diagnostics-*`, `catalog.Recover`, `recoverConfigApply`,
     `upgradeCoreConfig` (V9 field migration, `host/config_upgrade.go:18-…`, ARCHITECTURE.md "安装与热更新");
   * start the core if `boot && auto_start` or `resume`, and it is not already running (`lifecycle.go:544-557`).
   Initialization errors are logged, not fatal (`main.go:114-116`).
5. Two concurrent loops (`process.go:55-96`):
   * **Task loop** `worker.Run` (`worker/worker.go:130-245`): subscription auto-update scheduler (retry back-off
     1 min→1 h transient, 15 min→6 h permanent, `worker.go:25-31`), Wi-Fi network watcher enabled iff
     `wifi.enabled` (`worker.go:168-195`), telemetry (dropped). Sleeps until the nearest due update (max 24 h) or wake.
   * **Server loop** `RunServer` (`main.go:119-156`): API host (`runAPIHost`, listener restart on config change,
     back-off 1–30 s), Android Google-connectivity watcher (§10), and on desktop stops the core on shutdown and
     records `runtime/last-stop`.
   * `pauseTasks` stops the task loop during reset and restarts it afterwards (`process.go:73-92`, `main.go:120-133`).

## 5. Core state machine

States recorded in `service.json`: `stopped`, `preparing`, `starting`, `ready`, `stopping`, `failed`
(`src/netproxyd/internal/service/state.go:40-47`). All transitions happen under the lifecycle lock
(`host/service_lock.go:28-74`) except status reads.

```
stopped/failed --start--> preparing --Prepare+check ok--> (spawn) starting --Ready && new StartedAt--> ready
     ^                       |fail                            |fail/timeout(30s)/exit
     |                       v                                v
     +------ stopped <-- stopping <--stop-- ready         failed (core terminated, runtime config removed)
ready --reload(SIGHUP)--> starting --new StartedAt--> ready      (fail → failed, "原位重载未完成")
```

| Operation | Steps | Source |
|---|---|---|
| `start` | validate paths; recover config transaction; lock the 3 config files; if a core process already exists → adopt it (move to root cgroup, verify Service API, re-apply network policy, write `ready`); else `startCore` | `lifecycle.go:115-170` |
| `startCore` | `preparing` → `Prepare` (generate `runtime/config.json`) → `sing-box check` + Service API endpoint validation → spawn `sing-box run --disable-color -c runtime/config.json` (cwd `config/singbox`, stdout/stderr → `logs/sing-box.log`, detached) → move PID into `/sys/fs/cgroup/cgroup.procs` (root cgroup, avoids app freezer) → `starting` → poll Service API every 200 ms ≤ 30 s until `Ready()` → sync outbound mode (`SetClashMode`) → `ready` with `{active_backend, core_started_at_millis}` | `lifecycle.go:173-265`, `:605-647`, `:671-720`, `host/cgroup.go:10-35` |
| `stop` | mark any open config transaction `keep_stopped`; `stopping`; SIGTERM, wait ≤ 10 s, then SIGKILL ⇒ `ErrForcedTermination` (`inbound.cleanup_unconfirmed`); remove runtime config, deactivate Service API endpoint; `stopped`; then recover the config transaction | `lifecycle.go:85-100`, `:286-317`, `:724-747`, `:804-813`; `service_process_unix.go:26-35` |
| `restart` | stop then start (trigger `restart`) | `lifecycle.go:101-104` |
| `reload` | requires running core and `active_backend == inbound.backend` (else `inbound.restart_required`); wraps in a config transaction; previous StartedAt read first; `Prepare`+check; Unix: `starting` + **SIGHUP** and wait for a *different* StartedAt; Windows: terminate + start; sync mode; `ready` | `lifecycle.go:320-468` |
| `check` | lifecycle lock; refuse if a config transaction exists; temp runtime dir; upgrade preview; offline `prepareRuntime`; `sing-box check` | `lifecycle.go:471-506` |
| `toggle` | `ready`→stop, `stopped/failed/""`→start, transitional → error (not exposed over HTTP) | `lifecycle.go:39-50`, `:74-83` |
| `status` | `service.ReadStatus`: recorded state + process scan; a recorded `starting/ready/stopping` (or `preparing` with PID) whose process is gone is reported as `failed` "sing-box 进程已退出" | `lifecycle.go:561-567`, `service/control.go:102-140` |

**Unexpected core exit.** The child is reaped by a goroutine (`service_process_unix.go:18-23`); the only action on
exit is telemetry (`lifecycle.go:214-230`, `:268-270`). There is **no automatic restart**; the state file keeps
`ready` and readers (`ReadStatus`, SSE `sync`) detect the missing PID and report `failed`
(`service/control.go:131-139`, `httpapi/events_core.go:157-170`).

**Failure handling.** `failServiceStart` terminates the child, removes the runtime config, writes `failed` with a
redacted message and logs with a stable code (`service.prepare_failed`, `service.config_invalid`,
`service.launch_failed`, `service.cgroup_failed`, `service.ready_failed`, `service.core_exit`,
`service.mode_sync_failed`, `service.state_write`) (`lifecycle.go:764-793`).

## 6. Config transactions and rollback

Used by every config write (`PUT /configs/*`, mode, nodes, subscriptions with runtime effect) and by reload.
Flow in `applyConfigLocked` (`src/netproxyd/internal/host/config.go:285-490`) and `config_transaction.go`:

1. Lock lifecycle (writes only) → recover any leftover transaction → lock config files in sorted order
   (`config.go:257-283`).
2. Read the current file inside the lock, check `revision` (SHA-256 of the current target content), merge a section
   edit into the full document (`config.go:158-199`, `:285-311`).
3. Write a candidate file next to the target; validate: inbound → strict parse + full `Prepare` + `sing-box check` in a
   temp dir; host config → `ParseModule`; sing-box config → full check in a temp tree with copied rules
   (`config.go:317-345`, `:524-545`, `:669-690`). `validate` stops here.
4. Decide runtime effect: none (Wi-Fi unchanged for host config, effective inbound unchanged), `reload`, `switch`
   (backend changed while running → stop, replace, start), or `mode` (host config with network policy)
   (`config.go:349-415`).
5. `beginConfigApply`: create `data/transactions/config/`, snapshot targets + `netproxy.json` + `runtime/config.json`,
   `journal.json` phase `prepared` (`config_transaction.go:84-150`).
6. Phases: [`switch_started`: stop] → rename candidate over target → `static_replaced` → [`mode_started`] →
   `reload_started` → reload/start → `committed`, then delete the directory (`config.go:416-490`).
7. Any failure → `rollbackConfigApply`: bounded (2×30 s + 2×10 s + 10 s) restore of snapshots, stop candidate core if
   it may have been affected, reload/start the old runtime snapshot if it was running, restore the previous mode,
   `rolled_back`, delete (`config_transaction.go:337-408`).
8. Forced kill during a transaction → phase `cleanup_failed` with boot id; recovery in the same boot refuses to
   auto-restart (`ErrForcedTermination`, "请重启设备后重试"); a new boot id allows recovery
   (`config_transaction.go:332-335`, `:361-367`).
9. Crash recovery: `recoverConfigApply` at host init, before start/reload/apply, and after stop
   (`lifecycle.go:119`, `:324`, `:98`, `:526`).

Catalog provider/meta pairs use their own journaled transaction (`models.md` §9.3).

## 7. Reset (`POST /service/reset`)

`Server.reset` (`src/netproxyd/internal/httpapi/server.go:214-244`) → `ResetData` (`cmd/netproxyd/main.go:120-133`) →
`resetHome` (`cmd/netproxyd/reset.go:33-77`):
1. If the API is on a non-default address, bind `127.0.0.1:9090` first (keep it until done) so the reset cannot
   leave the API unreachable (`reset.go:17-26`).
2. Pause the task loop (`process.go:88-92`).
3. `recoverReset`, create `Home/.reset`, build a fresh candidate Home (defaults; `auto_start=false`), verify it.
4. `StopForReset`: lifecycle lock + stop core (lock held until done) (`host/lifecycle.go:273-283`).
5. For `config`, `data`, `tmp`, `logs`, `cache`: move old into `.reset/`, move candidate's in (cache is dropped)
   (`reset.go:29-31`, `:65-75`).
6. Rename `.reset` → `.reset-done`; `recoverReset` then deletes `.reset-done`, StateRoot `subscriptions/`,
   `wifi_state`, `runtime/config.json`. If interrupted before the rename, `.reset/` is rolled back on next start
   (`reset.go:79-114`, `main.go:105`).
7. The API server shuts down (admission closed, SSE stopped) and the host loop re-reads the now-default API config,
   restarting with a new instance id (`server.go:231-243`, `main.go:248-281`).

## 8. Single-instance and cross-process locking

See `models.md` §9 for paths. Rules that `kited` must keep:
* One resident host per StateRoot (`daemon.pid.flock`); `stop` and the installer take the same lock.
* Lifecycle lock (`service.lock.flock`) serializes core start/stop/reload/check/config-apply and is also taken by
  `uninstall.sh` and the installer.
* Config locks are taken in sorted path order; catalog group lock before root lock; the installer uses non-blocking
  acquisition in the fixed order of `customize.sh:177-204` and aborts if anything is busy.
* Lock files are never unlinked (inode identity, `customize.sh:179`, `uninstall.sh:27`).

## 9. Android network events and Wi-Fi policy

* Watcher runs only when `netproxy.json wifi.enabled` (`worker/worker.go:168-195`).
* Event sources (Unix): generic netlink `nl80211` groups `mlme` and `config`, plus rtnetlink route/link/address
  subscriptions (`worker/network_events_unix.go:16-100`). Debounce 1 s, retry 30 s, per-command timeout 3 s,
  evaluation timeout 90 s (`worker/network.go:15-18`).
* State: `NetworkState{NetworkType (wifi|not_wifi|…), SSID, ActiveInterface}`; evaluation runs when the
  fingerprint changes (`network.go:53-67`). Active interface from policy-routing rules/tables
  (`network_route_unix.go:15-94`); SSID via nl80211 (`network_wifi_unix.go:16-…`).
* Policy (`host/network.go:121-139`): whitelist mode and SSID not listed, blacklist mode and SSID listed, or non-Wi-Fi
  with `proxy_on_non_wifi=false` ⇒ target `bypassed` with desired outbound mode `Direct`; else `proxying` with the
  configured mode. Wi-Fi with unreadable SSID ⇒ no decision.
* Apply (`host/network.go:159-292`): desired mode must exist in the core config's available modes
  (`mode.unavailable`); `Direct` requires direct routing (`network.direct_route_required`); if running and the DNS
  takeover parameters of the managed inbound differ (DNS bypass under Direct), reload the core; then set the runtime
  clash mode via the Service API; record `wifi_state` (`proxying|bypassed`).
* `GET /network/wifi` on Android runs `cmd wifi list-networks` (`worker/wifi_list_android.go:8-14`).

## 10. Vendor fixes — Google connectivity (`google_firewall*.go`)

`WatchGoogleConnectivity` runs in the Android resident host only while the module is active (no `disable`/`remove`
marker, executable present) (`src/netproxyd/internal/host/google_firewall.go:32-95`, `:222-230`):
* **RedMagic / nubia / ZTE** (`ro.product.brand`): one pass (1 min after boot): resolve exclusive UIDs of
  `com.google.android.gms` and `com.android.vending` for user 0 (GSF may share), then delete only rules of the exact
  shape `-A zte_fw_gms -m owner --uid-owner <uid> -j DROP|REJECT [--reject-with X]` from `iptables`/`ip6tables`
  filter table (`google_firewall.go:20`, `:105-138`, `:213-220`, `:232-275`).
* **ColorOS 16/17** (brand oneplus/oppo/realme and `ro.build.version.oplusrom` V16/V17): every minute (exponential
  back-off up to 15 min on repeated identical skip reasons), read-only probe of pinned vendor BPF maps
  `/sys/fs/bpf/map_oplus-netd_app_<kind>_socket_uid_limit_map` (verified to belong to
  `/sys/fs/bpf/prog_oplus-netd_skfilter_reject_<kind>_uid`); on a hit re-resolve UIDs (including clone user 999 with
  `type=profile.CLONE` parent 0), require foreground user 0, `secure google_restric_info=1`, and unset manual/monitor
  globals, then delete the UID entries (`google_firewall.go:113-170`, `:172-211`,
  `google_firewall_coloros_android.go:15-120`).
UID resolution uses `cmd package list packages --user <u> -U` (`inbound/applications.go:90-111`, `:141-150`).

## 11. Android helper DEX (`bin/android-platform.dex`)

Purpose: the only consumer is `GET /api/v1/apps` (app list with labels/icons, optional "domestic" heuristic)
(`src/netproxyd/internal/httpapi/apps.go:140-158`). It is **not** packaged into the manager APK (`AGENTS.md`
"项目边界").

Invocation (`src/netproxyd/internal/androidplatform/client.go:16-42`):
`/system/bin/app_process -Djava.class.path=<dex> -Djava.io.tmpdir=$TMPDIR /system/bin com.fanjv.netproxy.platform.Main`,
45 s timeout, stdout capped at 8 MiB, `WaitDelay` 1 s.

Protocol:
* **stdin**: one JSON object `{"operation":"apps","icon_cache":"<Home>/cache/android-icons","smart":true?}`
  (deterministic; `smart` omitted when false). Max 64 KiB. Unknown operation or presence of `user_id`/`size` → failure.
  Must run as uid 0 (`android-platform/src/main/java/com/fanjv/netproxy/platform/Main.java:38-72`).
* **stdout**: one line `{"schema":1,"ok":true,"code":"android.apps","message":"…","data":{"users":[…]}}`; on any
  error `{"schema":1,"ok":false,"code":"android.query_failed",...}` and exit code 1; never stack traces
  (`Main.java:41-72`).
* `data.users[]`: `{id, name, revision, apps:[{identifier, uid, label, system, version_code, last_update_time,
  icon_key, domestic?}]}`; apps sorted by package name; `revision` = SHA-256 of the apps JSON + resource
  configuration; icons rendered 128×128 PNG into `<icon_cache>/<sha256(user:pkg:version:lastUpdate:resources)>.png`
  (0600, atomic rename), stale icons deleted after a fully successful run (`Main.java:86-173`).
* Go-side decoding is strict (`RejectUnknownMembers`, schema 1, non-empty code): empty output + error →
  `android.unavailable`; invalid → `android.invalid_output`; `ok:false` or non-zero exit → `android.query_failed`
  with a fixed message (helper text is never forwarded) (`androidplatform/client.go:44-63`, tests `client_test.go`
  `TestDecodeResponse*`).
`kited` can keep invoking the same DEX unchanged.

## 12. What changes with concord

* Spawn/check/reload/stop of `bin/sing-box` (`lifecycle.go:605-647`, SIGHUP reload, SIGTERM/SIGKILL stop) are replaced
  by either concord engine calls in-process or a concord child process; see `core-coupling.md` and `concord-embed.md`.
* The "core instance identity" (`core_started_at_millis`) must be re-defined for concord (it feeds `service.json`, SSE
  epochs, `/policy-groups/select|delay`).
* The root-cgroup move (`host/cgroup.go`) protects a *separate* core process from the app freezer; with in-process
  embedding the host process itself must be in the root cgroup (decision for `kited`).

## Open questions

1. **Install mode "nodes"**: not present anywhere in `customize.sh`, Go or tests (only `preserve` and `fresh`,
   `customize.sh:47-55`, `:266`). Either it belongs to an older NetProxy version or to the fork's plans; needs the
   user's confirmation.
2. **Unexpected-exit policy**: netproxyd never restarts a crashed core. Whether `kited` should add auto-restart is a
   product decision (no source evidence for it).
3. **`upgradeCoreConfig`** migrates sing-box V9 field names (`host/config_upgrade.go`); with a concord config format this
   migration is obsolete, but a sing-box → concord config migration may be needed — not specified by any source.
4. **Desktop paths** (MSI/DEB/RPM, `last-stop`, `.upgrade-start`) are out of scope for Android-first `kited`.
