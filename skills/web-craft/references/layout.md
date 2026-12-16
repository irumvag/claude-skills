# Layout & typography

## Grid
```css
.grid{display:grid;grid-template-columns:repeat(12,1fr);gap:clamp(.75rem,1.5vw,1.5rem);padding-inline:var(--gutter)}
```
Place text in 6–8 columns, never full width. Offset headings (start col 1, body col 7) for editorial tension.

## Type scale (fluid)
```css
--fs-label:.75rem;                       /* UPPERCASE, tracking .08em */
--fs-body:clamp(1rem,.95rem + .25vw,1.125rem);
--fs-h3:clamp(1.5rem,1.2rem + 1vw,2rem);
--fs-h2:clamp(2.5rem,1.5rem + 4vw,5rem);
--fs-display:clamp(3.5rem,2rem + 8vw,11rem); /* line-height .9, tracking -0.04em */
```

## Section patterns
- **Hero** — display headline, one line of support, one CTA + text link, label row (`(01) Index — 2026`). Optional thumbnail strip or reel badge.
- **Index list** — rows `0001 · Name · Category · Year`, hairline borders, hover fills row with accent from cursor direction.
- **Showcase grid** — 2–3 col cards, `aspect-ratio:16/10`, title + tag below, density toggle (II / III).
- **Live demo** — component on the left, control panel (toggles, sliders, readouts) on the right.
- **Statement** — one sentence at display size, words revealed on scroll.
- **Pricing** — 2–3 cards, billing toggle, "Most popular" badge.
- **FAQ** — accordion with filter chips.
- **Footer** — huge wordmark across full width, small link columns, local time / status label.
