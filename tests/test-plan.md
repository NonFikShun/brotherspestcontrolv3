# Test Plan — Brothers Pest Control v3 ("Tech-Forward Defense")

QA test plan for the Brothers Pest Control LLC v3 template variant. Written before the
Content Dev brief or Frontend Dev build exist, so this defines *what* will be checked once
they land, sourced against the real business's existing site:
`/home/claude/brotherspest/existing/brotherspestcontrolllc-main/src/App.jsx`.

No fact below is invented — every value was copied verbatim from that source file on
2026-08-20.

---

## 1. Fact-Accuracy

The v3 site is a new creative execution, but every real business fact must be byte-exact
correct. Check each of the following appears, unaltered, somewhere in the built site:

- [ ] **Phone**: `(803) 200-2033` (and matching `tel:8032002033` link target where used as an href)
- [ ] **Email**: `office@brotherspestcontrol.net` (and matching `mailto:` link where used)
- [ ] **Booking URL** (GorillaDesk, exact string, not truncated/re-encoded):
      `https://portal.gorilladesk.com/brospestcontrol/booking?fbclid=IwY2xjawTnX89wZG9mBWV4dG4DYWVtAjEwAGJyaWQRMUFJbFFKTzVnUlVubElSN3FzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEewezlgg4vY1GfRL_hwmaiOZm5tj9zatPW8vrMeHS6EONmKB9_aHTJDhF3_zY_aem_PuyCdJYUeGN5oBeG-N2Fog`
- [ ] **Instagram URL**: `https://www.instagram.com/brothers_pest`
- [ ] **All 9 service-area locations**, exact names, none dropped/added/altered:
      Aiken, GA · Martinez, GA · Thomson, GA · Graniteville, SC · Evans, SC ·
      Grovetown, GA · North Augusta, SC · Hephzibah, GA · Augusta, GA
- [ ] **All 6 services**, exact titles (descriptions may be re-worded to fit the
      "Tech-Forward Defense" voice, but the underlying service must not change or be dropped):
      1. Ant Control
      2. Roach Prevention
      3. Spider & Web Removal
      4. Termite Treatment
      5. Wildlife Control
      6. Preventative Pest Plans
- [ ] **All 3 testimonials, verbatim quote text and attribution**:
      1. John M. — "Professional service and honest pricing. They really care about their customers."
      2. Sarah H. — "Excellent work! They got rid of our termite problem completely."
      3. David L. — "Family-owned feel with professional results. Highly recommend Brothers!"
- [ ] **Military/first-responder discount line**: "10% Military & First Responder Discount"
      (wording may be restyled visually — e.g. iconography — but the 10% figure and
      "Military & First Responder" phrase must not be altered)
- [ ] **Licensing line**: "Licensed and Insured in Georgia and South Carolina" (both states
      named, no state dropped)
- [ ] **Copyright year**: 2026 (e.g. "© 2026 Brothers Pest Control. All rights reserved.")
- [ ] Company legal/display name "Brothers Pest Control" used consistently (not renamed or
      abbreviated inconsistently across pages)
- [ ] No numbers, addresses, URLs, names, or quotes appear anywhere in the build that are
      NOT traceable back to App.jsx — flag anything that looks fabricated (e.g. a made-up
      street address, a fake review, a different phone number, invented stats/certifications)

Method: diff each fact against App.jsx directly, not against the creative brief (the brief
is a secondary source and could itself introduce drift).

## 2. Structural Completeness

- [ ] Every page/section defined in the Content Dev creative brief actually exists in the
      build (cross-check brief's IF against delivered files)
- [ ] All internal navigation links (nav bar, footer, in-page anchors, CTA buttons) resolve
      to a real section/page — no `href="#"` placeholders, no dead links
- [ ] All images/icons referenced resolve (no 404s, no broken `src` paths, no missing alt text)
- [ ] Contact form (if present) has all fields wired to something functional or a clearly
      documented stub
- [ ] No lorem ipsum, "Lorem", "TODO", "TBD", "[placeholder]", "Company Name", or other
      obvious scaffolding text remains anywhere in shipped copy
- [ ] Booking CTA(s) point to the real GorillaDesk URL, not a placeholder `#book` anchor
- [ ] Phone/email links use proper `tel:` / `mailto:` schemes, not plain text where a link
      was clearly intended

## 3. Visual Polish & Creative-Direction Fit ("Tech-Forward Defense")

The brief for v3 calls for a modern, bold, precise, security/systems-style tone — pest
control framed like a home-defense/security system, likely dark-mode-leaning with a vivid
signal-color accent. Check:

- [ ] The design reads as genuinely distinct from a generic Bootstrap/template look — custom
      layout choices, not just a color swap on a boilerplate
- [ ] Dark theme (if used per brief) is applied consistently — no unstyled white flashes,
      no leftover light-theme component
- [ ] A single vivid "signal" accent color is used deliberately and consistently (e.g. for
      CTAs, active states, alerts) rather than scattered inconsistently
- [ ] Iconography/copy actually leans into the "security system / home defense" framing
      (e.g. language like "threat detection," "perimeter," "system armed" — whatever the
      brief specifies) rather than defaulting to generic pest-control clip art
- [ ] Typography, spacing, and component styling feel intentional and polished, not default
      browser styling
- [ ] Compare side-by-side against the brief's mood/reference notes — flag any section that
      doesn't match the stated direction

## 4. Accessibility (WCAG AA) — Contrast Focus

A prior sibling project (v-series) had a real, shipped contrast bug that QA caught here, so
this gets extra rigor — **compute actual contrast ratios, don't eyeball colors**.

- [ ] For every distinct text/background color pairing on the site, compute the WCAG
      contrast ratio (e.g. via a contrast-ratio calculator/script against the actual hex
      values in the CSS, not a visual guess)
- [ ] Normal body text (<18pt / <14pt bold): ratio ≥ 4.5:1
- [ ] Large text (≥18pt, or ≥14pt bold): ratio ≥ 3:1
- [ ] UI components / graphical elements (buttons, form borders, icons conveying meaning):
      ratio ≥ 3:1 against adjacent color
- [ ] Pay special attention to dark-theme trouble spots: accent-color text on dark
      backgrounds, muted/secondary text (often too low-contrast gray-on-gray), placeholder
      text in form fields, disabled/hover states, text over background images or gradients
- [ ] Check contrast in every distinct section/background (hero, features, pricing/CTA,
      footer) individually — a passing ratio in one section does not imply another passes
- [ ] Interactive elements have visible focus states with sufficient contrast (keyboard nav)
- [ ] All images have meaningful alt text; decorative images have empty alt
- [ ] Form inputs (if any) have associated labels, not placeholder-only labeling
- [ ] Record every failing pair with its actual computed ratio in the report — not just
      pass/fail

## 5. Responsive Behavior

- [ ] Mobile width (~375px): no horizontal scroll/overflow, nav collapses to a working
      mobile menu, touch targets are adequately sized, text remains readable
- [ ] Tablet width (~768px): layout adapts sensibly (not just a stretched mobile or squeezed
      desktop layout)
- [ ] Desktop width (~1440px+): content doesn't over-stretch awkwardly, max-width containers
      used appropriately
- [ ] Images scale/crop appropriately at each breakpoint, no distortion
- [ ] Test the actual breakpoints the CSS defines, not just three arbitrary widths, if they
      differ from the above

## 6. Console / Runtime Errors

- [ ] Open the built site live (e.g. via local server or opening the HTML directly) and
      check the browser console for JS errors or warnings
- [ ] Check the Network tab for failed requests (404s on assets, fonts, scripts)
- [ ] If a contact form exists, verify submitting it (or attempting to) doesn't throw an
      uncaught error
- [ ] Verify no broken references to frameworks/libraries that aren't actually included

---

## Reporting

Findings will be written to `/home/claude/brothers-v3/tests/report.md` with an explicit
pass/fail per checklist item above, computed contrast ratios (not just pass/fail) for
section 4, and a summary sent to the team lead once both Content Dev's brief and Frontend
Dev's build are available for review.
