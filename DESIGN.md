# Asterisk Create — Design System

> Single-shot design system for Claude Design and other AI agents. Ingest this file to scaffold designs anchored to the Asterisk Create brand.

**Tagline:** For Creatives, By Creatives
**Mission:** Educate the next generation of Creative Professionals through modern tools, mentorship, and creative community — so they can build fulfilling, financially sustainable careers doing what they love.
**Vision:** Become the all-in-one creative program that takes creative professionals from their first step to full creative and financial freedom.

---

## 1. Visual Theme & Atmosphere

**Mood:** Editorial. Art gallery meets creative studio. Confident, grounded, raw.
**Density:** Generous whitespace. Bold typographic headers carry the page. Content breathes.
**Tone of design:** Premium without being precious. Cultural without being trendy. Made by people who actually shoot, edit, and design — not a Canva template factory.

**The feeling:** When a creative scrolls past a thousand pieces of content and stops on yours, what they feel is *recognition* — distinct, distilled, unmistakably ours. We optimize for trust and memorability, not virality.

**Anti-patterns to avoid:**
- Corporate sterility, flat dashboard aesthetics
- Trend-chasing visuals (gradient blobs, glassmorphism for its own sake)
- Overly polished SaaS look
- Stock photography vibes, generic "creator economy" tropes
- Heavy decoration without intent

---

## 2. Color Palette & Roles

Primary palette is shades of black and white, with assistance from warm tones of red and yellow. Black/white carry the system; warm accents punctuate.

| Token | Hex | RGB | Role |
|---|---|---|---|
| `--color-charcoal` | `#191919` | 25, 25, 25 | Primary dark / body text on light surfaces / dominant background for hero moments |
| `--color-off-white` | `#f5f5f5` | 245, 245, 245 | Primary light surface / body background / soft contrast against charcoal |
| `--color-flat-beige` | `#ffeddc` | 255, 237, 220 | Warm secondary surface / editorial sections / softens harsh white |
| `--color-yellow` | `#ffc128` | 255, 193, 40 | Logo color variant / supportive accent / warm highlight |
| `--color-cherry-orange` | `#eb3f0e` | 235, 63, 14 | Signature accent — italic display type, key highlights, attention markers, decorative underlines |

**Semantic roles:**
- **Background (default):** `--color-off-white` or `--color-charcoal` (dark-mode equivalent)
- **Foreground (default):** `--color-charcoal` on light, `--color-off-white` on dark
- **Accent (display italics, highlights, CTAs):** `--color-cherry-orange`
- **Surface alt (warm sections):** `--color-flat-beige`
- **Logo accent variant:** `--color-yellow`

**Usage rules:**
- Cherry orange is a *signature* — use it for italic display words ("Our," "Brand," "Style," "Primary"), section accents, decorative underlines, and small attention moments. Not for body copy.
- Beige is editorial warmth — use it sparingly for sections that want to feel like a magazine spread.
- Yellow is reserved for logo treatments and rare accent moments. Do not mix yellow + orange in the same composition unless intentionally rendering the logo's full color spectrum.
- Black + white + one warm accent is the default rhythm. Three or more accents in a single composition reads as decorative noise.

See `tokens/colors.css` and `tokens/design-tokens.json` for machine-readable formats.

---

## 3. Typography Rules

Two-typeface system. Heavy structural contrast between sans display and serif body.

### Trip Sans (Display)
- **Use for:** All headings, wordmarks, press, logos, captions
- **Weight:** Black/Heavy for primary display. Bold for sub-display. Regular for captions.
- **Voice:** Loud, confident, structural. Headlines should fill space.
- **Treatment:** Often paired with a thin underline rule beneath the headline.
- **Fallback stack:** `'Trip Sans', 'Helvetica Neue', 'Inter', 'Arial Black', sans-serif`
- **Google Fonts substitute (if Trip Sans unavailable):** `'Anton'` or `'Archivo Black'`

### Awesome Serif (Body & Decorative)
- **Use for:** All body copy, captions, web copy, italic display words ("Our," "Style," "Primary")
- **Style:** Modern serif with elegant italic. The italic carries personality and is often used in cherry-orange as a small superscript-style label above a Trip Sans headline.
- **Fallback stack:** `'Awesome Serif', 'Tiempos Text', 'Charter', 'Georgia', serif`
- **Google Fonts substitute:** `'Fraunces'` or `'Playfair Display'`

### Type Scale (recommended for digital)
```
--font-size-display-xl: 96px / 1.0  / weight 900  (Trip Sans Black) — hero headlines
--font-size-display-lg: 72px / 1.05 / weight 900  — section headers
--font-size-display-md: 56px / 1.1  / weight 800  — sub-section headers
--font-size-display-sm: 40px / 1.15 / weight 800  — card / module titles
--font-size-display-italic: 32px / 1.2 / italic   (Awesome Serif Italic) — decorative kickers
--font-size-body-lg: 18px / 1.5 / weight 400      (Awesome Serif) — long-form body
--font-size-body-md: 16px / 1.55 / weight 400     — default body
--font-size-body-sm: 14px / 1.5 / weight 400      — captions, supporting text
--font-size-caption: 12px / 1.4 / weight 400      — fine print, metadata
```

### Composition rules
- The signature lockup pattern: small italic Awesome Serif word in cherry orange (e.g., *Primary*) sitting above a massive Trip Sans headline (e.g., **COLORS**), separated by a thin horizontal rule beneath the headline.
- Body copy is always Awesome Serif. Never set body in Trip Sans.
- Avoid mixing more than two type styles in a single composition.

---

## 4. Component Stylings

### Buttons
- **Primary:** Charcoal background, off-white text, no border-radius (square corners) or minimal radius (4px), uppercase Trip Sans weight 700, generous horizontal padding.
- **Accent / CTA:** Cherry orange background, off-white text, same shape language.
- **Secondary:** Off-white background, charcoal text, 1px charcoal border.
- **Ghost / Tertiary:** Transparent, charcoal text, underline on hover.
- **States:** Hover lifts subtly (no glow, no shadow gimmicks). Active depresses 1-2px. Focus ring uses cherry orange.

### Cards
- Off-white or beige surface, charcoal text, square or barely-rounded corners (0-8px radius).
- Borderless by default; rely on background contrast and whitespace to separate.
- When a border is needed: 1px charcoal at low opacity (10-15%).
- Cards favor strong typographic hierarchy over chrome.

### Inputs
- Underline-only on light backgrounds (Awesome Serif, charcoal, 1px bottom border).
- Full-bordered on dark backgrounds.
- Cherry orange focus state.
- No rounded pill inputs — keep it editorial, not consumer-app.

### Nav
- Horizontal, lightweight, Trip Sans uppercase or Awesome Serif italic.
- Active state uses a thin cherry orange underline beneath the active item.
- Mobile collapse: full-screen overlay with charcoal background, off-white text, large display-scale links.

### Dividers / Rules
- Thin horizontal rules (1-2px charcoal) beneath display headlines is a *signature* element. Use liberally to anchor section structure.

---

## 5. Layout Principles

**Grid:** 12-column grid for web, 4-column for mobile. Wide gutters (24-32px). Editorial — willing to leave large negative space.

**Spacing scale (8pt baseline):**
```
--space-2xs: 4px
--space-xs:  8px
--space-sm:  16px
--space-md:  24px
--space-lg:  40px
--space-xl:  64px
--space-2xl: 96px
--space-3xl: 128px
```

**Whitespace rhythm:**
- Hero sections breathe. Don't cram. A single bold headline + short subhead + one CTA is a complete hero.
- Section transitions use generous vertical space (`--space-2xl` minimum).
- Display headlines often anchor to the left edge with the rule extending only beneath the text — not the full container.

**Asymmetry is welcome.** The brand book uses overlapping image collages, off-center compositions, and intentional imbalance. Don't force perfect grids when an editorial layout serves the moment better.

**Page header pattern:** Top of every spread/page has a thin horizontal rule with three labels:
- Left: Brand name ("Asterisk Create")
- Center: Section name ("Brand Essence", "Voice & Tone")
- Right: Page number or section index

This is a *signature* layout cue — use it on long-form documents, slides, PDFs.

---

## 6. Depth & Elevation

**Default:** Flat. Asterisk Create's design language is editorial print, not material design. Avoid drop shadows as a default.

**When elevation is needed:**
- Modal / overlay: Subtle shadow, 0 8px 32px rgba(25,25,25,0.12)
- Hover lift on interactive cards: 0 4px 16px rgba(25,25,25,0.08)
- Avoid layered shadows, glass morphism, or heavy depth effects

**Surface hierarchy is conveyed through:**
1. Color contrast (charcoal section vs off-white section)
2. Whitespace between elements
3. Type weight and scale
4. Thin rules and underlines

Not through shadows.

---

## 7. Do's and Don'ts

### DO
- Use bold Trip Sans headlines as the visual anchor of any composition.
- Pair italic Awesome Serif kickers in cherry orange above display headlines.
- Leave space. Editorial whitespace is the brand's calling card.
- Treat the asterisk star logo as a hero element when used — give it room.
- Use natural film photography, BTS moments, real people, warm color grading.
- Use thin horizontal rules to anchor section structure.
- Lead copy with "you" language and benefits, not features.
- Source imagery from real members, real teams, real shoots.

### DON'T
- Use gradient backgrounds, glassmorphism, or trend-chasing visual effects.
- Render the logo in any color outside the approved palette (white, black, yellow, cherry orange).
- Use stock photography that reads as generic "creator economy."
- Stack multiple bright accents — pick one warm accent per composition.
- Use rounded pill buttons, neumorphic cards, or heavy drop shadows.
- Set body copy in Trip Sans. Body is always Awesome Serif.
- Use sales-jargon copy ("unlock your full potential," "scale to 6 figures," "guaranteed results").
- Use emojis as primary visual elements. Use sparingly, only in casual community contexts.
- Crop the asterisk star such that arm count is altered. The star has a specific arm count — preserve it.

---

## 8. Responsive Behavior

**Breakpoints:**
```
--breakpoint-sm:  640px   (mobile)
--breakpoint-md:  768px   (tablet)
--breakpoint-lg:  1024px  (small desktop)
--breakpoint-xl:  1280px  (desktop)
--breakpoint-2xl: 1536px  (large desktop)
```

**Type scaling:**
- Display sizes scale down 30-40% on mobile. A 96px desktop hero becomes ~56-64px on mobile.
- Body sizes stay legible — minimum 16px body on mobile, never smaller.

**Touch targets:**
- Minimum 44x44px for any tappable element on mobile.
- Buttons grow vertical padding on mobile to ensure thumb-friendly hit areas.

**Layout collapse:**
- 12-col → 4-col on mobile.
- Multi-column editorial spreads stack vertically.
- Side-by-side hero compositions become sequential blocks.
- The page header pattern (brand / section / page-num) collapses to brand-only on mobile.

**Photography:**
- Always optimize for mobile-first viewing. Faces, hands, and product details should remain visible at small sizes.
- Avoid wide cinematic crops as primary mobile imagery — they lose meaning at small scale.

---

## 9. Agent Prompt Guide

Reusable prompts for generating new screens and assets that stay on-brand.

### Landing page hero
> Generate a landing page hero for Asterisk Create. Use the editorial brand system: charcoal background or off-white, Trip Sans display headline (left-aligned, ~80-96px), italic Awesome Serif kicker in cherry orange above the headline, thin horizontal rule beneath the headline, generous whitespace. Subhead in Awesome Serif body. Primary CTA in cherry orange or charcoal. No gradients, no glassmorphism, no rounded pills. Anchor with a single film-photography image of real creatives at work.

### Slide deck
> Generate a slide following the Asterisk Create brand system. Top of slide: thin horizontal rule with three labels (left: "Asterisk Create", center: section name, right: slide number). Body of slide: italic Awesome Serif kicker in cherry orange above a massive Trip Sans display word or short phrase, with optional thin rule beneath. Body copy in Awesome Serif at body-lg. Optional 1-2 supporting images using BTS / film photography aesthetic.

### Social post (Instagram, TikTok, LinkedIn)
> Create a social-format asset (square 1080x1080 or vertical 1080x1350) for Asterisk Create. Lead with a Trip Sans display hook in 6-12 words. Use charcoal-on-off-white or off-white-on-charcoal. Cherry orange accent on a single key word. Bottom of post: small asterisk star logo + handle. Anti-patterns: no template-y design, no decorative emojis, no AI-generated stock imagery.

### Editorial article / long-form
> Generate a magazine-style editorial layout for Asterisk Create. Use the page header pattern (brand / section / page number with horizontal rule). Article body in Awesome Serif body-lg, ~70-character measure. Pull quotes set in italic Awesome Serif at display-italic size, in cherry orange. Section breaks use a thin charcoal rule. Embed photography in asymmetric placement — willing to overlap, willing to break grid.

### Component / UI screen
> Generate a UI screen for Asterisk Create. Use the component primitives: square-cornered or barely-rounded buttons, underline-style inputs on light surfaces, flat cards with no drop shadow, thin horizontal rules to separate sections. Default surface off-white, default text charcoal. Cherry orange used only for accent/CTA. Type system: Trip Sans for any display/heading text, Awesome Serif for all body/labels.

---

## Brand Foundation (Linked Files)

This DESIGN.md focuses on the visual + agentic-readable design system. For deeper brand foundation that informs *what* to design and write:

| Topic | File |
|---|---|
| Mission, vision, manifesto, core values | `brand/mission-vision-manifesto.md` |
| Audience and client avatar | `brand/audience.md` |
| Voice, tone, copywriting rules | `brand/voice-tone.md` |
| Messaging framework, taglines, pillars | `brand/messaging-framework.md` |
| Logo system + usage | `identity/logo-system.md` |
| Color palette + semantic usage | `identity/color-palette.md` |
| Typography deep-dive | `identity/typography.md` |
| Iconography style | `identity/iconography.md` |
| Photography style | `identity/photography-style.md` |
| Videography style | `identity/videography-style.md` |
| Channel-specific guidelines | `usage/channel-guidelines.md` |
| Role-specific usage (designers, copywriters, editors) | `usage/for-*.md` |
| IP, access tiers, contractor NDA | `legal/ip-and-access.md` |

---

*Brand Book version 2025. Maintained by Jordan Watkins (jordan@asteriskcreate.com).*
