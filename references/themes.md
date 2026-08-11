# Theme sheets

## Neutral premium (default — ship as-is)
The stock shadcn vite scaffold (base-nova / zinc-neutral, oklch, cssVariables:true) IS the neutral premium base. Do not modify surfaces. Canvas/panel relationship comes from the shell grammar, not from token edits.

## Brand accent (the ONLY edit)
In src/index.css, both blocks:
:root      → --primary: <brand>; --primary-foreground: near-white; --ring: <brand / 0.5>
.dark      → --primary: <brand, +0.10 L, −0.01..0.02 C>; --primary-foreground: dark ink; --ring: <brand / 0.55>

## Known brands
HUMAIN teal:  light oklch(0.58 0.11 178) · dark oklch(0.70 0.12 178)   (extracted from the HUMAIN Design Library .fig; destructive stays red)
Neutral-ink (Linear/T3 look): light oklch(0.26 0.015 270) · dark oklch(0.72 0.02 280)

## Charts
Use `var(--primary)` as the single series color; gradient fills at 0.28→0.02 opacity. Up-deltas = text-primary, down/bad = text-destructive. No multi-hue palettes unless data demands it.
