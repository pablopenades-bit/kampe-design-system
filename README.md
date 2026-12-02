> **ARCHIVADO (2-dic-2026). No usar.** Este es el design system v1 (junio de 2026) y ya no es la referencia.
> La fuente de verdad de la marca es el Design System v2 «El camino», en el repo de la web:
> `TechKampe/web` → `docs/design-system-v2/README.md` y `components/v2/v2.css`.
> En Claude, usa el design system «Kämpe Design System» (default de la organización).

# Kämpe Design System

Production stylesheet for the Kämpe brand — navy + white base with cinematic boldness: deep-navy stage, heavy Manrope-caps display layer, Instrument Serif for soul, yellow as the single accent.

## Usage

Add the font links to your `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Instrument+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<link rel="stylesheet" href="kampe.css">
```

## Color palette

| Token | Value | Role |
|---|---|---|
| `--navy` | `#0A224D` | Standard navy surface |
| `--navy-deep` | `#060E28` | Cinematic primary surface (hero, CTA, footer) |
| `--yellow` | `#EDCD45` | The accent — CTA, energy, emphasis on dark |
| `--teal` | `#3E8C78` | Secondary accent (fills, large text) |
| `--teal-light` | `#5CC7AC` | Positive, accent text on dark |
| `--coral` | `#E7566D` | Accent rule, alerts (fill only) |
| `--off-white` | `#F4F1EA` | Primary light surface |
| `--gray` | `#444444` | Secondary text on light |
| `--dark` | `#212121` | Primary text on light |

**Contrast contract (WCAG AA+):**
- On dark surfaces (`section--deep`, `section--navy`): all text is `#FFFFFF`.
- Yellow, teal, coral are fills and graphic accents — never small text on light backgrounds.

## Type system

| Class | Family | Role |
|---|---|---|
| `.t-display` | Manrope 800, all-caps | High-impact statement layer |
| `.t-serif` | Instrument Serif | Soul, warmth, authority |
| `.t-serif-i` | Instrument Serif italic | Quotes, emphasis |
| `.eyebrow` | Instrument Sans 600, caps | Section labels |
| `.t-lead` | Manrope | Lead body copy |
| `.t-ui` | Instrument Sans 600 | Buttons, labels, nav |

## Components

- **Buttons** — `.btn--primary` (yellow), `.btn--cta` (teal), `.btn--ghost` (white outline), `.btn--ghost-dark` (navy outline)
- **Pills** — `.pill--elec` (yellow/Electricidad), `.pill--font` (teal/Fontanería), `.pill--clima` (coral/Climatización), `.pill--aero` (navy/Aerotermia)
- **Cards** — `.card--white`, `.card--navy`, `.card--deep`, `.card--teal`
- **Media** — `.media` with B&W photo treatment + `.media__bar` accent
- **Stats** — `.stats-grid` with `.stat__num` + `.stat__label`
- **Layout** — `.section--deep`, `.section--navy`, `.section--warm` surface modes
- **Nav** — `.nav` sticky dark nav
- **Hero** — `.hero__l1` (bold caps) + `.hero__l2` (italic serif, yellow)
- **Quote** — `.quote` with yellow left border
- **Motion** — `.rise` + `.d1`–`.d5` stagger delays
