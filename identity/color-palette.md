# Color Palette

Primary palette is shades of black and white, with assistance from warm tones of red and yellow.

For machine-readable tokens see `tokens/colors.css` (CSS variables) and `tokens/design-tokens.json` (W3C draft format).

---

## Primary Colors

### Off White — `#f5f5f5`
- RGB: 245, 245, 245
- CMYK: 2.74, 1.73, 1.73, 0
- **Role:** Primary light surface. Default page background. Soft contrast against charcoal.
- **Pairs well with:** Charcoal (default), cherry orange (accent), all photography.

### Flat Beige — `#ffeddc`
- RGB: 255, 237, 220
- CMYK: 0, 6.83, 11.59, 0
- **Role:** Warm secondary surface. Use for editorial sections, magazine-style spreads, or to soften areas of a long page that would otherwise be too stark.
- **Pairs well with:** Charcoal text, cherry orange italic kickers.
- **Avoid:** Don't use beige as the only background of an entire page — it reads warm and cozy in moderation but flat over large spans.

### Yellow — `#ffc128`
- RGB: 255, 193, 40
- CMYK: 0, 25.75, 93.38, 0
- **Role:** Logo color variant. Supportive warm accent. Use sparingly.
- **Pairs well with:** Charcoal (high contrast). Black asterisk on yellow is a signature combination.
- **Avoid:** Don't use yellow as a background for body copy — readability suffers. Don't combine yellow with cherry orange in the same composition unless intentionally rendering the logo's full color spectrum.

### Cherry Orange — `#eb3f0e`
- RGB: 235, 63, 14
- CMYK: 2, 89.51, 100, 0.2
- **Role:** Signature accent. The most recognizable brand color. Use for italic display kickers ("Our," "Brand," "Style," "Primary"), decorative underlines, focus states, single-word emphasis, accent CTAs.
- **Pairs well with:** Charcoal (default), off-white (high-impact), beige (warm continuum).
- **Avoid:** Don't set body copy in cherry orange — it's an *accent* color, not a body color. Don't use it on yellow backgrounds — vibrational.

### Charcoal — `#191919`
- RGB: 25, 25, 25
- CMYK: 72.69, 66.77, 65.31, 78.84
- **Role:** Primary dark. Body text on light surfaces. Dominant background for hero moments, dramatic sections, video poster frames.
- **Pairs well with:** Off-white (default), cherry orange (accent), flat beige (warm continuum), all photography.

---

## Semantic Roles

| Role | Default | Notes |
|---|---|---|
| Background | Off-white | or charcoal for dark moments |
| Foreground (body text) | Charcoal | or off-white on dark |
| Surface alt (warm sections) | Flat beige | sparingly |
| Accent (italic kickers, CTAs, focus) | Cherry orange | one accent per composition |
| Logo accent variant | Yellow | rare, intentional |
| Border | Charcoal at 12% opacity | for subtle separation |
| Border strong | Charcoal at 25% opacity | for emphasized separation |
| Rule (signature thin underlines) | Charcoal at 100% | 1-2px |
| Focus state | Cherry orange | ring or underline |

---

## Composition Rules

### One warm accent per composition
The brand's discipline is restraint. A composition with charcoal + off-white + a single cherry orange kicker reads premium. The same composition with cherry orange + yellow + beige all at once reads as decorative chaos.

### Black + white carry
The structure of every composition should work in pure black and white. Add warmth (orange, yellow, beige) to punctuate, never to compensate.

### High contrast for body text
Body copy must always be charcoal on off-white, charcoal on beige, or off-white on charcoal. Never body copy on yellow, never body copy in cherry orange.

### Cherry orange treatments — signature uses
- Small italic Awesome Serif kicker word above a Trip Sans display headline
- Decorative thin underline beneath a kicker (rare — usually rule lives beneath the headline, not the kicker)
- Single-word emphasis in body copy (rare, deliberate)
- Accent CTA on a charcoal or beige page (alternative to charcoal CTA)
- Focus state underline beneath active nav item or input

---

## Examples

### Editorial spread
```
Background: Off-white
Header rule + nav text: Charcoal
Section kicker: Italic Awesome Serif, cherry orange
Display headline: Trip Sans Black, charcoal, with thin charcoal underline
Body: Awesome Serif body-lg, charcoal
Pull-quote: Italic Awesome Serif display-italic, cherry orange
CTA: Charcoal background, off-white text
```

### Hero (dark mode)
```
Background: Charcoal
Section kicker: Italic Awesome Serif, cherry orange
Display headline: Trip Sans Black, off-white, with thin off-white underline
Subhead: Awesome Serif body-lg, off-white at 80% opacity
CTA: Cherry orange background, off-white text
```

### Warm editorial section
```
Background: Flat beige
Display headline: Trip Sans Black, charcoal
Body: Awesome Serif body-lg, charcoal
Decorative asterisk: Small cherry orange between paragraphs
```
