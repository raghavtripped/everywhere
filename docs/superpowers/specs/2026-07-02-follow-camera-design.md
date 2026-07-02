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

### 4.3 Follow playback (`playSettleFollow`)
For a chapter spanning day indices `i0..i1` (`nDays` days):

1. **Time budget** — `budget = clamp(nDays * PER_DAY_MS, SETTLE_MIN_MS, SETTLE_MAX_MS) / SPEED`.
   Long routine chapters compress toward the cap; short/eventful ones linger. Fixes the
   Indore-drag.
2. **Beats** — sample the chapter into `beats = min(nDays, round(budget / perBeat))` evenly
   spaced day indices. Each beat renders cumulatively up to its day (`render(dayIdx)`), updates
   the HUD, and moves the camera. Batching days keeps a 118-day chapter from firing 118 flights.
3. **Per-day framing** — `dayFrame(i)` returns `{center, zoom}`:
   - zoom from the day's own bbox via `map.getBoundsZoom(bb, false, pad)`, clamped to
     `DAY_MAX_ZOOM` (never past ~street level); single-point days use a comfortable close zoom.
   - Never zoom out past the chapter frame.
4. **Motion decision** per beat:
   - If the day's locus moved meaningfully from the current camera center
     (`> FOLLOW_MOVE_M` meters) or its zoom differs → eased `flyTo(center, zoom, FOLLOW_FLY_MS)`
     → the camera visibly tracks the movement.
   - Else (you stayed put) → **breathe**: a subtle `panBy` drift (a few px) so the frame is
     never dead-frozen. Uses `panBy` (not fractional zoom) so it works at the default
     `zoomSnap` and doesn't alter classic framing.
5. **Interruption safety** — `cineToken` is re-checked before and after every `await`
   (fly / drift / dwell), identical discipline to the current code. Scrub / new-file / replay
   invalidate cleanly.

### 4.4 Tunables (named constants at the top of the cinema runtime)
```
CAM = {
  SETTLE_MAX_MS: 6000,   // hard cap on time in any one chapter (before speed)
  SETTLE_MIN_MS: 1800,   // floor so short stays still register
  PER_DAY_MS:    900,    // nominal budget contribution per day
  DAY_MAX_ZOOM:  15,     // never zoom tighter than this
  FOLLOW_FLY_MS: 650,    // per-beat camera ease duration (before speed)
  FOLLOW_MOVE_M: 300,    // min metres of locus movement to trigger a fly vs a breathe
  BREATHE_PX:    26      // pixel drift on stay-put days
}
```
Speed chip scales fly/dwell by `1/sqrt(SPEED)` (fly) and `1/SPEED` (dwell), matching the
existing "fast still looks like flying" behavior.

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
