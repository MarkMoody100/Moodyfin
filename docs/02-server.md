# 2. Server plugin technical specification (SDD)

## 2.1 Architecture and authority

```text
Android TV / future native clients
    |  Jellyfin authentication + standard media API (control/data)
    |  Moodyfin /v1 (capabilities, rows, search, actions, preferences)
    v
Jellyfin process
    +-- native auth, library, sessions, playback, Live TV, permissions
    +-- Moodyfin plugin: endpoints, policy, orchestration, cache, settings
         +-- Jellyfin facade / adapter (native API and supported extensions)
         +-- in-process plugin adapters (HSS, Reco+, SmartLists, segments...)
         +-- remote service adapters (Seerr, stats, posters, Ollama...)
         +-- resource admission/health adapter (optional, restricted)
                 | scoped network identity, bounded calls, no direct DB edits
                 v
Independent Deckard services / storage / GPU / monitoring
```

The standard Jellyfin media plane stays direct between client and server; Moodyfin does not proxy or re-encode media, introduce a second identity system or replace the Jellyfin player/session contract. The control plane enriches the experience and fails independently. Plugin owns settings, normalized presentation and provider coordination; Jellyfin owns catalog, user policy, watch state and playback sessions; Seerr owns request lifecycle; acquisition services own downloads; Tunarr owns channel scheduling; resource manager owns resource decisions. Provider outages cannot stop Jellyfin from serving media.

Provisional upstream: fork Moonbase (C#/.NET) and Moonfin Core (Flutter/Dart) only after an upstream build, license, identity and architectural spike. Preserve useful upstream behavior, replace unnecessary direct third-party calls with the Moodyfin API, keep custom deltas small. If the fork fails a gate, retain the contracts and choose a minimal compatible plugin / client implementation via ADR; do not change product scope. Target runtime and Jellyfin package versions are pinned to the actual supported server build, never inferred from a web plugin's name. Use official plugin manifest packaging and Jellyfin dependency injection/scheduled-task interfaces where supported by the target version.

## 2.2 Module boundaries and repository structure

Proposed code repository layout (separate from this documentation repo):

```text
server/
  Moodyfin.Plugin/          entrypoint, dashboard, DI, lifecycle
  Moodyfin.Api/             HTTP controllers, DTO mapping, auth policies
  Moodyfin.Domain/          identities, rows, actions, policies, invariants
  Moodyfin.Application/     query composition, request orchestration
  Moodyfin.Providers/       provider ports, adapter per integration
  Moodyfin.Persistence/     plugin-owned settings, cache, migrations
  Moodyfin.JellyfinCompat/  per-supported Jellyfin ABI mapping
  tests/                    unit, contract, integration, regression
clients/tv/                 Flutter application and platform integrations
contracts/                  OpenAPI, JSON fixtures, schemas, changelog
ops/                        example config, checks, CI, release manifests
docs/                       ADRs, roadmap, acceptance evidence
```

Domain references no upstream DTO, database, HTTP or UI class. Adapter translates provider data, supports version-specific mapping and reports capability status. Application composes authorized results and deadlines; API validates and maps stable DTOs. No dynamic remote assemblies or scripts; new provider code ships in reviewed plugin builds. Provider-specific data lives under namespaced typed extension fields only when required; core consumers never depend on them. Prefer one host-owned HTTP client pool per provider with TLS, redirect limits, bounded connection count, cancellation, timeouts and credential isolation. Plugin startup MUST not await slow provider discovery or run full scans. Dispose tasks and event subscriptions on shutdown.

## 2.3 Provider port and capability registry

Provider manifest fields: providerId (stable slug), adapterVersion, discovered upstreamVersion, requiredConfigSchemaVersion, declared capabilities and row kinds, health (ready/degraded/unavailable/disabled/unsupported), lastCheckedAt, expiresAt, read/write permissions, cost class (interactive/cache/background), feature flag, and supported contract range. Public bootstrap exposes capability status and safe reason codes only; internal endpoint/version/credential details are admin-only. Use explicit registry built at startup; admin enables providers after validation. Discover capabilities by supported API/extension probes, not by assuming install implies usable. A temporarily unavailable provider remains configured but disabled for writes.

Ports (interface names conceptual, signatures language-specific): ICapabilityProvider.Describe/Probe; IRowProvider.ListDefinitions/GetPage; ICatalogProvider.Search/GetDetails/ResolveExternalId; IRequestProvider.GetEligibility/Submit/GetStatus; ISegmentProvider.GetForMediaSource; IRatingProvider.Get; IArtworkProvider.Resolve; IHistoryProvider.GetPermittedSignals; ILiveTvProvider.GetGuide/TuneDelegation; IInferenceProvider.Embed/Recommend; IResourceAdmission.TryAcquire/Renew/Release; IHealthProvider.Snapshot. All calls receive an immutable RequestContext (authenticated subject, server ID, device class/ID, effective policy revision, locale, region, correlation ID, deadline/cancellation). Background jobs use separate service identity and resource context, never impersonate an arbitrary user. Every response contains normalized status, source, freshness and safe error reason. Provider contracts need fixtures for old/new payloads, malformed responses, partial responses, timeouts and missing capabilities. Keep a read-only diagnostics page showing supported upstream version, last success and adapter mapping errors.

Provider precedence is per capability/row: Jellyfin native authoritative for library visibility/playback and media identity; requested rows choose exactly one owner or a merge rule. Seerr is authoritative for requests; metadata availability from explicitly configured catalog source; Reco+ for designated recommendations; SmartLists for rule lists; HSS for configured sections; Media Bar for hero selection. Where multiple providers emit segments, prefer validated native Jellyfin segments and configure upstream providers to avoid conflicting writes; do not merge overlapping ranges silently. No duplicate watch-state writes to stats services. AI cannot override hard policy or authoritative state. See §4 for integration-specific mapping.

## 2.4 API contract and transport

Base path `/Moodyfin/v1` relative to configured Jellyfin base URL (including reverse-proxy subpath). UTF-8 JSON; no mandatory separate listener. Standard Jellyfin authorization token/session header via the Jellyfin SDK or validated compatible method. Transport uses TLS for remote connections; validate certificate and never downgrade automatically. All endpoints require auth, including bootstrap; only public server discovery uses Jellyfin's own public information. Request subject derived from authenticated principal, never from caller-supplied user ID. Admin routes enforce admin policy explicitly. Use HTTP methods and response envelopes in `contracts/openapi.yaml`. Endpoint design is proposed; previously recorded MF-001 bootstrap and row routes inform it, but no implementation validation is claimed here.

| Route (under /Moodyfin/v1) | Contract and responsibility |
|---|---|
| GET /bootstrap | Contract min/max, server identity, policy revision, effective settings, safe capability flags/status, navigation and ordered row descriptors. No privileged URLs or keys. |
| GET /rows/{rowId} | Cursor-paged authorized cards with revision, source/freshness, partial provider failures. Validate row kind, ownership, policy and cursor. |
| GET /search | Query, mode library/catalog/hybrid, optional filters, cursor; returns grouped library/external results with canonical references; unsupported AI falls back only if explicitly signaled. |
| GET /items/{itemKey} | Normalized detail for a library or external reference, identity and allowed actions; reauthorize on every request. Opaque itemKey from server, not arbitrary URL. |
| GET /items/{itemKey}/segments | Optional normalized segments for selected mediaSourceId; use Jellyfin standard segment API when available. No metadata for inaccessible items. |
| POST /actions | Typed, allowlisted action with explicit target and parameters. Read-only proposal vs commit distinguished. Idempotency-Key for mutations; no arbitrary provider URLs, commands or function names. |
| GET /requests | Current user's eligible requests (delegated approver scope only when allowed); pagination, filters and state. |
| GET /requests/{requestId} | Authorized request state, last updated, retry eligibility; map upstream status without leaking download details. |
| GET /profiles | Authenticated profile info, permitted switch affordances (no enumeration of hidden users), effective settings and policy locks; no adult tokens. |
| GET /preferences | Effective and user/device editable preferences, revision and allowed keys. |
| PATCH /preferences | Revision-based update of typed settings; conflict 409/412, return effective state. Scope user/device only, policy locks enforced. |
| GET /guide | Authorized channel and EPG slice by time window, cursor; delegated Jellyfin playback, not arbitrary Tunarr URL. |
| POST /discovery/query | Bounded conversational query returning structured proposals and authorized cards; no side effects. Capability gated, deterministic fallback. |
| GET /admin/providers | Admin-only provider configuration summary, schema/health/compatibility, secrets represented as configured boolean only. |
| PUT /admin/providers/{providerId} | Validate and persist admin config, explicit secret replace/clear fields, revision concurrency, no plaintext echo. |
| POST /admin/providers/{providerId}/probe | Admin-only test connection with destination allowlist; bounded and redacted. |
| GET/PATCH /admin/settings | Global defaults/locks/flags, precedence, schema version and validation. No unrestricted arbitrary config. |
| GET /admin/jobs | Job state, resource reason, progress, queue; redacted. |
| POST /admin/jobs/{jobId}/cancel | Allowlisted job cancellation; foreground playback is never cancelled here. |
| GET /admin/health | Redacted dependency readiness, adapter versions and resource admission status. |

Headers: correlation ID generated/validated at ingress; `ETag`/`If-Match` for revisions, `Idempotency-Key` for mutations; `Cache-Control: private, no-store` for sensitive account data; allow cache only within policy-scoped server/client stores. Error schema: code (stable enum/extension), message (localizable safe text), correlationId, retryable, optional retryAfterSeconds and field violations; no stack trace. 400 malformed; 401 invalid auth (refresh/re-auth using supported mechanism, never retry credentials endlessly); 403 policy/role denied; 404 missing or hidden object (consistent non-enumerating behavior); 409 conflict or incompatible idempotency payload; 412 stale revision; 422 invalid action parameters; 429 limit; 503 provider not ready; 500 unexpected with redacted error. For partial row results return 200 with `partial` flag and safe warnings; do not use stale permission-sensitive data after revocation. Only retry idempotent reads with jitter; ambiguous write reconciliation uses original idempotency key or upstream status check.

Pagination: opaque signed or server-stored cursor tied to subject, policy revision, row/query identity, filter, sort, config revision and expiry. Stable ordering with canonical ID tie-breaker; invalidate on policy or incompatible snapshot changes; client resets first page on cursor expiry. Default 20 items, max 100, query max 256 characters, guide time window max 24 hours initially. Use UTC ISO 8601 timestamps, milliseconds for durations/positions in Moodyfin DTOs (adapter converts Jellyfin ticks explicitly), BCP 47 locale, ISO region and namespaced provider IDs. Tolerate unknown additive fields, unknown enum values and unsupported row kinds without app crash. Breaking schema requires new major route and migration period; minor adds fields/capabilities only. Contract version distinct from server/app version.

## 2.5 Domain records and invariants

- `ItemRef`: `kind=library|external`, opaque itemKey, mediaType, title, optional year; library has server-scoped Jellyfin itemId; external has namespace and providerId, never synthetic Jellyfin ID. Canonical dedup key based on confirmed provider IDs and media type (season identity where applicable), never title alone. Conflicts remain separate until resolved. Card adds art references, badges, allowed actions, availability, provenance and optional progress. Artwork references use authenticated Jellyfin image URL or approved remote proxy/URL policy, not arbitrary URL from payload.
- `RowDescriptor`: rowId stable independent of localized title, kind (hero, horizontalCards, posterGrid, continueWatching, guide, requestStatus), title, capability, source, order, pageSize, layoutHints (bounded data), refresh TTL, defaultVisibility, lock, query revision. Unknown layout hints ignored. No arbitrary markup, JS or remote executable UI. Provider row IDs namespaced; user preference references stable row IDs. All row results authorize each item before output, including AI/third-party results.
- `Availability`: state (`playable`, `partial`, `requestable`, `requested`, `unavailable`, `unknown`), authorized media source availability and lastConfirmedAt. Catalog offers include source/region, type (subscription, rental, purchase, free, unknown), timestamps; they do not grant playback rights or imply household subscriptions. Never represent external offers as local playback.
- `Action`: explicit enum (favorite.set, watchlist.set, watched.set, request.propose, request.submit, request.cancel, request.approve, request.deny, recommendation.feedback, row.preference, optional maintenance action NOT exposed to clients). Each target is reauthorized at mutation time. Action result contains outcome, correlationId, entity revision or upstream request ref. Request submission requires current proposal/scope, explicit confirm, quota checks, user mapping, unique key, reconciliation and audit. Approval/cancel delegated only where upstream supports and actor is authorized.
- `RequestRecord`: opaque id, external ref, scope/movie or selected seasons, state (proposed, pendingApproval, approved, processing, partiallyAvailable, available, declined, cancelled, failed, unknown), updatedAt and allowed next actions. Preserve upstream raw status privately; unknown maps to unknown, not success. Arrival reconciliation checks visible Jellyfin media, not merely downloader completion.
- `Segment`: startMs/endMs, type (intro, recap, credits, preview, commercial, unknown), selected mediaSourceId, optional source/confidence/version. Verify 0 <= start < end <= known duration; reject conflicting/out-of-range or wrong version. Server segment provider remains authority. Client cannot write global segment data. Operator diagnostics can report counts and source if exposed by upstream.
- `Settings`: versioned typed definitions, default, allowed scopes/values, lock, sensitive marker, compatibility range, value revision. Effective order: hard server access policy > global locks > permitted device override > permitted user value > global default > built-in default. Security policy never loosened by any setting. Device identifier is install-scoped, not advertising ID. Apply policy at read and write. Secrets separately encrypted/protected per deployment and never returned.
- `JobRecord`: jobId, type, resourceClass, state, progress, lease expiry, checkpoint, cancellation reason. Background scheduler with bounded queue, per-class concurrency, retry cap, idempotent jobs and resumable checkpoint. No distributed job broker required by core.

## 2.6 Storage, migration, cache and events

Core requires only Jellyfin and plugin-owned persistent state under its supported configuration/data location. Small typed configuration and user/device prefs in versioned atomic files or plugin-owned embedded store if warranted; no mandatory external DB. Use safe filesystem permissions, atomic replace + durable flush as appropriate, schema migration ledger, backup before migration and forward-only version guard. If embedded store chosen, use transactions and supported library, never modify Jellyfin or other service DB schemas directly. Cache/index is disposable and reconstructible; distinguish canonical preferences and idempotency/audit records from derived catalog cache. Optional semantic index lives in plugin-owned storage or independently deployed service behind an interface; version by embedding model/dimension/index schema, rebuild in bounded jobs, swap only after validation. No vectors of private profile data in shared cache.

Cache key includes server, actor/effective visibility scope, policy revision, locale/region, provider, parameters and config revision. Shared artwork cache only for public/provider-approved non-sensitive assets; restricted content never leaks through image or search caches. Proposed TTL: capability 60 s, rows 2–5 min, external offers 30 min (source terms may require shorter), request status 15–60 s with active screen, guide 5 min; stale marked, bound max stale. Invalidate on library/user policy/watch state/provider config changes via supported events, otherwise bounded conditional polling and TTL. Policy checks always re-run; if unavailable, fail closed for protected data. No unbounded polling; back off and jitter. No assumption of reliable events: reconcile on restart and periodic checks. Optional event stream later (capability gated); base client refresh on foreground and after mutation. No new token on each poll: reuse authenticated session and refresh safely.

Audit: config changes, permission decisions for denied writes, requests and AI proposals/confirmations record timestamp, action, actor pseudonym or authorized operator identity within restricted audit store, outcome and correlation ID. Do not log tokens, provider secrets, prompt contents by default, IPs, media titles, raw paths or query strings to exported metrics. Default retention proposed: 30 days operational audit, user history per Jellyfin/service settings; operator configurable, deletion/export scoped, remove orphaned device prefs and derived caches on account deletion. Diagnostic export redacted by construction; raw logs remain private.

## 2.7 Dashboard and deployment behavior

Dashboard tabs: Overview (compatibility/capabilities/health); Providers (schema-driven typed forms, probe, status, credential replace/clear); Experience (home rows, precedence, native theme tokens, locale/region, default skip settings); Users & Devices (per-user overrides, policy locks, restricted mode, device revocation, no password exposure); Requests (Seerr mapping, quota/approval and automation off by default); AI & Jobs (model, opt-in, budget, queue, shadow/active state, cancel); Diagnostics (redacted audit/export, cache sizes, job health, version info); Advanced (config export/import, dry-run validation, migration status, feature flags). Dashboard routes authorized via Jellyfin admin; web UI delivered through supported plugin page/settings lifecycle. Do not require File Transformation or Plugin Pages for core admin. Avoid changes to installed Jellyfin Web files. Validate config before atomic commit; preserve previous valid config on failure. Secret import omitted by default and explicit on trusted restore. Admin can disable provider without reinstall/restart if compatible; if restart needed communicate impact and gate by idle maintenance.

Installation: build artifact for supported Jellyfin ABI, publish manifest and checksum, install in dashboard or staged manual install; restart during approved idle window. Pin upstream tags/digests; separate plugin package identity and stable GUID from Moonbase to avoid collision (coexistence spike, no assumed compatibility). App package ID, signing and deep links distinct from Moonfin. Rollback compatibility requires matching plugin config schema and server version; server migration rollback must restore the corresponding backup, not just old image. Uninstall cleanly unregister tasks/routes; preserve user data only if explicitly chosen; core Jellyfin still works. No auto-update that bypasses staged qualification.
