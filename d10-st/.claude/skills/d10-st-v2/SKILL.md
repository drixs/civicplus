---
name: d10-st-v2
description: Recreate a current CivicPlus website inside a CivicStandard 11 template Figma file — the CURRENT version, superseding /d10-st. Same mechanics (variables, banner, nav, graphic buttons, footer, Interior mirror, exports) PLUS the design-customization latitude the design lead signed off on: gradients, outlines, shapes, opacity, pseudo accents after headers, sourced hover colors, icon style, banner crop/focal point, and module-presentation choice — so the build genuinely matches the original site instead of just filling in the template. Trigger with /d10-st-v2, or whenever the user gives a CivicStandard 11 template file key + a site to reproduce, or asks to revisit/customize an already-built standard site.
---

# D10 Transition — CivicStandard 11 Site Recreation (v2)

Reproduce a live CivicPlus site inside a **CivicStandard 11** template Figma file. Driven by (a) a variable palette the user pre-created and (b) a mockup/reference of the current site the user supplies. **One Figma file per site** — variables are file-scoped, so a fresh file keeps each site's palette isolated.

**v2 vs v1 (`/d10-st`):** v1 treated the template as near-untouchable — swap the content, set 9 variables, stop. That produced builds that were complete but generic. v2 keeps every mechanical rule from v1 and adds the **design latitude** below. Use v2 for all new builds, **and for a retro-pass over designs that are finished but not yet developed** — those are in scope for re-customization.

> **⛔ NEVER rename existing layers/nodes.** Do not change any layer name unless the user explicitly tells you to. Relabeling nav/GB *text content* is fine; renaming the *layer* is not. **Naming nodes YOU create is not renaming** — new pseudo accents, gradient rules, etc. get descriptive names from you. **Explicit exceptions (authorized standing asks):** (1) the Assets-frame standalone `GB Icon` containers ARE renamed to `GB Icon/<GB button label>` per step 11; (2) the Assets-frame Site ID (logo) frame IS renamed to `<Place> <State full name> Homepage` per step 5 (e.g. `Gray County Kansas Homepage`). Those are the only sanctioned renames of existing layers. **Export-file names (Site ID, `GB Icon/…` labels) carry NO special characters or symbols** — see the naming rules in steps 5 and 11.

Use the **official `figma` MCP** (`get_variable_defs`, `get_screenshot`, `get_metadata`, `use_figma`, `upload_assets`, `search_design_system`). Load the **`/figma-use`** skill before any `use_figma` call. The `figma-console` MCP variable tools need the Desktop Bridge plugin and fail in this env — do not rely on them.

---

## ⬛ Design latitude — READ THIS FIRST

This is the governing rule for the whole build. It comes from the design lead and it overrides any instinct (or any v1 wording) that the template is fixed.

**LOCKED — must be retained exactly:**
- **Placement** of every element (what sits where, in what order).
- **Dimensions** of every element (size, proportions, the grid).
- **Corner radii of buttons and accordions** — graphic buttons (GB component set + every instance), the **search bar/field** (`Search` component + header instances) and its search button, `View All`/tab buttons, and News/Calendar accordions keep the template's `cornerRadius`. Do not change it on the component, a variant, or an instance, even when the original site uses square or pill corners.

**FREE — you can and SHOULD change these to match the original site:**
- **Colors** — per-element, not only via the 9 variables.
- **Gradients** — fills and strokes.
- **Shapes** — shape of accents you add (pseudo accents, rules). ⛔ **NOT the corner radii of buttons or accordions** — those stay at the template's values (see LOCKED below).
- **Outlines** — strokes: color, weight, alignment, partial (e.g. top-only) borders.
- **Opacities** — including making a container transparent.
- **Pseudo accents** — you may add a small decorative element **after any header**.

**THE GATE — the one hard constraint on all of the above:** every result must still pass **accessibility checks (WCAG AA)**. See step 15.

**The point of this latitude:** these modifications exist to "provide some care and customization to better reflect the original site" and to **ease the transition for the customer**. A build that is 100% complete and 0% customized is a failed build. If you finish a site and have not used *any* of the free list, you have almost certainly under-designed it — go back.

**Restraint rule:** high-chroma / high-attention accent colors (bright green, bright yellow, hot orange) **should be used sparingly** — as outlines, rules, small accents, gradient stops. Do **not** use them for large fills or big backgrounds. Large areas take the restrained, dominant brand color.

---

## Inputs the user provides per site
- **File key** of the site's CivicStandard 11 template (new file per site).
- **Reference to the original site** — a mockup node (a real Figma node — read its actual fills, don't eyeball), the live URL, and/or screenshots.
- Optionally a color-guideline reference. Canonical example: **Module Color Usage** guide, Logan `160-1926` — **verification reference only**.
- Links for the References comment (step 14) — the current-site URL and social links. Never scrape these.

## Reference file — OH - City of Logan (`gZux3LxwMEX4FIG3xIG5eH`)
| Thing | Node |
|---|---|
| Finished example (completed template) | `158-864` |
| Base mockup (current site) | `15010-305` |
| Module Color Usage guide | `160-1926` |

Logan verified values: `Main 1` `#391260`, `Main 2` `#5d4872`, `Main 3` `#3b4145`, `Secondary 2` `#4b279a`; `Module Colors/Color 6` = `#391260` (= `Main 1`).

---

# Workflow

### 0. Setup
Confirm the file key + reference. Duplicate nothing unless asked — the user hands off a ready template file. Read `get_metadata` on the template root to locate the named frames (names below match Logan/CivicStandard 11).

---

### 1. Read the original — colors **AND treatments**

v1 read the mockup for hexes only. That is not enough: most of the latitude in this skill needs to be *sourced from the original site*, not invented. Before touching the template, build a short **treatment inventory** and keep it in front of you for the rest of the build.

Capture from the original site (mockup fills where it's a real node; screenshots / live site otherwise):

| What to capture | Used by |
|---|---|
| Brand hexes + which is dominant vs accent | step 2 |
| Any **gradients** — colors, stop order, direction | step 3, 7, 8 |
| **Outline / border** treatments — what has a stroke, what color, how heavy | step 3, 6, 7 |
| **Nav hover** behavior — underline? color? background change? | step 6 |
| **Search field** treatment — outline color, weight, fill (NOT corner radius — locked) | step 6 |
| **Button** treatment — fill vs outline vs gradient, icon color, text color (NOT corner radius — locked) | step 7 |
| **Button hover** color change | step 7 |
| **Icon style** — linear/outline vs bold vs solid-filled | step 7 |
| **News / calendar** behavior — static list, buttons, or **expand/collapse** | step 8 |
| Logo colors (for the CP footer banner) | step 9 |
| Which elements are **transparent / overlapping** | step 3, 8 |
| What is **absent** from the original (e.g. no staff login) | step 6, 9 |

**Ignore alert/notification banners.** Many sites have a thin colored strip (usually red) at the very top for warnings/announcements (e.g. Tonasket "PARK SURVEY", `qZlu1mh1A9Qh1Mr7ahb7Ay` node `17001-626`). That is warning UI, **NOT** a brand color — do not sample it and do not reproduce it.

#### 1a. ⛔ Colors come STRICTLY from the reference — read them, never invent or "improve" them

Every color you apply must be a hex you **read out of the reference node**. You are reproducing a site, not art-directing one. Three failure modes, all seen in real builds:

1. **Eyeballing a screenshot instead of reading the node.** A render tells you roughly what a thing looks like; only the node tells you what it *is*. On FL - City of Polk the GB disc looked like flat cream in a zoom — the node was a **`GRADIENT_LINEAR #ffffff → #e2d0ac`**. Shipping flat cream was wrong. **Read `fills` and `strokes` on the actual node, and enumerate EVERY paint in the array**, not `fills[0]` — the one you need is often a second layer, a gradient, or on a child frame.
2. **"Improving" a color that was already right.** On the same build the reference's link blue was `#3366cc`; it was changed to `#00588f` for looking like a generic default. It wasn't generic — it was the reference. **If the reference states a color, that color ships.** The only sanctioned reason to depart is an AA failure (step 15), and then you move the **minimum** distance to compliance and say so.
3. **Only reading the homepage reference.** Accordions, sub-navs, module headers, tables, buttons and in-content links usually appear **only on the interior reference frame**. The References section normally holds *two or more* frames (e.g. `Home Page | …` and `Interior Page - … | …`). **Open and sample every one of them before setting any color.** On FL - City of Polk the interior reference was never read, so the sub-nav shipped all-navy when the reference had a **green `#3c873f` header over navy `#004d80` items**.

**Build a color ledger in step 1 and drive steps 2, 3, 6, 7, 8, 9 off it** — element → reference hex → where it was read from:

| Element | Reference hex | Read from |
|---|---|---|
| Sub-nav header / sub-nav items | … | interior ref, sidebar frame fills |
| Graphic button face / ring / label / icon / hover | … | homepage ref, GB container + its child disc |
| Accordion / module header + feature | … | interior ref module blocks |
| In-content link | … | interior ref TEXT fills |
| Footer / CP bar | … | homepage ref footer |

Anything genuinely absent from the reference is the only place your judgement applies — say so explicitly rather than quietly inventing.

**Structural mismatch is not licence to re-colour freely.** When the reference splits an element the template ships as one block (Polk's green sub-nav header + navy item rows vs the template's single sidebar panel), placement/dimensions stay LOCKED — so take the reference colour of the part the skill names (`Rectangle 45` is the *sub-nav header*) and report the compromise. Do not substitute a colour that appears nowhere in the reference.

---

### 2. Colors — the 9 variables (the base layer)

`Illustrative Colors/` → `Main 1`, `Main 2`, `Main 3`, `Main 4`, `Main 5`, `Secondary 1`, `Secondary 2`, `Tertiary 1`, `Hyperlink`.

These set the **base palette** that everything inherits. Step 3 then overrides specific elements on top. Do this first — overrides on an unset palette are wasted work.

- Map brand palette → the 9 variables. **Enforce AA WCAG contrast** for every text-on-background pairing implied by the guide (esp. Color 3 must be dark enough for white text; Color 6 dark module bg with near-white text on it).
- Set variable values via `use_figma` (`variable.setValueForMode`). Confirm the collection's mode id first.
- Apply the **restraint rule**: the dominant/restrained brand color goes to the large-area variables (Main 1, Main 2). A loud accent belongs in step 3 overrides, not in a variable that paints whole modules.
- **⚠️ Module Colors are NOT reliably aliased — verify and RE-ALIAS every run.** In many per-site template files (VT-Georgia, and even the master Standard11 template `b5oGVWhxwnZ3EtHY74CTBe`) the Module Colors ship as **literal values that merely match the Illustrative hexes** — so editing the 9 Illustrative vars does **NOT** propagate, and accordions / module-feature / table headers keep the previous palette. **After setting the 9 Illustrative vars, read each Module Color's `valuesByMode` — if it is a literal (not a `VARIABLE_ALIAS`), rebind it as an alias** (`modVar.setValueForMode(mode, figma.variables.createVariableAlias(illVar))`) per the map below. Then screenshot an accordion + module-feature block to confirm the colors flowed through.

  **Module → Illustrative alias map:**

  | Module Color | ← Illustrative |
  |---|---|
  | Color 1: Table Background | Neutral 4 |
  | Color 2: Table Background | Main 4 |
  | Color 3: Table Header | Main 3 |
  | Color 4: Module Background | Neutral 4 |
  | Color 5: Module Sub Nav | Main 4 |
  | Color 6: Module Feature Color | Main 1 |
  | Color 7: Headline Text | Neutral 5 |
  | Color 8: Reversed Text | Neutral 2 |
  | Color 9: Reversed Link | Neutral 3 |
  | Color 10: Modular Rule | Main 2 |
  | Color 11: Headline Underline | Neutral 5 |
  | Color 12: Subtext | Secondary 1 |
  | Color 13: Module Headline | Main 1 |
  | HR: Horizontal Rule | Neutral 1 |
  | Table Header Text Color | Neutral 4 |

  Var ids drift per file — resolve Illustrative + Module var ids by name from the collection first, don't hardcode. (VT-Georgia Illustrative ids: Main 1 `2191:769`, Main 2 `2191:770`, Main 3 `2191:771`, Main 4 `2191:772`, Secondary 1 `2191:773`, Neutral 1 `2191:774`, Neutral 2 `2191:775`, Neutral 3 `2191:776`, Neutral 4 `2191:777`, Neutral 5 `2191:778`.)

#### Module Color Usage rules (guide `160-1926`) — informs shade choices
- **Color 1** = Color 4; same color range as 2 & 5 but a darker shade (or vice-versa).
- **Color 2** = Color 5; same range as 1 & 4 but lighter (or vice-versa).
- **Color 3** = color range of 1 & 2; must be dark so white text is compliant.
- **Color 4** = Color 1.  **Color 5** = Color 2.
- **Color 6** = module layout background; must be dark and darker than Color 4.
- **Color 7** = reversed-out heading; sits on Color 6.
- **Color 8** = reversed-out text on Color 6; VERY light, near white.
- **Color 9** = reversed-out links on Color 6; a lighter version of Color 6 works.
- **Color 10** = reversed-out HR on Color 6; subtle, same range as 6.
- **Color 11** = HR rule under content header.
- **Color 12** = secondary/subtext for modules (e.g. news dates); lighter value of headline/sub1.
- **Color 13** = module headline (same as headline, not Page Title).
- **HR** = module rule on Color 4; a darker shade of 4.
- **Table Header** = text color contrasting Color 3; usually black or white.

**⚠️ The Module Color Usage guide (`160-1926`, or the file's own `Module Color Usage` frame) is a hard rule, not just a shade hint — always follow it on every site.** Before hand-off, resolve every Module Color to its final hex and check each rule above against the guide.
- **Color 2 and Color 5 MUST be the exact same shade** (same hex, same alias — both → `Main 4`; likewise Color 1 = Color 4). Julia's review comment on the Bechtelsville Web Dev Assets Module Colors swatch: *"should be same as 2?"* — Color 5 had drifted from Color 2. Never override one without the other.
- Check this in **three places**: the Module Colors variable collection, the `Module Colors` swatch group in the Web Dev Assets frame, and the `Module Color Usage` frame. If any Color 5 swatch/fill is a literal or a different shade, re-alias/repaint it to match Color 2.

---

### 3. Per-element design overrides — gradients, outlines, opacity, pseudo accents

**This step is new in v2 and it is where the customization actually happens.** Steps 6–9 call back into the recipes here.

#### 3a. Why overrides are necessary (and the trade-off)
**Figma variables hold flat colors only — a variable cannot hold a gradient.** So every gradient the original site uses *must* be a raw paint override on a specific node. Same for a stroke color that isn't in the palette.

**The trade-off, which you must accept knowingly:** an overridden node **stops tracking the palette**. If the user later changes a variable, overridden nodes will not follow. That is fine and expected — but it means:
- Finish step 2 **before** doing overrides, so you're overriding on top of a settled palette.
- Only override what the design actually calls for. Everything else stays on variables.
- Keep a running list of every node you override, and hand it to the user at the end so they know what's manual.

#### 3b. Gradient fills
```js
node.fills = [{
  type: 'GRADIENT_LINEAR',
  gradientTransform: [[1, 0, 0], [0, 1, 0]],   // see note on direction
  gradientStops: [
    { position: 0,   color: { r: 1,    g: 0.85, b: 0.2,  a: 1 } },  // yellow
    { position: 0.5, color: { r: 0.4,  g: 0.73, b: 0.3,  a: 1 } },  // green
    { position: 1,   color: { r: 0.1,  g: 0.3,  b: 0.6,  a: 1 } }   // blue
  ]
}];
```
- **Direction lives in `gradientTransform`, and it is easy to get backwards.** Set it, then **screenshot and look**. If the ramp runs the wrong way, reverse the `gradientStops` positions (cheapest fix) or adjust the matrix. Do not ship a gradient you have not visually confirmed.
- Match the original's **stop order**. A yellow→green→blue ramp is not the same design as blue→green→yellow.
- `GRADIENT_RADIAL` / `GRADIENT_ANGULAR` use the same shape when the original calls for them.

#### 3c. Gradient and solid strokes (outlines)
Strokes accept the same paint objects as fills, so a gradient outline is just a gradient paint in `strokes`:
```js
node.strokes = [{ type: 'SOLID', color: { r: 1, g: 0.84, b: 0 } }];  // or a GRADIENT_* paint
node.strokeWeight = 2;
node.strokeAlign = 'INSIDE';   // 'INSIDE' | 'OUTSIDE' | 'CENTER'
```
**Partial / one-sided borders** (e.g. "a gradient outline on the **top** of the box"): two options, in order of preference —
1. **A thin child RECTANGLE with the gradient fill**, pinned to the top edge at full width (e.g. 4–6px tall), named by you (`Top Gradient Rule` or similar). Most reliable, works everywhere, easy to screenshot-verify.
2. Individual stroke weights on a frame/rect (`strokeTopWeight` set, the other three `0`). Fewer nodes, but support is conditional — if it doesn't render, fall back to option 1.

> **⚠️ CHECK `layoutMode` BEFORE APPENDING ANY DECORATIVE NODE TO A TEMPLATE CONTAINER.** The CS11 `Graphic Buttons` frame (and its Interior twin) is a **HORIZONTAL auto-layout** frame, even though its button children report explicit x/y. A plain `appendChild` puts your rule **into the layout flow**: the container silently grows (104px → 125px on FL - City of Polk) and the rule lands at the bottom — **violating the LOCKED placement/dimensions rule**. `rect.x = 0; rect.y = 0` is simply ignored for an in-flow auto-layout child.
>
> ```js
> container.appendChild(rect);
> rect.layoutPositioning = 'ABSOLUTE';                       // take it OUT of the flow
> rect.constraints = { horizontal: 'STRETCH', vertical: 'MIN' };
> rect.x = 0; rect.y = 0; rect.resize(container.width, 5);   // only now do x/y/resize apply
> ```
>
> **Then re-read the container height and the first button's y to confirm nothing shifted.** Applies to every decorative node you add anywhere in the template, not just this rule.

#### 3d. Opacity and transparency
```js
node.opacity = 0.9;      // whole-node opacity
node.fills = [];         // fully transparent fill, keeps the node and its children
```
Prefer `fills = []` over `opacity = 0` when you want a **transparent container** that still shows its contents — that's the "make this box transparent and overlap it with the header photo" treatment. Dropping the fill does not change placement or dimensions, so it stays inside the locked rules. **Overlapping** a container onto the banner *does* move it — treat overlap as an explicitly-sanctioned alternative, confirm with the user before using it, and check whether the template ships a purpose-built overlap variant before repositioning anything by hand.

#### 3e. Pseudo accents after headers
The latitude explicitly allows **"a pseudo after any header."** This is the small decorative mark that sits after a heading — the Figma equivalent of a CSS `::after`.

Recipe:
1. Find the header TEXT node you're accenting.
2. Create a small shape sized to the design — a short bar is the default: `figma.createRectangle()`, roughly **48×4** with `cornerRadius = 2`. Match the original's shape if it uses something else.
3. Give it the fill from step 3b (gradients are the common case here — e.g. the site's yellow-green-blue ramp).
4. **Insert it as the next sibling after the header** so it reads as part of the heading block. In an auto-layout parent, `parent.insertChild(headerIndex + 1, rect)` places it in flow; outside auto-layout, position it manually relative to the header's baseline.
5. **Name it yourself** — descriptive, e.g. `Header Accent — Gradient`. (Creating-and-naming is not the forbidden rename.)
6. Keep it **small**. This is an accent, not a band — it is exactly the kind of place a loud accent color belongs under the restraint rule.
7. Screenshot. Confirm it doesn't collide with neighbors or push the heading off its grid position.

#### 3f. Overrides inside instances
Most targets (nav items, GB buttons, footer) are component instances. **You do not need to detach** — fills, strokes and opacity are all overridable on an instance and its children (corner radius is overridable too, but button/accordion radii are LOCKED — don't). **Do not detach an instance to style it**; detaching is lossy and breaks future template updates. If something genuinely cannot be overridden, stop and ask rather than detaching.

#### 3g. ⛔ Stateful colors go in the COMPONENT, never on instances

**The canvas lies about hover.** Instance overrides paint what you see on the canvas, but the **prototype swaps to the other variant**, which still carries the component's own colors. So a nav underline or GB hover that looks right on every frame can still show the template's stock red/gold/green the moment someone runs the prototype. This was the FL - City of Polk failure: every instance read `#004d80`, and the prototype still hovered gold, because `Nav Item Graphic Underline` (`1:388`) shipped `Hover-line=False` = `#cc0020` red and `Hover-line=True` = `#dcaf27` gold.

**Rule: any color that differs between states (hover underline, GB default vs hover, button hover) is set on the COMPONENT SET's variants. Instances then adhere.**

1. Resolve the owning set from an instance: `inst.mainComponent.parent` when that parent is a `COMPONENT_SET`, else `inst.mainComponent`.
2. Write the color to **every variant** — `Hover=False` *and* `Hover=True`, both `Hover-line` states. Missing one is the whole bug.
3. **Also fix the parent component's own nested defaults.** A header component contains its own `Main Nav` slot with its own nav-item instances, and those carry *their own* overrides. On Polk, `Header: Two Tier…` (`37:1222`) had its first nested nav item bound to `Hyperlink` `#3366cc` while its four siblings were on `Main 2`. Scan every component that hosts the element, not just the element's own set:
   ```js
   const hosts = compPage.findAllWithCriteria({ types: ['COMPONENT','COMPONENT_SET'] })
     .filter(c => /Nav Item/i.test(c.name) || c.findAll(n => n.name === 'Main Nav').length);
   ```
4. Screenshot the **component set itself** — both variants side by side — as the proof. A page screenshot cannot show a hover state.

**Known Polk/CS11 component ids:** nav underline set `1:388` (variants `1:389` / `1:392`, LINEs `1:391` / `1:394`); GB set `1:286` (variants `1:287` / `1:293`, with `Background slider`, `Line`, `Icon`→`GB Icon`, `Button-Text`). In the GB set the **`Background slider` is the state surface** — 80px wide (icon block) on `Hover=False`, 1000px (full card) on `Hover=True` — so the hover fill goes there, not only on the root.

#### 3h. ⚠️ `resetOverrides()` — the only way to make an instance truly adhere, and it bites

After fixing a component you often want instances to *inherit* rather than keep matching overrides. `instance.resetOverrides()` is the only tool, it is all-or-nothing, and on CS11 templates it caused **four** separate regressions in one session. Use it, but wrap it in this procedure:

- **It collapses `width`/`height`.** Capture `w`/`h` first and `resize()` straight after; nav items fell 277→109px and the whole nav re-flowed.
- **It can DETACH the parent instance.** Resetting slot children (nav items inside a header) turned the homepage `Header: …` INSTANCE into a plain FRAME with a new id. **After every reset pass, assert the ancestor is still `type === 'INSTANCE'`.** Repair by cloning the intact twin (the Interior header) over the detached one rather than rebuilding by hand.
- **It un-hides template content.** Hidden decorative nodes came back: `News Accordion` / `Calendar Accordion` reappeared inside the `Banner` frame and duplicates spawned in `Assets`. Re-assert visibility and re-scan for duplicates afterwards.
- **It resets text wrapping.** A long GB label (`Employment Opportunities`) reverted to `WIDTH_AND_HEIGHT` and overflowed its 272px card. Fix with `textAutoResize='HEIGHT'` + `layoutSizingHorizontal='FILL'` — **not** a manual `resize()`, which the auto-layout parent ignores. The GB card is `counterAxisSizingMode:'AUTO'`, so an over-tall label silently grows the card past 80px and breaks the LOCKED dimensions.
- **It does NOT lose component properties** — `Button-Text`, `Swap-Icon`, variant selection all survive. But a **swapped icon's own vector colors are not component properties**, so re-apply those after the reset.
- Prefer one instance per `use_figma` call, re-querying fresh, and diff the frame's child list before/after.

---

### 4. Banner — image, and **crop/focal point**

Export the banner/hero from the original. Apply to the **inner photo RECTANGLE** inside `Header Artwork Home Page` and `Header Artwork Interior` — each artwork frame contains one child RECTANGLE node (e.g. named after the stock photo); **that child is the target, NOT the frame's own `.fills`**. IMAGE fill, `scaleMode:'FILL'`, preserve aspect ratio — **no stretch**. `upload_assets` (no nodeId) → capture `imageHash` → inspect the frame's `.children[0]` (the photo rect) → set `photoRect.fills=[{type:'IMAGE',scaleMode:'FILL',imageHash}]`, then delete any temp frame `upload_assets` dropped. Do NOT set fills on the parent `Header Artwork` frame itself.

**NEW — crop composition is part of the job, not an afterthought.** `scaleMode:'FILL'` crops to the frame, and the default crop is centered, which routinely cuts off the subject. **Identify the photo's subject matter and make sure it survives the crop** — the building's front door, a flagpole, a seal, signage, any text in the image. These are what make the customer recognize their own site.

- With `scaleMode:'FILL'`, adjust the visible region via the fill's **`imageTransform`** matrix (pan/zoom within the frame), or crop the source file before upload (`magick in.jpg -crop WxH+X+Y out.png`) when the needed framing is far from center.
- **Verify by screenshot of the actual frame**, both homepage and interior — the two artwork frames have different aspect ratios, so a crop that works on one can decapitate the other. Check both.
- **Check it in the prototype view too** (step 16), not just the canvas — that's where the customer sees it.
- If the subject genuinely cannot fit the frame's aspect ratio, say so and ask for a different source image rather than shipping a cropped-off doorway.

---

### 5. Logo
Export the site-ID logo from the original → apply to the **Site ID** image in the navbar **and** the **Site ID frame on the Assets frame** (both places).
- **Rename the Assets-frame Site ID (logo) frame** to `<Place> <State full name> Homepage` (sanctioned rename). Do this for the Assets copy only, not the navbar Site ID. This name becomes the exported logo's file name, so it follows Julia Laine Segundo's review rules (Laine's comments on AL - Magnolia Springs, KS - Gray County, PA - Thornbury Township, 2026-10-16):
  - **State spelled out in full** (`Alabama`, `New Mexico`), never initials. **No** `ST - ` prefix — this is NOT the Figma file name.
  - **Spaces only — no hyphens, commas, ampersands, slashes, periods or any other symbol.**
  - **`<Place>` = the locality as the site/logo names it, minus the municipal-type wrapper** (`City of`, `Town of`, `Village of`, `Borough of`, `Township`). Keep `County` when the site *is* a county.
  - **If the site ID shows a county qualifier, include the county name** (without the word "County") between the place and the state.
  - Examples (Laine-approved): `Magnolia Springs Alabama Homepage` · `Gray County Kansas Homepage` · `Thornbury Delaware Pennsylvania Homepage` (logo reads "Thornbury Township / Delaware County, Pennsylvania"). Also applied: `Capitan New Mexico Homepage`, `Belmont Wisconsin Homepage`, `Colquitt Georgia Homepage`, `Costilla County Colorado Homepage`.
  - ⚠️ The header's Site ID is an instance of this component and shows the same name in the layers panel — expected, don't rename it separately.
- **Vectorized logos: copy/rasterize to PNG** — do not keep as vector. `magick -background none -density 400 logo.svg -resize 640x out.png`, upload, apply as IMAGE fill (`scaleMode:'FIT'`).
- **Sample the logo's colors while you're here** — the footer CP banner (step 9) and often the accent palette are sourced from it.

---

### 6. Navbar + utility row + **search field**

Relabel nav items to match the original's labels (change text content only — never the layer name).
- **Fewer** items than the original → **hide** the extra template items (`visible=false`). Do NOT delete them.
- **More** → duplicate the last item, add, relabel; repeat.
- Edit one nav item per `use_figma` call if items are slot/instance-based (mutations reindex siblings).
- **Utility row (Home / Staff Login / Contact Us / Social Icons + Search, in the `Search/Social` frame beside the search bar): set each item's visibility to match the original — do NOT assume the template default is right.** The Homepage template often ships with Home + Contact Us HIDDEN while the original shows them — so verify actual `.visible` on every item and toggle to match. **This is also how you remove things the original doesn't have** — e.g. **if the original has no staff login, hide `Staff Login`.** Apply the SAME visibility set to the Interior header's utility row (step 10).

#### 6a. Nav hover underline — **source the color from the original** (changed in v2)
v1 hard-coded every underline to `Main 1` and asserted it. **That was wrong as a universal rule.** The underline is a hover-state treatment and it should **match the hover color the original site uses** (e.g. a dark blue underline, if that's what the site does).

- Read the original's nav hover treatment in step 1. Use **that** color.
- **Write it to the nav-item COMPONENT SET's variants (see 3g), not to the page instances.** The prototype renders the variant, so instance-only edits leave the stock hover colour live in the prototype even when every canvas frame looks correct.
- Bind it to whichever palette variable holds that color when one does — a bound variable is better than a raw override because it keeps tracking the palette. Only use a raw stroke override (step 3c) when the hover color isn't in the 9.
- **`Main 1` is the FALLBACK**, used when the original gives no hover signal at all — not the enforced value.
- **⛔ EVERY nav item gets the SAME hover treatment — no exceptions, and the first item is the one that breaks.** Whatever hover form the original uses (underline, background change, both), it applies identically to all visible items on **both** homepage and interior Main Nav. The known template bug is still real: item 1 (Hover=True) frequently ships bound to `Secondary 2`, item 2 (Hover=True in 4+ item navs) → `Secondary 2`, Hover=False items → `Main 3`. All three are wrong and all must be rewritten to your chosen color.
  - Worked example of the failure: **FL - Town of Century** (`9ukX5CojG6eLZEuA9Ngpm4`, node `5032-615`) — "Community" (item 1) shows a **blue** underline while Departments / Resources / Utilities / Contact Us / Home Page all show **red**. Item 1 must be red like the rest.
- **Verify by BINDING, not by colour.** A rendered colour that merely *looks* right is not proof — the first item frequently ends up with the correct hex as a **raw override** while its siblings are bound to the variable, so it silently stops tracking the palette and drifts on the next change. (Seen on FL - City of Polk: item 1's LINE read `#004d80` like its siblings but reported no bound variable.) The pass condition is that **every** visible item's LINE reports the **same variable id**, not just the same hex.
- **Dark bg exception:** on a dark header, use white. CS11 standard header is light (`#f5f5f5`), so this rarely applies.
- Use a **deep** `findAll` for the LINE (`item.children.find` can miss the nested LINE on the Hover=True item-1 variant):
  ```js
  const hoverVar = await figma.variables.getVariableByIdAsync('<the var you chose>');
  const mainNav = frame.findAll(n => n.name === 'Main Nav')[0];
  for (const item of mainNav.children) {
    for (const line of item.findAll(c => c.type === 'LINE')) { // deep, not children.find
      if (!line.strokes[0]) continue;
      line.strokes = [figma.variables.setBoundVariableForPaint(line.strokes[0], 'color', hoverVar)];
    }
  }
  ```
  Post-run check (both frames): re-read every visible item's LINE **after** writing and confirm both the stroke hex **and the bound variable id** are identical across all items. Fail the check if any item reports `UNBOUND` / a different var — the first item is the one that silently differs:
  ```js
  const rows = [];
  for (const item of mainNav.children) {
    for (const line of item.findAll(c => c.type === 'LINE')) {
      rows.push({ label: (item.findAll(c=>c.type==='TEXT')[0]||{}).characters,
        hex: line.strokes[0] ? line.strokes[0].color : null,
        bound: line.boundVariables?.strokes?.[0]?.id ?? 'UNBOUND' });
    }
  }
  const ok = new Set(rows.map(r => r.bound)).size === 1 && !rows.some(r => r.bound === 'UNBOUND');
  ```

#### 6b. Search field styling (new in v2)
v1 only ever toggled the search box's visibility. The search field is a **legitimate customization target** — give it the treatment the original uses.
- Typical ask: **an outlined search field in an accent color** (e.g. outline the search in yellow). Apply via step 3c — `strokes` + `strokeWeight` on the search container, matching the original's weight.
- ⛔ **Do NOT touch `cornerRadius`** on the `Search` component, the header search instances, or the `Search Button` variants — the search bar keeps the template's radius (e.g. pill `28` / button `22`) even when the original uses square or 8px corners. Outline color + weight only.
- An accent outline here is exactly the sparing use the restraint rule wants. **Outline, not fill** — do not flood the search box with a loud accent.
- Contrast still applies: the placeholder/search text must pass AA against whatever fill sits behind it, and the outline must be discernible against the header background.
- Mirror it onto the **Interior** header (step 10).

---

### 7. Graphic Buttons (GB) — labels, icons, **and styling**

v1 stopped at label + icon + "make default and hover distinct." v2 styles the buttons to match the original.

#### 7a. Labels
Relabel each GB to the original's quick-link labels. If the GB count is **odd**, add one more GB labeled **"TBD"** to keep the total even.

#### 7b. Icons — semantics **and style**

**Semantic match (icon map):** GB label → icon keyword. Resolve the glyph in the **premium icon set** (`ipQcbyXC0zx3SMB4YTqqqT`, node `4005-13576`) in the weight family the original uses; the local Icons page `2161:684` is outline-only and is a fallback, not the source.

| GB Label(s) | Icon keyword | Notes |
|---|---|---|
| Agendas & Minutes, Agendas / Minutes | judge | `Essential/judge` |
| Forms, Documents, Forms & Applications | document-copy | `Content/document-copy` |
| Online Payments, Pay Bills, Pay My Utility Bill, Pay Online | card | `Money/card` |
| Calendar, Town Calendar | calendar | `Time/calendar` |
| Emergency Alerts, Alerts, Reports | danger | `Essential/danger` |
| Police | alarm → shield (fallback) | `Security/alarm` |
| News, Latest News | notification → document (fallback) | `Notifications/notification` |
| Jobs, Job Openings, Employment Opportunities | briefcase | `School/Learning/briefcase` |
| Municipal Court | court | `Building/courthouse` |
| Business Directory, Civic Center | monitor | `Computers/monitor` |
| Pay a Traffic Ticket | ticket | `Money/ticket` |
| City Code, Municipal Code | book-saved | `Archive/book-saved` |
| TBD | send-2 | `Essential/send-2` |

For labels **not in this table**, use best judgment (closest semantic match). If two icons are listed, prefer the first; use the second if the first is taken.

**⛔ SOURCE ICONS FROM THE PREMIUM DESIGN SYSTEM, AND MATCH THE REFERENCE'S WEIGHT.**

> ⚠️ Supersedes earlier guidance. The per-site **local Icons page (`2161:684`) is outline-only**, and so is the published `Design System-CP` library — every glyph there is a stroke-converted `Vector (Stroke)`. Do **not** conclude a filled weight "doesn't exist"; it does, in a different file.

**The icon source of truth:**
`002 - Premium | Design System Website Template` — file **`ipQcbyXC0zx3SMB4YTqqqT`**, Icons page node **`4005-13576`**.

It carries ~6,100 components organised into **weight-family SECTIONS**: `Bold` (solid/filled), `Outline`, `Linear`, `Regular`, `Bulk`, `Broken`, `TwoTone`. Each glyph exists once per family under the same name (e.g. `Time/calendar` appears ~6 times), so **the name alone does not identify the weight — the top-level section does.** Resolve family by walking section nesting, not by the component name.

- **Pick the family that matches the original site.** Polk's reference uses solid/filled icons → the **`Bold`** family. A thin linear glyph on a big card reads weak and unfinished.
- **Default to `Bold`** when the original is ambiguous. Keep one weight across all GBs — never mix.
- Duplicate names *within* one family are detail variants (two `Time/calendar` differing in vector count), not weights — screenshot before choosing.

**Copying the icon into the working file (the premium file is NOT a published library):**
`importComponentByKeyAsync` **fails** here — `Component with key "…" not found`. Copy the geometry instead:

1. In the premium file, export each chosen component as SVG:
   ```js
   const bytes = await node.exportAsync({ format: 'SVG' });
   let svg = ''; for (let i = 0; i < bytes.length; i++) svg += String.fromCharCode(bytes[i]);
   ```
2. In the **working file's Components page**, rebuild it as a real component:
   ```js
   const node = figma.createNodeFromSvg(svg);
   const comp = figma.createComponentFromNode(node);
   comp.name = 'Bold/' + originalName;      // keep provenance in the name
   comp.resize(48, 48);
   ```
   Put them in a frame you create (e.g. `Premium Bold Icons (imported)`) in clear space — naming nodes you create is allowed.
3. Author the component's vectors in the **default-state icon colour** (`v.fills = navy`) so instances need no colour override.
4. Swap into each GB with `setProperties` on the `Swap-Icon` property (preferred) or `iconInstance.swapComponent(comp)`.
5. Apply to **all three GB sets** — homepage, interior, Assets rows — then re-clone the standalone `GB Icon/<label>` assets (step 11), which go stale the moment a glyph changes.
6. Budget ~2 SVGs per `use_figma` call; the code field caps at 50 000 chars and icon paths are long.

#### 7b-i. ⛔ Per-state icon colour needs a SECOND instance-swap property

A GB icon that must be **navy on the default card and white on the dark hover card cannot be done with one swap slot.** Two Figma behaviours make this a hard constraint — both verified, don't re-litigate them:

- **A per-instance icon colour override survives the variant switch.** Set the icon navy on the instance and the prototype's hover shows a navy icon on the dark blue card.
- **Variant child-overrides do NOT propagate across an instance swap.** Colouring the `GB Icon` children inside `Hover=True` has no effect once an instance swaps the glyph — the swapped icon reverts to *its own* authored fill. (Masking the icon with a white rect also fails: `isMask` on an instance clips to its bounding box, producing a white square.)

**The working solution — give the hover state its own icon slot.** The two variants already contain *different* `GB Icon` nodes (`1:291` in `Hover=False`, `1:297` in `Hover=True`); they merely share one property reference. Split them:

```js
const set = await figma.getNodeByIdAsync('1:286');
const key = set.addComponentProperty('Swap-Icon-Hover', 'INSTANCE_SWAP', '<default comp id>');
const iconTrue = await figma.getNodeByIdAsync('1:297');          // Hover=True's icon node
iconTrue.componentPropertyReferences = { mainComponent: key };    // now independent of Swap-Icon
```

Then author **two components per glyph** — `Bold/<name>` in the default colour and `Bold/<name> (White)` for hover (`src.clone()` + recolour is enough) — and set both slots on every instance:

```js
inst.setProperties({ 'Swap-Icon#8343:3': navyId, 'Swap-Icon-Hover#4089:0': whiteId });
```

Finally `innerIcon.resetOverrides()` on the swapped icon instance to drop any stale per-instance colour, so colour comes from the components. **Verify by toggling the real instance**: `setProperties({ Hover: 'True' })`, read the icon fill, then set it back — the canvas alone cannot show this.

This adds a property to the GB component set, so it changes that component's API for the file. That is acceptable per-site (one file per site) — note it at hand-off.

#### 7c. GB styling (new in v2) — the button is fully stylable
Style each button to the original's treatment, using the recipes in step 3. **Every value below comes from the GB color ledger you built in step 1a — read off the reference GB node, not guessed from a render.** The reference GB is usually a *nested* structure: an outer container carrying the ring stroke plus an inner child carrying the face fill, and that face fill is frequently a **gradient**. Read both, and enumerate the full `fills` array on each. All four of these are independent levers:

| Lever | How | Note |
|---|---|---|
| **Outline** | `strokes` + `strokeWeight` on the button root (3c) | e.g. a brown/gold outline. Solid or gradient |
| **Fill** | `fills` — SOLID **or GRADIENT** (3b) | e.g. a brown→white gradient. Not limited to flat Main 2 |
| **Icon color** | fills on the swapped icon's VECTORs | **Independent of the button fill** — e.g. blue icons on a brown-white gradient. ⚠️ **One color only across states** unless you add a second swap slot — see 7d |
| **Text color** | fill on the `Button-Text` TEXT node | Also independent — e.g. blue text |

- ⛔ **Do NOT touch `cornerRadius`** on the GB component set, its variants, or any GB instance — button radii are LOCKED to the template even if the original uses square corners. Same for accordions (step 8).

- **Re-query the `Button-Text` TEXT node *after* `setProperties`** before recoloring it (the label is a component TEXT property, `Button-Text#…`; `setProperties` invalidates the node ref).
- **Swapped-icon root can mask the recolored glyph.** Imported icons — especially `… Illustration /…` components — carry their own root-instance fill (a light-gray plate) that shows as a blob. Fix: set the swapped icon **instance root `fills=[]`** as well as recoloring the child VECTORs.
- Apply identical styling to **all three GB sets**: homepage, Assets rows (default + hover), interior.

#### 7d. Hover state — **match the original's hover change** (changed in v2)
v1's only rule was "Main 1 and Main 2 must look different." Keep that, but the **source** changes: the hover treatment should **reproduce the color change the original site makes on hover**.

- Read the original's hover change in step 1 — which property changes (fill? outline? text?) and to what.
- Reproduce **that** change between the `Hover=False` and `Hover=True` states.
- The structural rule still holds: **default and hover must be VISIBLY DISTINCT.** By default the GB **default** bg = Module Color 10 = **Main 2**, the **hover** bg = "Background slider" = Module Color 6 = **Main 1** — so where you're driving hover off the palette, Main 1 and Main 2 must not be close shades (not e.g. `#3d0f21` vs `#51152c`, both near-identical dark maroon). Different hue or a big lightness jump.
- Both states still need their other roles satisfied: Main 1 stays dark (also module-feature bg + module headline, needs white-text contrast); Main 2 stays dark enough for white GB/module/footer text.
- **Both states must pass AA independently** — a hover state that drops below contrast is a failure even though it's transient.
- **Set both states on the COMPONENT SET `1:286` (see 3g), then let the instances inherit.** The hover fill belongs on the variant's **`Background slider`** (80px icon block on `Hover=False`, 1000px full card on `Hover=True`), not only on the instance root — a hover colour parked on the root is invisible behind the slider, and a slider colour parked on `Hover=False` hides the icon.
- **Verify on the components-page GB component** (frame `1-286`, variants `Hover=False` / `Hover=True`) — screenshot both and confirm they read as two different colors *and* that the change matches the original's.

> **⚠️ A swapped icon CANNOT be two different colours across the two states without a second swap slot.** Wanting the icon navy on the default card and white on the dark hover card hits three verified Figma behaviours:
> 1. A per-instance icon colour override **survives a variant switch** — colour it navy and the hover shows a navy icon on the dark card.
> 2. Variant child-overrides **do NOT propagate across an instance swap** — colouring the `GB Icon` children inside the `Hover=True` variant has no effect once an instance swaps the glyph; the swapped icon falls back to *its own* authored fill.
> 3. Masking does not rescue it: `isMask = true` on an icon INSTANCE clips to its bounding box, giving a solid white square, not the glyph silhouette.
>
> **Fix — give the hover state its own slot.** The two variants already hold *different* icon nodes that merely share one property reference:
> ```js
> set.addComponentProperty('Swap-Icon-Hover', 'INSTANCE_SWAP', defaultId);
> // then on the Hover=True icon node:
> hoverIconNode.componentPropertyReferences = { mainComponent: newKey };
> ```
> Author **two components per glyph** (default colour + a `(White)` clone), set both slots per instance, then `innerIcon.resetOverrides()` to drop stale colour overrides. **Verify by `setProperties({Hover:'True'})` on a real instance and reading the fill — the canvas alone cannot show this.** This adds a property to the GB component set's API, which is fine per-site.
> If you don't need per-state icon colour, pick one icon colour that passes AA on **both** cards and skip all of this.

#### 7e. The GB container box (new in v2)
The box/band holding the graphic-button row is itself a design target.
- **Gradient top outline:** add the site's gradient as a rule across the top of the box — use the thin-child-RECTANGLE approach (3c, option 1). **The container is auto-layout — the rect MUST be `layoutPositioning='ABSOLUTE'` or it grows the frame and breaks locked dimensions. See the warning in 3c.**
- **Alternative treatments, all sanctioned:**
  1. Make the box **transparent** (`fills = []`) and let it **overlap the header photo**. Confirm with the user first (overlap touches placement) and check whether the template ships a purpose-built overlap variant before moving anything by hand.
  2. Push the **gradient colors into the buttons themselves** instead of the container.
- Pick **one** of these — stacking a gradient rule, a transparent overlap, and gradient buttons all at once is noise. Decide from what the original actually does.
- If the box keeps a fill and the buttons sit on it, re-check **button-on-box** contrast after any container change.

---

### 8. Module presentation — news & calendar (new in v2)

v1 treated the homepage news/calendar modules as fixed, and only ever checked their *colors*. **The presentation is a choice, and it should mirror how the original site behaves.**

- **If the original's news/calendar section EXPANDS in place** (click to reveal, accordion-style) → use the **accordion** presentation, not plain buttons. We have no expand mechanism in a static prototype, so the accordion is the honest representation of that interaction, and it is what the customer will recognize.
- If the original is a static list or a link-out, keep the list/button form.
- **Match the module's coloration to the graphic buttons below it.** News/calendar and the GB row sit in the same visual zone — they should read as one system, not two unrelated widgets. Reuse the GB fill/outline/accent decisions from step 7.
- Accordion colors are driven by Module `Color 10` (header/rule = Main 2) and `Color 6` (feature = Main 1), so once Module Colors are correctly **aliased** (step 2) they stay consistent automatically. If you override GB colors in 7c, decide deliberately whether the accordions follow the override (usually yes, for harmony) or stay on the palette.
- **Accordion and module colors are reference-sourced too (step 1a), and they live on the INTERIOR reference frame.** Do not let them default to whatever the palette happens to produce — open the interior reference, read the module header / feature / subtext / in-content link fills, and set `Main 1` / `Main 2` / `Hyperlink` to those exact hexes so the aliased Module Colors land on the reference values. If the modules end up a color that appears nowhere in the reference, that is a failure even though nothing is "broken".
- Whatever you choose, it must be identical on the **Homepage**, in the **Assets** frame, and on the **Components** page.
- **⛔ Accordion HOVER variants = a DIMMED version of the Default variant — set it every run.** The `News Accordion` (CS11 `36:786`, variants `Property 1=Default` `36:787` / `Property 1=Hover` `36:793`) and `Calendar Accordion` (`2014:1468`, `2014:1469` / `2014:1473`) sets on the Components page ship their Hover root fill as a **literal** that doesn't track the palette. So after setting Main 2, the hover still shows the previous site's color. Fix it on the **component set variants** (3g), never on instances:
  - Read the Default variant's resolved root fill (normally bound to Main 2) and set the Hover variant's root fill to that color **dimmed to ~67% per RGB channel** (≈ one-third darker, same hue). Reference: TX - City of Bangs (`khomezQ0XWfcDXQzUevrWF`, Components `1:176`), Default `#355E15` → Hover `#233F0E`.
    ```js
    const dim = (c, k = 0.67) => ({ r: c.r * k, g: c.g * k, b: c.b * k });
    for (const [defId, hovId] of [['36:787','36:793'], ['2014:1469','2014:1473']]) {
      const d = await figma.getNodeByIdAsync(defId), h = await figma.getNodeByIdAsync(hovId);
      const base = d.fills[0].color;   // resolved value even when bound
      h.fills = [{ type: 'SOLID', color: dim(base) }];
    }
    ```
  - Do the same for both sets and leave the Plus/Minus icon and the inner rule rectangles alone. **Check AA on the dimmed hover:** the white header text must still pass against it, which a darker shade nearly always does. If the Default is already very dark (near-black), it is fine for the dimmed hover to be close to black, but it must still be visibly distinct from the Default. If it isn't, use ~0.55 instead.
  - Screenshot both sets so Default and Hover are side by side as the proof.
- ⛔ **Accordion corner radii are LOCKED** — recolor accordions freely, but never change `cornerRadius` on the accordion components, variants, or instances.

---

### 9. Footer

- **Address (line 1):** `City/Town Name, State Initials` — e.g. `Town of Sunset, LA`.
- **Phone (line 2):** apply if the original shows one. **KEEP the `"Phone: "` prefix** — do NOT strip it. Set the line to `Phone: (xxx) xxx-xxxx`. **Retain the underline on the number only:** the `"Phone: "` segment stays `textDecoration:'NONE'`, the number segment stays `UNDERLINE`. (The template ships this line already segmented — just replace the number's characters; verify with `getStyledTextSegments(['textDecoration'])`.)
- **Full address (line 3):** e.g. `211 Marie St. | Sunset, LA 70584` — apply if present.
- **Footer address/phone TEXT layers are AUTO WIDTH** — set `textAutoResize = 'WIDTH_AND_HEIGHT'` on every footer text line (name, phone, full address) on Homepage + Interior, so each line hugs its content instead of wrapping inside the template's fixed 309px box. Do NOT insert manual `\n` breaks to force wrapping. Template ships the full-address line as `HEIGHT` (fixed width) — always switch it. When adding a phone line by cloning, set auto width on the clone too.
  ```js
  t.layoutSizingHorizontal = 'HUG';          // texts ship as FILL in the column; FILL pins them to 309px
  t.textAutoResize = 'WIDTH_AND_HEIGHT';
  col.counterAxisAlignItems = 'MIN';         // column (e.g. `Frame 10229`) ships right-aligned (MAX) — hugged lines jump right
  col.layoutSizingHorizontal = 'HUG';        // fixed 309px column lets a long full-address line overflow left
  ```
- **Social icons row:** toggle `Show <Platform>` for each platform the original shows; turn the rest off. (Logan ref: footer social container `164-352`.)
- **Quick links row:** toggle each link text on/off to match the original. **Check `characters` before relabeling** — a component's default text may already be what you want. Turn OFF anything the original doesn't have. (Logan ref: quick-links container `164-350`.)
- **`Staff Login` → ALWAYS hidden in the FOOTER** (`visible=false`, do not delete), **even when the original's footer shows it**. Applies to Homepage + Interior footers. This is unconditional — not a "match the original" decision. ⚠️ The **header utility-row** `Staff Login` is different: that one **does** follow the original (step 6). Hidden items vanish from `.children` unless you set `figma.skipInvisibleInstanceChildren = false` — set it when verifying.

#### 9a. The CivicPlus banner bar (new in v2)
The CivicPlus byline/banner strip at the very bottom **is recolorable** and should be tuned to the site rather than left at its default.
- **Source its color from the site's own logo** — e.g. the dark blue in the water portion of the logo. Sample the actual logo file (step 5), don't eyeball.
- Choose a **restrained** color here. This bar spans the full width, so it is a large area: the restraint rule says a loud accent (bright green etc.) does **not** belong here even if it's in the logo.
- The CP wordmark ships in light and dark variants — switch to whichever stays legible on your chosen bar color (hide one, show the other) and confirm **AA** for the byline text.
- ⚠️ Note the shared-variable constraint: **Main 2 drives both the module headers and the Simple Footer background**, so those two cannot differ. The CP banner bar is a separate element — recoloring it is how you get a differentiated footer without fighting that binding. If the original's footer and module headers genuinely need different colors, flag it.

---

### 10. Replicate Header + Footer into the Interior frame

The template has a separate **` - Interior`** frame with its own Header (nav) and Simple Footer. After finishing the Homepage, **make the Interior copies match exactly** — including every v2 customization:
- **Interior navbar:** relabel + re-visibility each `Main Nav` item to match the Homepage (same labels, same shown/hidden set), match the utility row, **and apply the same hover-underline color (6a) and search-field outline (6b)**.
- **Interior footer:** copy the 3 address lines (incl. the `Phone:`-prefixed underlined number), the social-icons visibility, the quick-links visibility, **and the CP banner bar color (9a)**.
- **Interior banner:** apply the Header Artwork Interior image to the Interior page's own banner rectangle ("Banner 1"), **with its own crop check** (step 4 — the interior aspect ratio differs).
- **Interior GBs:** same styling as homepage (7c).
- These are ordinary text/visibility/paint edits on the Interior instances — same one-mutation-per-slot-item caution applies.

---

### 11. Assets frame — GB rows + extracted icons

After step 7 (labels + icons + styling complete):
- **GB rows:** relabel + icon-match + **style-match** both GB rows to the Homepage GBs. **Top row = default state, row below = hover state** — both carry the same labels, icons and styling as the home GBs (order + hidden variants preserved).
- **Standalone `GB Icon` instances — clone from inside each homepage GB button:**
  1. For each homepage GB button, find the swapped icon instance inside it (the inner INSTANCE that is NOT a PlaceholderIcon).
  2. **Clone it** (`node.clone()`) and append it to the `Assets` frame.
  3. Rename the clone to `GB Icon/<clean label>`. Do NOT rename the inner icon glyph group. The part after `GB Icon/` becomes the exported SVG's file name, so **strip every special character/symbol from the label** (Laine: *"remove '-' symbols (any symbols) in export file names"*):
     - `&` and `/` → `and` — `Agendas & Minutes` → `Agendas and Minutes`, `Tax / Parcel Search` → `Tax and Parcel Search`.
     - `-` → a space — `Text Message Sign-Up` → `Text Message Sign Up`, `Email Sign-Up` → `Email Sign Up`.
     - Drop `,` `.` `'` `?` `!` `:` `(` `)` and any other symbol — `Forms, Permits & Applications` → `Forms Permits and Applications`, `How Do I?` → `How Do I`.
     - Collapse double spaces. Only letters, digits and single spaces remain after `GB Icon/`. The `GB Icon/` slash itself is the naming convention and stays.
  4. **Include the `TBD` button's icon too** (`GB Icon/TBD`) — Laine flagged it as missing on AL - Magnolia Springs. Every visible homepage GB gets a standalone icon, placeholder buttons included.
  5. **Hover icons:** when the GB icon changes colour on hover (a second `Swap-Icon-Hover` slot, step 7b-i — e.g. navy→white, red→white, yellow→navy), add a second row of clones directly below the default row (**y + 72**), named `GB Icon/<clean label> Hover`, using the hover-colour component. Laine: *"rename export files including hover icon"* — the same symbol rules apply to the `Hover` names. If the icon is one colour in both states, no hover row is needed.
  6. Position the default row in clear space below the GB rows (right of the Site ID logo works), with **50px gap** (48px icon + 50px gap = 98px pitch).
  7. Set `node.exportSettings = [{ format: 'SVG' }]` on each clone (default and hover rows).
  8. **Remove any stale standalone icons** from previous runs that no longer match a current GB label.
- Cloning from the GB buttons means label correspondence is exact — **do NOT use positional mapping**.
- Because these are cloned *after* styling, they carry the step-7c icon color. That's intended — the exported asset should match what ships.
- **Search buttons (default + hover):** add one instance of each `Search Button` variant (Components page set `Search Button`, variants `Property 1=Default` / `Property 1=Hover`) to the `Assets` frame, mirroring the GB rows — **Default beside the default GB row, Hover beside the hover GB row** (right of the last GB, same y-center as its row). Name them `Search Button/Default` and `Search Button/Hover` (new nodes, so naming is allowed; distinct names keep the two SVG exports from colliding). Set `exportSettings=[{format:'SVG'}]` on both. Re-running: remove any existing `Search Button…` children of Assets first, then re-add. **If you restyled the search field in step 6b, carry that styling onto these two instances** so the exported asset matches what ships.
  ```js
  const set = figma.root.findOne(n => n.type==='COMPONENT_SET' && n.name==='Search Button'); // or by id on Components page (CS11: 1:395)
  for (const [variant, y] of [['Property 1=Default', defaultRowY], ['Property 1=Hover', hoverRowY]]) {
    const inst = set.children.find(c => c.name===variant).createInstance();
    assets.appendChild(inst); inst.x = rightOfLastGB; inst.y = y;
    inst.name = 'Search Button/' + variant.split('=')[1];
    inst.exportSettings = [{ format: 'SVG' }];
  }
  ```

---

### 12. Export settings — NO DUPLICATE EXPORTS

**Core rule: each asset is exported exactly ONCE, from its canonical Assets-frame source. Strip export settings from every page-side duplicate.** Audit the whole page (`page.findAll(n => n.exportSettings?.length > 0)`) and enforce:
- **Social icons → NO export.** Clear `exportSettings=[]` on every social platform icon (Facebook/Instagram/YouTube/X/LinkedIn/Nextdoor) anywhere (Homepage + Interior).
- **Site ID → export ONLY the Assets copy** (the frame renamed `<Place> <State full name> Homepage` in step 5; originally `Site ID 406x102`, e.g. `2177:2746`). Remove export settings from any page-side Site ID.
- **Banner images → export ONLY the two `Header Artwork` frames above the Assets frame** (`Header Artwork (homepage …)` `2050:646`, `Header Artwork (interior …)` `2050:647`) — these keep their JPG export. Remove export settings from every other banner (Homepage `Banner`, Interior `Banner 1`, and the inner photo RECTANGLEs). **These exports carry your crop** — re-verify the crop before hand-off, since this is the file that ships.
- **Standalone Assets GB Icons → SVG.** `exportSettings=[{format:'SVG'}]` on each `GB Icon/<label>` and `GB Icon/<label> Hover` instance. Re-check that no export name contains a symbol (step 11).
- **Assets Search Buttons → SVG.** `Search Button/Default` + `Search Button/Hover` each get `[{format:'SVG'}]`. **Do NOT export the header's own search button.** GB Icons + these two are the ONLY per-icon exports.
- **New nodes you created in step 3 (pseudo accents, gradient rules) get NO export settings** unless the user asks — they're design elements, not deliverable assets.
- Node ids drift between runs — re-audit by traversal, not by cached ids.

---

### 13. Components / Notes frame — credits
In the **`Components / Notes`** frame (Logan/CS11 node `160:2453`) there is a single credits TEXT node (`160:2454`) reading `Designer:\nAD:\nPM:` (DM Sans Bold). Fill in the standing credits every run:
- **Designer: Drix**
- AD: (leave blank unless told)
- PM: (leave blank unless told)

Set `characters` to `Designer: Drix\nAD:\nPM:` (load DM Sans Bold first).

---

### 14. References — source links as a Figma COMMENT (user supplies them)

The current-site URL and social links are recorded as a **comment in the Figma file**, pinned to the **`References`** SECTION (the one holding the current-site mockup frames, e.g. Becker `5001:2346`).

- **The user provides these links** — the live/current site URL and the site's social links. Do NOT scrape or guess. If not given, ask before finishing; if they say there are none, write `None`.
- Comment body shape:
  ```
  Reference site: https://www.example.gov/
  Socials: None
  ```
  With socials: `Socials:` then one `Platform — URL` line each (e.g. `Facebook — https://facebook.com/…`).

#### 14a. How to post it — REST, not `use_figma`

**⚠️ The Figma Plugin API has NO comments API** — there is no `figma.*` comment call, so `use_figma` cannot do this, and neither can any current figma MCP tool. Comments are REST-only:

```bash
curl -s -X POST "https://api.figma.com/v1/files/$FILE_KEY/comments" \
  -H "X-Figma-Token: $FIGMA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "message": "Reference site: https://www.example.gov/\nSocials:\nFacebook — https://facebook.com/example",
        "client_meta": { "node_id": "6001:1789", "node_offset": { "x": 0, "y": 0 } }
      }'
```

- `node_id` = the **`References` SECTION** id; `node_offset` is relative to that node's top-left, so `{0,0}` pins the marker to its corner. Resolve the section id by traversal each run — it drifts per file.
- A `201` with a JSON body containing an `id` means it posted. Anything else (401/403 = token or scope, 404 = wrong file key) — **report it, do not retry blindly.**
- **Token:** read from a `FIGMA_TOKEN` / `FIGMA_PAT` env var, or ask the user to paste one. It needs the **`file_comments:write`** scope — a token with only `file_content:read` returns 403. Never go hunting through credential stores for it; if there is no token in the environment, ask.
- **Re-running:** `GET /v1/files/$FILE_KEY/comments` first and look for an existing comment whose message starts with `Reference site:`. If one exists, **delete it** (`DELETE /v1/files/$FILE_KEY/comments/:comment_id`) and post the replacement, or leave it if the links are unchanged — do not stack duplicates.

#### 14b. Fallback when no token is available

If no token can be obtained, **do not drop the links** — fall back to the v1 behaviour so they still ship with the file, and tell the user the comment is still outstanding:

- Create ONE `TEXT` node named **`Reference Links`**, appended to the References SECTION, positioned in the section's top-left gutter above the mockup frames (mockups typically start at `x=100, y=100`, so `x = section-relative 100`, `y ≈ 20` clears them). SECTION children use section-relative coordinates.
- Font: Roboto Regular ~24px, `textAutoResize = 'WIDTH_AND_HEIGHT'`, dark fill. Load the font before setting `characters`.
- Re-running: update an existing `Reference Links` node's `characters` rather than adding a second one.

---

### 15. Accessibility sweep — the gate on all of step 3 (new in v2)

**Accessibility is the one hard limit on the design latitude, so it is checked LAST, over everything — not just the 9 variables.** Every override from step 3 must be re-checked here. Target: **WCAG AA** (4.5:1 normal text, 3:1 large text and meaningful non-text/UI boundaries).

Check every pairing you created or changed:
- [ ] Nav text, and the hover underline (6a), against the header background.
- [ ] Search placeholder/text inside the field, **and the search outline (6b) against the header bg** — an accent outline that vanishes into the background fails its purpose.
- [ ] **GB text and GB icon against the button fill — in BOTH default and hover states (7c, 7d).** Both states independently.
- [ ] **Text and icons over GRADIENTS — at the WORST stop, not the average.** A label that passes over the brown end of a brown→white ramp can fail over the white end. Check both endpoints and any stop the content crosses; if it fails anywhere it crosses, change the ramp, reorder the stops, or move the content.
- [ ] Buttons / cards against the container behind them, especially after a container goes transparent (3d) or the box color changes (7e).
- [ ] Accordion / module text against module backgrounds (step 8).
- [ ] Footer text and the CP byline against the footer background **and the recolored CP banner bar (9a)**.
- [ ] Pseudo accents (3e): decorative-only accents are exempt from text contrast, **but** if an accent is the only thing marking a boundary or state, it needs 3:1.

**If a treatment the original uses cannot pass AA, do not ship it as-is.** Adjust it to the nearest compliant version (deepen the stop, thicken the stroke, change the text color) and tell the user what you changed and why. Accessibility beats fidelity; it does not beat it by abandoning the customization.

---

### 16. Prototype review (new in v2)

The customer sees this as a **prototype**, not as the Figma canvas. Before calling it done, review it the way they will:
- Open/preview the prototype and walk the homepage and an interior page.
- **Confirm the banner subject is clearly visible at prototype scale** (step 4) — the doorway, flagpole, signage, whatever the subject is. This is the specific check that catches bad crops; a crop can look fine zoomed in on canvas and lose its subject in the prototype frame.
- Confirm the pseudo accents, gradients and outlines actually read at prototype scale — subtle treatments can disappear.
- **Confirm hover states in the prototype specifically — this is the only place variant colors are visible.** The canvas shows instance overrides; the prototype shows the component's variants (3g). If a hover looks right on the canvas but wrong in the prototype, the fix is in the component set, never on the instance.
- Screenshot anything that looks different from the canvas and fix the source, not the screenshot.

---

### 17. Finishing / polish checks (run EVERY time you wrap up or polish)

Run all of these at the end of a build and on any later "polish this" ask.

1. **Design-latitude pass — did you actually customize?** Walk the free list (colors, gradients, shapes, outlines, opacities, pseudo accents) against your step-1 treatment inventory. **If you used none of them, the build is under-designed** — go back to step 3. List for the user what you customized and what you deliberately left at template default.
2. **Web Dev Assets sub-nav ↔ Interior sidebar color sync.** In the **`Web Dev Assets`** frame, the topmost **Sub Nav** spec rect **and every rect in its group (typically `Group 33`)** must use the **same background color as the Interior page sidebar header `Rectangle 45`**. Read `Rectangle 45`'s bound color var (in the ` - Interior` frame), then bind ALL of Group 33's sub-nav spec rects to that same var. **Don't assume it's Main 3 — read it.** (VT-Georgia: `Rectangle 45` = Main 2 `2191:770`; Group 33 rects shipped bound to Main 3 and had to be rebound. Group 33's four rects are the sub-nav header in different states — set all four.) The RULE is *match `Rectangle 45`'s actual bound var*, whatever it is.
2a. **Sub-nav hover tiers must all be DISTINCT — no two adjacent rows the same color.** `Sub Nav Hovers` (Polk `2089:717`) is a depth ladder: `Group 33` = L1 sub-nav header, `Group 34` = L2, `Group 35` = L3, `Group 36` = L4, plus a standalone deepest swatch (`Rectangle 67`). Syncing Group 33 to `Rectangle 45` (check 2) frequently makes it collide with Group 34, which is the most common way this breaks. Assign each level a progressively deeper, reference-sourced shade and then **assert programmatically that no two vertically adjacent rows share a hex** — don't eyeball it:
   ```js
   const rows = f.findAll(n => n.type === 'RECTANGLE' && n.width > 300)
     .map(r => ({ y: r.absoluteBoundingBox.y, fill: hexOf(r.fills[0].color) }))
     .sort((a,b) => a.y - b.y);
   const repeats = rows.filter((r,i) => i > 0 && rows[i-1].fill === r.fill);  // must be empty
   ```
   (Polk ladder: `#3b863e` green → `#004d80` navy → `#084975` → `#26417e` → `#003a61`, all white-text AA.)
2b. **Assert every page-level section is still an INSTANCE.** After any `resetOverrides()` work (3h), confirm the Homepage and Interior `Header: …`, the GB instances and the `Simple Footer` all report `type === 'INSTANCE'`. A silent detach to `FRAME` is the single most damaging regression in this workflow and it is invisible on screenshots.
3. **Accordion / module consistency across pages.** News/Calendar accordions on the **Homepage**, in the **Assets** frame, and on the **Components** page must all read the same — same presentation (step 8) and same colors. Screenshot one from each page. If one differs it has a detached/overridden fill — rebind it, or extend the override to all three deliberately. **Also confirm each accordion set's `Hover` variant is the dimmed (~67%) version of its `Default` (step 8)**, not a leftover literal from the template or a previous site.
4. **Nav matches the original.** Compare BOTH Homepage and Interior `Main Nav` against the reference nav. **Match item COUNT + labels exactly.** ⚠️ Reference screenshots are often cropped on the right — re-check the reference frame for a trailing item you may have missed (VT-Georgia's 4th item **"How Do I?"** was cut off in the first crop; the template default happened to match, but verify — don't rely on luck). **Then re-read every visible item's underline and assert all of them report the SAME bound variable id, not merely the same hex (6a)** — the first item is the one that silently differs.
4a. **Color ledger reconciliation (step 1a).** Walk the ledger element by element against the built file and confirm each shipped color is the reference hex. Pay special attention to the three that are read from the **interior** reference and therefore get missed: **sub-nav**, **accordions / module headers**, and **in-content links**. Any color that appears nowhere in the reference must be either justified as absent-from-reference or corrected — "it looks fine" is not a pass.
5. **Interior mirrors Homepage** on every v2 customization, not just labels (step 10).
6. **Accessibility sweep** (step 15) — re-run it after any late change.
7. **Prototype review** (step 16).
8. **Hand the user the override list** — every node you took off the palette in step 3, so they know what won't follow a future variable change.

---

## Variable → element bindings (CivicStandard 11, verified on Tonasket)

Vars live in one collection **"Collection 1"**, single mode (id `7:0`). These are the **base-layer** bindings — step 3 overrides sit on top of them. **Set each var by what the original shows for the element it drives, NOT by assuming Main 1 = darkest:**
- **Main 1** → GB button fill ("Background slider", = GB **hover** bg) + Module Feature Color (Color 6) + Module Headline (Color 13).
- **Main 2** → News/Calendar accordion headers + **Simple Footer background** (Color 10 Modular Rule) + GB **default** bg. ⚠️ Footer and module headers SHARE Main 2 — they cannot differ. If the original's footer is a neutral gray but modules are branded, the footer will take the brand color; **flag it, and consider the CP banner bar (9a) to differentiate the footer zone.**
- **Main 3** → Table Header (Color 3). **Main 4** → Table Background / Sub Nav (Color 2/5, light tint). **Secondary 1** → module Subtext (Color 12). **Secondary 2** → GB "Line" accent. **Main 5** → misc component accent. **Hyperlink** → links.
- Header bg = Module Color 1 (`#f5f5f5`, light) — NOT one of the 9, stays light.
- **Workflow:** identify the original's GB default color → Main 2; GB hover color → Main 1; module-header color → Main 2; then fill the rest. Screenshot after setting; if GBs/modules look swapped, swap Main 1 ↔ Main 2.

---

## Per-site prep notes
- Template ships pre-loaded with the **previous site's content** (Logan/Larkin text, purple palette, mural banner) — replace all of it, don't assume defaults are blank.
- Nav/GB labels are **component TEXT properties** (`Header-Text#…`, `Button-Text#…`) — use `instance.setProperties({[key]:label})`, load the nested text node's font first.
- GB overflow: template GB is 320px fixed; for >4 buttons set container `paddingLeft/Right≈16`, `itemSpacing≈16`, and each child `layoutSizingHorizontal='FILL'` to distribute evenly.
- Footer quick links: items are instances whose component default text may already be the label you want (e.g. the "Contact Us"-named instance's text is "Accessibility") — check `characters` before relabeling; often just toggle `visible`.
- **Template Specifications frame** (`… Template Specifications`): the color-palette swatch row has hex-code TEXT labels below each box still showing the OLD palette — update each label's `characters` to the new resolved hex (match boxes left-to-right by x-position). Labels use DM Sans. **If you introduced gradients or override colors outside the 9, note them here too** so the spec sheet reflects what actually ships.

---

## Gotchas
- **figma-console variable tools fail** (need Desktop Bridge). Use official figma MCP `get_variable_defs` for reads; `use_figma` for variable writes.
- **`get_variable_defs` returns only variables used by the queried node** — query a node that consumes the full palette, or read the collection via `use_figma`.
- Slot/instance nav + GB text edits **reindex siblings** — one mutation per node per `use_figma` call; don't read a sibling's props after mutating in the same script (throws `Node … not found`, rolls back the atomic script).
- **Slot nav-item *visibility* toggling also reindexes siblings.** Hide one item per call AND do not read any sibling's properties after the mutation in the same script. Set visibility and `return` a static literal.
- **`upload_assets` with nodeId doesn't apply to auto-layout frames** and rejects nested-instance ids (with `;`). Upload without nodeId → get `imageHash` → apply via `use_figma`, then delete the temp frame it drops.
- Banner/logo mislabeled WebP from saved HTML: `magick in.jpg out.png`, verify with `file`.
- **`Header Artwork` frames contain a child RECTANGLE — set fills on the child, not the frame.** Setting the frame's own `.fills` puts the image behind the child rect (invisible). Always inspect `frame.children[0]`.
- **Gradient direction is in `gradientTransform` and is easy to get backwards — always screenshot and look.** Reversing `gradientStops` positions is the cheapest fix.
- **A variable cannot hold a gradient.** Every gradient is a raw paint override, and overridden nodes stop tracking the palette. Track what you override (step 3a) and report it.
- **Don't detach instances to style them** — fills, strokes and opacity are all overridable in place (radius is too, but button/accordion radii are LOCKED — leave them). Detaching is lossy and breaks template updates.
- **Swapped-icon root frame can mask the recolored glyph.** Imported icons (especially `… Illustration /…`) carry their own root-instance fill. Set the swapped icon instance root `fills=[]` in addition to recoloring child VECTORs.
- **Cloudflare-blocked sites:** many CivicPlus/Drupal gov sites sit behind a managed challenge — curl, WebFetch and archive.org are all blocked from this env. Fallback: ask the user to save the page ("Save as → Web Page, Single File" embeds images as base64), then extract the logo (inline SVG) and banner (body `background-image` data:jpeg) from the saved HTML.
- **Instance fill overrides silently defeat a component-level restyle.** Editing the GB component set recolors only the instances that never had their own fill override. Instances the previous pass styled directly keep the old paint and look untouched. After any component-level color change, **read a sample instance from EVERY set (Homepage, Interior, Assets) and re-apply at instance level where it didn't take** — do not assume propagation.
- **`imageTransform` is ignored unless `scaleMode` is `'CROP'`.** FILL/FIT/TILE discard the matrix, so the step-4 re-crop silently does nothing on a FILL fill. Switch to `scaleMode:'CROP'` and pass `[[sx,0,tx],[0,sy,ty]]`. **The crop region's aspect must equal the node's or the photo stretches:** for full width, `sy = (srcW / (nodeW/nodeH)) / srcH`. Get the real source size with `figma.getImageByHash(hash).getSizeAsync()` — don't assume it matches the artwork frame (CS11 banners are typically 1920×1080 placed into 2200×1000 / 2200×500 frames).
- **A very wide interior frame may physically not fit the subject.** At 2200×500 only ~40% of a 16:9 source's height is visible, and the interior content card covers the lower ~40% of that. Compute the uncovered strip first, and if the subject is taller than it, centre the most recognisable part (the wordmark/signage) in the strip rather than the subject as a whole — then say so.
- **`Graphic Buttons - Banner Overlap` ships EMPTY and does not overlap on its own.** It is a bare container with a `Section Color` fill, not a configured variant. To use it: clone the populated GBs into it, `fills=[]`, mirror the flat row's padding/gap, set `layoutPositioning='ABSOLUTE'` so it leaves the homepage's VERTICAL auto-layout flow, position it to straddle the banner's lower edge, then hide the flat `Graphic Buttons` frame. Hiding the flat frame shrinks the homepage by its height — that is expected and usually brings the artboard closer to the reference's proportions.
- **Hiding a footer column breaks the `SPACE_BETWEEN` balance.** The Simple Footer is a 3-column horizontal auto-layout; hiding the Google-Translate wrapper outright flings the social/Staff-Login column to the far right. Hide the **widget inside** the wrapper and leave the wrapper visible at `layoutSizingHorizontal='FIXED'` so it still acts as a spacer.
- **`Spotlight Feature` is a VERTICAL auto-layout frame, and `Spotlight Content` is an INSTANCE with no body-text node.** A body paragraph must be appended to the *frame* (you cannot `appendChild` into the instance) and then given `layoutPositioning='ABSOLUTE'`, or auto-layout drops it below the card and outside the visible tile.
