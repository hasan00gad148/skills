---
name: threejs-webgl
description: Build studio-quality, performant, leak-free Three.js / WebGL scenes, interactive product showcases, instanced particle systems, and custom GLSL shaders.
---

# Three.js & WebGL Production Craft

## 1. Preflight & Architecture Alignment
1. Inspect `package.json`: check `three` version and whether `@react-three/fiber` + `@react-three/drei` are installed. Match the repo—never mix raw imperative Three.js loops with R3F in the same component or install R3F unasked.
2. Use modern ES module paths (`import { OrbitControls } from 'three/addons/controls/OrbitControls.js';`) on Three.js r150+.

## 2. Renderer, Color Management & Tone Mapping
- Create `new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance', alpha })` (`alpha: true` only when compositing transparently over HTML).
- Cap pixel ratio: `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` (DPR 3 burns 2.25× fragment fill for minimal visual return).
- Enable physically accurate tone mapping and color space:
  - `renderer.outputColorSpace = THREE.SRGBColorSpace;`
  - Prefer `THREE.AgXToneMapping` (Three.js r160+, preserves hue in bright highlights without orange/yellow clipping); fall back to `THREE.ACESFilmicToneMapping` on older versions. Tune `toneMappingExposure` (`0.95–1.15`).
  - Set `texture.colorSpace = THREE.SRGBColorSpace` **only** on albedo/emissive maps. Keep `normalMap`, `roughnessMap`, `metalnessMap`, and `aoMap` in linear (`NoColorSpace`).

## 3. Studio Look-Dev: Lighting, Materials & Atmosphere
Never light a scene with a flat bright `AmbientLight`. Build deliberate studio lighting:
- **Environment Reflections (IBL):** Generate a lightweight procedural PMREM environment via `PMREMGenerator` + `RoomEnvironment` (works 100% offline with zero external `.hdr` fetch failures) and assign `scene.environment` with moderate `scene.environmentIntensity = 0.6–0.9`.
- **3-Point Light Rig:**
  1. Soft `HemisphereLight(skyColor, groundColor, 0.4)` for natural bounce.
  2. Warm/neutral key `DirectionalLight` at a 3/4 elevation angle (`castShadow = true`).
  3. Cool or contrasting **rim light** (`DirectionalLight` or `SpotLight` behind the subject) to carve a crisp silhouette out of dark backgrounds.
- **PBR Material Polish:** Use `MeshPhysicalMaterial` / `MeshStandardMaterial`. Avoid uniform `roughness: 0.5` ("default plastic"). Vary roughness (`0.12–0.25` glossy ceramic/lacquer, `0.35–0.55` brushed metal, `0.75–0.92` matte stone/paper), keep `metalness` binary (`0.0` dielectrics, `0.9–1.0` bare metals), and leverage `clearcoat`, `sheen`, `transmission` + `ior` + `thickness` for glass/coated surfaces.
- **Shadows & Grounding:** Enable `PCFSoftShadowMap`, tighten the directional shadow camera frustum (`left/right/top/bottom/near/far`) tightly around the subject, use `1024` or `2048` map resolution, and set `shadow.bias = -0.0004` + `shadow.normalBias = 0.02` to eliminate shadow acne. Ground floating objects with a soft radial-faded floor or `ShadowMaterial` plane + subtle `THREE.FogExp2(bgColor, density)` to melt horizon seams.

## 4. Exact Camera Framing & Depth Precision
- Compute framing from geometry bounds instead of guessing coordinates:
  ```js
  const box = new THREE.Box3().setFromObject(root);
  const size = box.getSize(new THREE.Vector3());
  const center = box.getCenter(new THREE.Vector3());
  const fov = THREE.MathUtils.degToRad(camera.fov);
  const fitH = (size.y / 2) / Math.tan(fov / 2);
  const fitW = (size.x / 2) / (Math.tan(fov / 2) * camera.aspect);
  const dist = Math.max(fitH, fitW) * 1.3 + size.z / 2;
  camera.position.set(center.x + dist * 0.35, center.y + dist * 0.25, center.z + dist);
  camera.lookAt(center);
  ```
- Keep frustum `near` / `far` tight (e.g., `near: 0.1`, `far: 100` for normal scenes). Never set `near: 0.0001` with `far: 100000`—logarithmic depth precision collapses near the camera and causes severe z-fighting.
- With `OrbitControls`: set `enableDamping = true`, `dampingFactor = 0.06`, call `controls.update()` every frame, and clamp `minDistance`, `maxDistance`, and `maxPolarAngle` so users cannot clip inside meshes or under floors.

## 5. Performance, Instancing & Custom Shaders
- **Draw-call budget:** Batch > 20 identical objects with `THREE.InstancedMesh` (+ `InstancedBufferAttribute` for per-instance color/phase). Never spawn 500 individual `Mesh` nodes.
- **Zero-allocation frame loop:** Pre-allocate `Vector3`, `Matrix4`, `Quaternion`, `Object3D`, and `Color` scratch variables outside `tick()`.
- **Clamped Delta Time:** Always clamp `const dt = Math.min(clock.getDelta(), 0.05);` so switching browser tabs never explodes physics or animation state.
- **Shader Craft:**
  - Add subtle Fresnel rim glow for sci-fi/glass/stylized objects: `float fresnel = pow(1.0 - clamp(dot(N, V), 0.0, 1.0), 3.0);`.
  - Add tiny screen-space dither noise (`±0.5 / 255.0`) on dark smooth shader gradients to eliminate ugly 8-bit color banding.
  - **Selective Bloom:** Set `UnrealBloomPass` threshold >= `1.0`, give glowing accents `toneMapped: false` and `emissiveIntensity: 2.0+` (or HDR color > `1.0`) so only true emitters bloom while UI/surfaces stay razor-sharp.

## 6. Resize, Offscreen Pause & Bulletproof VRAM Disposal
- Observe the **canvas container** with `ResizeObserver` (not just `window.resize`):
  ```js
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  renderer.setSize(width, height, false);
  ```
- Pause rendering when `document.hidden` is true or when `IntersectionObserver` reports the canvas is offscreen.
- **Mandatory `dispose()` Teardown** on unmount/navigation:
  1. `renderer.setAnimationLoop(null)`
  2. Disconnect `ResizeObserver` / `IntersectionObserver` and remove DOM listeners.
  3. `controls?.dispose()`, dispose `PMREMGenerator` and any `EffectComposer` / `WebGLRenderTarget`s.
  4. Traverse `scene`: dispose every `geometry`, every `material` (handle `Array.isArray(m)`), and every texture property (`map`, `normalMap`, `roughnessMap`, `metalnessMap`, `aoMap`, `emissiveMap`, `alphaMap`, `envMap`).
  5. Call `renderer.dispose()` and remove the canvas if created dynamically.
- Handle `webglcontextlost` (`e.preventDefault()`) and wrap WebGL initialization in `try/catch` with a clean HTML/CSS fallback.
- Put HTML HUD overlays inside a sibling wrapper with `pointer-events: none` (and `pointer-events: auto` only on interactive buttons/controls). Stop idle camera drift/turntables under `prefers-reduced-motion: reduce` while keeping manual OrbitControls usable.
