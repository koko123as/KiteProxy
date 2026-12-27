# SSE stream `GET /api/v1/events`

Source of truth: `src/netproxyd/internal/httpapi/events.go` (hub, subscribers, file watching) and
`src/netproxyd/internal/httpapi/events_core.go` (core feed). Event payload schemas are in
`openapi.json#/paths/~1events/get/x-sse-events` and are validated against real frames by
`docs/scripts/check-api.mjs:51`, `:70-72`, `:87`; the frame set is exercised by
`src/netproxyd/internal/httpapi/openapi_test.go:70-126` (`TestPublicSSE`).

## 1. Request

| Item | Rule | Source |
|---|---|---|
| Auth / Host / Origin | Same pipeline as every API route (Bearer etc.), see `http-api.md` §2 | `server.go:286-350` |
| Query | only `topics` (no duplicates); comma-separated subset of `status`, `traffic`, `groups`, `subscriptions`, `connections`; anything else → `400 api.invalid_request` | `events.go:83-112` |
| Default topics | omitted or empty `topics` ⇒ `status`, `traffic`, `groups`, `subscriptions` (**not** `connections`) | `events.go:30`, `:88-90` |
| Flusher required | else `400` | `events.go:113-116` |
| Server stopping | `409 api.busy` | `events.go:117-122` |
| Max subscribers | 8 concurrent streams per API instance; 9th → `409 api.busy` | `events.go:139-144` |
| Errors before streaming | normal JSON envelope (see `http-api.md` §5) | `events.go:84-86` |

`status` and `traffic` share one internal subscription bit (`topicStatus`), but each client only receives
the frame names it asked for: a client that asked for `status` but not `traffic` has `exclude = "traffic"`
and vice versa (`events.go:95-100`, `:147-151`, `:291`). The Kotlin client rejects any frame whose name
it did not request (`src/manager/shared/src/jvmCommonMain/kotlin/com/fanjv/netproxy/core/api/LocalHttpTransport.kt:148`),
so this filtering is mandatory.

## 2. Wire format

Response headers: `Content-Type: text/event-stream; charset=utf-8`, `X-Accel-Buffering: no`,
`Connection: keep-alive` (plus the global `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`)
(`events.go:178-180`, `server.go:287-288`).

```
: connected\n\n                      ← first bytes, flushed immediately (events.go:183-188)
event: <name>\ndata: <one-line JSON envelope>\n\n
: heartbeat\n\n                      ← every 10 s (events.go:189-217)
```

* Each event is exactly two lines: `event: <name>` and a single `data: ` line holding a complete
  `{schema,ok,code,message,data}` envelope encoded with `json.Deterministic(true)` (no newlines inside)
  (`events.go:41-50`, `:273`).
* No `id:` and no `retry:` fields; no `Last-Event-ID` support, no history, no resume (`events.go:41-50`; `docs/api/events.md`).
* Comment lines (`:`) are not events.
* Each write has a 10 s write deadline; a failed write or flush ends the stream (`events.go:182`, `:203-216`).
* An encoded event larger than 4 MiB is replaced by `{"schema":1,"ok":false,"code":"api.event_too_large",...}`
  under the same event name; clients should re-read the matching list route (`events.go:273-276`).
* Kotlin client limits: total frame ≤ 8 MiB (`RESPONSE_LIMIT`), read timeout 30 s (therefore the 10 s heartbeat
  is load-bearing), HTTP/1.1 only, `Connection: close`
  (`NetProxyApiClient.kt:19`, `LocalHttpTransport.kt:117-160`).

## 3. Events

| Event | Envelope `code` (success) | `data` schema | Produced by | Topic bit |
|---|---|---|---|---|
| `status` | `service.status` | `Status` (`src/netproxyd/internal/service/control.go:44-67`) | `coreFeed.refresh` (`events_core.go:244-265`) and mode updates (`events_core.go:325-334`) | status |
| `traffic` | `api.runtime_status` | `Traffic`: `{available:false}` or `{available:true, started_at_millis, status:TrafficStats, process_cpu_ticks, system_cpu_ticks, cpu_count}` | `coreFeed.unavailable` (`events_core.go:137-139`), `coreFeed.consume` (`events_core.go:335-350`) | status |
| `groups` | `policy.groups` | `PolicySnapshot` (`src/netproxyd/internal/service/policy.go:16-22`) | `refresh` (`events_core.go:266-280`), `publishGroups` (`events_core.go:292-302`) | groups |
| `subscriptions` | `catalog.groups` | `array<GroupSummary>` (`src/netproxyd/internal/catalog/catalog.go:39-58`) — identical to `GET /catalog/groups`, no credentials | `refresh` (`events_core.go:281-289`) | subscriptions |
| `connections` | `connections.list` | `Connections` `{online, total, items[]}` (`src/netproxyd/internal/activity/monitor.go:29-33`) | `publishConnections` (`events.go:358-373`) | connections |

Any of them may instead carry an error envelope (`ok:false`) produced by `contract.Failure`, e.g. when
`service.json` or the catalog cannot be read (`events_core.go:247-249`, `:271-273`, `:283-285`).

### 3.1 `status`

Built from `service.ReadRecordedStatus` (`src/netproxyd/internal/service/control.go:92-100`): recorded state
file + static config modes + inbound backend, validated only against the *recorded* core PID (no process scan).
While no core instance is calibrated (`identity == 0`) the live fields are blanked: `active_backend=null`,
`core_started_at_millis=0`, `memory_percent=null`, connection counters and totals 0, and
`outbound_mode="unknown"` unless `state == "stopped"` (`events_core.go:252-262`). Once the core stream is live,
`outbound_mode` follows Service API `SubscribeClashMode` (empty → `"unknown"`) and counters/memory/CPU follow
`SubscribeStatus` (`events_core.go:325-341`).

### 3.2 `traffic`

* Not available: `{"available":false}` with message "核心未运行" / "核心控制接口正在校准" / "核心控制接口暂不可用"
  (`events_core.go:137-139`, `:166-168`, `:190`, `:321-323`).
* Available (one per Service API status tick, 1 s interval: `events_core.go:222`):
  `started_at_millis` = calibrated core identity; `status` = Service API `Status` fields
  (`goroutines, connections_in, connections_out, traffic_available, uplink, downlink, uplink_total, downlink_total`,
  `src/netproxyd/internal/serviceapi/client.go:78-88`) plus `memory_percent`
  (`events_core.go:342-345`); CPU ticks from `/proc` (`service.CPUUsage`, `events_core.go:340`).
* Clients merge `traffic` into `status` only if `available` and `started_at_millis == status.core_started_at_millis != 0`
  (`docs/api/events.md` "合并快照"; implemented by the manager in
  `src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/module/ServiceRepository.kt:19-37`).

### 3.3 `groups`

* Core not calibrated: static snapshot from `service.ReadConfiguredPolicyGroups` with
  `live=false`, `core_started_at_millis=0`, `can_select_offline = state ∈ {stopped,failed} && core process not running`
  (`events_core.go:269-278`, `service/policy.go:43-45`), `config_revision` = feed revision.
* Core calibrated: `live=true`, `core_started_at_millis=<identity>`, `groups` = latest Service API `SubscribeGroups`
  frame (empty array, never null) (`events_core.go:292-302`).
* `config_revision` is a random UUIDv4 regenerated whenever a file change touched the `groups` topic
  (`events_core.go:95-97`, `events.go:419-421`). It is an opaque change token, not a content hash.
* Coalescing: the first Service API groups frame starts a fixed **40 ms** window; later frames inside it replace the
  pending value without extending the deadline; at the end the snapshot is published with `notify=true`, i.e. even
  if identical to the previous one (delay-test completions must reach clients) (`events_core.go:70`, `:304-310`, `:351-362`).
* Delay results (`url_test_delay`, `url_test_time`) are carried inside `groups[].items[]`
  (`serviceapi/client.go:95-101`). There is no per-test id or completion flag (`docs/api/events.md`).

### 3.4 `subscriptions`

Full catalog summary list from `catalog.Scan(Type:"all", ProgressDir)` (`catalog.go:15-27` in httpapi).
Not tied to the core epoch: always valid, survives core resets (`events.go:254-256`, `events_core.go:129-133`).

### 3.5 `connections`

* Only when at least one client subscribed `connections`; subscribing increments `activity.Monitor.Watch` which makes the
  monitor open the Service API `SubscribeConnections` stream (`events.go:155-158`, `activity/monitor.go:61-66`, `:94-144`).
* Published from the 1 s ticker and on wake, only when the monitor revision changed (`events.go:358-373`, `:426-427`).
* `items` = active connections sorted by `started_at_ms` desc then `id`, followed by up to 1000 recently closed
  connections newest first; `total` = number of active ones; when offline `{online:false,total:0,items:null}`
  (`activity/monitor.go:68-91`, `:223-225`).

## 4. Ordering, deduplication and replay

* There is **no global ordering guarantee between topics**; clients must not assume an order
  (`docs/api/events.md`). Within one stream frames are written in hub order.
* The hub keeps `latest[name]` per event name. A new event identical (same epoch, same bytes) to `latest` is not
  re-sent to clients that already saw it, unless `notify` (`events.go:283-296`).
* New subscribers get the cached latest frames of their topics (replay) right after connecting, then live frames
  (`events.go:162-165`, `:310-324`, `:384-390`). Missing topics are refreshed on wake (`events.go:236-247`, `:389`).
* Slow consumer: each subscriber has an 8-frame buffer; when full the subscriber is **dropped** (stream ends)
  (`events.go:146`, `:297-302`).
* When the last subscriber leaves, the hub cancels itself and stops watching files and the core
  (`events.go:166-177`, `:305-307`).

## 5. Core instance identity and epochs

* The *core identity* is `service.json.core_started_at_millis` (Unix ms) of a `ready` state whose PID matches the
  configured core executable (`events_core.go:157-160`).
* Calibration: the feed opens a Service API client, calls `Ready()` (version ≥ 1 and `GetStartedAt` > 0) with a 1 s
  timeout; only if `StartedAt.UnixMilli == identity` **and** `service.json` is unchanged afterwards does it start the
  three Service API streams (`SubscribeStatus` 1 s, `SubscribeGroups`, `SubscribeClashMode`)
  (`events_core.go:171-237`; `serviceapi/client.go:178-199`).
* Every change of the recorded state or identity calls `reset()`: stops the streams, increments the **epoch**, records
  the new native state and deletes all cached frames except `subscriptions` (`events_core.go:119-135`).
* Before delivering a status/groups/traffic frame the hub drops it if its epoch is stale or if `service.json` changed
  since the epoch began (`events.go:253-266`, `:200-202`). Hence clients never see frames from an old core after a
  restart; they see `traffic {available:false}` and a fresh `status`/`groups` instead.
* Any Service API stream error resets the feed and emits `traffic {available:false}` (`events_core.go:320-324`).

The `/info` `instance_id` is a different identity: it identifies the **API server instance**
(`server.go:90-95`), changes on every API restart/reload/reset, and is used by `POST /service/reset`. SSE does not
carry it.

## 6. Change detection (what triggers refreshes)

fsnotify watches (`events.go:472-505`): `Home`, dir of `netproxy.json`, dir of `inbound.json`, `config/singbox`,
dir of `service.json` (StateRoot), `data`, `data/catalog`, StateRoot `subscriptions/` and each catalog group dir
(not `staging`, not dot-dirs). Mapping (`events.go:441-470`):

| Changed path | Topics |
|---|---|
| `service.json` or its directory | status, groups |
| `netproxy.json`, `inbound.json` (or their dirs) | status |
| `config/singbox` or `config/singbox/config.json` | status, groups |
| progress dir or a file in it | subscriptions |
| catalog root / its parent, `<group>/`, `<group>/meta.json`, `<group>/provider.json` | groups, subscriptions |

Dot-files and `*.lock` are ignored. Events are coalesced in a fixed **100 ms** window; create/remove/rename or an
fsnotify overflow triggers re-registration of watched directories (`events.go:349-356`, `:399-425`). A 1 s ticker
re-syncs the core identity even without file events (`events.go:378`, `:426-430`).

## 7. Reconnect semantics (client side, normative for compatibility)

* Kotlin manager: on any failure emits a synthetic error, waits 1 s doubling to 15 s, reconnects, and clears all
  cached frames on reconnect; a successful frame resets the back-off
  (`src/manager/shared/src/commonMain/kotlin/com/fanjv/netproxy/core/api/NetProxyApiClient.kt:51-70`).
* It only emits a snapshot to observers once *all* requested topics have a frame
  (`NetProxyApiClient.kt:76-91`), so `kited` must send an initial frame for every subscribed topic promptly after
  connect (Go does so via replay + `missingTopics`, `events.go:236-247`, `:384-390`).
* `connections` is subscribed only while the connections page is visible (`NetProxyApiClient.kt:93-101`).
* `docs/api/events.md`: 401/403 must not be retried; no event history.

## 8. Requirements for `kited`

1. Same frame format, names, codes and `data` schemas (§3); deterministic single-line JSON.
2. Per-client name filtering (`exclude`) and the 8-client / 8-frame limits (or larger, but never unbounded buffers).
3. Initial snapshot for every subscribed topic; heartbeat ≤ 10 s.
4. Core-identity gating: replace "Service API Ready + StartedAt" with concord's equivalent (see `core-coupling.md`):
   the identity must be a stable per-core-instance value exposed both in `service.json.core_started_at_millis` and
   in `status`/`traffic`/`groups`, because the manager compares them (`ServiceRepository.kt:22-23`) and sends it back
   in `POST /policy-groups/select|delay`.
5. 40 ms group coalescing with forced publish after delay tests; 100 ms file-change coalescing are implementation
   details but observable as latency.

## Open questions

1. With an embedded concord there may be no `service.json` written by a separate supervisor step; the epoch logic
   could key directly on the engine instance. Whether to keep `service.json` as the single source (recommended for
   CLI/scripts, see `lifecycle.md`) is a design decision, not determinable from source.
2. `process_cpu_ticks`/`system_cpu_ticks` are read from `/proc/<core pid>`; with an in-process core they would
   measure `kited` itself (`service.CPUUsage(pid)` = per-process ticks of the core PID + system ticks and CPU count, `src/netproxyd/internal/service/control.go:172-179`).
