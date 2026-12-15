# Hero v2: ray-marched Akhet (WebGL2)

Open `index.html` through any static server (`python3 -m http.server`). The page needs no build step and no libraries.

The whole scene is one full-screen fragment shader that sphere-traces an SDF:

- terrain: one heightfield with two eroded peaks (the Akhet) and a far ring of dunes
- water: analytic plane, animated normals, Fresnel mirror with a sun glint
- chrome and gold probes: recursive reflections (up to 3 hits on the high tier)
- soft shadows (SDF penumbra), 4-tap AO, volumetric light shafts through the notch, a cirrus deck, stars at night
- sun position follows the visitor's local time; the slider and "Play a day" override it
- debug passes: normals, ray-step heatmap, shadow+AO

## Performance and fallback

- three tiers (march steps, shadow steps, volume samples, bounces): low, mid, high. Phones and weak GPUs start on mid.
- dynamic resolution: render scale goes between 0.33 and the tier maximum to keep frames near 13–24 ms; if that is not enough it drops a tier, then falls back to the static `poster.jpg`.
- no WebGL2, or a software renderer: `poster.jpg` only.
- `prefers-reduced-motion`: renders only on input.
- rendering pauses when the tab is hidden or the canvas is off screen.

URL overrides for testing: `?t=6.5` (hour), `?q=0|1|2` (tier), `?s=0.5` (fixed render scale), `?m=0..3` (pass).
