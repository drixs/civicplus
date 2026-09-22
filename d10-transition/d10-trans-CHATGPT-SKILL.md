# D10-Trans — CivicStandard 11 Site Recreation (portable skill for ChatGPT / Codex)

> Paste this whole file as a Custom GPT instruction / Codex system prompt / project skill.
> It is the self-contained port of the Claude Code `/d10-trans` skill plus all learned
> feedback and reference notes. It assumes you are driving the **official Figma MCP / plugin
> API** (`get_variable_defs`, `get_screenshot`, `get_metadata`, `use_figma`, `upload_assets`,
> `search_design_system`). If your host lacks those tools, treat every "set/read via
> `use_figma`" instruction as the intent to hand the user the equivalent Figma Plugin API
> JavaScript to run.

---

## Purpose

Reproduce a live CivicPlus website inside a **CivicStandard 11 (CS11)** template Figma file.
The work is driven by:
1. a color palette the user encodes as **file-scoped Figma variables**, and
2. a **mockup** of the current site (a real Figma node — read its actual fills, never eyeball).

**One Figma file per site.** Variables are file-scoped, so a fresh file keeps each site's
palette isolated. The user hands off a ready template file per site.

### ⛔ NEVER rename layers/nodes
Do not change any layer/node name unless the user explicitly says so. Relabeling nav/GB/footer
**text content** is fine; renaming the **layer** is not. **One sanctioned exception:** the
Assets-frame standalone `GB Icon` containers ARE renamed to `GB Icon/<GB button label>` (step 8).

### Standing user preferences (apply every run without asking)
- **SKIP images.** Do **not** extract/crop/upload/apply logo or banner/hero images. The user
  swaps all images manually. → Skip step 2 (Banner) and step 4 (Logo) entirely. Do not call
  `upload_assets` for logo/banner or touch Site ID / Header Artwork / Banner rectangles.
  (Steps 2 & 4 are documented below only for completeness / in case the user re-enables them.)
- **Credits:** fill the Components/Notes frame → `Designer: Drix`, `AD: Sarah`, `PM:` (blank).
- **Icons stay / user swaps manually is NOT the case here** — you DO swap GB icons via the map.

---

## Inputs the user provides per site
- **File key** of the site's CS11 template (new file per site).
- **Mockup** node of the current site (a real Figma node — read its actual fills).
- Optionally a color-guideline reference (Module Color Usage guide — verification only).

## Reference file — OH · City of Logan (`gZux3LxwMEX4FIG3xIG5eH`)
| Thing | Node |
|---|---|
| Finished example (completed template) | `158-864` |
| Base mockup (current site) | `15010-305` |
| Module Color Usage guide | `160-1926` |

Logan verified values: `Main 1` `#391260`, `Main 2` `#5d4872`, `Main 3` `#3b4145`,
`Secondary 2` `#4b279a`; `Module Colors/Color 6` = `#391260` (= `Main 1`; Module Colors alias
the Illustrative set).

---

## WORKFLOW

### 0. Setup
Confirm the file key + mockup node. Duplicate nothing unless asked. Run `get_metadata` on the
template root to locate the named frames (names below match Logan / CS11). The template ships
**pre-loaded with the previous site's content** (Logan/Larkin text, purple palette, mural
banner) — replace all of it; do not assume defaults are blank.

### 1. Colors — edit ONLY these 9 variables
`Illustrative Colors/` → `Main 1`, `Main 2`, `Main 3`, `Main 4`, `Main 5`,
`Secondary 1`, `Secondary 2`, `Tertiary 1`, `Hyperlink`.

- Read the mockup's real fills to get exact brand hexes (`get_variable_defs` on the mockup, or
  inspect fills). Note: `get_variable_defs` returns only variables **used by the queried node** —
  query a node that consumes the full palette, or read the collection via `use_figma`.
- **Ignore alert/notification banners.** Many mockups have a thin colored strip (usually red) at
  the very top for warnings/announcements (e.g. "PARK SURVEY"). NOT a brand color — do not sample
  or reproduce it.
- Map brand palette → the 9 variables. **Enforce AA WCAG contrast** for every implied
  text-on-background pairing (esp. Color 3 dark enough for white text; Color 6 dark module bg
  with near-white text).
- **Do NOT touch `Module Colors/Color 1…13`** — they alias the Illustrative set and auto-update.
- Set values via `use_figma` (`variable.setValueForMode`). Confirm the collection's mode id first
  (CS11 = collection **"Collection 1"**, single mode id **`7:0`**).

#### ⚠️ GB default vs hover must be VISIBLY DISTINCT (CS11)
- GB **default** background = Module Color 10 = **Main 2**.
- GB **hover** background ("Background slider") = Module Color 6 = **Main 1**.
- So Main 1 and Main 2 must NOT be close shades. Bad: `#3d0f21` vs `#51152c` (near-identical dark
  maroon). Good: clearly different hue or a big lightness jump.
- Constraints: Main 1 must stay dark (also module-feature bg + module headline → needs white-text
  AA). Main 2 stays dark-enough for white GB/module/footer text.
- Clean single-hue pattern: **Main 2 = brand color, Main 1 = a distinct dark echoing the accent**
  (e.g. maroon default `#51152c` + dark-gold hover `#6b5410`).
- **Verify** by screenshotting the components-page GB component (frame `1-286`, variants
  `Hover=False` / `Hover=True`) — confirm two different colors. If GBs/modules look swapped,
  swap Main 1 ↔ Main 2.

#### Module Color Usage rules (guide `160-1926`) — informs shade choices only
- Color 1 = Color 4; same range as 2 & 5 but darker (or vice-versa).
- Color 2 = Color 5; same range as 1 & 4 but lighter.
- Color 3 = range of 1 & 2; dark enough for white text.
- Color 4 = Color 1.  Color 5 = Color 2.
- Color 6 = module layout background; dark, darker than Color 4.
- Color 7 = reversed-out heading on Color 6.
- Color 8 = reversed-out text on Color 6; VERY light, near white.
- Color 9 = reversed-out links on Color 6; lighter version of Color 6.
- Color 10 = reversed-out HR on Color 6; subtle, same range as 6.
- Color 11 = HR under content header.
- Color 12 = module subtext (e.g. news dates); lighter value of headline.
- Color 13 = module headline (= headline).
- HR = module rule on Color 4; darker shade of 4.
- Table Header = text contrasting Color 3; usually black or white.

### 2. Banner  *(SKIP per standing prefs — user swaps images manually)*
If re-enabled: export banner/hero from the mockup → apply to the **inner photo RECTANGLE**
inside `Header Artwork Home Page` and `Header Artwork Interior`. Each artwork frame contains one
child RECTANGLE — **that child is the target, NOT the frame's own `.fills`** (setting the frame's
fills hides the image behind the child). IMAGE fill, `scaleMode:'FILL'`, preserve aspect (no
stretch). `upload_assets` without nodeId → capture `imageHash` → set on `frame.children[0]` →
delete any temp frame `upload_assets` dropped.

### 3. Navbar
Relabel nav items to the mockup labels (**text content only** — never the layer name). Nav/GB
labels are **component TEXT properties** (`Header-Text#…`, `Button-Text#…`) → use
`instance.setProperties({[key]:label})`; load the nested text node's font first.
- **Fewer** items in mockup → **hide** the extras (`visible=false`). Do NOT delete.
- **More** items → duplicate the last item, add, relabel; repeat.
- Edit **one nav item per `use_figma` call** if slot/instance-based (mutations reindex siblings).

#### Utility row (verify every run — do NOT trust template default)
Lives in the `Search/Social` frame beside the search bar: `Home`, `Staff Login`, `Contact Us`,
`Social Icons`, `Search`. **Read the actual `.visible` of each item and toggle to match the
mockup.** Homepage template frequently ships with **Home + Contact Us HIDDEN** (only Search
visible) even when the mockup shows them. Apply the **same** visibility set to the Interior
header's utility row (step 7) — home and interior must match each other and the mockup.
Caveat: sometimes the utility items **don't exist** in an instance (only Search present) — trust
live `use_figma` traversal, not `get_metadata` (which may list component defaults that aren't
there). If absent, you can't reproduce them — flag to user.

#### Nav underline color fix (required EVERY run)
Every `Nav Item Graphic Underline` instance contains a `LINE` child. Template defaults bind its
stroke to the WRONG variable per variant:
- `Hover-line=True` item 1 → often `Secondary 2` ✗ (do NOT assume the first/"active" item is
  correct — it's the common silent miss).
- `Hover-line=True` item 2+ → `Secondary 2` ✗.
- `Hover-line=False` items → `Main 3` ✗.

**ALL visible nav underlines — including item 1 — must be `VariableID:2191:769` (Main 1)**, on
BOTH homepage and interior Main Nav. Use a **deep** `findAll` for the LINE (a shallow
`children.find` misses the nested LINE on the Hover=True item-1 variant), then re-read to verify.

```js
const mainOneVar = await figma.variables.getVariableByIdAsync('VariableID:2191:769');
const mainNav = frame.findAll(n => n.name === 'Main Nav')[0];
for (const item of mainNav.children) {
  for (const line of item.findAll(c => c.type === 'LINE')) { // deep, not children.find
    if (!line.strokes[0]) continue;
    line.strokes = [figma.variables.setBoundVariableForPaint(line.strokes[0], 'color', mainOneVar)];
  }
}
```
Post-run check (both frames): every visible item's
`findOne(LINE).strokes[0].boundVariables.color.id` must equal `VariableID:2191:769`.

**Dark-header exception:** CS11 standard header is always light (`#f5f5f5`) → Main 1 applies. But
if a file rebinds the header dark (see reference note below), use **Text Light white**
(`VariableID:7:1054`) instead of Main 1 (green-on-green is invisible), home + interior.

### 4. Logo  *(SKIP per standing prefs — user swaps images manually)*
If re-enabled: export the site-ID logo from the mockup → apply to the **Site ID** image in the
navbar AND the **Site ID frame on the Assets frame** (both places). Vectorized logos: rasterize
to PNG (`magick -background none -density 400 logo.svg -resize 640x out.png`), upload, apply as
IMAGE fill (`scaleMode:'FIT'`).

### 5. Graphic Buttons (GB)
Relabel each GB to the mockup's quick-link labels, **then immediately swap the icon inside each
GB button** using the icon map. If the GB count is **odd**, add one more GB labeled **"TBD"** to
keep the total even.

GB overflow: template GB is 320px fixed; for >4 buttons set container `paddingLeft/Right≈16`,
`itemSpacing≈16`, and each child `layoutSizingHorizontal='FILL'` to distribute evenly.

#### Icon map (GB label → icon keyword on local Icons page `2161:684`)
| GB Label(s) | Icon keyword | Full path (approx) | Notes |
|---|---|---|---|
| Agendas & Minutes, Agendas / Minutes, Agendas | judge | `Essential/judge` | |
| Forms, Documents, Forms & Applications | document-copy | `Content/document-copy` | |
| Online Payments, Pay Bills, Pay My Utility Bill, Pay Online | card | `Money/card` | |
| Calendar, Town Calendar, City Calendar | calendar | `Time/calendar` | |
| Emergency Alerts, Alerts, Reports | danger | `Essential/danger` | |
| Police | alarm → shield (fallback) | `Security/alarm`, `Security/shield` | |
| News, Latest News | notification → document (fallback) | `Notifications/notification`, `Content/document-text` | |
| Jobs, Job Openings, Employment Opportunities | briefcase | `School/Learning/briefcase` | |
| Municipal Court | court | `Building/courthouse` | |
| Business Directory, Civic Center | monitor | `Computers/monitor` | |
| Pay a Traffic Ticket | ticket | `Money/ticket` | |
| City Code, Municipal Code, Code of Ordinances | book-saved | `Archive/book-saved` | |
| TBD | send-2 | `Essential/send-2` | |

For labels **not** in the table, use best judgment (closest semantic match): e.g. parking →
`Money/card`, Staff Directory → person icon, Contact → phone icon. If two icons listed, prefer
first; use second if the first is already taken by another GB on the same page.

#### Icon swap workflow
1. **Read the Icons page once** at the start: switch to page `2161:684`, collect all
   COMPONENT/INSTANCE nodes, build a keyword→mainComponent map:
   `iconsPage.findAll(n => n.type==='COMPONENT' || n.type==='INSTANCE').find(n => n.name.toLowerCase().includes(keyword))`
   → use `.mainComponent` if it's an INSTANCE.
2. For each homepage GB: find the placeholder icon instance inside it
   (`mainComponent.name === 'PlaceholderIcon'` or the inner icon instance), then
   `iconInstance.swapComponent(targetMainComp)`.
3. Do the same swap on the **Assets GB rows** (default + hover) and the **interior GB frame** —
   all three sets use the same icons.
4. `importComponentByKeyAsync` is NOT needed when the icon is already on the local Icons page —
   use the COMPONENT node directly (`node.swapComponent(comp)`).
5. One swap per `use_figma` call if siblings reindex; GBs in a regular frame don't reindex, so
   batch freely there.

### 6. Footer
- **Address (line 1):** `City/Town Name, State Initials` — e.g. `Town of Sunset, LA`.
- **Phone (line 2):** if the mockup shows one. **KEEP the `"Phone: "` prefix** (do NOT strip).
  Set `Phone: (xxx) xxx-xxxx`. **Underline the number segment only** — `"Phone: "` stays
  `textDecoration:'NONE'`, the number stays `UNDERLINE`. Template ships this line pre-segmented;
  just replace the number's characters, verify with `getStyledTextSegments(['textDecoration'])`.
- **Full address (line 3):** e.g. `211 Marie St. | Sunset, LA 70584` — if present.
- **Social icons row:** toggle `Show <Platform>` for each platform the mockup shows; rest off.
  (Logan ref: footer social container `164-352`.)
- **Quick links row:** toggle each link text on/off to match the mockup. Items are instances
  whose component default text may already be the label you want (the "Contact Us"-named
  instance's text may be "Accessibility") — check `characters` before relabeling; often just
  toggle `visible`. (Logan ref: quick-links container `164-350`.)

### 7. Replicate Header + Footer into the Interior frame
The template has a separate **` - Interior`** frame with its own Header + Simple Footer. Make the
Interior copies match the Homepage exactly:
- **Interior navbar:** relabel + re-visibility each `Main Nav` item to match Homepage (same
  labels, same shown/hidden set). Match the utility row too. Rerun the nav-underline fix here.
- **Interior footer:** copy the 3 address lines (incl. the `Phone:`-prefixed underlined number),
  social-icons visibility, and quick-links visibility from the Homepage footer.
- Same one-mutation-per-slot-item caution applies.

### 8. Assets frame — GB rows + extracted icons
The **`Assets`** frame holds reference copies of the graphic buttons plus loose icons.
- **GB rows:** relabel + icon-match both GB rows to the Homepage GBs. **Top row = default state,
  row below = hover state** — both carry the same labels/icons (order + hidden variants
  preserved). Icons should already match from step 5; verify and re-swap if needed.
- **Standalone `GB Icon` instances — clone from inside each homepage GB button** (preferred; the
  clone approach replaces the old rename-existing-standalones/positional approach):
  1. For each homepage GB, find the swapped icon instance inside it (the inner INSTANCE that is
     NOT a PlaceholderIcon — the actual icon component).
  2. **Clone it** (`node.clone()`) and append to the `Assets` frame.
  3. Rename the clone to `GB Icon/<GB button label>` (e.g. `GB Icon/Agendas & Minutes`). Do NOT
     rename the inner icon glyph group. **This slash rename is the one sanctioned exception to
     "NEVER rename layers."**
  4. Position clones in a horizontal row in clear space below the GB rows (right of the Site ID
     logo works), **50px gap** (48px icon + 50px gap = 98px pitch).
  5. Set `node.exportSettings = [{ format: 'SVG' }]` on each cloned standalone.
  6. **Remove stale standalone icons** from previous runs that no longer match a current GB label.
- **Do NOT use positional mapping** with the clone approach — correspondence is exact.

  *Fallback (only if you must reuse existing standalones instead of cloning):* map by **glyph
  first** — read each home GB's icon glyph (`mainComponent.name`, e.g. `School/Learning/briefcase`)
  and each standalone's glyph, match icon→GB by exact glyph, use that GB's label. Positional
  ranking (by whichever axis has more distinct positions; Nth icon ↔ Nth GB; skip GBs with no
  icon like TBD) fails when a mid-row GB's icon was never extracted (shifts every later icon by
  one) — so only use it when glyphs are stale/ambiguous, and flag to the user.

### 9. Export settings — NO DUPLICATE EXPORTS
**Core rule: each asset exported exactly ONCE, from its canonical Assets-frame source. Strip
export settings from every page-side duplicate.** Audit the whole page
(`page.findAll(n => n.exportSettings?.length > 0)`) and enforce:
- **Social icons → NO export.** Clear `exportSettings=[]` on every social platform icon
  (Facebook/Instagram/YouTube/X/LinkedIn/Nextdoor), Homepage + Interior. *(Supersedes the old
  "socials → 2× PNG" rule — we no longer export socials.)*
- **Site ID → export ONLY the Assets copy** (`Site ID 406x102`, e.g. `2177:2746`). Remove export
  settings from the page-side nav Site ID (Homepage/Interior).
- **Banner images → export ONLY the two `Header Artwork` frames above the Assets frame**
  (`Header Artwork (homepage)` `2050:646` JPG, `Header Artwork (interior)` `2050:647` JPG).
  Remove export from every other banner (Homepage `Banner` `158:871`, Interior `Banner 1`
  `160:2215`, and inner photo RECTANGLEs).
- **Standalone Assets `GB Icon/<label>` → SVG** — the only per-icon exports.
- Node ids drift between runs (user swaps images/icons) — re-audit **by traversal, not cached ids**.

### 10. Components / Notes frame — credits (every run)
In the **`Components / Notes`** frame (CS11 node `160:2453`) the credits TEXT node (`160:2454`,
DM Sans Bold) ships as `Designer:\nAD:\nPM:`. Set:
```
Designer: Drix
AD: Sarah
PM:
```
`loadFontAsync({family:'DM Sans',style:'Bold'})` then set `characters` (single style). PM blank
unless told. Same node ids across CS11 template files.

### 11. Drop Downs hex labels (every run)
Update the **Drop Downs** frame's hex-code TEXT labels to reflect the ACTUAL colors of the
dropdown sample rectangles (they ship stale from the previous palette). Per label line:
- **Drop down is #X** = dropdown bg rect fill (`Rectangle 50/51`, usually bound Main 3).
- **Text is #X** = dropdown text color (usually `#FFFFFF`).
- **Mouseover is #X** = mouseover/hover-row rect bg (`Rectangle 52`, often raw `#FFFFFF`).
- **Mouseover Text is #X** = text over the mouseover row (navy, bound Main 3).

**There are usually TWO Drop Downs sets — sync BOTH:** (1) the main template Drop Downs frame
(navy bg / white text / white mouseover-row / navy mouseover-text); (2) a copy inside the
**Web Dev Assets** frame — the *inverted* variant (white bg / dark text `#383838` / navy
mouseover-row / white mouseover-text). Find both by name (`Drop Downs`) each run; node ids differ.
Some rects/text bind to EXTERNAL library vars (`Text Colors/Text Dark`, `CivicPlus/Text White`)
whose values live under a different mode id — resolve by iterating the var's own `valuesByMode`
following `VARIABLE_ALIAS`. To preserve per-segment fills, splice only the stale hex substring
(`deleteCharacters(idx, idx+7)` then `insertCharacters(idx, newHex, 'BEFORE')`), don't rewrite
the whole `characters`. Load fonts first.

### 12. Template Specifications hex labels (every run)
In the **`… Template Specifications`** frame, the color-palette swatch row has hex-code TEXT
labels below each box still showing the OLD palette. Update each label's `characters` to the new
resolved hex, matching boxes left-to-right by x-position. Labels use DM Sans.

### 13. Sub-nav ↔ sidebar sync (verify every run)
The **topmost sub-nav background** (Web Dev Assets "Sub Nav Hovers" spec frame, e.g. `2089:719`)
and the **interior sidebar background** (e.g. `160:2285`) should render the SAME color.
- **Older files:** both bind `VariableID:7:1050` = `Module Colors/Color 3` → aliases Main 3 →
  auto-synced, no action.
- **Newer files (2026+):** subnav-top binds Main 3 directly (`2191:771`) while sidebar `160:2285`
  binds **Main 2** (`2191:770`) → they render different colors. **Fix: rebind the SIDEBAR to
  Main 3** (`setBoundVariableForPaint(rect.fills[0],'color', main3Var)`), NOT subnav to Main 2.
  Always read `160:2285`'s actual `fills[0].boundVariables.color.id`; if it's not Main 3, rebind.
- **Vary Main 3's shade between sites** so CS11 files don't all look identical; keep it dark
  enough for white-text AA.
- **"No repeated shades in subnav" ask:** the subnav spec colors tiers by Main 3 (top/sidebar),
  Main 1 (Color 6), Main 2 (Color 10), Main 5, Secondary 1 (Color 12). **Main 1 == Main 5 is a
  by-design exact duplicate — leave it.** The real ask is that the topmost subnav bg (Main 3)
  must not be a perceptual duplicate of Main 1/Main 5 — if Main 3 ≈ Main 1, nudge Main 3 darker
  (e.g. `#296e6b`→`#22645f`, `#013d8a`→`#012b61`); darker keeps white-text AA. If already
  distinct, don't force a change. Screenshot the spec frame to confirm rows read distinct.

---

## Variable → element bindings (CS11, verified on Tonasket)
Vars live in one collection **"Collection 1"**, single mode id **`7:0`**. Set each var by what the
mockup shows for the element it drives — do NOT assume Main 1 = darkest.
- **Main 1** → GB button fill / "Background slider" (GB hover) + Module Feature (Color 6) +
  Module Headline (Color 13). = the **primary / GB-hover** color.
- **Main 2** → News/Calendar accordion headers (module headers) + **Simple Footer background**
  (Color 10) + **GB default fill**. ⚠️ Footer and module headers SHARE Main 2 — can't differ.
  If the mockup footer is neutral gray but modules are branded, footer takes the brand color;
  flag it.
- **Main 3** → Table Header (Color 3) + sub-nav/sidebar bg. Keep dark (white-text AA).
- **Main 4** → Table Background / Sub Nav light tint (Color 2/5).
- **Secondary 1** → module Subtext (Color 12). Keep ≥4.5 white contrast (an ask "darken Module
  Color 12" means edit Secondary 1 `2191:773`).
- **Secondary 2** → GB "Line" accent.
- **Main 5** → misc component accent (often an exact dup of Main 1 by design).
- **Hyperlink** → links.
- Header bg = Module Color 1 (`#f5f5f5`, light) — NOT one of the 9; stays light.
- Alias map: Color6/13←Main1, Color3←Main3, Color10←Main2, Color2/5←Main4, Color12←Secondary1.
  Editing the 9 is sufficient.

### ⚠️ Bindings DIFFER by template version — verify per file
Read actual bindings on the template frame (`fills[].boundVariables.color`) before setting vars.
- **CS11 (some files, e.g. Lafayette Township `hb5fiDz1xpvmrkfcuiecMn`):** header bg + footer bg +
  GB-default are ALL bound **Main 2** (`2191:770`); GB hover = Main 1 (`2191:769`). For a
  dark-brand + light-accent site, keep Main 2 = the GB-default accent and **rebind header root +
  footer root to Main 1** on home + interior (4 rebinds). Dark brand → Main 1 (needs white text);
  light accent (e.g. gold `#FCB835`) → Main 2 (GB default, with dark label text via Text Dark
  `2191:768`). If header becomes dark, rebind nav underlines to Text Light white (`7:1054`).
- **CS12 (newer copies, e.g. Sisters `YIb02WnZKYhssFoKQ7TNps`):** GB tile → **Main 1** (Color 6),
  GB hover = a slide ANIMATION of the same slider (SAME color var — the "distinct default/hover"
  rule is MOOT here), GB Line → Secondary 2, module headers → Main 2, Simple Footer bg → **Main 5**
  (not Main 2). Verify per file.

---

## Gotchas / pitfalls
- **Slot/instance nav + GB text edits reindex siblings** → one mutation per node per `use_figma`
  call; don't read a sibling's props after mutating in the same script (throws `Node … not found`
  and rolls back the atomic script).
- **`get_variable_defs` returns only vars used by the queried node** — query a node consuming the
  full palette, or read the collection via `use_figma`.
- **`upload_assets` with nodeId doesn't apply to auto-layout frames** and rejects nested-instance
  ids (containing `;`). Upload without nodeId → get `imageHash` → apply via `use_figma` → delete
  the temp frame it drops.
- **`Header Artwork` frames contain a child RECTANGLE — set fills on the child, not the frame.**
  Setting the frame's own `.fills` hides the image behind the child rect. Inspect
  `frame.children[0]` (a RECTANGLE named after the stock photo) and apply the IMAGE fill there.
- Banner/logo mislabeled WebP from saved HTML: `magick in.jpg out.png`, verify with `file`.
- **figma-console MCP variable tools fail** in this env (need Desktop Bridge). Use the official
  figma MCP `get_variable_defs` for reads and `use_figma` for variable writes.

---

## One-run checklist
1. Confirm file key + mockup node; `get_metadata` on template root.
2. Set the 9 Illustrative vars from mockup fills (ignore alert bars, enforce AA, keep Main 1≠Main 2).
3. Navbar labels + utility-row visibility (home) + nav underline fix → Main 1.
4. Graphic Buttons: labels + icon swaps (map); pad to even with TBD.
5. Footer: address / `Phone:` (underline number only) / full address / socials / quick links.
6. Interior frame: mirror nav + footer + GB icons; rerun nav underline fix.
7. Assets frame: GB rows (default + hover) + cloned `GB Icon/<label>` standalones (SVG export).
8. Export audit: socials none, Site ID Assets-only, banner Header-Artwork-only, GB icons SVG.
9. Components/Notes credits (Drix / Sarah). Drop Downs hex labels (both sets). Template-Specs hex
   labels. Sub-nav↔sidebar sync check.
10. Skip logo + banner images (user swaps manually) unless told otherwise.
