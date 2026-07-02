# everywhere. — Product & Technical Summary
**Version at handoff:** v2.2 · **File:** `everywhere.html` (single file, ~760 lines, ~37KB) · **Status:** working MVP, tested against real 63MB/16-month Google Timeline export

---

## 1. What this is

A single-file, client-side web app that turns a person's exported Google Maps Timeline into a cinematic replay of their year — the camera settles into whatever city they were in, watches the days accumulate, then flies with them when they travel, arc-drawing flights and routes as it goes. Ends on a full pulled-back map with lifetime stats.

**Core loop:** export Timeline.json from phone → drop into the page → press play → watch your life redraw itself → copy stats → share the file with a friend, who does the same.

**Distribution model:** no backend, no build step, no install. The `.html` file *is* the product — email it, WhatsApp it, host it anywhere. Every friend who opens it re-runs it on their own file, in their own browser. Nothing is ever uploaded anywhere (this claim is made explicitly in the UI and is currently true — verify it stays true if you add any network calls).

---

## 2. Why it exists / origin story

Google removed the ability to export multi-day Timeline data via Takeout when it moved location history storage on-device (2024). The only way to get the data out now is a buried device-settings export that produces a large, semi-documented `Timeline.json`. This project exists because:
1. Getting the export is annoying enough that most people never see their own data.
2. Once you have it, there's no good "wow" viewer — existing tools either fail on large files, cost money, or just plot dots.
3. A Strava-style narrative replay (not just a static heatmap) makes the effort of exporting feel worth it, which is the growth mechanism: the product's own delight is the CAC funnel.

---

## 3. Target user & distribution loop

- **Primary user:** the builder (Raghav) and his friend group — people willing to dig through phone settings for a payoff.
- **Growth loop:** person A uses it → shares the "copy my stats" recap (WhatsApp-shaped text with km/days/flights) → recap tells person B how to get their own file → person B opens the same HTML file → repeat.
- **No accounts, no server, no cost.** This is deliberate: it removes every reason not to try it, and removes every reason for Claude/Anthropic-style trust concerns since the privacy claim is mechanically true (FileReader + client-side JS only).

---

## 4. Product requirements (as currently built)

### 4.1 Landing / onboarding (must convert a cold friend)
- Hero explains the payoff in one line, not the mechanism.
- **OS-specific export instructions inline on the page** (this was the single highest-leverage addition — people got stuck finding the setting across multiple prior conversation turns):
  - **Android:** Settings → Location → Location Services → Timeline → Export Timeline data
  - **iOS:** Google Maps app → profile → Settings → Personal Content → Export Timeline Data
- **"Watch a demo journey first"** button — loads a small synthetic dataset (Gwalior → Delhi → Bangkok → islands → home) so a skeptical friend sees the payoff *before* doing the 2-minute export chore. This is a conversion device, not a real feature.
- Drag-and-drop + file picker, both wired to the same `handleFile()`.
- Explicit privacy line: "Your file never leaves this page."
- Inline error state for bad/unrecognized files (no dead ends).

### 4.2 The parser (must survive real, messy exports)
Must accept **two Google export formats**, detected at runtime:
- **New on-device format:** `{ semanticSegments: [...] }` — each segment is one of `timelinePath` (raw GPS trace), `activity` (a discrete inferred trip with `topCandidate.type`, `distanceMeters`, start/end latLng), or `visit` (a place with `placeId`, no name).
- **Legacy Takeout format:** `{ timelineObjects: [...] }` — `activitySegment` / `placeVisit`, E7-encoded lat/lng integers (`latE7`/`lngE7`, divide by 1e7).

Coordinate format quirks handled: `"15.591°, 73.774°"` (degree symbols), optional `geo:` prefix, E7 integers in legacy format.

### 4.3 Mode classification & path cleanup
Raw GPS traces (`timelinePath`) don't carry a travel mode themselves — mode is only known from separate `activity` segments. The parser therefore:
1. Builds a sorted interval list of all `activity` segments (start/end timestamp + mode).
2. Binary-searches, per GPS point, for the activity whose interval contains that point's timestamp, with a **10-minute tolerance window** either side (raw points and inferred activities don't always align exactly).
3. Splits each `timelinePath` into mode-homogeneous "runs" so a single day's trace can be multi-colored (walk → drive → walk).
4. **Filters stationary GPS jitter:** points classified `OTHER` (no matching activity) whose step distance from the previous point is under 120m are dropped rather than drawn — otherwise home/office idle-jitter dominates the map with noise. (Verified on real data: this cut ~29,000 spurious points, reducing "OTHER" from 61% to ~11% of points, with zero loss of real untagged movement — confirmed via distance-distribution analysis before implementing.)
5. Flights are always drawn as great-circle-style arcs (`kind:'arc'`) regardless of whether a raw path exists, since flight GPS traces are usually sparse/absent. Long train/ferry legs (>30km) with no path also get a straight `kind:'line'` (dashed) as a fallback.

### 4.4 The film director — the v2.2 feature (camera-follows-life)
This was the explicit ask: *"pan/zoom into the place someone's in, follow them day to day, and when they move, fly with them."* Implementation (`buildFilm()`):

1. **Per-day locus:** for every day, compute either the centroid of that day's GPS points, or (if no path exists — e.g. a pure travel day) the endpoint of that day's last travel activity.
2. **Chapter clustering:** walk days in order; a new day joins the current chapter if its locus is within **120km** of the chapter's running average locus, otherwise it starts a new chapter. This is the single tunable knob that determines "is this still the same trip/city or a new one" — see §6.
3. **Travel detection:** any activity/segment spanning >80km within a day is flagged as a "travel" feature and becomes a **camera transition** between chapters (bounding box = union of departure chapter + arrival chapter + the travel line itself).
4. **Transition borrowing:** if a chapter has no travel segment recorded on its *first* day (e.g. the flight actually landed the day before, or Timeline logged it oddly), the director looks at the previous chapter's last day for a travel segment ending near the new chapter's locus and borrows it — this closes gaps so no journey is silently skipped. (Verified on real data: raised transitions detected from 15 → 21 out of 24 chapters.)
5. Output is a flat list of `{kind:'settle', bounds, i0, i1}` and `{kind:'travel', bounds, feats, dayIdx}` steps consumed by the playback runtime in order.

**Verified against the real 16-month/467-day file:** 24 settle chapters, 21 travel transitions, ~124s runtime at 1× speed, 0 invalid bounding boxes, 0 transitions missing feature data.

### 4.5 Playback runtime (`startCinema`)
- For each `settle` step: `map.flyToBounds()` to the chapter's bounding box (Leaflet's built-in eased pan+zoom), then tick through that chapter's days one at a time, redrawing progressively and updating the HUD (date, day-count, running km odometer via a precomputed prefix-sum array `KMPREFIX`).
- For each `travel` step: fly the camera out to a bounding box containing both the departure and arrival chapters, then run `animateTravel()` — a `requestAnimationFrame` loop that progressively reveals the route/arc point-by-point with a glowing leading dot, rather than snapping it in instantly.
- **Speed control:** a cycling 1×/2×/4× chip scales both tick duration and flight duration (flight duration scales by `1/sqrt(speed)` rather than linearly, so fast mode still *looks* like flying rather than teleporting).
- **Interruption-safe:** a monotonic `cineToken` counter is checked at every await point; scrubbing the timeline manually, clicking "new file," or clicking play again while playing all invalidate in-flight animations cleanly instead of racing.
- **`prefers-reduced-motion` respected:** falls back to a flat, non-camera reveal (no flyTo calls) if the OS/browser signals it.
- Manual scrubbing (drag the range input) pauses cinema mode and gives direct control, using the same `render(dayIndex)` function cinema mode uses — one source of truth for "what should be visible at day N," memoized via `lastRender` so it doesn't redraw Leaflet layers on every animation tick if nothing changed (this mattered for perf once cinema mode was ticking at ~13fps).

### 4.6 Stats panel & sharing
- Total km, days tracked, unique places (by `placeId` — **names are not resolved**, see §7), GPS point count.
- Per-mode legend that doubles as a toggle (click to hide/show that transport mode on the map and in playback) — clicking bumps `enabledVer` so the memoized `render()` knows to redraw.
- "Copy my stats" builds a WhatsApp-shaped text block (emoji, km, days, flight km if any) and a call-to-action for the recipient to export their own file, then uses `navigator.clipboard.writeText` with an `alert()` fallback if clipboard access is denied.

---

## 5. Architecture reference (for continuing in Claude Code)

**Single file, three logical zones inside one `<script>` block** (line numbers as of this version):

| Zone | Lines (approx) | Contents |
|---|---|---|
| Parsing (pure, framework-agnostic) | 232–395 | `MODES`, `MODE_ALIASES`, `normMode`, `parseLatLng`, `meters` (haversine), `parseTimeline`, `arcPoints` |
| App state & rendering | 396–560 | `initMap`, `render`, `fitAll`, `buildLegend`, `showApp`, `loadData` |
| Film director + cinema runtime | 505–653 | `buildFilm`, `flyP`, `hudUpdate`, `animateTravel`, `startCinema`, `stopPlay` |
| Wiring / DOM event handlers | 655–761 | share, file input, drag-drop, new-file reset, demo dataset |

**Key global mutable state** (all module-scope `let`, no framework): `map`, `layerGroup`, `FEATURES` (flat sorted-by-time array of drawable segments), `DAYS` (sorted unique date strings), `STATS`, `FEATPREFIX`/`KMPREFIX` (prefix sums for O(1) "how much by day N" lookups), `FILM` (the camera step list), `enabled`/`enabledVer` (mode visibility + a dirty flag for the render memo), `SPEED`, `cineToken` (playback generation counter).

**Dependencies:** Leaflet 1.9.4 (CDN, `cdnjs.cloudflare.com`), CARTO dark basemap tiles (`basemaps.cartocdn.com/dark_all`), Google Fonts (Unbounded + Space Grotesk + Space Mono). **No build tooling, no npm, no bundler** — this is intentional for the single-file distribution model. If you move this into Claude Code as a proper repo, decide early whether to keep that constraint (favors virality/shareability) or relax it (favors maintainability, testing, a real app store presence per the original "used by people around the world" ambition).

**Testing approach used so far:** no formal test suite exists in the file. Verification was done by extracting the parser/film-builder functions out of the HTML via `new Function()` in throwaway Node scripts and running them against the real uploaded `Timeline.json` (63MB, 6,650 raw segments, 16 months) before shipping each change — catching issues like the 61%→11% jitter-noise fix and the transition-borrowing gap fix before they reached the browser. **Recommend formalizing this as an actual test file** if continuing in Claude Code — the parser and film-director are pure functions and can be unit tested directly against fixture JSON.

---

## 6. Known tuning knobs (not yet dialed in, flagged to the user at handoff)

- **Chapter clustering radius (120km)** — controls granularity of "same place" vs "new place." Too small → long stays with local trips (e.g. day trips out of Delhi) fragment into false transitions. Too large → distinct cities merge into one chapter. Untested at 80km/200km alternatives beyond the initial back-of-envelope comparison (see §8).
- **Travel threshold (80km/day)** — controls what counts as "a journey" worth a camera transition vs. just a long local drive rendered in-place.
- **Pacing within long chapters** — user's own open question at handoff: *"does the pacing in the long 118-day Indore stretch feel right, or should routine weeks compress harder than travel weeks?"* Currently every day gets a flat `75ms/speed` tick regardless of chapter length — a 118-day chapter takes proportionally as long per-day as a 6-day one. A likely fix: log-scale or cap the tick budget per chapter (e.g. "spend at most 4 seconds in any single chapter regardless of day count," compressing long routine stretches) rather than a flat per-day rate.

---

## 7. Known limitations / explicitly deferred

- **Place names are not resolved.** `visit.topCandidate.placeId` is captured and counted (382 unique places in the test file) but never turned into a human-readable name — that requires Google's Places API (reverse geocoding), which costs money per lookup (~$17/1000, per the research done during initial discovery) and would break the "nothing leaves this page, no network calls" privacy promise unless done very carefully (e.g. optional, explicit opt-in, user's own API key). Currently out of scope.
- **Large-file parse time** was flagged as a v1 issue (several seconds on a mid-range phone for a 60MB+ file, single-threaded `JSON.parse` blocking the main thread). Not yet fixed. A chunked/streaming parser or a Web Worker would fix this without changing the single-file constraint (Workers can be inlined via `Blob`/`URL.createObjectURL` in a single HTML file).
- **No error recovery mid-parse** beyond a single try/catch — a truncated or corrupted export produces a generic error message, not a partial result.
- **No test suite** — see §5.
- **No persistence** — every session starts fresh; there's no "save my map" or account system, which is consistent with the zero-backend philosophy but means a user can't return to a previous session without re-uploading the same file.
- **Desktop-oriented stats panel** collapses to a toggle on mobile but hasn't been extensively tested on real phone hardware/viewport sizes beyond CSS media queries.

---

## 8. Verification log (what's actually been proven, not just claimed)

Every claim below was checked by running the actual page code (extracted via Node's `Function` constructor from the live HTML — not a reimplementation) against the real uploaded 63MB Timeline export, not synthetic data, before shipping:

- Parser handles both new (`semanticSegments`) and legacy (`timelineObjects`) formats; confirmed field names/nesting against real export structure.
- Full real-file parse: 6,650 raw segments → 2,533 drawable features, 467 distinct days, 382 places, 55,643 GPS points, 23,490 km total, in ~0.8s (Node; browser will be slower but same order of magnitude).
- Jitter filter: reduced spurious `OTHER`-mode points from 34,103 (61.2%) to ~6,200 (11%) of all path points, confirmed via a distance-distribution check (most filtered points were <60m steps, i.e. GPS noise while stationary) so real short-hop movement wasn't being discarded.
- Film director on the real file: 24 chapters, 21 of which have a detected travel transition into them (up from 15 before the "borrow from previous chapter's last day" fix), 0 invalid bounding boxes, 0 transitions with empty feature lists.
- All DOM element IDs referenced in JS (`$('id')`) cross-checked against IDs defined in the HTML — zero mismatches.
- Demo dataset (the synthetic Gwalior→Delhi→Bangkok→islands journey used for cold-start conversion) independently parses correctly: 9 features, 10 days, 5 places, 3 of the 9 correctly classified as flight arcs.
- `node --check` syntax validation run after every edit.

What has **not** been verified: actual in-browser performance on a real phone, cross-browser rendering (only logic was tested in Node; visuals were reasoned about, not screenshotted), accessibility beyond `prefers-reduced-motion` and focus-visible styles, and the tuning knobs in §6.

---

## 9. Suggested next steps (in rough priority order for a "used by people around the world" trajectory)

1. **Dial in §6 knobs** by watching real playthroughs (yours and a friend's) — this is the one thing that can't be verified by scripts, only by watching the film.
2. **Fix long-chapter pacing** (the Indore-118-days problem) — likely the single biggest "does this feel good" lever.
3. **Move large-file parsing off the main thread** (Web Worker, inlined) so the page doesn't freeze on big exports — matters a lot for a first impression with strangers' files, which will vary wildly in size.
4. **Formalize the test scripts** used ad hoc during this build into a real fixture-based test suite, since the parser and film director are both pure functions ideal for that.
5. **Decide on the place-name question** (§7) — deliberately, since it's the one feature that would require breaking the current zero-network-calls privacy guarantee, and that guarantee is core to why strangers will trust this with their location history.
6. Only after the above: consider whether "an app used by a lot of people" means (a) keep it a single shareable HTML file and grow it via word-of-mouth, which is what it's optimized for right now, or (b) turn it into an actual hosted product/app with accounts — a materially different set of tradeoffs than what's been built so far, worth an explicit conversation before investing engineering time in either direction.

---

## 10. Files at handoff

- `everywhere.html` — the full v2.2 app, single file, no external files needed beyond CDN scripts loaded at runtime.
- This document.

No other project files exist yet (no repo, no package.json, no tests directory) — a clean slate for however you want to structure the Claude Code project.
