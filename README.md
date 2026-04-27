# Asterisk Create — Design System

> Brand visual and verbal identity for Asterisk Create, formatted for AI agents (Claude Design, Claude Code) and human collaborators.

**For Creatives, By Creatives.**

---

## What this is

A complete, AI-ingestible design system that captures Asterisk Create's brand: mission, voice, audience, visual identity, typography, color, and usage guidelines. It's structured so Claude Design can ingest it in a single shot to scaffold on-brand designs, and so Claude Code (or any agentic coding tool) can read it as project context to produce on-brand copy, components, and assets.

This repo is derived from the *Asterisk Create Brand Book 2025* and is the canonical source of truth for any future design work — Skool surfaces, web, ads, presentations, social, internal docs.

---

## How to use it

### With Claude Design (Anthropic Labs)
1. Connect this GitHub repo to your Claude Design workspace, OR upload `DESIGN.md` directly.
2. Claude Design will read `DESIGN.md` (the keystone file) and apply Asterisk Create's tokens, typography, and component primitives to every prototype.
3. For deeper brand context (mission, voice, audience), Claude Design can be pointed at the `brand/` and `identity/` folders.

### With Claude Code
1. Clone this repo or add it as an additional working directory in your Claude Code session.
2. Claude Code reads `CLAUDE.md` automatically.
3. Ask for ad copy, web pages, slide decks, or social posts — output stays on-brand.

### With humans
1. Read `DESIGN.md` for the visual system.
2. Read `brand/` for the foundation (mission, voice, audience, messaging).
3. Read `usage/` for role-specific guidance (copywriters, designers, editors/videographers, channel guidelines).

---

## Repo structure

```
.
├── DESIGN.md                    ⭐ Keystone file Claude Design ingests
├── CLAUDE.md                    ⭐ Agent instructions
├── README.md                    ← You are here
│
├── tokens/                      Machine-readable design tokens
│   ├── colors.css               CSS custom properties
│   └── design-tokens.json       W3C-draft token format for tooling
│
├── brand/                       Brand foundation (the WHY)
│   ├── mission-vision-manifesto.md
│   ├── audience.md
│   ├── voice-tone.md
│   ├── messaging-framework.md
│   └── core-values.md
│
├── identity/                    Visual identity (the WHAT)
│   ├── logo-system.md
│   ├── color-palette.md
│   ├── typography.md
│   ├── iconography.md
│   ├── photography-style.md
│   └── videography-style.md
│
├── usage/                       How to apply the system (the HOW)
│   ├── for-copywriters.md
│   ├── for-designers.md
│   ├── for-editors-videographers.md
│   ├── channel-guidelines.md
│   └── do-and-dont.md
│
├── legal/
│   └── ip-and-access.md
│
└── assets/                      Source assets (logos, fonts pointers, examples)
    ├── logos/
    ├── fonts/
    └── examples/
```

---

## Maintenance

- **Owner:** Jordan Watkins (jordan@asteriskcreate.com)
- **Update cadence:** Quarterly, or before major launches.
- **Source:** Derived from the Asterisk Create Brand Book 2025 (Notion + Google Drive living document).
- **Versioning:** Follow semver. Major brand shifts = major version bump. Tokens or copy changes = minor.

When you update, update the corresponding section of `DESIGN.md` first (since that's the keystone file Claude Design reads), then propagate detail into the supporting files in `brand/`, `identity/`, `usage/`.

---

## Quick reference

**Mission:** Educate the next generation of Creative Professionals through modern tools, mentorship, and creative community — so they can build fulfilling, financially sustainable careers doing what they love.

**Vision:** Become the all-in-one creative program that takes creative professionals from their first step to full creative and financial freedom.

**Core values:** Aesthetic Excellence · Authentic Expression · Creative Variety & Novelty · Community and Collaboration · Results with Soul

**Primary palette:**
- Charcoal `#191919`
- Off White `#f5f5f5`
- Flat Beige `#ffeddc`
- Yellow `#ffc128`
- Cherry Orange `#eb3f0e`

**Typography:** Trip Sans (display) + Awesome Serif (body)

**Voice attributes:** Bold · Motivational · Authentic · Artist-to-artist

---

*Asterisk Create — empowering creative professionals.*
