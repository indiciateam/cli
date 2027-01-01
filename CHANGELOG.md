# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.11.30] - 2027-01-01

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.29] - 2026-12-27

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.28] - 2026-12-25

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.27] - 2026-12-24

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.26] - 2026-12-23

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.25] - 2026-12-21

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.24] - 2026-12-20

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.23] - 2026-12-19

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.22] - 2026-12-19

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.21] - 2026-12-17

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.20] - 2026-12-15

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.19] - 2026-12-03

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.18] - 2026-12-01

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.17] - 2026-11-28

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.16] - 2026-11-17

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.15] - 2026-11-14

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.14] - 2026-11-13

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.13] - 2026-11-11

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.12] - 2026-11-08

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.11] - 2026-11-07

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.10] - 2026-11-02

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.9] - 2026-10-06

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.8] - 2026-10-02

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.7] - 2026-09-29

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.6] - 2026-09-28

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.5] - 2026-09-17

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.4] - 2026-09-16

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.3] - 2026-09-12

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.2] - 2026-09-11

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.1] - 2026-09-05

### Changed

- Synced fallback features from the current Indicia OpenAPI spec.

## [0.11.0] - 2026-08-24

### Added

- `indicia login` device-code sign-in and `indicia login --browser` OAuth
  authorization-code sign-in. Tokens are stored in
  `~/.config/indicia/credentials.json`.
- `indicia logout` removes saved credentials.
- `INDICIA_AUTH_URL` and `INDICIA_CONFIG_DIR` environment variables.

### Changed

- Authenticated requests send `Authorization: Bearer` when using a saved
  OAuth token. `INDICIA_API_KEY` still wins and is sent as `x-api-key`.

## [0.8.0] - 2026-08-05

### Added

- `steam` search: full Steam profile lookup by vanity URL, SteamID64, or profile URL — level, XP, badges, owned games with playtime, recently played, friends, and VAC/game/community/economy ban status.
- `epic` search: Epic Games account lookup by display name or account ID — Fortnite lifetime stats with per-queue and ranked breakdowns, battle pass level history, creator pages (followers, socials), and published islands.

## [0.7.0] - 2026-08-04

### Added

- `xbox` search: Xbox Live profile lookup by gamertag — gamerscore, XUID, presence, tenure, reputation, recent title history with per-game achievement lists and minutes played, and friends.
- `playstation` search: PlayStation Network profile lookup by online ID — trophy level/tier/counts, trophy title history with per-title trophy lists, PS Plus, presence, and account ID resolution.

## [0.6.0] - 2026-08-03

### Added

- `--enhanced` flag for the `person`, `address`, `phone`, and `email` searches: adds more results and associated people (+2 credits per lookup).

## [0.5.0] - 2026-08-02

### Added

- `link-resolver` search: resolve a TikTok or Instagram share link to identify the user who shared it (and the post author for Instagram).

## [0.4.0] - 2026-08-01

### Added

- `wayback` search: trace archived captures of a URL on the Wayback Machine, or read a specific capture (emails, secrets, subdomains, and other intelligence extracted from the archived page).
- `reddit` search: query the Arctic Shift and PullPush Reddit archives for a user's posts or comments, including deleted and removed content, with cursor pagination via `--before`.

## [0.3.0] - 2026-07-28

### Added

- `location-to-bssid` search: find nearby Wi-Fi access points for GPS coordinates or a free-text address.
- `wifi-network-map` search: geolocate Wi-Fi access points by BSSID.

## [0.2.1] - 2026-07-19

### Added

- Nested object request body fields are now flattened into individual CLI flags (e.g. `infrastructure/portscan --skip-ping`).
- Boolean body fields are exposed as toggle flags that do not require a value.
- `indicia list` now shows the actual CLI flag names instead of raw body field names.

### Fixed

- API responses that report an internal error as `{ status: 500, value: {} }` now render a clean message instead of raw JSON.

## [0.2.0] - 2026-07-19

### Added

- Search endpoints now expose every request body field as a CLI flag, including multi-property searches.
- `--param key=value` option for setting arbitrary body fields.
- `-y, --yes` option to skip the credit cost confirmation prompt.
- Credit cost confirmation before each search, using `/v1/pricing` and `/v1/info`.
- Dynamic feature list loaded from `https://api.indicia.app/openapi` with a static fallback.
- Multipart/form-data request support for media-based searches.
- Nested arrays and objects are now fully expanded in formatted terminal output.
- `--param` values that look like JSON arrays/objects/numbers/booleans are parsed automatically.
- `search --help` only shows flags for the requested feature, keeping the default help uncluttered.

### Changed

- CLI descriptions and documentation now describe the tool as a CLI without alluding to specific use cases.

### Fixed

- API error objects are no longer rendered as `[object Object]`.
- Multipart file uploads now include the correct MIME type based on file extension.
- Streaming endpoints that emit a terminal data-only event now surface the final `data` payload correctly.

## [0.1.0] - 2026-07-19

### Added

- Initial release of `indicia-cli`.
- `indicia info` command for account/key metadata.
- `indicia list` command to enumerate available searches.
- `indicia search <feature> [query]` command supporting intelligence, socials, infrastructure, and tools endpoints.
- Streaming Server-Sent Events support for socials searches.
- JSON output (`--json`), file output (`--output`), and raw body support (`--body`).
- Agent skill at `.agents/skills/indicia-cli/SKILL.md`.
