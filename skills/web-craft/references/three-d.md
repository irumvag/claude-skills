# 3D & WebGL — immersive sites

Trending award sites (Awwwards SOTD/SOTY, FWA) almost all share: a WebGL scene that reacts to scroll and cursor, cinematic lighting, post-processing, and DOM type layered on top.

## Stack
| Need | Use |
|---|---|
| Vanilla 3D | `three` (+ `three/addons`) |
| React | `@react-three/fiber` + `@react-three/drei` + `@react-three/postprocessing` |
| Lightweight WebGL / image effects | `ogl` |
| Physics | `@react-three/rapier` / `cannon-es` |
| Models | glTF/GLB, compressed with `gltf-transform` (Draco/Meshopt + KTX2 textures) |
| Authoring | Blender → GLB; Spline for quick scenes; Unicorn Studio / Rive for no-code motion |
| Debug | `lil-gui`, `stats.js`, `r3f-perf` |

## Scroll-driven camera (vanilla)
```js
import * as THREE from 'three'; import gsap from 'gsap'; import {ScrollTrigger} from 'gsap/ScrollTrigger';
const renderer = new THREE.WebGLRenderer({antialias:true,alpha:true,canvas:document.querySelector('#gl')});
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
const scene = new THREE.Scene(), camera = new THREE.PerspectiveCamera(35,innerWidth/innerHeight,.1,100);
camera.position.set(0,0,6);
gsap.timeline({scrollTrigger:{trigger:'main',start:'top top',end:'bottom bottom',scrub:1}})
  .to(camera.position,{z:2,y:.5,ease:'none'})
  .to(model.rotation,{y:Math.PI*2,ease:'none'},0);
gsap.ticker.add(()=>renderer.render(scene,camera));
```
`#gl` is `position:fixed; inset:0; z-index:-1; pointer-events:none`. DOM content scrolls over it.

## Cursor parallax / tilt (feel alive)
```js
const m={x:0,y:0}; addEventListener('pointermove',e=>{m.x=e.clientX/innerWidth*2-1;m.y=-(e.clientY/innerHeight*2-1)});
gsap.ticker.add((t,dt)=>{ const k=1-Math.pow(.92,dt/16.67);
  group.rotation.y+=(m.x*.3-group.rotation.y)*k; group.rotation.x+=(-m.y*.2-group.rotation.x)*k });
```

## R3F hero
```jsx
<Canvas dpr={[1,2]} camera={{fov:35,position:[0,0,6]}}>
  <Environment preset="city" />
  <Float speed={1.5} rotationIntensity={.4}><Model /></Float>
  <MeshTransmissionMaterial thickness={.5} roughness={.1} chromaticAberration={.05}/>   {/* glass look */}
  <EffectComposer><Bloom intensity={.4}/><Noise opacity={.03}/><Vignette/></EffectComposer>
</Canvas>
```
Sync with scroll via drei `<ScrollControls>` or by reading Lenis progress into a ref.

## Signature effects (and what they make users feel)
| Effect | Feeling | How |
|---|---|---|
| Image distortion on hover/scroll (wave, RGB shift) | tactile, liquid | `ogl`/three plane per image, fragment shader offset by velocity |
| Fluid / ink cursor | playful, alive | GPU fluid sim (stable fluids) on a full-screen quad |
| Particles forming a logo/shape | wonder, reveal | `THREE.Points`, lerp positions between sampled geometries |
| Glass / transmission objects | premium, calm | `MeshTransmissionMaterial`, HDRI environment |
| Noise gradient blob background | warmth, mood | simplex-noise vertex displacement on a sphere/plane |
| Scroll-driven 3D product story | desire, clarity | camera path on scrub timeline, chaptered text |
| Physics toys (drag, throw, collide) | joy, curiosity | rapier/cannon, pointer constraint |
| Explorable world / game-like portfolio | discovery, memorability | character controller, minimap, sound |
| Film grain + bloom + vignette | cinematic | post-processing, low opacity |

## Smooothy + WebGL slider
Smooothy (`pnpm i smooothy`, MIT) was built to stay in sync with WebGL.
```js
import Core from 'smooothy';
const slider = new Core(document.querySelector('[data-slider]'), {
  infinite:true, snap:true, lerpFactor:.3, scrollInput:true,
  onSlideChange:(cur,prev)=>{/* update captions */},
  onUpdate:(s)=>{ planes.forEach((p,i)=>p.material.uniforms.uProgress.value = s.progress) }
});
gsap.ticker.add(()=>slider.update());   // one loop for slider + render
```
HTML: `[data-slider]` contains only slides; `display:flex; overflow-x:hidden`; slides `flex-shrink:0`; no `gap` (pad an inner wrapper). Properties: `progress`, `currentSlide`, `target`, `current`, `deltaTime`. Methods: `goToNext()`, `goToPrev()`, `goToIndex(n)`, `destroy()`. Mapping slide velocity into a shader's bend/RGB-shift uniform gives the signature "stretchy" feel.

## DOM ↔ WebGL image sync
Measure each `<img>` with `getBoundingClientRect()` on resize, position a plane at the same pixel coordinates (orthographic camera or `fov` matched so 1 unit = 1px), update `y` from scroll every frame, hide the real image (`opacity:0`) once the texture loads.

## Performance budget
- DPR capped at 2 (1.5 on mobile); `powerPreference:'high-performance'`
- GLB < 2 MB, textures KTX2, ≤ 100 draw calls; use instancing
- Pause rendering when the canvas is off-screen or the tab hidden
- Detect low-end GPU (`detect-gpu`) → fall back to video/image
- Lazy-load the 3D bundle after first paint; show a designed preloader with real progress (`THREE.LoadingManager`)
- `prefers-reduced-motion`: freeze camera, keep a static render
