# 1. Product and system requirements (SRS)

## 1.1 Purpose and design principles

The goal is a cohesive streaming-service-quality living-room experience: users discover titles, see a reason to watch, request missing media, follow acquisition, play with high-quality playback, resume on another client and control their own experience without managing infrastructure. Operators manage all Moodyfin behavior through the Jellyfin Dashboard. The existing Jellyfin web experience and standard clients must remain functional. Roadmap features may appear progressively; a capability absent today must not require an architecture rewrite tomorrow.

**Binding program constraints:** Moodyfin is the product name; Deckard is the infrastructure and application mainline. The core server integration MUST be a configurable Jellyfin plugin, not a separate compulsory web app, database or container. The native client uses authenticated, versioned APIs. Global, per-user and per-device configuration is required. Backend services are separate and optional from the Moodyfin runtime's point of view. Music automation remains excluded from this overhaul; the intentionally empty music library is valid, and DJ-library automation is a separate future project. Keep APP-01–26 identifiers unchanged.

**Normative terms:** MUST is a release requirement for the milestone that claims the feature; SHOULD is a recommended default with documented exceptions; MAY is optional. Priorities Core, Integrated and Future determine milestone scope, not whether a canonical roadmap item is retained. A feature is not complete simply because its upstream plugin is installed. A user-facing integration is complete only when the applicable end-to-end acceptance case passes.

## 1.2 System actors and trust

- Viewer: signed-in Jellyfin user; browse, play, rate, manage watchlist, customize allowed rows and request eligible titles if authorized.
- Restricted viewer: separately permissioned Jellyfin account (e.g., child). Server policy controls accessible libraries, ratings, tags and unrated content; profile/PIN is only an additional device UX control. External discovery and live TV are off by default for restricted accounts unless positively authorized and verifiable.
- Request approver: explicit delegated Seerr role; approve/deny and monitor request fulfillment within their own scope. No automatic elevation based on client UI.
- Operator: Jellyfin administrator; configures providers, precedence, policies, credentials, integrations, jobs and release switches in Dashboard; can inspect redacted diagnostics.
- Background service: least-privilege, separate identity, scoped credentials and explicit contracts. Resource manager owns admission/preemption. Jellyfin owns actual playback and authorization.
- Upstream maintainers and integrators: implement adapters and native feature renderers against stable, documented contracts. Do not expose deployment-specific topology as public configuration defaults.

## 1.3 Scope and primary journeys

1. **First launch:** enter server URL or select a discovered server; establish trust, authenticate via password or Quick Connect if supported; select authorized profile, fetch bootstrap capabilities and render home. No plugin? Present standard Jellyfin mode, not a hard failure. Never ask a viewer for an administrator API key.
2. **Find and watch:** focus on the hero or a personalized row; detail shows art, synopsis, ratings with sources, runtime, languages, extras, cast and playback availability. Select a version, track and quality or resume. Playback reports progress to Jellyfin, offers validated segment skip controls, restores focus on return, and updates next-up/watch history.
3. **Find and request:** search library plus allowed external results; distinguish playable, partly available and unavailable. Detail supports movie or selected season requests through Seerr; show confirmation, scope, approval/fulfillment state and duplicate protection. Once imported, reconcile to a real Jellyfin ID and replace request CTA with Play. No promise of availability or source until confirmed.
4. **Make it yours:** configure rows, appearance, list membership, recommendation feedback, discovery region/services, skip preferences and accessibility. Preferences follow account, with device overrides; operator policies bound all choices. Feedback and watch history remain private.
5. **Family mode:** switch to a separate restricted identity; enforce server permissions across browse, search, recommendations, live TV, art, caches, playback and requests. Adult switch requires PIN/device authentication where configured; never offer blocked titles in suggestions. Logout or identity change purges isolated UI state.
6. **Live TV:** show authorized channels, EPG/now-next, guide navigation, playback and reconnect; consume Tunarr through Jellyfin Live TV integration where configured. Recording is shown only when capability and permission exist. No playback URLs for blocked channels.
7. **Future AI:** opt-in natural-language search (e.g., “slow-burn sci-fi under two hours”), conversational refinements and grounded recommendations across library and eligible catalog. Structured suggestions, not fabricated titles; explicit human confirmation for requests; bounded jobs and playback priority. Works without AI via ordinary search.
8. **Remote and outage:** use configured LAN/overlay/reverse-proxy URL; recover from WAN loss, server restart and companion-provider failures; visible last-known state for safe cached data. Local playback means server still reachable, not offline playback of uncached media. No forced external dependency on a successful playback path.

## 1.4 Functional requirements

| ID | Priority | Requirement and release acceptance |
|---|---|---|
| MF-F01 | Core | Discover/configure servers and authenticate via supported Jellyfin mechanisms. Test cold boot, invalid certificate, expired token, Quick Connect cancellation and two-server isolation. |
| MF-F02 | Core | Capability negotiation and standard Jellyfin fallback. Test missing/incompatible plugin and optional providers unavailable; normal library playback survives. |
| MF-F03 | Core | Modular home: server-defined ordered rows, hero, loading/empty/error states, paging, stable focus keys, refresh. Test add/reorder/hide existing row kinds without APK rebuild. |
| MF-F04 | Core | Library browse: movies/series/seasons/episodes, collections/playlists, filter/sort, favorites, next up, continue watching, recently added, details, cast and related. Test permission-scoped data and focus restore. |
| MF-F05 | Core | Playback: direct play/direct stream/transcode via supported Jellyfin negotiation, quality selector, resume/restart, subtitle/audio selection, seek, chapter navigation, playback errors and cleanup. Test device matrix and report progress. |
| MF-F06 | Core | Account isolation, per-user/device preferences and theme tokens, PIN-gated adult switch and enforcement by server. Test account switching with stale caches, deep links and direct HTTP requests. |
| MF-F07 | Integrated | Seerr catalog search/discovery, region/provider filters, details, season selection, quota/approval handling, request status/history, optional notifications. Test duplicate/retry, denied and partial import. |
| MF-F08 | Integrated | External catalog cards never masquerade as playable library entities. Exact identity resolution by provider/type/season; unavailable titles stay requestable only when policy permits. |
| MF-F09 | Integrated | Home Screen Sections, Reco+, SmartLists, Media Bar adapters with configurable provider precedence, deduplication, freshness, personalization and safe fallback. Test disabled/renamed rows and duplicate titles. |
| MF-F10 | Integrated | Jellyfin Enhanced and web tweak parity through native affordances where meaningful, not injected web code. Test favorites, watchlist, continue-watching controls, navigation and supported preference mapping. |
| MF-F11 | Integrated | Native skip intro/recap/credits/preview via Jellyfin media segments; source arbitration, confidence/provenance where available, manual/default skip policies, seek safety and undo. Test pilot and no segment fallback. |
| MF-F12 | Integrated | Source-labeled ratings, metadata and artwork, poster overlays, accessible presentation, no double overlay or wrong title association. Test absent art/rating and poster refresh. |
| MF-F13 | Integrated | Playback Reporting and Streamystats signals support permitted user history/insight and optional recommendations. No cross-user exposure or duplicate playback accounting. Test event correlation and deletion. |
| MF-F14 | Integrated | SuggestArr offers eligible suggestions without automatic acquisition unless expressly enabled by operator, authorized and auditable. Default auto-request off. Test disabled/approval gates. |
| MF-F15 | Integrated | Tunarr/Jellyfin Live TV channel guide, tune and now-next; channels permission-scoped, unknown state fails closed for restricted accounts. Test schedule gaps and tuning timeout. |
| MF-F16 | Integrated | Homarr/admin status: safe health/maintenance links and status; no secrets or infrastructure dashboard/control exposure to viewers. Test role enforcement. |
| MF-F17 | Future | Local Ollama provider optional; deterministic search fallback, model capability discovery, cancellable bounded inference and separate embeddings. Test AI unavailable and playback contention. |
| MF-F18 | Future | Semantic/hybrid search and conversational discovery scoped to user authorization before retrieval and after ranking; grounded title IDs, explainable filters, explicit uncertainty. Test prompt injection, nonexistent titles and restricted results. |
| MF-F19 | Future | AI recommendations/request proposals and per-user profile feedback, opt-in personalization, auditability, explicit submit confirmation. Test adversarial prompt attempts to create requests. |
| MF-F20 | Future | Cross-client synchronized preferences, history via Jellyfin, portable APIs, device capability filtering; TV first, future mobile/desktop/web clients reuse domain contract. Test old/new client compatibility. |
| MF-F21 | Core | Dashboard management: provider configuration, secret redaction, global/user/device precedence, health, capability toggles, job controls, validation, safe export/import and audit. Test admin-only mutations and rollback. |
| MF-F22 | Core | Provider failures are isolated; per-provider timeout, cache and circuit breaker, cancellation, freshness flags, backoff, stale-safe behavior and user-visible recovery. Test independently stop each provider. |
| MF-F23 | Core | Integrate resource admission and telemetry as optional infrastructure interfaces; foreground playback wins, optional workloads defer, no privileged operations from player or plugin. Test active playback and unknown admission. |
| MF-F24 | Core | Versioned contracts, adapter boundaries, migration and compatibility checks, signed distribution, observability and rollback. Test server/client N and N-1 contract pairing. |
| MF-F25 | Core | Privacy, authorization, accessibility and performance validated for core and every newly claimed integration. No credential leakage, cross-profile data, sensitive logging or undisclosed external data sharing. |
| MF-F26 | Integrated | Service-aware discovery: region and optional streaming subscriptions, external availability source and as-of timestamp, library-first play routing, no false “included” or availability claims. Test stale/unknown catalog availability. |
| MF-F27 | Core | Offline/reconnect UX: cached authorized art/layout only per policy, no stale restricted metadata, no promise of downloads; bounded retries, explicit stale indicators and nonblocking health. Test network drop, server restart and overlay reconnect. |
| MF-F28 | Future | Accessibility and cross-client enhancements: localized UI, RTL-ready strings, captions, scalable text, reduced motion, TV voice search optional, keyboard fallback, predictable D-pad traversal. Baseline accessibility mandatory in Core; parity expansion later. |

## 1.5 Nonfunctional requirements and proposed qualification targets

Targets are provisional engineering budgets to be validated against real devices, network and server, not guarantees. Capture cold/warm distributions (p50/p95/p99), hardware, link type, codecs and concurrent workload. No target overrides access control.

| ID | Metric / quality gate | Target and measurement |
|---|---|---|
| MF-N01 | TV home | Warm first usable home p95 ≤2 s on LAN; cold authenticated home p95 ≤5 s excluding user sign-in and WAN; first row renders independently of optional providers. |
| MF-N02 | Playback | No regression >10% in matched baseline startup p95; target first frame ≤3 s direct play on LAN, ≤5 s 1080p transcode; no avoidable stalls in 60-second baseline and 30-minute soak. Network-dependent results recorded separately. |
| MF-N03 | Server latency | Bootstrap p95 ≤500 ms warm; row p95 ≤750 ms warm with 20 cards; no unbounded fan-out. Cold provider work asynchronous; caller deadline ≤2 s per optional provider, configurable. |
| MF-N04 | Resource | Incremental idle plugin memory target ≤128 MiB; cap caches, queue, workers, connections, image sizes; verify actual allocation via staged load. No polling storm or full-library scan on app launch. |
| MF-N05 | Reliability | 100% core playback acceptance with companion services stopped under otherwise healthy Jellyfin; optional capability unavailable or stale indicated, no app crash. |
| MF-N06 | Privacy/security | Zero known critical/high exploitable issues at release; 100% forbidden-profile negative tests; no secrets in logs, traces, artifacts or client configuration. |
| MF-N07 | Maintainability | Provider upgrade requires changes confined to adapter/fixtures/config migration wherever compatible upstream semantics persist; new rows of known kinds require config only; unknown row kinds degrade safely. |
| MF-N08 | Accessibility | All primary flows operable with D-pad/back/select and screen-reader semantics; no focus traps, readable at 10 ft, contrast ≥4.5:1 for normal text as a design target; reduced motion and text scaling tests. |
| MF-N09 | Scalability | Test at least 10k indexed titles, 100 rows configured, 5 concurrent clients and 2 simultaneous transcodes if hardware supports; page results ≤50 default max 100; measure cache and queue bounds. |
| MF-N10 | Recovery | Preserve prior build/config and backup; restore drill before release; rollback time target ≤15 min for plugin/app binary where compatible, server DB migration separately measured and may require downtime. |
| MF-N11 | Compatibility | Support tested upstream Jellyfin versions explicitly, current contract major and previous compatible client minor; no claimed universal compatibility. Release matrix generated from CI/staging. |
| MF-N12 | Network | No compulsory external service on login, library browse or playback; overlay recovery tested on real TV hardware; HTTPS remote by default; avoid insecure fallback. |

## 1.6 Non-goals and extension boundaries

No replacement media server, acquisition engine, VPN, hypervisor controller, storage manager, metadata database mirror, mandatory vector database, arbitrary remotely downloaded code, webview-based primary TV interface, or remote shell. No ownership of third-party credentials on client. No automatic access to paid streaming services, circumvention of DRM or automatic request without appropriate authorization. No promise of exact web CSS/JavaScript parity; native screen semantics take precedence. Local downloads, music player overhaul, books reader, other media server backends, non-TV production clients, and DVR management beyond delegated capability require separate acceptance scope. Existing books and video libraries should not regress; existing clients remain supported by Jellyfin independently of Moodyfin.
