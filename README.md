# Moodyfin • requirements and architecture baseline

**Version 0.1.0 — 2026-12-18 | Design baseline for review; not an implementation or production certification.**

Moodyfin is a native-installable Android TV / Google TV companion for Jellyfin with a configurable, in-process Jellyfin server plugin. Deckard is the upstream home-infrastructure/application program; Moodyfin is its portable client and integration layer, not a replacement for Jellyfin or the other services. The plugin is the sole Moodyfin feature authority. Independent services remain independently deployable.

## Read in this order

1. [Product and system requirements](docs/01-requirements.md): scope, user journeys, functional and nonfunctional requirements.
2. [Server plugin specification](docs/02-server.md): boundaries, providers, API, data, authorization and lifecycle.
3. [Android TV application specification](docs/03-android-tv.md): navigation, screen behavior, playback, profiles, compatibility and failure states.
4. [Deckard integration roadmap](docs/04-deckard-roadmap.md): canonical APP-01–26 crosswalk, INF-01–30 coverage and service contracts.
5. [Engineering, acceptance and release](docs/05-delivery.md): work packages, testing, upgrade gates, threats, decisions and open issues.
6. [Contract](contracts/openapi.yaml) and [traceability](verification/traceability.csv): proposed API contract and machine-readable roadmap-to-test mapping. [Examples](contracts/examples.json) are synthetic. The schema is a proposed starting contract, not a claim that routes exist in the running plugin.

The Markdown files are the source of truth; the combined PDF and standalone HTML outside this repository are convenience snapshots. Changes to an API, acceptance test or feature must update the applicable requirement, contract, and traceability row together. APP and INF identifiers remain unchanged even if engineering sequencing changes.

## Workstation handoff

Clone this public documentation baseline:

```sh
git clone https://github.com/MarkMoody100/Moodyfin.git
cd Moodyfin
```

No deployment details, user names, credentials, private addresses, media inventories or raw operational logs belong in this repository. Keep deployment configurations and operational evidence in a private repository or local overlay. No license has been assigned to this documentation on the owner's behalf. Upstream-derived code requires a separate license/notice review before release.

## Evidence convention

**Recorded** = supported by project conversations/diagnostic snapshots; not a fresh live check. **Planned** = canonical roadmap item, not proof of deployment. **Proposed** = a design choice in this specification, subject to review. **Discovery gate** = upstream interface/version/behavior must be verified in a staging spike. The source links in the delivery document identify upstream projects and documentation, not promises of API stability. All thresholds and interface designs are proposed unless explicitly labeled recorded.
