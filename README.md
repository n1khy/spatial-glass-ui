<div align="center">

<img src="assets/banner.jpg" width="800" alt="spatial-glass-ui banner">

# spatial-glass-ui

WebGL2 glass panel renderer, parallax sensor tracker, React wrapper, and spatial accessibility utilities.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

</div>

---

## Install

```bash
npm install spatial-glass-ui gl-matrix react react-dom
```

Requires Node `>=20` for development tooling and a WebGL2-capable browser for `SpatialEngine`.

## Quick Start

### Vanilla WebGL2

```ts
import { SpatialEngine } from 'spatial-glass-ui';

const canvas = document.getElementById('ui-canvas') as HTMLCanvasElement;
const engine = new SpatialEngine(canvas);

engine.setBackgroundRenderer((gl, timeSeconds) => {
  // Optional Pass 1 draw calls rendered into the background FBO
});

engine.addPanel({
  x: -200,
  y: -150,
  z: 200,
  width: 400,
  height: 300,
  cornerRadius: 24,
  tint: [0.05, 0.07, 0.1, 0.6],
  refraction: 0.15,
  chromaticAberration: 0.08,
  roughness: 0.3,
});

engine.start();
```

Call `engine.dispose()` to stop the animation loop, detach the resize listener, and delete WebGL resources.

### React

```tsx
import React from 'react';
import { GlassProvider, GlassPanel, GlassCard, GlassButton, HoloChart } from 'spatial-glass-ui';

export function Dashboard() {
  return (
    <GlassProvider className="dashboard-container">
      <GlassPanel depth={50} cornerRadius={20}>
        <GlassButton onClick={() => console.log('clicked')}>Overview</GlassButton>
      </GlassPanel>
      <GlassCard depth={100}>Bandwidth: 98.6 Gbps</GlassCard>
      <HoloChart depth={150}>Waveform</HoloChart>
    </GlassProvider>
  );
}
```

`GlassPanel` reads `--glass-blur` (fallback `roughness`) and `--glass-aberration` (fallback `chromaticAberration`) from computed CSS styles on mount.

## Exported API

All exports come from `src/index.ts`.

### Rendering & Sensors

- `SpatialEngine` — two-pass WebGL2 renderer (background FBO pass + SDF rounded-rect glass panel pass with Fresnel reflectance, refraction offset, chromatic aberration, specular highlight, and cursor proximity glow). Methods: `setBackgroundRenderer`, `addPanel`, `start`, `stop`, `dispose`.
- `GlassPanelConfig` — panel geometry and shader configuration type.
- `ParallaxTracker` — mouse and `DeviceOrientationEvent` listener with lerped cursor/pitch/yaw state. Methods: `start`, `stop`, `update`, `getViewMatrix`, `getLightPosition`.
- `SensorData` — `{ cursorX, cursorY, pitch, yaw }`.

### React Components

- `GlassProvider` — mounts the background `<canvas>`, initializes and disposes `SpatialEngine`, and provides it via React context.
- `GlassPanel` — registers a panel with `SpatialEngine` using its bounding rect and CSS custom properties.
- `GlassCard` — `GlassPanel` preset with default `depth = 200`, `cornerRadius = 16`.
- `GlassButton` — `<button>` wrapping a `GlassPanel` with default `depth = 300`, `cornerRadius = 8`.
- `HoloChart` — `GlassPanel` preset with default `depth = 150`, `cornerRadius = 12`, `tint = [0, 0.5, 1, 0.4]`.

### Accessibility & Spatial Utilities

- `PhantomDOM` — manages a hidden or hit-box overlay DOM mirror synced via `matrix3d(...)` or `left`/`top` transforms. Methods: `addElement`, `updateElement`, `syncSpatialTransform`, `removeElement`, `getElement`, `hasElement`, `getElementCount`, `getAllIds`, `cleanup`.
- `SpatialTransform` — `{ x, y, width, height, matrix4x4? }`.
- `SpatialLayout` — static helpers: `snapToSubpixel`, `snapSpatialTransform`, `clampSpatialBounds`, `containsPoint`.
- `SpatialMatrix` — static 4x4 helpers: `EPSILON`, `identity`, `determinant`, `invert`, `projectPoint`.
- `intersectRayPlane`, `computeGazeRay`, `Ray3D`, `SpatialPlane`, `RaycastHit` — 3D ray-plane intersection and gaze ray utilities.
- `getRelativeLuminance`, `getContrastRatio`, `passesWcagAA`, `passesWcagAAA`, `RGB` — WCAG 2.1 luminance and contrast ratio checks.

## Known Limitations

- `SpatialEngine` draws panels in insertion order (back-to-front sorting is not implemented).
- `GlassPanel` registers its config in `useEffect` and does not automatically update or remove previously added panels on resize or unmount.
- `--border-glow-color` is not wired into `glass.frag.ts`; the cursor proximity glow color is fixed cyan.

## Development

```bash
npm install
npm test
npm run typecheck
npm run build
```

## License

Apache License 2.0 © [n1khy](https://github.com/n1khy). See [LICENSE](LICENSE) and [NOTICE](NOTICE).
