---
name: web-craft
description: Build premium, motion-rich websites in the style of studio sites like Osmo Supply, Annnimate, Smooothy and Details.so — editorial grids, tracked micro-labels, big statement headlines, inertial smooth scroll, draggable sliders, text reveals, page transitions and live-control demos. Use when designing or building a landing page, portfolio, product or studio website that should feel crafted rather than templated.
argument-hint: "[site type] [brand/product] [stack: html|react|next|vue|webflow]"
metadata:
  author: irumvag
  version: "1.0.0"
---

# Web Craft — premium website design & motion

<args>$ARGUMENTS</args>

Build sites that feel made by a creative-dev studio. Restraint in layout and colour, generosity in whitespace, and motion as the signature.

## When to Use
- New landing page, portfolio, agency/studio or product site
- "Make this site feel premium / award-worthy / less generic"
- Adding smooth scroll, sliders, text reveals, preloaders or page transitions

## Workflow
1. **Brief** — site type, audience, one-sentence promise, stack. Ask only if missing.
2. **Direction** — pick one direction from `references/directions.md` and write a short `DESIGN.md` (palette, type scale, grid, motion tokens).
3. **Structure** — plan sections, one job each (`references/layout.md`).
4. **Build static first** — semantic HTML, grid, type. It must look good with motion off.
5. **Layer motion** — smooth scroll, reveals, slider, hovers, transitions (`references/motion.md`).
6. **Polish & check** — run the checklist below.

## Core principles
1. One job per section, led by a short statement headline (often ending in a period).
2. Rigid 12-column grid, wide margins (`clamp(1rem, 4vw, 4rem)`); whitespace carries the luxury.
3. Pair huge sentence-case headlines with tiny tracked UPPERCASE labels (`letter-spacing: .08em`, 11–12px).
4. Editorial indices: `0001`, `(01)`, `( The Vault )`, `Step 1 / 4`.
5. Restrained palette: near-black + off-white + **one** accent. Offer dark and light.
6. Show the product moving, ideally with live controls — not static screenshots.
7. Motion is damped and inertial (lerp, `expo.out`, snap) — never linear.
8. Cards with fixed aspect ratios; hover reveals extra info (directional fills, image scale 1.04).
9. Ambient accents: slow rotating circular text badges, marquees.
10. Social proof as named quotes with avatar and role; logos in a quiet strip.
11. Pricing: two or three cards, billing toggle with "Save 20%", one highlighted plan.
12. Signature micro-interactions: magnetic buttons, custom cursor, preloader, page transitions.
13. Respect `prefers-reduced-motion`; keep it fast (LCP < 2.5s, no layout shift).
14. Avoid AI-template tells: no purple gradients, no emoji icons, no centred-everything, no generic 3-feature-card row with icons.

## Default stack
- Motion: **GSAP** (+ ScrollTrigger, SplitText) · smooth scroll: **Lenis**
- Slider: Smooothy, Embla or a custom lerp slider
- Framework: plain HTML/Vite, Next.js, Astro, Nuxt or Webflow — follow the user
- Fonts: one grotesk/neo-grotesk (Inter Display, Geist, Neue Montreal, PP Neue, Satoshi) + optional mono for labels

## Pre-ship checklist
- [ ] Looks finished with JS disabled / reduced motion
- [ ] One accent colour, contrast ≥ 4.5:1 for body text
- [ ] Type scale uses `clamp()`; headlines don't break awkwardly on mobile
- [ ] All animations use transform/opacity only
- [ ] Lenis + ScrollTrigger synced; ScrollTrigger refreshed after fonts/images load
- [ ] Keyboard focus states visible; slider usable by keyboard
- [ ] Images sized, lazy below fold, `aspect-ratio` set

## References
- `references/directions.md` — style directions and palettes
- `references/layout.md` — grid, type scale, section patterns
- `references/motion.md` — ready-to-use GSAP/Lenis snippets
- `references/inspiration.md` — reference sites and what to learn from each
