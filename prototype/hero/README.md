# Hero prototype

A first try at the akhet.dev home-page hero: the Akhet hieroglyph (the sun rising between two hills) drawn live with WebGPU.

- **Compute pass:** 160,000 mist particles (60,000 on phones), moved by curl noise. The pointer pushes them aside.
- **Full-screen pass:** sky, sun, twin hills, a far ridge and a water reflection, all drawn in one fragment shader.
- **Particle pass:** instanced quads with additive blending, brighter when they sit between the viewer and the sun.
- The sun follows the visitor's local time. You can also drag the slider or press "Play a day".
- "View WGSL" shows the shader source that is actually running.
- Browsers without WebGPU get a static gradient and a short note.

Open `index.html` in a recent Chrome, Edge or Safari. No build step is needed.
