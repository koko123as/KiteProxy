# Management HTTP API (`/api/v1`)

This file specifies every route `netproxyd` serves, derived from the router code in
`src/netproxyd/internal/httpapi`, not only from `docs/api`. Per-route schemas are
taken from `docs/public/openapi.json`, whose operation set is test-checked against
the router (`src/netproxyd/internal/httpapi/openapi_test.go:19-68`) and whose
response schemas are validated against real Go handler responses
(`docs/scripts/check-api.mjs:54-93`). Handler code is cited for every route so the
schemas can be re-verified.

`kited` must reproduce this surface byte-for-byte where the Kotlin manager depends
on it (see `manager-usage.md`); routes not called by the manager are marked.

## 1. Listener and server

| Aspect | Behaviour | Source |
|---|---|---|
| Config source | `api` object of `config/netproxy.json`: `listen`, `secret`, `allow_origins` | `src/netproxyd/internal/config/config.go:33-37` |
| Defaults | `listen` = `127.0.0.1:9090`, `secret` = `NETPROXY`, `allow_origins` = `[]` | `src/netproxyd/internal/config/config.go:39-42`, `:102-108` |
| Listen validation | host must be exactly `127.0.0.1`, `::1` or `0.0.0.0`, canonical form, port ≠ 0 | `src/netproxyd/internal/config/config.go:46-50` |
| Secret validation | empty, or `^[A-Za-z0-9._~+/-]{8,256}$` | `src/netproxyd/internal/config/config.go:44`, `:51-53` |
| `allow_origins` validation | each `*` or `http(s)://host[:port]` with at most one `*`, no path | `src/netproxyd/internal/config/config.go:54-62` |
| Loading the API block | `LoadAPI` tolerates other broken module fields; missing `api` → defaults; `null` → error; unknown members rejected | `src/netproxyd/internal/config/config.go:118-140` |
| File permissions | config must be a regular file with no group/other permission bits (non-Windows) | `src/netproxyd/internal/config/config.go:142-155` |
| Socket | `tcp4`, or `tcp6` when `listen` starts with `[` | `src/netproxyd/internal/httpapi/server.go:142-150` |
| Ready file | after `listen()` succeeds, writes `<WorkerPIDFile>.ready` containing the PID (0600); removed on exit | `src/netproxyd/internal/httpapi/server.go:151-158` |
| `http.Server` limits | ReadHeaderTimeout 5 s, ReadTimeout 15 s, IdleTimeout 60 s, MaxHeaderBytes 16 KiB | `src/netproxyd/internal/httpapi/server.go:164` |
| Instance id | 16 random bytes hex-encoded, new per `Server` (i.e. per API (re)start) | `src/netproxyd/internal/httpapi/server.go:90-95` |
| Reload | the API host loop re-reads `api` on every worker wake and restarts the listener only if `listen/secret/allow_origins` changed; failures back off 1 s→30 s | `src/netproxyd/cmd/netproxyd/main.go:171-282` |
| Graceful stop | admission closed (`stopping`), SSE hub cancelled, `Shutdown` drains up to 10 min + 15 s, then waits for resets and in-flight handlers and flushes traffic stats | `src/netproxyd/internal/httpapi/server.go:176-212` |

Note that a config write that changes the `api` object takes effect by restarting the
listener with a **new instance id** (`main.go:253-273`, `server.go:90-95`); clients
must reconnect (the manager calls `/info` again, see `manager-usage.md`).

## 2. Request pipeline (order matters)

Every request goes through `Server.ServeHTTP` (`src/netproxyd/internal/httpapi/server.go:286-350`):

1. Always set `Cache-Control: no-store` and `X-Content-Type-Options: nosniff` (`server.go:287-288`).
2. **Host check.** If `listen` ends in `:80` a missing port is normalised (`server.go:290-292`).
   * `listen` = `0.0.0.0:<port>`: the local socket address must equal the `Host` header; a loopback peer must have
     arrived on a loopback local address; a non-loopback peer must be a private IPv4 *and* arrive on a private local
     address. Otherwise `403 api.forbidden` (`server.go:293-302`).
   * Otherwise `Host` must equal `listen` exactly, else `403 api.host_invalid` (`server.go:303-306`).
3. **Origin / CORS** (`server.go:246-284`, `config.go:66-77`):
   * No `Origin`, or a single same-origin `Origin` (`http://<Host>`) from a loopback peer on a non-OPTIONS request → allowed.
   * Otherwise exactly one `Origin` must match `allow_origins` (empty list or `*` ⇒ any origin, echoed as `*`; a wildcard
     pattern echoes the request origin). Failure → `403 api.origin_invalid`.
   * Sets `Access-Control-Allow-Origin` and `Vary: Origin`.
   * Pre-flight `OPTIONS`: requested method must be one of GET/POST/PUT/PATCH/DELETE and route to a real pattern;
     requested headers ⊆ {`authorization`,`content-type`}; else `403 api.forbidden`. On success: `204` with
     `Access-Control-Allow-Headers: Authorization, Content-Type`, `Access-Control-Allow-Methods: <method>`,
     `Access-Control-Max-Age: 600`, and `Access-Control-Allow-Private-Network: true` when requested.
4. **Global query check.** Unparsable query, any repeated key, or a key named `token`, `secret`, `access_token`
   (case-insensitive) → `400 api.query_invalid` (`server.go:310-320`).
5. **Static panel.** `GET`/`HEAD` outside `/api/` from a loopback peer serves files from `InstallRoot/webroot`
   **without authentication** (see §7) (`server.go:321-324`).
6. **Authentication.** If `secret` ≠ "" there must be exactly one `Authorization` header equal (constant-time) to
   `Bearer <secret>`; otherwise `401 api.unauthorized` with `WWW-Authenticate: Bearer` (`server.go:325-330`).
   An empty secret disables the check entirely.
7. `HEAD` on API paths is never dispatched: answered like an unmatched method (`405`/`404`) (`server.go:331-335`).
8. **Admission.** If the server is stopping → `503 api.stopping` (`server.go:336-341`). `POST /service/reset`
   is tracked in a separate wait-group so it can drain the others (`server.go:342-348`).
9. **Routing** by Go 1.22 `ServeMux` patterns (`server.go:349`). Unmatched path → `404 api.not_found`; path exists with
   another method → `405 api.method_not_allowed` and `Allow:` header listing methods (`server.go:124-140`).
10. **Route wrapper** for JSON routes (`Server.route`, `server.go:352-400`):
    * Every non-GET route takes one of **8 write slots**; none free → `409 api.busy` (`server.go:95`, `:355-363`).
    * Routes flagged *expensive* also take one of **4 expensive slots** → `409 api.busy` when full (`server.go:95`, `:364-372`).
    * Mutations run on `context.WithoutCancel(r.Context())`, so **a client disconnect does not cancel an accepted
      write** (`server.go:377-380`). Each handler gets `min(budget, 10 min)` (`server.go:41`, `:381`).
    * On success `host.RecordActivity` is called for all routes except reset, `/info` and Android routes — this is
      **telemetry only** (`server.go:388-390`, `src/netproxyd/internal/host/app.go:324-331`) and is dropped in `kited`.
    * Success status: `201` for `POST /nodes`, `POST /catalog/groups`, `POST /catalog/local-groups`; `202` for
      `POST /policy-groups/delay`; otherwise `200` (`server.go:391-398`).
11. **Per-route query check** (`resourceQuery`, `src/netproxyd/internal/httpapi/request.go:31-45`): any key not in the
    route's allow-list, or repeated → `400 api.invalid_request`. Routes without parameters reject *any* query.
12. **Body rules** (see §4). Routes that take no body (`resourceEmptyRequest`/`resourceEmptyBody`,
    `request.go:10-29`) accept a missing body or `{}` with `Content-Type: application/json`, nothing else.

## 3. Authentication and provisioning

* There is **no login / token-issuing endpoint**. The only credential is the static `api.secret` stored in
  `config/netproxy.json` (`config.go:33-37`). The module ships the public default `NETPROXY`
  (`config.go:41`, `docs/api/index.md` "首次连接").
* The secret is changed through the generic config API: `PUT /configs/netproxy%2Fapi` (target list in
  `src/netproxyd/internal/host/config.go:723-749`), which commits the file, then `moduleApplied` wakes the worker
  (`config.go:493-498`), which restarts the listener with the new settings (`cmd/netproxyd/main.go:248-281`).
* Credentials are only accepted in the `Authorization` header; query parameters named `token`/`secret`/`access_token`
  are rejected (`server.go:315-319`).
* `POST /service/reset` restores the API block to defaults (listen `127.0.0.1:9090`, secret `NETPROXY`, any origin)
  after first reserving the default address so the reset cannot strand the API (`cmd/netproxyd/reset.go:17-26`,
  `cmd/netproxyd/main.go:120-133`). The request must echo the current `instance_id` (`server.go:214-244`).
* In-process callers (`netproxyd` action mode, probes) use `LocalRequest`: loopback URL (`0.0.0.0` mapped to
  `127.0.0.1`), `Bearer` header, no proxy, no redirects, 64 KiB response cap, and require the expected `code`
  (`src/netproxyd/internal/httpapi/access.go:18-74`, `config.go:83-85`).

## 4. JSON strictness

Request bodies are decoded by `decodeRequestLimit` (`src/netproxyd/internal/httpapi/server.go:456-499`):

| Rule | Error | Source |
|---|---|---|
| `Content-Type` media type must be exactly `application/json` (parameters ignored) | `415 api.unsupported_media_type` | `server.go:461-463` |
| Body ≤ 4 MiB (`Content-Length` or actual bytes) | `413 api.body_too_large` | `server.go:40`, `:464-480` |
| Top-level value must be an object | `400 api.invalid_request` | `server.go:481-485` |
| No JSON `null` anywhere (token scan) | `400 api.invalid_request` | `server.go:486-494` |
| Unknown members rejected (`json.RejectUnknownMembers(true)`) | `400 api.invalid_request` | `server.go:495-497` |
| Duplicate member names, trailing data after the object, invalid UTF-8, wrong field types are rejected | `400 api.invalid_request` | asserted by `server_test.go:315-334` (`TestDecodeRejectsDuplicateUnknownAndMalformedJSON`); behaviour comes from `encoding/json/v2` defaults |

Responses are encoded with `json.Marshal(..., json.Deterministic(true))` and a trailing `\n`
(`server.go:439-454`). Deterministic mode sorts map keys; struct fields keep declaration order. Because the
manager decodes with `ignoreUnknownKeys = true; explicitNulls = false`
(`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/api/NetProxyApiClient.kt:46`), byte-identical
field order is not required by the client, but the field *names*, presence and `null`-vs-absent semantics are.

Go `omitempty`/`omitzero` tags decide whether a field is absent; the schemas in §10 mark these fields as
not required (e.g. `serviceapi.Group.selected` `omitempty`, `GroupItem.url_test_delay` `omitzero`:
`src/netproxyd/internal/serviceapi/client.go:95-112`).

## 5. Envelope, status codes and errors

Every JSON response (success or failure) is the envelope `contract.Result`
(`src/netproxyd/internal/contract/result.go:13-19`):

```json
{"schema":1,"ok":true|false,"code":"<domain.event>","message":"<Chinese text>","data":<any|null>}
```

* Success: `contract.Success(code, message, data)` (`result.go:30-32`). `code` is stable per route (listed per route below).
* Failure: `contract.Failure(ctx, err)` (`result.go:34-60`) picks, in order of precedence:
  `*contract.Error` → `*inbound.ValidationError` (code = first diagnostic's code, `data = {"diagnostics":[...]}`)
  → `*subscription.Error` → `*service.Error`; otherwise `config.conflict` for `host.ErrConfigConflict`,
  `inbound.cleanup_unconfirmed` for `host.ErrForcedTermination`, `api.timeout` for deadline, `api.canceled` for
  cancellation, else `api.internal_error` with `err.Error()` as message.
* HTTP status from `failureStatus` (`server.go:407-437`): explicit `contract.Error.HTTPStatus` wins; any
  `inbound.ValidationError` ⇒ 422; then the code table below; `os.ErrNotExist` ⇒ 404; default 500.
* Every response with status ≥ 400 also sets `Connection: close` and stops reading the request body
  (`server.go:440-444`). If encoding fails the fixed body
  `{"schema":1,"ok":false,"code":"api.encode_failed",...,"data":null}` is sent with 500 (`server.go:445-449`).
* `data` on failures may carry `persisted: true` (subscription edits that were saved but whose update failed:
  `src/netproxyd/internal/subscription/update.go:80-108`) — the manager reads exactly this flag
  (`NetProxyApiClient.kt:16`).

`docs/api/errors.md` describes the same envelope and recovery rules; its table is consistent with
`failureStatus`. The OpenAPI `x-error-codes` map (`openapi.json#/x-error-codes`) is checked against
`failureStatus` for 408/409/422/502/504 by `openapi_test.go:55-66`.

### 5.1 Code → HTTP status (from `failureStatus`, `server.go:414-436`)

| HTTP | Codes |
|---|---|
| 400 | `api.invalid_request`, `api.query_invalid`, `policy.invalid` |
| 404 | `app.icon.not_found`, `policy.group_not_found`, `policy.member_not_found` (+ `subscription.not_found` via explicit status, `catalog.go:178`) |
| 408 | `api.canceled`, `subscription.canceled` |
| 409 | `config.conflict`, `subscription.conflict`, `subscription.busy`, `api.busy`, `catalog.provider_in_use`, `catalog.provider_conflict`, `policy.core_changed` |
| 422 | `subscription.invalid_target`, `subscription.invalid_group`, `subscription.read_only`, `subscription.interval_too_short`, `subscription.edit_invalid`, `subscription.proxy_mode_invalid`, `subscription.timeout_invalid`, `subscription.text_invalid`, `mode.invalid`, `mode.unavailable`, `tun.routing_mark_conflict`, `ebpf.status_invalid`, `ebpf.unsupported`, `network.direct_route_required`, `policy.not_selectable`, `policy.config_invalid`, `catalog.provider_missing`; any `inbound.ValidationError` |
| 502 | `tailscale.unavailable`, `connections.unavailable`, `update.unavailable`, `node.runtime_sync_failed`, `mode.runtime_sync_failed`, `subscription.runtime_sync_failed`, `policy.api_failed`, `policy.outcome_unknown` |
| 504 | `api.timeout` |
| explicit | `401 api.unauthorized`, `403 api.forbidden/api.host_invalid/api.origin_invalid`, `404 api.not_found`, `405 api.method_not_allowed`, `413 api.body_too_large`, `415 api.unsupported_media_type`, `503 api.stopping`, `500 api.encode_failed` (`server.go`, `request`/`decode` helpers) |
| default | 500 (`api.internal_error` and any unmapped domain code, e.g. `service.*`) |

## 6. Concurrency and time budgets

| Limit | Value | Source |
|---|---|---|
| Concurrent mutations (non-GET JSON routes) | 8, else `409 api.busy` | `server.go:95`, `:355-363` |
| Concurrent "expensive" operations | 4 (shared with diagnostics export and desktop icon extraction), else `409 api.busy` | `server.go:95`, `:364-372`; `access.go:99-105`; `apps.go:117-127` |
| Concurrent app listings | 1 (waits, does not fail) | `apps.go:144-149` |
| SSE subscribers | 8 (see `events-sse.md`) | `events.go:139-144` |
| Per-route budgets | listed per route; read 30 s, write 120 s, subscription 10 min, hard cap 10 min | `resources.go:18-23`, `server.go:41` |
| Subscription download budget | `2 × download_timeout_seconds + 120 s`, capped at 10 min | `catalog.go:267-276` |

## 7. Static web panel (Lite / Wasm manager)

`servePanel` (`src/netproxyd/internal/httpapi/panel.go:14-57`): only for loopback peers, `GET`/`HEAD`, paths
outside `/api/`. `/` → `index.html`. Files are opened with `os.OpenInRoot(InstallRoot/webroot, path)`; no
directory listing, no SPA fallback, paths containing `\` or `:` rejected; non-regular files → 404.
Headers: `X-Frame-Options: DENY`, `Cross-Origin-Resource-Policy: same-origin`, `application/wasm` for `.wasm`,
`text/javascript` for `.js`; served via `http.ServeContent` (supports Range/conditional). No authentication.
Remote (non-loopback) peers get the API path rules instead (so the panel is not served to the LAN).

## 8. Platform differences

| Item | Android | Linux | Windows | Source |
|---|---|---|---|---|
| `GET /app-policy` | registered | 404 | 404 | `resources.go:65-67` |
| `POST /diagnostics/ebpf` | registered | registered | 404 | `resources.go:68-70` |
| `/info` `capabilities.app_proxy` | true | false | false | `server.go:547-549` |
| `/info` `capabilities.process_proxy` | false | true | true | `server.go:549`, `platform/platform.go:12` |
| `/info` `capabilities.tun_auto_redirect` | true | true | false | `platform/platform.go:13` |
| `/info` `capabilities.inbound_backends` | `["ebpf","tun"]` | `["ebpf","tun"]` | `["tun"]` | `server.go:548-557` |
| `/info` `capabilities.tun_fields` | omitted | `inbound.TUNFields(linux)` | `inbound.TUNFields(windows)` | `server.go:554-556` |
| `GET /apps` source | `android-platform.dex` query (`operation:"apps"`) | `/proc/*/exe` scan | Toolhelp snapshot | `apps.go:140-158`, `apps_linux.go`, `apps_windows.go` |
| `GET /apps?smart=true` | allowed | 400 | 400 | `apps.go:43-49` |
| App icons | `Home/cache/android-icons/<key>.png` (≤256 KiB) | extracted on demand | extracted on demand | `apps.go:93-138`, `paths.go:114` |
| `GET /configs` inbound sections | backend, root_policy, app, ebpf, tun | backend, app, ebpf, tun | app, tun | `host/config.go:70-84` |
| Config targets refused | — | `inbound/root_policy` | `inbound/root_policy`, `inbound/backend`, `inbound/ebpf` | `host/config.go:723-733` |
| Home / StateRoot | `/data/adb/netproxy` / `/dev/netproxy` | `/var/lib/netproxy` / `/run/netproxy` | `%ProgramData%\NetProxy` / `…\runtime\state` | `paths/roots_other.go:12-30`, `paths/roots_windows.go:10-11` |

Android is the first target of `kited`; Linux/Windows columns document what the shared code does.

## 9. Route table

52 routes are registered (the OpenAPI document has exactly the same set; `openapi_test.go:19-53`).
Summary (`M` = called by the Kotlin manager):

| Method | Path | Success code | M |
|---|---|---|---|
| GET | `/api/v1/app-policy` | 200 `app.list` |  |
| GET | `/api/v1/apps` | 200 `apps.list` | M |
| GET | `/api/v1/apps/icons/{key}` | 200 image/png | M |
| GET | `/api/v1/catalog/groups` | 200 `catalog.groups` | M |
| POST | `/api/v1/catalog/groups` | 201 `subscription.added` | M |
| GET | `/api/v1/catalog/groups/{id}` | 200 `catalog.group` | M |
| PATCH | `/api/v1/catalog/groups/{id}` | 200 `subscription.edited` | M |
| DELETE | `/api/v1/catalog/groups/{id}` | 200 `catalog.removed / subscription.removed` | M |
| POST | `/api/v1/catalog/groups/{id}/cancel` | 200 `subscription.cancel_requested` |  |
| GET | `/api/v1/catalog/groups/{id}/progress` | 200 `subscription.progress` |  |
| GET | `/api/v1/catalog/groups/{id}/settings` | 200 `catalog.settings` | M |
| POST | `/api/v1/catalog/groups/{id}/update` | 200 `subscription.updated` | M |
| POST | `/api/v1/catalog/local-groups` | 201 `catalog.created` | M |
| POST | `/api/v1/catalog/update` | 200 `subscription.updated_all` | M |
| GET | `/api/v1/configs` | 200 `config.list` | M |
| GET | `/api/v1/configs/{target}` | 200 `config.read` | M |
| PUT | `/api/v1/configs/{target}` | 200 `config.apply` | M |
| POST | `/api/v1/configs/{target}/validate` | 200 `config.validate` | M |
| DELETE | `/api/v1/connections` | 200 `connections.closed` | M |
| DELETE | `/api/v1/connections/{id}` | 200 `connections.closed` | M |
| POST | `/api/v1/diagnostics/ebpf` | 200 `ebpf.status` | M |
| GET | `/api/v1/diagnostics/export` | 200 application/gzip | M |
| GET | `/api/v1/events` | 200 text/event-stream | M |
| GET | `/api/v1/info` | 200 `api.info` | M |
| GET | `/api/v1/logs` | 200 `logs.show` | M |
| DELETE | `/api/v1/logs` | 200 `logs.cleared` | M |
| GET | `/api/v1/mode` | 200 `mode.current` |  |
| PUT | `/api/v1/mode` | 200 `mode.changed` | M |
| GET | `/api/v1/network/wifi` | 200 `network.wifi_list` | M |
| GET | `/api/v1/nodes` | 200 `node.list` |  |
| POST | `/api/v1/nodes` | 201 `node.added` | M |
| PUT | `/api/v1/nodes` | 200 `node.edited` | M |
| DELETE | `/api/v1/nodes` | 200 `node.removed` | M |
| GET | `/api/v1/nodes/detail` | 200 `node.loaded` | M |
| GET | `/api/v1/nodes/export` | 200 `node.exported` | M |
| POST | `/api/v1/nodes/import` | 200 `node.imported` | M |
| GET | `/api/v1/policy-groups` | 200 `policy.groups` | M |
| POST | `/api/v1/policy-groups/delay` | 202 `policy.delay_requested` | M |
| POST | `/api/v1/policy-groups/select` | 200 `policy.selected` | M |
| GET | `/api/v1/service` | 200 `service.status` | M |
| POST | `/api/v1/service/check` | 200 `service.check` | M |
| POST | `/api/v1/service/reload` | 200 `service.reload` | M |
| POST | `/api/v1/service/reset` | 200 `service.reset` | M |
| POST | `/api/v1/service/restart` | 200 `service.restart` | M |
| POST | `/api/v1/service/start` | 200 `service.start` | M |
| POST | `/api/v1/service/stop` | 200 `service.stop` | M |
| GET | `/api/v1/tailscale` | 200 `tailscale.status` | M |
| POST | `/api/v1/tailscale/session` | 200 `tailscale.session` | M |
| DELETE | `/api/v1/tailscale/session` | 200 `tailscale.session` | M |
| GET | `/api/v1/traffic/usage` | 200 `traffic.usage` | M |
| DELETE | `/api/v1/traffic/usage` | 200 `traffic.cleared` | M |
| GET | `/api/v1/updates/latest` | 200 `update.latest` | M |

## 10. Per-route detail

Generated from the router (registration line), the handler definition, `openapi.json` and a grep of the Kotlin manager; semantics rows are hand-verified against the handler code. Types: `T?` = optional member; `` `Name` `` = schema in §12.

### `GET /app-policy`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:66` — Android only (`resources.go:65-67`) |
| Handler | `readAppPolicy` `src/netproxyd/internal/httpapi/resources.go:113` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getAppPolicy` — 读取应用代理策略 (`openapi.json#/paths/~1app-policy/get`) |
| Response 200 | `application/json` code=`app.list` data: `AppPolicy` |
| Semantics | `host.LoadAppPolicy(InboundConfig)` (`src/netproxyd/internal/httpapi/resources.go:113-119`, `src/netproxyd/internal/host/app.go:333-340`). |
| Manager caller | **not called by the Kotlin manager** (grep of `src/manager`, non-test) |

### `GET /apps`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/apps.go:38` |
| Handler | inline closure at registration |
| Time budget / expensive slot | 45s / false |
| OpenAPI | `listApps` — 查询应用清单及图标键 (`openapi.json#/paths/~1apps/get`) |
| Parameters | `smart` (query): boolean — 仅 Android 支持 true，按需分析应用包、组件与 DEX |
| Response 200 | `application/json` code=`apps.list` data: `Apps` |
| Semantics | Query `smart` = `true|false` (Android only for `true`). Android: runs `android-platform.dex` with `{operation:"apps", icon_cache, smart}`; desktop: process scan (`src/netproxyd/internal/httpapi/apps.go:37-54`, `:140-158`). One listing at a time. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/apps/data/AppPackageRepository.kt:35`<br>`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/apps/data/AppPackageRepository.kt:47` |

### `GET /apps/icons/{key}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/apps.go:53` |
| Handler | `readAppIcon` `src/netproxyd/internal/httpapi/apps.go:93` |
| Time budget / expensive slot | none (raw handler) / - |
| OpenAPI | `getIcon` — 获取应用图标 (`openapi.json#/paths/~1apps~1icons~1{key}/get`) |
| Parameters | `key` (path, required): string (pattern="^[a-f0-9]{64}$") — 清单返回的图标键 |
| Response 200 | `image/png` |
| Semantics | Raw handler (no envelope on success). `key` = 64 lowercase hex. Android reads `Home/cache/android-icons/<key>.png` (regular, 1 B–256 KiB). Success: `image/png`, `Cache-Control: private, max-age=604800, immutable`, `ETag: "<key>"`. Missing → `404 app.icon.not_found` envelope (`src/netproxyd/internal/httpapi/apps.go:93-138`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/apps/data/AppPackageRepository.kt:54` |

### `GET /catalog/groups`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:38` |
| Handler | `readCatalog` `src/netproxyd/internal/httpapi/catalog.go:29` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `listGroups` — 列出本地与订阅资源 (`openapi.json#/paths/~1catalog~1groups/get`) |
| Response 200 | `application/json` code=`catalog.groups` data: array<`GroupSummary`> |
| Semantics | `catalog.Scan(Type:"all")` summaries (`src/netproxyd/internal/httpapi/catalog.go:15-35`). Same payload as SSE `subscriptions`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:9`<br>`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/proxy/data/PolicyRepository.kt:89` |

### `POST /catalog/groups`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:51` |
| Handler | `addSubscription` `src/netproxyd/internal/httpapi/catalog.go:66` |
| Time budget / expensive slot | 10m / true |
| OpenAPI | `addSubscription` — 创建URL订阅并更新 (`openapi.json#/paths/~1catalog~1groups/post`) |
| Request body | required: `NewSubscription` |
| Response 201 | `application/json` code=`subscription.added` data: `SubscriptionResult` |
| Semantics | Body `NewSubscription`; `url` required non-blank. Defaults when omitted: `auto_update=true`, `update_interval_seconds=86400`, `interval_source="user"`, `update_via_proxy="auto"`, `download_timeout_seconds=60` (`src/netproxyd/internal/httpapi/catalog.go:66-115`). Downloads immediately; budget from `resourceDownloadBudget`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:16` |

### `GET /catalog/groups/{id}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:52` |
| Handler | `showGroup` `src/netproxyd/internal/httpapi/catalog.go:165` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getGroup` — 读取分组与节点摘要 (`openapi.json#/paths/~1catalog~1groups~1{id}/get`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`catalog.group` data: `GroupSnapshot` |
| Semantics | Path `id` validated by `resourceGroupID` (`src/netproxyd/internal/httpapi/request.go:75-92`: non-empty, ≠ `staging`, no `..`, `[A-Za-z0-9]` first char, then also `._-`). Returns the group with nodes; missing → `404 subscription.not_found` (`src/netproxyd/internal/httpapi/catalog.go:165-181`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:13` |

### `PATCH /catalog/groups/{id}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:54` |
| Handler | `editSubscription` `src/netproxyd/internal/httpapi/catalog.go:183` |
| Time budget / expensive slot | 10m / true |
| OpenAPI | `editSubscription` — 仅修改传入的订阅字段 (`openapi.json#/paths/~1catalog~1groups~1{id}/patch`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Request body | required: `EditSubscription` |
| Response 200 | `application/json` code=`subscription.edited` data: `EditResult` |
| Semantics | All fields optional (pointer semantics: absent = unchanged). Subscription groups only. `host.EditSubscription` (`src/netproxyd/internal/httpapi/catalog.go:183-204`). Failure after the edit was saved carries `data.persisted=true` (`src/netproxyd/internal/subscription/update.go:80-108`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:21` |

### `DELETE /catalog/groups/{id}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:55` |
| Handler | `removeGroup` `src/netproxyd/internal/httpapi/catalog.go:206` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `removeGroup` — 删除本地分组或订阅，存在有效引用时拒绝 (`openapi.json#/paths/~1catalog~1groups~1{id}/delete`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`catalog.removed / subscription.removed` data: `GroupID` |
| Semantics | Empty body. Code is `subscription.removed` for subscription groups, else `catalog.removed` (`src/netproxyd/internal/httpapi/catalog.go:206-219`). In-use provider → `409 catalog.provider_in_use`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:27` |

### `POST /catalog/groups/{id}/cancel`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:59` |
| Handler | `cancelSubscription` `src/netproxyd/internal/httpapi/catalog.go:255` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `cancelUpdate` — 请求取消更新，以进度与历史确认结果 (`openapi.json#/paths/~1catalog~1groups~1{id}~1cancel/post`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`subscription.cancel_requested` data: `Cancel` |
| Semantics | Empty body; `{id, requested}` — `requested` does not mean terminated (`src/netproxyd/internal/httpapi/catalog.go:255-265`). Registered as a POST with the *read* budget (30 s) (`resources.go:59`). **Not called by the manager.** |
| Manager caller | **not called by the Kotlin manager** (grep of `src/manager`, non-test) |

### `GET /catalog/groups/{id}/progress`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:58` |
| Handler | `subscriptionProgress` `src/netproxyd/internal/httpapi/catalog.go:243` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getProgress` — 查询订阅进度 (`openapi.json#/paths/~1catalog~1groups~1{id}~1progress/get`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`subscription.progress` data: `GroupProgress` |
| Semantics | `{id, progress|null}` (`src/netproxyd/internal/httpapi/catalog.go:243-253`). **Not called by the manager** (manager uses SSE `subscriptions`). |
| Manager caller | **not called by the Kotlin manager** (grep of `src/manager`, non-test) |

### `GET /catalog/groups/{id}/settings`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:53` |
| Handler | `groupSettings` `src/netproxyd/internal/httpapi/catalog.go:153` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getSettings` — 读取订阅编辑字段，含敏感地址和请求头 (`openapi.json#/paths/~1catalog~1groups~1{id}~1settings/get`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`catalog.settings` data: `Settings` |
| Semantics | Subscription groups only (`422 subscription.read_only` for local groups); returns the editor fields — sensitive (URL, headers, HWID) (`src/netproxyd/internal/httpapi/catalog.go:117-163`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:14` |

### `POST /catalog/groups/{id}/update`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:56` |
| Handler | `updateSubscription` `src/netproxyd/internal/httpapi/catalog.go:221` |
| Time budget / expensive slot | 10m / true |
| OpenAPI | `updateSubscription` — 更新单个订阅 (`openapi.json#/paths/~1catalog~1groups~1{id}~1update/post`) |
| Parameters | `id` (path, required): string — 资源 ID |
| Response 200 | `application/json` code=`subscription.updated` data: `SubscriptionResult` |
| Semantics | Empty body, subscription only (`src/netproxyd/internal/httpapi/catalog.go:221-233`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:24` |

### `POST /catalog/local-groups`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:37` |
| Handler | `addLocalGroup` `src/netproxyd/internal/httpapi/catalog.go:52` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `createLocalGroup` — 创建本地分组，同名时自动追加序号 (`openapi.json#/paths/~1catalog~1local-groups/post`) |
| Request body | required: {name: string (minLength=1)} |
| Response 201 | `application/json` code=`catalog.created` data: `GroupID` |
| Semantics | Body `{"name":string}` validated by `catalog.ValidProviderName` (no slash/control chars) → `{"id":...}`, HTTP 201 (`src/netproxyd/internal/httpapi/catalog.go:52-64`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:31` |

### `POST /catalog/update`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:57` |
| Handler | `updateAllSubscriptions` `src/netproxyd/internal/httpapi/catalog.go:235` |
| Time budget / expensive slot | 10m / true |
| OpenAPI | `updateSubscriptions` — 更新所有订阅，注意部分成功 (`openapi.json#/paths/~1catalog~1update/post`) |
| Response 200 | `application/json` code=`subscription.updated_all` data: `Summary` |
| Semantics | Empty body; updates all subscriptions; check per-item failures in data (`src/netproxyd/internal/httpapi/catalog.go:235-241`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/SubscriptionRepository.kt:25` |

### `GET /configs`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:60` |
| Handler | `listConfigs` `src/netproxyd/internal/httpapi/configs.go:13` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `listConfigs` — 列出可访问配置 (`openapi.json#/paths/~1configs/get`) |
| Response 200 | `application/json` code=`config.list` data: array<`ConfigDocument`> |
| Semantics | `host.ListConfigs` (`src/netproxyd/internal/host/config.go:69-103`). Lists `inbound`, `inbound/<section>`, `singbox/config.json`, `singbox/<section>` (14 sections, `config.go:49-53`) and, when present, read-only `runtime/config.json`. **Does not list the `netproxy*` targets**, although they are accepted by `ResolveConfig` (`config.go:734-736`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:37` |

### `GET /configs/{target}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:61` |
| Handler | `readConfig` `src/netproxyd/internal/httpapi/configs.go:36` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getConfig` — 读取原文与修订标识 (`openapi.json#/paths/~1configs~1{target}/get`) |
| Parameters | `target` (path, required): string — 配置目标，斜杠编码为 %2F |
| Response 200 | `application/json` code=`config.read` data: `Config` |
| Semantics | Target is one path segment (`/` encoded as `%2F`). Accepted targets: `netproxy`, `netproxy/{api,wifi,auto_start,traffic_statistics,last_tailscale_control_url}`, `inbound`, `inbound/{backend,root_policy,app,ebpf,tun}`, `singbox/config.json`, `singbox/<section>`, `runtime/config.json` (`src/netproxyd/internal/host/config.go:723-749`). Section targets return `{"<section>": value}` pretty-printed with 2-space indent and deterministic keys (`config.go:150-156`). `revision` = lowercase hex SHA-256 of the returned content (`config.go:135-137`). `runtime/` content has Tailscale `auth_key` blanked (`config.go:115-121`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:39`<br>`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:46` |

### `PUT /configs/{target}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:62` |
| Handler | `saveConfig` `src/netproxyd/internal/httpapi/configs.go:45` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `saveConfig` — 携带读取时的修订标识原子保存 (`openapi.json#/paths/~1configs~1{target}/put`) |
| Parameters | `target` (path, required): string — 配置目标，斜杠编码为 %2F |
| Request body | required: `ConfigWrite` |
| Response 200 | `application/json` code=`config.apply` data: `ConfigResult` |
| Semantics | Body `{revision (non-blank), content | reset}` — exactly one of `content`/`reset` (`src/netproxyd/internal/httpapi/configs.go:53-87`). `reset` must be `true` and only for `inbound`, `singbox/config.json`, `netproxy/wifi`; content then comes from `defaults/` (`configs.go:70-77`). Revision mismatch → `409 config.conflict` (`host/config.go:173-175`). Section edits may contain only that section key; for `netproxy/*` and `inbound/*` sections the key is mandatory and non-null (`host/config.go:298-307`, `:179-187`). Full transactional apply; see `lifecycle.md` §Config transactions. Returns new `revision`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:50`<br>`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:54` |

### `POST /configs/{target}/validate`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:63` |
| Handler | `validateConfig` `src/netproxyd/internal/httpapi/configs.go:49` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `validateConfig` — 校验候选内容，不提交 (`openapi.json#/paths/~1configs~1{target}~1validate/post`) |
| Parameters | `target` (path, required): string — 配置目标，斜杠编码为 %2F |
| Request body | required: `ConfigWrite` |
| Response 200 | `application/json` code=`config.validate` data: `ConfigResult` |
| Semantics | Same body/validation as PUT but `validateOnly=true`: no lifecycle lock, no write, no reload (`host/config.go:257-269`, `:346-348`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:77` |

### `DELETE /connections`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/activity.go:24` |
| Handler | `closeConnections` `src/netproxyd/internal/httpapi/activity.go:52` |
| Time budget / expensive slot | 5s / false |
| OpenAPI | `disconnectAll` — 断开当前核心的所有连接 (`openapi.json#/paths/~1connections/delete`) |
| Response 200 | `application/json` code=`connections.closed` data: {closed: const `true`} |
| Semantics | Empty body; closes all via Service API `CloseAllConnections`; only when `service.json` is `ready` and the core PID/started-at match (`src/netproxyd/internal/httpapi/activity.go:32-74`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/activity/data/ActivityRepository.kt:99` |

### `DELETE /connections/{id}`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/activity.go:23` |
| Handler | `closeConnections` `src/netproxyd/internal/httpapi/activity.go:52` |
| Time budget / expensive slot | 5s / false |
| OpenAPI | `disconnectOne` — 断开指定连接 (`openapi.json#/paths/~1connections~1{id}/delete`) |
| Parameters | `id` (path, required): string (pattern="^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$") |
| Response 200 | `application/json` code=`connections.closed` data: {closed: const `true`} |
| Semantics | `id` must match lowercase UUID regex (`src/netproxyd/internal/httpapi/activity.go:29`, `:56-59`); Service API `CloseConnection`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/activity/data/ActivityRepository.kt:99` |

### `POST /diagnostics/ebpf`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:69` — not on Windows (`resources.go:68-70`) |
| Handler | `probeEBPF` `src/netproxyd/internal/httpapi/resources.go:121` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `checkEbpf` — 检查配置能力，不代表实际挂载 (`openapi.json#/paths/~1diagnostics~1ebpf/post`) |
| Request body | optional: `Probe` |
| Response 200 | `application/json` code=`ebpf.status` data: `ProbeResult` |
| Semantics | Optional body `{"mode":"configured|all|local|shared","raw":bool}` (default mode `configured`). `host.ProbeEBPF` (`src/netproxyd/internal/httpapi/resources.go:121-139`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:82` |

### `GET /diagnostics/export`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:119` |
| Handler | `exportDiagnostics` `src/netproxyd/internal/httpapi/access.go:76` |
| Time budget / expensive slot | none (raw handler) / - |
| OpenAPI | `exportDiagnostics` — 下载诊断归档 (`openapi.json#/paths/~1diagnostics~1export/get`) |
| Parameters | `manager_version` (query): string (maxLength=64) — 客户端版本<br>`manager_version_code` (query): string (maxLength=20) — 客户端构建号 |
| Response 200 | `application/gzip` |
| Semantics | Raw handler. Query `manager_version` (≤64, `^[A-Za-z0-9.+_-]+$`) and `manager_version_code` (≤20 digits), both optional. Takes an expensive slot, 2-minute budget, writes a temp file in `Home/tmp/diagnostics-*`, responds `application/gzip` with `Content-Disposition: attachment; filename="NetProxy_Diagnostics.tar.gz"` (`src/netproxyd/internal/httpapi/access.go:76-130`). Content built by `host.ExportDiagnostics` (redacted). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/logs/data/ModuleLogRepository.kt:14` |

### `GET /events`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:118` |
| Handler | `streamEvents` `src/netproxyd/internal/httpapi/events.go:82` |
| Time budget / expensive slot | none (raw handler) / - |
| OpenAPI | `subscribe` — 订阅实时快照，连接明细需显式订阅 (`openapi.json#/paths/~1events/get`) |
| Parameters | `topics` (query): array<string (enum=["status", "traffic", "groups", "subscriptions", "connections"])> (minItems=1) — 逗号分隔的事件名 |
| Response 200 | `text/event-stream` |
| Semantics | Raw SSE handler; see `events-sse.md`. |
| Manager caller | `src/manager/shared/src/jvmCommonMain/kotlin/com/fanjv/netproxy/core/api/LocalHttpTransport.kt:119`<br>`src/manager/shared/src/wasmJsMain/kotlin/com/fanjv/netproxy/core/api/BrowserModuleTransport.kt:52` |

### `GET /info`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:110` |
| Handler | `info` `src/netproxyd/internal/httpapi/server.go:540` |
| Time budget / expensive slot | 5s / false |
| OpenAPI | `getInfo` — 查询宿主版本、进程、能力和内存 (`openapi.json#/paths/~1info/get`) |
| Response 200 | `application/json` code=`api.info` data: `Info` |
| Semantics | Data built inline: `api_version`=1, `version`, `version_code`, `instance_id`, `pid`, `platform`, `capabilities`, `memory` (Go runtime heap metrics — host process, not core), optional `core` (parsed once per instance from `sing-box version`: lines `sing-box version X`, `Environment: os/arch`, `Tags: a,b`), optional `interfaces` (sorted), optional `device_ipv4` (`src/netproxyd/internal/httpapi/server.go:540-575`, `:101-109`, `:522-538`; IPv4 selection `src/netproxyd/internal/httpapi/device_info.go:14-55`). Not counted as telemetry activity (`server.go:388`). Used by `Probe` as readiness check: requires `instance_id` and `pid` (`src/netproxyd/internal/httpapi/access.go:18-29`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:58`<br>`src/manager/shared/src/jvmCommonMain/kotlin/com/fanjv/netproxy/core/module/LocalHostEnvironment.kt:7`<br>`src/manager/shared/src/jvmCommonMain/kotlin/com/fanjv/netproxy/core/api/LocalHttpTransport.kt:57`<br>`src/manager/shared/src/wasmJsMain/kotlin/com/fanjv/netproxy/core/api/BrowserModuleTransport.kt:21` |

### `GET /logs`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:71` |
| Handler | `readLogs` `src/netproxyd/internal/httpapi/resources.go:141` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getLogs` — 读取脱敏日志 (`openapi.json#/paths/~1logs/get`) |
| Parameters | `kind` (query): string (enum=["service", "core"]) — 日志类型<br>`lines` (query): integer (minimum=1, maximum=2000) — 尾部行数 |
| Response 200 | `application/json` code=`logs.show` data: `LogSnapshot` |
| Semantics | Query `kind` = `service` (default) or `core`; `lines` 1–2000 (default 200) (`src/netproxyd/internal/httpapi/resources.go:141-159`, `:177-186`). `host.ReadLog`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/logs/data/ModuleLogRepository.kt:21` |

### `DELETE /logs`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:72` |
| Handler | `clearLogs` `src/netproxyd/internal/httpapi/resources.go:161` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `clearLogs` — 清空指定日志 (`openapi.json#/paths/~1logs/delete`) |
| Parameters | `kind` (query): string (enum=["service", "core"]) — 日志类型 |
| Response 200 | `application/json` code=`logs.cleared` data: `LogKind` |
| Semantics | Query `kind` as above; empty body (`src/netproxyd/internal/httpapi/resources.go:161-175`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/logs/data/ModuleLogRepository.kt:37` |

### `GET /mode`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:49` |
| Handler | `readMode` `src/netproxyd/internal/httpapi/resources.go:83` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getMode` — 查询持久模式及实际运行模式 (`openapi.json#/paths/~1mode/get`) |
| Response 200 | `application/json` code=`mode.current` data: `ModeState` |
| Semantics | `host.ReadMode` (`src/netproxyd/internal/httpapi/resources.go:83-89`). **Not called by the manager** (manager uses SSE `status.outbound_mode`). |
| Manager caller | **not called by the Kotlin manager** (grep of `src/manager`, non-test) |

### `PUT /mode`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:50` |
| Handler | `saveMode` `src/netproxyd/internal/httpapi/resources.go:91` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `setMode` — 设置出站模式，取值来自可用模式 (`openapi.json#/paths/~1mode/put`) |
| Request body | required: `ModeWrite` |
| Response 200 | `application/json` code=`mode.changed` data: `ModeState` |
| Semantics | Body `{"mode":string}`; blank → 400. `host.ApplyMode` (`src/netproxyd/internal/httpapi/resources.go:91-103`). Runtime-sync failures surface as `502 mode.runtime_sync_failed` with `data.persisted`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:50` |

### `GET /network/wifi`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:64` |
| Handler | `listWiFi` `src/netproxyd/internal/httpapi/resources.go:105` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `listWifi` — 列出已保存的无线网络 (`openapi.json#/paths/~1network~1wifi/get`) |
| Response 200 | `application/json` code=`network.wifi_list` data: `Wifi` |
| Semantics | `worker.SavedWiFiNetworks` → `{"ssids":[...]}` (`src/netproxyd/internal/httpapi/resources.go:105-111`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:87` |

### `GET /nodes`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:42` |
| Handler | `readNodes` `src/netproxyd/internal/httpapi/nodes.go:16` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `listNodes` — 列出全部或指定分组的节点 (`openapi.json#/paths/~1nodes/get`) |
| Parameters | `group_id` (query): string — 资源 ID |
| Response 200 | `application/json` code=`node.list` data: array<`GroupSnapshot`> |
| Semantics | Query `group_id` optional (`src/netproxyd/internal/httpapi/request.go:47-54`). `service.ReadNodes` (`src/netproxyd/internal/httpapi/nodes.go:16-23`). **Not called by the manager.** |
| Manager caller | **not called by the Kotlin manager** (grep of `src/manager`, non-test) |

### `POST /nodes`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:45` |
| Handler | `addNode` `src/netproxyd/internal/httpapi/nodes.go:66` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `addNode` — 添加节点到指定本地分组 (`openapi.json#/paths/~1nodes/post`) |
| Request body | required: `AddNode` |
| Response 201 | `application/json` code=`node.added` data: `MutationResult` |
| Semantics | Body `{group_id, content, allow_insecure?}`; `content` non-blank: share links / JSON (`src/netproxyd/internal/httpapi/nodes.go:47-73`). HTTP 201. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:15` |

### `PUT /nodes`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:46` |
| Handler | `editNode` `src/netproxyd/internal/httpapi/nodes.go:75` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `replaceNode` — 完整替换指定节点；使用原标签定位 (`openapi.json#/paths/~1nodes/put`) |
| Parameters | `group_id` (query, required): string — 资源 ID<br>`node_tag` (query, required): string — 节点原始标签 |
| Request body | required: `NodeContent` |
| Response 200 | `application/json` code=`node.edited` data: `MutationResult` |
| Semantics | Query `group_id` + `node_tag`; body `{content, allow_insecure?}` (`src/netproxyd/internal/httpapi/nodes.go:75-92`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:24` |

### `DELETE /nodes`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:47` |
| Handler | `removeNode` `src/netproxyd/internal/httpapi/nodes.go:94` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `removeNode` — 删除指定节点 (`openapi.json#/paths/~1nodes/delete`) |
| Parameters | `group_id` (query, required): string — 资源 ID<br>`node_tag` (query, required): string — 节点原始标签 |
| Response 200 | `application/json` code=`node.removed` data: `MutationResult` |
| Semantics | Query `group_id` + `node_tag`; empty body (`src/netproxyd/internal/httpapi/nodes.go:94-104`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:33` |

### `GET /nodes/detail`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:43` |
| Handler | `readNode` `src/netproxyd/internal/httpapi/nodes.go:25` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getNode` — 读取原始节点，含凭据 (`openapi.json#/paths/~1nodes~1detail/get`) |
| Parameters | `group_id` (query, required): string — 资源 ID<br>`node_tag` (query, required): string — 节点原始标签 |
| Response 200 | `application/json` code=`node.loaded` data: `Document` |
| Semantics | Query `group_id` + `node_tag` required. Returns the node's raw provider JSON document (`jsontext.Value`, sing-box outbound schema) as `data` (`src/netproxyd/internal/httpapi/nodes.go:25-36`). Sensitive. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:30` |

### `GET /nodes/export`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:44` |
| Handler | `exportNode` `src/netproxyd/internal/httpapi/nodes.go:38` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `exportNode` — 生成节点分享链接，含凭据 (`openapi.json#/paths/~1nodes~1export/get`) |
| Parameters | `group_id` (query, required): string — 资源 ID<br>`node_tag` (query, required): string — 节点原始标签 |
| Response 200 | `application/json` code=`node.exported` data: `ExportedNode` |
| Semantics | Query `group_id` + `node_tag`; returns share link (`sharelink.Result`) (`src/netproxyd/internal/httpapi/nodes.go:38-45`). Sensitive. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:31` |

### `POST /nodes/import`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:48` |
| Handler | `importNodes` `src/netproxyd/internal/httpapi/nodes.go:106` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `importNodes` — 导入到指定本地分组 (`openapi.json#/paths/~1nodes~1import/post`) |
| Request body | required: `AddNode` |
| Response 200 | `application/json` code=`node.imported` data: `MutationResult` |
| Semantics | Same body as `POST /nodes`; file import semantics (`src/netproxyd/internal/httpapi/nodes.go:106-113`). Returns 200 (not 201). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/catalog/data/NodeRepository.kt:19` |

### `GET /policy-groups`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:39` |
| Handler | `readPolicyGroups` `src/netproxyd/internal/httpapi/policy.go:12` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `listPolicies` — 读取策略组；指定来源可强制读取持久配置 (`openapi.json#/paths/~1policy-groups/get`) |
| Parameters | `source` (query): string (enum=["config"]) — 强制读取配置 |
| Response 200 | `application/json` code=`policy.groups` data: `PolicySnapshot` |
| Semantics | Query `source` absent → live/runtime snapshot `host.ReadPolicyGroups`; `source=config` → `service.ReadConfiguredPolicyGroups` (from static config); other → 400 (`src/netproxyd/internal/httpapi/policy.go:12-27`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/proxy/data/PolicyRepository.kt:154`<br>`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/proxy/data/PolicyRepository.kt:157` |

### `POST /policy-groups/delay`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:41` |
| Handler | `requestPolicyDelay` `src/netproxyd/internal/httpapi/policy.go:46` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `measureDelay` — 发起策略组测速 (`openapi.json#/paths/~1policy-groups~1delay/post`) |
| Request body | required: `PolicyTarget` |
| Response 202 | `application/json` code=`policy.delay_requested` data: `PolicyTarget` |
| Semantics | Body `PolicyTarget {core_started_at_millis, group_tag}`; HTTP 202 echoes the target; results arrive via SSE `groups` (`src/netproxyd/internal/httpapi/policy.go:46-53`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/proxy/data/PolicyRepository.kt:173` |

### `POST /policy-groups/select`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:40` |
| Handler | `selectPolicyGroup` `src/netproxyd/internal/httpapi/policy.go:29` |
| Time budget / expensive slot | 120s / false |
| OpenAPI | `selectMember` — 选择成员；停服时实例标识传0，运行中传当前实例标识 (`openapi.json#/paths/~1policy-groups~1select/post`) |
| Request body | required: `Select` |
| Response 200 | `application/json` code=`policy.selected` data: `PolicySnapshot` |
| Semantics | Body `{core_started_at_millis:int64 (required; 0 when stopped and only if can_select_offline), group_tag, member_tag}`; missing core id → `400 policy.invalid` (`src/netproxyd/internal/httpapi/policy.go:29-44`). Returns the new `PolicySnapshot`. Core changed → `409 policy.core_changed`; unknown outcome → `502 policy.outcome_unknown`. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/proxy/data/PolicyRepository.kt:166` |

### `GET /service`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:27` |
| Handler | `readService` `src/netproxyd/internal/httpapi/resources.go:75` |
| Time budget / expensive slot | 30s / false |
| OpenAPI | `getService` — 读取服务状态与核心身份 (`openapi.json#/paths/~1service/get`) |
| Response 200 | `application/json` code=`service.status` data: `Status` |
| Semantics | `host.ManageService(ctx, options, "status")` and returns only `.Status` (`src/netproxyd/internal/httpapi/resources.go:75-81`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:17` |

### `POST /service/check`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:28-36` |
| Handler | `(inline → host.ManageService)` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `checkService` — 检查服务配置 (`openapi.json#/paths/~1service~1check/post`) |
| Response 200 | `application/json` code=`service.check` data: `ServiceResult` |
| Semantics | Same wrapper as other actions (`resources.go:28-36`): runs the full configuration check without starting the core (see `lifecycle.md`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:73` |

### `POST /service/reload`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:28-36` |
| Handler | `(inline → host.ManageService)` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `reloadService` — 重载代理配置 (`openapi.json#/paths/~1service~1reload/post`) |
| Response 200 | `application/json` code=`service.reload` data: `ServiceResult` |
| Semantics | Empty body. `host.ManageService(ctx, options, action)`; code `service.<action>`, data `ServiceResult` (`src/netproxyd/internal/httpapi/resources.go:28-36`). `stop` is the only action not using an expensive slot. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:43-45` |

### `POST /service/reset`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:44,111` |
| Handler | `reset` `src/netproxyd/internal/httpapi/server.go:214` |
| Time budget / expensive slot | 1m / false |
| OpenAPI | `resetService` — 清除全部数据 (`openapi.json#/paths/~1service~1reset/post`) |
| Request body | required: {instance_id: string (minLength=1), confirm: const `true`} |
| Response 200 | `application/json` code=`service.reset` data: {reset: const `true`} |
| Semantics | Body `{"confirm":true,"instance_id":"<current>"}` (both required: `confirm` must be true and `instance_id` non-empty, else 400). Wrong instance → `409 config.conflict`; already stopping or no reset hook → `409 api.busy`. Closes admission, stops SSE, drains in-flight requests, then runs `ResetData` (`src/netproxyd/internal/httpapi/server.go:214-244`). Irreversible; see `lifecycle.md` §Reset. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:61` |

### `POST /service/restart`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:28-36` |
| Handler | `(inline → host.ManageService)` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `restartService` — 重启代理并重新确认核心身份 (`openapi.json#/paths/~1service~1restart/post`) |
| Response 200 | `application/json` code=`service.restart` data: `ServiceResult` |
| Semantics | Empty body. `host.ManageService(ctx, options, action)`; code `service.<action>`, data `ServiceResult` (`src/netproxyd/internal/httpapi/resources.go:28-36`). `stop` is the only action not using an expensive slot. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:43-45` |

### `POST /service/start`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:28-36` |
| Handler | `(inline → host.ManageService)` |
| Time budget / expensive slot | 120s / true |
| OpenAPI | `startService` — 启动代理 (`openapi.json#/paths/~1service~1start/post`) |
| Response 200 | `application/json` code=`service.start` data: `ServiceResult` |
| Semantics | Empty body. `host.ManageService(ctx, options, action)`; code `service.<action>`, data `ServiceResult` (`src/netproxyd/internal/httpapi/resources.go:28-36`). `stop` is the only action not using an expensive slot. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:43-45` |

### `POST /service/stop`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:28-36` |
| Handler | `(inline → host.ManageService)` |
| Time budget / expensive slot | 120s / false |
| OpenAPI | `stopService` — 停止代理，管理宿主继续运行 (`openapi.json#/paths/~1service~1stop/post`) |
| Response 200 | `application/json` code=`service.stop` data: `ServiceResult` |
| Semantics | Empty body. `host.ManageService(ctx, options, action)`; code `service.<action>`, data `ServiceResult` (`src/netproxyd/internal/httpapi/resources.go:28-36`). `stop` is the only action not using an expensive slot. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:43-45` |

### `GET /tailscale`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:115` |
| Handler | `tailscale` `src/netproxyd/internal/httpapi/tailscale.go:12` |
| Time budget / expensive slot | 5s / true |
| OpenAPI | `getTailscale` — 查看受管 Tailscale 端点与可见设备 (`openapi.json#/paths/~1tailscale/get`) |
| Response 200 | `application/json` code=`tailscale.status` data: `TailStatus` |
| Semantics | Through the core Service API (`TailscaleStatus`); any failure → `502 tailscale.unavailable` (`src/netproxyd/internal/httpapi/tailscale.go:12-49`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/settings/presentation/TailscaleViewModel.kt:75` |

### `POST /tailscale/session`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:116` |
| Handler | `tailscale` `src/netproxyd/internal/httpapi/tailscale.go:12` |
| Time budget / expensive slot | 2m / false |
| OpenAPI | `loginTailscale` — 使用浏览器或认证密钥登录 Tailscale (`openapi.json#/paths/~1tailscale~1session/post`) |
| Request body | optional: {auth_key?: string (maxLength=4096, pattern="^\\S+$"), control_url?: string (pattern="^https://[^/?#@\\s]+$")} |
| Response 200 | `application/json` code=`tailscale.session` data: {accepted: const `true`} |
| Semantics | Optional body `{auth_key?:string, control_url?:string}`; `control_url` only allowed with `auth_key`. With key → `host.LoginTailscale` (writes the key into the runtime config and reloads); without body → Service API `TailscaleReauthenticate`. Returns `{accepted:true}` (`src/netproxyd/internal/httpapi/tailscale.go:12-59`, `src/netproxyd/internal/serviceapi/tailscale.go:143-150`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/settings/presentation/TailscaleViewModel.kt:139` |

### `DELETE /tailscale/session`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/server.go:117` |
| Handler | `tailscale` `src/netproxyd/internal/httpapi/tailscale.go:12` |
| Time budget / expensive slot | 20s / false |
| OpenAPI | `logoutTailscale` — 退出 Tailscale 登录 (`openapi.json#/paths/~1tailscale~1session/delete`) |
| Response 200 | `application/json` code=`tailscale.session` data: {accepted: const `true`} |
| Semantics | Empty body → Service API `TailscaleLogout` (`src/netproxyd/internal/httpapi/tailscale.go:50-55`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/settings/presentation/TailscaleViewModel.kt:146` |

### `GET /traffic/usage`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/activity.go:25` |
| Handler | `readUsage` `src/netproxyd/internal/httpapi/activity.go:76` |
| Time budget / expensive slot | 15s / true |
| OpenAPI | `readUsage` — 查看流量统计 (`openapi.json#/paths/~1traffic~1usage/get`) |
| Parameters | `period` (query): string (enum=["day", "week", "month"]) — 按服务端当地日期统计，默认日<br>`offset` (query): integer (minimum=0, maximum=92) — 向前偏移的周期数，默认 0<br>`dimension` (query): string (enum=["app", "domain", "node"]) — 与 value 同时指定，按应用、域名或节点筛选<br>`value` (query): string — 精确匹配，空串表示未知 |
| Response 200 | `application/json` code=`traffic.usage` data: `TrafficUsage` |
| Semantics | Query `period` = `day` (default) / `week` / `month`; `offset` 0–92; `dimension` ∈ {`app`,`domain`,`node`} and `value` must be given together (`src/netproxyd/internal/httpapi/activity.go:76-100`). Reads `data/usage.db` aggregates. |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/activity/data/ActivityRepository.kt:102` |

### `DELETE /traffic/usage`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/activity.go:26` |
| Handler | `clearUsage` `src/netproxyd/internal/httpapi/activity.go:102` |
| Time budget / expensive slot | 10s / false |
| OpenAPI | `clearUsage` — 清空历史并保留开关状态 (`openapi.json#/paths/~1traffic~1usage/delete`) |
| Response 200 | `application/json` code=`traffic.cleared` data: {enabled: boolean} |
| Semantics | Empty body → `{enabled:bool}` (`src/netproxyd/internal/httpapi/activity.go:102-108`). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/feature/activity/data/ActivityRepository.kt:110` |

### `GET /updates/latest`

| | |
|---|---|
| Registered | `src/netproxyd/internal/httpapi/resources.go:26` |
| Handler | `latestRelease` `src/netproxyd/internal/httpapi/updates.go:14` |
| Time budget / expensive slot | 30s / true |
| OpenAPI | `latestRelease` — 检查所选通道的最新版本，不下载或执行安装程序 (`openapi.json#/paths/~1updates~1latest/get`) |
| Parameters | `channel` (query): string (enum=["stable", "nightly"]) — 正式版或测试版。默认正式版。 |
| Response 200 | `application/json` code=`update.latest` data: {version: string, version_code: integer (minimum=1)} |
| Semantics | Query `channel` = `stable` (default) or `nightly`. Fetches `https://github.com/NetProxy-Project/NetProxy/releases/{latest/download|download/nightly}/update.json` (12 s, ≤16 KiB), requires `version` (1–64 chars) and `versionCode` ≥ 1, returns `{version, version_code}`; any failure → `502 update.unavailable` (`src/netproxyd/internal/httpapi/updates.go:14-53`). **KiteProxy must point this at its own release feed** (open question). |
| Manager caller | `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/config/ConfigRepository.kt:69` |

## 11. Error codes

All codes in `openapi.json#/x-error-codes`, with their HTTP status class and the first literal occurrence in Go source (a code may be raised at several places). "domain" codes have no fixed status of their own: they fall back to `failureStatus` (usually 500, or 422 for `inbound.ValidationError`).

| Code | HTTP | First literal in source |
|---|---|---|
| `android.invalid_output` | domain | `src/netproxyd/internal/androidplatform/client.go:56` |
| `android.query_failed` | domain | `src/netproxyd/internal/androidplatform/client.go:60` |
| `android.unavailable` | domain | `src/netproxyd/internal/androidplatform/client.go:46` |
| `api.body_too_large` | 413 | `src/netproxyd/internal/httpapi/server.go:465` |
| `api.busy` | 409 | `src/netproxyd/internal/httpapi/server.go:417` (+1 more) |
| `api.canceled` | 408 | `src/netproxyd/internal/contract/result.go:43` (+1 more) |
| `api.encode_failed` | 500 | `src/netproxyd/internal/httpapi/server.go:448` |
| `api.event_too_large` | domain | `src/netproxyd/internal/httpapi/events.go:275` |
| `api.forbidden` | 403 | `src/netproxyd/internal/httpapi/server.go:267` (+2 more) |
| `api.host_invalid` | 403 | `src/netproxyd/internal/httpapi/server.go:304` |
| `api.internal_error` | 500 | `src/netproxyd/internal/contract/result.go:36` |
| `api.invalid_request` | 400 | `src/netproxyd/internal/httpapi/server.go:415` (+1 more) |
| `api.method_not_allowed` | 405 | `src/netproxyd/internal/httpapi/server.go:136` |
| `api.not_found` | 404 | `src/netproxyd/internal/httpapi/server.go:139` |
| `api.origin_invalid` | 403 | `src/netproxyd/internal/httpapi/server.go:254` |
| `api.query_invalid` | 400 | `src/netproxyd/internal/httpapi/server.go:312` (+2 more) |
| `api.stopping` | 503 | `src/netproxyd/internal/httpapi/server.go:339` |
| `api.timeout` | 504 | `src/netproxyd/internal/contract/result.go:41` (+1 more) |
| `api.unauthorized` | 401 | `src/netproxyd/internal/httpapi/server.go:328` |
| `api.unsupported_media_type` | 415 | `src/netproxyd/internal/httpapi/server.go:462` |
| `app.icon.not_found` | 404 | `src/netproxyd/internal/httpapi/apps.go:130` (+1 more) |
| `catalog.provider_conflict` | 409 | `src/netproxyd/internal/host/catalog_runtime.go:44` (+3 more) |
| `catalog.provider_in_use` | 409 | `src/netproxyd/internal/host/catalog_runtime.go:268` (+1 more) |
| `catalog.provider_missing` | 422 | `src/netproxyd/internal/host/catalog_runtime.go:100` (+2 more) |
| `config.conflict` | 409 | `src/netproxyd/internal/contract/result.go:46` (+2 more) |
| `config.rollback_failed` | domain | `src/netproxyd/internal/host/config_transaction.go:345` (+1 more) |
| `connections.unavailable` | 502 | `src/netproxyd/internal/httpapi/activity.go:30` (+2 more) |
| `ebpf.dns_mode_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:90` |
| `ebpf.fakeip_icmp_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:22` |
| `ebpf.local_cgroup_path_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:30` |
| `ebpf.local_data_plane_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:27` |
| `ebpf.mac_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:65` |
| `ebpf.network_invalid` | domain | `src/netproxyd/internal/inbound/config.go:329` |
| `ebpf.path_required` | domain | `src/netproxyd/internal/inbound/ebpf.go:16` |
| `ebpf.port_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:75` |
| `ebpf.port_range_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:82` |
| `ebpf.shared_data_plane_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:45` |
| `ebpf.shared_interface_required` | domain | `src/netproxyd/internal/inbound/ebpf.go:48` (+1 more) |
| `ebpf.status_failed` | domain | `src/netproxyd/internal/host/ebpf.go:22` |
| `ebpf.status_invalid` | 422 | `src/netproxyd/internal/host/ebpf.go:38` (+1 more) |
| `ebpf.udp_timeout` | domain | `src/netproxyd/internal/inbound/ebpf.go:19` |
| `ebpf.udp_timeout_invalid` | domain | `src/netproxyd/internal/inbound/ebpf.go:19` |
| `ebpf.unsupported` | 422 | `src/netproxyd/internal/host/ebpf.go:54` (+1 more) |
| `inbound.android_user_invalid` | domain | `src/netproxyd/internal/inbound/applications.go:27` (+1 more) |
| `inbound.app_filter_conflict` | domain | `src/netproxyd/internal/inbound/filters.go:14` |
| `inbound.app_mode_invalid` | domain | `src/netproxyd/internal/inbound/config.go:179` (+1 more) |
| `inbound.backend_invalid` | domain | `src/netproxyd/internal/inbound/config.go:149` (+1 more) |
| `inbound.cleanup_unconfirmed` | domain | `src/netproxyd/internal/contract/result.go:48` |
| `inbound.config_invalid` | domain | `src/netproxyd/internal/inbound/config.go:116` (+6 more) |
| `inbound.field_required` | domain | `src/netproxyd/internal/inbound/config.go:101` (+1 more) |
| `inbound.native_invalid` | domain | `src/netproxyd/internal/inbound/config.go:217` (+1 more) |
| `inbound.object_required` | domain | `src/netproxyd/internal/inbound/config.go:126` |
| `inbound.package_invalid` | domain | `src/netproxyd/internal/inbound/applications.go:23` |
| `inbound.package_list_failed` | domain | `src/netproxyd/internal/inbound/applications.go:158` (+2 more) |
| `inbound.package_list_invalid` | domain | `src/netproxyd/internal/inbound/applications.go:176` (+2 more) |
| `inbound.resolver_required` | domain | `src/netproxyd/internal/inbound/runtime.go:242` |
| `inbound.restart_required` | domain | `src/netproxyd/internal/host/lifecycle.go:350` |
| `inbound.root_policy_invalid` | domain | `src/netproxyd/internal/inbound/config.go:157` |
| `inbound.root_user_conflict` | domain | `src/netproxyd/internal/inbound/config.go:303` |
| `inbound.section_invalid` | domain | `src/netproxyd/internal/inbound/config.go:83` |
| `inbound.static_conflict` | domain | `src/netproxyd/internal/host/config.go:576` |
| `inbound.tag_invalid` | domain | `src/netproxyd/internal/inbound/config.go:172` (+1 more) |
| `inbound.type_invalid` | domain | `src/netproxyd/internal/inbound/config.go:169` (+1 more) |
| `inbound.uid_range_invalid` | domain | `src/netproxyd/internal/inbound/filters.go:32` |
| `metadata.commit_failed` | domain | `src/netproxyd/internal/subscription/update.go:530` |
| `mode.invalid` | 422 | `src/netproxyd/internal/host/mode.go:40` (+1 more) |
| `mode.runtime_sync_failed` | 502 | `src/netproxyd/internal/host/mode.go:65` (+1 more) |
| `mode.unavailable` | 422 | `src/netproxyd/internal/host/network.go:161` (+2 more) |
| `network.direct_route_required` | 422 | `src/netproxyd/internal/host/network.go:245` (+1 more) |
| `node.runtime_sync_failed` | 502 | `src/netproxyd/internal/httpapi/server.go:425` |
| `policy.api_failed` | 502 | `src/netproxyd/internal/httpapi/server.go:425` |
| `policy.cache_failed` | domain | `src/netproxyd/internal/host/policy_cache.go:90` |
| `policy.config_invalid` | 422 | `src/netproxyd/internal/httpapi/server.go:429` |
| `policy.core_changed` | 409 | `src/netproxyd/internal/httpapi/server.go:417` |
| `policy.group_not_found` | 404 | `src/netproxyd/internal/httpapi/server.go:419` |
| `policy.invalid` | 400 | `src/netproxyd/internal/httpapi/policy.go:39` (+1 more) |
| `policy.member_not_found` | 404 | `src/netproxyd/internal/httpapi/server.go:419` |
| `policy.not_selectable` | 422 | `src/netproxyd/internal/httpapi/server.go:429` |
| `policy.outcome_unknown` | 502 | `src/netproxyd/internal/httpapi/server.go:425` |
| `provider.invalid` | domain | `src/netproxyd/internal/convert/convert.go:154` (+2 more) |
| `service.api_auth` | domain | `src/netproxyd/internal/host/lifecycle_diagnostics.go:77` |
| `service.api_timeout` | domain | `src/netproxyd/internal/host/lifecycle_diagnostics.go:86` |
| `service.api_unavailable` | domain | `src/netproxyd/internal/host/lifecycle_diagnostics.go:73` |
| `service.cgroup_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:238` |
| `service.cleanup_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:312` (+1 more) |
| `service.config_invalid` | domain | `src/netproxyd/internal/host/lifecycle.go:200` (+1 more) |
| `service.core_exit` | domain | `src/netproxyd/internal/host/lifecycle.go:695` (+1 more) |
| `service.core_fatal` | domain | `src/netproxyd/internal/host/lifecycle_diagnostics.go:154` |
| `service.instance_unchanged` | domain | `src/netproxyd/internal/host/lifecycle_diagnostics.go:94` |
| `service.launch_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:210` (+1 more) |
| `service.mode_sync_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:256` (+1 more) |
| `service.prepare_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:193` |
| `service.ready_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:251` (+1 more) |
| `service.stop_failed` | domain | `src/netproxyd/internal/host/lifecycle.go:301` (+1 more) |
| `subscription.busy` | 409 | `src/netproxyd/internal/host/catalog_runtime.go:174` (+12 more) |
| `subscription.canceled` | 408 | `src/netproxyd/internal/httpapi/server.go:423` (+5 more) |
| `subscription.commit_failed` | domain | `src/netproxyd/internal/subscription/update.go:473` |
| `subscription.conflict` | 409 | `src/netproxyd/internal/httpapi/server.go:417` (+2 more) |
| `subscription.convert_failed` | domain | `src/netproxyd/internal/subscription/update.go:350` (+2 more) |
| `subscription.edit_failed` | domain | `src/netproxyd/internal/subscription/edit.go:239` |
| `subscription.edit_invalid` | 422 | `src/netproxyd/internal/httpapi/server.go:428` (+3 more) |
| `subscription.interval_too_short` | 422 | `src/netproxyd/internal/httpapi/server.go:427` (+1 more) |
| `subscription.invalid_group` | 422 | `src/netproxyd/internal/httpapi/server.go:427` (+1 more) |
| `subscription.invalid_target` | 422 | `src/netproxyd/internal/httpapi/server.go:427` (+4 more) |
| `subscription.metadata_read_failed` | domain | `src/netproxyd/internal/httpapi/catalog.go:130` (+5 more) |
| `subscription.not_found` | 404 | `src/netproxyd/internal/httpapi/catalog.go:178` |
| `subscription.persisted_effect_failed` | domain | `src/netproxyd/internal/worker/worker.go:532` |
| `subscription.progress_write_failed` | domain | `src/netproxyd/internal/subscription/update.go:337` (+4 more) |
| `subscription.proxy_mode_invalid` | 422 | `src/netproxyd/internal/httpapi/server.go:428` (+1 more) |
| `subscription.read_only` | 422 | `src/netproxyd/internal/httpapi/catalog.go:127` (+2 more) |
| `subscription.recovery_failed` | domain | `src/netproxyd/internal/subscription/edit.go:99` (+6 more) |
| `subscription.redirect_rejected` | domain | `src/netproxyd/internal/subscription/update.go:345` |
| `subscription.runtime_sync_failed` | 502 | `src/netproxyd/internal/httpapi/server.go:425` (+2 more) |
| `subscription.stage_failed` | domain | `src/netproxyd/internal/subscription/update.go:303` (+2 more) |
| `subscription.text_invalid` | 422 | `src/netproxyd/internal/httpapi/server.go:428` (+1 more) |
| `subscription.timeout_invalid` | 422 | `src/netproxyd/internal/httpapi/server.go:428` (+1 more) |
| `subscription.update_failed` | domain | `src/netproxyd/internal/host/subscriptions.go:265` |
| `tailscale.unavailable` | 502 | `src/netproxyd/internal/httpapi/server.go:425` (+1 more) |
| `tun.address_invalid` | domain | `src/netproxyd/internal/inbound/tun.go:18` |
| `tun.address_required` | domain | `src/netproxyd/internal/inbound/tun.go:14` |
| `tun.auto_route_required` | domain | `src/netproxyd/internal/inbound/tun.go:11` |
| `tun.dns_mode_invalid` | domain | `src/netproxyd/internal/inbound/tun.go:22` |
| `tun.interface_required` | domain | `src/netproxyd/internal/host/config.go:608` |
| `tun.legacy_field` | domain | `src/netproxyd/internal/inbound/config.go:244` |
| `tun.routing_mark_conflict` | 422 | `src/netproxyd/internal/host/config.go:665` (+1 more) |
| `tun.udp_timeout` | domain | `src/netproxyd/internal/inbound/tun.go:25` |
| `tun.udp_timeout_invalid` | domain | `src/netproxyd/internal/inbound/tun.go:25` |
| `update.unavailable` | 502 | `src/netproxyd/internal/httpapi/server.go:425` (+1 more) |

Codes that appear as string literals in Go source but are **not** listed in `x-error-codes`. Their role (response code vs. log/diagnostic code) was not verified for every site; a port should treat them as possible `code` values with status from `failureStatus` (i.e. 500 unless wrapped):

| Code | Location |
|---|---|
| `clash.invalid` | `src/netproxyd/internal/convert/convert.go:92` |
| `clash.protocol_unsupported` | `src/netproxyd/internal/convert/convert.go:101` |
| `header.profile_update_interval_invalid` | `src/netproxyd/internal/fetch/fetch.go:324` |
| `header.subscription_userinfo_invalid` | `src/netproxyd/internal/fetch/fetch.go:351` |
| `input.empty` | `src/netproxyd/internal/convert/convert.go:68` |
| `input.no_nodes` | `src/netproxyd/internal/convert/convert.go:149` |
| `link.invalid` | `src/netproxyd/internal/convert/convert.go:35` |
| `tun.unsupported_field` | `src/netproxyd/internal/inbound/desktop.go:89` |
| `metadata.write_failed` | `src/netproxyd/internal/subscription/update.go:467` |
| `provider.empty` | `src/netproxyd/internal/subscription/update.go:375` |
| `provider.read_failed` | `src/netproxyd/internal/subscription/update.go:391` |
| `service.api_refused` | `src/netproxyd/internal/host/lifecycle_diagnostics.go:88` |
| `service.api_version` | `src/netproxyd/internal/host/lifecycle_diagnostics.go:90` |
| `service.cancelled` | `src/netproxyd/internal/host/lifecycle_diagnostics.go:84` |
| `service.no_instance` | `src/netproxyd/internal/host/lifecycle_diagnostics.go:92` |
| `service.config_check_cancelled` | `src/netproxyd/internal/host/lifecycle.go:638` |
| `config.unsafe_recovery` | `src/netproxyd/internal/host/config_transaction.go:348` |

## 12. Schemas (`openapi.json#/components/schemas`)

Rendered from the OpenAPI components. "Go:" gives the Go struct whose JSON tags match the schema exactly (automatic tag-set match, so the struct is the serialisation source); "closest Go struct" is a partial match only. Schemas without a Go struct are built from `map[string]any` in the handler (e.g. `Info` in `server.go:558-574`, `Traffic` in `events_core.go:346-349`).

#### `GroupSnapshot`

Source: `openapi.json#/components/schemas/GroupSnapshot`; Go: `src/netproxyd/internal/catalog/catalog.go:60-63` `GroupSnapshot` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `group` | `GroupSummary` | yes |  |
| `nodes` | array<`NodeSummary`> | yes |  |

#### `GroupItem`

Source: `openapi.json#/components/schemas/GroupItem`; Go: `src/netproxyd/internal/serviceapi/client.go:95-101` `GroupItem` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `tag` | string | yes |  |
| `type` | string | yes |  |
| `display_name` | string | no |  |
| `url_test_time` | integer | no |  |
| `url_test_delay` | integer | no | 延迟（毫秒） |

#### `Group`

Source: `openapi.json#/components/schemas/Group`; Go: `src/netproxyd/internal/serviceapi/client.go:103-112` `Group` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `tag` | string | yes |  |
| `type` | string | yes |  |
| `selectable` | boolean | yes |  |
| `selected` | string | no |  |
| `expanded` | boolean | yes |  |
| `items` | array<`GroupItem`> | yes |  |
| `configured_default` | string | no |  |
| `unavailable_providers` | array<string> | no |  |

#### `ServiceResult`

Source: `openapi.json#/components/schemas/ServiceResult`; Go: `src/netproxyd/internal/host/lifecycle.go:34-37` `ServiceResult` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `action` | string | yes |  |
| `status` | `Status` | yes |  |

#### `ModeState`

Source: `openapi.json#/components/schemas/ModeState`; Go: `src/netproxyd/internal/service/control.go:81-85` `ModeState` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `mode` | string | yes |  |
| `runtime_mode` | string | no |  |
| `available` | array<string> | yes |  |

#### `MutationResult`

Source: `openapi.json#/components/schemas/MutationResult`; Go: `src/netproxyd/internal/catalog/mutate.go:20-25` `MutationResult` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `group_id` | string | yes | 资源分组 ID |
| `node_count` | integer | yes |  |
| `revision` | integer | yes | 修订标识；配置写入须原样传回 |
| `structure_changed` | boolean | yes |  |

#### `EditResult`

Source: `openapi.json#/components/schemas/EditResult`; Go: `src/netproxyd/internal/subscription/edit.go:41-53` `EditResult` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `group_id` | string | yes | 资源分组 ID |
| `name_changed` | boolean | yes |  |
| `requires_update` | boolean | yes |  |
| `node_count` | integer | yes |  |
| `revision` | integer | yes | 修订标识；配置写入须原样传回 |
| `structure_changed` | boolean | yes |  |
| `not_modified` | boolean | yes |  |
| `persisted` | boolean | yes |  |
| `runtime_synced` | boolean | yes |  |
| `runtime_sync_state` | string | yes |  |
| `runtime_sync_pending` | boolean | yes |  |

#### `Summary`

Source: `openapi.json#/components/schemas/Summary`; Go: `src/netproxyd/internal/worker/worker.go:92-96` `Summary` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `updated` | array<string> | yes |  |
| `failed` | array<string> | yes |  |
| `nearest` | integer | yes |  |

#### `ConfigDocument`

Source: `openapi.json#/components/schemas/ConfigDocument`; Go: `src/netproxyd/internal/host/config.go:39-45` `ConfigDocument` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `filename` | string | yes |  |
| `category` | string | yes |  |
| `editable` | boolean | yes |  |
| `section` | string | no |  |

#### `LogSnapshot`

Source: `openapi.json#/components/schemas/LogSnapshot`; Go: `src/netproxyd/internal/host/logs.go:58-62` `LogSnapshot` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `kind` | string | yes |  |
| `content` | string | yes | 原始文本，不接受设备文件路径 |
| `entries` | array<`Entry`> | yes |  |

#### `Entry`

Source: `openapi.json#/components/schemas/Entry`; Go: `src/netproxyd/internal/logfile/logfile.go:25-33` `Entry` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `timestamp` | string | yes |  |
| `level` | string | yes |  |
| `component` | string | yes |  |
| `event` | string | yes |  |
| `result` | string | yes |  |
| `error_code` | string | yes |  |
| `message` | string | yes |  |

#### `NodeSummary`

Source: `openapi.json#/components/schemas/NodeSummary`; Go: `src/netproxyd/internal/provider/document.go:41-46` `NodeSummary` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `tag` | string | yes |  |
| `protocol` | string | yes |  |
| `server` | string | no |  |
| `port` | integer (minimum=0) | no |  |

#### `ProbeReport`

Source: `openapi.json#/components/schemas/ProbeReport`; Go: `src/netproxyd/internal/inbound/diagnostic.go:132-146` `ProbeReport` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `platform` | string | yes |  |
| `kernel_release` | string | yes |  |
| `architecture` | string | yes |  |
| `mode` | string | yes |  |
| `local_data_plane` | string | no |  |
| `shared_data_plane` | string | no |  |
| `network` | array<string> | yes |  |
| `ipv6` | boolean | yes |  |
| `findings` | array<`ProbeFinding`> | yes |  |
| `preflight` | boolean | yes |  |
| `exact_object_load` | boolean | yes |  |
| `summary` | `ProbeSummary` | yes |  |
| `result` | string | yes |  |

#### `ProbeSummary`

Source: `openapi.json#/components/schemas/ProbeSummary`; Go: `src/netproxyd/internal/inbound/diagnostic.go:159-167` `ProbeSummary` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `pass` | integer | yes |  |
| `warn` | integer | yes |  |
| `fail` | integer | yes |  |
| `unknown` | integer | yes |  |
| `required_failures` | integer | yes |  |
| `required_unknowns` | integer | yes |  |
| `required_issues` | integer | yes |  |

#### `ProbeFinding`

Source: `openapi.json#/components/schemas/ProbeFinding`; Go: `src/netproxyd/internal/inbound/diagnostic.go:149-156` `ProbeFinding` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `status` | string | yes |  |
| `reason` | string | no |  |
| `scope` | string | yes |  |
| `importance` | string | yes |  |
| `feature` | string | yes |  |
| `detail` | string | yes |  |

#### `PolicySnapshot`

Source: `openapi.json#/components/schemas/PolicySnapshot`; Go: `src/netproxyd/internal/service/policy.go:16-22` `PolicySnapshot` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `groups` | array<`Group`> | yes |  |
| `live` | boolean | yes |  |
| `core_started_at_millis` | integer | yes | 核心实例 Unix 毫秒；0 表示未确认或停服 |
| `config_revision` | string | no |  |
| `can_select_offline` | boolean | no |  |

#### `PolicyTarget`

Source: `openapi.json#/components/schemas/PolicyTarget`; Go: `src/netproxyd/internal/service/policy.go:24-27` `PolicyTarget` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `core_started_at_millis` | integer (minimum=1) | yes | 当前运行核心实例的启动时间（Unix 毫秒） |
| `group_tag` | string | yes |  |

#### `GroupSummary`

Source: `openapi.json#/components/schemas/GroupSummary`; Go: `src/netproxyd/internal/catalog/catalog.go:39-58` `GroupSummary` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `name` | string | yes |  |
| `runtime_tag` | string | yes |  |
| `type` | string | yes |  |
| `node_count` | integer | yes |  |
| `revision` | integer | yes | 修订标识；配置写入须原样传回 |
| `auto_update` | boolean | yes |  |
| `update_interval_seconds` | integer | yes | 更新间隔（秒） |
| `update_via_proxy` | string | yes |  |
| `usage` | `Usage` \| null | yes |  |
| `profile_title` | string | yes |  |
| `profile_web_page_url` | string | yes |  |
| `last_attempt_at` | string | yes |  |
| `last_success_at` | string | yes |  |
| `next_update_at` | string | yes |  |
| `last_error` | string | yes |  |
| `updated_at` | string | yes |  |
| `progress` | `Progress` \| null | yes |  |

#### `Status`

Source: `openapi.json#/components/schemas/Status`; Go: `src/netproxyd/internal/service/control.go:44-67` `Status` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `state` | string | yes |  |
| `configured_backend` | string | yes |  |
| `active_backend` | string/null | yes |  |
| `pid` | integer/null | yes |  |
| `started_at` | integer | yes |  |
| `core_started_at_millis` | integer | yes | 核心实例 Unix 毫秒；0 表示未确认或停服 |
| `ready_at` | integer | yes |  |
| `uptime_seconds` | integer | yes | 运行秒数 |
| `error` | string | yes |  |
| `outbound_mode` | string | yes |  |
| `configured_outbound_mode` | string | yes |  |
| `available_outbound_modes` | array<string> | yes |  |
| `memory_percent` | `CoreMemoryPercent` | yes |  |
| `process_cpu_ticks` | integer (minimum=0) | yes |  |
| `system_cpu_ticks` | integer (minimum=0) | yes |  |
| `cpu_count` | integer | yes |  |
| `connections_in` | integer | yes |  |
| `connections_out` | integer | yes |  |
| `upload_total` | integer | yes |  |
| `download_total` | integer | yes |  |
| `worker_state` | string | yes |  |
| `worker_pid` | integer/null | yes |  |

#### `CoreMemoryPercent`

Source: `openapi.json#/components/schemas/CoreMemoryPercent`

sing-box 已用内存占设备总内存的百分比，不是整机已用内存。缺少有效采样或总内存时为 null。

Type: number/null (minimum=0)

#### `TrafficStats`

Source: `openapi.json#/components/schemas/TrafficStats`; closest Go struct: `src/netproxyd/internal/serviceapi/client.go:78-88` `Status` (JSON-tag overlap 89%, partial)

| Field | Type | Required | Notes |
|---|---|---|---|
| `memory_percent` | `CoreMemoryPercent` | yes |  |
| `goroutines` | integer | yes |  |
| `connections_in` | integer | yes |  |
| `connections_out` | integer | yes |  |
| `traffic_available` | boolean | yes |  |
| `uplink` | integer | yes |  |
| `downlink` | integer | yes |  |
| `uplink_total` | integer | yes |  |
| `downlink_total` | integer | yes |  |

#### `AppPolicy`

Source: `openapi.json#/components/schemas/AppPolicy`; Go: `src/netproxyd/internal/host/app.go:95-100` `AppPolicy` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `enabled` | boolean | yes |  |
| `mode` | string | yes |  |
| `proxy_apps` | string | yes |  |
| `bypass_apps` | string | yes |  |

#### `ExportedNode`

Source: `openapi.json#/components/schemas/ExportedNode`; Go: `src/netproxyd/internal/sharelink/export.go:22-26` `Result` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `tag` | string | yes |  |
| `protocol` | string | yes |  |
| `link` | string | yes |  |

#### `SubscriptionResult`

Source: `openapi.json#/components/schemas/SubscriptionResult`; Go: `src/netproxyd/internal/subscription/update.go:58-69` `Result` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `group_id` | string | yes | 资源分组 ID |
| `node_count` | integer | yes |  |
| `revision` | integer | yes | 修订标识；配置写入须原样传回 |
| `not_modified` | boolean | yes |  |
| `structure_changed` | boolean | yes |  |
| `used_proxy` | boolean | yes |  |
| `persisted` | boolean | yes |  |
| `runtime_synced` | boolean | yes |  |
| `runtime_sync_state` | string | yes |  |
| `runtime_sync_pending` | boolean | yes |  |

#### `Diagnostic`

Source: `openapi.json#/components/schemas/Diagnostic`; Go: `src/netproxyd/internal/provider/document.go:29-34` `Diagnostic` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `index` | integer | no |  |
| `source` | string | no |  |
| `code` | string | yes |  |
| `message` | string | yes |  |

#### `TailDevice`

Source: `openapi.json#/components/schemas/TailDevice`; Go: `src/netproxyd/internal/serviceapi/tailscale.go:26-32` `TailscaleDevice` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes |  |
| `dns` | string | yes |  |
| `os` | string | yes |  |
| `ips` | array<string> | yes |  |
| `online` | boolean | yes |  |

#### `TailStatus`

Source: `openapi.json#/components/schemas/TailStatus`; Go: `src/netproxyd/internal/serviceapi/tailscale.go:34-41` `TailscaleStatus` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `state` | string | yes |  |
| `auth_url` | string (pattern="^https://[^/?#@\\s]+/") | no | 官方登录域名或当前自建控制服务器的同源登录链接，不应记录或缓存。 |
| `key_auth` | boolean | no | 当前端点启动时是否使用了认证密钥，省略时为 false，不表示登录成功。 |
| `network` | string | no |  |
| `self` | `TailDevice` | no |  |
| `peers` | array<`TailDevice`> | yes |  |

#### `Usage`

Source: `openapi.json#/components/schemas/Usage`; Go: `src/netproxyd/internal/fetch/fetch.go:67-72` `Usage` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `upload` | integer/null | no |  |
| `download` | integer/null | no |  |
| `total` | integer/null | no |  |
| `expire` | integer/null | no |  |

#### `Info`

Source: `openapi.json#/components/schemas/Info`

| Field | Type | Required | Notes |
|---|---|---|---|
| `api_version` | integer | yes |  |
| `version` | string | yes |  |
| `version_code` | string | yes |  |
| `instance_id` | string | yes |  |
| `pid` | integer | yes |  |
| `platform` | string | yes |  |
| `core` | {version: string, arch: string, tags: array<string>} | no | 当前宿主所安装的 sing-box 构建信息。无法读取时省略。 |
| `interfaces` | array<string> | no | Android 宿主入站过滤可选的网络接口名称；不可用时省略。 |
| `device_ipv4` | string (format="ipv4") | no | 优先返回宿主默认网络接口的单播 IPv4，不限私网地址段；其他网卡仅回退到私网或链路本地地址。与请求地址无关，无可用地址时省略。 |
| `capabilities` | {inbound_backends: array<string (enum=["ebpf", "tun"])> (minItems=1), app_proxy: boolean, process_proxy: boolean, network_matching: boolean, auto_start: boolean, tun_auto_redirect: boolean, tun_fields?: array<string> (minItems=1)} | yes | 客户端按当前宿主实际支持的能力展示功能，不根据操作系统名称推断。 |
| `memory` | `Memory` | yes |  |

#### `Memory`

Source: `openapi.json#/components/schemas/Memory`

| Field | Type | Required | Notes |
|---|---|---|---|
| `heap_alloc_bytes` | integer (minimum=0) | yes |  |
| `heap_inuse_bytes` | integer (minimum=0) | yes |  |
| `heap_released_bytes` | integer (minimum=0) | yes |  |
| `stack_inuse_bytes` | integer (minimum=0) | yes |  |

#### `Config`

Source: `openapi.json#/components/schemas/Config`

| Field | Type | Required | Notes |
|---|---|---|---|
| `target` | string | yes |  |
| `content` | string | yes | 原始文本，不接受设备文件路径 |
| `revision` | string | yes | 修订标识；配置写入须原样传回 |

#### `ConfigResult`

Source: `openapi.json#/components/schemas/ConfigResult`

| Field | Type | Required | Notes |
|---|---|---|---|
| `target` | string | yes |  |
| `revision` | string | yes | 修订标识；配置写入须原样传回 |

#### `ConfigWrite`

Source: `openapi.json#/components/schemas/ConfigWrite`

| Field | Type | Required | Notes |
|---|---|---|---|
| `revision` | string | yes | 修订标识；配置写入须原样传回 |
| `content` | string | no | 原始文本，不接受设备文件路径 |
| `reset` | const `true` | no | 与 content 互斥，仅适用于 singbox/config.json、inbound 和 netproxy/wifi |

#### `Select`

Source: `openapi.json#/components/schemas/Select`; closest Go struct: `src/netproxyd/internal/service/policy.go:24-27` `PolicyTarget` (JSON-tag overlap 67%, partial)

| Field | Type | Required | Notes |
|---|---|---|---|
| `group_tag` | string | yes |  |
| `member_tag` | string | yes |  |
| `core_started_at_millis` | integer | yes | 核心实例 Unix 毫秒；0 表示未确认或停服 |

#### `ModeWrite`

Source: `openapi.json#/components/schemas/ModeWrite`

| Field | Type | Required | Notes |
|---|---|---|---|
| `mode` | string | yes |  |

#### `NodeContent`

Source: `openapi.json#/components/schemas/NodeContent`; closest Go struct: `src/netproxyd/internal/httpapi/nodes.go:47-51` `resourceNodeContent` (JSON-tag overlap 67%, partial)

| Field | Type | Required | Notes |
|---|---|---|---|
| `content` | string | yes | 原始文本，不接受设备文件路径 |
| `allow_insecure` | boolean | no | 是否允许跳过证书验证 |

#### `AddNode`

Source: `openapi.json#/components/schemas/AddNode`; Go: `src/netproxyd/internal/httpapi/nodes.go:47-51` `resourceNodeContent` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `content` | string | yes | 原始文本，不接受设备文件路径 |
| `group_id` | string (minLength=1) | yes | 目标本地分组 ID，不是显示名称或 Provider 标签 |
| `allow_insecure` | boolean | no | 是否允许跳过证书验证 |

#### `Document`

Source: `openapi.json#/components/schemas/Document`

| Field | Type | Required | Notes |
|---|---|---|---|
| `outbounds` | array<map<string,any>> | yes |  |

#### `Wifi`

Source: `openapi.json#/components/schemas/Wifi`

| Field | Type | Required | Notes |
|---|---|---|---|
| `ssids` | array<string> | yes |  |

#### `Probe`

Source: `openapi.json#/components/schemas/Probe`

| Field | Type | Required | Notes |
|---|---|---|---|
| `mode` | string (enum=["configured", "all", "local", "shared"]) | no |  |
| `raw` | boolean | no |  |

#### `ProbeResult`

Source: `openapi.json#/components/schemas/ProbeResult`

| Field | Type | Required | Notes |
|---|---|---|---|
| `mode` | string | yes |  |
| `raw` | boolean | yes |  |
| `content` | string | yes | 原始文本，不接受设备文件路径 |
| `report` | `ProbeReport` | yes |  |

#### `Apps`

Source: `openapi.json#/components/schemas/Apps`

| Field | Type | Required | Notes |
|---|---|---|---|
| `users` | array<`User`> | yes |  |

#### `User`

Source: `openapi.json#/components/schemas/User`

Android 按用户分组，桌面仅返回一个不含用户信息的分组。

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | integer | no |  |
| `name` | string | no |  |
| `revision` | string | no | Android 用户应用清单修订标识 |
| `apps` | array<`App`> | yes |  |

#### `App`

Source: `openapi.json#/components/schemas/App`

| Field | Type | Required | Notes |
|---|---|---|---|
| `identifier` | string (minLength=1) | yes | Android 包名或桌面进程名，原样用于匹配 |
| `uid` | integer | no |  |
| `label` | string | yes |  |
| `system` | boolean | no |  |
| `version_code` | integer | no |  |
| `last_update_time` | integer | no |  |
| `icon_key` | string (pattern="^([a-f0-9]{64})?$") | yes | 为空或读取失败时显示默认图标 |
| `domestic` | boolean | no | 仅 smart=true 时返回，启发式判断是否为国内应用 |

#### `GroupID`

Source: `openapi.json#/components/schemas/GroupID`

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

#### `Cancel`

Source: `openapi.json#/components/schemas/Cancel`

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `requested` | boolean | yes |  |

#### `LogKind`

Source: `openapi.json#/components/schemas/LogKind`

| Field | Type | Required | Notes |
|---|---|---|---|
| `kind` | string | yes |  |

#### `Progress`

Source: `openapi.json#/components/schemas/Progress`

| Field | Type | Required | Notes |
|---|---|---|---|
| `schema` | integer | no |  |
| `group_id` | string | no | 资源分组 ID |
| `stage` | string | no |  |
| `message` | string | no |  |
| `updated_at` | string | no |  |

#### `GroupProgress`

Source: `openapi.json#/components/schemas/GroupProgress`

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `progress` | `Progress` \| null | yes |  |

#### `Connection`

Source: `openapi.json#/components/schemas/Connection`; Go: `src/netproxyd/internal/serviceapi/connections.go:11-30` `Connection` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `network` | string | yes |  |
| `inbound` | string | yes |  |
| `source` | string | yes |  |
| `destination` | string | yes |  |
| `domain` | string | yes |  |
| `protocol` | string | yes |  |
| `app` | string | yes |  |
| `rule` | string | yes |  |
| `outbound` | string | yes |  |
| `outbound_type` | string | yes |  |
| `chain` | array<string> | yes |  |
| `started_at_ms` | integer (minimum=0) | yes |  |
| `closed_at_ms` | integer (minimum=0) | yes |  |
| `upload_rate` | integer (minimum=0) | yes |  |
| `download_rate` | integer (minimum=0) | yes |  |
| `upload` | integer (minimum=0) | yes |  |
| `download` | integer (minimum=0) | yes |  |

#### `Connections`

Source: `openapi.json#/components/schemas/Connections`; Go: `src/netproxyd/internal/activity/monitor.go:29-33` `Snapshot` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `online` | boolean | yes |  |
| `total` | integer (minimum=0) | yes |  |
| `items` | array<`Connection`> | yes |  |

#### `UsageBytes`

Source: `openapi.json#/components/schemas/UsageBytes`; Go: `src/netproxyd/internal/activity/history.go:38-41` `Bytes` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `upload` | integer (minimum=0) | yes |  |
| `download` | integer (minimum=0) | yes |  |

#### `UsageEntry`

Source: `openapi.json#/components/schemas/UsageEntry`; closest Go struct: `src/netproxyd/internal/activity/history.go:38-41` `Bytes` (JSON-tag overlap 67%, partial)

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes |  |
| `upload` | integer (minimum=0) | yes |  |
| `download` | integer (minimum=0) | yes |  |

#### `TrafficUsage`

Source: `openapi.json#/components/schemas/TrafficUsage`; Go: `src/netproxyd/internal/activity/history.go:193-205` `Report` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `enabled` | boolean | yes | 当前流量统计状态。通过 netproxy/traffic_statistics 配置分区修改，默认开启。 |
| `online` | boolean | yes |  |
| `start` | string | yes |  |
| `end` | string | yes |  |
| `earlier` | boolean | yes |  |
| `total` | `UsageBytes` | yes |  |
| `direct` | `UsageBytes` | yes |  |
| `bars` | array<`UsageBytes`> | yes |  |
| `apps` | array<`UsageEntry`> | yes |  |
| `domains` | array<`UsageEntry`> | yes |  |
| `nodes` | array<`UsageEntry`> | yes |  |

#### `Traffic`

Source: `openapi.json#/components/schemas/Traffic`

| Field | Type | Required | Notes |
|---|---|---|---|
| `available` | boolean | yes |  |
| `started_at_millis` | integer | no | 核心启动 Unix 毫秒 |
| `status` | `TrafficStats` | no |  |
| `process_cpu_ticks` | integer (minimum=0) | no |  |
| `system_cpu_ticks` | integer (minimum=0) | no |  |
| `cpu_count` | integer | no |  |

#### `Settings`

Source: `openapi.json#/components/schemas/Settings`; Go: `src/netproxyd/internal/httpapi/catalog.go:136-151` `groupSettings` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `interval_source` | string | yes |  |
| `name` | string | yes |  |
| `url` | string | yes |  |
| `user_agent` | string | yes |  |
| `hwid` | string | yes |  |
| `custom_headers` | map<string,string> | yes | 请求头，可能包含凭据 |
| `auto_update` | boolean | yes |  |
| `update_interval_seconds` | integer | yes | 更新间隔（秒） |
| `update_via_proxy` | string | yes |  |
| `include` | string | yes |  |
| `exclude` | string | yes |  |
| `allow_insecure` | boolean | yes | 是否允许跳过证书验证 |
| `download_timeout_seconds` | integer | yes | 下载超时（秒） |

#### `EditSubscription`

Source: `openapi.json#/components/schemas/EditSubscription`; Go: `src/netproxyd/internal/httpapi/catalog.go:37-50` `resourceSubscriptionEdit` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | no |  |
| `url` | string | no |  |
| `user_agent` | string | no |  |
| `hwid` | string | no |  |
| `custom_headers` | map<string,string> | no | 请求头，可能包含凭据 |
| `auto_update` | boolean | no |  |
| `update_interval_seconds` | integer (minimum=900) | no | 更新间隔（秒） |
| `update_via_proxy` | string (enum=["auto", "always", "never"]) | no |  |
| `include` | string | no |  |
| `exclude` | string | no |  |
| `allow_insecure` | boolean | no | 是否允许跳过证书验证 |
| `download_timeout_seconds` | integer (minimum=1) | no | 下载超时（秒） |

#### `NewSubscription`

Source: `openapi.json#/components/schemas/NewSubscription`; Go: `src/netproxyd/internal/httpapi/catalog.go:37-50` `resourceSubscriptionEdit` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | no |  |
| `url` | string | yes |  |
| `user_agent` | string | no |  |
| `hwid` | string | no |  |
| `custom_headers` | map<string,string> | no | 请求头，可能包含凭据 |
| `auto_update` | boolean | no |  |
| `update_interval_seconds` | integer (minimum=900) | no | 更新间隔（秒） |
| `update_via_proxy` | string (enum=["auto", "always", "never"]) | no |  |
| `include` | string | no |  |
| `exclude` | string | no |  |
| `allow_insecure` | boolean | no | 是否允许跳过证书验证 |
| `download_timeout_seconds` | integer (minimum=1) | no | 下载超时（秒） |

#### `Error`

Source: `openapi.json#/components/schemas/Error`; Go: `src/netproxyd/internal/contract/result.go:13-19` `Result` (JSON-tag overlap 100%)

| Field | Type | Required | Notes |
|---|---|---|---|
| `schema` | const `1` | yes |  |
| `ok` | const `false` | yes |  |
| `code` | string | yes |  |
| `message` | string | yes |  |
| `data` | any | yes | 可选诊断详情、已持久化标志或部分结果；没有详情时为 null。 |

## 13. Discrepancies between docs and code

| # | Docs | Code | Resolution |
|---|---|---|---|
| 1 | `docs/api/index.md` "修改配置": `netproxy*` targets are read via `GET /configs` | `host.ListConfigs` never lists `netproxy*` targets (`src/netproxyd/internal/host/config.go:70-103`), but `GET/PUT /configs/{target}` accept them (`config.go:734-736`) | Keep code behaviour: targets are addressable but not listed. |
| 2 | OpenAPI `x-error-codes` | Some literal codes are missing from it (§11, second table) | Treat as possible codes; add to the Rust error enum. |
| 3 | `docs/api/index.md` "调用约定": "无参数操作省略正文或发送空对象" | Empty-body routes accept `{}` only with `Content-Type: application/json`; any other body or media type → 415/400 (`request.go:17-29`, `server.go:461-463`) | Code is normative. |
| 4 | `POST /catalog/groups/{id}/cancel` is a mutation | Registered with the *read* budget (30 s) but still takes a write slot because it is not `GET` (`resources.go:59`, `server.go:353`) | Reproduce. |

## 14. Open questions

1. **Update feed.** `GET /updates/latest` hard-codes `https://github.com/NetProxy-Project/NetProxy/releases/...`
   (`src/netproxyd/internal/httpapi/updates.go:32`). KiteProxy must decide its own feed (or 502 always). The manager
   compares `version_code` with `/info.version_code` (`docs/api/index.md` "版本检查与重置").
2. **`/info.core`.** Currently parsed from `sing-box version` output (`server.go:522-538`). With concord the
   `version/arch/tags` must come from concord's build info; whether the manager displays `tags` semantically
   (e.g. checks for a sing-box build tag) must be checked in `manager-usage.md`.
3. **Telemetry hook.** `RecordActivity` (`server.go:388-390`) is telemetry-only; dropping it changes no response.
4. **Tailscale routes** depend on sing-box's `tailscale` endpoint + Service API RPCs (`serviceapi/tailscale.go`).
   concord has a `tsnet` crate; whether it exposes status/login/logout equivalents is analysed in
   `core-coupling.md`. If not, `kited` must answer `502 tailscale.unavailable` (the manager already handles it).
5. **Desktop-only behaviour** (process app listing, Windows icon extraction) is out of scope for Android-first
   `kited` but listed here for completeness.
