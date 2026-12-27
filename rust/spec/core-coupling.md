# Core coupling: what netproxyd needs from sing-box, and the concord equivalent

Baselines and citation rules: see [`README.md`](README.md). KiteProxy paths are relative to
the repo root and abbreviated under `src/netproxyd/internal/` as `internal/…`; concord paths
carry the `concord:` prefix.

## 0. Summary (read this first)

1. **Config model mismatch is the dominant gap.** netproxyd's core input is a *native
   sing-box JSON* document (`sing-box/config.json`) that the user edits, onto which netproxyd
   appends managed `inbounds` and `providers` (`internal/host/effective_config.go:16-51`).
   concord reads *mihomo (Clash.Meta) YAML profiles*
   (`concord:docs/compatibility.md:1-7`). There is no sing-box JSON reader in concord. Every
   item in §2–§5 that touches the core config therefore needs either (a) a sing-box-JSON →
   mihomo-profile translator inside `kited`, or (b) a change of the user-facing config model
   to mihomo YAML (which changes the `/configs` routes of `http-api.md`). This is the first
   open question (Q-CC-1).
2. **Live control** (sing-box gRPC-web "Service API", §1) maps well onto concord's in-process
   `ControlService` (`concord:crates/proto/src/registry.rs:125-213`, implemented for
   `Control` at `concord:crates/api/src/control.rs:324`). Missing: a core-instance identity
   (`GetStartedAt`), free-form mode names, string connection ids.
3. **Inbound:** concord has **no eBPF inbound** (no `ebpf` anywhere in `concord:crates`
   except a Go `go.sum`). TUN exists; on Android targets the core cannot create the TUN
   itself (see §5.2), and `include-uid-range`/`exclude-uid-range` are ignored
   (`concord:crates/config/src/tun.rs:293-301`), which breaks netproxyd's empty-whitelist
   encoding (`internal/inbound/runtime.go:174-177,203-206`).

## 1. sing-box Service API (gRPC-web) → concord `ControlService`

netproxyd's client is a hand-written protobuf/gRPC-web client
(`internal/serviceapi/client.go:20-33`, methods at `:178-342`, `connections.go:41-60`,
`tailscale.go:44,143`). The endpoint (address, secret, Tailscale control URL) is read from
`services[type=api]` / `endpoints[type=tailscale]` of the generated runtime config
(`internal/serviceapi/runtime.go:23-90`). `minimumAPIVersion = 1` (`client.go:32`).

In concord the equivalent surface is the `ControlService` trait, a JSON-RPC-style method
registry (`concord:crates/proto/src/registry.rs:122-213`), callable in-process on
`concord_api::Control` (`concord:crates/api/src/control.rs:324`) — no network hop, no secret.

| sing-box method (client.go const) | netproxyd caller(s) | Purpose | concord equivalent |
|---|---|---|---|
| `GetVersion` (`client.go:21`, `:201`) | `Ready` (`client.go:178-199`) ← `host/lifecycle.go:661`, `httpapi/activity.go:43`, `httpapi/events_core.go:176` | API-version gate (`api_version >= 1`) | `core.hello` → `HelloResult` (`registry.rs:125`, `concord:crates/proto/src/types/config.rs:55`). In-process the version is a compile-time constant, so the gate becomes a build-time check. |
| `GetStartedAt` (`client.go:22`, `:209`) | `Ready` (above); `service/control.go:316`; `service/policy.go:340` | **Core instance identity**: readiness (`>0`, `client.go:194-196`), restart detection (`host/lifecycle.go:697-701` compares with previous value), policy-cache keying | **No equivalent.** `EngineStatus` has only `state`, `kind`, `faults` (`concord:crates/proto/src/types/live.rs:364-372`); `EngineState` = created/initialized/configured/running/failed (`live.rs:473-480`). `kited` must mint its own instance id (e.g. wall-clock ms at each successful `engine.start`/reload) and expose it wherever `started_at` is surfaced (`events-sse.md` epochs). |
| `SubscribeStatus` (`client.go:23`, `:217`, `:235`) | `service/control.go:324` (one shot); `httpapi/events_core.go:222` (stream, 1 s) | memory, goroutines, connections in/out, up/down rate, totals | `traffic.watch` → `Traffic{up,down,total_up,total_down}` (`registry.rs:168`, `live.rs:24-29`); memory/connection counts via `core.stats` → `CoreStats` (`registry.rs:128`, `concord:crates/proto/src/types/stats.rs:29`). `goroutines` has no meaning (no Go runtime) — field must be faked/dropped (Q-CC-4). |
| `GetClashModeStatus` (`client.go:24`, `:248`) | `service/control.go:230,287,321` | available modes + current | `config.general` → `GeneralState.mode: TunnelMode` (`registry.rs:136`, `concord:crates/proto/src/types/state.rs:25-39`). "available" is fixed: `TunnelMode` = `rule`/`global`/`direct`, lowercase (`concord:crates/proto/src/types/common.rs:111-118`). |
| `SubscribeClashMode` (`client.go:25`, `:257`) | `httpapi/events_core.go:232` | mode change stream | `events.watch` (`registry.rs:184`) — CoreEvent stream; exact mode-change event variant not verified (Q-CC-5). |
| `SetClashMode` (`client.go:26`, `:279`) | `service/control.go:227` (then re-reads at `:230` to detect silent rejection) | set runtime mode | `config.patch` with `mode` (`registry.rs:135`, `concord:crates/proto/src/types/config.rs:235,254`). |
| `SelectOutbound` (`client.go:27`, `:283`) | `service/policy.go:287` | pick member in selector | `proxy.select{group, proxy}` → `ProxySelectResult{changed,…}` (`registry.rs:144`, `concord:crates/proto/src/types/proxy.rs:61-70`). |
| `URLTest` (`client.go:28`, `:287`) | `service/policy.go:268` | delay-test a group | `delay.run{proxies,url,timeout,concurrency,expected}` stream (`registry.rs:149`, `proxy.rs:133-147`) or per node `delay.test` (`registry.rs:148`, `proxy.rs:114-130`; value −1 timeout, −2 failure). sing-box URLTest stores results in the group snapshot (`GroupItem.url_test_delay`, `client.go:95-101`); in concord results come back on the call/stream and in `proxy.states` (`registry.rs:146`) — mapping to be confirmed (Q-CC-6). |
| `SubscribeGroups` (`client.go:29`, `:295`, `:312`) | `service/policy.go:314`; `httpapi/events_core.go:227` | groups with items, selected, delays | `proxy.groups` / `proxy.watch` → `ProxyGroups{order,groups,nodes}` + `ProxyDelta` (`registry.rs:142-143`, `proxy.rs:36-56`; `GroupInfo` fields `name,kind,now,all,test_url,expected_status,fixed,hidden`). sing-box-only fields with no source: `expanded`, `configured_default`, `unavailable_providers` (`client.go:103-112`) — Q-CC-7. |
| `SubscribeOutbounds` (`client.go:30`, `:326`) | `worker/worker.go:570` (verifies a just-committed provider's nodes are live) | registered outbounds snapshot | `proxy.groups().nodes` or `provider.get` (`registry.rs:158`). |
| `CloseAllConnections` (`client.go:31`, `:291`) | `service/control.go:248` (after mode change); `httpapi/activity.go:68` | | `connection.close{all:true}` (`registry.rs:174`, `live.rs:247-254`). |
| `CloseConnection` (`connections.go:41-43`) | `httpapi/activity.go:66` (`DELETE /api/v1/connections/{id}`) | close one by **string id** (`Connection.ID string`, `connections.go:11-12`) | `connection.close{ids:[u64]}` — ids are **u64** (`live.rs:87-88`, `:247-249`). `kited` must either expose integers (API change) or keep a string↔u64 map (Q-CC-3). |
| `SubscribeConnections` (`connections.go:45-60`) | `activity/monitor.go:130` (activity history, usage) | connection snapshots/deltas | `connection.watch` → `ConnectionSnapshot`/`ConnectionDelta` (`registry.rs:173`); `ConnectionInfo` fields `live.rs:87-140` (has `uid`, `process`, `inbound_*`, no `app` package name, no `chain` verified). Per-app usage could alternatively use `usage.take`/`usage.ack` (`registry.rs:170-171`, `live.rs:31-40`, 15-minute slots). |
| `SubscribeTailscaleStatus` (`tailscale.go:44-103`) | `host/tailscale.go:47`; `httpapi/tailscale.go:44` | Tailscale endpoint state, login URL, devices | `mesh.status` / `mesh.watch` (`registry.rs:192-193`), param `MeshParams{network}` (`concord:crates/proto/src/types/mesh.rs:51-53`). Requires the `tsnet` Go library (see `concord-embed.md`). |
| `TailscaleLogout` / `TailscaleReauthenticate` (`tailscale.go:143-150`) | `httpapi/tailscale.go:51` | | `mesh.logout` / `mesh.login` (`registry.rs:195-196`). |

### 1.1 Process-level coupling (not Service API)

| netproxyd use | Source | concord equivalent |
|---|---|---|
| Spawn core: `sing-box run --disable-color -c <runtime/config.json>` | `internal/host/lifecycle.go:614` | In-process: `core.init(home)` → `config.apply` → `engine.start` (`registry.rs:126,134,187`); see `concord-embed.md`. |
| Validate: `sing-box check --disable-color -c …` on a temp tree | `internal/host/lifecycle.go:622-626`, `internal/host/config.go:669-690` | `config.validate{profile}` → `ConfigValidateResult{issues}` (`registry.rs:137`, `concord:crates/proto/src/types/config.rs:288-294`). Validates a **mihomo** profile only. |
| Reload: `SIGHUP` to core pid; Windows must restart | `internal/host/service_process_unix.go:27`, `service_process_windows.go:19` | `config.apply` again (Serial, `registry.rs:134`); the desktop binary also maps SIGHUP to a reload (`concord-embed.md`). |
| Stop: SIGTERM, then SIGKILL | `service_process_unix.go:31,35`, `host/lifecycle.go:739` | `engine.stop` (`registry.rs:188`); in-process there is no pid to kill — a wedged engine cannot be SIGKILLed without killing `kited` (Q-CC-8). |
| Core log file `logs/sing-box.log` | `internal/host/logs.go:66` | `log.watch` stream (`registry.rs:181`); `kited` must write the file itself if the `core` log kind is kept. |
| Readiness probe loop: 200 ms ticks, process-alive check, `startedAt != previous` | `internal/host/lifecycle.go:672-705` | `engine.state` stream (`registry.rs:185`) reaching `running`; identity from `kited` (row `GetStartedAt`). |

## 2. Config generation: catalog / provider / convert / sharelink → outbounds

| netproxyd piece | What it does with sing-box types | concord equivalent |
|---|---|---|
| `internal/provider/document.go:24-27` `Document{Outbounds []option.Outbound, Endpoints []option.Endpoint}`; parse via `providerparser.ParseBoxSubscription` (`:48-59`) | node documents in sing-box option JSON, stored per catalog group | concord nodes are mihomo `proxies:` entries (YAML/JSON maps). `validate.proxies{proxies:[Json]}` (`registry.rs:151`) validates them. **No sing-box option reader** — Q-CC-1. |
| Accepted outbound types (`internal/provider/context.go:13-31`): anytls, http, hysteria, hysteria2, naive, shadowsocks, shadowtls, snell, socks, ssh, tor, trojan, tuic, vless, vmess; runtime adds direct, block, selector, urltest (`:89-111`) | | Most exist in concord as mihomo types; `naive` is a concord extension (`concord:docs/compatibility.md:931-956`); unsupported list `compatibility.md:361-402`. `tor` not verified (Q-CC-9). |
| `internal/catalog/catalog.go:377-395` `runtimeProviders`: each catalog group becomes `option.Provider{type: local, tag: <group name>, path, health_check{url: https://www.gstatic.com/generate_204, interval 10m, timeout 5s}}` (reF1nd-fork `providers` section) | | mihomo `proxy-providers` of `type: file` with `health-check` (concord supports providers: `provider.list/get/update/sideLoad/healthCheck`, `registry.rs:157-161`; `override.override-expr` unsupported, `compatibility.md:367-368`). File content must be mihomo `proxies:` YAML, not sing-box JSON. |
| `internal/convert/convert.go:32-140`: link / sing-box JSON / SIP008 / Clash YAML / base64 raw → `provider.ParseResult` | import of subscriptions and pasted links | `convert.subscription{profile}` → `ProxyList{proxies:[Json]}` and `convert.decodeLinks` (`registry.rs:153,155`, `proxy.rs:161-167`). Output is mihomo-shaped. sing-box JSON and SIP008 input support not verified (Q-CC-10). |
| `internal/sharelink/export.go:28-108` `Export`: sing-box outbound → share link (vmess etc.) | `/nodes/…/share` style routes (see `http-api.md`) | `convert.encodeLinks{proxies}` → `LinkList` (`registry.rs:154`, `proxy.rs:169-175`); share-link code in `concord:crates/config/src/share_link/`. |
| `internal/host/catalog_runtime.go:94-141,271-324` provider namespace / reference validation against native tags | guards user config referencing providers | must be reimplemented in `kited` against whichever config model is chosen. |

## 3. Policy groups

| netproxyd | concord |
|---|---|
| Static groups read from config (`internal/service/policy.go:165-172` builds `Group{tag,type,items}` from selector/urltest outbounds) + live overlay from `SubscribeGroups` (`policy.go:313-330`). | `proxy.groups` already merges config and live state (`proxy.rs:36-40`). Group kinds are mihomo's (`select`, `url-test`, `fallback`, `load-balance`, `smart`; `relay` unsupported, `compatibility.md:376`). |
| Select → verify the member is now selected (`policy.go:258-298`). | `ProxySelectResult.changed` (`proxy.rs:66-70`). |
| Persisted selection: sing-box `cache_file` (not managed by netproxyd code — not verified, Q-CC-11). | concord persists selections in `selected.bin` in its home (`compatibility.md:242`), and `ApplySetup.selection` can seed them on apply (`concord:crates/proto/src/types/config.rs:136-145`). |

## 4. Routing, DNS and `default_mode`

| netproxyd | concord |
|---|---|
| Default mode lives in sing-box `experimental.clash_api.default_mode`; absent → `"Rule"` (`internal/config/mode.go:48-51`). Available modes = sing-box `clashmode.CalculateModeList` over `clash_mode` values in route and DNS rules, plus the default (`mode.go:52-61`) — i.e. **free-form, user-defined mode names**, capitalised (`"Direct"` compared literally at `internal/host/app.go:139`). | Profile key `mode` (`concord:crates/config/src/general.rs:95,213-214`), live via `config.patch{mode}`; only `rule`/`global`/`direct` (`common.rs:113-118`). Custom modes have no equivalent (Q-CC-2). |
| `ApplyMode` persists default mode in the config file then sets runtime mode (`internal/host/mode.go:22-70`, `replaceDefaultMode` `:72`). | `kited` would rewrite the profile `mode:` key, then `config.patch`. |
| Direct-mode DNS bypass rewrites inbound config (`internal/host/app.go:139-145`, `internal/inbound/runtime.go:53-80`). | concord TUN `dns-hijack`; with `auto-route` concord always takes over DNS (`concord:crates/config/src/tun.rs:303-307`). |
| Desktop app policy injected as a `logical` route rule with `process_name` → direct (`internal/host/effective_config.go:93-150`). | mihomo `PROCESS-NAME` rules exist (`concord:crates/config/src/rule.rs:122`). |
| Bundled remote rule-set paths remapped (`effective_config.go:54-90`). | mihomo `rule-providers`; `path-in-bundle` unsupported (`compatibility.md:369-371`). |
| Route-group rename/delete protection (`internal/host/route_groups.go:10-59`). | to reimplement in `kited`. |
| Android network change: netproxyd reacts to Android network events (see `lifecycle.md`). | `network.update{dns_servers, interface_changed}` (`registry.rs:176`, `live.rs:407-414`), `network.reset` (`registry.rs:175`). Note concord's Linux build reads `/etc/resolv.conf` for system DNS (`concord:crates/platform/src/netinfo/mod.rs:60`), absent on Android — `kited` must push `dns_servers`. |

## 5. Inbound: TUN / eBPF and app policy

### 5.1 What netproxyd generates

* Backend `ebpf` or `tun` (`internal/inbound/config.go:146-160`); eBPF on Android and Linux,
  TUN on all (`config.go:148`). Native sing-box `option.EBPFInboundOptions` /
  `option.TunInboundOptions` with tag `inbound.Tag` (`config.go:191-201`; built in
  `internal/inbound/runtime.go:150-227`).
* TUN requires `auto_route`, ≥1 unicast `address`, `dns_mode ∈ {disabled,native,hijack}`
  (`internal/inbound/tun.go:9-27`) — `dns_mode` is a reF1nd-fork field.
* **App policy on Android is resolved by netproxyd itself**: package names → UIDs via the
  package manager (`internal/inbound/applications.go:82-150`); whitelist appends to
  `include_uid`, blacklist to `exclude_uid`; an *empty* whitelist is encoded as
  `exclude_uid_range: ["0:4294967294"]` (`runtime.go:170-180`, `:200-209`). Root policy
  requires `include_android_user` to contain 0 (`config.go:301-305`, `runtime.go:183,211`).
  Native `include_package` in the user's tun/ebpf JSON is passed through to sing-box.
* Desktop: process-name policy via route rule (§4).

### 5.2 concord

| Item | concord | Consequence |
|---|---|---|
| eBPF inbound | none | Backend `ebpf` must be dropped or hidden (manager side: `manager-usage.md`). |
| TUN device creation on `target_os = "android"` | `TunDevice::create` returns `Unsupported: "the host's VPN service creates the interface; adopt its descriptor"` (`concord:crates/tun/src/device/hosted.rs:14-20`, selected at `concord:crates/tun/src/device/mod.rs:27-37`). `TunSource::Inherited{handle}` lets a host pass an fd (`concord:crates/proto/src/types/live.rs:485-493`). | With an `*-linux-android` build, `kited` must open `/dev/tun`, configure address/routes/ip rules itself and hand the fd over. |
| TUN on `linux_host` (`target_os=linux`, not ohos: `concord:crates/tun/build.rs:5-8`) | core creates device and routes (`device/created.rs`, `concord:crates/tun/src/route/linux.rs`) | A `*-linux-musl` build run on Android gets self-managed TUN + auto-route (see `concord-embed.md`). |
| `include-uid` / `exclude-uid` | honoured (`concord:crates/config/src/tun.rs:32-33,389-390`) | maps netproxyd's resolved UIDs. |
| `include-uid-range` / `exclude-uid-range` | **ignored with a warning** (`tun.rs:293-301`) | netproxyd's empty-whitelist encoding and any user ranges break; `kited` must expand ranges or use another mechanism (Q-CC-12). |
| `include-package`, `exclude-package`, `include-android-user` | ignored, "an app that embeds the core picks the apps itself" (`tun.rs:281-285`) | netproxyd already resolves packages to UIDs, so only pass-through of native `include_package` and the multi-user (`include_android_user`) policy are lost; `kited` must convert users to UID ranges (u×100000…) — but ranges are ignored (above). |
| `auto-redirect` (nftables) | only when `platform == Linux` (`tun.rs:316`, `:413`); Android is a distinct platform (`concord:crates/config/src/proxy/parse.rs:97`) | not available on an Android build; on a musl build the platform is Linux. |
| `UID` rule type | only on Linux/Android builds (`parse.rs:92-99`), error text `concord:crates/config/src/profile/rules.rs:168-170` | OK on both candidate targets. |
| TProxy/redir listeners | disabled only on iOS/HarmonyOS (`concord:docs/compatibility.md:224-226`); TProxy listener kind exists (`concord:crates/inbound/src/lib.rs:36,45`) | A transparent-proxy backend (iptables TPROXY) is a possible replacement for eBPF (design decision, Q-CC-13). |

## 6. External controller (Clash REST)

concord can additionally serve the Clash REST/WebSocket API (`concord:crates/controller/src/routes.rs:37-90`;
behaviour `concord:docs/compatibility.md:307-325`). It is **off unless the profile sets
`external-controller`** (default empty string, `concord:crates/config/src/general.rs:110,141,242`).
The prior note "default port 9090" is therefore corrected: there is no default; but mihomo
profiles commonly set `:9090`/`127.0.0.1:9090`, which would collide with `kited`'s
`127.0.0.1:9090` (`http-api.md`). `kited` should strip or rewrite `external-controller` before
`config.apply`, or override it via `config.patch{external_controller}` (`concord:crates/proto/src/types/config.rs:235-285`).
`kited` does not need this API itself (it calls `Control` in-process).

## Open questions

* **Q-CC-1** Config model: translate sing-box JSON → mihomo profile inside `kited`, or switch the user-facing config (and `/configs` routes, raw editor) to mihomo YAML? Determines most of §2–§5. Owner decision.
* **Q-CC-2** Custom `clash_mode` names (sing-box) have no concord equivalent; what does `/mode` return/accept (only Rule/Global/Direct?) and how are user rules gated on custom modes migrated?
* **Q-CC-3** Connection ids: keep string ids in `DELETE /api/v1/connections/{id}` with a map, or switch to integers (manager impact — see `manager-usage.md`).
* **Q-CC-4** `goroutines` and other Go-runtime status fields: drop, zero, or replace?
* **Q-CC-5** Exact `CoreEvent` variants of `events.watch` for mode/selection changes (not read).
* **Q-CC-6** Where URL-test results surface in concord (`proxy.states` vs delay streams) for the `url_test_delay`/`url_test_time` fields.
* **Q-CC-7** sing-box group fields `expanded`, `configured_default`, `unavailable_providers`: derive in `kited` or drop.
* **Q-CC-8** Watchdog for an in-process engine that hangs (no SIGKILL target); acceptable?
* **Q-CC-9** `tor` and `ssh`/`snell` outbound parity (not verified against concord's `T2_*` lists, `concord:crates/config/src/proxy/parse.rs`).
* **Q-CC-10** Does `convert.subscription` accept sing-box JSON and SIP008 input like `internal/convert/convert.go:65-87`?
* **Q-CC-11** Selection persistence across restarts in today's setup (sing-box cache_file) vs concord `selected.bin`.
* **Q-CC-12** Replacement for `*-uid-range` and `include_android_user` (multi-user) on concord TUN.
* **Q-CC-13** eBPF backend: drop, or replace with TProxy/redirect? Affects `inbound` routes and manager UI.
