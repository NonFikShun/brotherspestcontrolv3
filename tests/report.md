# QA Test Report — Brothers Pest Control v3 "Perimeter Protocol"

Reviewed by: QA
Date: 2026-08-20
Scope: /home/claude/brothers-v3/content/creative-brief.md (Content Dev) and
/home/claude/brothers-v3/site/ (Frontend Dev: index.html, styles.css,
script.js, assets/logo-badge.jpg)
Checklist source: /home/claude/brothers-v3/tests/test-plan.md
Ground truth source: /home/claude/brotherspest/existing/brotherspestcontrolllc-main/src/App.jsx

Overall result: PASS. No blocking bugs found. One minor, non-blocking note on a
brief-scope question (see 3.1). All fact-accuracy checks are byte-exact against the
real App.jsx source. All contrast pairs meet WCAG AA with margin. All internal links,
assets, and counts verified programmatically, not by inspection alone.

---

## 1. Fact-Accuracy — PASS (29/29 automated checks passed)

Verified programmatically (string match against site/index.html), not by eye:

| Fact | Result |
|---|---|
| Phone (803) 200-2033 + tel:8032002033 | PASS |
| Email office@brotherspestcontrol.net + mailto: link | PASS |
| GorillaDesk booking URL, full string w/ tracking params | PASS — appears 4x (nav, hero, coverage, contact), all 4 byte-identical to each other and to App.jsx source (diffed directly) |
| Instagram https://www.instagram.com/brothers_pest | PASS |
| All 9 CSRA zones, exact spelling incl. Aiken, GA / Evans, SC | PASS — exactly 9 .zone-tile elements, no dupes/drops, verified by count |
| All 6 real services, exact titles | PASS — exactly 6 .module-card elements |
| All 3 testimonials, verbatim quotes + names | PASS — exactly 3 .report-card elements |
| 10% Military & First Responder Discount line | PASS — present in hero, contact, and footer |
| "Licensed and Insured in Georgia and South Carolina" | PASS — present in hero subhead, credentials card, contact, and footer |
| (c) 2026 copyright | PASS |

Notable positive catch by Frontend Dev: the creative brief's Section 6 copy for the
Sarah H. testimonial read "Excellent work — they got rid of our termite problem
completely." (em dash), which does not match the source. Frontend Dev correctly used
the Section 7 "VERIFIED REAL FACTS" version — "Excellent work! They got rid of our
termite problem completely." — which matches App.jsx line 24 exactly. I independently
confirmed this against App.jsx directly: correct call, ground truth wins. Flagging
this as a heads-up to Content Dev for the brief file itself (source-of-truth drift
between brief Section 6 and Section 7), not a site bug.

No fabricated facts (addresses, names, numbers, stats) found anywhere in the copy.

## 2. Structural Completeness — PASS

- All 9 sections from the brief's Section 2 table exist in index.html, in the
  specified order (Header -> Hero -> Threats -> Protocol -> Coverage -> Credentials ->
  Reports -> Contact -> Footer).
- Internal links: extracted every href="#..." and cross-checked against every
  id="..." in the document programmatically. Zero dead anchors. (main, top,
  threats, protocol, coverage, credentials, reports, contact all resolve.)
- Assets: served the site locally (python3 -m http.server) and confirmed HTTP 200
  for /, /styles.css, /script.js, /assets/logo-badge.jpg. Logo appears with
  descriptive alt text in both header and footer instances.
- No placeholder/lorem content found via pattern scan (lorem ipsum, TODO, TBD,
  bracket-placeholder patterns) — the two regex hits were false positives (a form
  pattern attribute and a JS array destructure), not leftover scaffolding text.
- HTML tag balance verified programmatically for every structural tag
  (div/section/nav/form/article/blockquote/header/footer/main/ul/ol/li/a) — all matched,
  no unclosed tags.
- Contact form fields (Name, Email, Phone-optional, Message) match brief Section 6
  exactly; submit button reads "Transmit Message" per brief's console-voice preference.
- script.js passes node --check with no syntax errors.

## 3. Visual Polish & "Tech-Forward Defense" / "Perimeter Protocol" Fit — PASS

The build genuinely executes the brief's console/HUD metaphor rather than defaulting to
generic dark-mode-template styling:

- Status chip with pulsing "ARMED" dot, mono-set phase numbers, bracketed corner
  targeting-reticle motif on the logo module, zone-grid "coordinate tile" styling, and
  spec-sheet-style credentials card are all present and match the brief's specific
  descriptions, not just its general vibe.
- Three-font system (Chakra Petch / IBM Plex Sans / IBM Plex Mono) loaded correctly via
  Google Fonts and applied to the correct roles per Section 4 of the brief (headlines in
  Chakra Petch, body in Plex Sans, "live system data" — status chip, phase numbers, zone
  labels, VERIFIED tags — in Plex Mono).
- Logo treatment matches brief Section 5 point-for-point: Graphite module frame, 1px
  #2A3038 border, 4 corner brackets in Signal Cyan, desaturating filter
  (grayscale(35%) contrast(1.05) brightness(1.02)) applied to the raw image with a
  separate cyan ring layered outside it (not baked into the image), mono caption "EST. .
  FAMILY-RUN . CSRA", and hover/focus state that brightens the corner brackets with a
  glow — all implemented exactly as specified, and the brush-script artwork itself is
  untouched (not redrawn).
- Testimonial star ratings deliberately use Signal Cyan instead of the conventional gold
  — this is a specific, easy-to-miss brief instruction (Section 6, item 6) and it was
  followed correctly.

3.1 — Minor note (non-blocking): the brief says Alert Amber should be used "only on
the Threats module tags." In styles.css it is also applied once more, as the
border-color for an :invalid contact form field (.form-field input:invalid, line
783). This is a defensible, standard UX pattern (amber = form validation warning) and
doesn't visually undercut the "amber = threat / cyan = active" reading anywhere a
visitor would notice it side-by-side with the Threats section. Not marking this a
fail, but flagging it since the brief's wording is fairly absolute ("only"). Recommend
either accepting this as reasonable UX or swapping the invalid-field border to a
neutral/red-adjacent color to keep the two-signal-color rule literal. Team lead's call.

No other palette or typography deviations found — checked specifically for accidental
reuse of v1's green/red or v2's navy/brass, and for Signal Cyan being used as a large
"wash" fill (only allowed as strokes/small fills per brief); none found.

## 4. Accessibility (WCAG AA) — PASS, verified with computed ratios

Per the test plan, computed actual WCAG 2 contrast ratios from the real hex values in
styles.css (not eyeballed). Full pair-by-pair results:

| Foreground | Background | Ratio | Requirement | Result |
|---|---|---|---|---|
| Signal White #F4F6F8 | Void #0B0D10 | 17.96:1 | 4.5:1 (normal text) | PASS |
| Fog #8B94A0 | Void #0B0D10 | 6.34:1 | 4.5:1 (normal text) | PASS |
| Fog #8B94A0 | Graphite #181C21 | 5.58:1 | 4.5:1 (normal text) | PASS (lowest-margin pair on the whole site) |
| Signal White #F4F6F8 | Graphite #181C21 | 15.80:1 | 4.5:1 (normal text) | PASS |
| Signal Cyan #00E0C6 | Void #0B0D10 | 11.56:1 | 4.5:1 (normal text) | PASS |
| Signal Cyan #00E0C6 | Graphite #181C21 | 10.17:1 | 4.5:1 (normal text) | PASS |
| Void #0B0D10 | Signal Cyan #00E0C6 (btn-primary text-on-fill) | 11.56:1 | 4.5:1 (normal text) | PASS |
| Alert Amber #FF9A2E | Graphite #181C21 (threat tag) | 8.08:1 | 4.5:1 (normal text, small 0.65rem) | PASS |
| Fog #8B94A0 (form input border) | Void #0B0D10 | 6.34:1 | 3:1 (UI component) | PASS |

Lowest-margin pair on the site is Fog-on-Graphite at 5.58:1 — this is the exact pair
the test plan flagged as historically risky on a sibling v-series build, and it clears
AA with real room to spare here (target is 4.5:1). This matches Frontend Dev's
self-reported figure exactly — independently re-derived, not just trusted.

One decorative pair — .module-card hairline border (#2A3038) against its own
Graphite (#181C21) background — computes to only 1.29:1, but this is a non-essential
decorative divider, not a UI component required to perceive/operate content (WCAG
1.4.11 doesn't apply here), so this is not a finding.

Other accessibility checks:
- [x] Skip-link present (Skip to main content -> #main), visually hidden until focus
- [x] :focus-visible outline defined globally in Signal Cyan, 2px, with offset
- [x] All decorative glyphs (corner brackets, zone-tick, status-dot, discount-chip-mark,
      star glyphs) correctly marked aria-hidden="true"
- [x] Logo images have descriptive, non-redundant alt text
- [x] All form inputs have associated <label for=...> elements (not placeholder-only)
- [x] Mobile nav toggle has aria-expanded / aria-controls, wired correctly in
      script.js, and closes on Escape with focus returned to the toggle button
- [x] prefers-reduced-motion respected (status-dot pulse and all transitions disabled)

## 5. Responsive Behavior — PASS (reviewed via CSS breakpoints; no live viewport render available in this environment)

- Three breakpoints defined: 1024px (contact grid -> single column, footer 3-col -> 2-col),
  860px (nav collapses to slide-in mobile menu, wordmark hides to save header space),
  640px (hero/coverage CTA buttons go full-width, credentials spec-rows stack, footer
  collapses to single column).
- Mobile nav toggle logic reviewed in script.js: opens/closes correctly, closes on
  link click and on Escape, no dependency issues.
- No fixed pixel widths found that would force horizontal scroll at 375px; layout uses
  clamp(), minmax()/auto-fit grids, and percentage/fr units throughout.
- Caveat: this environment has no headless browser (checked for chromium,
  Playwright, Puppeteer — none installed), so this was verified by reading the CSS
  rules and cascade logic rather than rendering at real device widths. Recommend a
  quick manual pass in an actual browser at 375/768/1440px before sign-off if a browser
  becomes available.

## 6. Console / Runtime Errors — PASS (static verification only; live console not directly observed)

- node --check script.js — no syntax errors.
- script.js guards every DOM lookup (if (navToggle && primaryNav),
  if (contactForm && formStatus)) before attaching listeners, so a missing element
  wouldn't throw.
- Form submit handler calls preventDefault(), validates via native
  checkValidity()/reportValidity(), and has no backend dependency (correctly
  documented as client-side-only per the project's static-site scope) — no network
  call to fail.
- Google Fonts loaded via standard <link> tags with preconnect; no bundler, no
  external JS dependencies, nothing else that could throw at parse time.
- Caveat: same as Section 5 — no headless browser available in this environment to
  capture an actual live console/network panel. Static review found nothing that would
  produce a console error, but this should get one real-browser pass before final
  sign-off, per the original test plan's Section 6.

---

## Summary for Team Lead

Frontend Dev's build is solid: every real business fact is exact, every internal link
and asset resolves, structural section coverage matches the brief 1:1, and the WCAG
contrast concern I was specifically watching for (per the prior sibling project's bug)
clears AA with margin — lowest pair is 5.58:1 against a 4.5:1 requirement, independently
recomputed and confirmed. The "Perimeter Protocol" concept is well executed, not just
palette-deep — logo treatment, typography roles, and the cyan/amber signal-color
discipline all match the brief's specific instructions.

One minor, non-blocking item: Alert Amber is used once outside its brief-specified
scope (invalid form-field border), flagged in Section 3.1 above for a judgment call,
not a required fix.

Two verification gaps are environment-limited, not build issues: I could not render the
site in an actual browser (no headless browser available here) to visually confirm
responsive breakpoints and a live console, so Sections 5 and 6 are verified via static
code review rather than direct observation — recommend a quick manual browser pass
before this variant goes in front of the client.

No backend to review for this variant (v3 is a static single-page site — no equivalent
of a Backend Dev/API deliverable was in scope).
