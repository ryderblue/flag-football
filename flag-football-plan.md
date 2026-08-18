# ADAL Girls Flag Football Interactive Simulator — Agent Handoff

## Project Overview
This project is a standalone, client-side interactive web application designed to demonstrate the official ADAL Girls Flag Football rules through animated 2.5D isometric vector plays on a dynamic football canvas[cite: 1].

---

## Files
| File | Role |
| :--- | :--- |
| `rules.html` | **Active version.** 2.5D isometric engine, bottom sheet UI, full gesture camera. `index.html` symlinks here. |
| `gemini-code-1787080935664.html` | Original mobile-first top-down version. Kept unmodified for comparison. |
| `gemini-code-1787080995449.html` | Original desktop-first top-down version. Kept unmodified. |

---

## Technical Stack & Architecture
* **Frontend**: Vanilla HTML5, CSS3, ES6+ JavaScript.
* **Rendering Engine**: HTML5 Canvas 2D API, used as a 2.5D axonometric renderer. Device pixel ratio is capped at 2.
* **Dependencies**: None (zero third-party libraries or CDNs).
* **Architecture Pattern**: Data-driven procedural animation loop using `requestAnimationFrame`, mapping real-field yard coordinates through a single camera into screen pixels.

---

## Coordinate & Rendering System
* **Field System Dimensions**: 
  * Length: 75 yards playing field + two 10-yard end zones = 95 total field units[cite: 1].
  * Width: 40 yards[cite: 1].
  * Zones: Five 15-yard zones marked with first-down / goal lines and cone positions[cite: 1].
* **Camera**: One object (`cx`, `cy`, `yaw`, `tilt`, `scale`) drives all rendering.
  * `project(x, y, z)` maps yards to screen and returns a `depth` key for painter's-algorithm sorting.
  * At `tilt = 0` the projection collapses to a true top-down view, so there is no second render path. The Top-Down / Isometric control animates `tilt` to ~50 degrees and `yaw` to ~21 degrees.
  * `unproject(sx, sy)` inverts onto the `z = 0` ground plane. `tilt` is clamped to 60 degrees so `cos(tilt)` cannot approach zero and destabilise it.
  * `fitCamera` solves `scale` by projecting the field corners into the area left visible above the bottom sheet.
* **View presets**: Scrimmage Zoom (follows the active line of scrimmage) and Full Field. Each rule picks its own default: rules about field geography set `view: "full"` (field dimensions, 30-yard placement, overtime progression) and the rest fall back to scrimmage zoom. Selecting a rule restores its preferred preset, so a one-off toggle does not follow you into the next rule.
* **Render pipeline**: cached static field layer → turf-plane markings and annotations → motion trails → all ground shadows → depth-sorted entities → screen-space overlays.
* **Visual Components**:
  * Extruded cylindrical player tokens with team colors (Blue = Offense, Red = Defense), gradient-lit side walls, jersey numbers on the cap, screen-space position labels, velcro flag belts, and ground shadows.
  * Football with a real `z` altitude, a parabolic flight arc on passes, and a height-scaled ground shadow.
  * Vector overlays: 7-yard rush lines (dashed), 1-yard defensive cushions, 5-yard sideline boundaries, yardage brackets, yellow penalty flags, and referee decision badges[cite: 1]. Cards are anchored with leader lines and nudged apart so they never overlap.

---

## Implemented Rule Animations

| Module | Implemented Scenarios & Visual Behaviors | Rulebook Reference |
| :--- | :--- | :--- |
| **Field & Alignment** | • 75x40 yd field, 15-yd zones, end zones, cone markings[cite: 1]<br>• Offense 7-player formation (4 on LOS, max 3 backfield)[cite: 1]<br>• 5-yard minimum sideline buffer at snap[cite: 1] | `PLAYING FIELD`[cite: 1]<br>`OFFENSE FORMATION`[cite: 1] |
| **Pre-Snap & Motion** | • Single-player lateral/backward legal motion[cite: 1]<br>• Center ground snap to QB at ≥2 yards depth[cite: 1] | `OFFENSE FORMATION`[cite: 1]<br>`SNAPPING`[cite: 1] |
| **Rushing & QB Rules** | • Max 2 defensive rushers starting ≥7 yards back[cite: 1]<br>• QB 1-run limit per series of downs[cite: 1]<br>• Defensive blitz exempts QB from using designated run[cite: 1] | `DEFENSE RUSHING`[cite: 1]<br>`PASSING & RUSHING`[cite: 1] |
| **Passing & Downfield** | • Receiver free release (no bump-and-run / 1-yd cushion)[cite: 1]<br>• Defensive Pass Interference (DPI) & automatic 1st down[cite: 1]<br>• Offensive Pass Interference (OPI / push-off)[cite: 1]<br>• Roughing the passer / arm hit follow-through[cite: 1] | `PASS DEFENSE`[cite: 1]<br>`PENALTIES (10 Yds)`[cite: 1] |
| **Ball Carrier & Tackling** | • Legal velcro flag de-flagging vs holding/tackling[cite: 1]<br>• Illegal blocking & moving screens[cite: 1]<br>• Flag guarding with hands/arms[cite: 1]<br>• Illegal spinning (360°), stiff-arming, and hurdling[cite: 1]<br>• Charging into a defender with established set feet[cite: 1]<br>• Grounded fumbles whistled dead at the spot of release[cite: 1] | `DEFENSIVE DE-FLAGGING`[cite: 1]<br>`PENALTIES (10 & 15 Yds)`[cite: 1]<br>`FUMBLES`[cite: 1] |
| **Special Situations** | • Ball placed at 30-yd line for halves/touchbacks (no punts/kickoffs)[cite: 1]<br>• Flag tampering & fake flag pull (automatic TD on clear path)[cite: 1]<br>• Playoff Overtime format (1st OT @ 30yd, 2nd OT @ 15yd, 3rd OT @ 8yd)[cite: 1] | `BALL PLACEMENT`[cite: 1]<br>`PENALTIES (15 Yds)`[cite: 1]<br>`OVERTIME`[cite: 1] |

---

## UI Components & Controls
* **Sidebar**: Real-time text search filter and category tabs (`All`, `Field`, `Formation`, `Rushing`, `Pass`, `Flags`, `5-Yd`, `10-Yd`, `15-Yd`, `Overtime`). Search and category are ANDed in a single pass. The yardage tabs are derived from each rule's penalty text rather than hand-maintained.
* **Playback Controller**: Play/pause toggle, previous/next rule, timeline seek slider, and a playback speed cycle (0.5x, 1.0x, 1.5x, 2.0x). Controls are 44px touch targets.
* **Viewport Toggles**: Scrimmage Zoom vs Full Field, Top-Down vs Isometric, and player motion paths.
* **Bottom Sheet**: The timeline and detail card live in a draggable sheet with peek / half / full snap points, so the field can own the screen. Camera framing re-solves whenever the sheet moves.
* **Detail Card**: Shows the formal rule description, ADAL-specific notes, penalty yardage/consequences, and live step-by-step play commentary[cite: 1].

---

## Camera Gestures (iPhone)
Assignments mirror Apple and Google Maps:

| Gesture | Action |
| :--- | :--- |
| One finger drag | Pan. Computed in world space via `unproject`, so the yard under the finger stays pinned exactly. Carries release inertia. |
| Two finger pinch | Zoom, anchored under the pinch midpoint. Clamped to 0.85x–4x the fit scale. |
| Two finger twist | Orbit `yaw`, clamped to plus or minus 45 degrees. |
| Two finger vertical drag | Adjust `tilt` (drag up to tip toward the horizon), clamped 0–60 degrees. |
| Double tap | Reset to the active preset. |
| Swipe on the rule panel | Previous / next rule (bound to the panel so it does not fight canvas panning). |

Implementation notes:
* Two-finger intent is latched once, and only after **both** fingers have moved. Browsers deliver a separate move event per finger, so deciding on the first event would misread every two-finger drag as a pinch or rotation.
* Panning past the field edge applies rubber-band resistance and springs back on release.
* Any manual camera change sets `cam.userAdjusted`, which suppresses auto-refit so the framing survives rule changes and animation loops. A Reset View control appears while it is set.
* `setPointerCapture` is wrapped in try/catch; a capture failure must never abort gesture setup.
* Safari's proprietary `gesturestart` / `gesturechange` / `gestureend` events are suppressed on the canvas, otherwise pinching zooms the whole page.

---

## Performance
* The static field layer is baked to an offscreen canvas keyed on yaw/tilt/scale/size. Because the projection is affine in x and y, panning is a pure screen translation, so it re-blits the same bitmap at an offset within a 140px margin.
* Pinch and orbit invalidate that cache, so the field drops to reduced fidelity mid-gesture and does one full-quality pass on release.
* `requestAnimationFrame` stops entirely when the document is hidden, and when paused with a settled camera. Redraws are gated behind a `needsRedraw` flag.
* `prefers-reduced-motion` snaps the camera instead of animating it.

---

## Suggested Next Steps & Expansion Tasks

1. **Add Remaining Specific Penalties**:
   * **5-Yard Penalties**: Intentional grounding (loss of down), illegal forward pass, too many players on field, false start, encroachment, and running starts on defense[cite: 1].
   * **15-Yard Penalties**: Deliberately pushing out of bounds, unnecessary roughness, and unsportsmanlike conduct[cite: 1].
2. **Interactive Play Designer Mode**:
   * Allow users to drag offense/defense tokens to design custom routes and test illegal formation scenarios against rule validators (e.g., alert if <4 players on LOS or <5 yards from sideline)[cite: 1].
3. **Referee Quiz / Decision Mode**:
   * Create an interactive module where an animated play runs, pauses at the moment of contact/infraction, and asks the user to choose the correct penalty call and yardage enforcement[cite: 1].
4. **Audio Synthesis**:
   * Integrate the Web Audio API to produce programmatic whistle sound effects on dead balls and penalty flags.
5. **Richer 3D Player Tokens**:
   * The current tokens are extruded cylinders. Simple limb or jersey silhouettes, and orienting each token to face its direction of travel, would read better at scrimmage zoom.
