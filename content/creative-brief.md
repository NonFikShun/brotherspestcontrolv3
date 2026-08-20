# Brothers Pest Control — Creative Brief (v3 Build)
### "Perimeter Protocol" — a tech-forward home-defense-system direction

Prepared by Content Dev · 2026-08-20

---

## 1. Creative Concept

**"Perimeter Protocol."** Stop selling pest control like a lawn-care flyer and start presenting it like an active home-defense system: a control console that shows what's being monitored, what's being neutralized, and what's currently protected. The site reads like a security dashboard — status chips, phase-numbered protocol steps, a "coverage grid" of zones, bracketed module cards with hairline borders — rendered on a near-black graphite base with a single vivid signal-cyan accent that behaves like an indicator light: it's how the interface tells you something is *live*, *armed*, or *verified*. This isn't dark-mode-for-the-sake-of-it — every dark surface earns its place because it's standing in for a console screen, and the cyan only fires on things that matter (CTAs, active states, the "ARMED" status chip), so it never gets muddy or decorative.

Crucially, the tone stays warm underneath the systems dressing — this is still a family-run company, just one that talks about its process with precision instead of vagueness. "Family-owned" becomes "family-run, professionally systemized"; a technician visit becomes a "protocol phase"; a testimonial becomes a "verified field report." It's confident and a little playful with the metaphor (a pest control company presenting itself like a home-security company is a genuinely fun idea to execute well) without ever tipping into cold, generic SaaS-template dark mode — the brush-script logo staying visibly human at the center of the header is what keeps it grounded.

This is a clean split from both existing directions: v1 is warm/rustic/pine-green-and-barn-red on a single page; v2 is heritage/credential/navy-and-brass across five pages built around a certificate metaphor. v3 shares none of those palettes, none of that vocabulary, and a different governing metaphor entirely — security system, not family crest or farmhouse.

## 2. Site Structure — Single Page

**Decision: single page.** Reasoning:

- The console/dashboard metaphor works best as one continuous, scrollable "live feed" — a persistent status HUD in the header (system status chip, phone, primary CTA) that stays on screen while the visitor scrolls through zones of information, the way a real dashboard doesn't make you change screens to see different data. Splitting this across multiple pages would break the illusion of one system with several readouts.
- v1 is already single-page and v2 is already multi-page, so structurally v3 doesn't need to prove a third structural point — the differentiation here is entirely in metaphor, palette, and voice, which a single page showcases end-to-end without forcing a judge to click through five pages to get the full concept.
- All 6 services, the process, all 9 zones, the guarantee/credentials block, and all 3 testimonials comfortably fit as distinct "modules" in one scroll without ever feeling like a compressed footer afterthought — each gets its own full-width section treatment.

### Section list (in order)

| # | Section | Purpose |
|---|---|---|
| 1 | Header / Nav (persistent) | Logo module, nav links, live "SYSTEM STATUS: ARMED" chip, phone, primary CTA button |
| 2 | Hero | Console-style headline + subhead, dual CTA, discount chip |
| 3 | Threats We Neutralize | All 6 real services as "threat modules" |
| 4 | Protocol (How It Works) | 3-phase process: Scan → Deploy → Monitor |
| 5 | Coverage Grid (Service Area) | All 9 real CSRA zones |
| 6 | System Credentials (Why Us / Guarantee) | Licensing, family-run/professionally-systemized framing, discount — styled like a credentials/SLA card |
| 7 | Verified Field Reports (Testimonials) | All 3 real testimonials |
| 8 | Engage / Contact | Phone, email, booking CTA, Instagram, contact form |
| 9 | Footer | Logo, nav, contact, discount, licensing, copyright |

## 3. Color Palette

Charcoal/graphite base standing in for a console screen, with one vivid signal-cyan accent used the way an indicator LED is used — sparingly, and only on things that are active. Deliberately clear of both v1 (pine green `#1F5C46` / barn red `#A8342A`) and v2 (navy `#152A4E` / brass `#B98A2E`) — no greens, no reds, no navy-as-base, no gold.

| Name | Hex | Use |
|---|---|---|
| **Void** (primary background) | `#0B0D10` | Page background, header/footer, deepest console surface |
| **Graphite** (card/module surface) | `#181C21` | Section cards, module backgrounds, nav bar surface |
| **Graphite Line** (hairline borders) | `#2A3038` | 1px borders on module cards, dividers, table rules — the "schematic outline" look |
| **Fog** (secondary/muted text) | `#8B94A0` | Body copy on dark backgrounds, secondary labels, metadata |
| **Signal White** (primary text/paper) | `#F4F6F8` | Headlines on dark backgrounds, light-surface sections, high-contrast body text |
| **Signal Cyan** (the one accent — "indicator light") | `#00E0C6` | Primary CTA buttons, active/status chips, link hovers, icon strokes, phase numbers, focus rings — used like an LED, never as a large fill |
| **Alert Amber** (secondary, sparing — "threat" tag color) | `#FF9A2E` | Small "threat" tags on the Threats grid, warning-style accents where a second signal color reads clearer than repeating cyan for everything (e.g., distinguishing a "threat" badge from a "protected/verified" badge) |

Usage rule for Frontend Dev: Void and Graphite carry ~85% of the page. Signal Cyan should never appear as a full section background — it's a stroke, a small fill (buttons/chips), a glow, or text, the way a status light is a point of light, not a wash of color. Alert Amber is used even more sparingly than cyan, only on the Threats module tags, so the two signal colors stay legible as distinct meanings (amber = "thing being neutralized," cyan = "system active / protected / call to action").

## 4. Typography

- **Headings — Chakra Petch** (Google Fonts). A geometric, faceted, semi-technical sans with a slightly angular, HUD/schematic character — it's used across security, gaming, and dashboard UI precisely because it reads as *systematic* without reading as *cold corporate*. Perfect fit for headlines, the status chip, phase labels, and section titles.
- **Body / UI — IBM Plex Sans** (Google Fonts). Built by IBM specifically for technical and enterprise interfaces — clean, highly legible, and it carries an inherent "systemized" character that supports the concept at the body-copy level without fighting Chakra Petch for attention.
- **Accent / Data — IBM Plex Mono** (Google Fonts), used sparingly. For the console-y details that sell the metaphor: the "SYSTEM STATUS: ARMED" chip, phase numbers (`PHASE 01`, `PHASE 02`, `PHASE 03`), zone coordinates/labels on the coverage grid, and small metadata under testimonials (e.g., a mono-set "VERIFIED" tag). This is the detail that pushes the design from "dark theme" to "actually looks like a system."
- Pairing rationale: Chakra Petch for anything that should feel like a *headline readout* (H1s, section titles, big stats), IBM Plex Sans for anything that should feel *clear and human* (body copy, form labels, testimonial quotes, nav), IBM Plex Mono for anything that should feel like *live system data* (status chip, phase numbers, tags, timestamps-style metadata).

## 5. Logo Treatment (read `/home/claude/brothers-v3/assets/logo-badge.jpg` before building)

The logo is a circular emblem — navy ring, black brush-script "Brothers," small-caps "PEST CONTROL," white field. Brush-script is inherently warm/rustic, which is fine (it keeps the brand human) but it needs a frame that pulls it into the console aesthetic rather than sitting on the page like a sticker. Instructions for Frontend Dev:

1. **Never place the raw JPG loose on a dark background.** Frame it inside a square "module" card (Graphite `#181C21` background, 1px `#2A3038` border) sized just larger than the circular badge, so the badge floats centered in a dark technical frame — like a sensor readout, not a logo lockup.
2. **Add corner brackets** (four short L-shaped strokes in Signal Cyan, one per corner of the module card, `2px` stroke, ~12–16px long) — the classic camera-viewfinder / targeting-reticle motif. This is what visually converts "circular badge in a box" into "this is being tracked by a system."
3. **Recolor the navy ring**, not the artwork underneath it, so it stops competing with the palette: apply a subtle CSS filter to the whole image (`filter: grayscale(35%) contrast(1.05) brightness(1.02)`) to desaturate the navy toward neutral, then lay a thin Signal Cyan ring (a CSS `border-radius: 50%` div, 2px, slightly larger than the image) just outside the image edge so the cyan — not the navy — reads as the "active" ring color. The original navy line stays visible underneath as texture; it just isn't fighting the palette anymore.
4. **Add one mono-type caption** beneath or beside the module in IBM Plex Mono, small caps, letter-spaced, Fog color: `EST. · FAMILY-RUN · CSRA` or similar — this is the detail that reframes "brush-script badge" as "verified unit identifier" without changing the artwork at all.
5. **On hover/focus** (header logo, and anywhere the badge repeats, e.g. footer), animate the corner brackets to Signal Cyan at full opacity with a quick glow (`box-shadow` or `filter: drop-shadow`) — reinforces "system active" without needing to touch the logo art itself.
6. Do not redraw, recolor the brush-script itself, or replace it with a text-only substitute — the goal is a frame/treatment around the real asset, not a new logo.

## 6. Full Copy — Section by Section

### HEADER / NAV (persistent)

- Logo module (treated per Section 5) + wordmark "Brothers Pest Control" in Chakra Petch, small, next to the module.
- Nav links: `Threats` · `Protocol` · `Coverage` · `Credentials` · `Reports` · `Contact` (anchor links to the sections below).
- Status chip (IBM Plex Mono, small pill, cyan border/text on Graphite fill): `● SYSTEM STATUS: ARMED`
- Persistent CTA button (Signal Cyan fill, Void text): `Schedule Service` → GorillaDesk booking URL (exact string in Verified Facts)
- Phone visible on desktop: `(803) 200-2033` → `tel:8032002033`

### 1. HERO

- Eyebrow (IBM Plex Mono, letter-spaced, Fog): `HOME DEFENSE SYSTEM · AUGUSTA & THE CSRA`
- Headline (Chakra Petch, large): **"Your Home Has a Perimeter. We Protect It."**
- Subhead (IBM Plex Sans): "Brothers Pest Control runs a systematic, three-phase defense against everything trying to get into your home — fire ants to termites to wildlife. Family-run. Professionally systemized. Licensed and insured in Georgia and South Carolina."
- Primary CTA: `Schedule Service` (booking URL)
- Secondary CTA: `View Protocol` → scrolls to Protocol section
- Discount chip beneath CTAs (cyan-outlined pill): `10% Military & First Responder Discount`

### 2. THREATS WE NEUTRALIZE (all 6 real services)

Section eyebrow: `THREAT MODULES · 06 ACTIVE`
Headline: **"Six Threats. One System."**
Subhead: "Every module below represents a real, active defense protocol — not a one-time spray. Here's what we're built to stop."

Each service as a bracketed module card (Alert Amber small tag reading `THREAT` in the corner), fresh copy, real service names unchanged:

1. **Ant Control** — "Fire ants and carpenter ants breach the perimeter fast. We trace the colony to its source and shut it down — not just the trail you can see on the patio."
2. **Roach Prevention** — "Comprehensive cockroach control that seals entry points and clears hiding spots, engineered to keep them from re-establishing."
3. **Spider & Web Removal** — "Full exterior and interior spider and web management, so the eaves, porch, and garage stay clear zones, not their territory."
4. **Termite Treatment** — "Professional termite inspections and termite bonds — the highest-stakes threat to the structure itself, handled by a team that knows what's actually on the line in a GA/SC home."
5. **Wildlife Control** — "Humane wildlife removal and prevention, handled correctly for the animal and for your property — no shortcuts."
6. **Preventative Pest Plans** — "Ongoing, scheduled coverage that keeps your home's defenses active year-round, so pest control stops being a reaction and starts being a system."

### 3. PROTOCOL (How the System Works)

Section eyebrow: `THE PROTOCOL · 3 PHASES`
Headline: **"How the System Runs"**
Subhead: "Every visit follows the same three-phase protocol — no guesswork, no upsell, no surprises."

- **PHASE 01 — SCAN**: "We inspect the full property and identify exactly what you're dealing with before we touch anything."
- **PHASE 02 — DEPLOY**: "We apply the right treatment for the threat and the property, explained in plain language before we start."
- **PHASE 03 — MONITOR**: "Ongoing plans and follow-ups keep the system active long after the first visit — protection, not a one-time fix."

(Phase numbers set in IBM Plex Mono; phase names in Chakra Petch.)

### 4. COVERAGE GRID (Service Area — all 9 real zones)

Section eyebrow: `COVERAGE GRID · CSRA`
Headline: **"Zones We Cover"**
Subhead: "Central Savannah River Area — Georgia and South Carolina. If your address is in range, you're already covered."

Display as a grid of "zone" tiles (Graphite card, cyan corner tick, mono-set zone label), all 9 locations exactly as sourced — **do not regroup, relabel, or "correct" the state suffixes**, even though two of them (`Aiken, GA` and `Evans, SC`) don't match the geography most people expect. This is the verified real data; reproduce it exactly:

`Aiken, GA` · `Martinez, GA` · `Thomson, GA` · `Graniteville, SC` · `Evans, SC` · `Grovetown, GA` · `North Augusta, SC` · `Hephzibah, GA` · `Augusta, GA`

Closing line beneath the grid (italic or Fog-colored, small): "And surrounding areas — call to check if your zone is covered."
Repeated CTA: `Schedule Service` (booking URL) and `Call (803) 200-2033`.

### 5. SYSTEM CREDENTIALS (Why Us / Guarantee-style block)

Section eyebrow: `SYSTEM CREDENTIALS`
Headline: **"What's Actually Behind the System"**
Subhead: "No fine print, no gimmicks — just what's true about how we operate."

Styled as a single wide credentials card (Graphite, cyan hairline border, mono labels on the left, plain-language value on the right — like a spec sheet):

- `OWNERSHIP` — Family-run, professionally systemized. Faith-driven values guide the business day to day; every job is treated like it's being done on the owners' own home.
- `CLEARANCE` — Licensed and Insured in Georgia and South Carolina.
- `TECHNICIANS` — Every technician, every visit — same standard, no exceptions.
- `DISCOUNT PROTOCOL` — 10% Military & First Responder Discount, applied on request.
- `COMMITMENT` — If something's not right, we make it right. That's not a slogan — it's how the system is run.

### 6. VERIFIED FIELD REPORTS (Testimonials — all 3 real)

Section eyebrow: `FIELD REPORTS · VERIFIED`
Headline: **"What the System Catches"**

Display each as a report-style card (Graphite, thin cyan top rule, small mono `VERIFIED` tag + 5-star rating in Signal Cyan rather than the typical gold — a deliberate departure from the usual amber star convention, reinforcing "verified system data" over "customer review widget"):

1. **John M.** — "Professional service and honest pricing. They really care about their customers."
2. **Sarah H.** — "Excellent work — they got rid of our termite problem completely."
3. **David L.** — "Family-owned feel with professional results. Highly recommend Brothers!"

(Light flow edits only — substance and names unchanged from source.)

### 7. ENGAGE / CONTACT

Section eyebrow: `ENGAGE`
Headline: **"Arm Your Home"**
Subhead: "Ready to bring your home online? Reach out directly or send a message below."

Contact block:
- Phone: `(803) 200-2033` → `tel:8032002033`
- Email: `office@brotherspestcontrol.net` → `mailto:office@brotherspestcontrol.net`
- Booking button (primary, Signal Cyan): `Schedule Service` → GorillaDesk booking URL (exact string in Verified Facts)
- Instagram: `@brothers_pest` → `https://www.instagram.com/brothers_pest`
- Discount chip: `10% Military & First Responder Discount`
- Licensing line: `Licensed and Insured in Georgia and South Carolina`

Contact form — fields: Name, Email, Phone (optional), Message. Submit button label: `Transmit Message` (keeps the console voice; falls back to "Send Message" if Frontend Dev prefers plainer UX copy — either is fine).

### FOOTER

Logo module (small), tagline: "A home-defense system for the CSRA — family-run, professionally systemized." Quick links to all sections. Contact block (phone/email/Instagram). Discount chip. Licensing line. Copyright line:

`© 2026 Brothers Pest Control. All rights reserved.`

---

## 7. VERIFIED REAL FACTS — DO NOT ALTER

All of the following were pulled directly from `/home/claude/brotherspest/existing/brotherspestcontrolllc-main/src/App.jsx` and must be reproduced exactly, character-for-character where noted. Do not invent, "correct," reformat, regroup, or substitute any of these.

**Phone number (exact):**
`(803) 200-2033` — tel link: `tel:8032002033`

**Email (exact):**
`office@brotherspestcontrol.net`

**Booking URL (exact, full string, copy character-for-character including tracking parameters):**
```
https://portal.gorilladesk.com/brospestcontrol/booking?fbclid=IwY2xjawTnX89wZG9mBWV4dG4DYWVtAjEwAGJyaWQRMUFJbFFKTzVnUlVubElSN3FzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEewezlgg4vY1GfRL_hwmaiOZm5tj9zatPW8vrMeHS6EONmKB9_aHTJDhF3_zY_aem_PuyCdJYUeGN5oBeG-N2Fog
```

**Instagram URL (exact):**
`https://www.instagram.com/brothers_pest`

**9 real service-area locations (exact, exactly as printed in source — do not "fix" the state labels, even where they look mismatched, e.g. `Aiken, GA` and `Evans, SC`):**
1. Aiken, GA
2. Martinez, GA
3. Thomson, GA
4. Graniteville, SC
5. Evans, SC
6. Grovetown, GA
7. North Augusta, SC
8. Hephzibah, GA
9. Augusta, GA

**6 real services (do not add/invent/remove any):**
1. Ant Control
2. Roach Prevention
3. Spider & Web Removal
4. Termite Treatment
5. Wildlife Control
6. Preventative Pest Plans

**3 real testimonials (verbatim substance, names and quotes):**
1. John M. — "Professional service and honest pricing. They really care about their customers."
2. Sarah H. — "Excellent work! They got rid of our termite problem completely."
3. David L. — "Family-owned feel with professional results. Highly recommend Brothers!"

**Discount line (exact):**
`10% Military & First Responder Discount`

**Licensing line (exact):**
`Licensed and Insured in Georgia and South Carolina`

**Family-owned / values line (substance to preserve, may rephrase as "family-run, professionally systemized" per this concept's voice — keep the underlying meaning intact):**
Family owned & operated; faith-driven values guide everything they do; they treat customers' homes like their own, with integrity and care.

**Copyright line (exact, must say 2026):**
`© 2026 Brothers Pest Control. All rights reserved.`

**Logo asset:**
`/home/claude/brothers-v3/assets/logo-badge.jpg` — circular emblem, navy ring border, black brush-script "Brothers" wordmark, "PEST CONTROL" small caps beneath, white background. Use as the header/footer logo mark, treated per Section 5 (module frame + cyan corner brackets + desaturating filter + cyan outer ring). Do not redraw the artwork itself or replace it with a text-only substitute.
