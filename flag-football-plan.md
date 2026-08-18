# ADAL Girls Flag Football Interactive Simulator — Agent Handoff

## Project Overview
This project is a standalone, client-side interactive web application designed to demonstrate the official ADAL Girls Flag Football rules through top-down 2D vector animations on a dynamic football canvas[cite: 1].

---

## Technical Stack & Architecture
* **Frontend**: Vanilla HTML5, CSS3, ES6+ JavaScript.
* **Rendering Engine**: HTML5 Canvas 2D API with high-DPI (Retina) scaling support.
* **Dependencies**: None (zero third-party libraries or CDNs).
* **Architecture Pattern**: Data-driven procedural animation loop using `requestAnimationFrame`, mapping real-field yard coordinates to screen pixels.

---

## Coordinate & Rendering System
* **Field System Dimensions**: 
  * Length: 75 yards playing field + two 10-yard end zones = 95 total field units[cite: 1].
  * Width: 40 yards[cite: 1].
  * Zones: Five 15-yard zones marked with first-down / goal lines and cone positions[cite: 1].
* **Coordinate Mapping (`yardToScreen`)**:
  * **Full Field Mode**: Displays the entire 95 × 40 yard field with end zones, 15-yard dividers, and sidelines[cite: 1].
  * **Scrimmage Zoom Mode**: Centers and scales dynamically around the active Line of Scrimmage (LOS) and the 7-yard rush line[cite: 1].
* **Visual Components**:
  * Circular player tokens with team colors (Blue = Offense, Red = Defense), jersey numbers, position labels, and side flags[cite: 1].
  * Football token with altitude-based shadow rendering.
  * Vector overlays: 7-yard rush lines (dashed), 1-yard defensive cushions, 5-yard sideline boundaries, yardage brackets, yellow penalty flags, and referee decision badges[cite: 1].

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
* **Sidebar**: Real-time text search filter and category tab filtering (`All`, `Formation & Snap`, `Rushing & Blitz`, `Pass & Catch`, `Flags & Tackling`, `5-Yd`, `10-Yd`, `15-Yd`, `Overtime & Field`).
* **Playback Controller**: Play/pause toggle, restart button, timeline seek slider, and variable playback speeds (0.5x, 1.0x, 1.5x, 2.0x).
* **Viewport Toggles**: Scrimmage Zoom vs Full Field toggle, player motion path toggle.
* **Detail Card**: Shows the formal rule description, ADAL-specific notes, penalty yardage/consequences, and live step-by-step play commentary[cite: 1].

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