---
name: d10-pr-colors
description: Recolor a CivicPlus **premium** Customer Brand Template Figma file to a government site's brand. The premium template has NO color variables — colors are raw SOLID fills in the "Web Dev Assets" (labeled "Module Colors") frame. Extract the prominent brand colors from a supplied mockup/screenshot and remap the red/maroon placeholder fills across the Module Colors swatches, Interior Headline samples, and Sub Nav groups. The topmost subnav background must match the interior-page sidebar background; interior text colors follow the brand; Active Tab + View All button take the brand color. Also update the ` - Template Specifications` frame's Color Palette swatches + hex labels + interior typography to match. All text must pass WCAG AA (AAA preferred). Trigger with /d10-pr-colors or when the user gives a premium Customer Brand Template file key + a site mockup and asks to set brand colors.
---

# DS Colors — Premium Customer Brand Recolor

Recolor a **premium** CivicPlus "Customer Brand Template" Figma file to a gov't site's brand.

> **The premium template has NO color variables.** Older templates exposed `Brand Colors/Color 1..N` variables you set + pruned — the premium template dropped them. Every color is now a **raw SOLID fill** on nodes inside the **"Web Dev Assets"** frame (the big frame whose header text reads **"Module Colors"**). You recolor fills directly; there is nothing to set/prune in a variable collection.

Use the official `figma` MCP (`get_metadata`, `get_screenshot`) for reads and `use_figma` for writes. **Load the `/figma-use` skill before any `use_figma` call.** Colors are `{r,g,b}`, 0–1 range, no alpha.

---

## Inputs the user provides

- **File key** of the premium Customer Brand Template.
- **At least one** brand reference (usually several):
  1. **Home Page Mockup** — a Figma node scanned from the site via the Figma chrome extension.
  2. **Screenshot** — a full-page image of the current site.
  3. **Interior Page Mockup** — same, for an interior page.
  4. **Graphic buttons** — default + hover state preview.

Read **actual fills** where the reference is a real node; don't eyeball a squished thumbnail. Bump `maxDimension` or screenshot sub-nodes (header, buttons, sidebar) to read true colors.

**Graphic buttons are brand *reference only*** — use them as extra evidence of the primary brand color; do not map their exact default/hover hexes onto template nodes.

---

## The target frame (verified — CO Town of Eaton `hk60Gi7HBaiGEcH6AHAmK8`)

`Web Dev Assets` frame → contains `Module Colors` frame + `Sub Nav Hovers` frame + `Drop Down` frame + Interior Headline symbol samples. **Node IDs differ per file** (the template is copied per customer) — always re-read metadata each run and resolve nodes by their **label text / layer name**, not by hardcoded ID.

**Module Colors swatches** — each `N: LABEL` text sits next to its swatch rounded-rectangle:

| # / label | placeholder | role → remap |
|---|---|---|
| 1, 2: TABLE BACKGROUND | light grays | **neutral — leave** |
| 3: TABLE HEADER | charcoal | **neutral — leave** (table header, not subnav) |
| 4: MODULE BACKGROUND | light | **neutral — leave** |
| 5: MODULE SUB NAV | swatch token for subnav | set to the **brand-dark** subnav color (same as Sub Nav base + sidebar bg) |
| 6: MODULE FEATURE COLUMN | dark maroon | brand **dark** shade |
| 7: HEADLINE TEXT | charcoal on light | **neutral text — leave** (verify AA) |
| 8: REVERSED TEXT | white on dark | **leave white** (it rides the brand-dark panel) |
| 9: REVERSED LINK | maroon | brand **bright/mid** (must read on the dark panel → AA) |
| 10: MODULAR RULE | bright red | brand **bright** |
| 11: HEADLINE UNDERLINE | red rule | brand **bright** |
| 12: SUBTEXT | maroon | brand **dark/mid** (on light → AA with body) |
| 13: Module Headline | bright red | brand **bright** (primary headline color) |
| HR: Horizontal Rule | charcoal divider | **neutral — leave** |
| Table Header Text Color | white/dark | **leave** |
| Website sign in ADA Check | dark panel + `Website Sign In` button | **leave — contrast sample, not a brand slot** (see below) |

The paired demo blocks (`Color 13`, `Headline Color 7` panel, `Text Color 8`, `Link Color 9`, `Color 12`) carry the same red/maroon placeholders — remap them to the matching brand shade so the swatch and its demo agree.

> **Never recolor the `Website sign in ADA Check` block.** The dark panel beneath the `Website sign in ADA Check` label (Cannon Beach `12049:3383`), its translucent `Website Sign In` button and that button's label are a **contrast-verification sample**, not a brand slot — the whole point is that the sample keeps its shipped neutral so a reviewer can check the sign-in button against it. It sits *inside* the `6: MODULE FEATURE COLUMN` frame, so a by-frame sweep grabs it by mistake: recolor `6`'s own swatch and feature-column demo, and **skip the panel that carries the `Website sign in ADA Check` label**. Same rule as `/d10-pr-header` §7.

**Sub Nav Hovers frame** — the row backgrounds are **grouped** (`Group 33` = base *Sub Nav*, `Group 34` = *Tier 1 Hovers*, `Group 35` = *Tier 2*, `Group 36` = *Tier 3*; label texts confirm which is which). **Recolor by group** — walk each group's rectangles, don't hunt loose nodes.

**Interior Headline samples** — symbols `Headline`, `Headline Level 2`, `Headline Level 3`, `Normal Text`, `Links` further down the frame. L2/L3 + `Links` are the red placeholders that follow the brand.

**Drop Down frame** — dropdown panel bg + hover row; brand-dark to match subnav.

---

## Workflow

### 1. Confirm inputs & read current state
Confirm the file key + which references were supplied. `get_metadata` on the `Web Dev Assets` frame to resolve current node IDs by label. Screenshot it (`maxDimension` ~1400) to see current placeholder state. Re-read every run — IDs move between files and catch manual edits.

### 2. Extract prominent brand colors from the references
Screenshot / read fills of each reference. **Auto-detect the 1–3 most prominent brand colors** — the ones dominating the header/site-ID, primary buttons, links, and section/accent bars (like the old skill: order by prominence). 1 is fine if that's all that's prominent; up to 3.
- **Ignore the top alert/announcement strip** (thin colored notice bar). Not a brand color — unless the site's genuine header/branding is that hue.
- From the 1–3, derive the working shades used below: a **bright** (headlines, rules, active tab, view-all), a **dark** (subnav/sidebar bg, feature column, reversed-link panel), and light/dark tints as needed. When the site has two distinct brand hues, split: e.g. one hue for headlines, the other (or its dark shade) for subnav.

### 3. Recolor the Module Colors swatches + their demo blocks
Set fills per the table above via `use_figma`. Clone the fills array, don't mutate:
```js
const n = await figma.getNodeByIdAsync(ID);
const fills = JSON.parse(JSON.stringify(n.fills));
fills[0].color = { r, g, b };          // 0–1, no alpha
n.fills = fills;
```
Do one logical group per `use_figma` call (it's atomic — a throw rolls the whole script back) and return the affected node names.

### 4. Sub Nav — topmost background MUST match interior sidebar
The **topmost subnav background** (base `Sub Nav` group's first row) and the **interior-page sidebar background** are the same charcoal placeholder and must end up the **same brand-dark color**. Read the interior sidebar fill from the interior mockup (or use the derived brand-dark), then:
- Set the base `Sub Nav` group rows to that brand-dark.
- Set the interior sidebar background to the identical value.
- Set the **`5: MODULE SUB NAV`** swatch token to it too.
- Tier 1/2/3 hover groups → lighter/darker brand shades stepping off the base (match the placeholder's own light→dark stagger). Active/selected row → the brand **bright**.
- Dropdown panel + hover → brand-dark to match.

**Scope charcoal→brand to subnav + sidebar containers only.** Thin `#383838` table dividers, the `3: TABLE HEADER` swatch, and `HR: Horizontal Rule` stay neutral.

### 5. Interior text colors follow
Recolor the interior text samples to track the brand: `Headline Level 2`, `Headline Level 3`, and interior `Links` (`Normal Text Link`) → the brand **bright/mid**. `Headline` (L1) and `Normal Text` stay their neutral charcoal unless the site brands them.

Breadcrumb + inline body links are **segment-level fills** — use `getStyledTextSegments(['fills'])` + `setRangeFills` (load the node's fonts first), NOT node `fills`.

### 6. Active Tab + View All button
Set the **Active Tab** background and the **View All** button to the site's brand color (the bright shade). White label text on them must pass AA — darken the shade if borderline.

### 6b. ` - Template Specifications` frame — Color Palette + Interior Typography
A **separate sibling frame** named **` - Template Specifications`** (its own header text reads **"Color Palette"**; not inside `Web Dev Assets`) documents the brand for the client. Recolor it to match what you applied in Module Colors — it is easy to miss and a seed-copy leaves it showing the **previous** customer's colors.

- **Color Palette** — a row of ~5 swatch rounded-rectangles (`Rectangle 1..5`) each with a **hex TEXT label** directly below it (`#RRGGBB`). The **last 3 are neutrals** (`#757575 / #A7A7A7 / #D6D6D6`) — **leave**. The **first 1–2 are the brand swatches**.
  - Set each brand swatch **fill** to the exact hex you used in Module Colors — read them back rather than guessing: `13: Module Headline` = the **bright**, `5: MODULE SUB NAV` / Sub Nav base / feature column = the **dark**. Two brand swatches → swatch 1 = bright/primary, swatch 2 = dark shade. (If the site has two distinct hues, use those; if it collapsed to one hue, use primary + its dark shade.)
  - **Rewrite each brand swatch's hex label TEXT to match its new fill.** After a seed copy the fill may already be updated while the label still reads the seed's hex (e.g. label still says `#00467F` over a green swatch) — the swatch and its label MUST agree. Labels are TEXT nodes: load the node's fonts before `setText`.
- **Interior Typography** samples (`Headline`, `Headline Level 2..5`, `Normal Text`, `Links` instances in this frame) — recolor exactly like the Module Colors interior samples: `Headline Level 2/3/4/5` + `Links` → brand **bright/mid**; `Headline` (L1) + `Normal Text` → neutral charcoal. Use `getStyledTextSegments`/`setRangeFills` (load fonts first) for the instance text.

### 7. Contrast — every text must pass AA (AAA preferred)
For each recolored pair (text over background), verify WCAG contrast:
- White/reversed text on brand-dark (subnav, sidebar, feature column, reversed-link panel, active tab, view-all) → **≥ 4.5:1** AA; darken the brand-dark until it passes (aim ≥ 7:1 AAA where achievable).
- Brand-colored text/links on light backgrounds (Module Headline, L2/L3, Modular Rule, Subtext) → same ≥ 4.5:1 vs the light bg.
- Body text `#383838` on any light tint stays AA.

Screenshot each recolored region and eyeball that bright reads as the accent and dark reads as a deeper shade of the same brand hue.

### 8. Verify
Re-screenshot the `Web Dev Assets` frame, the interior page, the subnav, **and the ` - Template Specifications` frame**. Confirm: swatches + demo blocks remapped, subnav base = sidebar bg = `5: MODULE SUB NAV` token, tiers stepped, interior L2/L3/links branded, Active Tab + View All branded, **Color Palette brand swatches recolored with matching hex labels + typography branded**, all text AA. Report what changed.

---

## Gotchas
- **Load `/figma-use` before every `use_figma` call.** Fills are `{r,g,b}` 0–1, no alpha; clone the fills/strokes array, never mutate in place.
- **No variables to touch** — do not look for or create a `Customer Brand Template` variable collection; the premium template has none. All work is raw fills.
- **Resolve nodes by label/layer name, not hardcoded ID** — IDs differ per customer file. Re-read `get_metadata` each run.
- **Subnav backgrounds are grouped** (`Group 33`=Sub Nav, `34`=Tier 1, `35`=Tier 2, `36`=Tier 3) — recolor per group, not loose rectangles.
- **Topmost subnav bg == interior sidebar bg == `5: MODULE SUB NAV` token** — keep all three identical.
- **`use_figma` is atomic** — one logical group per call; a throw rolls back the whole script. Return affected node names.
- **Scope charcoal→brand to subnav/sidebar only.** Table Header swatch, HR rule, and thin dividers must stay neutral.
- Breadcrumb + inline body links are **segment fills** (`getStyledTextSegments`/`setRangeFills`, load fonts first), not node fills.
- Graphic buttons are **reference only** — don't copy their exact hexes onto nodes.
- The mockup node can be enormous — bump `maxDimension` or screenshot header/sidebar/button sub-nodes to read real colors.
- **Never recolor the `Website sign in ADA Check` block** — the dark panel under that label, its `Website Sign In` button and the button label. It is a contrast sample, not a brand slot, and it lives inside the `6: MODULE FEATURE COLUMN` frame where a by-frame sweep will grab it.
- **Never recolor the CivicPlus vendor logo.**
- **Don't forget the ` - Template Specifications` frame** (separate sibling of `Web Dev Assets`, header "Color Palette"). A seed copy leaves its Color Palette swatches + hex labels + typography showing the previous customer's brand. Update brand swatch fills to the applied Module Colors hexes, **rewrite each swatch's hex label TEXT to match** (fill and label often disagree after a copy), and leave the 3 neutral grays.

## Follow-up: rename GB (Graphic Button) icons in the "Assets" frame
The **"Assets"** frame has a row of **GB icon** instances, left→right in the **same order** as the homepage **"Graphic Buttons"** GB-Circle buttons. Rename each to `GB Icon - <label>`. Homepage labels are often **"TBD"** placeholders — pull real labels from the **base mockup**, and match by **position, not glyph**. If the site has fewer buttons than template slots, trailing icons are spares — leave them.
