# Night Shift Dispatch — Chapter Zero: Floodline

Devlog for **Tripothon S1.5 Game Jam: Chapter Zero** (Tripo AI), submission period 2027-01-01 – 2027-01-31.

## What this is

A standalone 3–5 minute Chapter Zero level built on the Night Shift Dispatch core loop. The player is a night dispatcher in a riverside district during a storm. A new floodline rises through the shift, cutting roads and changing which unit can reach which call.

This is **not** the OpenGame jam build. It is a separate level with new content, new Tripo-generated 3D assets, and a devlog covering the January development.

## Core loop

- Click a unit, then click a call. Matching unit type resolves faster and pays more.
- Calls expire; failed calls cost reputation. Five hearts.
- Rush calls pay more but have shorter timers.
- Three-minute shift, quota-based result screen.
- New: the floodline rises at set times. Flooded blocks slow ground units; the rescue boat is fast in water and slow on land.
- New call type: Flood Rescue (boat-friendly).
- One new city event: `LEVEE BREAK` (water rises early, two extra calls).

## Tripo pipeline

1. Text prompt → concept image in Tripo Studio (Nano Banana image model).
2. Concept image → HD 3D model in Tripo Studio.
3. Export GLB.
4. Render orthographic isometric PNGs locally with Three.js (`render/index.html`).
5. Import the PNGs into the Phaser level as sprites and props.
6. Record the asset IDs, prompts, and renders in this devlog for the Tripo usage proof.

## Asset list (target)

- Dispatch tower / base (hero asset)
- Rescue boat
- Ambulance, fire truck, repair van
- 3–5 riverside buildings / bridge props
- Optional: barrier, generator, rescue buoy

## Timeline

- **December 2026 — pre-production.** Concept, Tripo prompt tests, model/render pipeline, new level design. No completed Tripothon build is submitted before the competition window.
- **January 2027 — build.** New Floodline level, Tripo assets integrated, devlog, 30–90s trailer, submission.
- **2027-01-31 23:59 (UTC+8) — submit.**

## Log

### 2026-12-06

- Registered for Tripothon as an individual creator (Studio credits requested).
- Tested the Tripo Studio image → 3D pipeline with a dispatch tower concept.
- Prompt: “isometric low-poly 3D game asset of a night-shift emergency dispatch tower, small brutalist radio tower with glowing cyan windows, antenna, rooftop dish, dark navy concrete, centered single object, plain neutral background, no text, no ground plane, clean silhouette, game-ready, high detail.”
- Generated concept image (10 credits) and started HD 3D generation (70 credits).
- Added a local Three.js orthographic render page for GLB → transparent isometric PNG.
- Next: export the tower GLB, render it, and validate the sprite in the Floodline prototype.

### 2026-12-06 (later)

- Tripothon creator registration submitted (Individual, 25,000 Studio Credits requested).
- The HD tower model finished in Tripo Studio: “communication tower 3d model”, 2,542,000 vertices.
- Tripo’s free plan does not allow GLB export (Pro subscription required), so the build uses Tripo Studio’s official 3D render thumbnail as the transparent Floodline HQ sprite. The Studio model page and thumbnail are kept as proof.
- Built the first **Chapter Zero: Floodline** mode: one 3-minute shift, rising river stages, three bridges, a fourth BOAT unit, flood-rescue calls, and the Tripo tower as the dispatch HQ.
- Public build: https://fcfendou.github.io/night-shift-floodline/?mode=floodline
- Source/devlog: https://github.com/fcfendou/night-shift-floodline
- Next (January): record the 30–90 second Beyond Chapter Zero trailer, add Tripo proof screenshots, final playtest, and submit on the Tripothon portal when it opens on 2027-01-01.
