# Black-Hole

A real-time relativistic black hole rendered entirely in a single HTML file. Every pixel is ray-traced on the GPU: photons are marched through curved spacetime with geodesic integration, the accretion disk is shaded with physical blackbody emission, Doppler beaming and gravitational redshift, and a procedural turbulence field gives the gas its swirling motion. No textures, no pre-baked frames — just math.

<p align="center">
  <img src="blackhole-view-1.png" alt="Black hole seen at an angle with Doppler-beamed accretion disk" width="640">
  <br>
  <img src="blackhole-view-2.png" alt="Black hole from a shallower angle showing lensed far side of the disk" width="640">
</p>

## 🌐 Live demo

**▶️ [https://69-clanker-69.github.io/Black-Hole/](https://69-clanker-69.github.io/Black-Hole/)** — or just open [`Blackhole.html`](./Blackhole.html) locally in a browser; it's fully self-contained. Three.js loads from CDN, everything else is inline.

## Features

- **GPU ray tracing** — each pixel traces a photon backwards through spacetime using null geodesic integration (`a = -1.5·h²·p / r⁵`), so the Einstein ring, the lensed far side of the disk and the photon sphere all emerge naturally from the physics instead of being faked.
- **Physically-based accretion disk** — standard Shakura–Sunyaev-style temperature profile `T(r) ∝ r^(-3/4) · (1 - √(3/r))^¼` with a peak temperature near 6000 K, converted to color via blackbody radiation approximation.
- **Relativistic Doppler beaming & redshift** — the approaching side of the disk is brighter and bluer, the receding side dimmer and redder; gravitational redshift dims light climbing out of the well. Toggle it with the *colour shift* switch to see the difference.
- **Co-rotating turbulence** — two fractal-noise layers offset by a quarter period rotate at the local orbital velocity Ω = √(½/r³) and cross-fade with triangular weights, so the gas churns without flicker.
- **Procedural starfield** — three octaves of noise at different frequencies and sharpness give a natural range of star sizes with subtle temperature tint, no grid artifacts or stars popping as you orbit.
- **Bloom + ACES tonemapping** — proper HDR pipeline: the ray tracer writes to a render target, bloom adds the glow, ACES filmic tone mapping compresses it for display.
- **WebGPU with WebGL 2 fallback** — uses Three.js WebGPURenderer via TSL; falls back automatically on browsers without WebGPU (the backend is shown bottom-left).

## Controls

Drag to orbit, scroll to zoom. The lil-gui panel ( pictured right ) exposes:

<img src="blackhole-closeup.png" alt="lil-gui control panel" width="220" align="right">

| Control | What it does |
|---|---|
| **quality preset** | low / medium / high — sets render scale and step count together |
| **max steps** | ray marching step budget (50–400); more steps = better accuracy, less speed |
| **bloom** | glow strength of the post-processing pass |
| **render scale** | internal resolution multiplier (0.25×–2×) — the main performance knob |
| **colour shift** | Doppler beaming + gravitational redshift on/off (compare both ways!) |
| **exposure** | overall brightness before tonemapping |
| **T peak** | peak disk temperature in kelvin (default 6000 K) |
| **turbulence** | depth of the swirling noise in the disk, 0 = smooth laminar gas |
| **disk inner/outer r** | radial bounds of the accretion disk (defaults: 3 and 12, in gravitational radii) |
| **field of view** | camera FOV; shader ray construction stays in sync automatically |
| **camera presets** | default / edge-on / top-down / close-in viewpoints — edge-on best shows the Doppler asymmetry, top-down shows the spiral turbulence |
| **save PNG** | grabs the current frame as `blackhole.png` (this is how the screenshots above were made) |

<br clear="right">

Example settings for a dramatic close-in shot: **render scale 1, max steps 300 (high preset), exposure 3.2, T peak 5600 K, turbulence 0.21, disk inner r 3 / outer r 11.7, field of view 100** — the wide FOV plus high exposure makes the disk fill the frame and blow out to white-hot near the photon ring.

## Requirements

- A browser with [WebGPU](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API) (Chrome/Edge 113+, Firefox 141+, Safari 26+) for full speed, or any WebGL 2 browser at reduced fidelity.
- Internet connection on first load (Three.js r187 is pulled from jsDelivr).
- Discrete/integrated GPU recommended — at default settings it ray-marches ~300 steps per pixel every frame. Use the *low* preset on weak hardware.

## Tech stack

Single file, zero build step, zero dependencies to install:

- [Three.js](https://threejs.org/) r187 — `WebGPURenderer` + TSL (Three Shading Language) node materials
- TSL custom nodes for the geodesic integrator, blackbody function and noise fields
- [lil-gui](https://lil.gui.me/) control panel (bundled via Three.js addons)

## Project structure

```
.
├── Blackhole.html        # the entire simulation — open it in a browser
├── index.html            # redirect to Blackhole.html for GitHub Pages
├── blackhole-view-1.png  # angled view, Doppler beaming visible
├── blackhole-view-2.png  # shallower view, lensed disk arc
├── blackhole-closeup.png # control panel screenshot used in the Controls section
└── README.md
```

## How it works (the short version)

1. For each pixel, a photon ray is launched from the camera into the black hole's curved space.
2. A velocity-verlet loop integrates its geodesic: straight-line motion in flat space becomes a curve near the hole.
3. When the ray crosses the equatorial plane inside the disk bounds, it samples disk emission — temperature profile → Doppler g-factor → blackbody color → turbulence multiplier — and composites it with what's already there (the disk is semi-transparent).
4. If the photon falls past r = 1 (the horizon), that pixel stays black. If it escapes past r = 40, it samples the procedural starfield in its final direction.
5. The result goes through bloom and ACES tone mapping to the screen.

Because everything is emergent, changing parameters like disk radius or peak temperature produces visually *correct* changes — move the inner edge in and watch the photon ring tighten; crank T peak up and watch the disk shift from orange to white-hot blue.

## License

MIT — do whatever you want with it, attribution appreciated but not required.