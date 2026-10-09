---
name: d10-st
description: Recreate a current CivicPlus website inside a CivicStandard 11 template Figma file from a supplied mockup — set brand color variables (AA-compliant), swap banner/logo, relabel navbar + graphic buttons, and configure the footer. Trigger with /d10-st or when the user gives a CivicStandard 11 template file key + a site mockup to reproduce.
---

# D10 Transition — CivicStandard 11 Site Recreation

Reproduce a live CivicPlus site inside a **CivicStandard 11** template Figma file. Driven by (a) a variable palette the user pre-created and (b) a mockup of the current site the user supplies. **One Figma file per site** — variables are file-scoped, so a fresh file keeps each site's palette isolated.

> **⛔ NEVER rename layers/nodes.** Do not change any layer name unless the user explicitly tells you to. Relabeling nav/GB *text content* is fine; renaming the *layer* is not. **Explicit exception (authorized standing ask):** the Assets-frame standalone `GB Icon` containers ARE renamed to `GB Icon/<GB button label>` per step 8 — that's the one sanctioned rename.

Use the **official `figma` MCP** (`get_variable_defs`, `get_screenshot`, `get_metadata`, `use_figma`, `upload_assets`, `search_design_system`). Load the **`/figma-use`** skill before any `use_figma` call. The `figma-console` MCP variable tools need the Desktop Bridge plugin and fail in this env — do not rely on them.

## Inputs the user provides per site
- **File key** of the site's CivicStandard 11 template (new file per site).
- **Mockup** node of the current site (a real Figma node — read its actual fills, don't eyeball).
- Optionally a color-guideline reference. Canonical example: **Module Color Usage** guide, Logan `160-1926` — **verification reference only**, you still edit just the 9 Illustrative vars.

## Reference file — OH - City of Logan (`gZux3LxwMEX4FIG3xIG5eH`)
| Thing | Node |
|---|---|
| Finished example (completed template) | `158-864` |
| Base mockup (current site) | `15010-305` |
| Module Color Usage guide | `160-1926` |

Logan verified values: `Main 1` `#391260`, `Main 2` `#5d4872`, `Main 3` `#3b4145`, `Secondary 2` `#4b279a`; `Module Colors/Color 6` = `#391260` (= `Main 1`, i.e. Module Colors alias the Illustrative set).

---

## Workflow

### 0. Setup
Confirm the file key + mockup node. Duplicate nothing unless asked — the user hands off a ready template file. Read `get_metadata` on the template root to locate the named frames (names below match Logan/CivicStandard 11).

### 1. Colors  (edit ONLY these 9 variables)
`Illustrative Colors/` → `Main 1`, `Main 2`, `Main 3`, `Main 4`, `Main 5`, `Secondary 1`, `Secondary 2`, `Tertiary 1`, `Hyperlink`.

- Read the mockup's real fills (`get_variable_defs` on the mockup node, or inspect fills) to get exact brand hexes.
- **Ignore alert/notification banners.** Many mockups have a thin colored strip (usually red) at the very top for warnings/announcements (e.g. Tonasket "PARK SURVEY", `qZlu1mh1A9Qh1Mr7ahb7Ay` node `17001-626`). This is NOT a brand color — do not sample it and do not reproduce it.
- Map brand palette → the 9 variables. **Enforce AA WCAG contrast** for every text-on-background pairing implied by the guide (esp. Color 3 must be dark enough for white text; Color 6 dark module bg with near-white text on it).
- Set variable values via `use_figma` (`variable.setValueForMode`). Confirm the collection's mode id first.
- **⚠️ Module Colors are NOT reliably aliased — verify and RE-ALIAS every run.** The skill long assumed `Module Colors/Color 1…13` alias the Illustrative set and auto-update. **That is false for many per-site template files** (VT-Georgia, and even the master Standard11 template `b5oGVWhxwnZ3EtHY74CTBe`): the Module Colors ship as **literal values that merely match the Illustrative hexes** — so editing the 9 Illustrative vars does **NOT** propagate, and accordions / module-feature / table headers keep the previous palette. **After setting the 9 Illustrative vars, read each Module Color's `valuesByMode` — if it is a literal (not a `VARIABLE_ALIAS`), rebind it as an alias** (`modVar.setValueForMode(mode, figma.variables.createVariableAlias(illVar))`) to its matching Illustrative var per the fixed map below, so Module Colors track the palette. Then screenshot an accordion + module-feature block to confirm the new colors flowed through.

  **Module → Illustrative alias map** (derived from the master template's hex matches):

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

### 2. Banner
Export the banner/hero from the mockup. Apply to the **inner photo RECTANGLE** inside `Header Artwork Home Page` and `Header Artwork Interior` — each artwork frame contains one child RECTANGLE node (e.g. named after the stock photo); **that child is the target, NOT the frame's own `.fills`**. IMAGE fill, `scaleMode:'FILL'`, preserve aspect ratio — **no stretch**. `upload_assets` (no nodeId) → capture `imageHash` → inspect the frame's `.children[0]` (the photo rect) → set `photoRect.fills=[{type:'IMAGE',scaleMode:'FILL',imageHash}]`, then delete any temp frame `upload_assets` dropped. Do NOT set fills on the parent `Header Artwork` frame itself.

### 3. Navbar
Relabel nav items to match the mockup labels (change text content only — never the layer name).
- **Fewer** items in mockup → **hide** the extra template items (`visible=false`). Do NOT delete them.
- **More** items → duplicate the last item, add, relabel; repeat.
- Edit one nav item per `use_figma` call if items are slot/instance-based (mutations reindex siblings).
- **Utility row (Home / Staff Login / Contact Us / Social Icons + Search, in the `Search/Social` frame beside the search bar): set each item's visibility to match the mockup — do NOT assume the template default is right.** The Homepage template often ships with Home + Contact Us HIDDEN (only Search visible), while the mockup shows them — so verify actual `.visible` on every item and toggle to match, don't skip this as "already correct." Apply the SAME visibility set to the Interior header's utility row (step 7).
- **Nav underline color fix (required every run):** Every `Nav Item Graphic Underline` instance contains a `LINE` child. Template defaults bind its stroke to the wrong variable depending on the `Hover-line` variant: item 1 (Hover=True) is frequently shipped bound to `Secondary 2` ✗ (NOT Main 1 — do not assume the "active"/first item is already correct); item 2 (Hover=True in 4+ item navs) → `Secondary 2` ✗; Hover=False items → `Main 3` ✗. **ALL visible nav underlines — including the first item — must be `VariableID:2191:769` (Main 1)** so the first item matches its siblings. After labeling nav items, rebind ALL nav item LINE strokes to Main 1 on BOTH homepage and interior Main Nav, then **verify** each visible item's bound var reads `2191:769` (the first item is the one that silently stays `Secondary 2` — a common miss; re-read after writing). **Dark bg exception:** if the header has a dark background, use white instead of Main 1 — but CS11 standard header is always light (`#f5f5f5`) so Main 1 applies for all CS11 sites. Use a **deep** `findAll` for the LINE (`item.children.find` can miss the nested LINE on the Hover=True item-1 variant):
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
  Post-run check (both frames): `mainNav.children.filter(c=>c.visible).map(it=>it.findOne(c=>c.type==='LINE')?.strokes[0]?.boundVariables?.color?.id)` — every entry must equal `VariableID:2191:769`.

- **On request — "Background Change" nav + dark header** (first done on NC-Connelly Springs). Only when the user asks (default stays Graphic Underline on the light header):
  1. **Swap each `Main Nav` slot item** to `Nav Item Background Change` (Components page set; CS11 ids: `hover=False` `1:379`, `hover=True` `1:381`). Item 1 → `hover=True` (it's the hover demo, like the template's item 1), all others incl. hidden ones → `hover=False`. **One `swapComponent` per `use_figma` call** (slot reindex); the label carries over automatically (verify `Header-Text#432:0`). Set `figma.skipInvisibleInstanceChildren=false` to reach hidden items. Underline LINE rule above no longer applies (no LINE in this variant).
  2. **Header bg:** bind header instance root `fills` to **Main 2** (`2191:770`) on Homepage + Interior (root ships bound to Neutral 6 white).
  3. **Recolor for dark bg (one mutation per node per call):** default nav item TEXT → `Text Light` (`7:1054`); hover item root fill → `Neutral 6` (`2191:779`, white) + its TEXT → `Main 2` (white box/navy text, matching typical mockup hover). Utility links (`Home`/`Staff Login`/`Contact Us` in `Search/Social`): instance `fills=[]` (they ship with a white bg) + TEXT → `Text Light`.
  4. **Logo:** use a light/white wordmark version on the dark header (rebuild the Site ID composite without the navy tint).
  5. Nav items are 95px tall in this variant — header grows (~118→~175); expected.

### 4. Logo
Export the site-ID logo from the mockup → apply to the **Site ID** image in the navbar **and** the **Site ID frame on the Assets frame** (both places).
- **Vectorized logos: copy/rasterize to PNG** — do not keep as vector. `magick -background none -density 400 logo.svg -resize 640x out.png`, upload, apply as IMAGE fill (`scaleMode:'FIT'`).

### 5. Graphic Buttons (GB)
Relabel each GB to the mockup's quick-link labels, **then immediately swap the icon inside each GB button** using the icon map below. If the GB count is **odd**, add one more GB labeled **"TBD"** to keep the total even.

#### Icon map (GB label → icon keyword on local Icons page `2161:684`)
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

For GB labels **not in this table**, use best judgment (closest semantic match). If two icons are listed, prefer the first; use the second if the first is already taken by another GB.

#### Icon swap workflow
1. **Read the Icons page once** at the start of icon work: switch to page `2161:684`, collect all COMPONENT/INSTANCE nodes, build a keyword→mainComponent map.
2. For each GB button on the homepage: find the placeholder icon instance inside it (`mainComponent.name === 'PlaceholderIcon'` or similar inner instance), then call `iconInstance.swapComponent(targetMainComp)`.
3. **Do the same swap on the Assets GB rows** (default + hover) and **interior GB frame** — all three sets must use the same icons.
4. `importComponentByKeyAsync` is NOT needed when the icon is already on the local Icons page — just use the COMPONENT node directly as the swap target (`node.swapComponent(comp)`). If the local page has INSTANCE nodes (not COMPONENT), use their `.mainComponent`.
5. One swap per `use_figma` call if siblings reindex; otherwise batch freely (GBs in a regular frame don't reindex siblings).

### 6. Footer
- **Address (line 1):** `City/Town Name, State Initials` — e.g. `Town of Sunset, LA`.
- **Phone (line 2):** apply if the mockup shows one. **KEEP the `"Phone: "` prefix** — do NOT strip it. Set the line to `Phone: (xxx) xxx-xxxx`. **Retain the underline on the number only:** the `"Phone: "` segment stays `textDecoration:'NONE'`, the number segment stays `UNDERLINE`. (The template ships this line already segmented — just replace the number's characters; verify with `getStyledTextSegments(['textDecoration'])`.)
- **Full address (line 3):** e.g. `211 Marie St. | Sunset, LA 70584` — apply if present.
- **Social icons row:** toggle `Show <Platform>` for each platform the mockup shows; turn the rest off. (Logan ref: footer social container `164-352`.)
- **Quick links row:** toggle each link text on/off to match the mockup. (Logan ref: quick-links container `164-350`.)
- **Staff Login → ALWAYS hidden in the footer** (`visible=false`, do not delete), even when the mockup footer shows it. Applies to Homepage + Interior footers. (The header utility-row Staff Login still follows the mockup per step 3.) Hidden items vanish from `.children` unless `figma.skipInvisibleInstanceChildren=false` — set that when verifying.

### 7. Replicate Header + Footer into the Interior frame
The template has a separate **` - Interior`** frame with its own Header (nav) and Simple Footer. After finishing the Homepage nav (step 3) and footer (step 6), **make the Interior copies match the Homepage exactly**:
- **Interior navbar:** relabel + re-visibility each `Main Nav` item to match the Homepage nav (same labels, same shown/hidden set). Also match the utility row (Home / Staff Login / Contact Us / Social Icons).
- **Interior footer:** copy the 3 address lines (incl. the `Phone:`-prefixed underlined number), the social-icons visibility, and the quick-links visibility from the Homepage footer.
- These are ordinary text/visibility edits on the Interior instances — same one-mutation-per-slot-item caution applies.

### 8. Assets frame — GB rows + extracted icons
The **`Assets`** frame holds reference copies of the graphic buttons plus loose icons. After step 5 (labels + icon swaps complete):
- **GB rows:** relabel + icon-match both GB rows to the Homepage GBs. **Top row = default state, row below = hover state** — both carry the same labels/icons as the home GBs (order + hidden variants preserved). Icons should already match from the step 5 swaps; verify and re-swap if needed.
- **Standalone `GB Icon` instances — clone from inside each homepage GB button:**
  1. For each homepage GB button, find the swapped icon instance inside it (the inner INSTANCE that is NOT a PlaceholderIcon — the actual icon component).
  2. **Clone it** (`node.clone()`) and append it to the `Assets` frame.
  3. Rename the clone to `GB Icon/<GB button label>` (e.g. `GB Icon/Agendas & Minutes`). Do NOT rename the inner icon glyph group.
  4. Position clones in a horizontal row in clear space below the GB rows (to the right of the Site ID logo works), with **50px gap** (48px icon + 50px gap = 98px pitch per icon).
  5. Set `node.exportSettings = [{ format: 'SVG' }]` on each cloned standalone.
  6. **Remove any stale standalone icons** from previous runs that no longer correspond to a current GB label — hide or delete them.
- **Do NOT use positional mapping** — icons are now cloned directly from the GB buttons, so label correspondence is exact.
- The clone approach replaces the old rename-existing-standalones approach. If old `GB Icon/…` instances exist from a previous run, remove them before placing fresh clones.
- **Search buttons (default + hover):** add one instance of each `Search Button` variant (Components page set `Search Button`, variants `Property 1=Default` / `Property 1=Hover`) to the `Assets` frame, mirroring the GB rows — **Default beside the default GB row, Hover beside the hover GB row** (e.g. right of the last GB, same y-center as its row). Name the new instances `Search Button/Default` and `Search Button/Hover` (new nodes, so naming is allowed; distinct names keep the two SVG exports from colliding). Set `exportSettings=[{format:'SVG'}]` on both. Re-running: remove any existing `Search Button…` children of Assets first, then re-add.
  ```js
  const set = figma.root.findOne(n => n.type==='COMPONENT_SET' && n.name==='Search Button'); // or by id on Components page (CS11: 1:395)
  for (const [variant, y] of [['Property 1=Default', defaultRowY], ['Property 1=Hover', hoverRowY]]) {
    const inst = set.children.find(c => c.name===variant).createInstance();
    assets.appendChild(inst); inst.x = rightOfLastGB; inst.y = y;
    inst.name = 'Search Button/' + variant.split('=')[1];
    inst.exportSettings = [{ format: 'SVG' }];
  }
  ```

### 9. Export settings — NO DUPLICATE EXPORTS
**Core rule: each asset is exported exactly ONCE, from its canonical Assets-frame source. Strip export settings from every page-side duplicate.** During polishes, audit the whole page (`page.findAll(n => n.exportSettings?.length > 0)`) and enforce:
- **Social icons → NO export.** Clear `exportSettings=[]` on every social platform icon (Facebook/Instagram/YouTube/X/LinkedIn/Nextdoor) anywhere (Homepage + Interior). We do not export socials anymore. (Supersedes the old 2× PNG rule.)
- **Site ID → export ONLY the Assets copy** (`Site ID 406x102`, e.g. `2177:2746`). Remove export settings from any page-side Site ID (the nav Site ID on Homepage/Interior). The Site ID must not be exported twice.
- **Banner images → export ONLY the two `Header Artwork` frames that sit above the Assets frame** (`Header Artwork (homepage …)` `2050:646`, `Header Artwork (interior …)` `2050:647`) — these keep their JPG export. Remove export settings from every other banner (Homepage `Banner`, Interior `Banner 1`, and the inner photo RECTANGLEs).
- **Standalone Assets GB Icons → SVG.** Set `node.exportSettings=[{format:'SVG'}]` on each standalone `GB Icon/<label>` instance (step 8).
- **Assets Search Buttons → SVG.** `Search Button/Default` + `Search Button/Hover` in Assets (step 8) each get `[{format:'SVG'}]`. Do NOT export the header's own search button. GB Icons + these two are the ONLY per-icon exports.
- Node ids drift between runs (user swaps images/icons) — re-audit by traversal, not by cached ids.

### 10. Components / Notes frame — credits
In the **`Components / Notes`** frame (Logan/CS11 node `160:2453`) there is a single credits TEXT node (`160:2454`) reading `Designer:\nAD:\nPM:` (DM Sans Bold). Fill in the standing credits every run:
- **Designer: Drix**
- AD: (leave blank unless told)
- PM: (leave blank unless told)

So set `characters` to `Designer: Drix\nAD:\nPM:` (load DM Sans Bold first; single style, just set characters).

### 11. References section — source links (user supplies them)
The page's **`References`** SECTION (the one holding the current-site mockup frames, e.g. Becker `5001:2346`) gets a **text layer in its TOP-LEFT corner** listing where the reference came from.

- **The user provides these links** — the live/current site URL and the site's social links. Do NOT scrape or guess them. If the user has not given them for this site, ask before finishing; if they say there are none, write `None`.
- Create ONE `TEXT` node named **`Reference Links`**, appended to the References SECTION, positioned in the section's top-left gutter above the mockup frames (mockups typically start at `x=100, y=100`, so `x = section-relative 100`, `y ≈ 20` clears them). SECTION children use section-relative coordinates.
- Content shape (one line per item, socials each on their own line):
  ```
  Reference site: https://www.example.gov/
  Socials: None
  ```
  With socials: `Socials:` then one `Platform — URL` line each (e.g. `Facebook — https://facebook.com/…`).
- Font: Roboto Regular ~24px, `textAutoResize = 'WIDTH_AND_HEIGHT'`, dark fill. Load the font before setting `characters` (canonical text recipe).
- Re-running: if a `Reference Links` node already exists in the section, update its `characters` rather than adding a second one.

### 12. Finishing / polish checks (run EVERY time you wrap up or polish)
Run all three at the end of a build and on any later "polish this" ask. They catch drift the per-step passes miss.

1. **Web Dev Assets sub-nav ↔ Interior sidebar color sync.** In the **`Web Dev Assets`** frame, the topmost **Sub Nav** spec rect **and every rect in its group (typically `Group 33`)** must use the **same background color as the Interior page sidebar header `Rectangle 45`**. Read `Rectangle 45`'s bound color var (in the ` - Interior` frame), then bind ALL of Group 33's sub-nav spec rects to that same var. Don't assume it's Main 3 — read it. (VT-Georgia: `Rectangle 45` = **Main 2** `2191:770`; Group 33 rects shipped bound to Main 3 `2191:771` and had to be rebound to Main 2. Group 33's four rects are the sub-nav header shown in different states — set all four.) Supersedes the older "Main 3 drives both" note: the RULE is *match Rectangle 45's actual bound var*, whatever it is.
2. **Accordion color consistency across pages.** The News/Calendar accordions on the **Homepage**, in the **Assets** frame, and on the **Components** page must all read the same. They're all driven by Module `Color 10` (header/rule = Main 2) and `Color 6` (feature = Main 1) — so once Module Colors are correctly **aliased** to Illustrative (step 1), they're automatically consistent. Screenshot one accordion from each page and confirm; if one differs, it has a detached/overridden fill — rebind it to the Module Color var.
3. **Nav items align with the reference mockup nav.** Compare BOTH the Homepage and Interior `Main Nav` against the reference/mockup nav frames the user supplies. **Match item COUNT + labels exactly.** ⚠️ Mockup screenshots are often cropped on the right — re-check the reference frame for a trailing item you may have missed (VT-Georgia's 4th item **"How Do I?"** was cut off in the first crop; the template's default 4th label happened to match, but verify — don't rely on luck). Every visible item's underline must be Main 1 (or white on dark headers).

---

## Variable → element bindings (CivicStandard 11, verified on Tonasket)
Vars live in one collection **"Collection 1"**, single mode (id `7:0`). The 9 editable vars drive elements via these bindings — **set each var by what the mockup shows for the element it drives, NOT by assuming Main 1 = darkest:**
- **Main 1** → GB button fill ("Background slider") + Module Feature Color (Color 6) + Module Headline (Color 13). = the **graphic-button / primary color**.
- **Main 2** → News/Calendar accordion headers + **Simple Footer background** (Color 10 Modular Rule). = the **module-header color**. ⚠️ Footer and module headers SHARE Main 2 — can't differ. If the mockup footer is a neutral gray but modules are branded, footer will take the brand color; flag it.
- **Main 3** → Table Header (Color 3). **Main 4** → Table Background / Sub Nav (Color 2/5, light tint). **Secondary 1** → module Subtext (Color 12). **Secondary 2** → GB "Line" accent. **Main 5** → misc component accent. **Hyperlink** → links.
- Header bg = Module Color 1 (`#f5f5f5`, light) — NOT one of the 9, stays light.
- Module Colors alias map: Color6/13←Main1, Color3←Main3, Color10←Main2, Color2/5←Main4, Color12←Secondary1. So editing the 9 is sufficient.
- **Workflow:** identify the mockup's GB color → Main 1; module-header color → Main 2; then fill the rest. Screenshot after setting; if GBs/modules look swapped, swap Main 1 ↔ Main 2.
- **⚠️ GB default vs hover must be VISIBLY DISTINCT.** The GB's **default** background = Module Color 10 = **Main 2**; the GB's **hover** background = the "Background slider" = Module Color 6 = **Main 1**. So Main 1 and Main 2 must NOT be close shades of each other — pick two clearly different colors (different hue or a big lightness jump), not e.g. `#3d0f21` vs `#51152c` (both near-identical dark maroon). Both still need to satisfy their other roles: Main 1 stays dark (it's also module-feature bg + module headline, needs white-text contrast); Main 2 stays dark-enough for white GB/module/footer text. A good pattern for a single-hue brand: Main 2 = the brand color, Main 1 = a distinctly different dark that echoes the secondary/accent color (e.g. maroon default + dark-gold hover). **Verify on the components-page GB component** (frame `1-286`, variants `Hover=False` / `Hover=True`) — screenshot both and confirm they read as two different colors.

## Per-site prep notes
- Template ships pre-loaded with the **previous site's content** (Logan/Larkin text, purple palette, mural banner) — replace all of it, don't assume defaults are blank.
- Nav/GB labels are **component TEXT properties** (`Header-Text#…`, `Button-Text#…`) — use `instance.setProperties({[key]:label})`, load the nested text node's font first.
- GB overflow: template GB is 320px fixed; for >4 buttons set container `paddingLeft/Right≈16`, `itemSpacing≈16`, and each child `layoutSizingHorizontal='FILL'` to distribute evenly.
- Footer quick links: items are instances whose component default text may already be the label you want (e.g. the "Contact Us"-named instance's text is "Accessibility") — check `characters` before relabeling; often just toggle `visible`.
- **Template Specifications frame** (`… Template Specifications`): the color-palette swatch row has hex-code TEXT labels below each box that still show the OLD palette — update each label's `characters` to the new resolved hex (match the boxes left-to-right by x-position). Labels use DM Sans.
- **Additional per-site asks:** apply Header Artwork Interior image to the Interior page's own banner rectangle ("Banner 1"); sync the Template-Specs hex labels.

## Gotchas
- **figma-console variable tools fail** (need Desktop Bridge). Use official figma MCP `get_variable_defs` for reads; `use_figma` for variable writes.
- **`get_variable_defs` returns only variables used by the queried node** — query a node that consumes the full palette, or read the collection via `use_figma`.
- Slot/instance nav + GB text edits **reindex siblings** — one mutation per node per `use_figma` call; don't read a sibling's props after mutating in the same script (throws `Node … not found`, rolls back the atomic script).
- **`upload_assets` with nodeId doesn't apply to auto-layout frames** and rejects nested-instance ids (with `;`). Upload without nodeId → get `imageHash` → apply via `use_figma`, then delete the temp frame it drops.
- Banner/logo mislabeled WebP from saved HTML: `magick in.jpg out.png`, verify with `file`.
- **`Header Artwork` frames contain a child RECTANGLE — set fills on the child, not the frame.** Setting the frame's own `.fills` puts the image behind the child rect (invisible). Always inspect `frame.children[0]` first; it will be a RECTANGLE named after the stock photo. Apply IMAGE fill there.
