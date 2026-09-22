---
name: d10-pr-check
description: Final-polish QA pass for a D10 PREMIUM (Customer Brand Template) site file built with the /d10-pr-* skills. Walks the finished Figma file against the site's "References" section and flags anything missing, unmodified, or inconsistent across header, banner/graphic buttons, body, footer, and colors — in BOTH the ` - Homepage` and ` - Interior` scaffolds. Reports a checklist of pass/fail items; does not rebuild. Trigger with /d10-pr-check or when the user asks to check/QA/polish a finished premium site before hand-off.
---

# D10 Premium — Final Check

Verify-only pass over a **premium Customer Brand Template** file built with `/d10-pr-header`, `/d10-pr-body`, `/d10-pr-gbs`, `/d10-pr-footer`, `/d10-pr-colors`. Compare the build against the file's own **References** section (home + interior + screenshot); report each item ✅ / ⚠️ / ❌ with node + fix. Do **not** rebuild — surface gaps for a targeted `/d10-pr-*` re-run. Load `/figma-use` before any `use_figma` read.

## Checklist

**Scaffolds** — every region built in **both** ` - Homepage` **and** ` - Interior`.

**Colors** (`/d10-pr-colors`)
- [ ] Brand colors remapped across the `Module Colors` swatches, Interior Headline samples, and Sub Nav groups; topmost subnav bg = interior sidebar bg.
- [ ] ` - Template Specifications` Color Palette swatches + hex labels + interior typography updated to match.
- [ ] All text passes **WCAG AA** (AAA preferred).
- [ ] `Website sign in ADA Check` block left at its shipped neutral — **not** recolored.

**Header** (`/d10-pr-header`)
- [ ] Correct Header Group (one-tier vs two-tier + sub-variant) matches the reference; nav labels rewritten; spare items hidden.
- [ ] Nav hover (`#cc0020` default) recolored to brand; utility links + only the site's actual socials shown; search hover bg branded. Logo/Site ID left for manual swap.

**Graphic Buttons** (`/d10-pr-gbs`)
- [ ] GB group cloned into both scaffolds; each label rewritten; semantic icons swapped from `Outline`.
- [ ] Ring/fill/icon colored for default + hover (snapped to Module Colors, AA); leftmost button in hover state; container band color set.
- [ ] Each finished icon cloned into `Assets` as `GB Icon/<Label>` with **SVG** export.

**Body** (`/d10-pr-body`)
- [ ] Each reference band classified (News / Calendar / Tabs / Facebook / quick-links) and the closest DS group filled in **reference order**; extra containers cloned when needed.
- [ ] Real event dates/titles/times + news headlines/summaries written; red placeholders repainted to brand (AA); placeholder images kept.
- [ ] Spotlight/slideshow bands **reported, not built** — flagged to the user.

**Footer** (`/d10-pr-footer`)
- [ ] Closest Footer Group placed in both scaffolds; address / phone / footer links / utility links filled from the reference (pipes stripped, spare rows hidden).
- [ ] Only the site's actual socials shown (white on dark); footer bg sampled + snapped to palette, CP Byline one step darker. Footer Logo untouched.

## Output
One line per item: `✅/⚠️/❌ <check> — <node/where> — <fix if failing>`. End with a short summary of which `/d10-pr-*` skill still needs a fix pass.
