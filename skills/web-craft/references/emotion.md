# Designing for feeling

Great sites are remembered for how they *felt*. Decide the emotion first, then pick motion, sound and 3D to serve it.

## 1. Pick one emotion
| Target feeling | Motion | Palette/light | Sound |
|---|---|---|---|
| Calm, luxury | slow (1.2–2s), `expo.out`, small distances | warm neutrals, soft HDRI | low ambient pad |
| Excitement, energy | fast, overshoot (`back.out`), big scale | high contrast, saturated accent | punchy clicks |
| Wonder, discovery | reveals, particles, camera travel | dark with glowing accent | airy whooshes |
| Joy, play | elastic, physics, cursor toys | bright, rounded | pops, bounces |
| Trust, clarity | minimal, linear-ish, no surprises | light, one cool accent | none |

## 2. Story beats (scroll = timeline)
1. **Hook** (0–3s): preloader → hero reveal. One memorable visual moment.
2. **Invite**: a cue to act — "scroll", "drag", cursor changes.
3. **Reward**: each scroll chapter gives a visual payoff (object transforms, camera moves, text resolves).
4. **Climax**: the biggest moment — product assembled, world revealed.
5. **Calm exit**: footer slows down, big wordmark, clear CTA.

## 3. Feedback makes it feel alive
- Everything reacts: cursor proximity, hover, scroll velocity (skew/stretch by velocity, clamp ±5°)
- Inertia everywhere — nothing starts or stops instantly
- Custom cursor that changes per context (`View`, `Drag`, `Play`)
- Sound, off by default, with a visible toggle; tie it to interactions (Howler.js)
- Haptics on mobile where supported (`navigator.vibrate(10)`) — sparingly

## 4. Craft details
- Preloader shows real progress and lasts < 3s
- Page transitions keep continuity (shared element morph, the 3D object persists across pages)
- Idle state: the scene breathes (subtle float/noise) when the user stops
- Easter eggs reward curiosity (Konami code, hidden interaction)
- Copy has a voice — short, human, confident

## 5. Don't break the feeling
- Never block content behind animation for > 3s
- Never hijack scroll speed so much it feels broken
- Keep text readable over 3D (contrast scrim, `mix-blend-mode: difference` for labels)
- Always provide reduced-motion and low-power fallbacks
