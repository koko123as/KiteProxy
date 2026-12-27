# Manager (Kotlin) client: how it talks to the host

How the unchanged Compose Multiplatform managers build requests, decode responses and the
event stream, and what that allows `kited` to change. Per-route callers are already listed in
[`http-api.md`](http-api.md) and are not repeated. Paths below are relative to
`src/manager/shared/src/` (`commonMain/kotlin/com/fanjv/netproxy/` abbreviated `cm/`,
`jvmCommonMain/kotlin/com/fanjv/netproxy/` → `jvm/`, `wasmJsMain/kotlin/com/fanjv/netproxy/` → `wasm/`).

## 1. Classes

| Class | File | Role |
|---|---|---|
| `ApiConnection(address, secret)` | `cm/core/api/ApiConnection.kt:5-29` | connection settings; `Default = ("http://127.0.0.1:9090", "NETPROXY")` (`:24`); secret regex `[A-Za-z0-9._~+/-]{8,256}` or empty (`:25-26`); `toString` hides the secret (`:21`). |
| `ConnectionStore` | `jvm/core/api/ConnectionStore.kt:5-25` | persists the validated `ApiConnection` as JSON (≤4096 chars, `:12`); `LocalHttpTransport` falls back to `ApiConnection.Default` (`jvm/core/api/LocalHttpTransport.kt:44,52`). |
| `ModuleApiTransport` (interface) | `cm/core/api/NetProxyApiClient.kt:32-39` | `reconnect`, `request`, `download`, `image`, `watch`. |
| `LocalHttpTransport` (Android + desktop, OkHttp) | `jvm/core/api/LocalHttpTransport.kt:42-248` | |
| `BrowserModuleTransport` (Wasm web panel, `fetch`) | `wasm/core/api/BrowserModuleTransport.kt:15-88`, JS at `:100-194` | |
| `NetProxyApiClient` | `cm/core/api/NetProxyApiClient.kt:41-133` | verbs `get/post/put/patch/delete/read<T>/download/image` (`:103-119`), SSE multiplexing `observe` (`:76-91`). |
| `ModuleApiCodec`, `ModuleEnvelope<T>` | `cm/core/api/ModuleApiCodec.kt:13-113` | envelope decoding (§3). |
| `ModuleEventFrame` | `cm/core/api/ModuleEventFrame.kt:8-17` | lazily decodes one SSE `data` as an envelope. |
| `HostAvailability`, `HostCapabilities`, `CoreInfo` | `cm/core/module/ServiceModels.kt:14-57` | parsed `/info` (§5). |
| `ModuleApiException(resultCode, message, data)` | `cm/core/api/NetProxyApiClient.kt:11-17` | every failure; `persisted` reads `data.persisted` boolean (`:16`). |

## 2. Request building

* URL = `address + "/api/v1" + path`, path must start with `/` and contain no `?`/`#`
  (`jvm/…/LocalHttpTransport.kt:173-176`; `wasm/…/BrowserModuleTransport.kt:79-85`). Query
  parameters are added by OkHttp / `encodeURIComponent`. Path segments are encoded by callers with
  `encodeModulePathSegment` (`URLEncoder` + `%20`, `jvm/core/api/ModuleApiPlatform.kt:20`).
* Auth header: `Authorization: Bearer <secret>`, **omitted when the secret is empty**
  (`LocalHttpTransport.kt:177-179`; `BrowserModuleTransport.kt:103,152`). No cookies
  (`credentials:'omit'`), no redirects (`followRedirects(false)`, `redirect:'error'`).
* Body: JSON object `application/json; charset=utf-8` (`LocalHttpTransport.kt:78,244`); the
  browser sets `Content-Type: application/json` only when there is a body (`:104`).
* Allowed addresses: JVM/Android only `http://127.0.0.1:<port>` or `http://[::1]:<port>`,
  no path/query/userinfo (`jvm/core/api/ModuleApiPlatform.kt:26-32`). Browser: `http:` or
  `https:` with path `/` only (`wasm/core/api/ModuleApiPlatform.kt:28-40`).
* Proxy bypass: OkHttp uses `Proxy.NO_PROXY` and a direct `SocketFactory`
  (`LocalHttpTransport.kt:219-220,250-271`) — `kited` must not rely on the system proxy.
* Timeouts (`NetProxyApiClient.kt:24-30`): `/info` 5 s; `/apps` 60 s; other reads 30 s;
  mutations under `/catalog/update` and `/catalog/groups*` 615 s; other mutations 135 s. Call
  timeout = timeout + 5 s (`LocalHttpTransport.kt:190`). Browser default 5 s when not given (`BrowserModuleTransport.kt:66`).
* Retries: a `GET` that fails with an `IOException` **before** a response is retried once;
  mutations never (`LocalHttpTransport.kt:223-234`). OkHttp's automatic 503 `Retry-After`
  resend is disabled by stripping the header (`:235-239`). Mutations run `NonCancellable`
  (`NetProxyApiClient.kt:129`).
* Concurrency: ≤8 requests per host; event stream on its own single-request dispatcher
  (`LocalHttpTransport.kt:48-49`).

## 3. Response decoding and the error envelope

`Json { ignoreUnknownKeys = true; explicitNulls = false }` everywhere
(`NetProxyApiClient.kt:46`, `LocalHttpTransport.kt:46`, `BrowserModuleTransport.kt:16`;
`HostAvailability` uses `ignoreUnknownKeys = true`, `ServiceModels.kt:43`). Therefore **extra
fields from `kited` are tolerated**; missing fields fail unless the DTO declares a default.

Untyped path (`ModuleApiCodec.decode(status, root)`, `ModuleApiCodec.kt:100-112`), used by
`get/post/put/patch/delete` and for every non-2xx:

1. body must be a JSON object, else `api.invalid_response` (`:94-98`, `:56-61`);
2. `schema` must be a JSON **number** equal to 1, else `api.unsupported_schema` (`:101-102`);
3. `ok` non-string boolean, `code` non-empty string, `message` string, else `api.invalid_response` (`:103-108`);
4. `data` optional, defaults to `{}` (`:109`);
5. HTTP status not 2xx **or** `ok != true` → `ModuleApiException(code, message or "模块操作失败", data)` (`:110`).

Typed path (`read<T>` → `decode(status, input, serializer)`, `:64-74`): non-2xx is handed to
the untyped path first (so the error code/message survive); 2xx is decoded as
`ModuleEnvelope<T>` where `schema` (custom serializer requiring int 1, `:23-33`), `ok`
(non-string boolean, `:35-42`), `code`/`message` (JSON strings, `:44-51`) and **`data` are all
required** (no default, `:13-21`), then `checked` (`:86-91`): `schema==1`, `code` non-empty,
`ok` true. Any `SerializationException` → `api.invalid_response`.

Consequences for `kited`:

* Every response that is not a raw stream (icons, diagnostics download, SSE) must be the
  envelope `{schema:1, ok, code, message, data}` — **including 401/404/405/501 errors**. A bare
  text or Clash-style `{"message":…}` 404 surfaces as `api.unsupported_schema`
  ("模块管理接口版本不受支持").
* The HTTP status is used only as success/failure; the user sees `message`
  (`cm/core/ui/UiError.kt:6-9`). Codes the UI branches on: `api.unauthorized`
  (`cm/core/module/HostAccessViewModel.kt:85`, `cm/core/ui/component/ApiConnectionDialog.kt:86`),
  `api.connection_failed` (client-generated; `ApiConnectionDialog.kt:87`,
  `cm/feature/settings/presentation/ApiSettingsSheet.kt:120`), `api.body_too_large`
  (`cm/feature/catalog/presentation/nodes/CatalogNodesViewModel.kt:46`), `config.conflict`
  (`cm/feature/proxy/presentation/PolicyGroupEditorViewModel.kt:87`,
  `cm/feature/routing/presentation/RoutingRulesViewModel.kt:336`); `resultCode` is otherwise
  only displayed/stored (`InboundViewModel.kt:248`, `SingBoxConfigViewModel.kt:171`).
* Transport failures (`IOException`) become `api.connection_failed`
  (`LocalHttpTransport.kt:209-212`; browser `BrowserModuleTransport.kt:75`).
* Size limits: JSON 8 MiB (`NetProxyApiClient.kt:19`); browser caps error bodies at 64 KiB
  (`BrowserModuleTransport.kt:114`); icons must be `image/png` ≤256 KiB (`LocalHttpTransport.kt:84-91`);
  diagnostics `application/gzip` ≤64 MiB, non-empty, length must match `Content-Length`
  (`:94-114`).

## 4. SSE client

* Topics the client may subscribe to: `status`, `traffic`, `groups`, `subscriptions`,
  `connections` (`NetProxyApiClient.kt:22,77`). Request: `GET /api/v1/events?topics=<sorted, comma-joined>`,
  `Connection: close`, HTTP/1.1 only, no connection pooling, read timeout 30 s
  (`LocalHttpTransport.kt:117-124`; browser resets a 30 s abort timer on each chunk,
  `BrowserModuleTransport.kt:150-158,170`). Heartbeats must therefore arrive more often than 30 s
  (see `events-sse.md`).
* Response must be 200 with `Content-Type: text/event-stream` (`LocalHttpTransport.kt:135-136`;
  browser `:161`, otherwise silently ends).
* Parsing: `event:` sets name, `data:` lines are joined with `\n` (one leading space stripped);
  a blank line dispatches if data is non-empty; comment lines (`:`) and `id:` are ignored
  (`LocalHttpTransport.kt:141-160`; `BrowserModuleTransport.kt:173-186`). JVM: an event whose
  name is not in the requested topics is an error that drops the stream (`require(name in topics)`, `:148`);
  browser ignores it and stops (`receive` returns false → return, `:55,178`). So `kited` must
  only send requested topics. Max frame 8 MiB.
* Each frame's `data` is a full envelope, decoded lazily per type (`ModuleEventFrame.kt:14-16`,
  `ModuleApiCodec.decode(content, serializer)`, `:76-84`).
* Reconnect: on any end or error the client emits a synthetic reset, waits 1 s doubling to
  15 s max, resets to 1 s after any received event (`NetProxyApiClient.kt:51-63`). A dropped
  stream is surfaced as `api.disconnected` (`:67`). `observe` emits only once **all**
  requested topics have a frame in the current generation (`:88`) — `kited` must send an initial
  snapshot frame for every subscribed topic. The `connections` topic is dropped as soon as no
  screen needs it (`:99-100`).

## 5. Version / compatibility checks and feature gating

* `reconnect` calls `GET /info` and requires `code == "api.info"`
  (`LocalHttpTransport.kt:54-64`, `BrowserModuleTransport.kt:19-26`; again `ServiceModels.kt:46`).
  `api_version` from `/info` is **not read** anywhere in `commonMain`; the only protocol version
  check is envelope `schema == 1`. `instance_id` is read for reset confirmation
  (`cm/core/config/ConfigRepository.kt:58`, used by `/service/reset` `:61-66`).
* `/info.data` fields consumed (`ServiceModels.kt:45-55`): `device_ipv4`, `capabilities`,
  `interfaces`, `version`, `version_code`, `platform`, `core{version, arch, tags}`.
  `capabilities` (`ServiceModels.kt:14-25`, served by `src/netproxyd/internal/httpapi/server.go:549-557`):
  `inbound_backends`, `app_proxy`, `process_proxy`, `network_matching`, `auto_start`,
  `tun_fields`, `tun_auto_redirect`; all have defaults.
* `core.tags` is only displayed (`cm/feature/about/presentation/AboutMiuix.kt:359-362`).

### Levers `kited` has to hide sing-box-only features (no manager change)

| Feature | Lever in the unchanged manager | Evidence |
|---|---|---|
| eBPF backend | `capabilities.inbound_backends = ["tun"]` → `tunOnly`: backend fixed to TUN, eBPF partitions and the eBPF diagnostics menu hidden, editor schema limited to `backend`,`tun` | `ServiceModels.kt:24`; `cm/feature/inbound/data/InboundRepository.kt:39-60`; `cm/feature/inbound/presentation/InboundSettingsScreen.kt:72,111,172,209`; `cm/feature/kernel/editor/InboundEditorSchema.kt:54,84` |
| TUN fields concord ignores | `capabilities.tun_fields` (allow-list) | `InboundSettingsScreen.kt:212`; `InboundEditorSchema.kt:21` |
| auto-redirect | `capabilities.tun_auto_redirect = false` | `ServiceModels.kt:22` |
| Per-app proxy / process proxy | `app_proxy`, `process_proxy` | `InboundSettingsScreen.kt:181,192`; `cm/NetProxyApp.kt:265` |
| TUN entirely | **no lever**: `inbound_backends` empty is not handled as "none" (`tunOnly` false → defaults to `["ebpf","tun"]` in the editor, `InboundEditorSchema.kt:54`) | — |
| Tailscale | **no lever**: the settings entry is unconditional (`cm/feature/settings/presentation/SettingsScreen.kt:84-87`). `GET /tailscale` errors are swallowed into state `Unavailable` and polled every 3 s (`cm/feature/settings/presentation/TailscaleViewModel.kt:73-86`); `kited` can return an error envelope and the screen shows "unavailable". | |
| Raw config editor (`/configs`) | **no lever.** Worse, the manager itself edits sing-box JSON through `/configs`: policy groups (`outbounds`, `providers`, types `selector`/`urltest`/`loadbalance`: `cm/feature/proxy/data/PolicyRepository.kt:96-151`, `PolicyGroupDraft.kt:14,62-66`), route/DNS rules with `action`, `clash_mode` (`cm/feature/routing/model/NativeRules.kt:105-214`), Tailscale endpoints (`cm/feature/routing/model/Tailnet.kt:20,100-109`), node editing (`cm/feature/catalog/presentation/nodes/edit/NodeEditDraft.kt`). | An unchanged manager therefore requires `kited` to accept and return **sing-box JSON** on `/configs` (see Q-CC-1 in `core-coupling.md`). |
| Outbound modes | free-form list `available_outbound_modes` from status (`ServiceModels.kt:68-70`); dashboard only offers listed modes (`cm/feature/dashboard/presentation/CatalogDashboardViewModel.kt:154`) | `kited` can list only the three concord modes. |
| Connection ids | `id: String` (`cm/feature/activity/data/ActivityRepository.kt:16`), sent back path-encoded (`:97-100`) | concord u64 ids must be serialised as JSON **strings** (kotlinx rejects a number for a `String` field in non-lenient mode) — resolves the client side of Q-CC-3. |

## Open questions

* **Q-MU-1** Should `kited` advertise a distinct `core.version`/`tags` (e.g. `concord 0.1.1`)? Only displayed, so harmless — confirm wording.
* **Q-MU-2** Hiding Tailscale and TUN entirely needs a manager change (new capability flags); out of scope for "manager unchanged" — accept the error-envelope behaviour?
* **Q-MU-3** Exact required fields of each DTO (which have defaults) were not enumerated here; the conformance tests should replay recorded netproxyd responses through the Kotlin decoders (`commonTest`) rather than re-derive them.
