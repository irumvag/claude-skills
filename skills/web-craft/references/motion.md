# Motion recipes (GSAP + Lenis)

```bash
npm i gsap lenis
```

## Smooth scroll synced with ScrollTrigger
```js
import Lenis from 'lenis'; import gsap from 'gsap'; import {ScrollTrigger} from 'gsap/ScrollTrigger';
gsap.registerPlugin(ScrollTrigger);
const lenis = new Lenis({lerp:.1});
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add(t => lenis.raf(t*1000)); gsap.ticker.lagSmoothing(0);
```

## Reduced motion guard
```js
const mm = gsap.matchMedia();
mm.add('(prefers-reduced-motion: no-preference)', () => { /* all animations here */ });
```

## Line / word reveal
```js
import {SplitText} from 'gsap/SplitText'; gsap.registerPlugin(SplitText);
document.querySelectorAll('[data-reveal]').forEach(el=>{
  const s = SplitText.create(el,{type:'lines',mask:'lines'});
  gsap.from(s.lines,{yPercent:110,duration:1,ease:'expo.out',stagger:.08,
    scrollTrigger:{trigger:el,start:'top 85%'}});
});
```

## Scroll-scrubbed word highlight
```js
gsap.from(SplitText.create('[data-scrub]',{type:'words'}).words,
 {opacity:.15,stagger:.05,scrollTrigger:{trigger:'[data-scrub]',start:'top 80%',end:'bottom 40%',scrub:true}});
```

## Inertial draggable slider (lerp)
```js
let target=0,current=0,drag=false,startX=0,startT=0;
const track=document.querySelector('.track'), max=()=>track.scrollWidth-innerWidth;
addEventListener('pointerdown',e=>{drag=true;startX=e.clientX;startT=target});
addEventListener('pointermove',e=>{if(drag)target=startT+(e.clientX-startX)*1.5});
addEventListener('pointerup',()=>drag=false);
gsap.ticker.add((t,dt)=>{target=gsap.utils.clamp(-max(),0,target);
  current+= (target-current)*(1-Math.pow(1-.1,dt/16.67)); // frame-rate independent
  track.style.transform=`translate3d(${current}px,0,0)`});
```

## Magnetic button
```js
document.querySelectorAll('[data-magnetic]').forEach(b=>{
  const x=gsap.quickTo(b,'x',{duration:.4,ease:'power3'}),y=gsap.quickTo(b,'y',{duration:.4,ease:'power3'});
  b.addEventListener('pointermove',e=>{const r=b.getBoundingClientRect();
    x((e.clientX-r.left-r.width/2)*.3);y((e.clientY-r.top-r.height/2)*.3)});
  b.addEventListener('pointerleave',()=>{x(0);y(0)});
});
```

## Directional hover fill (index rows)
```css
.row{position:relative;overflow:hidden}
.row::before{content:"";position:absolute;inset:0;background:var(--accent);transform:scaleY(0);transform-origin:var(--o,bottom);transition:transform .45s var(--ease-out)}
.row:hover::before{transform:scaleY(1)}
```
```js
row.addEventListener('pointerenter',e=>{const r=row.getBoundingClientRect();
  row.style.setProperty('--o', e.clientY < r.top+r.height/2 ? 'top':'bottom')});
```

## Rotating circular badge
```html
<svg viewBox="0 0 100 100" class="badge"><path id="c" d="M50 50m-38 0a38 38 0 1 1 76 0a38 38 0 1 1-76 0" fill="none"/>
<text font-size="9" letter-spacing="2"><textPath href="#c">SCROLL TO EXPLORE • SCROLL TO EXPLORE •</textPath></text></svg>
```
```css
.badge{animation:spin 20s linear infinite}@keyframes spin{to{rotate:360deg}}
```

## Preloader → hero
Counter 0→100 (`gsap.to(obj,{v:100,snap:'v'})`), then panel `yPercent:-100` with `expo.inOut`, then hero line reveal. Keep under 2s total; skip on repeat visits (`sessionStorage`).

## Page transition
Overlay panel: on link click, `scaleY 0→1` (origin bottom), navigate, then `scaleY 1→0` (origin top). Use View Transitions API where supported, or Barba.js / framework router hooks.

## Easing & timing
| Use | Ease | Duration |
|---|---|---|
| Reveals | `expo.out` | 0.9–1.2s |
| Hovers | `power3.out` | 0.3–0.45s |
| Panels/transitions | `expo.inOut` | 0.8–1s |
| Playful | `elastic.out(1,.5)` | 1.2s — sparingly |
