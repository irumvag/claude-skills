# Style directions

Pick one. Write it into the project's `DESIGN.md`.

| Direction | Feel | Palette | Type |
|---|---|---|---|
| **Studio Mono** (Osmo-like) | confident toolkit | `#0E0E0E` / `#F2F1EC` / accent `#FF4D00` | Neo-grotesk, tight tracking on headlines (-0.03em) |
| **Instrument** (Smooothy-like) | technical, documentary | `#111` / `#EDEDED` / accent `#3B5BFF` | Grotesk + mono labels, numeric indices |
| **Gallery** (Details-like) | curated, calm | `#FAFAF7` / `#161616` / accent `#FF6A2B` | Grotesk, small sizes, lots of grid |
| **Kinetic** (Annnimate-like) | playful, bold motion | `#0B0B0C` / `#F5F5F0` / accent `#C6FF3D` | Huge display headlines, statement copy ending in "." |
| **Editorial Warm** | portfolio, personal | `#1C1A17` / `#EFE9DF` / accent `#B4532A` | Serif display (e.g. Instrument Serif) + grotesk body |

## Tokens template
```css
:root{
  --bg:#F2F1EC; --fg:#0E0E0E; --muted:color-mix(in srgb,var(--fg) 55%,transparent);
  --accent:#FF4D00; --line:color-mix(in srgb,var(--fg) 12%,transparent);
  --radius:.5rem; --gutter:clamp(1rem,4vw,4rem);
  --ease-out:cubic-bezier(.16,1,.3,1); --ease-io:cubic-bezier(.65,0,.35,1);
  --dur-fast:.3s; --dur:.7s; --dur-slow:1.2s;
}
[data-theme=dark]{--bg:#0E0E0E;--fg:#F2F1EC}
```
