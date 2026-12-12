# AETHER

An interactive reverie in light — five movements rendered live in your browser.

One HTML file. No images, no libraries, no build step, no photographs. Everything you see is generated: a WebGL nebula (domain-warped fractal noise), a flow-field particle canvas, and a generative ambient score built from oscillators and a feedback delay.

![Prologue](previews/prologue.jpg)

## Run it

Open `index.html` in any modern browser. That's it. (Chrome, Edge, Firefox, Safari.)

Sound starts after you press **ENTER** — browsers require a gesture before audio.

## The five movements

| # | Movement | Mood |
|---|----------|------|
| 0 | Prologue | the nebula wakes |
| I | Genesis | ignition, energy rising |
| II | Tempest | maximum turbulence |
| III | Silence | near-zero energy, teal calm |
| IV | The Observer | the piece turns to face you |

Scrolling drives the palette, the shader energy and the typography. Every palette change is eased, never cut.

## What reacts to you

- **Mouse / touch** — the nebula bends toward your cursor; particles flee it.
- **Click / tap** — a burst: hot core flash, swirling light streaks, a double shockwave ring, and embers that drift away on the flow field. Plus a glassy shimmer in the score and a ripple through the nebula.
- **Sound** — generative drone in A minor with pentatonic chimes through a damped feedback delay. Toggle top-right.

![Click burst](previews/burst.jpg)

## Under the hood

- **Nebula** — a single fullscreen fragment shader: five-octave fBm, triple domain warp, star field, film grain, vignette. Palette and energy are uniforms eased per frame toward the active movement.
- **Particles** — canvas 2D, ~60–180 sprites riding a sinusoidal flow field, trails via alpha fade; bursts live on a separate layer cleared each frame so rings stay crisp.
- **Audio** — WebAudio: five detuned sines through a sweeping lowpass, random-walk chimes, band-passed noise shimmer for bursts.
- **Respect** — `prefers-reduced-motion` is honored; WebGL failure falls back to an animated CSS nebula; resolution adapts if the frame rate dips.

![Tempest](previews/tempest.jpg)

---

Made of noise functions and nerve. MMXXVI.