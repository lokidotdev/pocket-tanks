# Build Prompt: Pocket Tanks Clone (Single HTML File, Zero Dependencies)

Build a complete, playable clone of **Pocket Tanks** as **one single `.html` file**. No external assets (no images, sprites, audio files, fonts), no CDN links, no libraries/frameworks (no jQuery, no p5.js, no Phaser). Everything — rendering, physics, AI, UI, and sound — must be built from scratch using vanilla JavaScript, the Canvas 2D API, and (optionally) the Web Audio API for simple synthesized sound effects (oscillator-based beeps/booms — no recorded audio).

## 1. Game Mode
- Only **one mode**: **Player vs Bot** (single-player against an AI opponent). No menu for multiplayer, no online play, no mode selection screen beyond difficulty/round settings.
- Before the match starts, show a simple setup screen: choose **bot difficulty** (Easy / Medium / Hard), **number of rounds** (1 / 3 / 5), and **terrain type**.

## 2. Core Gameplay Loop
- Side-view 2D battlefield. Two tanks placed on opposite sides of a destructible terrain.
- Turn-based: player and bot alternate turns.
- On your turn: set **angle** (0–180°) and **power** (0–100%) via sliders/drag or arrow-key nudging, choose a **weapon** from an inventory grid, then fire.
- Projectile follows **parabolic physics** (gravity constant + initial velocity from angle/power).
- **Wind** affects projectile horizontal drift each round; wind strength/direction shown via an arrow + numeric indicator, re-randomized every turn or every round (your choice, but be consistent).
- On impact: terrain deforms (crater carved out via subtractive circle/shape on the terrain heightmap), damage is calculated based on distance from tank to impact center, tank health decreases accordingly.
- If terrain under a tank is destroyed, tank **falls** to new ground level (with fall damage optional).
- Health bar per tank (start at 100). Round ends when a tank reaches 0 HP. Match ends after configured number of rounds; track and display **score/wins** across rounds.
- Camera shake or screen flash on big explosions for game feel.

## 3. Terrain System
Generate terrain procedurally as a **heightmap array** (one height value per x-pixel column), rendered as a filled polygon down to the screen bottom. Destruction = locally lowering/removing heights within blast radius (with a small "crumble" easing so edges aren't perfectly circular).

Implement multiple **hill types** the player can choose (or randomize):
- **Flat** — mostly level ground with minor noise.
- **Rolling Hills** — smooth sine/Perlin-like noise, medium amplitude.
- **Mountains** — sharp, tall peaks with fewer, larger features.
- **Plateau** — flat elevated sections connected by steep drops.
- **Canyon** — a deep V or U-shaped dip in the middle of the map.
- **Ridges** — several narrow, tall spikes evenly spaced.
- **Islands** — terrain broken into a few separated raised platforms (with gaps that go to the very bottom / "void").
- **Random Chaos** — high-frequency jagged noise, hard to predict.

Also vary the **visual theme** (color palette only, no images): Grass (green/brown), Desert (tan/orange), Snow (white/blue-gray), Moon (gray/dark), Lava (dark red/black with glow accents). Render with simple canvas gradients/solid fills — no textures needed.

## 4. Tanks
- Simple vector-drawn tank: body (rectangle/trapezoid), turret (rotating line/rect from angle), tracked wheels (small circles or rounded rect), drawn entirely with canvas shapes — two distinct colors for player vs bot.
- Turret visually rotates to match the currently set angle before firing.
- Optional: tank can move a few pixels left/right per turn (limited "move" allowance) before firing, if you want to replicate Pocket Tanks' fixed-position style you can omit movement — but if included, cap it (e.g., a small number of movement points per turn) and show remaining movement in the HUD.
- Small idle animation (e.g., turret bob) is a nice-to-have, not required.

## 5. Weapons Arsenal
Build a roster of **at least 30 distinct weapons**, each with unique physics/behavior (not just reskinned damage numbers). Organize into categories, e.g.:

**Basic Shells**
- Regular Shot (baseline damage/blast radius)
- Heavy Shot (bigger blast, slower/heavier arc)
- Baby Missile / Missile (straight-ish trajectory, small blast)
- Tracer (thin, low damage, mainly for aiming)

**Explosive/Area**
- Big Bomb (large single explosion)
- Cluster Bomb (splits into 3–5 mini-bombs on impact or mid-air)
- MIRV (splits mid-flight into multiple warheads that arc down separately)
- Napalm (spreads a burning area effect that deals damage over a wide horizontal strip, lingering fire visual)
- Funky Bomb (bounces erratically before exploding)
- Riot Bomb (multiple simultaneous small explosions in a cluster pattern)

**Terrain Tools**
- Digger (tunnels straight down/through terrain, minimal damage, big terrain removal)
- Roller (rolls along the terrain surface after landing until it hits an obstacle, then explodes)
- Earthquake (shakes/lowers a wide section of terrain, no direct tank damage)
- Landfill/Dirt Bomb (adds terrain instead of removing it — can bury the opponent)

**Guided/Special Trajectory**
- Guided Missile (player can nudge trajectory slightly after firing with arrow keys)
- Bouncing Betty (bounces N times off terrain before detonating)
- Boomerang (curves and can come back toward the shooter's side)
- Bunker Buster (penetrates terrain a bit before exploding underground)

**Big/Rare Weapons**
- Nuke (massive blast radius and terrain destruction, maybe limited uses per match)
- Death's Head / Skull Bomb (very high single-target damage, small radius)
- Sandstorm (adds a wide layer of terrain across the whole map)
- Meteor Shower (multiple projectiles fall from the sky at once across random x positions)

**Utility (non-damage or self-buff)**
- Shield (temporary damage reduction for your tank next turn)
- Teleport (relocate your tank to a new random/safe position)
- Repair Kit (restore some HP)

For each weapon, define: damage, blast radius, projectile count/behavior, special effect (terrain add/remove/burn/bounce/split), and a simple icon drawn with canvas primitives (shape + color) for the weapon selection grid — no image assets.

Give the bot a **limited random subset or full access** to the same weapon list (configurable), and give the player a small inventory selection UI (grid of icons, click to select before firing) matching every weapon above.

## 6. Bot AI
- Compute distance and height difference to the player's tank.
- Estimate angle/power using basic projectile math, then add difficulty-based inaccuracy:
  - Easy: large random error in angle/power, weapon choice mostly random.
  - Medium: moderate error, occasionally picks stronger weapons when winning is close.
  - Hard: small error, accounts for current wind, prefers higher-damage or terrain-clearing weapons when tactically useful (e.g., Digger to reach a tank behind a wall).
- Add a short "thinking" delay before the bot fires for pacing/feel.

## 7. HUD / UI
- Health bars for both tanks (with numeric value).
- Current turn indicator (Player / Bot).
- Angle input (slider + numeric readout), Power input (slider + numeric readout).
- Wind indicator (arrow + strength number).
- Weapon selection grid with selected weapon highlighted.
- Fire button (and Enter/Space keyboard shortcut).
- Round counter and score tally (wins per side).
- End-of-round and end-of-match summary screen with a "Play Again" / "Rematch" button that returns to the setup screen.

## 8. Technical Requirements
- Single `<html>` file containing all `<style>` and `<script>` inline. No external `<link>` or `<script src>` references.
- Use `<canvas>` for the battlefield rendering; regular DOM elements (or canvas-drawn UI) for sliders/buttons/menus — your choice, but no external UI library.
- All visuals (tanks, terrain, projectiles, explosions, particles, weapon icons) drawn procedurally with canvas paths/gradients — zero image files.
- Optional sound: use `AudioContext` oscillators/noise buffers generated in code for fire/explosion/hit sounds — no `.mp3`/`.wav` files.
- Should run by simply opening the `.html` file in a browser, no build step, no server required.
- Target smooth 60fps with `requestAnimationFrame`, and handle window resize gracefully.

## 9. Deliverable
Produce the finished single HTML file implementing everything above, fully playable start to finish (setup screen → match → round transitions → match end → replay).