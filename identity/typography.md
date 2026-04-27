# Typography

A two-typeface system. Heavy structural contrast between sans display and serif body.

---

## Trip Sans (Display)

A bold, geometric sans-serif. Heavy weights are the default — Trip Sans is meant to be **loud**.

**Use for:**
- All headings and display text
- Wordmarks
- Press, logos
- Captions (when sans contrast is needed)
- UI labels in caps (buttons, nav)

**Weights:**
- Black/Heavy (900) — primary display headlines
- Bold (700) — sub-display, button text
- Regular (400) — UI captions, small labels

**Voice:** Loud. Confident. Structural. A Trip Sans headline should fill its container.

**Composition:**
- Headlines often sit alongside or beneath an italic Awesome Serif kicker in cherry orange
- Pair with a thin horizontal underline beneath the headline (signature)
- Tracking: tight to default. Display sizes can be slightly negative tracking (-0.01 to -0.02em).

**Fallback stack:**
```css
font-family: 'Trip Sans', 'Helvetica Neue', 'Anton', 'Archivo Black', 'Arial Black', sans-serif;
```

**Google Fonts substitutes (when Trip Sans unavailable):**
- `'Anton'` — closest match for display weight
- `'Archivo Black'` — alternative geometric weight
- `'Inter'` (Black) — modern fallback if geometric unavailable

---

## Awesome Serif (Body & Decorative)

A modern serif with elegant italic. Carries personality, especially in italic.

**Use for:**
- All body copy
- Captions
- Web copy
- Decorative italic kickers (often in cherry orange above a Trip Sans headline)
- Pull quotes (italic, large)

**Weights:**
- Regular (400) — body
- Italic — decorative kickers, pull quotes
- Bold — emphasized body (sparingly)

**Composition:**
- Body sets long-form text comfortably at 16-18px on digital, ~70-character measure
- Italic kickers in cherry orange are a signature element — small caps-style superscript labels above big Trip Sans headlines
- Avoid bold italic — choose one emphasis style

**Fallback stack:**
```css
font-family: 'Awesome Serif', 'Tiempos Text', 'Fraunces', 'Charter', 'Georgia', serif;
```

**Google Fonts substitutes (when Awesome Serif unavailable):**
- `'Fraunces'` — closest match for elegant italic
- `'Playfair Display'` — alternative for display-scale italic
- `'Charter'` (system) — solid body fallback

---

## Type Scale

Recommended scale for digital products (web, app, slides). Print can scale up significantly.

| Token | Size | Line Height | Weight | Style | Use |
|---|---|---|---|---|---|
| `display-xl` | 96px | 1.0 | 900 | Trip Sans | Hero headlines |
| `display-lg` | 72px | 1.05 | 900 | Trip Sans | Section headers |
| `display-md` | 56px | 1.1 | 800 | Trip Sans | Sub-section headers |
| `display-sm` | 40px | 1.15 | 800 | Trip Sans | Card / module titles |
| `display-italic` | 32px | 1.2 | 400 italic | Awesome Serif | Decorative kickers, pull quotes |
| `body-lg` | 18px | 1.5 | 400 | Awesome Serif | Long-form body |
| `body-md` | 16px | 1.55 | 400 | Awesome Serif | Default body |
| `body-sm` | 14px | 1.5 | 400 | Awesome Serif | Captions, supporting text |
| `caption` | 12px | 1.4 | 400 | Awesome Serif | Fine print, metadata |

Mobile scaling: display sizes scale down 30-40% on mobile. A 96px desktop hero becomes ~56-64px on mobile. Body sizes stay constant.

---

## Signature Composition Patterns

### Pattern 1: Kicker + Display + Rule
The most-used composition in the brand book.

```
[italic Awesome Serif kicker, cherry orange, ~32px]    e.g.,  Our
[Trip Sans Black display, ~72-96px, charcoal]          e.g.,  MISSION
[thin 1-2px charcoal rule beneath the headline only, extending to width of headline]
[Awesome Serif body, ~18px, charcoal, ~70 char measure]
```

### Pattern 2: Page Header (editorial documents)
At the top of every spread/page in long-form documents:

```
[Awesome Serif body-sm, charcoal] Asterisk Create     [center: section name, body-sm]     [right: page number, body-sm]
[thin 1px charcoal rule, full width]
```

### Pattern 3: Section Number Hero
Used at the start of each major section in the brand book:

```
[Large circle, off-white on charcoal background]
  [Trip Sans Bold, large] 0X.
  [Trip Sans Bold, smaller] SECTION NAME
```

### Pattern 4: Two-column headline split
Two parallel headlines side-by-side (often used for Mission / Vision, UVP / Elevator Pitch):

```
[col 1: kicker + display + rule + body]    [col 2: kicker + display + rule + body]
```

---

## Don'ts

- Don't set body copy in Trip Sans. Body is *always* Awesome Serif.
- Don't use more than two type styles in a single composition (one display + one body is the rule).
- Don't use bold italic — pick one emphasis dimension.
- Don't use a third typeface for "variety." The two-typeface contrast IS the variety.
- Don't use uppercase Trip Sans for body copy (cap-height is exhausting at body scale). Display caps only.
- Don't use thin Trip Sans weights — Trip Sans is meant to be heavy. Use Awesome Serif when lighter weight is needed.
