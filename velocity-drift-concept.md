# VELOCITY DRIFT — A Weather-Reactive Biking Simulation

## Premise & Unique Selling Point

Velocity Drift is a browser-based biking simulation built in Three.js where the sky is not scenery — it is an opponent, a collaborator, and the core design constraint. Every ride happens inside a living atmospheric system: sun that bakes the asphalt into high-grip tarmac, rain that turns the same road into a traction gamble, and snow that rewrites the physics of every corner. Instead of treating weather as a cosmetic skybox swap, Velocity Drift routes real-time atmospheric state directly into the bike's tire-friction model, so a rider's muscle memory from a clear afternoon stops working the moment clouds roll in. The pitch in one line: the terrain never changes, but the bike underneath you does, every single lap.

This distinguishes Velocity Drift from typical arcade cyclists, where weather is a particle-effect layer bolted onto identical handling. Here, environment and physics are the same system.

## Biking Modes

**Casual Mode** strips away timers and penalties. Weather still cycles — sun into drizzle into fog — but the goal is exploration: open terrain, a relaxed pace, and full freedom to feel how the bike drifts through a rain-slicked switchback or how visibility collapses in fog. This mode is the sandbox where new players build an intuition for how each condition rewrites grip and braking distance before they're punished for guessing wrong.

**Competitive Mode** is a checkpoint-to-checkpoint race against a ghost time, with weather locked to a randomized seed per run so every competitor faces an identical, unpredictable condition. A dry run rewards aggressive cornering lines; a wet or snow-seeded run rewards late braking discipline and throttle modulation. Leaderboards separate runs by weather seed so skill in the rain isn't diluted by lucky sun.

**Endurance Mode** stretches a single ride across a full simulated day-night weather cycle — clear morning, an afternoon storm front, a foggy dusk, possibly snow at altitude. Stamina drains with distance and effort, and the bike itself accumulates condition: wet chains lose a fraction of drivetrain efficiency, and repeated hard braking on cold, wet rims extends stopping distance further with each application. This mode is about pacing a body and a machine against a sky that won't hold still.

## How Environment Shapes Gameplay

Rain lowers the tire-road friction coefficient and introduces gradual, momentum-based skid on hard cornering or braking — the bike doesn't snap sideways, it drifts progressively, so recovery is possible but requires early countersteer. Snow compounds this with reduced acceleration (wheel spin under power) and a wider minimum turning radius, forcing riders to plan lines further ahead. Fog does not touch physics at all; it purely narrows draw distance and desaturates far geometry, forcing navigation by road markers and memory rather than sight — a psychological rather than mechanical difficulty spike. Sun is the baseline: maximum grip, full visibility, and the fastest theoretical lap, which is precisely what makes the other conditions feel earned rather than arbitrary.

## Technical Requirements

- **Renderer:** Three.js (WebGL2), single perspective camera in a chase configuration with configurable follow-distance and lean-into-turns roll.
- **Terrain:** Procedurally displaced ground plane using layered noise for elevation, with a spline-based road mesh laid across it so gradient and camber are physically present, not painted on.
- **Physics:** A custom lightweight bicycle model — steering angle, forward velocity, lateral slip — driven by a friction coefficient that the weather system mutates per frame rather than per level-load, so transitions (sun fading into rain) are felt as a gradient, not a switch.
- **Weather system:** GPU-instanced particle systems for rain and snow, dynamic fog density and color tied to a small state machine (Clear → Overcast → Rain/Snow → Fog), and a directional light plus hemisphere light whose intensity and color temperature shift with the active state.
- **Input:** Keyboard by default (steer, throttle, brake), structured to extend to gamepad without touching the physics layer.
- **Full-screen mode:** Fullscreen API wrapping the render canvas, triggered by an in-HUD control, with the HUD and canvas both resizing against `window.innerWidth/innerHeight` and the renderer's device-pixel ratio to avoid softening on high-DPI displays.

## The Experience We're Building Toward

The intended feeling is trust that has to be re-earned constantly. A rider who has mastered every apex on a clear day should feel a small jolt of humility the first time rain hits, not because the game is fighting them, but because the ground genuinely behaves differently now. Immersion here isn't about photorealism for its own sake — it's about consistency: a raindrop that lands should be a raindrop that, statistically, made that corner one percent more dangerous. Full-screen mode exists to remove every visual anchor to the browser chrome around it, so the horizon, the weather, and the road are the only things left to read.
