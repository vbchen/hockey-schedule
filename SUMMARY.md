# Project changelog

## 2026-12-29
- Default league is now the Winter 2027 D Division (`ocsportsplex/4761`).
- Fixed the date sweep dropping evening games on each window's last day, and
  a saved playoff cutoff carrying over when a different league is loaded.
- Browser tests moved to port 8791 (8765 is used by another project).

## 2026-08-20
- Resolve DaySmart resource ids to real names ("Orange County Sportsplex:
  Ice Rink" instead of "Resource 1"): events queries now pass
  include=resource.facility and mergeResourceNames() builds the id → name
  map from the JSON:API included data, accumulating across the primary
  query and all sweep pages. Shows up in CSV/BenchApp exports and planner
  slot locations.

## 2026-08-20
- BenchApp export rebuilt against the REAL template (user downloaded it
  from the import page): title row "Schedule Template", blank row, header
  on row 3, data from row 4; dates zero-padded DD/MM/YYYY; times with
  unpadded hour ("9:00 PM"); LF endings; minimal quoting. Button back to
  CSV ("BenchApp CSV"); the xlsx writer stays in logic.js as a fallback.

## 2026-08-20
- BenchApp export switched from CSV to a real .xlsx (BenchApp's CSV path
  kept hanging on "Preparing import data..." regardless of format tweaks).
  Added a dependency-free xlsx writer in logic.js: stored-entry ZIP with
  CRC32 + minimal SpreadsheetML using inline strings; validated with
  zipfile/unzip and XML well-formedness checks. buildBenchAppRows now
  feeds both buildBenchAppCsv (kept) and buildBenchAppXlsx (used by the
  button, now labeled "BenchApp XLSX").

## 2026-08-20
- BenchApp export now byte-matches the output style of a converter proven
  against the current importer (snoking-to-benchapp-csv): dates D/M/YYYY
  without leading zeros, times hh:mm AM/PM with leading zero, every data
  field quoted, \n line endings. (Import had parsed 13 events but hung on
  "Preparing import data..." with padded DD/MM/YYYY and minimal quoting.)

## 2026-08-20
- BenchApp export date format fixed to DD/MM/YYYY — the current BenchApp
  template requires it; the old 2015 xls template's "Tue, Jan 19, 2014"
  format is rejected by today's importer.

## 2026-08-20
- Added BenchApp-format CSV export (buildBenchAppCsv): official template
  columns (Type/Game Type/Away/Home/Date/Time "6:30 PM"/
  Duration 1:30/Location), REGULAR/PLAYOFF from isPlayoff. New team dropdown
  next to the button filters to one team's games, since BenchApp imports are
  per-team and match team names exactly.

## 2026-08-18
- Fix missing tail-of-season games: DaySmart's filter[league_id] events
  query silently omits some events (Fall 2026 D: everything after Nov 16,
  including 3 team-assigned games on Nov 19 and 11 playoff slots, despite
  all carrying league_id 4532 and publish=true; the dash site's own OR-query
  has the same gap). fetchLeague now also sweeps the season in 14-day
  date-window queries (filter[start__gte/lte], which do return them) and
  merges by event id, keeping events matched by league_id or team ids
  (eventMatchesLeague). Sweep stops after 2 empty windows past the last
  known game; a sweep failure falls back to the primary query.

## 2026-08-18
- Default league on first visit is now the Fall 2026 D Division
  (`ocsportsplex/4532`, was Summer's 4356). Existing visitors keep their
  cached league.

## 2026-08-18
- Playoff flags are now visible and correctable: the schedule table's kind
  pill is a click-to-toggle (auto → manual override → auto, dashed border +
  ✎ when overridden, "(API)" tag when the flag came from DaySmart's data),
  and Games per team notes how many playoff games are excluded from counts.
  Overrides persist in localStorage and survive Reset. Motivated by a
  mislabeled mid-season game in the Fall 2026 D league API data.
- CSV export: neutralize leading =, +, -, @ in text fields (spreadsheet
  formula injection guard).

## 2026-08-18
- Added "Export CSV" button to the schedule panel: downloads the loaded
  schedule (sorted chronologically, RFC 4180 quoting, regular/playoff kind
  column) for hand-entry or bulk import into DaySmart.

## 2026-05-04
- Plan mode: added "Import from DaySmart league" — pulls teams, season
  window, and game slots from a league URL/ref and pre-populates the
  planner. Lets you generate matchups for a league whose slots are
  published but whose team assignments aren't (e.g. Over-40). Required
  extending `fetchLeague()` to also return raw slots (kept the analyze
  filter that drops unassigned games). Added a balance hint near the
  season-window inputs that, given current teams + regular slots,
  computes the highest target where every team plays the same number
  of games and warns when slots aren't a multiple of teams ÷ 2.

## 2026-05-04
- Added team color entries for the C league (6 teams) and Over-40 league
  (5 teams) in `TEAM_STYLE`. C league colors taken from the DaySmart API
  `color` field (jersey colors); Over-40 has nulls in the API so colors
  were chosen to match the literal team names (Blue/Green/Red/White/Yellow).

## 2026-05-04
- Added a strict Content-Security-Policy meta tag: `default-src 'none'`,
  `script-src 'self'`, `style-src 'self' 'unsafe-inline'` (existing
  `<style>` block), `connect-src https://api.daysmartrecreation.com`,
  `base-uri 'none'`, `form-action 'none'`. Required extracting the inline
  `<script type="module">` body (~1150 lines) out to `src/app.js` since
  CSP blocks inline scripts.

## 2026-05-04
- Expanded `usHolidays` to year-round coverage (12 → 19 entries). Added
  Memorial Day (last Mon of May), Juneteenth, Independence Day,
  Valentine's Day, St. Patrick's Day, Mother's Day, Father's Day, and
  Easter via the Anonymous Gregorian Computus — all algorithmic, no new
  deps. Sunday holidays matter for leagues that play Sundays. Test
  count: vitest 94 → 96.

## 2026-05-04
- Auto-load the D league (`ocsportsplex/4356`) on first visit when there's
  no cached data, so a fresh page no longer requires pasting the URL.
  Clear button still wipes to an empty state for analyzing other leagues.

## 2026-05-03
- Plan-mode polish: renamed the games-per-team input to "Regular-season
  games per team" (with a tooltip + footnote) so it's clear playoffs
  aren't counted; deleting a row from the expanded slot list no longer
  jumps the scroll position back to the top.

## 2026-05-03
- Calendar now highlights US holidays observed in the hockey season window
  (Labor Day → Presidents' Day, plus Halloween / Christmas Eve / NYE / Black
  Friday). New `usHolidays`, `holidaysInRange`, `holidayMap`, and
  `holidayWeekMap` exports in `logic.js`. In plan mode, slot list rows
  display a tag for same-day holidays and a "X week" tag for any other slot
  that falls in the same Mon–Sun week. Generator no longer assigns matchups
  to slots on/after the playoff cutoff (and the polish loop runs with
  `includePlayoffs=false`); UI validation accordingly counts only
  regular-season slots when checking whether the games-per-team target fits.
  Slot-list count display now shows `"X regular + Y playoff"` when a cutoff
  is set. Test counts: vitest 86 → 93.

## 2026-05-03
- Added "Plan new season" mode alongside the existing analyzer. Top-of-page
  toggle switches between loading an existing schedule (URL/paste) and a
  planner panel that takes teams, season window, recurring weekly slot
  pattern (with per-row Every / Odd / Even frequency to support the
  alternating-Monday case), and target games-per-team. The planner expands
  the pattern to a flat slot list the user can edit (bye weeks, time shifts)
  before generating. Generation uses a circle-method round-robin
  (`generateMatchups`) and a greedy slot-assignment + `suggestSwaps` polish
  loop (`generateSchedule`) so the output flows straight into the existing
  dashboard, calendar, heatmap, and swap-list. New pure functions:
  `expandSlotPattern`, `generateMatchups`, `generateSchedule`. State now
  persists `mode` and `planConfig` via localStorage. Switched
  `playwright.config.js` from port 8000 → 8765 (8000 is in use locally).
  Test counts: vitest 69 → 86, Playwright 9 → 10.

## 2026-05-03
- Extracted `parseInputRef` into `src/logic.js` (now takes `defaultCompany`
  as an explicit parameter instead of reading `state.source?.company`).
  Added Playwright coverage for the swap apply/undo flow. Scoped Vitest
  to `tests/**/*.test.js` via `vitest.config.js` so it no longer tries
  to collect Playwright specs. Test counts: vitest 60 → 69, Playwright 7 → 9.

## 2026-05-03
- Added a thin Playwright smoke-test layer (`e2e/smoke.spec.js`, 7 tests,
  ~2s headless Chromium) to catch UI regressions that unit tests can't —
  mainly "did a panel disappear?" Driven through the paste-import path
  with a generated fixture so there's no network dependency. Run via
  `npm run e2e` (separate from `npm test`). Requires a one-time
  `npx playwright install chromium`.

## 2026-05-03
- Extracted the remaining testable logic (`formatTime24`, `formatSlotKey`,
  `applyPlayoffCutoff`, `finalizeGames`, `parsePastedText`, `swapCutoffDate`,
  `suggestSwaps`) into `src/logic.js`. Where these functions previously read
  `state.timeFormat` or `state.playoffCutoff` directly, they now take the
  value as an explicit parameter; call sites in `index.html` were updated
  to pass it. Test count: 39 → 60.

## 2026-05-03
- Added unit-testing pilot. Extracted pure logic from `index.html` into
  `src/logic.js` as an ES module (date/slot helpers, serializers,
  `analyze`, `swapDates`, `hasTeamConflict`, etc.). `index.html`'s
  `<script>` is now `type="module"` and imports them. Added Vitest with
  39 tests in `tests/logic.test.js`. Local dev now needs an HTTP
  server (e.g. `python3 -m http.server`) instead of opening the file
  via `file://`; GitHub Pages is unaffected.

## 2026-05-03
- Swap engine: reject any swap that puts a team in two games on the same
  calendar day (was previously only checking same exact timestamp). Added
  W_WEEK ×3 penalty term (squared deviation from 1 game/team/week) to
  prefer one-per-week schedules.
- Swap UI: applied swaps stay visible at the top of the list with a green
  "Applied" badge and per-swap Undo button. Moved games are highlighted on
  the calendar with a green dashed border and a ↻ glyph.

## 2026-05-02
- Tuned penalty weights: home/away ×2 → ×1 (less critical for the D league),
  Monday-share ×2 → ×3 (Monday avoidance matters more in practice).

## 2026-05-02
- Added head-to-head matchup matrix and Monday-games-per-team panels.
  Both feed into the penalty function (matchup variance ×3, Monday-share ×2).
- Reworked swap suggestions: weekday-prefixed long dates, team color chips,
  explicit from→to slot pills, side-by-side now/after preview cell per slot,
  green highlighting of penalty terms that decreased.
- Swap engine now skips games in the current and upcoming Mon–Sun weeks
  (cutoff = start of the Monday after next, local time).

## 2026-05-02
- Added 12h/24h time format toggle. Affects schedule slot column,
  exact-view heatmap header, and calendar time chip. Default is 12h.
- Changed default "late game" threshold from 10:30pm to 10:00pm.

## 2026-05-02
- Initial commit. Standalone HTML+JS hockey schedule analyzer for TAHL D Division.
  Pulls live schedule from DaySmart Recreation public API (CORS-open), visualizes it
  as a colored monthly calendar, and runs fairness analysis (game count, home/away,
  early/middle/late slot distribution, same-matchup back-to-back). Suggests minimum
  single-swap fixes that improve fairness, with apply/reset and localStorage caching.
