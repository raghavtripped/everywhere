# everywhere. — Follow-the-action settle camera (with mode toggle)

**Date:** 2026-07-02 · **File touched:** `index.html` only · **Status:** design approved, ready to implement

## 1. Problem

During cinema playback, ~80% of time is spent *inside* places ("settle" chapters), and the
camera is inert there. `startCinema`'s settle branch does exactly one `flyToBounds()` to the
chapter's whole bounding box, then holds the camera **completely static** while every day of
the chapter ticks in via `render(i)` in a loop.

Consequences:
- Long stays (the PRD's 118-day Indore chapter, §6/§9) = one zoom, then several seconds of a
  frozen map while dots accumulate. No motion, no interest.
- Framing fits the *entire* chapter (including day-trips), so playback often sits zoomed-out,
  watching tiny dots — not "granular."
- All camera interest lives only in the between-chapter travel flights.

## 2. Goal

Make the settle time engaging by having the camera **follow the day-to-day action** within a
chapter, at a tighter, adaptive zoom — while keeping the current behavior available so the two
can be compared and neither is lost.

## 3. Non-goals

- No change to the parser, stats, sharing, or the between-chapter travel flights /
  `animateTravel` reveal.
- No change to manual scrubbing, the finale pull-back, or `prefers-reduced-motion` (which keeps
  its existing flat, camera-free reveal — the follow camera only affects the animated path).
- No new dependencies; still a single zero-build `index.html`.

## 4. Design

### 4.1 Camera mode toggle
- New module global `CAMERA_MODE` = `'follow'` (default) | `'classic'`.
- New scrub-bar chip `#camBtn` (reusing the existing `.speed` chip style), next to the speed
  chip. Click cycles Follow ↔ Classic and updates its label (`◎ Follow` / `▦ Classic`).
- Read per settle-step, so toggling mid-film takes effect from the **next chapter** — lets the
  user A/B the same journey without restarting.
- `'classic'` reproduces the current settle behavior **byte-for-byte** (same `flyToBounds`,
  `maxZoom 13`, `75/SPEED` ms ticks, `0.8`/`1.3` fly durations). It is the old code, factored
  into `playSettleClassic()` unchanged.

### 4.2 Per-day view data (`buildFilm` addition)
`buildFilm` already computes, per day, a centroid (`sla/sln/n`) and bounding box (`bb`). Surface
it into a module global:

```
DAYVIEW[i] = { center: [lat,lng] | null, bb: [minLa,maxLa,minLn,maxLn] | null, hasActivity: bool }
```

`center` reuses the existing `locus[i]` (which already falls back to the previous day / last
travel endpoint), so pure "visit" days don't snap the camera to null coordinates.

### 4.3 Follow playback (`playSettleFollow`) — zoom driven by the SCALE of movement
The key idea (per user feedback): **the camera zooms to the scale of what changed**, not to
each day's own tight activity. A small in-city hop stays at city scale; a cross-region day-trip
pulls back to state/regional scale; the big country/continent jumps are the between-chapter
travel steps (§4.5), which already fit both places. For a chapter spanning `i0..i1` (`nDays`):

1. **Linger budget (log of stay length)** —
   `budget = clamp(SETTLE_BASE_MS + SETTLE_PER_LOG*log2(1+nDays), SETTLE_MIN_MS, SETTLE_MAX_MS) / SPEED`.
   A 1-day stop registers near the floor; a 7-day stay gets meaningfully more; a 30- or
   118-day stay is longer still but capped — so long routine stretches never drag (Indore fix)
   while duration still *reads* as "you were here a while."
2. **Beats** — `beats = clamp(round(budget / BEAT_MS), 1, nDays)`, evenly sampling day indices.
   Each beat renders cumulatively up to its day, updates the HUD, and moves the camera. Batching
   keeps a 118-day chapter from firing 118 flights.
3. **Scale framing** — `scaleBounds(prevLocus, curLocus, dayBBox)` returns a bounding box
   spanning where you *were* and where you *are now* (unioned with the day's own activity),
   floored to a whole-city span (`CITY_MIN_DEG` ≈ 15 km, longitude corrected by `cos(lat)`).
   The span drives the zoom via `flyToBounds`, so *distance moved ⇒ how far the camera pulls
   back*. Clamped tight by `SETTLE_MAX_ZOOM`.
4. **Motion decision** per beat, on `movedM = meters(prevLocus, curLocus)`:
   - `movedM > FOLLOW_MOVE_M` → eased `flyToBounds(scaleBounds(...))` over `flyDurFor(km)`
     (duration grows with `sqrt(distance)`, so a cross-region move glides longer than an
     in-city nudge). Then `prevLocus = curLocus`.
   - else (stayed put) → **breathe**: a subtle `panBy` drift so the frame is never dead-frozen
     (works at default `zoomSnap`, leaves classic framing untouched).
5. **Interruption safety** — `cineToken` re-checked before/after every `await` (fly / drift /
   dwell). Scrub / new-file / replay invalidate cleanly.

### 4.4 Tunables (named `CAM` block at the top of the cinema runtime)
```
CAM = {
  SETTLE_MIN_MS: 2200, SETTLE_MAX_MS: 7000,   // linger floor / cap (pre-speed)
  SETTLE_BASE_MS: 1500, SETTLE_PER_LOG: 1000, // linger = base + per_log * log2(1+days)
  BEAT_MS: 800,                               // target wall-time per camera beat
  CITY_MIN_DEG: 0.14,                         // ~15km min framed span (whole-city floor)
  SETTLE_MAX_ZOOM: 13,                        // never zoom in tighter than this
  FLY_MIN_MS: 450, FLY_MAX_MS: 1700, FLY_PER_SQRTKM: 120,   // settle ease vs distance moved
  FOLLOW_MOVE_M: 400, BREATHE_PX: 24,         // stay-put threshold / breathe drift
  TRAVEL_MIN_MS: 1100, TRAVEL_MAX_MS: 2800, TRAVEL_PER_SQRTKM: 20  // between-chapter fly vs jump span
}
```
Speed chip scales fly/dwell by `1/sqrt(SPEED)` and `1/SPEED`, matching the existing
"fast still looks like flying" behavior.

### 4.5 Between-chapter travel — fly duration also scales with jump span
The travel step's zoom-out (before `animateTravel` draws the arc) now uses
`travelDur(bounds)` — `clamp(TRAVEL_MIN_MS + TRAVEL_PER_SQRTKM*sqrt(spanKm), …)` — so a short
regional hop flies quickly and an intercontinental flight gets a longer, more cinematic glide.
The bounds (union of departure + arrival chapters + the route) already set the zoom level, which
is what produces the country/continent framing for big jumps.

## 5. Structure of the change (all in `index.html`)
1. HTML: add `#camBtn` chip to `#scrubBar`.
2. Globals: add `CAMERA_MODE`, `DAYVIEW`.
3. `buildFilm`: populate `DAYVIEW` from `agg` + `locus` before returning.
4. Cinema runtime: add `CAM` constants, `flyTo()` promise helper, `dayFrame()`,
   `playSettleClassic()`, `playSettleFollow()`, and a `playSettle()` dispatcher.
5. `startCinema`: replace the inline settle branch with `await playSettle(step, token)`.
6. Wire `#camBtn.onclick`.

## 6. Testing / verification
- Load `index.html` from a local static server, run the **demo journey**, confirm:
  - Follow mode: camera tracks day-to-day movement, tighter zoom, no multi-second freeze,
    long stretches compress.
  - Toggle to Classic mid-film: reverts to the original static-hold behavior.
  - No console errors; scrubbing still pauses cinema; reduced-motion path unaffected.
- Record the demo playthrough as a GIF for visual sign-off.

## 7. Risks
- `getBoundsZoom` requires the map to be sized; it is by settle time (map is shown before
  playback). Guard `dayFrame` against a null/invalid bbox.
- `panBy` breathing could accumulate drift on very long stay-put runs — bounded by beat count
  and small pixel amounts; alternate direction to keep it centered.
