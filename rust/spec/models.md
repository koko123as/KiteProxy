# Persistent and transient data models

All paths derive from `paths.Layout` (`src/netproxyd/internal/paths/paths.go:11-174`). `kited` must keep this
layout bit-compatible so that an in-place upgrade (preserve install, see `lifecycle.md`) works with existing user
data, and so that the installer's shell locking (`src/packaging/android/customize.sh:177-204`) keeps matching.

## 1. Roots

| Root | Android | Linux | Windows | Override | Source |
|---|---|---|---|---|---|
| `InstallRoot` (read-only program) | `/data/adb/modules/netproxy` (= `dirname(dirname(executable))`) | same rule | same rule | — | `paths.go:24-33`, `:128-129` |
| `Home` (persistent) | `/data/adb/netproxy` | `/var/lib/netproxy` | `%ProgramData%\NetProxy` | `NETPROXY_HOME` (non-Windows) | `paths/roots_other.go:12-20`, `paths/roots_windows.go:10` |
| `StateRoot` (transient, per boot) | `/dev/netproxy` (tmpfs) | `/run/netproxy` | `Home\runtime\state` | `NETPROXY_STATE_DIR` (non-Windows) | `paths/roots_other.go:22-30`, `paths/roots_windows.go:11` |

`Home` must be a real directory (not a symlink / irregular file) (`src/netproxyd/cmd/netproxyd/initialize.go:28-35`).
On Android `TMPDIR` is set to `Home/tmp` (`cmd/netproxyd/main.go:55-59`).

## 2. Layout tree

```
InstallRoot/                         (module dir, replaced on update)
  bin/netproxyd                      paths.go:144   (→ kited)
  bin/sing-box                       paths.go:141   (→ concord, or absent if embedded)
  bin/android-platform.dex           paths.go:112
  defaults/                          paths.go:35    bundled default configs (§10)
  webroot/                           paths.go:36    static web panel
  module.prop, service.sh, action.sh, uninstall.sh, customize.sh
  .home/ , .home.pending/            install staging (lifecycle.md §Install)

Home/
  config/                            paths.go:39
    netproxy.json         (+ .lock)  paths.go:51       §3
    schema.json                      paths.go:54       §4
    singbox/                         paths.go:120
      config.json         (+ .lock)  paths.go:162      §6 (sing-box static config)
      inbound.json        (+ .lock)  paths.go:117      §5
      rules/, rules/remote/          paths.go:169-174  rule-set files
  data/                              paths.go:45
    catalog/                         paths.go:48       §7
      <group-id>/meta.json, provider.json
      staging/                       catalog/transaction.go:18   transactions + subscription locks
    .catalog.netproxy-<hex16>.lock   catalog/lock.go:64-78       catalog locks (§9)
    singbox/                         paths.go:58       sing-box working dir (created at init: initialize.go:46)
    transactions/config/             paths.go:56       config transaction (§8)
    usage.db                         paths.go:42       traffic aggregates (§11)
    telemetry/state.json             paths.go:132      telemetry (dropped)
  runtime/                           paths.go:123
    config.json                      paths.go:164-166  generated runtime config (core input)
    last-stop                        cmd/netproxyd/upgrade.go:13`, `:17-23 (desktop only)
  logs/                              paths.go:126
    service.log (+ rotations)        paths.go:147, logfile/logfile.go:35-43
    sing-box.log                     host/logs.go:66
  cache/android-icons/<key>.png      paths.go:114
  tmp/  (0700)                       paths.go:60-110   check-*/ and diagnostics-* temp files
  .reset/ , .reset-done              cmd/netproxyd/reset.go:33-114  reset staging
  .upgrade-start                     cmd/netproxyd/upgrade.go:13  (desktop only)

StateRoot/
  service.json                       paths.go:150      §12
  service.lock/pid , service.lock.flock   host/service_lock.go:28-74  lifecycle lock (§9)
  daemon.pid , daemon.pid.flock , daemon.pid.ready , daemon.pid.action.flock   §13
  subscriptions/<id>.progress.json , <id>.cancel   paths.go:156, subscription/update.go:218-240, :715-731
  wifi_state                         paths.go:159      §14
  telemetry.lock.flock               paths.go:135      (dropped, but the installer still flocks it: customize.sh:191-192)
```

## 3. `config/netproxy.json` — host configuration

Go type `config.HostConfig` (`src/netproxyd/internal/config/config.go:25-37`, `:87-93`); defaults
`DefaultModule()` (`config.go:102-108`); bundled default `src/defaults/config/netproxy.json`.

| Field | Type | Default | Validation | Source |
|---|---|---|---|---|
| `auto_start` | bool | `false` | — | `config.go:26` |
| `traffic_statistics` | bool | `true` | toggles `usage.db` aggregation live (`config.go:493-498` in host) | `config.go:27`, `:104` |
| `last_tailscale_control_url` | string, omitted when empty | `""` | empty or `https://host[:port]` (labels, ≤253 chars, IPv6 literal allowed) | `config.go:28`, `:209-234` |
| `api.listen` | string | `127.0.0.1:9090` | see `http-api.md` §1 | `config.go:34`, `:46-50` |
| `api.secret` | string | `NETPROXY` | empty or `^[A-Za-z0-9._~+/-]{8,256}$` | `config.go:35`, `:44`, `:51-53` |
| `api.allow_origins` | string[] | `[]` | `*` or origin with ≤1 `*` | `config.go:36`, `:54-62` |
| `wifi.enabled` | bool | `false` | — | `config.go:88` |
| `wifi.mode` | `"blacklist"`\|`"whitelist"` | `blacklist` | enum | `config.go:89`, `:186-188` |
| `wifi.blacklist`, `wifi.whitelist` | string[] | `[]` | each SSID 1–32 bytes UTF-8, no control chars, no duplicates | `config.go:90-91`, `:189-203`, `:245-250` |
| `wifi.proxy_on_non_wifi` | bool | `true` | — | `config.go:92` |

Parsing rules (`config.ParseModule`, `config.go:157-177`): any JSON `null` anywhere → error; unknown members
→ error; missing members take defaults. File must be a regular file with mode `0600`-style (no group/other bits)
on Unix (`config.go:142-155`). The API block alone is read by `LoadAPI` so a broken non-API field does not take
the management API down (`config.go:118-140`). Config targets exposing it: `netproxy`, `netproxy/{api,wifi,auto_start,traffic_statistics,last_tailscale_control_url}` (`host/config.go:55-58`, `:735`).

## 4. `config/schema.json` — data-format marker

`{"version":1}` (`src/defaults/config/schema.json`). Type `marker{version int}` read with
`RejectUnknownMembers`; `version < 1` invalid; `version != 1` → "unsupported" (`src/netproxyd/internal/configschema/schema.go:13-70`).
Created only on a fresh Home by copying the bundled file verbatim (`schema.go:20-30`, test
`schema_test.go:81-101`); an invalid marker is never replaced (`schema_test.go:103-120`). `netproxyd check`
fails if the marker is invalid (`cmd/netproxyd/main.go:64-68`). `kited` must accept exactly version 1 and refuse
others (a future format bump is a separate decision).

## 5. `config/singbox/inbound.json` — managed inbound

Go type `inbound.Config` (`src/netproxyd/internal/inbound/config.go:19-33`). Default (Android)
`src/defaults/inbound/android.json`; per-platform defaults `src/defaults/inbound/{android,linux,windows}.json`
selected by `host.DefaultConfig` (`src/netproxyd/internal/host/defaults.go:12-36`).

| Field | Type | Rule | Source |
|---|---|---|---|
| `backend` | `"ebpf"`\|`"tun"` (Windows: `tun`; Linux: both) | required | `inbound/config.go:99-103`, `:146-155` |
| `root_policy` | `"default"`\|`"include"`\|`"exclude"` (Android) | required | `config.go:156-158` |
| `app.enabled` | bool | required, non-null | `config.go:104-113` |
| `app.mode` | `"blacklist"`\|`"whitelist"` | required | `config.go:178-180` |
| `app.proxy_apps`, `app.bypass_apps` | string[] of `"<androidUserId>:<package>"` (desktop: process names) | each parsed by `ParsePackageRef`: user = decimal uint32, package = `[A-Za-z0-9._]+` | `config.go:181-187`, `inbound/applications.go:20-51` |
| `ebpf` | object: sing-box (reF1nd) `ebpf` inbound options + `type:"ebpf"`, `tag:"netproxy-in"` | strict native decode (`RejectUnknownMembers`), see below | `config.go:191-229`, `inbound/ebpf.go:13-71` |
| `tun` | object: sing-box `tun` inbound options + `type:"tun"`, `tag:"netproxy-in"` | strict native decode; legacy fields rejected (`stack`, `gso`, `inet4_address`, …) | `config.go:197-258`, `inbound/tun.go:9-27` |

All five top-level members are mandatory (`config.go:99-103`); unknown members rejected (`config.go:115`).
The `ebpf` / `tun` sections are **sing-box option structs embedded verbatim**
(`option.EBPFInboundOptions`, `option.TunInboundOptions`), so their field set is defined by the sing-box
reF1nd fork, not by NetProxy. Fields observed in NetProxy code and defaults:

* eBPF: `network`, `udp_timeout` (≥5 s), `tc_priority`, `fakeip_icmp` (`off|reply`),
  `local.{enabled, data_plane (socket_assign|cgroup), cgroup_path, dns_mode (hijack|respect_policy|off), ipv6,
  bypass_private_address, bypass_rule_set, include_uid, include_uid_range, exclude_uid, exclude_uid_range,
  bypass_port, bypass_port_range, include_android_user, include_package, exclude_package}`,
  `shared.{enabled, data_plane (packet_rewrite|socket_assign), dns_mode, interface[], ipv6,
  bypass_private_address, bypass_rule_set, bypass_port, bypass_port_range, include_mac_address, exclude_mac_address}`
  (`inbound/ebpf.go:13-71`, `src/defaults/inbound/android.json`).
* TUN: `interface_name`, `address[]` (required, unicast prefixes), `auto_route` (must be true), `auto_redirect`,
  `include_interface`, `dns_mode` (`disabled|native|hijack`), `udp_timeout` (≥0), `include_uid[_range]`,
  `exclude_uid[_range]`, `include_android_user`, `include_package`, `exclude_package` (`inbound/tun.go:9-27`, `inbound/config.go:286-296`).

Cross-field rules: `root_policy=include` with a non-empty `include_android_user` must contain user 0
(`config.go:301-306`); app filters vs native package filters conflict check (`inbound/filters.go:12-17`).
Config targets: `inbound`, `inbound/{backend,root_policy,app,ebpf,tun}` (`host/config.go:59-61`, `:737`).

## 6. `config/singbox/config.json` — static core configuration

This is a **sing-box configuration document** (user-editable) with 14 editable top-level sections:
`log, dns, ntp, certificate, certificate_providers, http_clients, network_namespaces, endpoints, inbounds,
outbounds, providers, route, services, experimental` (`src/netproxyd/internal/host/config.go:49-53`). Default:
`src/defaults/config/singbox/config.json`. NetProxy-specific constraints enforced before use
(`host/config.go:547-648`): `log.output` must be empty or `stderr`; static `inbounds` must not define
`ebpf`/`tun` or tag `netproxy-in`; with `backend=tun`, `route.auto_detect_interface` or `route.default_interface`
required; with TUN `auto_redirect`, no `default_mark`/`routing_mark` anywhere. The Service API must be declared as
`services[]` entry `type:"api"` on loopback with a non-empty secret and no TLS
(`src/netproxyd/internal/serviceapi/runtime.go:23-90`). **This file's schema is the main migration problem for
concord** (Clash YAML); see `core-coupling.md`.

## 7. Catalog (`data/catalog/<id>/`)

A group directory name is the group id: `^[A-Za-z0-9][A-Za-z0-9._-]*$`, ≠ `staging`, no `..`
(`src/netproxyd/internal/catalog/catalog.go:25-37`). Each group holds exactly two files written together by a
journaled transaction (§9.3).

### 7.1 `meta.json`

Go type `catalog.Metadata` (`src/netproxyd/internal/catalog/metadata.go:26-63`); written with
`json.Deterministic(true)` + 2-space indent, mode 0600 (`metadata.go:110-122`). Bundled default group
`src/defaults/data/catalog/default/meta.json`.

| Field | Type | Notes |
|---|---|---|
| `schema` | int | 1 |
| `id`, `name` | string | `id` falls back to dir name if empty (`metadata.go:89-91`) |
| `type` | string | `local` \| `subscription` (default group is `local`; subscription-only routes check `type == "subscription"`, `httpapi/catalog.go:126-128`) |
| `url`, `user_agent`, `hwid` | string | **secrets** (subscription credentials) |
| `custom_headers` | map<string,string> | secret |
| `auto_update` | bool | |
| `update_interval` | int64 seconds | default 24 h, minimum 15 min (`metadata.go:19-22`) |
| `interval_source` | string | `default` \| `user` \| (server header) |
| `update_via_proxy` | string | e.g. `auto` |
| `include`, `exclude` | string | node name filters |
| `allow_insecure` | bool | |
| `timeout` | int64 seconds | download timeout, default 60 |
| `usage` | raw JSON or `null` | subscription-userinfo quota (`fetch.Usage`, `src/netproxyd/internal/fetch/fetch.go:67-72`) |
| `node_count`, `revision` | int / int64 | |
| `etag`, `last_modified` | string | HTTP cache validators |
| `profile_title`, `profile_web_page_url`, `content_disposition`, `file_name` | string | from response headers |
| `last_status_code` | int | |
| `last_diagnostics` | `provider.Diagnostic[]` `{index?, source?, code, message}` | `provider/document.go:29-34` |
| `last_attempt_at`, `last_success_at`, `next_update_at` | string (formatted time) | |
| `next_update_epoch` | int64 | |
| `last_error` | string | |
| `runtime_sync_pending` | bool | update persisted but core not yet reloaded |
| `runtime_sync_state` | string | |
| `created_at`, `updated_at` | string | |

Over the API only `GroupSummary` (`catalog.go:39-58`) and the editor subset `groupSettings`
(`httpapi/catalog.go:136-151`) are exposed; the API names the interval `update_interval_seconds` and the timeout
`download_timeout_seconds` while the file uses `update_interval` / `timeout`.

### 7.2 `provider.json`

Go type `provider.Document` (`src/netproxyd/internal/provider/document.go:24-27`):
`{"outbounds":[<sing-box outbound>...], "endpoints"?:[<sing-box endpoint>...]}` — i.e. **sing-box outbound JSON**
parsed by sing-box's `providerparser.ParseBoxSubscription` (`document.go:48-59`). Node summaries
(`NodeSummary{tag, protocol, server?, port?}`, `document.go:41-46`) are derived from it. The default group ships
`{"outbounds":[]}`. Node add/edit/import accept share links / Clash / JSON and convert to this format
(`src/netproxyd/internal/convert/convert.go`, see `core-coupling.md`).

### 7.3 Subscription progress (StateRoot)

* `subscriptions/<id>.progress.json`: `{"schema":1,"group_id","stage","message","updated_at"}` deterministic JSON +
  `\n` (`src/netproxyd/internal/subscription/update.go:715-731`); surfaced verbatim as `GroupSummary.progress`
  (`catalog/summary.go:49-72`).
* `subscriptions/<id>.cancel`: content `1\n`, written only while the update lock is held and ready
  (`update.go:218-240`).
* Update lock: `data/catalog/staging/locks/<id>.lock` (`update.go:226`).

## 8. Config transaction `data/transactions/config/`

Directory existence = transaction in progress (`src/netproxyd/internal/host/config_transaction.go:84-99`).
`journal.json` (`configApplyJournal`, `config_transaction.go:33-45`):

| Field | Type | Meaning |
|---|---|---|
| `version` | int | must be 2 (`:316`) |
| `phase` | string | `prepared` → [`switch_started`] → `static_replaced` → [`mode_started`] → [`reload_started`] → `committed`; or `rolled_back`; `cleanup_failed` (`config.go:416-489` in host, `config_transaction.go:191-246`, `:332-335`) |
| `static[]` | `{path, backup?, exists, mode?}` | snapshots of the edited file and `netproxy.json` (`:126-134`, `:26-31`) |
| `runtime[]` | same | snapshot of `runtime/config.json` (`:135-140`) |
| `catalog[]` | same, optional | catalog files touched |
| `was_running` | bool | core running at begin (`:107`) |
| `keep_stopped` | bool, optional | a stop happened during the transaction; recovery must not restart (`:282-303`) |
| `backend` | string | backend of the running instance (`:118-125`) |
| `action` | `none`\|`reload`\|`switch`\|`mode` | runtime action planned |
| `boot_id` | string | `/proc/sys/kernel/random/boot_id` (`:327-330`) |
| `mode` | string, optional | previous runtime outbound mode |

Recovery semantics are in `lifecycle.md` §5.

## 9. Locks

All OS locks are `flock(LOCK_EX|LOCK_NB)` on a file opened `O_CREATE|O_RDWR 0600`; waiting acquirers poll every
25 ms honouring cancellation (`src/netproxyd/internal/processlock/lock.go:22-65`, `lock_unix.go:14-27`).
Lock files are never deleted (inode identity matters, `customize.sh:179`, `uninstall.sh:27`).

| Lock | Path | Holder / purpose | Source |
|---|---|---|---|
| Host (single instance) | `StateRoot/daemon.pid.flock` | the resident host process | `cmd/netproxyd/main.go:73`, `initialize.go:115`, `worker` |
| Module action | `StateRoot/daemon.pid.action.flock` | `action.sh` invocation (one at a time) | `cmd/netproxyd/action.go:41-48` |
| Lifecycle | `StateRoot/service.lock.flock` + marker dir `StateRoot/service.lock/pid` | start/stop/reload/config apply | `host/service_lock.go:28-74` |
| Config file | `<file>.lock` next to `netproxy.json`, `config.json`, `inbound.json` | config read-modify-write; acquired in sorted path order | `config/config.go:257-263`, `host/config_transaction.go:57-82` |
| Catalog root | `data/.catalog.netproxy-<hex(sha256(absRoot+"\0root"))[:8]>.lock` | any catalog read/commit; runs recovery | `catalog/lock.go:14-17`, `:40-50`, `:64-78` |
| Catalog group | same scheme with scope `group-<id>` | long per-group ops; **group lock before root lock** | `catalog/lock.go:19-38` |
| Subscription update | `data/catalog/staging/locks/<id>.lock` | active download | `subscription/update.go:226` |
| Telemetry | `StateRoot/telemetry.lock.flock` | telemetry (dropped) — installer still takes it | `paths.go:135`, `customize.sh:191-192` |

Installer lock order (must stay compatible): `service.lock.flock` → `netproxy.json.lock` → `config.json.lock` →
`inbound.json.lock` → `telemetry.lock.flock` → catalog group locks → catalog root lock, all non-blocking
(`src/packaging/android/customize.sh:177-204`). `uninstall.sh` takes `daemon.pid.flock` then `service.lock.flock`
(`uninstall.sh:14-17`).

### 9.3 Catalog pair transaction

`data/catalog/staging/catalog-XXXX/` with `target` (group dir + `\n`), `journal` (lines `begin`,`provider`,`meta`,
then `commit` or `rolled_back`), new `provider.json`/`meta.json`, and `*.bak` of the old files. Order: write+fsync
all, move old → `.bak`, install new, append `commit`. Recovery on every root-lock acquisition: committed → cleanup;
otherwise rollback; journal missing/incomplete → discard (`src/netproxyd/internal/catalog/transaction.go:18-21`,
`:49-157`; `lock.go:40-50`).

## 10. Bundled defaults (`InstallRoot/defaults/`)

`config/schema.json`, `config/netproxy.json`, `config/singbox/config.json`, `inbound/{android,linux,windows}.json`,
`data/catalog/default/{meta,provider}.json`, `rules/remote/**` (`.srs` sing-box binary rule-sets and one `.json`)
(`src/defaults/`, required by `customize.sh:85-94`). Used for fresh Home (`cmd/netproxyd/initialize.go:39-107`)
and single-target reset (`httpapi/configs.go:70-77`, `host/defaults.go:12-36`).

## 11. `data/usage.db` — traffic aggregates

bbolt database (`github.com/sagernet/bbolt`), mode 0600, open timeout 1 s (`src/netproxyd/internal/activity/history.go:45-66`).
* One bucket per local day, name `YYYY-MM-DD` (`history.go:101`, `:151`).
* Key: JSON of `dimensions{Hour int, Direct bool, App, Domain, Node string}` (Go field names, no tags →
  `{"Hour":..,"Direct":..,"App":..,"Domain":..,"Node":..}`) (`history.go:32-36`, `:155-157`).
* Value: 16 bytes, little-endian `uint64 upload` ‖ `uint64 download` (`history.go:130-135`, `:169-171`).
* Per-day cardinality cap 8192 (bucket sequence); overflow folds into `{Hour,Direct}` only (`history.go:17`, `:101-104`, `:160-166`).
* Retention: buckets older than the 1st of the month two months back are pruned (`history.go:108-128`).
* Flushed every minute and on shutdown (`activity/monitor.go:145-160`, `httpapi/server.go:201-205`).
Only aggregates are stored, never per-connection detail (`paths.go:41`).

## 12. `StateRoot/service.json` — recorded service state

Go type `service.RecordedState` (`src/netproxyd/internal/service/state.go:9-19`), written atomically
(temp + rename, no fsync — volatile) with deterministic JSON (`host/state.go:33-80`).

| Field | Type | Notes |
|---|---|---|
| `schema` | int | 1 |
| `state` | `stopped`\|`preparing`\|`starting`\|`ready`\|`stopping`\|`failed` | `state.go:40-47` |
| `pid` | int64 ≥ 0 | core PID |
| `started_at`, `ready_at` | int64 (Unix s) | ≥ 0 |
| `error` | string | last error message |
| `updated_at` | int64 (Unix s) | |
| `active_backend` | `ebpf`\|`tun`\|`""` | only set with `ready` (`host/state.go:50-56`) |
| `core_started_at_millis` | int64 | core instance identity (Service API `GetStartedAt`), only with `ready` |

Missing file ⇒ `{schema:1,state:"stopped"}` (`state.go:21-26`). Invalid state or negative PID ⇒ error.

## 13. Host PID / ready files

* `StateRoot/daemon.pid` — resident host PID (removed by `stop`, `cmd/netproxyd/main.go:69-81`).
* `StateRoot/daemon.pid.ready` — written by the API server after `listen()` with its PID (`httpapi/server.go:151-158`);
  the installer waits until `daemon.pid.ready == daemon.pid` (`customize.sh:119-128`); `worker.HostReady` is used by
  `action.sh` mode (`cmd/netproxyd/action.go:62`, `:113`).

## 14. `StateRoot/wifi_state`

Single token `proxying` or `bypassed` + `\n` (atomic write), anything else read as empty
(`src/netproxyd/internal/host/network.go:310-344`). Records the last Wi-Fi policy decision.

## 15. Logs

* `logs/service.log`: one line per entry
  `[YYYY-MM-DD HH:MM:SS] [LEVEL] [component] [event] [result] [error_code] message` with LEVEL ∈
  DEBUG/INFO/WARN/ERROR, tokens restricted to `[a-z0-9._-]`, message redacted (`src/netproxyd/internal/logfile/logfile.go:24-33`, `:91-108`).
  Rotation at 4 MiB, 2 backups; reads capped at 2 MiB (`logfile.go:35-43`). The shell installer writes the same format
  (`customize.sh:225-233`).
* `logs/sing-box.log`: core stderr (`host/logs.go:66`; `log.output` must be stderr, `host/config.go:556-563`).
* API `GET /logs` returns `LogSnapshot` (`host/logs.go:58-62`) with parsed `Entry` objects.

## 16. `runtime/config.json`

Generated by `host.Prepare` from static config + catalog providers + managed inbound + network/mode evaluation
(`src/netproxyd/internal/host/app.go:102-…`); read-only over the API as target `runtime/config.json`
(`host/config.go:93-101`, `:745-747`); Tailscale `auth_key` blanked on read (`config.go:115-121`). Also the source
of the Service API endpoint (`serviceapi.Runtime{Config: runtime/config.json}`, `host/app.go:77`).

## Open questions

1. `option.EBPFInboundOptions` / `option.TunInboundOptions` field sets live in the reF1nd sing-box module
   (`go.mod` replace `github.com/reF1nd/sing-box v1.15.0-beta.6-reF1nd`), not vendored in this repo. The full list of
   accepted members of `inbound.json.ebpf`/`.tun` must be taken from that module's `option/` package before `kited`
   can validate `inbound.json` strictly (current code uses `RejectUnknownMembers`).
2. Whether `kited` keeps `config/singbox/config.json` (sing-box schema) as the user's static config, or migrates to a
   concord/Clash YAML file, is a product decision; it changes `/configs` targets and the manager's config editor
   (which ships a sing-box JSON schema validator, `src/manager/shared/src/androidHostTest/.../SingBoxSchemaValidatorTest.kt`).
3. Telemetry state/lock: dropping them is safe for the API, but `customize.sh:191-192` flocks
   `telemetry.lock.flock`; the file will simply be created and unused unless the installer is changed.
