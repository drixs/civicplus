---
name: d10-st-check
description: Final-polish QA pass for a D10 STANDARD (CivicStandard 11) site file built with /d10-st. Walks the finished Figma file against the reference/mockup and flags anything missing, unmodified, or inconsistent — colors, nav, banner, logo, graphic buttons, footer, Interior mirror, export settings, credits, reference links. Reports a checklist of pass/fail items; does not rebuild. Trigger with /d10-st-check or when the user asks to check/QA/polish a finished standard site before hand-off.
---

# D10 Standard — Final Check

Verify-only pass over a **CivicStandard 11** file already built with `/d10-st`. Compare the build against the reference mockup the user supplies; report each item as ✅ / ⚠️ / ❌ with the node + fix. Do **not** rebuild — surface gaps so the user (or a `/d10-st` re-run) can fix them. Load `/figma-use` before any `use_figma` read. This checklist condenses `/d10-st` step 12 + its gotchas.

## Checklist

**Colors**
- [ ] All 9 `Illustrative Colors/` vars set from the mockup (not template defaults); every text-on-bg pairing passes **WCAG AA**.
- [ ] Module Colors are **aliased** to the Illustrative set (not stale literals) — screenshot one accordion + one module-feature block; colors flowed through.
- [ ] GB **default vs hover** read as two visibly distinct colors (Main 2 vs Main 1) — check components-page GB `Hover=False`/`Hover=True`.

**Nav** (Homepage **and** Interior)
- [ ] Item **count + labels** match the reference nav exactly (watch for a right-cropped trailing item in the mockup).
- [ ] Utility row (Home / Staff Login / Contact Us / Socials + Search) visibility matches the mockup — not the template default.
- [ ] Every visible nav underline `LINE` stroke = **Main 1** (`VariableID:2191:769`), incl. the first item (light CS11 header).

**Banner / Logo**
- [ ] Banner image on the **inner photo RECTANGLE** of `Header Artwork` (home + interior), `scaleMode:'FILL'`, no stretch — not on the frame itself.
- [ ] Site-ID logo present in the **navbar** and the **Assets** Site ID frame; vector logos rasterized to PNG.

**Graphic Buttons**
- [ ] Each GB relabeled to the mockup + icon swapped to the semantic match; count is **even** (odd → one `TBD`).
- [ ] Assets GB rows (top=default, below=hover) match the Homepage GBs; standalone `GB Icon/<label>` clones present with **SVG** export; `Search Button/Default` + `Search Button/Hover` present beside the default/hover rows with **SVG** export.

**Footer** (Homepage + Interior identical)
- [ ] Address `City/Town, State`; phone line keeps the `Phone: ` prefix, underline on the **number segment only**; full-address line if present.
- [ ] Social icons + quick-links visibility match the mockup.
- [ ] Footer `Staff Login` quick link is **hidden** (always, regardless of mockup).

**Export settings** (audit `page.findAll(n => n.exportSettings?.length)`)
- [ ] Social icons → **no export**. Site ID → **Assets copy only**. Banner → the two **Header Artwork** frames only. Standalone GB Icons + Assets `Search Button/Default`/`Hover` → **SVG** only. No duplicate exports.

**Finishing**
- [ ] Web Dev Assets sub-nav rects (Group 33) bound to the **same var as Interior `Rectangle 45`** (read it, don't assume Main 3).
- [ ] Accordions read identically on Homepage / Assets / Components page.
- [ ] Credits TEXT = `Designer: Drix\nAD:\nPM:`.
- [ ] `Reference Links` TEXT present in the References section (user-supplied URL + socials, or `None`).

## Output
One line per item: `✅/⚠️/❌ <check> — <node/where> — <fix if failing>`. End with a short summary of what still needs a `/d10-st` fix.
