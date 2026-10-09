---
name: d10-pr-colors
description: Recolor a CivicPlus **premium** Customer Brand Template Figma file to a government site's brand. The premium template has NO color variables — colors are raw SOLID fills in the "Web Dev Assets" (labeled "Module Colors") frame, and the file's own "Module Color Usage" frame is the authoritative spec for what each numbered color means. Extract the prominent brand colors from a supplied mockup/screenshot, then drive the whole palette off Color 6 (dark module chrome) and Color 13 (headline): Colors 1/2/4/5 are light brand tints, 3 is a dark brand table header, 7/8/9/10 are reversed values sitting on 6, 12 is a lighter value of 13, and HR is a darker shade of 4. Also recolor the Sub Nav component sets, Drop Down, interior scaffold and the ` - Template Specifications` Color Palette swatches + hex labels. Never recolors the `Create a Website Account` banner or the `Website sign in ADA Check` panel. All text must pass WCAG AA (AAA preferred). Trigger with /d10-pr-colors or when the user gives a premium Customer Brand Template file key + a site mockup and asks to set brand colors.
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

## 0. READ THE IN-FILE SPEC FIRST — the `Module Color Usage` frame

Every premium file ships a small sibling frame named **`Module Color Usage`** (next to `Web Dev Assets`). It is the **authoritative definition** of what each numbered color means, and it overrides any assumption in this skill. **Read it every run** (`get_screenshot`, or pull the TEXT nodes via `use_figma`) before deciding a single hex.

Its contents (verbatim, as of TX City of Boyd `2S8jU7Gi8bRpDaYUFK5jmU` / `4084:13375`):

| Color | Spec text |
|---|---|
| **1** | Exact same as 4; same color range as 2 & 5 but darker shade or vice versa. |
| **2** | Exact same as 5; same color range as 1 & 4 but lighter shad\[e\] or vice versa. |
| **3** | Same color range as 1 & 2, needs to be **dark so white text is compliant**. |
| **4** | Exact same as 1. |
| **5** | Exact same as 2. |
| **6** | **Module layout and Create website background**, must be dark and must be **darker than 4**. |
| **7** | Reversed-out heading; **sits on Color 6**. |
| **8** | Reversed-out text; sits on Color 6; should be **VERY light…maybe almost white**. |
| **9** | Reversed-out links; sits on Color 6; **lighter version of color 6** works well. |
| **10** | Reversed-out HR; sits on Color 6; **subtle & same color range as 6**. |
| **11** | HR rule under content header (in text sample). |
| **12** | Secondary text; subtext for modules (ex. dates within news module); **lighter value of headline or sub1**. |
| **13** | **Headline for modules; same as headline** (instead of Page Title). |
| **HR** | "Module Rule: sits on Color 4, should be a **darker shade of 4**." |
| **Table Header** | Text color for table header text. **Must contrast color 3.** Usually black or white. |

### What this spec actually means

1. **Colors 1/2/4/5 are BRAND tints, not neutral grays.** The seed ships them as `#f5f5f5` (1 & 4) and `#e5e5e5` (2 & 5) only because the seed is colorless. Replace them with **light tints of the brand hue** at roughly the same lightness, keeping the pairing exact: `1 == 4`, `2 == 5`, one pair a step darker than the other.
2. **Color 3 is a DARK brand value** (not a neutral charcoal) — it must carry white text at ≥ 4.5:1.
3. **Color 6 is the whole dark module chrome.** It drives the **Sub Nav** component sets, the **Drop Down** panel and the **feature column**. It is the anchor for 7/8/9/10.
   - **Exception — despite the spec's "Create website background" wording, the `Create a Website Account` banner and the `Website sign in ADA Check` panel are NEVER recolored.** Both keep their shipped `#383838`. See §"Never recolor" below.
4. **Color 5 is NOT the sub nav background.** The swatch is labelled `5: MODULE SUB NAV`, but the spec says `5 == 2` — a light tint. The dark sub nav chrome is **Color 6**. Verify against the seed: in a colorless seed the Sub Nav components and the Color 6 swatch share the *same* hex, while the Color 5 swatch matches the Color 2 swatch.
5. **Color 12 must be a LIGHTER value than Color 13**, not equal to it. Both must stay ≥ 4.5:1 on the light surface they sit on.
6. **HR is brand-tinted too** — a darker shade of Color 4, not a leftover neutral gray.

---

## The target frame

`Web Dev Assets` frame → contains the `Module Colors` block, the **Sub Nav component sets**, the `Drop Down` group, the `Interior Calendar`, the `Interior View All` component set, and the Interior Headline symbol samples. **Node IDs differ per file** (the template is copied per customer) — always re-read metadata each run and resolve nodes by their **label text / layer name**, not by hardcoded ID.

### Module Colors swatches

Each `N: LABEL` text sits directly **below** its swatch rounded-rectangle; match swatch→label by x/y, not by layer order. Several swatches are nested in groups whose names list two slots (e.g. `1: TABLE BACKGROUND 4: MODULE BACKGROUND`) — the group holds both swatches plus the demo table cells.

| # / label | role → remap |
|---|---|
| 1: TABLE BACKGROUND | **light brand tint A** (`== 4`) |
| 2: TABLE BACKGROUND | **light brand tint B** (`== 5`), one step off A |
| 3: TABLE HEADER | **dark brand** — white header text must hit ≥ 4.5:1 |
| 4: MODULE BACKGROUND | **light brand tint A** (`== 1`) |
| 5: MODULE SUB NAV | **light brand tint B** (`== 2`) — *not* the dark subnav color |
| 6: MODULE FEATURE COLUMN | **brand dark** — darker than 4. Drives Sub Nav, Drop Down, feature column (*not* the Create-a-Website banner) |
| 7: HEADLINE TEXT | reversed heading on 6 — near-white, leave `#f8f8f8`-ish (verify ≥ 4.5:1 on 6) |
| 8: REVERSED TEXT | reversed text on 6 — leave white |
| 9: REVERSED LINK | **lighter version of 6** (light brand tint) — ≥ 4.5:1 on 6 |
| 10: MODULAR RULE | **mid tint of 6**, subtle — decorative, ~2.5–3:1 on 6 is correct, AA does not apply |
| 11: HEADLINE UNDERLINE | **brand bright** (the rule under a content header) |
| 12: SUBTEXT | **lighter value of 13** — still ≥ 4.5:1 on its light surface |
| 13: Module Headline | **brand bright** — same color as the interior `Headline` sample |
| HR: Horizontal Rule | **darker shade of Color 4** (brand-tinted, decorative) |
| Table Header Text Color | white or black — whichever contrasts Color 3 |
| Website sign in ADA Check | **never recolor — leave `#383838`** (see below) |

Also recolor the **demo blocks** so swatch and demo agree: `Color 13`, `Color 12`, `Headline Color 7`, `Text Color 8`, `Link Color 9` (vector letterforms), the Modular-Rule demo bars, the HR demo bars, the demo table cells (`Rectangle 33/34/35/41/42/43` = Color 1, `37/38/39` = Color 2, `28/29/30/31/32/36/40` = Color 3), and the two demo panel rectangles behind `Color 13` / `Color 12` (Color 1 and Color 2 families).

> ### Never recolor — two hard exclusions
> These keep their **shipped colors** on every run. They sit next to Color 6 surfaces and match the colorless seed's Color 6 hex (`#383838`), so a by-hex or by-group sweep grabs them — skip them by name.
>
> 1. **`Website sign in ADA Check` panel** — the dark rounded-rectangle under the `Website sign in ADA Check` label inside the `6: MODULE FEATURE COLUMN` group (Boyd `12049:3383`), plus the translucent `Website Sign In` button rectangle and its label. Leave at `#383838` / `#ffffff @ 10%` / white.
> 2. **`Create a Website Account` banner** — the thin strip above the `Header` slot in both scaffolds (FRAME `Create a Website Account`, Boyd `16497:4109` / `16497:4141`): its bar instance `Rectangle 745`, the bar's **master component** (`Rectangle 744`, parked inside the `6: MODULE FEATURE COLUMN` group), the `Create a Website Account` link text (`#f0f0f0`), the `- Manage notification subscriptions…` text and the `Website Sign In` button + label. Leave every color as shipped.
>
> The `Module Color Usage` spec's Color 6 line says "Module layout **and Create website background**" — **do not act on the second half.** An earlier version of this skill did, recoloring both to brand green; the user rejected it (TX City of Boyd, 2026-10-07). Same rule as `/d10-pr-header` §7.

### Sub Nav — component sets, not loose groups

The premium file exposes the sub nav as **four variant component sets**: `Main Style`, `Level 1`, `Level 2`, `Level 3`, each with `Expandable` / `Expanded` / `Hover` variants (`Level 3` has only `Hover=False/True`).

- **The tier stagger is already built in** as black `Overlay` frames (`#000000 @ 20%` on Level 1/2, `@ 60%` on Level 3). **Do not invent tier shades** — just set every variant's **base fill** to Color 6 and the overlays produce the stagger automatically.
- The expanded variants contain nested `Level N` **instances** that carry their own base-fill override — recolor those too. Easiest safe sweep: walk each component set, and for every **non-TEXT** node whose first SOLID fill equals the seed's Color-6 hex, set it to the new Color 6.
- `Hover` variants differ by a **text underline**, not by background. Leave the text fills alone.

### Other brand surfaces in `Web Dev Assets`

- **Drop Down** — panel rectangle → Color 6. The hover row is a white strip; set its text segment (the one that isn't white) to the brand bright.
- **Interior Calendar** — the selected-day ellipse is a red placeholder → brand bright. Check the day number's fill against it.
- **Interior View All** — `State=Default` background → brand bright/interactive color (white label must pass AA); `State=Hover` is white with a dark label → set the label to the same interactive color.
- **Interior Headline samples** — components `Headline`, `Headline Level 2`, `Headline Level 3`, `Normal Text`, `Links`. The red placeholders are typically `Headline` (L1), `Headline Level 3` and `Links`. Per the spec, **Color 13 == the `Headline` color**, so keep those two identical. `Headline Level 2` and `Normal Text` stay charcoal unless the site brands them.
- **"Create a Website Account" bar — DO NOT TOUCH.** A full-width ~35px COMPONENT (often named `Rectangle 744`) *parented inside the `6: MODULE FEATURE COLUMN` group* and reused as an instance at the top of both scaffolds. It is listed here only so you recognize it: it is a hard exclusion (see "Never recolor" above). Its `Create a Website Account` text sits inside the `9: REVERSED LINK` group and looks like the Color 9 demo — it is not; leave it `#f0f0f0`. Recolor only the `Link Color 9` letterforms and the `9` swatch.

---

## Workflow

### 1. Confirm inputs & read current state
Confirm the file key + which references were supplied. Read the **`Module Color Usage`** frame (§0). `get_metadata` on the page, then on `Web Dev Assets`, to resolve current node IDs by label. Dump current fills for the whole `Module Colors` subtree so you know the seed values (and can match swatch→demo by shared hex). Screenshot `Web Dev Assets` (`maxDimension` ~1500) to see the placeholder state. Re-read every run — IDs move between files and this catches manual edits.

### 2. Extract prominent brand colors from the references
Screenshot / read fills of each reference. **Auto-detect the 1–3 most prominent brand colors** — the ones dominating the header/site-ID, primary buttons, links, and section/accent bars. 1 is fine if that's all that's prominent; up to 3.
- **Ignore the top alert/announcement strip** (thin colored notice bar). Not a brand color — unless the site's genuine header/branding is that hue.
- A reliable read: walk every node in the reference frame and build an **area-weighted histogram** of SOLID fills, split into shape fills and text/segment fills. The brand hue is the top non-neutral entry in both lists.
- Logo gold/metallic is usually inside a raster image — it will not appear in the histogram. Don't invent it.
- When the site has two distinct hues, keep them in their real roles: the **structural** hue (bands, header rule, footer, page-title bar) drives Colors 1–11 + 13; the **interactive** hue (links, primary buttons) drives links, `View All` and the breadcrumb.

### 3. Derive the full palette from the spec
Pick **Color 6** (brand dark) and **Color 13** (brand bright) first, then derive the rest mechanically:

| Slot | Derivation |
|---|---|
| 1 & 4 | brand mixed ~5% into white |
| 2 & 5 | brand mixed ~14% into white |
| 3 | brand dark (same as 6 is fine — the colorless seed ships 3 == 6) |
| 6 | brand dark |
| 7 | `#f8f8f8` (keep) |
| 8 | `#ffffff` (keep) |
| 9 | brand mixed ~65% into white (light tint of 6) |
| 10 | brand mixed ~40% into white (mid tint of 6) |
| 11, 13 | brand bright |
| 12 | brand bright lightened until it is visibly lighter than 13 but still ≥ 4.5:1 on Color 2 |
| HR | brand mixed ~45% into white (darker shade of 4) |

Compute every mix numerically, then run the contrast table in §7 **before** writing.

### 4. Recolor the Module Colors swatches + their demo blocks
Set fills via `use_figma`. Clone the fills array, don't mutate:
```js
const n = await figma.getNodeByIdAsync(ID);
const fills = JSON.parse(JSON.stringify(n.fills));
fills[0].color = { r, g, b };          // 0–1, no alpha
n.fills = fills;
```
Do one logical group per `use_figma` call (it's atomic — a throw rolls the whole script back) and return the affected node names.

### 5. Sub Nav / Drop Down / feature column — all Color 6, all identical
Set every sub-nav variant base fill, the Drop Down panel, the feature-column demo, the **`6: MODULE FEATURE COLUMN` swatch**, *and* the **interior-page sidebar background** to the **same** Color 6 value. Verify afterwards that they all read back identical. **Skip the `Website sign in ADA Check` panel and every part of the `Create a Website Account` banner** — they share the seed hex but are hard exclusions.

**Scope the charcoal→brand sweep.** Thin table-cell divider rectangles and the `Tables Links` text stay neutral; everything else charcoal inside the sub nav / module chrome becomes Color 6.

### 6. Interior scaffold ( ` - Interior` frame )
The interior scaffold ships populated content that must track the palette:
- `Sub Nav` frame background **and** its `Main Style` instances → Color 6 (must equal the sub-nav component base).
- `Active Tab` rectangle (red placeholder) → brand bright; check the label fill against it.
- `Interior View All` instance → the interactive color (it carries a fill **override**, so the component edit alone won't reach it).
- Breadcrumb (`Home > Menu Item > Current Page`) and inline body links are **segment-level fills** — use `getStyledTextSegments(['fills'])` + `setRangeFills`, not node `fills`.
- **Check the hidden `Interior Content - Overlap` frame too.** It is a legacy raw-text copy of the same page (no instances) and carries its own `#cc0020` / `#7b0013` placeholders. A red sweep finds it; a visual check will not, because it is hidden.

### 7. ` - Template Specifications` frame — Color Palette + Interior Typography
A **separate sibling frame** named **` - Template Specifications`** (its own header text reads **"Color Palette"**) documents the brand for the client. A seed copy leaves it showing the previous customer's colors — it is easy to miss.

- **Color Palette** — a row of 5 swatch rounded-rectangles (`Rectangle 1..5`) each with a **hex TEXT label** below it. **Identify the brand slots by fill, not by position** — they are the non-neutral ones, and in the shipped seed they are **slot 1 (`#cc0020`) and slot 3 (`#58000e`)**, with slots 2/4/5 the neutrals (`#383838 / #222222 / #a7a7a7`). Note `Rectangle 2` is *not* the second swatch on screen — sort by `x`.
  - Brand slot 1 → the primary/bright you used for `13: Module Headline`. Brand slot 2 → the secondary hue, or the dark shade if the site collapsed to one hue. Read the applied hexes back from the Module Colors nodes rather than retyping them.
  - **Rewrite every swatch's hex label TEXT to match its fill** — including the neutrals, which ship as the literal placeholder `#000000`. Labels are TEXT nodes: load their fonts before setting `characters`, and rename the layer to match.
- **Interior Typography** samples are **instances** of the same `Headline` / `Headline Level 2..5` / `Normal Text` / `Links` components you edited in `Web Dev Assets` — they inherit automatically. Screenshot to confirm rather than editing them twice.
- **Never recolor the CivicPlus vendor logo** at the bottom of this frame (a group of red `Path NNN` vectors). It will show up in any red sweep — skip it by name.

### 8. Contrast — every text must pass AA (AAA preferred)
Compute WCAG ratios numerically; don't eyeball. Required pairs:

| Pair | Target |
|---|---|
| white / Color 8 on Color 6 | ≥ 4.5:1 (aim ≥ 7:1) |
| Color 7 (reversed heading) on Color 6 | ≥ 4.5:1 |
| Color 9 (reversed link) on Color 6 | ≥ 4.5:1 |
| white table-header text on Color 3 | ≥ 4.5:1 |
| Color 13 on Color 1 / Color 4 / white | ≥ 4.5:1 |
| Color 12 on Color 2 / Color 5 | ≥ 4.5:1 **and** lighter than 13 |
| body `#383838` on Colors 1/2/4/5 | ≥ 4.5:1 |
| label on Active Tab / View All | ≥ 4.5:1 |

**Color 10 and HR are decorative rules — AA does not apply.** Match the seed's own subtlety (~2–3:1); do not "fix" them up to 4.5:1 or the design reads wrong.

### 9. Verify
Re-screenshot `Web Dev Assets`, the ` - Interior` content, and ` - Template Specifications`. Then run a programmatic sweep of the whole page for leftover placeholder hexes (`#cc0020`, `#58000e`, `#7b0013`, `#e4002b`) covering node fills, strokes **and** text segment fills, excluding the `References` section. The only acceptable survivors are the **CivicPlus logo** and any hidden scratch frame (e.g. `Color Proposal`). Also read back and assert: sub-nav base == interior sidebar == `6: MODULE FEATURE COLUMN` == Drop Down, **and** that the `Website sign in ADA Check` panel and the `Create a Website Account` bar (master + both scaffold instances) still read their shipped `#383838`. Report what changed.

---

## Gotchas
- **Read `Module Color Usage` first.** It is the spec; this skill's table is only a summary of it. If they disagree, the in-file frame wins.
- **Load `/figma-use` before every `use_figma` call.** Fills are `{r,g,b}` 0–1, no alpha; clone the fills/strokes array, never mutate in place.
- **No variables to touch** — the premium template has none. All work is raw fills.
- **Resolve nodes by label/layer name and position, not hardcoded ID** — IDs differ per customer file.
- **Color 5 is a light tint, not the subnav background.** The dark subnav is Color 6. This is the single easiest slot to get backwards.
- **Colors 1/2/4/5 and HR are brand-tinted.** A colorless seed makes them look like neutrals you should leave — they are not.
- **Color 12 must be lighter than Color 13**, never equal.
- **Never recolor the `Website sign in ADA Check` panel or the `Create a Website Account` banner** (bar master `Rectangle 744`, the `Rectangle 745` instances in both scaffolds, and all its text). Both match the seed's Color 6 hex and sit inside / beside Color 6 groups, so sweeps grab them — skip by name, and leave them `#383838`.
- **Sub nav tiers come from black overlays** — set base fills only; don't hand-roll tier shades.
- **Instances can carry fill overrides** (`Interior View All` in the interior scaffold, nested `Level N` rows inside expanded variants). Editing the component does not reach them.
- **`use_figma` is atomic** — one logical group per call; a throw rolls back the whole script. Return affected node names.
- **Some text uses a font that cannot be loaded** (e.g. `Arial Bold` is absent from Figma's font set). `setRangeFills` then throws and **rolls the entire call back**. Wrap text recolors in try/catch and fall back to assigning `node.fills` (which needs no font load) for uniformly-styled text; keep font-dependent work in its own call so a failure can't undo shape fills.
- **Hidden frames still count.** `Interior Content - Overlap` is a legacy copy with its own red placeholders.
- Breadcrumb + inline body links are **segment fills** (`getStyledTextSegments` / `setRangeFills`), not node fills.
- Graphic buttons are **reference only** — don't copy their exact hexes onto nodes.
- The mockup node can be enormous — bump `maxDimension` or screenshot header/sidebar/button sub-nodes to read real colors.
- **Never recolor the CivicPlus vendor logo.**

## Follow-up: rename GB (Graphic Button) icons in the "Assets" frame
The **"Assets"** frame has a row of **GB icon** instances, left→right in the **same order** as the homepage **"Graphic Buttons"** GB-Circle buttons. Rename each to `GB Icon - <label>`. Homepage labels are often **"TBD"** placeholders — pull real labels from the **base mockup**, and match by **position, not glyph**. If the site has fewer buttons than template slots, trailing icons are spares — leave them. If `/d10-pr-gbs` has not run yet the `Assets` frame holds only hidden Banner/News placeholders and there is nothing to rename — say so and move on.
