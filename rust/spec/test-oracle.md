# Test oracle: Go tests that encode netproxyd contracts

Which Go tests under `src/netproxyd` can be ported to `kited` as conformance tests, grouped by
area. Baseline and citation rules: [`README.md`](README.md). Inventory: **585 `func Test…`
in 101 `_test.go` files** (extracted mechanically; script kept outside the repo). Sub-tests
(`t.Run`) are not counted separately.

**Portable** means the assertion is observable at a boundary `kited` must keep (HTTP/SSE,
files under Home/StateRoot, CLI/scripts) and does not depend on Go internals or on sing-box:

* `yes (HTTP black-box)` — drive `kited` over `/api/v1` with the same requests/expectations.
* `yes (data/file contract)` — same input files → same files/results; port as fixture tests.
* `yes (needs fake core)` — behavioural contract (transactions, rollback, status) whose Go test
  fakes the sing-box process; port with a fake/stub concord engine.
* `partial` — the contract is real but phrased in sing-box option schema or Go-internal
  mechanism (event feed caches, inotify batching); port only the observable effect, or rewrite
  fixtures once Q-CC-1 (config model, `core-coupling.md`) is decided.
* `no` — sing-box wire protocol (`serviceapi`), sing-box binary checks (`…TargetCore…`,
  `…SingBox…`), eBPF, or telemetry (dropped).

Totals by the rules in Appendix A: yes 397, partial 97, no 72, desktop/platform-specific 19.

## 1. Highest-value contract tests (port first)

These are the tests that pin the public surface the unchanged managers depend on
(`manager-usage.md`). Each was read, not only its name.

### 1.1 Route set, schemas and examples

| Test | Location | Asserts | Portable |
|---|---|---|---|
| `TestPublicContract` | `src/netproxyd/internal/httpapi/openapi_test.go:19` | every operation in `docs/public/openapi.json` is registered on the router and every registered route is documented ("missing operation" / "unregistered"). | yes — run against `kited`'s router; OpenAPI is the shared spec. |
| `TestPublicSSE` | `…/httpapi/openapi_test.go:71` | for topic sets `status,traffic`, `traffic`, `status`, `groups`, `subscriptions`, `connections`: `GET /api/v1/events?topics=…` with Bearer → 200 `text/event-stream`, each requested topic arrives, no unexpected event names, each payload valid. Frames are recorded for `docs/scripts/check-api.mjs` schema validation. | yes |
| `TestPublicExamples` | `…/httpapi/openapi_test.go:180` | `GET` of `info, service, catalog/groups, policy-groups?source=config, nodes, configs, configs/netproxy%2Fauto_start, mode, app-policy, logs` returns `ok`; retired paths `nodes/get, catalog, subscriptions, config?target=inbound, network/wifi-list` return 404. | yes |
| `TestRetiredNodeControlRoutesAreNotExposed` | `…/httpapi/resources_test.go:226` | legacy node-control routes return 404. | yes |
| `TestPublicDesktopApps` | `…/httpapi/openapi_test.go:154` | desktop app listing shape. | desktop only |

### 1.2 HTTP boundary, auth, CORS, strictness

| Test | Location | Asserts | Portable |
|---|---|---|---|
| `TestHTTPBoundaryRejectsUntrustedRequests` | `…/httpapi/server_test.go:204` | no auth → 401; wrong `Host` (`localhost:9090`) → 403; foreign or `null` `Origin` → 403; `?token=` query credential → 400; `PATCH /info` → 405; unknown path → 404; every rejection is an envelope with `schema:1, ok:false` and `Cache-Control: no-store`. | yes |
| `TestBrowserAccess` | `…/httpapi/server_test.go:32` | with an allowed origin, CORS preflight `OPTIONS /api/v1/events` → 204 with `Access-Control-Allow-Private-Network: true`; the actual `GET` without auth → 401. | yes |
| `TestPreflightRejectsUnknownCapabilities` | `…/httpapi/server_test.go:55` | preflight asking for a non-allowed method/header combination (`POST`+Authorization, `GET`+`X-Custom`, `HEAD`) → 403. | yes |
| `TestPlatformAccess` | `…/httpapi/server_test.go:74` | per platform (Android/Windows/Linux) listening on `0.0.0.0:9090`: LAN peer to LAN address → 200 with `Access-Control-Allow-Origin`; loopback → 200; public peer or public local address → 403; plus origin/optional-bearer rules (`testOriginAndOptionalBearer`). | yes (Android row) |
| `TestDecodeRejectsDuplicateUnknownAndMalformedJSON` | `…/httpapi/server_test.go:315` | request bodies `null`, `{"value":null}`, duplicate keys, unknown key, wrong type, trailing value, invalid UTF-8 are all rejected; body size is limited. | yes |
| `TestRequestBodyLimitHandlesKnownAndUnknownLengths` | `…/httpapi/server_test.go:578` | oversize bodies with and without `Content-Length` get an explicit HTTP status (413). | yes |
| `TestUnauthorizedSlowBodyCannotHoldConnection` | `…/httpapi/server_test.go:241` | unauthenticated slow body is rejected immediately and the connection closed. | yes |
| `TestHeadNeverEntersResourcesOrEvents` | `…/httpapi/server_test.go:274` | `HEAD` is rejected before business handling and never opens a subscription. | yes |
| `TestHTTPStatusIsExplicitAndDoesNotChangeCLIExitStatus` | `…/httpapi/server_test.go:606` | domain errors carry their explicit HTTP status. | yes |
| `TestCredentialProvisioningRouteRemoved` | `…/httpapi/server_test.go:114` | the old credential-provisioning route is gone. | yes |
| `TestLocalPanel`, `TestPanelPreflight` | `…/httpapi/server_test.go:150`, `…/httpapi/desktop_test.go:137` | built-in web panel entry and static asset types; panel cannot bypass auth. | yes |

### 1.3 Info, service, writes, shutdown

| Test | Location | Asserts | Portable |
|---|---|---|---|
| `TestInfoCachesVersionAndPreservesMemoryFields` | `…/httpapi/server_test.go:643` | `/info` version cached per running instance; memory field names/semantics stable. | yes (memory values are Go heap stats — Q-TO-2) |
| `TestParseCoreInfo` | `…/httpapi/server_test.go:629` | incomplete core info is not reported. | partial (sing-box `version` output) |
| `TestInfoAndWholeConfigReadSurviveBrokenModule` | `…/httpapi/server_test.go:429` | `/info` and whole-config read work with a broken module config. | yes |
| `TestDiagnosticDownloadIsCompleteAndOmitsCredentials` | `…/httpapi/server_test.go:448` | diagnostics bundle generated in the module workspace, cleaned up, and contains no management secret. | yes |
| `TestAcceptedWriteSurvivesDisconnectAndShutdownDrains`, `TestResourcesAcceptedWriteSurvivesRequestCancellation` | `…/httpapi/server_test.go:381`, `…/httpapi/resources_test.go:409` | once a write is accepted, client disconnect does not cancel the domain transaction; shutdown drains it. | yes |
| `TestEventsRemainConnectedPastRequestReadDeadline`, `TestEventsSendSnapshotAndCloseWithServer` | `…/httpapi/server_test.go:669`, `:710` | SSE outlives the normal request deadline, does not block server stop, sends an initial snapshot (including local groups) and closes with the server. | yes |
| `TestPublicResetRequiresCurrentInstanceAndExplicitConfirmation`, `TestPublicResetConfigScopeAndRevision` | `…/httpapi/management_test.go:60`, `:80` | `/service/reset` needs the current `instance_id` and `confirm:true`, is not repeatable; config-scope reset restores presets and honours revision. | yes |
| `TestResourcesConfigRevisionAndValidation`, `TestResourcesConfigRequiresRevisionAndRejectsPaths` | `…/httpapi/resources_test.go:269`, `:306` | validate-only does not write; save returns the actual revision; writes require a revision; path-like targets rejected. | yes (content is sing-box JSON — see Q-CC-1) |
| `TestResourcesModeUsesNativeNamesWhileStopped` | `…/httpapi/resources_test.go:334` | default mode is saved and readable while stopped, using native mode names. | partial (concord modes, Q-CC-2) |
| `TestPolicyRoutesWhileCoreStopped`, `TestConfiguredPolicyRouteIgnoresUnavailableReadyCore`, `TestConfiguredPolicyExpandsOnlyReferencedCatalogProviders` | `…/httpapi/policy_test.go:16`, `:71`, `:93` | `/policy-groups?source=config` works offline from config + Catalog; only referenced providers are expanded. | yes |
| `TestPublicConnectionControl`, `TestPublicUsage`, `TestTrafficStatisticsConfig` | `…/httpapi/activity_test.go:80`, `:13`, `:36` | connection close routes; usage recording on by default; stale statistics config rejected. | yes |
| `TestPublicTailscale` | `…/httpapi/tailscale_test.go:33` | invalid auth key rejected without echoing it. | yes if Tailscale kept (Q-CE-3) |

### 1.4 Data/file contracts

| Area | Key tests | Asserts |
|---|---|---|
| Catalog transactions | `TestRecoverRollsBackIncompletePair` (`src/netproxyd/internal/catalog/transaction_test.go:12`), `TestCatalogRecoverAfterEachRenameInterruption` (`…/catalog/process_lock_test.go:246`), `TestCatalogMultiProcessSameGroupWrites` (`…/catalog/process_lock_test.go:169`), `TestCatalogStaleOwnerAndPIDReuseDoNotBypassFileLock` (`…/catalog/process_lock_test.go:280`) | journal-based pair commit/rollback survives crashes at each rename; multi-process writers serialise; stale owner / PID reuse handled. Exact file names: Appendix A.6. |
| Subscriptions | `TestUpdateAndNotModified`, `TestUpdateRejectsEmptyProviderWithoutReplacingPrevious`, `TestCancelledUpdateKeepsPreviousProvider`, `TestUpdateFallsBackToDirectWhenConfiguredProxyFails` (`src/netproxyd/internal/subscription/…`, Appendix A.7) | 304 handling, never replacing a good provider with empty/failed content, cancellation semantics, proxy→direct fallback. |
| Fetch | `TestSubscriptionCrossHostRedirectStripsAuthenticationHeaders`, `TestSubscriptionRejectsHTTPSDowngradeEvenWhenInsecureIsAllowed`, `TestSubscriptionDefaultUserAgentAndEmptyExpire`, `TestSubscriptionMetadata` (Appendix A.8) | redirect header policy, no HTTPS downgrade, default User-Agent, `subscription-userinfo` parsing. |
| Module config | `TestModuleJSONDefaultsAndStrictValidation`, `TestAPIDefaultsAndValidation`, `TestModuleConfigAllowsExplicitEmptyAPISecret`, `TestModuleConfigProtectsAPISecret` (`src/netproxyd/internal/config/…`, Appendix A.13) | module JSON defaults (API listen/secret), strict decoding, empty secret disables auth, over-permissive file mode rejected. |
| Modes | `TestModesFollowNativeRulesAndDefault` (`src/netproxyd/internal/config/mode_test.go:8`) | available modes derived from `clash_mode` rules + default. partial (Q-CC-2). |
| Logs | `TestFormatEntryNormalizesFieldsAndMessage`, `TestParseEntriesAcceptsOnlyCanonicalFormat`, `TestFormatEntryRedactsAndBoundsMessageBeforeWrite`, `TestAppendKeepsTwoBackups` (`src/netproxyd/internal/logfile/…`) | canonical log line format, redaction before write, rotation with two backups. |
| Paths | `TestLayout`, `TestLayoutIsolatesAllTransientState`, `TestRejectLinkedWorkspace` (`src/netproxyd/internal/paths/…`) | Home/StateRoot layout (`models.md`), no symlinked workspace. |
| Locks | `TestTryAcquireRecoversAfterHolderExit` (`src/netproxyd/internal/processlock/lock_test.go:65`), `TestConfigLockRecoversAfterHolderExit` (`src/netproxyd/internal/config/config_test.go:149`) | lock files recover after holder exit; cancellation keeps the existing lock. |
| CLI / install | `TestResetHome`, `TestRecoverInterruptedReset`, `TestResetChecksDefaultPort`, `TestStageInstallPreservesLiveHomeUntilActivation`, `TestMissingSchemaRequiresExplicitReset` (`src/netproxyd/cmd/netproxyd/…`, Appendix A.2) | reset/install contracts the Magisk scripts rely on (`lifecycle.md`). |

### 1.5 Host behaviour (port with a fake engine)

Config apply transactions (`TestApplyConfig*`, `TestRecoverConfigApply*`, `TestConfigSection*`), inbound
partitions and backend switches (`TestInbound*`), mode (`TestApplyMode*`, `TestRuntimeModeReconciliation`),
network policy (`TestNetworkPolicy*`, `TestEvaluateNetwork*`), lifecycle locks and state file
(`TestLifecycleLock*`, `TestWriteServiceState*`, `TestStartState*`), log export redaction
(`TestExportLogs*`, `TestReadLog*`), Android vendor fixes (`TestGoogleFirewall*`, `TestColorOS*`)
— all in `src/netproxyd/internal/host/`, rows in Appendix A.3. They encode rollback/recovery
order and on-disk journals, which `kited` must keep if it keeps the file formats in `models.md`.
Tests whose names contain `TargetCore`/`SingBox` run the real sing-box binary and are **not** portable.

## 2. Not portable (by design)

* `internal/serviceapi` (28 tests): gRPC-web framing and protobuf decoding of sing-box's
  `daemon.StartedService` (`core-coupling.md` §1). Replace with tests of `kited`↔concord mapping.
* `internal/telemetry` (23) and `TestTelemetrySharesWorkerLifecycleWithoutSubscriptions`: telemetry dropped (`README.md`).
* `…TargetCore…`, `…SingBox…`, `…EBPF…` tests: sing-box binary / eBPF.
* `internal/httpapi` event-feed internals (`TestEventStateCache*`, `TestCoreFeed*`, `TestHub*`,
  `TestWatcher*`, …): Go implementation of the SSE pipeline. Their *observable* rules
  (initial full snapshot per topic, slow client closed rather than buffered, no stale frames
  after core identity change) are already specified in `events-sse.md` and should be tested at
  the SSE boundary instead.

## Open questions

* **Q-TO-1** Harness: port tests as Rust integration tests against `kited`, or as a language-neutral HTTP suite (e.g. replaying the requests in Appendix A plus `docs/scripts/check-api.mjs`) runnable against both netproxyd and `kited`? The latter gives a differential oracle.
* **Q-TO-2** `/info.memory` fields are Go heap statistics (`src/netproxyd/internal/httpapi/server.go:559-560`); what does `kited` report, and does any test or client depend on the values (manager does not read them, `manager-usage.md` §5)?
* **Q-TO-3** Tests phrased in sing-box JSON (`/configs`, provider, inbound, policy groups) can only be ported verbatim if Q-CC-1 keeps sing-box JSON as the user-facing format.
* **Q-TO-4** "First failure message" in Appendix A is a mechanical extract of the first `t.Fatal*/t.Error*` string literal and is evidence of the assertion, not a full description; tests without one show `—`.

## Appendix A. Full inventory

### A.1 HTTP API & SSE (`internal/httpapi`) — 98 tests (yes: 70, desktop: 5, partial: 22, no: 1)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestPublicUsage` | `src/netproxyd/internal/httpapi/activity_test.go:13` | 默认应开启流量记录 | yes (HTTP black-box) |
| `TestTrafficStatisticsConfig` | `src/netproxyd/internal/httpapi/activity_test.go:36` | 统计配置与运行状态不一致，应为 %t: %v | yes (HTTP black-box) |
| `TestPublicConnectionControl` | `src/netproxyd/internal/httpapi/activity_test.go:80` | — | yes (HTTP black-box) |
| `TestAndroidAppsPreparePrivateCacheAndRemainCancellable` | `src/netproxyd/internal/httpapi/android_test.go:39` | 未准备图标缓存目录 | yes (HTTP black-box) |
| `TestAndroidAppsPlatformFailureIsNotAnEmptySnapshot` | `src/netproxyd/internal/httpapi/android_test.go:81` | 平台失败被转换为空清单 | yes (HTTP black-box) |
| `TestAndroidAppsWaitingForPlatformRemainsCancellable` | `src/netproxyd/internal/httpapi/android_test.go:92` | 取消后启动了平台进程 | yes (HTTP black-box) |
| `TestAndroidAppsQueriesShareOneWriter` | `src/netproxyd/internal/httpapi/android_test.go:113` | 图标生成与清理发生并行写入 | yes (HTTP black-box) |
| `TestAndroidIconReadsCachedFileWithoutPlatformAndSupportsETag` | `src/netproxyd/internal/httpapi/android_test.go:140` | 缓存读取不应启动 Android 进程 | yes (HTTP black-box) |
| `TestAndroidAppsIconKeyCanBeReadUnchanged` | `src/netproxyd/internal/httpapi/android_test.go:186` | 应用清单无效 | yes (HTTP black-box) |
| `TestLinuxAppIcon` | `src/netproxyd/internal/httpapi/apps_linux_test.go:15` | 图标不允许越过系统共享目录 | desktop only |
| `TestWindowsAppIcon` | `src/netproxyd/internal/httpapi/apps_windows_test.go:11` | 本机程序识别失败 | desktop only |
| `TestDesktopHostScope` | `src/netproxyd/internal/httpapi/desktop_test.go:20` | — | desktop only |
| `TestPanelPreflight` | `src/netproxyd/internal/httpapi/desktop_test.go:137` | %s: %d %v | yes (HTTP black-box) |
| `TestDeviceIPv4Selection` | `src/netproxyd/internal/httpapi/device_info_test.go:8` | device IPv4 = %q; want %q | yes (HTTP black-box) |
| `TestWindowsLANIPv4` | `src/netproxyd/internal/httpapi/device_info_windows_test.go:8` | after %s: got %v, want %q | desktop only |
| `TestEventStateCacheRejectsReplacementWithSameMetadata` | `src/netproxyd/internal/httpapi/events_test.go:134` | 相同 mtime/size 的新 inode 允许旧帧发送 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestEventStateCacheDoesNotBindOldReadToNewFile` | `src/netproxyd/internal/httpapi/events_test.go:179` | stat-read-stat 替换竞态未被拒绝 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestEventStateCacheReadRaceWithIdenticalMetadata` | `src/netproxyd/internal/httpapi/events_test.go:205` | 相同元数据替换绕过 stat-read-stat 门禁 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestEventStateCacheIsSharedAcrossConcurrentClients` | `src/netproxyd/internal/httpapi/events_test.go:236` | 并发门禁读取失败 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestFeedDoesNotRefreshOnEveryFailedCalibration` | `src/netproxyd/internal/httpapi/events_test.go:290` | 未进入等待校准状态 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestFeedReportsRecordedCoreExitWithoutBelievingReadyFile` | `src/netproxyd/internal/httpapi/events_test.go:328` | 不应把宿主 PID 当作核心: %+v, identity=%d | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestConfiguredChangePublishesEvenWhenCoreMembersAreUnchanged` | `src/netproxyd/internal/httpapi/events_test.go:349` | 相同配置和核心数据重复发布 | yes (HTTP black-box) |
| `TestCoreGroupsNotifyEvenWhenNoDelayChanged` | `src/netproxyd/internal/httpapi/events_test.go:371` | 收到意外事件 %s | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreGroupsFixedWindowPublishesLatestWithoutRPC` | `src/netproxyd/internal/httpapi/events_test.go:392` | 相同 core 身份触发重新校准 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreFeedRejectsOldGenerationAndQueuedFramesAfterFailure` | `src/netproxyd/internal/httpapi/events_test.go:461` | 旧 generation 启动了合并窗口 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreGroupWindowCannotPublishAfterStateReplacement` | `src/netproxyd/internal/httpapi/events_test.go:482` | 合并窗口发出了替换前的 core 帧 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreFeedCancellationUnblocksFullQueueAndAllStreams` | `src/netproxyd/internal/httpapi/events_test.go:499` | core 流未建立 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreModeEventsUpdateStatusWithoutGroupsOrRPC` | `src/netproxyd/internal/httpapi/events_test.go:545` | 模式变更触发了整个 status 读取 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestMissingTopicsRequiresFullInitialStatus` | `src/netproxyd/internal/httpapi/events_test.go:592` | traffic 错误替代了完整 status | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestCoreFeedStopsWhenOnlyPersistentSubscribersRemain` | `src/netproxyd/internal/httpapi/events_test.go:608` | 仅订阅持久主题时仍保留 core 流 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestStatusSubscriberJoiningGroupsFeedGetsFullSnapshotAndCurrentTraffic` | `src/netproxyd/internal/httpapi/events_test.go:620` | 新 status 消费者未收到当前内存百分比快照 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestHubNewClientGetsAllTopicsWithoutReplayingOldClient` | `src/netproxyd/internal/httpapi/events_test.go:658` | 新客户端缺少未变化主题 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestHubClosesSlowClientWithoutGrowingQueue` | `src/netproxyd/internal/httpapi/events_test.go:683` | 慢客户端没有关闭 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestQueuedRuntimeEventsCannotEscapeIdentityGate` | `src/netproxyd/internal/httpapi/events_test.go:700` | 相同身份被拒绝 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestFileEventsOnlyRefreshAffectedTopics` | `src/netproxyd/internal/httpapi/events_test.go:732` | %s (%s): got %d, want %d | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestWatcherOverflowRebuildsWatchesAndSnapshots` | `src/netproxyd/internal/httpapi/events_test.go:815` | 文件监听错误未被消费 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestWatcherFailureClosesStreamInsteadOfServingStaleState` | `src/netproxyd/internal/httpapi/events_test.go:843` | 文件监听错误未被消费 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestFileEventBatchHasFixedRefreshDeadline` | `src/netproxyd/internal/httpapi/events_test.go:857` | 文件事件未被消费 | partial (Go-internal mechanism; port only observable SSE effect) |
| `TestPublicReleaseLookup` | `src/netproxyd/internal/httpapi/management_test.go:30` | — | yes (HTTP black-box) |
| `TestPublicResetRequiresCurrentInstanceAndExplicitConfirmation` | `src/netproxyd/internal/httpapi/management_test.go:60` | 不得重复执行 | yes (HTTP black-box) |
| `TestPublicResetConfigScopeAndRevision` | `src/netproxyd/internal/httpapi/management_test.go:80` | 未恢复预置值 | yes (HTTP black-box) |
| `TestPublicContract` | `src/netproxyd/internal/httpapi/openapi_test.go:19` | missing operation %s | yes (HTTP black-box) |
| `TestPublicSSE` | `src/netproxyd/internal/httpapi/openapi_test.go:71` | unexpected event %s | yes (HTTP black-box) |
| `TestPublicDesktopApps` | `src/netproxyd/internal/httpapi/openapi_test.go:154` | — | desktop only |
| `TestPublicExamples` | `src/netproxyd/internal/httpapi/openapi_test.go:180` | %s: %d %s | yes (HTTP black-box) |
| `TestPolicyRoutesWhileCoreStopped` | `src/netproxyd/internal/httpapi/policy_test.go:16` | unexpected configured snapshot: %+v | yes (HTTP black-box) |
| `TestConfiguredPolicyRouteIgnoresUnavailableReadyCore` | `src/netproxyd/internal/httpapi/policy_test.go:71` | live route unexpectedly found a usable core | yes (HTTP black-box) |
| `TestConfiguredPolicyExpandsOnlyReferencedCatalogProviders` | `src/netproxyd/internal/httpapi/policy_test.go:93` | unexpected offline snapshot: %+v | yes (HTTP black-box) |
| `TestResourcesSubscriptionAutoName` | `src/netproxyd/internal/httpapi/resources_extra_test.go:32` | got name %q tag %q, want %q; calls=%d err=%v | yes (HTTP black-box) |
| `TestResourcesSubscriptionNodeSupportsStructuredEdit` | `src/netproxyd/internal/httpapi/resources_extra_test.go:61` | incorrect original subscription node: %+v | yes (HTTP black-box) |
| `TestResourcesSubscriptionSummariesPrivateSettingsAndProgress` | `src/netproxyd/internal/httpapi/resources_extra_test.go:93` | 订阅列表失败: %s | yes (HTTP black-box) |
| `TestResourcesSubscriptionAddAndUpdatesPreserveDomainResult` | `src/netproxyd/internal/httpapi/resources_extra_test.go:150` | 默认 User-Agent 改变 | yes (HTTP black-box) |
| `TestTUNRejectsConflictingProviderBeforeCommit` | `src/netproxyd/internal/httpapi/resources_extra_test.go:185` | 未拒绝冲突: %d %s | yes (HTTP black-box) |
| `TestSubscriptionBatchReportsPartialAndIdleCancel` | `src/netproxyd/internal/httpapi/resources_extra_test.go:226` | 空闲时不应发出取消请求 | yes (HTTP black-box) |
| `TestResourcesSubscriptionFailedDownloadReportsPersistedSettings` | `src/netproxyd/internal/httpapi/resources_extra_test.go:266` | 下载失败未保留领域错误: %s | yes (HTTP black-box) |
| `TestResourcesSubscriptionRejectsPathTargetsAndClientRuntimeOptions` | `src/netproxyd/internal/httpapi/resources_extra_test.go:292` | 订阅接受了非法参数: %s | yes (HTTP black-box) |
| `TestResourcesLogsReuseRedactionAndStableEntries` | `src/netproxyd/internal/httpapi/resources_extra_test.go:321` | 日志未脱敏: %s | yes (HTTP black-box) |
| `TestResourcesEBPFDiagnosticRequiresKnownMode` | `src/netproxyd/internal/httpapi/resources_extra_test.go:350` | 诊断接受了非法参数: %s | no (sing-box binary / eBPF) |
| `TestResourcesImportSharesBoundedRequestSize` | `src/netproxyd/internal/httpapi/resources_extra_test.go:367` | 超大正文未被统一拒绝: %s | yes (HTTP black-box) |
| `TestSubscriptionValidationUsesUnprocessableStatus` | `src/netproxyd/internal/httpapi/resources_extra_test.go:380` | 订阅校验错误被误报为内部错误 | yes (HTTP black-box) |
| `TestResourcesNodeContentNeedsNoTemporaryFiles` | `src/netproxyd/internal/httpapi/resources_extra_test.go:400` | 节点内容入口创建了临时目录: %v | yes (HTTP black-box) |
| `TestResourcesReadAndStopDoNotWaitForExpensiveSlots` | `src/netproxyd/internal/httpapi/resources_extra_test.go:411` | 停服启动了 Worker: %v | yes (HTTP black-box) |
| `TestResourcesLocalGroupLifecycle` | `src/netproxyd/internal/httpapi/resources_test.go:136` | %s 未拒绝缺失或空白的分组 ID: %d | yes (HTTP black-box) |
| `TestResourcesReadWhileCoreStopped` | `src/netproxyd/internal/httpapi/resources_test.go:168` | 停止状态错误: %+v | yes (HTTP black-box) |
| `TestResourcesNodeTagsPreserveSlashes` | `src/netproxyd/internal/httpapi/resources_test.go:211` | 接受了多级路径节点标签 | yes (HTTP black-box) |
| `TestRetiredNodeControlRoutesAreNotExposed` | `src/netproxyd/internal/httpapi/resources_test.go:226` | legacy route %s %s returned %d | yes (HTTP black-box) |
| `TestResourcesNodeContentAndImportNeverReadPaths` | `src/netproxyd/internal/httpapi/resources_test.go:239` | 请求读取了文件路径: %s | yes (HTTP black-box) |
| `TestResourcesConfigRevisionAndValidation` | `src/netproxyd/internal/httpapi/resources_test.go:269` | 校验写入了配置 | yes (HTTP black-box) |
| `TestResourcesConfigRequiresRevisionAndRejectsPaths` | `src/netproxyd/internal/httpapi/resources_test.go:306` | 接受不安全配置输入: %s | yes (HTTP black-box) |
| `TestResourcesModeUsesNativeNamesWhileStopped` | `src/netproxyd/internal/httpapi/resources_test.go:334` | 默认模式未保存: %+v | yes (HTTP black-box) |
| `TestResourcesReadConfigCanRecoverBrokenEditorContent` | `src/netproxyd/internal/httpapi/resources_test.go:350` | 损坏原文不可修复: %+v | yes (HTTP black-box) |
| `TestResourcesServiceActionsAndUnknownCommands` | `src/netproxyd/internal/httpapi/resources_test.go:363` | 服务操作未校验请求 %s: %s | yes (HTTP black-box) |
| `TestResourcesRejectMalformedBodiesAndQueryTargets` | `src/netproxyd/internal/httpapi/resources_test.go:383` | 接受非法 JSON: %s | yes (HTTP black-box) |
| `TestResourcesAcceptedWriteSurvivesRequestCancellation` | `src/netproxyd/internal/httpapi/resources_test.go:409` | 浏览器取消中断已接受写入: %s | yes (HTTP black-box) |
| `TestResourcesSubscriptionDownloadBudgetIsBounded` | `src/netproxyd/internal/httpapi/resources_test.go:432` | 预算 %d: %s != %s | yes (HTTP black-box) |
| `TestBrowserAccess` | `src/netproxyd/internal/httpapi/server_test.go:32` | — | yes (HTTP black-box) |
| `TestPreflightRejectsUnknownCapabilities` | `src/netproxyd/internal/httpapi/server_test.go:55` | — | yes (HTTP black-box) |
| `TestPlatformAccess` | `src/netproxyd/internal/httpapi/server_test.go:74` | — | yes (HTTP black-box) |
| `TestCredentialProvisioningRouteRemoved` | `src/netproxyd/internal/httpapi/server_test.go:114` | — | yes (HTTP black-box) |
| `TestLocalPanel` | `src/netproxyd/internal/httpapi/server_test.go:150` | %s: %d, %s | yes (HTTP black-box) |
| `TestHTTPBoundaryRejectsUntrustedRequests` | `src/netproxyd/internal/httpapi/server_test.go:204` | 私有响应可被缓存 | yes (HTTP black-box) |
| `TestUnauthorizedSlowBodyCannotHoldConnection` | `src/netproxyd/internal/httpapi/server_test.go:241` | 未鉴权慢正文阻塞了拒绝响应 | yes (HTTP black-box) |
| `TestHeadNeverEntersResourcesOrEvents` | `src/netproxyd/internal/httpapi/server_test.go:274` | HEAD 进入业务处理或持续订阅 | yes (HTTP black-box) |
| `TestDecodeRejectsDuplicateUnknownAndMalformedJSON` | `src/netproxyd/internal/httpapi/server_test.go:315` | 无效请求被接受 | yes (HTTP black-box) |
| `TestServerStartsWithoutInvokingAndroidPlatform` | `src/netproxyd/internal/httpapi/server_test.go:351` | API 启动或普通读取触发平台进程 | yes (HTTP black-box) |
| `TestAcceptedWriteSurvivesDisconnectAndShutdownDrains` | `src/netproxyd/internal/httpapi/server_test.go:381` | 关闭丢弃了已接受写入 | yes (HTTP black-box) |
| `TestInfoAndWholeConfigReadSurviveBrokenModule` | `src/netproxyd/internal/httpapi/server_test.go:429` | 诊断包未在模块工作区生成并清理: %v %v | yes (HTTP black-box) |
| `TestDiagnosticDownloadIsCompleteAndOmitsCredentials` | `src/netproxyd/internal/httpapi/server_test.go:448` | 诊断包未在模块工作区生成并清理: %v %v | yes (HTTP black-box) |
| `TestAndroidAppReadCanExceedFifteenSeconds` | `src/netproxyd/internal/httpapi/server_test.go:490` | 应用查询被普通读取期限中断 | yes (HTTP black-box) |
| `TestShutdownCancelsSubscriptionTransferButPreservesProvider` | `src/netproxyd/internal/httpapi/server_test.go:523` | 订阅下载没有启动 | yes (HTTP black-box) |
| `TestRequestBodyLimitHandlesKnownAndUnknownLengths` | `src/netproxyd/internal/httpapi/server_test.go:578` | 超大正文未返回明确 HTTP 状态 | yes (HTTP black-box) |
| `TestHTTPStatusIsExplicitAndDoesNotChangeCLIExitStatus` | `src/netproxyd/internal/httpapi/server_test.go:606` | %s: %d | yes (HTTP black-box) |
| `TestParseCoreInfo` | `src/netproxyd/internal/httpapi/server_test.go:629` | 不应上报不完整的内核信息 | yes (HTTP black-box) |
| `TestInfoCachesVersionAndPreservesMemoryFields` | `src/netproxyd/internal/httpapi/server_test.go:643` | 版本没有按运行实例缓存 | yes (HTTP black-box) |
| `TestEventsRemainConnectedPastRequestReadDeadline` | `src/netproxyd/internal/httpapi/server_test.go:669` | 事件流阻止管理服务停止 | yes (HTTP black-box) |
| `TestEventsSendSnapshotAndCloseWithServer` | `src/netproxyd/internal/httpapi/server_test.go:710` | 事件流没有初始快照 | yes (HTTP black-box) |
| `TestLastTailscaleServer` | `src/netproxyd/internal/httpapi/tailscale_test.go:16` | 未恢复上次控制服务器选择 | yes (HTTP black-box) |
| `TestPublicTailscale` | `src/netproxyd/internal/httpapi/tailscale_test.go:33` | 应拒绝无效密钥，不能回显原始值 | yes (HTTP black-box) |

### A.2 CLI, install, reset, API host (`cmd/netproxyd`) — 23 tests (yes: 21, desktop/platform-specific: 2)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestAPIResetRebindsAfterResponse` | `src/netproxyd/cmd/netproxyd/api_test.go:75` | 重置未更新实例身份 | yes (CLI/install contract) |
| `TestAPIServerRecoversWithoutWake` | `src/netproxyd/cmd/netproxyd/api_test.go:136` | 主动取消未正常退出: %v | yes (CLI/install contract) |
| `TestAPIHostBackoffAndWake` | `src/netproxyd/cmd/netproxyd/api_test.go:209` | 初次启动次数: %d | yes (CLI/install contract) |
| `TestAPIHostUnexpectedExitAndStableReset` | `src/netproxyd/cmd/netproxyd/api_test.go:260` | 意外退出未重试或错误变化未报告: attempts=%d reports=%v | yes (CLI/install contract) |
| `TestAPIHostWakeDrainsOldInstance` | `src/netproxyd/cmd/netproxyd/api_test.go:316` | 相同配置重启了运行实例 | yes (CLI/install contract) |
| `TestAPIHostCanceledBeforeStart` | `src/netproxyd/cmd/netproxyd/api_test.go:384` | 已取消的宿主仍尝试启动: err=%v attempts=%d reports=%d | yes (CLI/install contract) |
| `TestAPIHostWakeWithPendingExit` | `src/netproxyd/cmd/netproxyd/api_test.go:400` | wake 与退出同时就绪时仍等待退避: %d | yes (CLI/install contract) |
| `TestAPIHostCanceledDuringDrain` | `src/netproxyd/cmd/netproxyd/api_test.go:451` | 主动关停产生错误: %v | yes (CLI/install contract) |
| `TestServiceStopsAfterCleanup` | `src/netproxyd/cmd/netproxyd/desktop_windows_test.go:13` | state=%v, want %v | yes (CLI/install contract) |
| `TestServiceFailure` | `src/netproxyd/cmd/netproxyd/desktop_windows_test.go:57` | 未向系统报告启动失败 | yes (CLI/install contract) |
| `TestServiceRejectsUntrustedHome` | `src/netproxyd/cmd/netproxyd/desktop_windows_test.go:64` | 接受了相对目录 | yes (CLI/install contract) |
| `TestWindowsBundle` | `src/netproxyd/cmd/netproxyd/host_windows_test.go:13` | — | desktop/platform-specific |
| `TestUpgradeUsesProgramDirectory` | `src/netproxyd/cmd/netproxyd/host_windows_test.go:36` | 版本或程序目录不正确 | yes (CLI/install contract) |
| `TestFirstRunAndDeletedDefault` | `src/netproxyd/cmd/netproxyd/initialize_test.go:13` | 默认 API 未随宿主配置初始化: %+v %v | yes (CLI/install contract) |
| `TestActivateOnlyCompleteHome` | `src/netproxyd/cmd/netproxyd/initialize_test.go:45` | 接受了不完整的候选数据 | yes (CLI/install contract) |
| `TestPreserveOnFirstInstallAndUpgrade` | `src/netproxyd/cmd/netproxyd/install_test.go:33` | preserve created configuration before first startup | yes (CLI/install contract) |
| `TestDesktopUpgradeStart` | `src/netproxyd/cmd/netproxyd/install_test.go:133` | running=%v: got %s want %s | desktop/platform-specific |
| `TestMissingSchemaRequiresExplicitReset` | `src/netproxyd/cmd/netproxyd/install_test.go:196` | accepted unversioned data | yes (CLI/install contract) |
| `TestInstallRejectsCatalogSymlink` | `src/netproxyd/cmd/netproxyd/install_test.go:209` | accepted a catalog symlink | yes (CLI/install contract) |
| `TestStageInstallPreservesLiveHomeUntilActivation` | `src/netproxyd/cmd/netproxyd/install_test.go:222` | staging replaced the activation candidate before validation | yes (CLI/install contract) |
| `TestResetChecksDefaultPort` | `src/netproxyd/cmd/netproxyd/reset_test.go:14` | 不应重复绑定自己的地址 | yes (CLI/install contract) |
| `TestResetHome` | `src/netproxyd/cmd/netproxyd/reset_test.go:25` | 未恢复服务端默认设置 | yes (CLI/install contract) |
| `TestRecoverInterruptedReset` | `src/netproxyd/cmd/netproxyd/reset_test.go:72` | 未还原原配置 | yes (CLI/install contract) |

### A.3 Host operations: config transactions, inbound, mode, network, logs, lifecycle (`internal/host`) — 158 tests (yes: 138, no: 15, desktop/platform-specific: 5)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestCatalogRemovalWaitsForLifecycleBeforeCommit` | `src/netproxyd/internal/host/app_test.go:59` | 等待生命周期锁未传播取消: %v | yes (needs fake core) |
| `TestNodeRemovalRejectsBrokenNativeConfigBeforeCommit` | `src/netproxyd/internal/host/app_test.go:98` | 原生配置损坏时仍删除了节点 | yes (needs fake core) |
| `TestCatalogSyncCleanupDeadlineIncludesLockWait` | `src/netproxyd/internal/host/app_test.go:117` | 收尾等待锁没有遵循独立时限: attempted=%v elapsed=%v err=%v | yes (needs fake core) |
| `TestRemoveGroupRecoversConfigBeforeDeletion` | `src/netproxyd/internal/host/app_test.go:133` | 删除订阅发生在配置恢复之前: %v | yes (needs fake core) |
| `TestNodeAppendFileTargetsLocalGroup` | `src/netproxyd/internal/host/app_test.go:166` | initialize office group: %v | yes (needs fake core) |
| `TestLoadAppPolicyReturnsTypedSettings` | `src/netproxyd/internal/host/app_test.go:222` | unexpected app policy: %+v | yes (needs fake core) |
| `TestUpdateAllSubscriptionsPreservesStructuredFailure` | `src/netproxyd/internal/host/app_test.go:237` | update-all hid the subscription failure | yes (needs fake core) |
| `TestEditSubscriptionFailureReportsPersistedSettings` | `src/netproxyd/internal/host/app_test.go:267` | failed subscription edit was reported as success | yes (needs fake core) |
| `TestAddSubscriptionCancellationReportsPersistedGroup` | `src/netproxyd/internal/host/app_test.go:305` | subscription request did not start | yes (needs fake core) |
| `TestEditSubscriptionSchedulingOnlyDoesNotReload` | `src/netproxyd/internal/host/app_test.go:354` | 编辑调度字段失败: %v | yes (needs fake core) |
| `TestSubscriptionPathsPassTransferContext` | `src/netproxyd/internal/host/app_transfer_test.go:19` | Worker 构造丢失 TransferContext | yes (needs fake core) |
| `TestCatalogCandidatePreservesExplicitReferences` | `src/netproxyd/internal/host/catalog_runtime_test.go:20` | want %q, got %v | yes (needs fake core) |
| `TestCatalogRemovalReloadFailureRestoresProviderAndRuntime` | `src/netproxyd/internal/host/catalog_runtime_test.go:52` | candidate removal was not installed: %v | yes (needs fake core) |
| `TestCatalogNodeWriteRejectsNativeNamespaceCollision` | `src/netproxyd/internal/host/catalog_runtime_test.go:107` | unexpected collision result: %v | yes (needs fake core) |
| `TestSubscriptionCreationReservesNativeTagsAndUsesHostname` | `src/netproxyd/internal/host/catalog_runtime_test.go:117` | name and tag do not match or replaced the internal ID: %+v, %v | yes (needs fake core) |
| `TestSubscriptionRenameReloadsAndRollsBackOnFailure` | `src/netproxyd/internal/host/catalog_runtime_test.go:136` | Provider tag = %q, want %q: %v | yes (needs fake core) |
| `TestSubscriptionCommitGuardRejectsBusyLifecycle` | `src/netproxyd/internal/host/catalog_runtime_test.go:188` | conflicting lifecycle operation not rejected: %v | yes (needs fake core) |
| `TestLocalGroupNamesAndDeleteGuard` | `src/netproxyd/internal/host/catalog_runtime_test.go:202` | 删除被显式引用的本地分组: %v | yes (needs fake core) |
| `TestRemovingLastProviderRejectsEmptyNativeGroup` | `src/netproxyd/internal/host/catalog_runtime_test.go:225` | empty configured URLTest was accepted: %v | yes (needs fake core) |
| `TestSubscriptionCandidateCannotRemoveConfiguredMember` | `src/netproxyd/internal/host/catalog_runtime_test.go:242` | subscription candidate was not rejected: %v | yes (needs fake core) |
| `TestMoveProcessToRootCgroup` | `src/netproxyd/internal/host/cgroup_test.go:9` | 移动进程到 root cgroup 失败: %v | yes (needs fake core) |
| `TestMoveProcessToRootCgroupSkipsUnavailableCgroupV2` | `src/netproxyd/internal/host/cgroup_test.go:27` | 不存在 cgroup v2 控制文件时不应阻止启动: %v | yes (needs fake core) |
| `TestCheckWithoutSystemTemp` | `src/netproxyd/internal/host/config_apply_test.go:190` | %s: %v | yes (needs fake core) |
| `TestApplyConfigValidateOnlyDoesNotModifyRuntime` | `src/netproxyd/internal/host/config_apply_test.go:212` | validate config: %v | yes (needs fake core) |
| `TestLogOutputValidationDoesNotMigrateOrReplaceConfig` | `src/netproxyd/internal/host/config_apply_test.go:230` | 不支持的日志输出未明确拒绝: %v | yes (needs fake core) |
| `TestCheckServiceUsesTemporaryRuntime` | `src/netproxyd/internal/host/config_apply_test.go:275` | check service: %v | yes (needs fake core) |
| `TestApplyConfigSingBoxCheckFailureDoesNotReplaceConfig` | `src/netproxyd/internal/host/config_apply_test.go:286` | sing-box check failure was accepted | no (sing-box binary / eBPF) |
| `TestApplyConfigSavesWhenServiceIsStopped` | `src/netproxyd/internal/host/config_apply_test.go:304` | apply config: %v | yes (needs fake core) |
| `TestApplyConfigReloadSuccessCommitsRuntime` | `src/netproxyd/internal/host/config_apply_test.go:325` | apply and reload config: %v | yes (needs fake core) |
| `TestApplyConfigReloadFailureRestoresStaticAndRuntime` | `src/netproxyd/internal/host/config_apply_test.go:355` | reload failure was accepted | yes (needs fake core) |
| `TestApplyConfigCommitFailureRestoresAndReloadsOldRuntime` | `src/netproxyd/internal/host/config_apply_test.go:389` | unexpected committed journal failure: %v | yes (needs fake core) |
| `TestApplyConfigCommitFailureReportsRollbackErrors` | `src/netproxyd/internal/host/config_apply_test.go:425` | 磁盘恢复失败时不能 reload 半恢复配置 | yes (needs fake core) |
| `TestRecoverConfigApplyBeforeAndAfterRename` | `src/netproxyd/internal/host/config_apply_test.go:475` | recover %s: %v | yes (needs fake core) |
| `TestExplicitStopDiscardsInterruptedRuntimeIntent` | `src/netproxyd/internal/host/config_apply_test.go:514` | 应返回磁盘恢复错误: %v | yes (needs fake core) |
| `TestRecoverConfigApplyAfterRollbackCleanupWasInterrupted` | `src/netproxyd/internal/host/config_apply_test.go:592` | — | yes (needs fake core) |
| `TestConfigRollbackFailureKeepsSnapshotsForRetry` | `src/netproxyd/internal/host/config_apply_test.go:616` | 恢复错误丢失: %v | yes (needs fake core) |
| `TestHostSwitchesDoNotReloadRunningService` | `src/netproxyd/internal/host/config_apply_test.go:658` | 宿主开关触发了核心 reload | yes (needs fake core) |
| `TestModulePartitionsPreserveIndependentRevisions` | `src/netproxyd/internal/host/config_apply_test.go:695` | 错误接受过期的 API 配置 | yes (needs fake core) |
| `TestModulePartitionsRejectDeletionAndInvalidValues` | `src/netproxyd/internal/host/config_apply_test.go:745` | 接受了无效分区: %+v | yes (needs fake core) |
| `TestConcurrentAppAddsKeepEveryPackage` | `src/netproxyd/internal/host/config_apply_test.go:771` | 并发写入丢失名单: %s | yes (needs fake core) |
| `TestApplyConfigDiskWriteFailureDoesNotReplaceConfig` | `src/netproxyd/internal/host/config_apply_test.go:801` | disk write failure was accepted | yes (needs fake core) |
| `TestApplyConfigContentRepairsStoppedWholeConfig` | `src/netproxyd/internal/host/config_content_test.go:13` | 无法读取损坏配置及其 revision | yes (needs fake core) |
| `TestApplyConfigContentDoesNotRepairBrokenTreeBySection` | `src/netproxyd/internal/host/config_content_test.go:61` | 分区保存修复了无法合并的损坏整份配置 | yes (needs fake core) |
| `TestApplyConfigContentRepairKeepsRollbackAndRecovery` | `src/netproxyd/internal/host/config_content_test.go:92` | 恢复失败未传播 | yes (needs fake core) |
| `TestApplyConfigContentRepairUsesConfirmedRunningBackend` | `src/netproxyd/internal/host/config_content_test.go:139` | 停止旧核心前已经覆盖坏配置 | yes (needs fake core) |
| `TestApplyConfigContentRepairRejectsUnconfirmedInstance` | `src/netproxyd/internal/host/config_content_test.go:196` | 没有真实实例仍修复运行配置 | yes (needs fake core) |
| `TestApplyConfigContentRepairSwitchFailureRestoresActualInstance` | `src/netproxyd/internal/host/config_content_test.go:237` | 未使用已确认旧实例恢复 | yes (needs fake core) |
| `TestConfigSectionEditsPreserveOtherSections` | `src/netproxyd/internal/host/config_sections_test.go:26` | DNS 编辑内容泄漏了其他分区 | yes (needs fake core) |
| `TestConfigSectionValidateRollbackAndDelete` | `src/netproxyd/internal/host/config_sections_test.go:78` | 完整配置检查失败不能保存分区 | yes (needs fake core) |
| `TestConfigSectionRejectsInvalidOrForeignFields` | `src/netproxyd/internal/host/config_sections_test.go:125` | 接受了非法分区: %s | yes (needs fake core) |
| `TestConfigListAndFullDocumentConflict` | `src/netproxyd/internal/host/config_sections_test.go:142` | 列表目标不可读: %s: %v | yes (needs fake core) |
| `TestConfigListExposesAllSectionsWithoutWritingDefaults` | `src/netproxyd/internal/host/config_sections_test.go:193` | 分区重复: %s | yes (needs fake core) |
| `TestNativeLocalRuleSetUsesCoreMatchers` | `src/netproxyd/internal/host/config_test.go:15` | 预期 %q，实际 %v | yes (needs fake core) |
| `TestNativeRuleValidationTargetCore` | `src/netproxyd/internal/host/config_test.go:58` | invalid=%v: %v | no (sing-box binary / eBPF) |
| `TestApplyNativeRulesStoppedValidatesBeforeCommit` | `src/netproxyd/internal/host/config_test.go:74` | 重复键不应通过配置检查 | yes (needs fake core) |
| `TestListConfigsUsesReadableRuntimeID` | `src/netproxyd/internal/host/config_test.go:117` | 内部状态文件不应出现在配置列表: %q | yes (needs fake core) |
| `TestDesktopAppPolicy` | `src/netproxyd/internal/host/desktop_apps_test.go:17` | 修改了用户主配置 | desktop/platform-specific |
| `TestDesktopEmptyLists` | `src/netproxyd/internal/host/desktop_apps_test.go:71` | — | desktop/platform-specific |
| `TestProbeEBPFReport` | `src/netproxyd/internal/host/ebpf_test.go:33` | 构建诊断 fixture 失败: %v\n%s | no (sing-box binary / eBPF) |
| `TestProbeEBPFErrorsAndCancellation` | `src/netproxyd/internal/host/ebpf_test.go:156` | 范围错误契约变化: data=%#v err=%v | no (sing-box binary / eBPF) |
| `TestEffectiveConfigPreservesNativeFieldsAndOrdering` | `src/netproxyd/internal/host/effective_config_test.go:16` | unexpected assembled configuration: %s | yes (needs fake core) |
| `TestResolveBundledRules` | `src/netproxyd/internal/host/effective_config_test.go:59` | — | yes (needs fake core) |
| `TestLogOperationWritesStructuredSanitizedFailure` | `src/netproxyd/internal/host/eventlog_test.go:13` | 统一动作日志缺少 %q:\n%s | yes (needs fake core) |
| `TestGoogleFirewallDeletesOnlyExactGoogleOwnerRules` | `src/netproxyd/internal/host/google_firewall_test.go:18` | unexpected command: %s %v | yes (Android vendor fix) |
| `TestGoogleFirewallDealsWithFamiliesIndependently` | `src/netproxyd/internal/host/google_firewall_test.go:77` | count=%d, err=%v, input=%v | yes (Android vendor fix) |
| `TestGoogleFirewallBootGuards` | `src/netproxyd/internal/host/google_firewall_test.go:94` | vendor gate admitted an unexpected brand | yes (Android vendor fix) |
| `TestColorOSGoogleFirewallGuards` | `src/netproxyd/internal/host/google_firewall_test.go:127` | brand=%q rom=%q: got %t, want %t | yes (Android vendor fix) |
| `TestColorOSGooglePolicy` | `src/netproxyd/internal/host/google_firewall_test.go:159` | %+v: reason=%q | yes (Android vendor fix) |
| `TestColorOSCloneScope` | `src/netproxyd/internal/host/google_firewall_test.go:185` | 主用户分身未识别 | desktop/platform-specific |
| `TestColorOSGooglePolicyReload` | `src/netproxyd/internal/host/google_firewall_test.go:202` | unexpected query: %s %v | yes (Android vendor fix) |
| `TestDefaultDNSTargetCoreWithNativeRoutingRules` | `src/netproxyd/internal/host/inbound_core_check_test.go:55` | 默认 DNS 与本地规则不兼容: %s | no (sing-box binary / eBPF) |
| `TestTargetCoreStderrLogCapturesStartupReloadAndFailure` | `src/netproxyd/internal/host/inbound_core_check_test.go:135` | 真实核心启动或重载日志缺失: %s | no (sing-box binary / eBPF) |
| `TestLinuxDesktopTargetCoreCheck` | `src/netproxyd/internal/host/inbound_core_check_test.go:485` | — | no (sing-box binary / eBPF) |
| `TestUpgradeAddsOnlyMissingLinuxEBPF` | `src/netproxyd/internal/host/inbound_core_check_test.go:512` | 补充分区覆盖了原配置 | no (sing-box binary / eBPF) |
| `TestInboundTargetCoreCheck` | `src/netproxyd/internal/host/inbound_core_check_test.go:528` | 完整配置的真实目标核心 check 失败: %v | no (sing-box binary / eBPF) |
| `TestRootPolicyTargetCoreCheck` | `src/netproxyd/internal/host/inbound_core_check_test.go:613` | Root 策略真实核心 check 失败: %v | no (sing-box binary / eBPF) |
| `TestTUNWithoutRedirectAcceptsRoutingMarks` | `src/netproxyd/internal/host/inbound_core_check_test.go:703` | — | yes (needs fake core) |
| `TestInboundPrepareRoutingMarkConflicts` | `src/netproxyd/internal/host/inbound_core_check_test.go:805` | — | yes (needs fake core) |
| `TestInboundTargetCoreCheckRoutingMarkConflicts` | `src/netproxyd/internal/host/inbound_core_check_test.go:809` | — | no (sing-box binary / eBPF) |
| `TestCoreUpgradeResolveRules` | `src/netproxyd/internal/host/inbound_test.go:55` | 路由迁移结果异常：%v %s | yes (needs fake core) |
| `TestUpgradeProcessLookup` | `src/netproxyd/internal/host/inbound_test.go:87` | %s: %s %v | yes (needs fake core) |
| `TestSharedUpstreamUpgrade` | `src/netproxyd/internal/host/inbound_test.go:106` | 安装预检修改了当前入站配置 | yes (needs fake core) |
| `TestSharedUpstreamUpgradeRejectsInvalidKeys` | `src/netproxyd/internal/host/inbound_test.go:136` | 无效或冲突的共享配置不应被覆盖 | yes (needs fake core) |
| `TestAppUpdateRecoversInboundBeforeReadingLatestPolicy` | `src/netproxyd/internal/host/inbound_test.go:153` | 恢复完成后名单仍不可写 | yes (needs fake core) |
| `TestInboundConfigTargetsAndPartitionRevisions` | `src/netproxyd/internal/host/inbound_test.go:235` | 配置目标缺失或权限错误: %s | yes (needs fake core) |
| `TestAppPartitionAppliesOnlyEffectiveChangesAndRollsBackFailures` | `src/netproxyd/internal/host/inbound_test.go:305` | 有效应用策略没有自动 reload | yes (needs fake core) |
| `TestRootPartitionUsesIndependentRevisionAndTransaction` | `src/netproxyd/internal/host/inbound_test.go:347` | Root 有效变化未应用 | yes (needs fake core) |
| `TestRootPartitionDoesNotStartOrReloadInactivePolicy` | `src/netproxyd/internal/host/inbound_test.go:407` | — | yes (needs fake core) |
| `TestInboundUnselectedSaveDoesNotReload` | `src/netproxyd/internal/host/inbound_test.go:434` | 未选分区触发运行事务: %#v | yes (needs fake core) |
| `TestInboundBackendSwitchRunningAndStopped` | `src/netproxyd/internal/host/inbound_test.go:477` | 停旧实例前已经替换配置 | yes (needs fake core) |
| `TestInboundRecordedBackendMismatchCannotStopWithoutStart` | `src/netproxyd/internal/host/inbound_test.go:558` | journal 丢失旧实际后端 | yes (needs fake core) |
| `TestInboundCandidateCheckFailureDoesNotStopOrWrite` | `src/netproxyd/internal/host/inbound_test.go:606` | 候选核心 check 失败仍继续切换 | yes (needs fake core) |
| `TestInboundSwitchFailureRestoresDiskRuntimeAndInstance` | `src/netproxyd/internal/host/inbound_test.go:628` | 停止前改写配置 | yes (needs fake core) |
| `TestInboundForcedStopKeepsJournalAndNeverStarts` | `src/netproxyd/internal/host/inbound_test.go:735` | 强停之后仍切换或启动 | yes (needs fake core) |
| `TestInboundCandidateForcedCleanupKeepsRecoverySnapshots` | `src/netproxyd/internal/host/inbound_test.go:767` | 复合清理错误丢失 | yes (needs fake core) |
| `TestInboundRejectsStaticManagedConflictsBeforeSideEffects` | `src/netproxyd/internal/host/inbound_test.go:826` | 未返回结构化重复入站诊断 | yes (needs fake core) |
| `TestInboundConcurrentAppsPreserveBothNativeTemplates` | `src/netproxyd/internal/host/inbound_test.go:855` | 并发 app 写覆盖原生对象 | yes (needs fake core) |
| `TestInboundAppWaitsForPartitionWriterAndKeepsLatestBackend` | `src/netproxyd/internal/host/inbound_test.go:900` | app 绕过配置锁提前完成: %v | yes (needs fake core) |
| `TestStartFailureReason` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:20` | %s: got %q, want %q | yes (needs fake core) |
| `TestReadinessDiagnosticsKeepStatusNotResponseBody` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:47` | unusable endpoint reported ready | yes (needs fake core) |
| `TestInvalidReloadPreservesServiceEndpoint` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:97` | unexpected reload result: %v | yes (needs fake core) |
| `TestServiceEndpointSwitchRequiresReadyCore` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:120` | identity=%d, want %d: %v | yes (needs fake core) |
| `TestCoreLogEvidenceAndFailureState` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:155` | previous failure included: %v | yes (needs fake core) |
| `TestCheckOutputIsBounded` | `src/netproxyd/internal/host/lifecycle_diagnostics_test.go:206` | bounded capture len=%d, consumed=%d, err=%v | yes (needs fake core) |
| `TestBootCompletedWaitCommandWaitsForPropertyToLeaveZero` | `src/netproxyd/internal/host/lifecycle_test.go:17` | boot wait command args = %v, want %v | yes (needs fake core) |
| `TestInitializeHostResetsPreviousWindowsFailureWithoutCore` | `src/netproxyd/internal/host/lifecycle_test.go:25` | state=%+v, err=%v; want %s | desktop/platform-specific |
| `TestDesktopBootRespectsAutoStartAfterFailure` | `src/netproxyd/internal/host/lifecycle_test.go:63` | auto_start=%v: %v | desktop/platform-specific |
| `TestCoreLogCommandCapturesOutputAfterParentHandleCloses` | `src/netproxyd/internal/host/lifecycle_test.go:94` | 核心参数或继承句柄异常: %v | yes (needs fake core) |
| `TestExportLogsPreservesExistingDestinationOwnership` | `src/netproxyd/internal/host/logs_metadata_unix_test.go:12` | 无法读取导出前文件所有者 | yes (needs fake core) |
| `TestExportLogsReportsArchiveFinalizationFailure` | `src/netproxyd/internal/host/logs_test.go:36` | 压缩结束错误丢失: %v | yes (needs fake core) |
| `TestExportDiagnosticsFinalizesWithoutClosingOutput` | `src/netproxyd/internal/host/logs_test.go:54` | 诊断导出提前关闭了调用方输出 | yes (needs fake core) |
| `TestExportLogsOmitsMalformedJSONSecrets` | `src/netproxyd/internal/host/logs_test.go:99` | 诊断包未包含模块配置: %v | yes (needs fake core) |
| `TestFailedLogExportPreservesDestination` | `src/netproxyd/internal/host/logs_test.go:136` | 错误日志源未导致导出失败 | yes (needs fake core) |
| `TestExportLogsPreservesExistingDestinationPermissions` | `src/netproxyd/internal/host/logs_test.go:158` | 已有目标文件权限未保留: %o | yes (needs fake core) |
| `TestExportLogsRejectsSymbolicDestination` | `src/netproxyd/internal/host/logs_test.go:182` | 符号链接目标未被拒绝: %v | yes (needs fake core) |
| `TestExportLogsIncludesRuntimeConfigAndRedactsSecrets` | `src/netproxyd/internal/host/logs_test.go:204` | 诊断包权限应为 0600，实际为 %o | yes (needs fake core) |
| `TestRedactTextRedactsTopLevelJSONArray` | `src/netproxyd/internal/host/logs_test.go:397` | top-level JSON array leaked %q: %s | yes (needs fake core) |
| `TestReadLogRedactsURLsForAllLogKinds` | `src/netproxyd/internal/host/logs_test.go:412` | %s 日志泄露 %q: %s | yes (needs fake core) |
| `TestReadLogReturnsStructuredNativeEntriesOnly` | `src/netproxyd/internal/host/logs_test.go:445` | 结构化日志未忽略非契约行: %+v | yes (needs fake core) |
| `TestReadLogKeepsCoreOutsideNativeEntryContract` | `src/netproxyd/internal/host/logs_test.go:467` | 内核日志不应进入 Native 结构化契约: %+v | yes (needs fake core) |
| `TestRuntimeModeReconciliation` | `src/netproxyd/internal/host/mode_test.go:43` | 无效模式请求 | yes (needs fake core) |
| `TestApplyModeStoppedUpdatesOnlyDefaultMode` | `src/netproxyd/internal/host/mode_test.go:131` | 停止状态保存: %+v %v | yes (needs fake core) |
| `TestApplyModeUsesSharedConfigLock` | `src/netproxyd/internal/host/mode_test.go:172` | 等待配置锁未响应取消: %v | yes (needs fake core) |
| `TestApplyModeWaitsForLifecycleLockWithContext` | `src/netproxyd/internal/host/mode_test.go:187` | 等待生命周期锁未响应取消: %v | yes (needs fake core) |
| `TestNetworkPolicyRejectsMissingDirectMode` | `src/netproxyd/internal/host/mode_test.go:202` | 缺少 Direct 时未返回明确错误: %v | yes (needs fake core) |
| `TestModeSaveInvalidatesEditorRevision` | `src/netproxyd/internal/host/mode_test.go:219` | 模式写入未更新编辑器 revision: %+v %v | yes (needs fake core) |
| `TestModeTargetCoreRestoresCacheAndReconcilesDefault` | `src/netproxyd/internal/host/mode_test.go:241` | 真实核心 API 未就绪: %v | no (sing-box binary / eBPF) |
| `TestModeTargetCoreDefaultConfig` | `src/netproxyd/internal/host/mode_test.go:330` | 默认配置模式不完整: %+v %v | no (sing-box binary / eBPF) |
| `TestNativePolicyTargetCoreSelectionPersistsByGroup` | `src/netproxyd/internal/host/native_policy_core_test.go:25` | isolated core did not become ready: %s | no (sing-box binary / eBPF) |
| `TestNetworkPolicyIndependentLists` | `src/netproxyd/internal/host/network_test.go:26` | %+v -> %+v | yes (needs fake core) |
| `TestConfiguredNetworkUnknownAndFrozenRecovery` | `src/netproxyd/internal/host/network_test.go:70` | 未知类型被当作非 Wi-Fi | yes (needs fake core) |
| `TestConfiguredNetworkDisabledSkipsReader` | `src/netproxyd/internal/host/network_test.go:89` | 关闭策略时仍读取网络 | yes (needs fake core) |
| `TestNetworkTargetCoreDNSCheck` | `src/netproxyd/internal/host/network_test.go:103` | 运行时 DNS 不符: %+v %+v %v | no (sing-box binary / eBPF) |
| `TestNetworkDNSReloadOnlyForParameterChanges` | `src/netproxyd/internal/host/network_test.go:154` | 无效模式请求 | yes (needs fake core) |
| `TestEvaluateNetworkPreservesDefaultAndPersistsPolicyState` | `src/netproxyd/internal/host/network_test.go:271` | 黑名单网络评估错误: %+v | yes (needs fake core) |
| `TestEvaluateNetworkClearsDisabledOverride` | `src/netproxyd/internal/host/network_test.go:320` | 关闭自动切换时不应误报运行时变更: %+v | yes (needs fake core) |
| `TestNodeImportContentAppendsSupportedFormats` | `src/netproxyd/internal/host/node_content_test.go:19` | 内容导入结果错误 | yes (needs fake core) |
| `TestNodeImportContentAppliesAllowInsecure` | `src/netproxyd/internal/host/node_content_test.go:50` | 没有导入 TLS 节点 | yes (needs fake core) |
| `TestNodeContentDoesNotReadSystemPaths` | `src/netproxyd/internal/host/node_content_test.go:70` | 系统路径被读取或缺失结构化诊断 | yes (needs fake core) |
| `TestNodeImportContentWaitsForLifecycleLock` | `src/netproxyd/internal/host/node_content_test.go:122` | 内容导入绕过生命周期锁或丢失取消 | yes (needs fake core) |
| `TestWorkerOptionsIncludesHostConfig` | `src/netproxyd/internal/host/node_content_test.go:140` | 后台宿主未取得模块配置路径 | yes (needs fake core) |
| `TestOfflineSelectionWriteFailureKeepsPriorCache` | `src/netproxyd/internal/host/policy_cache_test.go:11` | 预期替换失败 | yes (needs fake core) |
| `TestValidateRemovedRouteGroups` | `src/netproxyd/internal/host/route_groups_test.go:8` | expected a reference error, got %v | yes (needs fake core) |
| `TestServiceStartFailureReportsCheckError` | `src/netproxyd/internal/host/service_test.go:14` | 无效 sing-box 检查未返回明确错误: %v | yes (needs fake core) |
| `TestCheckServiceRejectsMissingBinary` | `src/netproxyd/internal/host/service_test.go:50` | 缺少 sing-box 时配置检查应失败 | yes (needs fake core) |
| `TestUnexpectedExitRequiresReadyChild` | `src/netproxyd/internal/host/service_test.go:76` | 错误判断退出状态: %s | yes (needs fake core) |
| `TestLifecycleLockRejectsConcurrentOperation` | `src/netproxyd/internal/host/service_test.go:89` | 并发服务操作应被锁拒绝 | yes (needs fake core) |
| `TestLifecycleLockWaitHonorsContext` | `src/netproxyd/internal/host/service_test.go:110` | 等待服务锁未遵循 context: %v，期望 %v | yes (needs fake core) |
| `TestLifecycleLockRecoversReusedPIDMetadata` | `src/netproxyd/internal/host/service_test.go:142` | 复用 PID 的残留服务锁不应阻塞新操作: %v | yes (needs fake core) |
| `TestToggleServiceAction` | `src/netproxyd/internal/host/service_test.go:159` | 切换状态 %q 得到 %q，期望 %q | yes (needs fake core) |
| `TestWorkerOptionsKeepNetworkWatcherEnabled` | `src/netproxyd/internal/host/service_test.go:188` | Worker 必须配置网络策略评估回调 | yes (needs fake core) |
| `TestWriteServiceStateReportsAtomicReplaceFailure` | `src/netproxyd/internal/host/service_test.go:195` | state write to a directory unexpectedly succeeded | yes (needs fake core) |
| `TestFailedServiceStartPreservesStateWriteError` | `src/netproxyd/internal/host/service_test.go:206` | start cause was lost: %v | yes (needs fake core) |
| `TestStartStateWriteFailureStopsAndConvergesState` | `src/netproxyd/internal/host/service_test.go:223` | error %v was lost: %v | yes (needs fake core) |
| `TestStartServiceDoesNotReachReadyAfterStateWriteFailure` | `src/netproxyd/internal/host/service_test.go:286` | state write failure was not returned: %v | yes (needs fake core) |
| `TestStopServiceAttemptsFinalStateAfterStoppingWriteFailure` | `src/netproxyd/internal/host/service_test.go:335` | stopping write error was not returned: %v | yes (needs fake core) |
| `TestTailscaleLoginOnlyStagesRuntimeKey` | `src/netproxyd/internal/host/tailscale_test.go:11` | 运行配置未传递认证密钥 | yes (needs fake core) |
| `TestTailscaleKeyBoundToControlServer` | `src/netproxyd/internal/host/tailscale_test.go:48` | 未正确写入自建服务器临时密钥 | yes (needs fake core) |

### A.4 Service status / policy (`internal/service`) — 20 tests (yes: 19, desktop/platform-specific: 1)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestStatusBackendRequiresMatchingInstance` | `src/netproxyd/internal/service/backend_test.go:15` | configured backend = %q | yes (needs fake core) |
| `TestReadStatusWithoutService` | `src/netproxyd/internal/service/control_test.go:51` | 停止服务时应回退到配置模式: %#v | yes (needs fake core) |
| `TestReadStatusDoesNotWaitForCatalogLock` | `src/netproxyd/internal/service/control_test.go:87` | 读取状态不应等待 Catalog 锁: %v | yes (needs fake core) |
| `TestReadStatusUsesActualServiceAPIMode` | `src/netproxyd/internal/service/control_test.go:160` | Service API 实际模式未正确映射: %#v | yes (needs fake core) |
| `TestReadStatusFetchesIndependentServiceAPISnapshotsConcurrently` | `src/netproxyd/internal/service/control_test.go:184` | Service API 独立快照仍在串行读取: %s | yes (needs fake core) |
| `TestReadStatusServiceAPIFailureDoesNotUseConfiguredMode` | `src/netproxyd/internal/service/control_test.go:222` | Service API 不可用时错误回退到配置模式: %#v | yes (needs fake core) |
| `TestReadStatusEmptyModeAndRecovery` | `src/netproxyd/internal/service/control_test.go:244` | 空 Service API 模式未返回 unknown: %#v | yes (needs fake core) |
| `TestReadStatusOldSnapshotDoesNotClaimConfiguredMode` | `src/netproxyd/internal/service/control_test.go:279` | 旧服务快照错误声明了配置模式: %#v | yes (needs fake core) |
| `TestProcessMatchingDoesNotMatchControlCommand` | `src/netproxyd/internal/service/control_test.go:301` | 当前 netproxyd 进程不应被识别为 sing-box | yes (needs fake core) |
| `TestReadModeWithoutService` | `src/netproxyd/internal/service/control_test.go:319` | unexpected mode state: %#v, err=%v | yes (needs fake core) |
| `TestCloseAllConnectionsUnavailable` | `src/netproxyd/internal/service/control_test.go:331` | expected close-all to fail when Service API is unavailable | yes (needs fake core) |
| `TestDeviceMemoryTotal` | `src/netproxyd/internal/service/memory_test.go:9` | parseMemTotal(%q) = %d; want %d | yes (needs fake core) |
| `TestCoreMemoryPercent` | `src/netproxyd/internal/service/memory_test.go:25` | 百分比计算错误 | yes (needs fake core) |
| `TestResolveConfiguredPolicyGroupsUsesProvidedContent` | `src/netproxyd/internal/service/policy_test.go:18` | unexpected configured groups: %+v, %v | yes (needs fake core) |
| `TestInvalidRecordedStateIsNotReportedAsStopped` | `src/netproxyd/internal/service/policy_test.go:36` | missing state: %+v %v | yes (needs fake core) |
| `TestPolicyOfflineSelectionRequiresStoppedCore` | `src/netproxyd/internal/service/policy_test.go:55` | state=%s canSelect=%v err=%v | yes (needs fake core) |
| `TestPolicyOperationsDoNotReplayUnconfirmedWrites` | `src/netproxyd/internal/service/policy_test.go:69` | unexpected RPC %s | yes (needs fake core) |
| `TestWindowsTracksAndStopsOnlyOwnedCore` | `src/netproxyd/internal/service/process_windows_test.go:13` | 主动停止不应触发异常退出回调 | desktop/platform-specific |
| `TestReadGroupSummaryUsesNameAsRuntimeTag` | `src/netproxyd/internal/service/status_fastpath_test.go:34` | RuntimeTag 或摘要节点数错误: %#v | yes (needs fake core) |
| `TestReadNodesIgnoresUnrequestedProvider` | `src/netproxyd/internal/service/status_fastpath_test.go:52` | targeted catalog scan failed: %v | yes (needs fake core) |

### A.5 Worker: subscriptions schedule, network watcher (`internal/worker`) — 44 tests (yes: 31, partial: 9, desktop/platform-specific: 3, no: 1)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestPrepareProcessEnvironmentDiscardsInstallerDirectories` | `src/netproxyd/internal/worker/host_test.go:13` | 模块私有 TMPDIR 被覆盖 | yes (needs fake core) |
| `TestHostKeepsPIDUntilHTTPDrainCompletes` | `src/netproxyd/internal/worker/host_test.go:33` | HTTP 组件没有启动 | yes (needs fake core) |
| `TestBrokenModuleSuspendsTasksButKeepsHost` | `src/netproxyd/internal/worker/host_test.go:76` | 损坏配置关闭了后台 | yes (needs fake core) |
| `TestRepeatedNetworkErrorSuppressesDuplicatesAndReportsRecovery` | `src/netproxyd/internal/worker/network_test.go:15` | 重复网络错误未按首条和周期聚合: %d\n%s | yes (needs fake core) |
| `TestNetworkUnavailableIsReportedAsWaiting` | `src/netproxyd/internal/worker/network_test.go:33` | 网络未就绪不应记录为 ERROR: %s | partial (platform network source) |
| `TestNetworkSnapshotUsesOnlyActualInterface` | `src/netproxyd/internal/worker/network_test.go:49` | Wi-Fi 查询接口=%s，实际出口=%s | partial (platform network source) |
| `TestNetworkReadFailureAndCancellation` | `src/netproxyd/internal/worker/network_test.go:71` | 查询出口失败后仍读取 Wi-Fi: %v | partial (platform network source) |
| `TestNetworkStateFingerprintIncludesPolicyInputs` | `src/netproxyd/internal/worker/network_test.go:97` | %s did not change the network fingerprint | partial (platform network source) |
| `TestNetworkWatcherDebouncesStateChanges` | `src/netproxyd/internal/worker/network_test.go:113` | 初始评估 SSID=%q | partial (platform network source) |
| `TestNetworkWatcherDoesNotReadStateWithoutEvents` | `src/netproxyd/internal/worker/network_test.go:188` | 没有网络事件时不应重复读取网络状态，count=%d | partial (platform network source) |
| `TestNetworkWatcherQueuesLatestWithoutCancellingApply` | `src/netproxyd/internal/worker/network_test.go:216` | 新事件取消了已开始的应用 | partial (platform network source) |
| `TestNetworkWatcherSkipsEvaluationWhenStateReadFails` | `src/netproxyd/internal/worker/network_test.go:283` | 网络状态读取失败时不应执行策略评估 | partial (platform network source) |
| `TestNetworkManagerSSID` | `src/netproxyd/internal/worker/wifi_list_linux_test.go:11` | got %q want %q | desktop/platform-specific |
| `TestSavedWiFiWithoutSystemBus` | `src/netproxyd/internal/worker/wifi_list_linux_test.go:35` | 没有系统总线时仍应支持手动输入: %v %v | desktop/platform-specific |
| `TestSavedWiFiNames` | `src/netproxyd/internal/worker/wifi_list_test.go:9` | %q %v | desktop/platform-specific |
| `TestRetryScheduleDropsDisabledDeletedAndLocalGroups` | `src/netproxyd/internal/worker/worker_test.go:32` | 不再启用的订阅仍有重试: schedule=%+v retries=%+v err=%v | yes (needs fake core) |
| `TestRetryScheduleDoesNotBypassBackoff` | `src/netproxyd/internal/worker/worker_test.go:65` | 重新计算调度提前重试或重置退避: %+v %v | yes (needs fake core) |
| `TestUpdateGroupWhenServiceStoppedReportsPersistedNotRunning` | `src/netproxyd/internal/worker/worker_test.go:241` | 服务停止时订阅更新失败: %v | yes (needs fake core) |
| `TestUpdateGroupWhenServiceStoppedReturnsHostConfigEffectError` | `src/netproxyd/internal/worker/worker_test.go:273` | netproxy.json 写入失败时不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroupWhenServiceStoppedReturnsCatalogReadError` | `src/netproxyd/internal/worker/worker_test.go:304` | Catalog 读取失败时不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroupWhenServiceStoppedEffectFailureStoresMetadata` | `src/netproxyd/internal/worker/worker_test.go:335` | 本地副作用失败时不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroupWhenServiceStoppedReturnsCatalogReadErrorWithMetadata` | `src/netproxyd/internal/worker/worker_test.go:369` | Catalog 读取失败时不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroupWhenServiceRunningUsesProviderWatch` | `src/netproxyd/internal/worker/worker_test.go:403` | 运行服务热重载成功时订阅更新失败: %v | yes (needs fake core) |
| `TestUpdateGroupProviderWatchFailureDoesNotReload` | `src/netproxyd/internal/worker/worker_test.go:438` | Provider 监听未应用时不应返回成功 | yes (needs fake core) |
| `TestRuntimeProviderMatchesRequiresExactNodeSet` | `src/netproxyd/internal/worker/worker_test.go:476` | 完全一致的 Provider 节点未通过验证 | yes (needs fake core) |
| `TestUpdateGroupRuntimeSyncFailureReturnsStructuredErrorAndKeepsProvider` | `src/netproxyd/internal/worker/worker_test.go:489` | 运行时 reload 失败不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroupCancellationAfterCommitRecordsFailure` | `src/netproxyd/internal/worker/worker_test.go:550` | 取消后丢失已提交状态或错误分类: %+v %v | yes (needs fake core) |
| `TestUpdateGroupRuntimeVerificationFailureReturnsStructuredError` | `src/netproxyd/internal/worker/worker_test.go:588` | 运行时状态验证失败时不应返回普通成功 | yes (needs fake core) |
| `TestUpdateGroup304StoppedAndRunningStates` | `src/netproxyd/internal/worker/worker_test.go:636` | 停止服务 304 结果异常: %+v | yes (needs fake core) |
| `TestNextUpdateUsesNearestEnabledSubscription` | `src/netproxyd/internal/worker/worker_test.go:750` | nearest = %d, want %d | yes (needs fake core) |
| `TestRunExitsWhenNoAutomaticSubscription` | `src/netproxyd/internal/worker/worker_test.go:788` | PID file still exists: %v | yes (needs fake core) |
| `TestNetworkWatchFollowsPolicyWithoutStoppingOtherTasks` | `src/netproxyd/internal/worker/worker_test.go:820` | Worker 任务切换超时 | partial (platform network source) |
| `TestTelemetrySharesWorkerLifecycleWithoutSubscriptions` | `src/netproxyd/internal/worker/worker_test.go:903` | 无订阅时统计任务未启动 | no (telemetry dropped) |
| `TestRunUsesControllableClockForWakeCancelAndRestart` | `src/netproxyd/internal/worker/worker_test.go:946` | 取消 Worker 失败: %v | yes (needs fake core) |
| `TestRunWakeProcessesMultipleRoundsAndRestarts` | `src/netproxyd/internal/worker/worker_test.go:987` | 多轮 Worker 退出失败: %v | yes (needs fake core) |
| `TestConcurrentSubscriptionUpdateSerializesPerGroup` | `src/netproxyd/internal/worker/worker_test.go:1052` | 首个订阅更新未进入下载阶段 | yes (needs fake core) |
| `TestRunDueContinuesAfterOneSubscriptionFails` | `src/netproxyd/internal/worker/worker_test.go:1102` | 批量更新不应因单项失败而中断: %v | yes (needs fake core) |
| `TestWorkerRetryDelayClassifiesAndCapsFailures` | `src/netproxyd/internal/worker/worker_test.go:1158` | transient retry %d = %s, want %s | yes (needs fake core) |
| `TestWorkerRunBacksOffScheduleFailures` | `src/netproxyd/internal/worker/worker_test.go:1186` | Worker exited with error: %v | yes (needs fake core) |
| `TestWorkerRetrySuccessRestoresNormalSchedule` | `src/netproxyd/internal/worker/worker_test.go:1213` | Worker exited with error: %v | yes (needs fake core) |
| `TestWorkerPIDLockHandlesStaleReuseAndForeignRelease` | `src/netproxyd/internal/worker/worker_test.go:1280` | live process was not rejected | yes (needs fake core) |
| `TestDaemonInitOwnsPID` | `src/netproxyd/internal/worker/worker_test.go:1309` | missing daemon PID | yes (needs fake core) |
| `TestWorkerBackoffDoesNotDelayHealthySubscription` | `src/netproxyd/internal/worker/worker_test.go:1328` | no timer | yes (needs fake core) |
| `TestWorkerRetryStopsWhenAutoUpdateDisabled` | `src/netproxyd/internal/worker/worker_test.go:1370` | 关闭自动更新后仍发起退避重试请求 | yes (needs fake core) |

### A.6 Catalog store (`internal/catalog`) — 34 tests (yes: 34)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestScanAndBuildRuntime` | `src/netproxyd/internal/catalog/catalog_test.go:27` | unexpected groups: %#v | yes (data/file contract) |
| `TestOfflineInspectionLeavesCatalogTransactionsAlone` | `src/netproxyd/internal/catalog/catalog_test.go:70` | accepted pending transaction | yes (data/file contract) |
| `TestConcurrentCreationAllocatesNamesAcrossResourceTypes` | `src/netproxyd/internal/catalog/catalog_test.go:84` | name and Provider tag disagree: %+v | yes (data/file contract) |
| `TestScanSummaryUsesMetadataWithoutParsingProvider` | `src/netproxyd/internal/catalog/catalog_test.go:122` | 摘要扫描不应解析 Provider: %v | yes (data/file contract) |
| `TestRuntimeTagFollowsRenameAndEmptyGroupIsNotProjected` | `src/netproxyd/internal/catalog/catalog_test.go:147` | empty duplicate changed summary RuntimeTag: %#v | yes (data/file contract) |
| `TestBuildRuntimeCheckedValidatesEmptyGroupsBeforeProjection` | `src/netproxyd/internal/catalog/catalog_test.go:208` | validation must not hold the Catalog lock: %v | yes (data/file contract) |
| `TestTargetedScanDoesNotParseOtherProviders` | `src/netproxyd/internal/catalog/catalog_test.go:301` | unexpected targeted scan: %#v | yes (data/file contract) |
| `TestSchedule` | `src/netproxyd/internal/catalog/catalog_test.go:323` | unexpected schedule: %#v | yes (data/file contract) |
| `TestDurationAndSchedule` | `src/netproxyd/internal/catalog/duration_test.go:8` | DurationToSeconds(%q) = %d, %v | yes (data/file contract) |
| `TestCatalogNodeMutationsCommitPair` | `src/netproxyd/internal/catalog/mutate_test.go:15` | import group: %v | yes (data/file contract) |
| `TestNodeMutationProviderBoundaries` | `src/netproxyd/internal/catalog/mutate_test.go:83` | invalid replacement was accepted | yes (data/file contract) |
| `TestCatalogNodeMutationRejectsMissingTag` | `src/netproxyd/internal/catalog/mutate_test.go:104` | import group: %v | yes (data/file contract) |
| `TestCatalogAppendFileKeepsExistingNodesAndNormalizesTags` | `src/netproxyd/internal/catalog/mutate_test.go:120` | initialize default group: %v | yes (data/file contract) |
| `TestCatalogNodeMutationsSerializePerGroup` | `src/netproxyd/internal/catalog/mutate_test.go:166` | import group: %v | yes (data/file contract) |
| `TestConcurrentNodeEditsWithSubscriptionUpdate` | `src/netproxyd/internal/catalog/mutate_test.go:215` | import group: %v | yes (data/file contract) |
| `TestCatalogGroupInitialization` | `src/netproxyd/internal/catalog/mutate_test.go:308` | initialize group: %v | yes (data/file contract) |
| `TestCatalogReadersRespectCancellation` | `src/netproxyd/internal/catalog/process_lock_test.go:22` | 读取未响应超时: %v | yes (data/file contract) |
| `TestCatalogProcessHelper` | `src/netproxyd/internal/catalog/process_lock_test.go:45` | unknown Catalog helper operation %q | yes (data/file contract) |
| `TestCatalogMultiProcessMixedMutations` | `src/netproxyd/internal/catalog/process_lock_test.go:124` | mixed mutations lost or duplicated nodes: %+v | yes (data/file contract) |
| `TestCatalogMultiProcessSameGroupWrites` | `src/netproxyd/internal/catalog/process_lock_test.go:169` | same-group writes diverged: nodes=%d metadata=%+v | yes (data/file contract) |
| `TestCatalogRecoverWaitsForActiveTransaction` | `src/netproxyd/internal/catalog/process_lock_test.go:199` | Recover ran while another process held the Catalog lock: %v | yes (data/file contract) |
| `TestCatalogRecoverAfterEachRenameInterruption` | `src/netproxyd/internal/catalog/process_lock_test.go:246` | crash helper unexpectedly succeeded | yes (data/file contract) |
| `TestCatalogStaleOwnerAndPIDReuseDoNotBypassFileLock` | `src/netproxyd/internal/catalog/process_lock_test.go:280` | stale owner metadata blocked a live lock: %v | yes (data/file contract) |
| `TestCatalogGroupQueries` | `src/netproxyd/internal/catalog/queries_test.go:11` | import group: %v | yes (data/file contract) |
| `TestNewGroupID` | `src/netproxyd/internal/catalog/queries_test.go:33` | subscription id: %q, %v | yes (data/file contract) |
| `TestReservedGroupIDsAreRejectedByDirectOperations` | `src/netproxyd/internal/catalog/queries_test.go:48` | 保留分组 ID 不应初始化成功 | yes (data/file contract) |
| `TestRecoverRollsBackIncompletePair` | `src/netproxyd/internal/catalog/transaction_test.go:12` | recover: %v | yes (data/file contract) |
| `TestCompletedTransactionCleanupKeepsJournalUntilBackupsGone` | `src/netproxyd/internal/catalog/transaction_test.go:66` | 故障注入未阻止清理 | yes (data/file contract) |
| `TestCommitPairCleanupFailureStillReportsCommitted` | `src/netproxyd/internal/catalog/transaction_test.go:113` | 已提交数据被报为失败: %v | yes (data/file contract) |
| `TestRecoverRemovesCommittedPairJournal` | `src/netproxyd/internal/catalog/transaction_test.go:169` | recover committed journal: %v | yes (data/file contract) |
| `TestRecoveryAfterRollbackCleanupWasInterrupted` | `src/netproxyd/internal/catalog/transaction_test.go:186` | 已恢复 Provider 被删除: %q %v | yes (data/file contract) |
| `TestRecoverRemovesIncompleteJournal` | `src/netproxyd/internal/catalog/transaction_test.go:217` | recover incomplete journal: %v | yes (data/file contract) |
| `TestRecoveryCanRetryAfterPartialRestore` | `src/netproxyd/internal/catalog/transaction_test.go:234` | 恢复失败未返回错误 | yes (data/file contract) |
| `TestRecoverPreservesBackupsWithUnreadableJournal` | `src/netproxyd/internal/catalog/transaction_test.go:287` | 日志不可读未返回错误 | yes (data/file contract) |

### A.7 Subscriptions (`internal/subscription`) — 27 tests (yes: 27)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestSubscriptionSnapshotGuards` | `src/netproxyd/internal/subscription/edit_test.go:18` | unexpected conflict check for %+v | yes (data/file contract) |
| `TestSettingsValidationRejectsInvalidPolicies` | `src/netproxyd/internal/subscription/edit_test.go:37` | 校验结果不一致: %+v %v | yes (data/file contract) |
| `TestInvalidSavedProxyPolicyNeverFallsBackToDirect` | `src/netproxyd/internal/subscription/edit_test.go:62` | 非法代理模式进入了下载流程 | yes (data/file contract) |
| `TestEditUpdatesSchedulingWithoutDownloading` | `src/netproxyd/internal/subscription/edit_test.go:80` | save metadata: %v | yes (data/file contract) |
| `TestEditFilterChangeInvalidatesConditionalValidators` | `src/netproxyd/internal/subscription/edit_test.go:111` | filter edit failed: %v | yes (data/file contract) |
| `TestEditRestoresMetadataBeforeUpdateCommit` | `src/netproxyd/internal/subscription/edit_test.go:168` | pre-commit failure was reported as success | yes (data/file contract) |
| `TestEditDoesNotOverwriteConcurrentMetadataWriteDuringRestore` | `src/netproxyd/internal/subscription/edit_test.go:201` | pre-commit failure was reported as success | yes (data/file contract) |
| `TestUpdateAndNotModified` | `src/netproxyd/internal/subscription/update_test.go:23` | 首次更新失败: %v | yes (data/file contract) |
| `TestUpdateDoesNotHoldCatalogRootDuringDownload` | `src/netproxyd/internal/subscription/update_test.go:105` | 慢订阅未进入下载阶段 | yes (data/file contract) |
| `TestUpdateRejectsMetadataChangeBeforeCommit` | `src/netproxyd/internal/subscription/update_test.go:170` | 冲突测试未进入下载阶段 | yes (data/file contract) |
| `TestUpdateRejectsEmptyProviderWithoutReplacingPrevious` | `src/netproxyd/internal/subscription/update_test.go:244` | 空 Provider 应该更新失败 | yes (data/file contract) |
| `TestUpdateFallsBackToDirectWhenConfiguredProxyFails` | `src/netproxyd/internal/subscription/update_test.go:279` | 代理失败后直连回退应成功: %v | yes (data/file contract) |
| `TestUpdateRejectsRedirectWithStructuredError` | `src/netproxyd/internal/subscription/update_test.go:321` | HTTPS 降级重定向应失败 | yes (data/file contract) |
| `TestCancelledUpdateKeepsPreviousProvider` | `src/netproxyd/internal/subscription/update_test.go:372` | 已取消更新应返回错误 | yes (data/file contract) |
| `TestRequestCancelOnlyMarksActiveUpdate` | `src/netproxyd/internal/subscription/update_test.go:407` | 空闲订阅不应被报告为可取消 | yes (data/file contract) |
| `TestCancelMarkerInterruptsInFlightUpdate` | `src/netproxyd/internal/subscription/update_test.go:472` | 订阅请求未进入等待状态 | yes (data/file contract) |
| `TestUpdateRejectsUnreadableProgressStateDirectory` | `src/netproxyd/internal/subscription/update_test.go:546` | unwritable subscription state directory was reported as success | yes (data/file contract) |
| `TestUpdateRecoversStaleSubscriptionStateBeforeStarting` | `src/netproxyd/internal/subscription/update_test.go:589` | stale subscription state blocked recovery: %v | yes (data/file contract) |
| `TestUpdatePreservesPendingRuntimeErrorAcrossFailureAnd304` | `src/netproxyd/internal/subscription/update_test.go:661` | network failure unexpectedly succeeded | yes (data/file contract) |
| `TestAcquireLockRemovesStalePID` | `src/netproxyd/internal/subscription/update_test.go:754` | stale lock was not reclaimed: %v | yes (data/file contract) |
| `TestAcquireLockWithInvalidPIDFile` | `src/netproxyd/internal/subscription/update_test.go:774` | invalid PID lock was not reclaimed: %v | yes (data/file contract) |
| `TestAcquireLockRecoversReusedPIDAndRejectsConcurrentHolder` | `src/netproxyd/internal/subscription/update_test.go:802` | 复用 PID 的残留订阅锁不应阻塞新任务: %v | yes (data/file contract) |
| `TestUpdateFailurePreservesProviderValidators` | `src/netproxyd/internal/subscription/update_test.go:827` | expected conversion failure | yes (data/file contract) |
| `TestUpdateAcceptedContentClearsAbsentValidators` | `src/netproxyd/internal/subscription/update_test.go:881` | 新 Provider 沿用了过期验证器: %+v %v | yes (data/file contract) |
| `TestTransferCancellationInterruptsDownloadKeepsProvider` | `src/netproxyd/internal/subscription/update_transfer_test.go:41` | 订阅下载未开始 | yes (data/file contract) |
| `TestTransferAlreadyCancelledDoesNotStartDownload` | `src/netproxyd/internal/subscription/update_transfer_test.go:138` | 已停止的服务仍发起下载: err=%v requests=%d | yes (data/file contract) |
| `TestTransferCancellationAfterDownloadDoesNotCancelCommit` | `src/netproxyd/internal/subscription/update_transfer_test.go:155` | 订阅下载未开始 | yes (data/file contract) |

### A.8 Fetch (`internal/fetch`) — 21 tests (yes: 21)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestSubscriptionClosesRequestTransport` | `src/netproxyd/internal/fetch/fetch_test.go:17` | 请求结束后连接仍空闲驻留 | yes (data/file contract) |
| `TestSubscriptionMetadata` | `src/netproxyd/internal/fetch/fetch_test.go:48` | usage metadata was not parsed: %#v | yes (data/file contract) |
| `TestSubscriptionDefaultUserAgentAndEmptyExpire` | `src/netproxyd/internal/fetch/fetch_test.go:73` | 默认 UA 必须命中订阅服务白名单，实际发送: %q | yes (data/file contract) |
| `TestSubscriptionDecodesTitleAndFileName` | `src/netproxyd/internal/fetch/fetch_test.go:105` | profile title 未解码: %q | yes (data/file contract) |
| `TestSubscriptionFileNameRejectsPathTraversal` | `src/netproxyd/internal/fetch/fetch_test.go:148` | file name 必须去除路径与扩展名: %q | yes (data/file contract) |
| `TestSubscriptionErrorRedactsURL` | `src/netproxyd/internal/fetch/fetch_test.go:164` | expected request error | yes (data/file contract) |
| `TestSubscriptionNotModified` | `src/netproxyd/internal/fetch/fetch_test.go:178` | conditional ETag was not sent | yes (data/file contract) |
| `TestSubscriptionSameOriginHTTPSRedirectPreservesHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:206` | same-origin HTTPS redirect did not preserve headers: hwid=%q token=%q | yes (data/file contract) |
| `TestSubscriptionSameOriginRelativeRedirectPreservesHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:235` | same-origin relative redirect did not preserve custom header: %q | yes (data/file contract) |
| `TestSubscriptionMultiLevelRedirectPreservesHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:261` | same-origin multi-level redirect changed headers: %#v | yes (data/file contract) |
| `TestSubscriptionCrossHostRedirectStripsAuthenticationHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:289` | cross-host redirect did not return the response | yes (data/file contract) |
| `TestSubscriptionPortChangeStripsCustomHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:324` | port-change redirect leaked custom header: %q | yes (data/file contract) |
| `TestSubscriptionRejectsHTTPSDowngradeEvenWhenInsecureIsAllowed` | `src/netproxyd/internal/fetch/fetch_test.go:347` | HTTPS downgrade should be rejected | yes (data/file contract) |
| `TestSubscriptionUsesConfiguredProxy` | `src/netproxyd/internal/fetch/fetch_test.go:376` | configured proxy request was not preserved: url=%q token=%q | yes (data/file contract) |
| `TestSubscriptionHonorsContextCancellation` | `src/netproxyd/internal/fetch/fetch_test.go:397` | 请求未进入服务端 | yes (data/file contract) |
| `TestSubscriptionTimeout` | `src/netproxyd/internal/fetch/fetch_test.go:427` | 请求超时应返回错误 | yes (data/file contract) |
| `TestSubscriptionTLSRequiresExplicitInsecureOption` | `src/netproxyd/internal/fetch/fetch_test.go:440` | 未启用 insecure 时不应接受自签名证书 | yes (data/file contract) |
| `TestSubscriptionRedirectNeverRestoresSensitiveHeaders` | `src/netproxyd/internal/fetch/fetch_test.go:460` | 跨域首跳泄露 Header: %+v | yes (data/file contract) |
| `TestSubscriptionRejectsRedirectLoop` | `src/netproxyd/internal/fetch/fetch_test.go:490` | 重定向循环未按安全策略终止: requests=%d err=%v | yes (data/file contract) |
| `TestLookupIPAddressesFallsBackAfterSystemResolverFailure` | `src/netproxyd/internal/fetch/resolver_test.go:21` | unexpected resolver calls: system=%d fallback=%d | yes (data/file contract) |
| `TestLookupIPAddressesStopsAfterFirstSuccess` | `src/netproxyd/internal/fetch/resolver_test.go:37` | fallback resolver should not run after system success: %d | yes (data/file contract) |

### A.9 Provider documents (`internal/provider`) — 10 tests (partial: 10)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestSaveAtomicRoundTripAndReplace` | `src/netproxyd/internal/provider/document_test.go:19` | unexpected round trip: %#v | partial (sing-box option schema) |
| `TestInspectDoesNotExposeCredentials` | `src/netproxyd/internal/provider/document_test.go:45` | unexpected summary: %#v | partial (sing-box option schema) |
| `TestInspectFileMatchesTypedSummary` | `src/netproxyd/internal/provider/document_test.go:61` | stream summary mismatch:\n got: %#v\nwant: %#v | partial (sing-box option schema) |
| `TestInspectFileRejectsInvalidShapeAndDuplicateTags` | `src/netproxyd/internal/provider/document_test.go:98` | invalid provider summary was accepted | partial (sing-box option schema) |
| `TestFileContainsTagStopsAfterMatch` | `src/netproxyd/internal/provider/document_test.go:116` | early tag lookup failed: found=%v err=%v | partial (sing-box option schema) |
| `TestLoadAllowEmpty` | `src/netproxyd/internal/provider/document_test.go:128` | expected empty document: %#v | partial (sing-box option schema) |
| `TestLoadAllowEmptyRejectsDuplicateObjectNames` | `src/netproxyd/internal/provider/document_test.go:142` | 重复对象名称未被 JSON v2 拒绝 | partial (sing-box option schema) |
| `TestValidateRejectsControlCharactersInTag` | `src/netproxyd/internal/provider/document_test.go:152` | expected tag validation failure | partial (sing-box option schema) |
| `TestRemoveLastNodeWritesEmptyProvider` | `src/netproxyd/internal/provider/document_test.go:165` | node was not removed | partial (sing-box option schema) |
| `TestEmptyProviderWritesOutboundArray` | `src/netproxyd/internal/provider/document_test.go:189` | 空 Provider 必须输出数组而不是 null: %s | partial (sing-box option schema) |

### A.10 Convert (`internal/convert`) — 6 tests (partial: 6)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestSOCKSLink` | `src/netproxyd/internal/convert/convert_test.go:13` | expected one outbound, got %d | partial (sing-box option schema) |
| `TestDuplicateTagsReceiveStableSuffix` | `src/netproxyd/internal/convert/convert_test.go:31` | unexpected tags: %q, %q | partial (sing-box option schema) |
| `TestRawSubscriptionKeepsDiagnosticLineNumbers` | `src/netproxyd/internal/convert/convert_test.go:42` | unexpected nodes or line numbers: %+v | partial (sing-box option schema) |
| `TestInvalidPortReturnsDiagnostics` | `src/netproxyd/internal/convert/convert_test.go:51` | expected invalid port error | partial (sing-box option schema) |
| `TestVLESSRealityLink` | `src/netproxyd/internal/convert/convert_test.go:61` | unexpected outbound: %#v | partial (sing-box option schema) |
| `TestAllowInsecureIsExplicit` | `src/netproxyd/internal/convert/convert_test.go:77` | TLS verification must be enabled by default | partial (sing-box option schema) |

### A.11 Share links (`internal/sharelink`) — 4 tests (partial: 4)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestExportVLESSRealityRoundTrip` | `src/netproxyd/internal/sharelink/export_test.go:16` | unexpected link: %s | partial (sing-box option schema) |
| `TestExportSOCKSRoundTrip` | `src/netproxyd/internal/sharelink/export_test.go:49` | unexpected round trip: %#v | partial (sing-box option schema) |
| `TestExportShadowsocksRoundTrip` | `src/netproxyd/internal/sharelink/export_test.go:74` | unexpected round trip: %#v | partial (sing-box option schema) |
| `TestExportRejectsUnknownTag` | `src/netproxyd/internal/sharelink/export_test.go:99` | expected missing tag error | partial (sing-box option schema) |

### A.12 Inbound config (`internal/inbound`) — 53 tests (partial: 46, no: 4, desktop/platform-specific: 3)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestExclusivePackageUIDsSkipsSharedAndSystemUIDs` | `src/netproxyd/internal/inbound/applications_test.go:16` | unexpected UIDs: %v | partial (sing-box inbound schema) |
| `TestExclusivePackageUIDsCompanion` | `src/netproxyd/internal/inbound/applications_test.go:29` | user=%d packages=%v got %v, want %v | partial (sing-box inbound schema) |
| `TestPackageQueryPreservesCancellation` | `src/netproxyd/internal/inbound/applications_test.go:50` | 取消变为其他错误: %v | partial (sing-box inbound schema) |
| `TestPackageQueryStopsRunningCommand` | `src/netproxyd/internal/inbound/applications_test.go:58` | 查询未开始: %v | partial (sing-box inbound schema) |
| `TestCommandContextQueriesEachUserOnceAndReportsMissing` | `src/netproxyd/internal/inbound/applications_test.go:107` | 多用户或共享 UID 投影错误: %v %v | partial (sing-box inbound schema) |
| `TestParsePackageUIDsAcceptsPackageRowsAndIgnoresOtherOutput` | `src/netproxyd/internal/inbound/applications_test.go:146` | parsed package UIDs = %#v, want %#v | partial (sing-box inbound schema) |
| `TestParsePackageUIDsRejectsMalformedPackageRows` | `src/netproxyd/internal/inbound/applications_test.go:164` | malformed package output %q returned unexpected error: %v | partial (sing-box inbound schema) |
| `TestResolvePackageUIDsPreservesMissingOrderAndCachesUsers` | `src/netproxyd/internal/inbound/applications_test.go:179` | resolved UID order = %#v | partial (sing-box inbound schema) |
| `TestResolvePackageUIDsPropagatesPackageListFailure` | `src/netproxyd/internal/inbound/applications_test.go:210` | package list error was not propagated: %v | partial (sing-box inbound schema) |
| `TestParsePackageUIDCommandResultTreatsStderrAsFailure` | `src/netproxyd/internal/inbound/applications_test.go:220` | unexpected package list error: %v | partial (sing-box inbound schema) |
| `TestLoadAndV2RoundTrip` | `src/netproxyd/internal/inbound/config_test.go:44` | 配置往返改变了模板 | partial (sing-box inbound schema) |
| `TestStrictOuterJSON` | `src/netproxyd/internal/inbound/config_test.go:70` | 第 %d 个非法配置被接受: %s | partial (sing-box inbound schema) |
| `TestSelectedSectionIsolation` | `src/netproxyd/internal/inbound/config_test.go:115` | 未校验指定的未选分区 | partial (sing-box inbound schema) |
| `TestUnselectedSectionRequiresIdentity` | `src/netproxyd/internal/inbound/config_test.go:154` | 未选分区身份错误未拒绝: %s | partial (sing-box inbound schema) |
| `TestNativeStrictFieldsAndIdentity` | `src/netproxyd/internal/inbound/config_test.go:184` | 接受非法原生对象: %s | partial (sing-box inbound schema) |
| `TestNativeNetworkListAndListableRoundTrip` | `src/netproxyd/internal/inbound/config_test.go:228` | NetworkList 不是原生网络数组: %s | partial (sing-box inbound schema) |
| `TestTUNNativeFieldsRoundTrip` | `src/netproxyd/internal/inbound/config_test.go:274` | TUN 原生选项丢失: %s %s | partial (sing-box inbound schema) |
| `TestNativeDurationScalarAndArrayRoundTrips` | `src/netproxyd/internal/inbound/config_test.go:304` | 自定义时长往返不稳定 | partial (sing-box inbound schema) |
| `TestTUNRequiredConstraintsAndNoAliases` | `src/netproxyd/internal/inbound/config_test.go:352` | 接受非法 TUN 字段: %s | partial (sing-box inbound schema) |
| `TestNativeRuntimeDoesNotInjectOmittedDefaults` | `src/netproxyd/internal/inbound/config_test.go:373` | 凭空输出原生默认字段 | partial (sing-box inbound schema) |
| `TestEBPFEnablementAndDisabledPathProjection` | `src/netproxyd/internal/inbound/config_test.go:392` | 禁用路径泄露字段: %s | no (sing-box binary / eBPF) |
| `TestEBPFDataPlanesMatchRuntimeAndPreflight` | `src/netproxyd/internal/inbound/config_test.go:460` | 运行时与预检不一致: runtime=%+v probe=%+v | no (sing-box binary / eBPF) |
| `TestWindowsManagedTUN` | `src/netproxyd/internal/inbound/desktop_test.go:15` | unexpected Windows runtime: %s | desktop/platform-specific |
| `TestLinuxManagedTUN` | `src/netproxyd/internal/inbound/desktop_test.go:41` | Linux 可不启用 auto_redirect: %v | desktop/platform-specific |
| `TestWindowsRejectsUnsupportedInbound` | `src/netproxyd/internal/inbound/desktop_test.go:61` | accepted unsupported inbound: %s | desktop/platform-specific |
| `TestResolveProbeOptionsUsesConfiguredScope` | `src/netproxyd/internal/inbound/diagnostic_test.go:15` | expected all mode, got %q | partial (sing-box inbound schema) |
| `TestProbeNativeDefaultsAndInvalidScopes` | `src/netproxyd/internal/inbound/diagnostic_test.go:34` | 接受非法诊断范围: %s | partial (sing-box inbound schema) |
| `TestRunProbeUsesNativeOptionsAndPropagatesCancellation` | `src/netproxyd/internal/inbound/diagnostic_test.go:55` | 接受空核心路径 | partial (sing-box inbound schema) |
| `TestResolveProbeOptionsSupportsExplicitScopes` | `src/netproxyd/internal/inbound/diagnostic_test.go:90` | unexpected local options: %#v | partial (sing-box inbound schema) |
| `TestProbeUsesConfiguredCgroupAndFakeIPICMP` | `src/netproxyd/internal/inbound/diagnostic_test.go:113` | — | partial (sing-box inbound schema) |
| `TestFormatProbeOutputReturnsCapabilityReport` | `src/netproxyd/internal/inbound/diagnostic_test.go:130` | 预检状态和原因未完整解析: %#v | partial (sing-box inbound schema) |
| `TestFormatProbeOutputDistinguishesPreflightResults` | `src/netproxyd/internal/inbound/diagnostic_test.go:185` | 诊断结论错误: %s | partial (sing-box inbound schema) |
| `TestParseProbeReportRejectsInvalidReports` | `src/netproxyd/internal/inbound/diagnostic_test.go:216` | invalid report was accepted: %q | partial (sing-box inbound schema) |
| `TestUIDRangesNormalizeWithoutExpansion` | `src/netproxyd/internal/inbound/filters_test.go:8` | %v %v %v | partial (sing-box inbound schema) |
| `TestPackageRefStrictAndCanonical` | `src/netproxyd/internal/inbound/filters_test.go:36` | 接受非法引用: %q | partial (sing-box inbound schema) |
| `TestAnonymousNativeFixtures` | `src/netproxyd/internal/inbound/fixtures_test.go:13` | fixture 不应查询设备 | partial (sing-box inbound schema) |
| `TestDefaultEBPFFixtureMatchesPreviousAnonymousSemantics` | `src/netproxyd/internal/inbound/fixtures_test.go:76` | 空黑名单不应查询 UID | no (sing-box binary / eBPF) |
| `TestTailnetCapture` | `src/netproxyd/internal/inbound/runtime_test.go:41` | — | partial (sing-box inbound schema) |
| `TestDNSBypassDoesNotChangeSavedPreferences` | `src/netproxyd/internal/inbound/runtime_test.go:71` | — | partial (sing-box inbound schema) |
| `TestBuildAppPolicyBothBackends` | `src/netproxyd/internal/inbound/runtime_test.go:119` | 引用未按用户保留并去重: %#v | partial (sing-box inbound schema) |
| `TestWhitelistMissingAndEmptyBypassAllLocalUIDs` | `src/netproxyd/internal/inbound/runtime_test.go:162` | 空白名单投影写回持久模板 | partial (sing-box inbound schema) |
| `TestAppPolicyPreservesNativeUIDFilters` | `src/netproxyd/internal/inbound/runtime_test.go:183` | 空应用名单仍查询 UID | partial (sing-box inbound schema) |
| `TestNativeUIDPolicyExcludesRootAndEmptyWhitelist` | `src/netproxyd/internal/inbound/runtime_test.go:235` | 内核未优先排除 UID 0: %v | partial (sing-box inbound schema) |
| `TestRootPolicyOverridesOnlyRootOnBothBackends` | `src/netproxyd/internal/inbound/runtime_test.go:250` | Root 策略改变其他 UID: %v %v %v %v | partial (sing-box inbound schema) |
| `TestRootPolicyEffectiveChangesAndSharedOnly` | `src/netproxyd/internal/inbound/runtime_test.go:311` | 不限 UID 时接管 Root 不应改变有效策略 | partial (sing-box inbound schema) |
| `TestRootPolicyRespectsNativeAndroidUserScope` | `src/netproxyd/internal/inbound/runtime_test.go:348` | 原生用户范围排除 Root 时仍接受接管 | partial (sing-box inbound schema) |
| `TestEmptyWhitelistPreservesEBPFDNSAndSharedPath` | `src/netproxyd/internal/inbound/runtime_test.go:366` | 空白名单改变 DNS 或共享接管: %+v | no (sing-box binary / eBPF) |
| `TestSharedOnlyAndDisabledAppNeverResolve` | `src/netproxyd/internal/inbound/runtime_test.go:390` | 禁用 app 仍查询 UID | partial (sing-box inbound schema) |
| `TestAppFilterConflicts` | `src/netproxyd/internal/inbound/runtime_test.go:414` | Parse 接受策略冲突: %s | partial (sing-box inbound schema) |
| `TestBuildPropagatesResolverErrorsAndCancellation` | `src/netproxyd/internal/inbound/runtime_test.go:446` | 缺少解析器仍成功 | partial (sing-box inbound schema) |
| `TestEffectiveContentIgnoresInactiveDifferences` | `src/netproxyd/internal/inbound/runtime_test.go:468` | 无效差异改变有效内容: %s %s %v | partial (sing-box inbound schema) |
| `TestEffectiveContentCanonicalAndRealChanges` | `src/netproxyd/internal/inbound/runtime_test.go:496` | 等效名单比较不同: %s %s %v | partial (sing-box inbound schema) |
| `TestWriteAtomicPreservesPreviousOnFailure` | `src/netproxyd/internal/inbound/runtime_test.go:531` | 非法候选写入成功 | partial (sing-box inbound schema) |

### A.13 Module/host config & modes (`internal/config`) — 10 tests (yes: 10)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestModuleJSONDefaultsAndStrictValidation` | `src/netproxyd/internal/config/config_test.go:18` | 默认值不一致: %+v %v | yes (data/file contract) |
| `TestAPIDefaultsAndValidation` | `src/netproxyd/internal/config/config_test.go:50` | API 默认配置错误: %+v | yes (data/file contract) |
| `TestModuleConfigAllowsExplicitEmptyAPISecret` | `src/netproxyd/internal/config/config_test.go:76` | 显式空密钥应关闭鉴权: %+v %v | yes (data/file contract) |
| `TestModuleConfigProtectsAPISecret` | `src/netproxyd/internal/config/config_test.go:83` | 权限过宽的模块配置被接受: %v | yes (data/file contract) |
| `TestLoadAPIAllowsRepairingOtherInvalidSettings` | `src/netproxyd/internal/config/config_test.go:102` | 完整模块配置应拒绝无效 Wi-Fi 设置 | yes (data/file contract) |
| `TestWiFiListsStrictAndLossless` | `src/netproxyd/internal/config/config_test.go:117` | Wi-Fi 名称未原样保留: %+v %v | yes (data/file contract) |
| `TestConfigLockHelper` | `src/netproxyd/internal/config/config_test.go:132` | — | yes (data/file contract) |
| `TestConfigLockRecoversAfterHolderExit` | `src/netproxyd/internal/config/config_test.go:149` | 等待配置锁持有进程超时 | yes (data/file contract) |
| `TestModesFollowNativeRulesAndDefault` | `src/netproxyd/internal/config/mode_test.go:8` | %s: %+v, %v | yes (data/file contract) |
| `TestModesRejectMalformedJSON` | `src/netproxyd/internal/config/mode_test.go:25` | 接受了非法配置: %s | yes (data/file contract) |

### A.14 Config schema (`internal/configschema`) — 2 tests (yes: 2)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestInitializeCopiesOnlyBundledMarker` | `src/netproxyd/internal/configschema/schema_test.go:11` | generated a missing bundled marker | yes (data/file contract) |
| `TestInvalidMarkerIsNeverReplaced` | `src/netproxyd/internal/configschema/schema_test.go:33` | accepted %q | yes (data/file contract) |

### A.15 Log files (`internal/logfile`) — 11 tests (yes: 11)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestModuleWiFiRedactionPreservesPolicyAndOtherLists` | `src/netproxyd/internal/logfile/logfile_test.go:15` | Wi-Fi 名单未脱敏: %s | yes (data/file contract) |
| `TestProcessLogAppendsAndClearPreservesLiveHandle` | `src/netproxyd/internal/logfile/logfile_test.go:35` | 核心日志权限未校正: %o | yes (data/file contract) |
| `TestProcessLogRotatesOnlyWhenOpened` | `src/netproxyd/internal/logfile/logfile_test.go:84` | 运行中日志被轮转或截断: %v | yes (data/file contract) |
| `TestAppendRotatesAndTailLinesReadsAcrossBackups` | `src/netproxyd/internal/logfile/logfile_test.go:131` | 日志未轮转: %v | yes (data/file contract) |
| `TestTailLinesBoundsReadAndDropsPartialLine` | `src/netproxyd/internal/logfile/logfile_test.go:158` | 有界尾读结果异常: %q | yes (data/file contract) |
| `TestAppendKeepsTwoBackups` | `src/netproxyd/internal/logfile/logfile_test.go:174` | 第二份轮转日志不存在: %v | yes (data/file contract) |
| `TestFormatEntryNormalizesFieldsAndMessage` | `src/netproxyd/internal/logfile/logfile_test.go:191` | 统一日志格式异常:\nwant %q\n got %q | yes (data/file contract) |
| `TestResolveLocalLocationHonorsTimezoneEnvironment` | `src/netproxyd/internal/logfile/logfile_test.go:207` | 本地日志时区未读取 TZ: offset=%d | yes (data/file contract) |
| `TestParseEntriesAcceptsOnlyCanonicalFormat` | `src/netproxyd/internal/logfile/logfile_test.go:216` | 解析日志数量异常: %d | yes (data/file contract) |
| `TestParseEntryAcceptsCanonicalEmptyMessage` | `src/netproxyd/internal/logfile/logfile_test.go:231` | 空消息的统一日志无法解析: %+v, %t | yes (data/file contract) |
| `TestFormatEntryRedactsAndBoundsMessageBeforeWrite` | `src/netproxyd/internal/logfile/logfile_test.go:239` | 统一日志在落盘前泄露 %q: %s | yes (data/file contract) |

### A.16 Paths (`internal/paths`) — 5 tests (yes: 5)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestWorkspaceIsolation` | `src/netproxyd/internal/paths/paths_test.go:9` | 配置事务路径错误 | yes (data/file contract) |
| `TestRejectLinkedWorkspace` | `src/netproxyd/internal/paths/paths_test.go:42` | 不应跟随工作区符号链接 | yes (data/file contract) |
| `TestLayout` | `src/netproxyd/internal/paths/paths_test.go:52` | %s 路径错误: got %q, want %q | yes (data/file contract) |
| `TestLayoutCleansRoot` | `src/netproxyd/internal/paths/paths_test.go:97` | 模块根目录未规范化: got %q, want %q | yes (data/file contract) |
| `TestLayoutIsolatesAllTransientState` | `src/netproxyd/internal/paths/paths_test.go:103` | 瞬态路径未隔离: got %q, want %q | yes (data/file contract) |

### A.17 Process locks (`internal/processlock`) — 3 tests (yes: 3)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestAcquireCancellationKeepsExistingLock` | `src/netproxyd/internal/processlock/lock_test.go:13` | 等待锁未响应超时: %v | yes (data/file contract) |
| `TestProcessLockHelper` | `src/netproxyd/internal/processlock/lock_test.go:46` | — | yes (data/file contract) |
| `TestTryAcquireRecoversAfterHolderExit` | `src/netproxyd/internal/processlock/lock_test.go:65` | 等待持锁子进程超时 | yes (data/file contract) |

### A.18 Activity/usage (`internal/activity`) — 3 tests (yes: 3)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestLocalCore` | `src/netproxyd/internal/activity/integration_test.go:22` | 未收到预期快照: %+v | yes (data/file contract) |
| `TestAccounting` | `src/netproxyd/internal/activity/monitor_test.go:11` | 首次使用应默认记录 | yes (data/file contract) |
| `TestPeriodsAndRetention` | `src/netproxyd/internal/activity/monitor_test.go:89` | — | yes (data/file contract) |

### A.19 Android helper (`internal/androidplatform`) — 2 tests (yes: 2)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestDecodeResponseDoesNotExposePlatformError` | `src/netproxyd/internal/androidplatform/client_test.go:10` | — | yes (helper DEX protocol) |
| `TestDecodeResponsePreservesPlatformContracts` | `src/netproxyd/internal/androidplatform/client_test.go:18` | want %s, got %v | yes (helper DEX protocol) |

### A.20 sing-box Service API client (`internal/serviceapi`) — 28 tests (no: 28)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestIsRetryable` | `src/netproxyd/internal/serviceapi/client_test.go:20` | IsRetryable(%v)=%v，预期 %v | no (sing-box gRPC-web wire) |
| `TestHTTPRetryableStatus` | `src/netproxyd/internal/serviceapi/client_test.go:47` | HTTP %d 重试分类或错误消息异常: %v | no (sing-box gRPC-web wire) |
| `TestReadyChecksServiceAPIVersion` | `src/netproxyd/internal/serviceapi/client_test.go:68` | unexpected startedAt: %d | no (sing-box gRPC-web wire) |
| `TestReadyRejectsMissingServiceAPIVersion` | `src/netproxyd/internal/serviceapi/client_test.go:99` | 未拒绝缺少版本号的 Service API: %v | no (sing-box gRPC-web wire) |
| `TestStartedAtOverGRPCWeb` | `src/netproxyd/internal/serviceapi/client_test.go:120` | unexpected startedAt: %d | no (sing-box gRPC-web wire) |
| `TestStartedAtWithoutGRPCStatusFrame` | `src/netproxyd/internal/serviceapi/client_test.go:156` | unexpected startedAt: %d | no (sing-box gRPC-web wire) |
| `TestStatusOverGRPCWeb` | `src/netproxyd/internal/serviceapi/client_test.go:182` | unexpected status: %#v | no (sing-box gRPC-web wire) |
| `TestCloseAllConnectionsOverGRPCWeb` | `src/netproxyd/internal/serviceapi/client_test.go:233` | — | no (sing-box gRPC-web wire) |
| `TestWireCodecMarshalSelectOutbound` | `src/netproxyd/internal/serviceapi/client_test.go:271` | unexpected protobuf payload: %x | no (sing-box gRPC-web wire) |
| `TestWireCodecUnmarshalGroups` | `src/netproxyd/internal/serviceapi/client_test.go:286` | unexpected groups: %#v | no (sing-box gRPC-web wire) |
| `TestOutboundsOverGRPCWeb` | `src/netproxyd/internal/serviceapi/client_test.go:314` | unexpected outbounds: %#v | no (sing-box gRPC-web wire) |
| `TestSubscribeClashModeUsesNativeFieldAndStreamsUpdates` | `src/netproxyd/internal/serviceapi/client_test.go:342` | 模式订阅请求不是原生 Empty | no (sing-box gRPC-web wire) |
| `TestSubscribeClashModeRejectsMalformedPayload` | `src/netproxyd/internal/serviceapi/client_test.go:379` | 错误 wire type 被作为有效模式发送 | no (sing-box gRPC-web wire) |
| `TestSubscribeClashModeCancellationAndConsumerError` | `src/netproxyd/internal/serviceapi/client_test.go:396` | 模式流未传播取消 | no (sing-box gRPC-web wire) |
| `TestConnectionStreamAndClose` | `src/netproxyd/internal/serviceapi/connections_test.go:11` | 连接标识未正确编码 | no (sing-box gRPC-web wire) |
| `TestServiceConfig` | `src/netproxyd/internal/serviceapi/runtime_test.go:10` | listen %s: %v | no (sing-box gRPC-web wire) |
| `TestTailscaleControlOrigin` | `src/netproxyd/internal/serviceapi/runtime_test.go:33` | 应接受当前控制服务器的同源登录链接 | no (sing-box gRPC-web wire) |
| `TestSubscriptionsOverContinuousGRPCWeb` | `src/netproxyd/internal/serviceapi/stream_test.go:73` | 状态快照不完整或残留上一帧字段: %#v | no (sing-box gRPC-web wire) |
| `TestSubscriptionsFrameTermination` | `src/netproxyd/internal/serviceapi/stream_test.go:179` | 消费次数=%d，预期 %d | no (sing-box gRPC-web wire) |
| `TestSubscriptionsBackpressureAndCancelDuringConsume` | `src/netproxyd/internal/serviceapi/stream_test.go:298` | 未同步进入 consumer | no (sing-box gRPC-web wire) |
| `TestSubscriptionsCancelBlockedRead` | `src/netproxyd/internal/serviceapi/stream_test.go:351` | 取消时消费了不完整帧 | no (sing-box gRPC-web wire) |
| `TestSubscriptionsConsumerError` | `src/netproxyd/internal/serviceapi/stream_test.go:411` | consumer 错误被吞掉或未停止读帧: calls=%d, err=%v | no (sing-box gRPC-web wire) |
| `TestSubscriptionsFragmentedReads` | `src/netproxyd/internal/serviceapi/stream_test.go:435` | 跨短读拆分的帧未完整消费: calls=%d, err=%v | no (sing-box gRPC-web wire) |
| `TestReadFrameRejectsWrappedEOFWithinFrame` | `src/netproxyd/internal/serviceapi/stream_test.go:450` | read: %w | no (sing-box gRPC-web wire) |
| `TestSubscriptionsHTTPError` | `src/netproxyd/internal/serviceapi/stream_test.go:463` | HTTP 错误不应调用 consumer | no (sing-box gRPC-web wire) |
| `TestSubscriptionsRejectNilConsumer` | `src/netproxyd/internal/serviceapi/stream_test.go:482` | nil consumer 不应发送请求 | no (sing-box gRPC-web wire) |
| `TestUnaryFrameTermination` | `src/netproxyd/internal/serviceapi/stream_test.go:495` | unary 接受了截断帧或错误 trailer: %#v, %v | no (sing-box gRPC-web wire) |
| `TestSnapshotsReturnBeforeStreamEnds` | `src/netproxyd/internal/serviceapi/stream_test.go:536` | 首帧状态丢失: %#v | no (sing-box gRPC-web wire) |

### A.21 Telemetry (`internal/telemetry`, dropped) — 23 tests (no: 23)

| Test | Location | First failure message (verbatim) | Portable |
|---|---|---|---|
| `TestDistribution` | `src/netproxyd/internal/telemetry/device_linux_test.go:7` | 发行版归类错误: %s %s | no (telemetry dropped) |
| `TestStartFailureStages` | `src/netproxyd/internal/telemetry/telemetry_test.go:37` | 启动阶段未保留: %+v | no (telemetry dropped) |
| `TestUploadClientUsesSharedDNSAndCancellation` | `src/netproxyd/internal/telemetry/telemetry_test.go:52` | 统计请求未复用共享 DNS 拨号，或修改了全局 Transport | no (telemetry dropped) |
| `TestActivityDayVersionWithoutDeviceLookup` | `src/netproxyd/internal/telemetry/telemetry_test.go:78` | 本地记录不能查询设备标识 | no (telemetry dropped) |
| `TestCompatibilityNormalization` | `src/netproxyd/internal/telemetry/telemetry_test.go:114` | KernelSU 未正确归类 | no (telemetry dropped) |
| `TestBoundedQueueTTLAndStartProperties` | `src/netproxyd/internal/telemetry/telemetry_test.go:150` | 队列未优先保留活跃事件 | no (telemetry dropped) |
| `TestCorruptStateAndBusyLockNeverOverwriteQueue` | `src/netproxyd/internal/telemetry/telemetry_test.go:183` | 损坏状态被静默重建 | no (telemetry dropped) |
| `TestStartDoesNotEvictActiveEventsWhenQueueFull` | `src/netproxyd/internal/telemetry/telemetry_test.go:210` | 满队列的活跃事件被启动结果挤出 | no (telemetry dropped) |
| `TestUploadSnapshotDoesNotOverwriteConcurrentCLI` | `src/netproxyd/internal/telemetry/telemetry_test.go:229` | PostHog API 请求格式错误 | no (telemetry dropped) |
| `TestDeviceIDValidationAndCancellation` | `src/netproxyd/internal/telemetry/telemetry_test.go:265` | 设备身份未使用独立 SHA-256 摘要 | no (telemetry dropped) |
| `TestDeviceIdentitySurvivesFreshInstallAndDifferentDevices` | `src/netproxyd/internal/telemetry/telemetry_test.go:292` | 原始 Android ID 进入网络请求 | no (telemetry dropped) |
| `TestUnavailableDeviceIdentityNeverUploadsRandomID` | `src/netproxyd/internal/telemetry/telemetry_test.go:361` | 设备查询失败未退避或上传了替代身份 | no (telemetry dropped) |
| `TestRetryAfterBackoffStableUUIDAndTTL` | `src/netproxyd/internal/telemetry/telemetry_test.go:384` | 未遵循 Retry-After: %v %v | no (telemetry dropped) |
| `TestUploadRejectsRedirectAndCancels` | `src/netproxyd/internal/telemetry/telemetry_test.go:418` | 接受重定向或向其他目标泄露 Token | no (telemetry dropped) |
| `TestCanceledUploadDoesNotCacheCompatibility` | `src/netproxyd/internal/telemetry/telemetry_test.go:444` | 未收到完整统计批次 | no (telemetry dropped) |
| `TestCompatibilityRetriesFailedFieldsAndCachesSuccessfulUnknown` | `src/netproxyd/internal/telemetry/telemetry_test.go:481` | 成功字段未缓存或失败字段被缓存: %+v | no (telemetry dropped) |
| `TestCompatibilityCancellationPreservesSuccessfulFields` | `src/netproxyd/internal/telemetry/telemetry_test.go:518` | 取消后成功字段丢失或失败查询不可重试: %+v | no (telemetry dropped) |
| `TestConcurrentActivityDeduplication` | `src/netproxyd/internal/telemetry/telemetry_test.go:527` | 并发 CLI 重复记录活跃 | no (telemetry dropped) |
| `TestProductionCredentialsAndHostIsolation` | `src/netproxyd/internal/telemetry/telemetry_test.go:545` | 有效项目接入参数被拒绝 | no (telemetry dropped) |
| `TestRunCancellationAndDailyRunningObservation` | `src/netproxyd/internal/telemetry/telemetry_test.go:563` | 运行中的核心未产生每日活跃 | no (telemetry dropped) |
| `TestDesktopIDs` | `src/netproxyd/internal/telemetry/telemetry_test.go:597` | 桌面标识未规范化或未隔离平台 | no (telemetry dropped) |
| `TestDeviceSnapshot` | `src/netproxyd/internal/telemetry/telemetry_test.go:612` | 未写入活跃 | no (telemetry dropped) |
| `TestCoreEvents` | `src/netproxyd/internal/telemetry/telemetry_test.go:664` | 接受了非枚举值 | no (telemetry dropped) |
