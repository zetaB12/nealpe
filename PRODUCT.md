# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: businesses already operating that want to automate processes and bring AI tools into their work. They arrive wanting to know whether NEAL.PE can solve a concrete operational problem and how to start a conversation.

Clients so far are in Peru and the United States. Other audiences (local small businesses, founders with an idea) are welcome but not the priority.

## Product Purpose

NEAL.PE is the personal studio site of Deyvi, a developer and digital creator. It presents his services and real work so a prospective client contacts him by WhatsApp. Success is a qualified WhatsApp conversation.

## Positioning

Results-focused: solutions that serve the business (efficiency, growth, working systems), not just attractive websites. Services span the full path: web development, automation and AI, UI/UX design, and digital strategy.

## Operating Context

- Contact happens over WhatsApp: 942 768 787 (https://wa.me/51942768787). This is the single primary action.
- Instagram: neal.pe (https://www.instagram.com/neal.pe), shown in the contact band.
- Site language: Spanish only.
- Footer (`src/components/Pie.astro`, added 2026-12-08): logo with the hero line, the menu links, WhatsApp and Instagram, copyright with the current year and a "Volver arriba" button. It repeats only confirmed data; add email or address there only once the user provides them.

## Capabilities and Constraints

- Stack: Astro (existing project, managed with pnpm). One component per section in `src/components`.
- Built one section at a time, with user approval before moving on; checked on mobile (from 360 px) and desktop.
- Light and dark mode selector: built on 2026-12-09, then removed at the user's request (they disliked its design; "maybe later"). The site is light only. The role-based color variables and a dormant dark palette (page #000000, surfaces #111111, cream text, lines and hard shadows) remain in `global.css` and the skill, section "Tema oscuro (inactivo)". Any new toggle needs a new design agreed with the user.
- Undecided, do not invent: work process steps, prices, timelines, support terms, email, FAQ answers.

## Brand Commitments

The brand is fully defined in the project skill `.claude/skills/neal-pe-landing/SKILL.md` and the reference image `diseno/referencia.png` (kept out of `public/` so it is not published). That skill is binding: its colors, typography, shape, retro pixel style, section order and copy must not be changed. Requests in chat override the skill; nothing else does.

Logo: original raster `diseno/logo-neal.png`; site uses the pixel-faithful vector `public/logo.svg` (approved by the user). The about section uses the user's portrait `public/profile-98.webp` (96 x 128 px, dithered black and white, transparent), shown at exactly 2x with `image-rendering: pixelated`; do not scale it by fractions. The hero illustration is not delivered yet: keep the same-size placeholder.

## Evidence on Hand

- Confirmed and publishable: +5 years of experience, +20 projects delivered, clients in Peru and the US.
- Real client projects (confirmed by the user on 2026-12-07):
  - Rejuvena, aesthetic medicine: web, appointment booking. https://rejuvena.neal.pe
  - Akari, shawarma in Trujillo: web, menu, WhatsApp ordering. https://akari.neal.pe
- Automotriz Plus: excluded until it has a link.
- No testimonials, client logos, metrics, pricing or case-study numbers exist. Do not fabricate them.

## Product Principles

1. One action: every section leads toward a WhatsApp conversation.
2. Results over decoration: describe what each service does for the business.
3. Only confirmed facts: a missing datum means omitting the block, not filling it.
4. Direct and personal: it is Deyvi speaking, not an anonymous agency.
