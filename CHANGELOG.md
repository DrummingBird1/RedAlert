# Changelog

All notable changes to this project are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); this project uses [SemVer](https://semver.org/).

## [Unreleased]

### Added
- A "by Solvaris" link in the About tab.

### Security
- Updated the transitive dev packages `cross-spawn`, `js-yaml` and `brace-expansion` in the lockfile.

### Fixed
- **The GitHub Pages copy did not load** (`/lib.js` was requested from the domain root). It is now a clearly marked static demo: no server, made-up alerts, and a permanent warning bar. No change when served by `server.js`.

### Changed
- **Agent docs restructured for multi-agent use (Claude Code / Codex / Grok) and for token cost** — no runtime change, no version bump. xAI's Grok Build reads both `AGENTS.md` and `CLAUDE.md` from the repo root, and they were identical 41KB copies (~82KB loaded per session). `AGENTS.md` is now the single source of truth (~22KB: iron rules, critical constraints, commands, release flow, cheap-code-reading tips), `CLAUDE.md` is a 192-byte pointer (`@AGENTS.md`), the long technical reference moved to `docs/ARCHITECTURE.md` (read on demand), and `docs/HANDOFF.md` holds current state, open tasks (NAS hosting, i18n completion, ...) and user preferences. All original content preserved (checked line by line).

## [1.6.5]

### Fixed
- **v1.6.4 broke the live Vercel site completely — no map, no UI.** `GET /lib.js` returned 404 there. The client
  loads `lib.js` synchronously before its own script, so without it `AlertLib` is undefined and the app dies on its
  first line. Cause: v1.6.4 added `require('./lib.js')` to `server.js`; on Vercel that makes the bundler treat
  `lib.js` as a bundled module instead of a deployed asset, so the existing `/lib.js` route (which reads the same
  file from disk) no longer found it. `server.js` now reads `lib.js` from disk and evaluates it — the same read
  `/lib.js` is served with, so if the route works this works. All suites were green for v1.6.4; none looked at
  `/lib.js`, and the deployed site was only checked via `/api/health`.

### Added
- `scripts/smoke.mjs <url>` — post-deploy check of what a browser needs from a DEPLOYED origin (page, version, `lib.js`
  that actually *evaluates* to a usable `AlertLib`, `sw.js`, manifest, config, spec, health). Run against the live
  site it fails on the v1.6.4 breakage. Now a required step before tagging a release (CLAUDE.md).
- Integration test: `/lib.js` is served 200 as JavaScript and evaluates to an `AlertLib` with 14+ languages; the
  smoke script is run against the test server and must pass (16 → 21 assertions).

## [1.6.4]

### Fixed
- **v1.6.3's "feed is down" detection did not work on the live Vercel deployment.** It decided from the failure
  COUNT alone ("still starting" until 3 consecutive failures). Vercel freezes timers between requests, so the poll
  loop barely runs there: at 100s of uptime `/api/health` still said `status: "ok"`, `upstream_ok: true` with
  `last_poll_ago: null` — caught by checking the live site right after releasing 1.6.3. A feed that has never
  answered is now also "down" once 30s of wall-clock have passed since boot. The decision moved into
  `AlertLib.upstreamOk()` (pure, injected times) and is unit-tested, including the frozen-timer case.

## [1.6.3]

### Fixed
- **A server that can't reach OREF reported "all clear" forever.** OREF (Akamai) answers
  "Access Denied" to non-Israeli datacenter IPs; the live Vercel deployment (Frankfurt/Washington)
  therefore never fetched a single alert, yet `/api/health` hard-coded `status: "ok"` and the page
  showed "מחובר" + "הכל שקט" — a silent failure in an alerting app. `/api/health` now returns
  `status: "degraded"` + `upstream_ok: false` (still HTTP 200, so Docker/Fly healthchecks keep working)
  when the feed has never answered (3 consecutive failures) or has been silent >30s, and the client
  shows a persistent warning bar plus a "no connection to the source" empty state instead of the
  green check. Translated into all 14 languages. Hosting it on a non-Israeli IP still can't receive
  alerts — that needs an Israeli IP or `FALLBACK_ALERT_URL`; this release only makes the failure visible.
- **Alerts-tab search didn't filter while typing** — only seconds after leaving the field. The v1.4.0
  focus fix made `refreshCurrentTab()` skip re-rendering while `#fQ` has focus, which also swallowed the
  user's own keystrokes. A user-driven filter change now re-renders (focus and caret are restored);
  only background refreshes are skipped.
- **A typed space vanished in both search boxes** ("תל " → "תל" → "תלאב"): the re-render restored the
  input from the `.trim()`med `flt.q`. Multi-word cities ("תל אביב", "באר שבע") could not be searched in the
  History tab at all. Restores from the raw text now.
- **The History tab could paint itself under another tab.** With a large IndexedDB, switching tabs while
  `gDB()` was still pending let the late render overwrite the new tab's content.
- **Filipino users got Hebrew instead of Tagalog.** `detectBrowserLang()` used `slice(0,2)`, so Chrome's
  "fil-PH" became "fi" (Finnish) and matched nothing. Moved to `AlertLib.detectLang()` in `lib.js`: splits on
  `-`/`_`, aliases `fil→tl` and the legacy `iw→he`.
- **Telegram bot**: city names are HTML-escaped (one name containing `<` or `&` made Telegram reject the
  whole message with HTTP 400); an alert is marked "sent" only after a successful send (up to 3 attempts,
  then given up) instead of being lost on the first transient failure; the "polling error" log is no longer
  blank when the API is down (Node 20+ reports a refused `localhost` connection as an empty-message
  `AggregateError`). The module is now `require()`-safe, so its helpers are unit-tested.
- Leftover branding: startup banner ("Alert Map v3"), embed iframe title, OpenAPI title, fly.toml comment,
  fallback User-Agent.

### Changed
- **Tests no longer write mock alerts into your real data.** New `DATA_DIR` env var (default: the repo dir,
  i.e. no change for normal use) controls where `logs/`, `.store-snapshot.json`, `.vapid-keys.json` and
  `.push-subs.json` live. `test/integration.js` and `test/e2e.js` point it at a temp dir. Previously every
  test run seeded the developer's real `.store-snapshot.json` with 44 fake שדרות/אשקלון rocket alerts that the
  next `node server.js` loaded as history.
- New `RATE_LIMIT_PER_MIN` env var (default `120`, unchanged). `test/e2e.js` sets it high: one browser = one IP,
  and a full run of page loads exceeded 120/min, so the main document itself started returning 429 and failed
  tests at random.
- `test/e2e.js` now polls a deterministic **mock OREF** instead of the real one (offline-safe; on CI the real
  OREF is geo-blocked, which would trip the new warning bar). Four new regression tests, each verified to fail
  against the old code; the v1.4.0 "keeps focus" test now also asserts the typed text (it passed while the
  list never filtered because nothing re-rendered). `test/integration.js` gained a dead-feed → degraded
  scenario and an `upstream_ok` assertion. `test/unit.js`: 91 → 106 tests.
- **Repo housekeeping — no runtime behavior change.** Moved
  `CONTRIBUTING.md`/`SECURITY.md` into `.github/` (GitHub still recognizes them there),
  `openapi.yaml`/`screenshot.jpg` into a new `docs/`, and `test.js`/`test-integration.js`/
  `test-e2e.js` into a new `test/` (renamed to `unit.js`/`integration.js`/`e2e.js`). Root
  went from 24 files to 17. Updated every reference across `package.json`, CI workflows,
  the Dockerfile (was about to silently break the image build — `openapi.yaml` was no
  longer at the path it `COPY`'d from), and all docs. `server.js`'s served routes
  (`/openapi.yaml`, `/api/spec`, etc.) are unaffected — only internal file paths moved.
- Set the GitHub repo's "About" description.

## [1.6.2]

### Fixed
- **The service worker's separate tile cache was never invalidated when v1.6.1 swapped the map
  tile provider (CARTO → Esri).** That cache (`TILE`) is deliberately excluded from the SW
  `activate` handler's cleanup, by design, so previously-viewed map areas keep working offline —
  but that also meant it survives every `CN` (app cache) bump. Anyone who'd loaded the map while
  it was showing CARTO's "API KEY REQUIRED" watermark kept serving those same cached watermarked
  tiles indefinitely after the fix shipped, since their cache key (URL) never changed... except it
  did, since the URLs moved from `cartocdn.com` to `arcgisonline.com` — the real risk was just an
  ever-growing pile of dead, unreachable cache entries crowding the ~500-tile cap. Bumped `TILE` to
  force a clean cache regardless.
- Removed leftover `basemaps.cartocdn.com` entries from the CSP `img-src` allowlist and the service
  worker's tile-cache hostname check — dead since v1.6.1, now that every basemap layer is Esri.
- Added `maxNativeZoom:16` to the light/dark Canvas base+reference tile layers. Unlike
  `World_Imagery`, their real tile coverage doesn't extend past zoom ~16 in most regions; without
  the cap, Leaflet would request tiles beyond that depth, which Esri doesn't reliably serve
  (comes back blank/incomplete rather than a clean 404). The cap makes Leaflet upscale the deepest
  real tile instead once you zoom in further, which stays legible since these are label/line-art
  tiles rather than photography.

## [1.6.1]

### Fixed
- **Critical: the default (non-satellite) map showed "API KEY REQUIRED" watermarked over
  every tile.** CartoDB started requiring a paid API key for the `basemaps.cartocdn.com`
  raster endpoint this app used for light/dark tiles. Replaced with Esri's free, keyless
  "Canvas" basemaps (`World_Dark_Gray_Base`/`World_Light_Gray_Base` + a separate
  `..._Reference` layer for place names/roads/borders, same split-layer pattern already
  used for the satellite view's optional labels) — same domain already allowlisted in CSP
  and the service worker's tile cache, so no config changes needed.
- **Only the Alerts tab had a visible text label; the other four tabs
  (Stats/History/Updates/About) were icon-only**, with a name only on hover. All five now
  show a translated label. Doing this with the tabs' original inline layout made longer
  words wrap to a second line while short ones didn't, so tab height became inconsistent —
  switched `.stab` to a small icon-on-top/label-below column layout instead, which keeps
  every tab the same height regardless of label length.
- The v1.5.0/v1.6.0 release banners still showed the pre-renumbering "v3.5.0"/"v3.6.0" text
  baked into the image — the renumbering commit renamed the files but didn't regenerate
  their contents. Regenerated both.

## [1.6.0]

### Fixed
- **Critical: the History tab crashed for any user with real persisted history.**
  `sDB()` has always saved IndexedDB alert records with only `typeKey` (a string), never
  the full `type` object (icon/css/color) that `rItem()` reads from. Any visit to the
  History tab against a browser that actually had IndexedDB data threw
  `Cannot read properties of undefined (reading 'icon')` and got stuck on the loading
  skeleton forever. This predates this release by a long way — traced back through the
  whole git history, not something introduced recently. `renderHistoryTab()` now
  reconstructs `type` from `typeKey`, the same fallback `procSA()`/`preloadHistory()`
  already use. Added an E2E test that seeds IndexedDB in `sDB()`'s exact on-disk shape
  and verifies the tab renders it without throwing.

### Added
- **Real shelter data for Jerusalem and Haifa**, alongside the existing Tel Aviv feed —
  Jerusalem's open-data GeoJSON (~215 shelters, shelter number only — no address in the
  source) and Haifa's (~276 records, real street address + type, the richest of the
  three). Every shelter marker's popup now also has Waze/Google Maps navigation links.
  Investigated Beer Sheva (real ArcGIS Hub catalog entry, but its endpoint didn't
  respond — likely geo-restricted), Rishon LeZion and Petah Tikva (confirmed: no open
  shelter GIS layer for either, only static PDFs).
- **History timeline replay** — a "▶ הפעל" control on the History tab flies the map
  through the currently-filtered list in chronological order, one alert at a time.
- **Optional admin 2FA** (`ADMIN_TOTP_SECRET`) — RFC 6238 TOTP implemented with Node's
  built-in `crypto`, no new dependency. When set, `/admin` and `/metrics` require
  `ADMIN_PASS` + a live 6-digit authenticator code. Every auth attempt is now logged to
  `logs/admin-audit.log`.
- **Client-side error reporting** (`POST /api/client-error`) — `window.onerror`/
  `unhandledrejection` report to a small rotated log file, capped at 5 reports per page
  load. Not a full error-tracking service, just enough visibility without waiting for a
  bug report.
- GeoJSON and KML export on the Stats tab, alongside the existing CSV/JSON (both skip
  `noLoc:true` alerts, since a point geometry can't be fabricated for an unlocated city).
- Configurable automatic history retention (unlimited by default, or 30/90/180/365 days).
- Real `offset` pagination on `/api/history`, alongside the existing `limit`.
- First-ever visit with no `?lang=`/saved preference now guesses the UI language from
  `navigator.languages` before falling back to Hebrew. `isRTL()`/`RTL_LANGS` extracted
  into `lib.js` (was inline in `index.html`); `test.js` now actually verifies every
  language shares the same key set + a `LANG_META` + `TTS_LOCALE` entry.
- App icon badge (`navigator.setAppBadge`) showing the active-alert count; a dismissible
  install hint for iOS/iPadOS Safari, which never fires `beforeinstallprompt`.
- **A real-browser E2E test suite** (`test-e2e.js`, Playwright via the system Chrome
  install — no bundled-browser download) covering concrete UI regressions from past
  releases that pure unit/integration tests can't see.
- `.github/FUNDING.yml` (Ko-fi/Buy Me a Coffee/Patreon) and GitHub repo topics.
- A Mermaid architecture diagram in the README/CLAUDE.md/AGENTS.md.
- A per-version release banner generator (`scripts/release-banner.mjs`) — every future
  release gets a branded logo image alongside the app screenshot.

## [1.5.0]

### Changed
- **Replaced the single Patreon donation link with three donation options** — Ko-fi,
  Buy Me a Coffee, and a new Patreon account — shown as a row of buttons everywhere the
  donate card/mini used to show one. The old Patreon URL (`patreon.com/cw/MrIdan`) has
  been removed from the app, README, and docs.
- README now includes a screenshot of the app; going forward, new GitHub releases include
  one too.

## [1.4.1]

### Fixed
- **Critical: shelter name labels smeared into an illegible mess when zooming.** Shelter
  markers had a permanent always-visible text label in addition to their click popup; that
  was tolerable with ~34 sparse illustrative points but with ~374 real, densely-packed Tel
  Aviv shelters (added in 1.4.0) the labels overlapped into unreadable smears at most zoom
  levels. Removed the permanent label — the name is still shown via the existing click popup.
- **Mobile bottom nav: only the Alerts button showed a visible name.** `.mn-i` (the flex
  container holding all 6 nav buttons) had no explicit width; once `.mn` itself became a flex
  container at mobile widths, `.mn-i` shrank to fit its content instead of spanning the bar,
  squeezing all 6 buttons into a ~160px sliver instead of splitting the full width evenly —
  looking like most of them had no label. Added `width:100%` to `.mn-i`.
- **Dropdown menus were unreadable in dark mode** (light text on a light background). Native
  `<option>` popups don't automatically inherit a `<select>`'s custom background/color — added
  explicit `option` styling using the same theme variables.

### Added
- Autocomplete on the city search field via a shared `<datalist>`, so typing e.g. "תל"
  suggests "תל אביב" instead of relying purely on the substring filter or the separate
  browse-dropdown added in 1.4.0.

## [1.4.0]

### Fixed
- **City search input (`#fQ`/`#hQ`) kicked focus out of the field after one keystroke.**
  `renderSB()`/`renderHistoryTab()` fully replace `#sbC`'s innerHTML — including the input
  itself — on every filter change, so the DOM node the user was typing into was destroyed
  and recreated each time. Both now capture focus + cursor position before re-rendering and
  restore them after. `renderHistoryTab()` also skips its loading skeleton on refilters
  (only shown on first paint) and guards against a slower request overwriting a newer one.
- **Switching away to another browser tab and back reset the view to the Alerts tab**,
  discarding whatever tab (Stats/History/Updates/About) the user had actually been on.
  Caused by the 1.2.0 visibility-restore fix calling `renderSB()` unconditionally; `updUI()`
  now goes through `refreshCurrentTab()`, which only repaints the tab that's actually active.
- **Most tab and map-toolbar icons had no visible name on hover.** Only the Alerts tab had
  a text label; every other tab and every map-control button (home, locate, refresh, heatmap,
  cluster, shelters, satellite, clear) had `aria-label` for screen readers but no `title`, so
  hovering with a mouse showed nothing. Added matching `title` attributes throughout, plus
  `aria-label`/`tabindex` on the previously-unlabeled, unfocusable tab elements.

### Added
- **Satellite place-name labels.** Esri World Imagery (added in 1.3.0) has no text of its
  own; a free companion Esri overlay (place/road/border labels) can now be toggled on top of
  it via a new 🏷️ button that appears only while satellite mode is active.
- **Real Tel Aviv-Yafo shelter data.** Re-investigated shelter-data availability: the
  national data.gov.il catalog still has no open shelter dataset, but Tel Aviv-Yafo
  municipality publishes its own public GIS layer (~374 shelters with real addresses and
  fitness status). The server now proxies and caches it (`GET /api/shelters/tel-aviv`,
  refreshed at most daily) and the client merges it in automatically — replacing the two
  generic illustrative Tel Aviv points — whenever a deployer hasn't set their own
  `SHELTERS_URL`. Every other city remains explicitly illustrative; this doesn't change.
- A scrollable city picker (`<select>` listing every known city) next to the free-text
  search, for jumping the map straight to a city without typing.

## [1.3.0]

### Added
- **Rebranded to "Tzafir" (צפיר)** — the project's display name, PWA manifest,
  page title, and `package.json` (npm name: `tzafir`, formerly `israel-alert-map`).
  The GitHub repo itself is intentionally left as-is (`RedAlert`).
- **10 additional languages**: Amharic, Tigrinya, Thai, Tagalog, Ukrainian, French,
  Spanish, Romanian, Hindi, and Chinese — chosen for real communities in Israel
  (recent olim, foreign workers, and asylum seekers), bringing the total to 14.
  All languages share an identical key set. Amharic/Tigrinya translations are
  best-effort (lower-resource languages) and would benefit from native-speaker
  review before being relied on operationally. The language `<select>` is now
  generated dynamically from `lib.js`'s new `LANG_META` export instead of being
  hand-edited in `index.html`.
- **History tab** — a dedicated view backed by the full IndexedDB history (not
  just the capped in-memory list), with its own date range (today / yesterday /
  week / month / all) and city search.
- **Search by city** — a text filter alongside the existing region/type/time
  filters on the Alerts tab.
- **Updates tab** — an in-app changelog (mirroring this file) plus a one-time
  "what's new" popup shown to returning visitors after a version bump.
- **Satellite map layer** — a free toggle (Esri World Imagery, no API key)
  alongside the existing light/dark basemap, keeping the project's zero-key
  philosophy intact. (Real Google Maps was considered but requires a
  user-supplied API key + billing account, so it was intentionally not used.)
- **Digital clock** with seconds in the header (24h format).
- **Discord webhook** (`DISCORD_WEBHOOK_URL`) — posts an embed to a Discord
  channel for every new real alert batch, mirroring the existing health-webhook
  POST mechanics. No SDK; plain HTTPS POST, entirely optional.
- Patreon donation link now appears in every tab/menu (Alerts, Stats, History,
  Updates, and the Settings dialog footer), not just the About tab.

### Fixed
- **TTS announcer only ever read the last city in a multi-city alert batch.**
  `speak()` was called once per new alert inside a loop, and each call started
  by cancelling the in-progress utterance — so a burst of several simultaneous
  cities meant only the final one was ever audible. It now collects every new
  city in a batch and speaks them together in a single utterance.

## [1.2.0]

### Fixed
- **Connection indicator blinked forever, even when stably connected.** The status
  badge reused the same CSS class for both "connecting" and "connected" states, and
  both triggered an infinite pulse animation. The pulsing dot now only appears while
  genuinely connecting/reconnecting; once the SSE stream is confirmed open, the dot
  is steady.
- **The red alert banner kept blinking after the demo/test button was stopped.**
  Pressing stop only halted *scheduling new* demo alerts — alerts already created
  each had their own independent 90-second decay timer, so the banner (and the
  status-badge red pulse) could keep animating for up to 90 more seconds after
  "stop" was pressed. Stopping (or naturally finishing) the demo now immediately
  deactivates every demo-created alert.
- **Root cause behind stale/stuck UI in backgrounded tabs.** All DOM updates
  (banner, badge, alert list) were funneled through `requestAnimationFrame`, which
  browsers throttle or pause while a tab is hidden/backgrounded/minimized. If state
  changed while the tab wasn't visible (an alert ending, a demo being stopped), the
  DOM could stay stuck showing the old (blinking) state until something else forced
  a repaint. The app now forces a full UI resync the moment the tab becomes visible
  again, so nothing can be left showing a stale animated state.

### Added
- Pull-to-refresh gesture on the mobile bottom sheet (touch-only; wired to the
  existing manual-refresh action; respects `prefers-reduced-motion`).
- `CONTRIBUTING.md`, GitHub issue templates (bug report / feature request), and a
  pull request template.
- This changelog.

### Changed
- Expanded the illustrative default shelter samples from 12 to ~34, spanning all
  major regions, each explicitly labeled "(לדוגמה)" (example). Verified directly
  against data.gov.il's own API that no open, queryable public-shelter dataset
  exists there (0 results) — the defaults were always illustrative, and are now
  documented as such rather than implied to be authoritative. `SHELTERS_URL`
  remains the documented path for wiring up a real municipal shelter feed.

## [1.1.0]

### Added
- Fly.io deployment: `fly.toml` + `.github/workflows/deploy.yml` (auto-deploy on
  push to `main`, with a pre-deploy test gate and a post-deploy health smoke check).
- `lib.js` — single source of truth (UMD) for static data (`CITIES`, `LN`, `TM`,
  `RS`, `SHELTERS_DEFAULT`) and pure functions (`escapeHtml`, `formatShelter`,
  `shelterClass`, `distanceKm`, `isDND`, `normalizeCity`, `fuzzyMatch`). Loaded
  synchronously by the browser client and `require()`-d directly by `test.js` —
  eliminating a hand-maintained duplicate copy of these functions in the test file.
  Rewrote `test.js` on Node's built-in `node:test` runner.
- Server: alert history now snapshotted to disk (`.store-snapshot.json`, debounced
  writes + flush on `SIGTERM`) so a restart or redeploy no longer loses history.
- Server: detects when OREF's response shape becomes unrecognized 20 times in a row
  (possible upstream format change) and fires the health webhook instead of failing
  silently.
- Server: multi-URL fallback chain (`FALLBACK_ALERT_URLS`), OREF proxy caching for
  `/api/oref/*` (prevents accidental hammering of the upstream endpoint), bounded
  route-metrics map, debounced async subscriber persistence, exponential backoff on
  repeated OREF failures, `/api/v1/*` API versioning alias, and an OpenAPI 3.0.3 spec
  served at `/api/spec`.
- Client: Web Push subscription is now actually wired up end-to-end (VAPID subscribe
  + favorite-city/DND-aware filtering on the server) — previously the server-side
  Web Push machinery existed but the client never called it.
- Client: Wake Lock while an alert is active, per-alert-type vibration/sound
  profiles, a temporary snooze control, a confirmation prompt before clearing
  history, keyboard shortcuts, focus trap + `aria-modal` on the settings dialog,
  and offline caching of the Leaflet basemap tiles in the service worker.
- `SECURITY.md` (vulnerability disclosure, hardening checklist, intentional-design
  notes) and a bilingual Patreon donation card in the About panel.
- `SHELTERS_URL` environment variable to point the shelters layer at a real feed.

### Fixed
- **Alerts for cities without known coordinates were placed at a random point near
  the center of Israel** instead of being clearly marked as unlocated — misleading
  on a safety-oriented map. Such alerts now carry `noLoc: true`, are never given a
  map marker, and are labeled "unknown location" in the alert list.
- `/api/health` field names were inconsistent with what the test suite (and some
  integrations) expected (`uptime_s` → `uptime_seconds`, etc.).
- An OREF response of `200 OK` with an empty body (meaning: no active alerts) was
  miscounted as a failure, occasionally triggering a spurious fallback switch.
- Admin password no longer defaults to a hardcoded value (`admin123` / `changeme`);
  if `ADMIN_PASS` is unset, a strong random password is generated at boot and
  printed once to the logs.

## [1.0.0] — Initial release

- Node.js proxy server (zero core dependencies) + a monolithic HTML client
  displaying real-time Israeli Home Front Command (Pikud HaOref) alerts on a
  Leaflet map.
- Server-Sent Events streaming, REST API, optional Web Push, optional Telegram
  bot, PWA (installable, offline shell, service worker), 4-language i18n
  (he/en/ar/ru), Docker + docker-compose, admin dashboard with Basic auth,
  health-check webhook, rate limiting, and file-based alert logging with rotation.

[Unreleased]: https://github.com/solvaris-studio/RedAlert/compare/v1.6.1...HEAD
[1.6.1]: https://github.com/solvaris-studio/RedAlert/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/solvaris-studio/RedAlert/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/solvaris-studio/RedAlert/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/solvaris-studio/RedAlert/releases/tag/v1.0.0
