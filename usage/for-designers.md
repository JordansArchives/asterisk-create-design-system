# For Designers

How to design on-brand for Asterisk Create.

---

## Before you design

1. Read `DESIGN.md` — the keystone design system file.
2. Read `identity/color-palette.md` and `identity/typography.md` for the foundations.
3. Read `identity/logo-system.md` if logos are involved.
4. Pull tokens from `tokens/colors.css` (CSS) or `tokens/design-tokens.json` (JSON).

---

## Core principles

- **Lean into minimal, clean design** with bold headers and lots of breathing room.
- **Use texture and natural color palettes** — avoid anything overly corporate or trend-chasing.
- **Design should feel editorial:** think art gallery meets creative studio, not Canva template factory.

---

## Hard rules

1. **Logo color discipline:** Logo only renders in white, charcoal, yellow, or cherry orange. Never any other color.
2. **Typography pairing:** Trip Sans for display only. Awesome Serif for all body. Never set body in Trip Sans.
3. **One warm accent per composition.** Don't stack yellow + cherry orange + beige unless intentionally rendering the logo's full spectrum.
4. **Flat is default.** No gradients, no glassmorphism, no rounded pill buttons, no heavy drop shadows.
5. **Square or barely-rounded corners.** 0-8px radius. Never pills or fully rounded buttons.

---

## Signature compositions

### Pattern: Italic kicker + bold display + thin rule

The brand's most-used composition.

```
Our                                         ← italic Awesome Serif, cherry orange, ~32px
MISSION                                     ← Trip Sans Black, ~72-96px, charcoal
─────────────────                           ← thin charcoal rule beneath the headline only
[body copy in Awesome Serif body-lg]        ← ~70 char measure
```

Use this for:
- Page heroes
- Section headers
- Slide titles
- Brochure / deck spreads

### Pattern: Editorial page header

Top of every long-form spread:

```
Asterisk Create        Section Name        Page #
─────────────────────────────────────────────────
```

Use this for:
- Long-form decks
- PDFs
- Brand book-style documents

### Pattern: Asymmetric image collage

Multiple photos overlapping, off-center, breaking grid intentionally. Editorial magazine spreads use this — don't force perfect grids when an editorial layout serves better.

---

## Surface palette

Default backgrounds:
- **Off-white** (`#f5f5f5`) — primary
- **Charcoal** (`#191919`) — hero / dramatic moments
- **Flat beige** (`#ffeddc`) — warm editorial sections (sparingly)

Body text:
- **Charcoal** on light surfaces
- **Off-white** on charcoal

Accent:
- **Cherry orange** (`#eb3f0e`) for italic kickers, decorative underlines, focus states, accent CTAs
- **Yellow** (`#ffc128`) only for logo treatments

---

## Layout rhythm

Use the 8pt spacing scale:
```
4 / 8 / 16 / 24 / 40 / 64 / 96 / 128
```

Section transitions use generous vertical space (96px+ on desktop).

Don't cram. A hero should breathe.

---

## Photography in design

- Use the brand's photography style (see `identity/photography-style.md`).
- Real members, real BTS, shot on film, warm grade.
- Avoid stock photography. Avoid generic "creator economy" tropes.
- Editorial collage > grid. Allow overlap, allow asymmetry.

---

## Don'ts

- Don't use rounded pill buttons.
- Don't use gradient backgrounds (flat colors only, except for occasional radial sun-burst inside illustrative icons).
- Don't use glassmorphism, neumorphism, or material design depth effects.
- Don't crop the asterisk star such that arm count changes.
- Don't stack multiple accents in one composition.
- Don't use stock photography or AI-generated polish-mode imagery.
- Don't add drop shadows as decoration. Shadows are reserved for elevation states (modal, hover-card).
- Don't treat verticals as primary unless designing for vertical-native platforms (Reels, TikTok).
- Don't ship a design without a strong typographic hierarchy.

---

## Quick checklist

Before you ship a design, verify:

- [ ] Trip Sans for display, Awesome Serif for body
- [ ] One warm accent maximum
- [ ] Generous whitespace
- [ ] Square or barely-rounded corners (0-8px)
- [ ] Flat — no gradients, no glassmorphism
- [ ] Photography is on-brand (film, BTS, real, warm)
- [ ] Logo (if used) is in approved color and uncropped
- [ ] Body text is high-contrast (charcoal-on-light or off-white-on-dark)
- [ ] Hierarchy is strong — the eye knows where to go
- [ ] It feels editorial, not consumer-app
