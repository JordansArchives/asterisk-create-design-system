# Iconography

Iconography is simple, minimalistic, with bold strokes and minimal colors.

---

## Style Principles

1. **Bold strokes** — thin or hairline icons feel under-confident. Asterisk Create iconography uses 2-3px equivalent stroke weight at standard sizes.
2. **Minimal colors** — most icons render in a single color (charcoal on light, off-white on dark). Cherry orange is used sparingly for small accent moments inside icons.
3. **Geometric foundations** — circles, squares, and clean lines. Avoid overly organic or hand-drawn icons unless intentionally illustrating a concept.
4. **Real subjects, simplified** — icons should depict real, recognizable things (a phone, a card, a head, an envelope), not abstract glyphs.

---

## Examples from the brand book

### Phone with content + neurochemicals
A simplified phone outline with a content frame in the screen, surrounded by labels (`+ DOPAMINE`, `+ SEROTONIN`) showing what content does to viewers. Small radial gradient (orange-to-yellow) inside the content frame as the conceptual subject.

### Knowledge gap diagram
A circle ("WHAT YOU KNOW") containing a smaller orange ellipse ("WHAT YOU EXPECT THEM TO KNOW") containing a tiny yellow center ("WHAT YOUR AUDIENCE KNOWS"). Demonstrates a pedagogical concept through nested geometry.

### Trading cards
Stacked cards showing point values (110pts, 100pts, 130pts, 450pts) with character avatars. Used to illustrate ranking/progression concepts. Top card uses cherry orange as accent.

### "We see things as we are" diagram
A radial sun-burst (orange-to-yellow gradient) with a head silhouette in the center looking out, with small lines indicating sight. Frames the brand's perspective philosophy.

---

## Icon System for UI

For UI work (web, app, dashboard), use a consistent icon system:

**Recommended libraries:**
- **Lucide** (formerly Feather) — clean, geometric, 2px stroke. Closest to brand feel.
- **Phosphor** (Regular weight) — alternative, slightly more decorative.
- **Heroicons** (Outline) — solid fallback if the above unavailable.

**Sizing:**
```
icon-sm:  16px
icon-md:  20px (default)
icon-lg:  24px
icon-xl:  32px
icon-2xl: 48px (hero / feature)
```

**Color:**
- Default: inherit from text color (`currentColor`)
- Accent: cherry orange when paired with active/focus state
- Avoid: multi-color icons in standard UI

---

## Don'ts

- Don't use cartoonish, 3D, or overly stylized icons (no Memoji-style, no rounded-cute icons).
- Don't mix icon families in the same composition (don't pair Lucide and Phosphor in one screen).
- Don't fill icons with multiple colors arbitrarily.
- Don't use emoji in place of icons in product UI. Emoji is fine in casual community contexts (Skool comments, Threads posts) but not in interface chrome.
- Don't render icons larger than their headline — icons support, they don't lead.

---

## Custom illustrative icons

When the brand book uses custom illustrative icons (the trading cards, the knowledge gap diagram), they:
- Use the brand color palette only (charcoal, off-white, beige, yellow, cherry orange)
- Often pair a flat geometric form with a soft radial gradient (orange→yellow) as a focal element
- Carry conceptual weight — they teach a concept, they don't just decorate
- Are signed with the asterisk star at small scale (`*AC` watermark) when they're standalone illustrations

If you're generating a custom illustration:
- Anchor on a single concept
- Use 2-4 brand colors maximum
- Include the asterisk star or `*AC` mark if it's a standalone editorial piece
- Keep stroke weights bold (2-3px equivalent)
