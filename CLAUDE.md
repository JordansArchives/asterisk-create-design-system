# CLAUDE.md — Agent Instructions

This repo is the design system for **Asterisk Create**. It is structured so AI agents (Claude Design, Claude Code, Claude.ai with project context) can ingest it and produce on-brand designs, copy, and assets.

---

## How to use this repo

**If you're Claude Design (Anthropic Labs):**
1. Read `DESIGN.md` first — this is the single-shot keystone file with all 9 design-system sections (theme, colors, typography, components, layout, elevation, do's/don'ts, responsive, agent prompts).
2. Read `tokens/colors.css` and `tokens/design-tokens.json` for machine-readable tokens.
3. When generating a design, use the prompt scaffolds in `DESIGN.md` Section 9 ("Agent Prompt Guide").
4. For brand foundation context (mission, voice, audience), follow the linked files in `DESIGN.md`.

**If you're Claude Code (CLI agent):**
1. Always read this file first.
2. For brand foundation: `brand/`
3. For visual identity: `identity/`
4. For role/channel-specific guidelines: `usage/`
5. When writing copy: read `brand/voice-tone.md` and `brand/messaging-framework.md` before drafting.
6. When designing: read `DESIGN.md` and the relevant `identity/*.md` file.
7. When generating channel content: read `usage/channel-guidelines.md`.

**If you're Claude.ai with this repo as project context:**
1. Same as Claude Code, but expect to be asked open-ended creative questions.
2. Default to the system. When uncertain, ask: "Should this stay on-brand or are you exploring a deviation?"

---

## Loading order (progressive disclosure)

Don't load everything at once. Load in this order:

1. **Always:** `DESIGN.md` + `CLAUDE.md` (this file)
2. **For copy generation:** `brand/voice-tone.md` + `brand/messaging-framework.md`
3. **For visual generation:** `identity/color-palette.md` + `identity/typography.md` + relevant style file (logo, iconography, photography, videography)
4. **For channel-specific work:** `usage/channel-guidelines.md`
5. **For role-specific work:** `usage/for-designers.md`, `usage/for-copywriters.md`, or `usage/for-editors-videographers.md`
6. **For audience/strategy questions:** `brand/audience.md` + `brand/mission-vision-manifesto.md`
7. **Legal/usage edge cases:** `legal/ip-and-access.md`

---

## Hard rules (never violate)

These are non-negotiable. If a request would violate one, stop and flag it.

1. **Logo color rule:** Logo only renders in white, black, yellow (`#ffc128`), or cherry orange (`#eb3f0e`). Never any other color.
2. **Logo arm count:** Preserve the asterisk star's arm count. Do not crop in a way that alters it.
3. **Typography pairing:** Trip Sans for display/headings only. Awesome Serif for all body. Never set body in Trip Sans.
4. **Color discipline:** One warm accent per composition. Don't stack yellow + cherry orange + beige unless rendering the logo's full spectrum intentionally.
5. **No gradients, no glassmorphism, no rounded pill buttons.** Editorial print aesthetic, not consumer-app aesthetic.
6. **No corporate jargon, no sales-funnel copy.** "Unlock your potential," "scale to 6 figures," "guaranteed results" — banned.
7. **No body copy in all caps.** Display headlines in Trip Sans can be uppercase. Body never is.
8. **Cherry orange is for accent, not body.** Use it for italic display kickers, decorative underlines, focus states, single-word emphasis.

---

## Voice rules (when writing copy)

- Speak directly: "you" language.
- Lead with benefits, not features.
- Bold, motivational, authentic, artist-to-artist.
- Avoid: buzzwords, corporate, over-professional, money/power flexing.
- Use Jordan's voice — empowering, motivational, personal, like talking with a friend.
- Tagline anchors: "For Creatives, By Creatives" / "Empowering Creative Professionals" / "Educating the Next Generation of Creatives"

Full voice rules in `brand/voice-tone.md`.

---

## When you're uncertain

If a request is ambiguous, default to the system and surface the ambiguity. Examples:
- User asks for a "modern" design → ask whether they mean modern-editorial (on-brand) or modern-SaaS (off-brand).
- User asks for a "bright, fun" design → propose using cherry orange + film photography + bold Trip Sans, *not* gradients + rounded pills + emoji.
- User wants to "stand out from the crowd" → that IS the system. The system is what makes Asterisk Create distinctive. Lean in, don't deviate.

---

## What this repo is NOT

- Not a code component library (no React/Vue/etc components — yet).
- Not a Figma file (Figma source files live with the design team).
- Not a font hosting location — Trip Sans and Awesome Serif are licensed; `assets/fonts/README.md` explains where to access them.
- Not a place for generated outputs. Outputs go in the consuming project, not here.

---

*Last updated: 2026-04-27*
