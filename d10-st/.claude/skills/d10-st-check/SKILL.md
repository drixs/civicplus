---
name: d10-st-check
description: Final-polish QA pass for a D10 STANDARD (CivicStandard 11) site file built with /d10-st-v2. Walks the finished Figma file against the original site and flags anything missing, unmodified, inconsistent, or UNDER-DESIGNED — design customization (gradients, outlines, opacity, pseudo accents, sourced hover colors, icon style, banner crop, module presentation), plus colors, nav, banner, logo, graphic buttons, footer, Interior mirror, accessibility, exports, credits, reference links. Reports a checklist of pass/fail items; does not rebuild. Trigger with /d10-st-check or when the user asks to check/QA/polish a finished standard site before hand-off.
---

# D10 Standard — Final Check (v2)

Verify-only pass over a **CivicStandard 11** file built with `/d10-st-v2`. Compare the build against the original site the user supplies; report each item as ✅ / ⚠️ / ❌ with the node + fix. Do **not** rebuild — surface gaps so the user (or a `/d10-st-v2` re-run) can fix them. Load `/figma-use` before any `use_figma` read.

> **This check has two halves and BOTH must pass.**
> **A. Completeness** — is everything filled in and wired correctly? (what v1 of this check tested)
> **B. Design fidelity** — does it actually *look like the customer's site*?
> A build can be 100% complete and still fail. **A file that passes every completeness box but used none of the design latitude is a ❌, not a ✅.** Run section B first — it's the one that gets skipped.

---

## A. Design fidelity & customization — run this FIRST

**The latitude (from the design lead):** placement and dimensions are LOCKED; colors, gradients, shapes, outlines, opacities are FREE; a pseudo accent may be added after any header. Accessibility is the only gate. The purpose is to better match the original site and ease the customer's transition.

**Gate question before anything else:** *list every element on this build that differs from the raw template.* If that list is empty or near-empty → **❌ UNDER-DESIGNED**, stop and report that as the headline finding.

**Latitude used**
- [ ] At least some of the free list (colors / gradients / shapes / outlines / opacities / pseudo accents) is actually in use, sourced from the original — not template defaults carried through.
- [ ] Every treatment traces back to something the **original site** does — not invented, not template-default.
- [ ] **Placement and dimensions are UNCHANGED** — nothing moved or resized. (Exception: a GB-box/banner overlap the user explicitly approved.)
- [ ] **Restraint:** loud/high-chroma accents (bright green, yellow) appear only as outlines, rules and small accents — **never** as large fills or full-width bands.

**Gradients**
- [ ] Gradients the original uses are reproduced — correct colors, **correct stop order**, correct direction (screenshot-verified, not assumed).
- [ ] Gradient-bearing nodes were overridden **in place** — no instance was detached to achieve it.

**Outlines**
- [ ] Outline/border treatments from the original are present (button outlines, container rules), with matching color and weight.
- [ ] Any one-sided rule (e.g. a gradient rule across the top of the GB box) renders correctly.
- [ ] **Decorative nodes added to auto-layout containers are `layoutPositioning='ABSOLUTE'`** — re-read the `Graphic Buttons` container height and the first button's y against the template. A rule appended in-flow silently grows the frame (104→125px seen on Polk) and breaks LOCKED dimensions.

**Pseudo accents**
- [ ] Where the original has a decorative mark after a heading, a pseudo accent exists after that header.
- [ ] It is **small** (accent, not band), sits as the header's next sibling, is named descriptively, and doesn't push the heading off its grid position.

**Banner crop / focal point**
- [ ] The photo's **subject matter is clearly visible** — doorway, flagpole, seal, signage, any text in the image. Not cropped off or cut through.
- [ ] Checked on **BOTH** Header Artwork frames (home + interior — different aspect ratios, a crop good on one can fail the other).
- [ ] Verified **in the prototype view**, not only on canvas.

**Icon style**
- [ ] Icon **weight** matches the original (bolder/filled where the original is filled; defaults to `Bold` when ambiguous), sourced from the **premium DS file** `ipQcbyXC0zx3SMB4YTqqqT` page `4005-13576` — the local Icons page and `Design System-CP` are outline-only, so an all-outline icon set is a sign the premium source was skipped.
- [ ] Weight is **consistent across every GB** — no mix of linear and filled in one row.

**Module presentation (news / calendar)**
- [ ] If the original **expands in place**, the build uses the **accordion** presentation (we have no expand mechanism in a static prototype). If the original is a static list/link-out, that form is kept.
- [ ] Module coloration **matches the graphic buttons below** — the two read as one system, not two unrelated widgets.

**Hover states sourced from the original**
- [ ] **Nav hover underline** uses the color the original uses on hover — *not* Main 1 by default. (Main 1 only where the original gives no hover signal.) Bound to a variable where one holds that color.
- [ ] **GB hover** reproduces the original's hover color change — the right property changing to the right color.
- [ ] If the icon is meant to be **two different colours across states**, a second `Swap-Icon-Hover` INSTANCE_SWAP slot exists and both slots are set — a single swapped icon cannot recolour per variant. Verified by `setProperties({Hover:'True'})` and reading the fill, **not** from the canvas. (If one colour is used, it passes AA on *both* cards.)

---

## B. Completeness

**Colors**
- [ ] All 9 `Illustrative Colors/` vars set from the original (not template defaults); every text-on-bg pairing passes **WCAG AA**.
- [ ] Module Colors are **aliased** to the Illustrative set (not stale literals) — screenshot one accordion + one module-feature block; colors flowed through.
- [ ] GB **default vs hover** read as two visibly distinct colors (Main 2 vs Main 1) — check components-page GB `1-286` `Hover=False`/`Hover=True`. Not two near-identical shades.
- [ ] **Override list exists** — every node taken off the palette with a raw paint is recorded and reported, so the user knows what won't follow a future variable change.

**Nav / header** (Homepage **and** Interior)
- [ ] Item **count + labels** match the original exactly (watch for a right-cropped trailing item in the reference).
- [ ] Utility row (Home / Staff Login / Contact Us / Socials + Search) visibility matches the original — not the template default. **Items the original lacks are hidden** (commonly `Staff Login`).
- [ ] Every visible nav underline `LINE` stroke is **the same chosen hover color**, including the first item (the one that silently stays `Secondary 2`).
- [ ] **Search field** carries the original's treatment (e.g. accent outline) — outline, not a loud fill — and is mirrored on Interior.

**Banner / Logo**
- [ ] Banner image on the **inner photo RECTANGLE** of `Header Artwork` (home + interior), `scaleMode:'FILL'`, no stretch — not on the frame itself.
- [ ] Site-ID logo present in the **navbar** and the **Assets** Site ID frame; vector logos rasterized to PNG.

**Graphic Buttons**
- [ ] Each GB relabeled to the original + icon swapped to the semantic match; count is **even** (odd → one `TBD`).
- [ ] GB **styling** applied: outline, fill (solid or gradient), **icon color and text color set independently of the fill**, corner radius — all matching the original.
- [ ] **GB container box** treated per the original — gradient top rule, OR transparent/overlap (user-approved), OR gradient pushed into the buttons. **One** of these, not all three.
- [ ] Styling applied identically across **all three** GB sets: Homepage, Assets rows (default + hover), Interior.
- [ ] Assets GB rows (top=default, below=hover) match the Homepage GBs; standalone `GB Icon/<label>` clones present with **SVG** export — **including `GB Icon/TBD`**, plus a `GB Icon/<label> Hover` row when the icon changes colour on hover.
- [ ] **Export names carry no symbols** (Laine's review rule): every `GB Icon/…` label is letters, digits and spaces only (`&` and `/` → `and`, `-` → space, commas etc. dropped — e.g. `Tax and Parcel Search`, `Text Message Sign Up`).
- [ ] **Assets Site ID is named `<Place> <State full name> Homepage`** — no `ST - ` prefix, no symbols, no `City of`/`Town of`/`Village of`/`Township`, county qualifier kept when the logo shows one (e.g. `Thornbury Delaware Pennsylvania Homepage`, `Gray County Kansas Homepage`).
- [ ] `Search Button/Default` + `Search Button/Hover` present in Assets beside the matching GB rows, with **SVG** export, and carrying any step-6b search restyle.

**Footer** (Homepage + Interior identical)
- [ ] Address `City/Town, State`; phone line keeps the `Phone: ` prefix, underline on the **number segment only**; full-address line if present.
- [ ] Social icons + quick-links visibility match the original; anything the original lacks is off.
- [ ] **Footer `Staff Login` is hidden — ALWAYS, regardless of what the original shows** (Homepage + Interior). The *header* utility-row Staff Login still follows the original; don't conflate them. Verify with `figma.skipInvisibleInstanceChildren = false`.
- [ ] **CivicPlus banner bar recolored**, sourced from the site's **logo** (sampled, not eyeballed), restrained rather than a loud accent; CP wordmark variant (light/dark) switched to stay legible.

**Interior mirror**
- [ ] Interior matches Homepage on **every v2 customization** — not just labels: hover underline color, search outline, GB styling, CP banner color, footer lines/visibility.
- [ ] Interior banner ("Banner 1") has the interior artwork **with its own crop check**.

**Accessibility (the gate — re-check after every late change)**
- [ ] Nav text + hover underline vs header bg.
- [ ] Search text inside the field, **and the search outline vs the header bg** (an outline that vanishes fails its purpose).
- [ ] **GB text and GB icon vs button fill, in BOTH default and hover** — each state independently.
- [ ] **Text/icons over gradients checked at the WORST stop, not the average** — a label passing over a brown end can fail over the white end.
- [ ] Buttons/cards vs their container, especially after a container went transparent or changed color.
- [ ] Accordion/module text vs module backgrounds.
- [ ] Footer text + CP byline vs the footer bg and the recolored CP banner bar.
- [ ] Pseudo accents: decorative-only is exempt, **but** an accent that is the sole marker of a boundary or state needs **3:1**.
- [ ] Any treatment that couldn't pass AA was adjusted to the nearest compliant version **and the change was reported** — not silently dropped, and not shipped failing.

**Export settings** (audit `page.findAll(n => n.exportSettings?.length)`)
- [ ] Social icons → **no export**. Site ID → **Assets copy only**. Banner → the two **Header Artwork** frames only (and those carry the verified crop). Standalone GB Icons + Assets `Search Button/Default`/`Hover` → **SVG** only. The header's own search button is **not** exported. No duplicate exports.
- [ ] New design nodes (pseudo accents, gradient rules) carry **no** export settings.

**Finishing**
- [ ] Web Dev Assets sub-nav rects (Group 33, all four states) bound to the **same var as Interior `Rectangle 45`** — read it, don't assume Main 3.
- [ ] Accordions read identically on Homepage / Assets / Components page (same presentation and same colors).
- [ ] News/Calendar accordion `Hover` variants (`36:793`, `2014:1473`) are a **dimmed (~67% per channel) version of their `Default`** variant, e.g. Bangs `#355E15` → `#233F0E`. They should not be a stale literal.
- [ ] Template Specifications hex labels updated to the resolved palette; gradients/override colors noted there too.
- [ ] Credits TEXT = `Designer: Drix\nAD:\nPM:`.
- [ ] **Figma comment** pinned to the `References` SECTION carrying the user-supplied site URL + socials (or `None`) — never scraped. A `Reference Links` TEXT node instead means the comment was never posted (no token) — flag it as outstanding, not as a pass.
- [ ] **Prototype reviewed**: banner subject visible at prototype scale, accents/gradients/outlines still read, hover states reachable and correct.

---

## Output

One line per item: `✅/⚠️/❌ <check> — <node/where> — <fix if failing>`.

End with:
1. **Design verdict** — customized, or under-designed. If under-designed, lead with that; it outranks every completeness pass.
2. **What was customized** vs what was deliberately left at template default.
3. **Accessibility failures**, if any — these block hand-off.
4. **The override list** — nodes now off the palette.
5. A short summary of what still needs a `/d10-st-v2` fix.
