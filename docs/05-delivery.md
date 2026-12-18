# 5. Implementation plan, verification and governance

## 5.1 Engineering sequence (not a renumbering of Deckard)

| Work package | Deliverable and dependencies | Exit gate |
|---|---|---|
| MF-W0 discovery | Inventory real server/plugin/service versions; confirm APP/INF canonical source; acquire sanitized fixtures; build upstream Moonbase/Moonfin Core pinned commits; license and naming review; confirm MF-001 previous prototype | Repeat contract tests, known ABI, actual TV builds, no credentials in repo; ADR on fork vs independent implementation. |
| MF-W1 foundation | Domain ports, Jellyfin compat, versioned API, dashboard, capability registry, policy, config store, fixtures, error envelope | Auth/admin/child tests, plugin install/uninstall, bootstrap/rows on actual server, rollback. |
| MF-W2 TV core | Native setup, profile, home, library/details, player, session and fallback | Physical TV D-pad, direct play/transcode, reconnect and isolated accounts, matched baseline. |
| MF-W3 discovery/request | Seerr identity and migration, normalized catalog and offers, request workflow, idempotency, per-user role mapping | External item play distinction, approved/denied/partial and duplicate tests; no unsafe cross-user mapping. |
| MF-W4 experience | HSS/Reco+/SmartLists/Media Bar, Enhanced parity, theme, ratings, skip pilot, optional artwork; review APP-14 feature-by-feature | Individual adapter and integrated screen tests; scoped segment pilot then Shield skip; Web untouched. |
| MF-W5 services | Reporting/Streamystats, SuggestArr (proposals), Posterizarr, Tunarr, Homarr; optional read-only resource health | Independent provider-outage tests, live TV guide and channel policy; no unintended acquisition. |
| MF-W6 infrastructure coordination | Lease port, job queue, shadow evidence, host-controlled active admission only after INF gates | 30/60 s baselines, two streams, contention, preemption/unknown evidence, recovery; prior policy unchanged if gate fails. |
| MF-W7 AI | Ollama, embedding/index, hybrid search, grounded conversation, proposal/confirmation, opt-in per-user personalization | Authorization before/after rank, prompt-injection tests, model migration, offline fallback, no playback regression. |
| MF-W8 cross-client/release | Sync and version policy, compatibility, secure distributions, docs, performance/security audit | APP-26 suite, N/N-1 matrix, rollback drill, publication review; no unsupported parity claims. |

Feature flags default off for integrations not qualified. Each work package may ship independently only when claimed requirements pass and rollback is documented. Existing TV baseline and native Jellyfin use must not wait for AI or all provider integrations. The earlier recorded MF-001 contract prototype (bootstrap and rows, 11/11 tests reported) should be recovered and reconciled, not silently overwritten or represented as tested by this package.

## 5.2 Verification matrix and evidence requirements

Every test below is a proposed acceptance case; no execution against the actual deployment occurred while drafting. Traceability CSV includes every APP/INF ID, requirement IDs and test cases. CI unit/contract tests run without services using fixtures; integration and physical device results are required to graduate features. Negative tests use synthetic users/data and do not expose actual household records.

| Test ID | Procedure / pass criterion |
|---|---|
| T01 | Install supported plugin on disposable Jellyfin; authenticate nonadmin and admin; dashboard visible only to admin; plugin disabled/removed, standard clients still work; unsupported version safe diagnostic. |
| T02 | Verify bootstrap, rows, cursor tamper/expiry, unknown enum/kind and N/N-1 pairing; add/reorder known row kind via dashboard without APK rebuild; incompatible major falls back. |
| T03 | Standard playback regression: direct/remux/transcode, seek, resume, end/stop and next episode; compare matched 30 s/60 s fixture and 30-min soak, validate no leaked session/transcoder. |
| T04 | Auth/profile: adult and restricted user with disjoint libraries, blocked ratings/tags/unrated, search/rows/art/guide/AI/request/deep link attempts; cached data and delayed responses after switch inaccessible; adult PIN rate limit. |
| T05 | Seerr migration/reconciliation: map users/IDs, movie/selected season, quota, approve/deny, duplicate idempotency and timeout/retry, partial import and library-first Play, revoked policy before submit. |
| T06 | External offer/source freshness and regional filters: same title/year collision, wrong type, unavailable source, stale offers, no unauthorized play or misleading entitlement. |
| T07 | HSS/Reco+/SmartLists/Media Bar: verify row source, precedence, dedup, focus/reorder/pagination, native fallback, unavailable providers, optional user list editor if claimed. |
| T08 | Web isolation and parity: disable web injection/theme/tweaks; TV stays functional; native tokens/accessibility and selected Enhanced/tweak features pass; no duplicate actions. |
| T09 | Scoped segment qualification: single series whitelist and source-specific timestamps, no full scan on missing selector; native API valid per version; physical Shield manual skip, undo/reseek, invalid/overlap/no segment fallback; auto-skip opt-in. |
| T10 | Ratings and art: source scale/labels, no data misassociation, poster refresh, unavailable data, accessibility, no double overlay; restricted image requests denied. |
| T11 | History: watch progress remains canonical, dedup session events, scoped own stats, disabled stats fallback, opt-out and deletion. |
| T12 | SuggestArr: proposed only default, quotas/approval and actor permission, no duplicate or unintended auto acquisition; service unavailable. |
| T13 | Tunarr/Jellyfin Live TV: authorized channels/guide, time zone and schedule gaps, tune/reconnect, unsupported seek/record hidden; blocked channel/EPG/art denied. |
| T14 | Homarr/health: viewer sees minimal status, admin safe link and redacted health; stale exporter and forbidden admin route, no credentials/URLs leaked. |
| T15 | AI: model unavailable/cancel/timeout, exact known item IDs, hallucinated IDs discarded, authorized candidate search pre/post-rank, prompt injection cannot write, explicit confirmed proposal, model/dimension index migration. |
| T16 | Preference sync: global locks > device > user > defaults, concurrent revision conflict, cross-client update, unknown token/kind ignored, revoke and cleanup, accessibility. |
| T17 | Network: LAN, remote overlay, hotspot cold reboot and reconnect without opening VPN where platform supports; DNS/TLS/auth failure, recover with D-pad; document platform limits. |
| T18 | INF storage/compute: GPU/CPU/storage/NAS baseline, scratch readiness, background backup/unpack/scan and two concurrent streams, p95 startup and stalls; NAS loss/recovery; no privileged operations. |
| T19 | Resource admission: shadow allow/defer evidence, active playback, stale/unknown evidence defers heavy jobs, checkpoint/cancel/release, lease expiry, dual-stream preemption positive and negative, no disruption; enforcement off unless separately authorized. |
| T20 | Monitoring: bounded labels, correlation, stale health, alert paths, no PII/secrets/tokens; telemetry survives long test stop, safe read-only ordinary diagnostic output. |
| T21 | Release/restore: pre-copy, idle check, verified private backup, migration dry run, config rollback, app signed upgrade/rollback, compatible server DB restore and post-scan playback; abort preserves previous valid state. |
| T22 | Physical device UX: remote-only setup, focus graph/restoration, keyboard, accessibility, reduced motion, 720p/1080p/4K, memory/long browse, background resume, app upgrade. |
| T23 | Provider resilience/security: independent kill/restart, malformed/oversized responses, timeout, retry cap, circuit breaker, unauthorized admin/write, SSRF/redirect rejection, secret redaction and schema migration. |
| T24 | Performance: measure SLOs on stated device/network/fixture, 10k titles/100 rows, 5 clients, optional workloads, no auth polling storm; fail or document approved budget change. |
| T25 | Existing services: books/video accessible, empty music valid, no music automation or unauthorized download changes, other acquisition/ingestion independent. |
| T26 | Release security audit: dependency scans/SBOM, artifact checksums/signing, source/license notices, privacy export, request authorization, no high-severity unresolved issues and public repo sanitized. |

## 5.3 Threat model and safeguards

| Threat / trust boundary | Mitigation and negative test |
|---|---|
| Viewer alters user ID, row ID, item key, cursor or request ID | Derive subject from principal; object-level authorization for every read/write, opaque scoped cursor; T04/T05. |
| Child uses adult cached token or profile label only | Separate identities, server permissions, PIN gate and reauth, secure storage, cache purge on switch/revoke; T04. |
| Server or client leaks Seerr/API credentials | Server-only secrets, least privilege, redacted dashboard/logs, no client endpoint details, scan package and diagnostics; T23/T26. |
| Provider URL/redirect enables SSRF | Admin-only destination configuration; allowlist explicit host/scheme/port, validate resolved addresses and redirects; permit only intended private LAN services, block metadata/link-local/unapproved targets, bound response sizes; T23. |
| Catalog/AI data is adversarial | Treat content as data not instructions, schema validate, allowlisted tools/actions, post-filter identities and policy, no write tool in inference path, confirmed proposal; T15. |
| Duplicate or ambiguous request write | Idempotency keys bound to actor/action/payload, short-lived proposal, audit/reconcile upstream before retry, quota check; T05. |
| Malicious package/upgrade or ABI drift | Pinned versions/commits, reviews, SBOM, signatures/checksums, staged compatibility, feature flags, prior restore; T21/T26. |
| Optional service overwhelms Jellyfin/playback | Deadlines, circuit breaker, queue limits, no full scan on startup, host leases, cancel and isolate; T18/T19/T24. |
| Passive telemetry reveals household habits | Aggregate metrics with bounded labels, no title/user/path/IP/prompt tokens in export, limited access/retention; T20/T26. |
| WAN interception or insecure redirect | TLS validation, no silent downgrade, explicit LAN exception if configured and communicated, secure token store; T17. |
| Stale policy/availability or compromised third-party data | Fresh policy checks, fail closed when uncertain, safe stale markers, no authorization based on provider assertions; T04/T06. |

## 5.4 Upgrade strategy and release operations

Maintain an explicit compatibility manifest per release: Moodyfin plugin version and contract range; Jellyfin server ABI/API and runtime; web dependencies only if used; tested versions and supported capabilities for each provider; app version, upstream commit, platform SDK/ABI, player version and device matrix. Pin container digests and package versions for staging. Do not assert compatibility with future upstream versions until CI and staged checks. Centralize translation in JellyfinCompat and adapters; use normalized domain fixtures and generated client models. Avoid copying upstream UI or domain behavior into parallel implementations. Keep forks upstream-remotable with small reviewable patches and automated merge/rebase checks. Upstream API removal is an adapter migration; a true semantic change may still require a feature redesign, not promised zero code changes. New provider or new renderer needs a reviewed release; reconfiguring existing row kinds does not.

Upgrade runbook: (1) inventory versions, inspect release notes/security/license and diff API/fixtures; (2) build against pinned dependencies, run static/unit/contract tests and compatibility matrix; (3) snapshot config, plugin state, database and infrastructure checkpoint privately, validate backups/restore plan; (4) stage on test instance with synthetic users; (5) qualify idle state, storage/NAS, GPU and playback baseline before touching live; (6) operator approval and staged deployment with feature flags off; (7) verify health, auth, data/schema integrity and read-only library scan behavior, then baseline and integration tests; (8) enable features incrementally; (9) monitor regression and rollback on gate failure. Rollback plugin/client to compatible prior versions; if Jellyfin data migrated, restore matched DB/config image rather than blindly downgrade. If playback not idle, stop before destructive or restart step; preserve state. No broad background scans on unknown scope. Track timestamped evidence for qualification, concise stdout for normal diagnostics, private backups and no raw logs in public repo. Operator controls actual maintenance and host changes.

## 5.5 Architecture decision records and open gates

| ADR / gate | Decision / status |
|---|---|
| ADR-01 | Accepted project constraint: configurable in-process Jellyfin plugin, no compulsory separate web admin/container/database. |
| ADR-02 | Accepted project constraint: native-installable client, authenticated versioned API, global/user/device settings and graceful failure. |
| ADR-03 | Proposed: Moonbase + Moonfin Core upstream forks, Jellyfin-only initially; verify current license, build, identity coexistence, retained feature set. Alternative compatible implementation only if spike fails. |
| ADR-04 | Proposed: canonical Jellyfin playback/data plane; Moodyfin control plane, no media proxy. |
| ADR-05 | Proposed: modular ports/normalized contracts/typed renderer registry; no arbitrary remote JS or plugin web scraping. Verify each upstream API, not assumed. |
| ADR-06 | Proposed: embedded/file plugin storage for core; optional AI index separate behind port. Decide persistence after load and migration spike. |
| ADR-07 | Proposed: authoritative policy and separated child account plus local PIN, external discovery/live TV fail closed. Validate supported rating/tag semantics and unrated defaults. |
| ADR-08 | Proposed: user-confirmed Seerr writes, no auto requests by default; verify user-role mapping and safe delegated credentials before enabling. |
| ADR-09 | Proposed: native segment arbitration; TheIntroDB primary + Intro Skipper fallback as planned, exact coexistence/selector unresolved. Verify provider behavior without full-library scan. |
| ADR-10 | Accepted project constraint: host controls resource admission/preemption, playback priority; shadow-only evidence not production enforcement. |
| ADR-11 | Proposed: public docs GitHub, sanitized examples, private deployment overlay, docs license pending owner choice. The public documentation repository does not contain production code or private deployment configuration. |
| ADR-12 | Proposed: numeric budgets in SRS, confirm against actual hardware and operator expectation. |

Unresolved items for v1.0 baseline freeze: authoritative exact INF-01–17/19–22 individual names/substeps and later changes; live installed Jellyfin build and full plugin/service inventory (historical post-migration log says 12.4.0, not fresh verification); MF-001 prototype code/fixtures and prior 25-requirement handoff; exact APP-14 selected feature list and current upstream API coverage for every adapter; current Seerr mapping and migration result; IntroDB Severance selector and Shield skip qualification; final brand/theme assets, app IDs/SDK/ABI/player and supported OS; external availability data source/terms/region, Seerr roles and restricted provider policy; AI model/hardware/cost/index/retention; thresholds and active resource policy; documentation license and fork license obligations. No assumption that installation proves integration. Reconcile gaps via current project source and staged probes, record decisions before claiming full implementation coverage.

## 5.6 Upstream reference index

These are upstream starting points consulted for interface/technology choices; each target tag, API shape and license still needs a pinned-source discovery gate. Web documentation and repository defaults can change. No third-party code or artwork is included here.

- Jellyfin server and plugin template: https://github.com/jellyfin/jellyfin and https://github.com/jellyfin/jellyfin-plugin-template ; native segments: https://jellyfin.org/docs/general/server/metadata/media-segments/
- Moonfin Core and Moonbase: https://github.com/Moonfin-Client/Moonfin-Core and https://github.com/Moonfin-Client/ ; upstream org identifies GPL v3 or later for Core and GPL v3 for Moonbase. Review exact forked commits/LICENSE/NOTICE and distribution duties; do not assign a license to upstream-derived code by assumption.
- Android TV and Media3: https://developer.android.com/media/implement/surfaces/android-tv and https://developer.android.com/media/media3 ; official Jellyfin Android TV alternative: https://github.com/jellyfin/jellyfin-androidtv
- Seerr: https://github.com/seerr-team/seerr and https://docs.seerr.dev/migration-guide ; use deployed instance's API documentation for exact version and auth contract.
- File Transformation, Plugin Pages, Home Screen Sections, Media Bar: https://github.com/IAmParadox27/jellyfin-plugin-file-transformation ; https://github.com/IAmParadox27/jellyfin-plugin-pages ; https://github.com/IAmParadox27/jellyfin-plugin-home-sections ; https://github.com/IAmParadox27/jellyfin-plugin-media-bar
- Reco+: https://github.com/crocodile13/jellyfin-plugin-recoplus ; SmartLists: https://github.com/jyourstone/jellyfin-smartlists-plugin ; Jellyfin Enhanced: https://github.com/n00bcodr/Jellyfin-Enhanced ; KefinTweaks: https://github.com/ranaldsgift/kefintweaks
- Intro Skipper: https://github.com/intro-skipper/intro-skipper/wiki/ ; TheIntroDB: https://github.com/TheIntroDB/jellyfin-plugin ; CS Ratings: https://github.com/coder2h2/CS-Ratings-for-Jellyfin
- SuggestArr: https://github.com/giuseppe99barchetta/SuggestArr ; Posterizarr: https://github.com/fscorrupt/posterizarr ; Ollama: https://github.com/ollama/ollama/blob/main/docs/api.md

The project roadmap and historical evidence derive from prior Deckard/Moodyfin discussions and diagnostic snapshots dated December 13–16, 2026. Private infrastructure details and raw evidence are deliberately not reproduced. Remaining integrations (including Streamystats, Tunarr, Homarr, Bonfire and Jellyfish) require exact upstream identity/version/contract verification during W0; the integration requirements are retained regardless.
