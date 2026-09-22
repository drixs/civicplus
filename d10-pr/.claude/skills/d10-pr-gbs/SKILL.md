---
name: d10-pr-gbs
description: Recreate the banner-area graphic-button row of a CivicPlus Customer Brand Template Figma file from the site's own "References" section. Reads the reference home page's key-links row (labels as TEXT, icons visually from a screenshot), picks the closest style from the file's "Graphic Buttons Groups" DS section, clones it into the empty `Graphic Buttons` slot of BOTH the ` - Homepage` and ` - Interior` scaffolds, rewrites each button label, swaps in semantic icons from the local `Outline` section on the Icons page, recolors ring/fill/icon for default + hover (sampled from the reference, snapped to the Module Colors brand hexes, AA-verified), sets the leftmost button to its hover state, fills the container frame with the reference band color snapped to brand, and finally clones each finished icon into the `Assets` frame as a 50px-gap row named `GB Icon/<Label>` with SVG export set. Trigger with /d10-pr-gbs or when the user gives a Customer Brand Template file key and asks to build/recreate the graphic buttons or quick-link buttons.
---

# DS Graphic Buttons — Graphic-Button Row Recreation from the References Section

Recreate a gov't site's **graphic-button row** (the quick-link buttons that sit under the banner) inside the ` - Homepage` **and** ` - Interior` scaffolds of a CivicPlus **premium Customer Brand Template** file, using that file's own **`Graphic Buttons Groups`** design-system section and the local **`Outline`** icon library. Scope is the GB row only — this is the GB-focused peer of `/d10-pr-header` and `/d10-pr-colors`.

**Decisions baked in (standing asks):**
- **Both scaffolds get the same GB row** — ` - Homepage` and ` - Interior`.
- **Style is inferred from the reference** (see §2), never defaulted.
- **Colors are sampled from the reference, then snapped to brand** — a brand-ish hue becomes the nearest `Module Colors` hex; a genuine neutral stays neutral (Snow Hill's icons are near-black, not teal). Everything AA-verified.
- **Container background = the reference band color, snapped to brand** (or a tint of a brand hex).
- **Icons come from the file's own `Outline` SECTION** — local components, no library import, no `importComponentByKeyAsync`.
- **Leftmost button is left in its hover state.**
- **Finished icons are extracted into the `Assets` frame** as a 50 px row, renamed `GB Icon/<Label>`, SVG export set.

Use the official `figma` MCP (`get_metadata`, `get_screenshot`) for reads and `use_figma` for writes. **Load `/figma-use` before any `use_figma` call.** Colors are `{r,g,b}`, 0–1, no alpha.

---

## Inputs the user provides
- **File key** of the Customer Brand Template.
- Nothing else is required — the **`References` section inside the file** is the source of truth. Ask for a mockup only if the file has no `References` section.

---

## The reference GB row (verified — MD Town of Snow Hill `5jYXsPRXjLU2aPsGLpRUxB`)

`References` (`20001:5204`) → `Home Page | <Site>` (`20001:5205`) → `Body` → `Main Content` → `Container` → `Article` → **`Navigation - Key Links Menu`** (`20001:5390`).

```
Navigation - Key Links Menu
└─ Link × N                                ← one per graphic button, in x order
    ├─ Container  (height ≈ 0.0001)        ← THE ICON — does not decompose
    └─ Container
        └─ TEXT                            ← the button label
```

- **Labels are real TEXT nodes** — read them as nodes, in x order.
- **Icons do NOT decompose.** The icon `Container` scans as `height: 0.0001` with no glyph inside. Icons must be judged **visually** from `get_screenshot` of the row — never from the node tree.
- Snow Hill's row: `Agendas & Minutes · Documents & Forms · FAQs · Online Payments · Parks & Recreation · Town Positions`; white circle, teal ring, near-black icon, band `#eff5f9`.

**Fallbacks if `Navigation - Key Links Menu` isn't present by that name:** a `Main Content` descendant frame whose children are ≥3 equal-width `Link` frames each ending in a short TEXT; failing that, read the row off the flat `Screenshot` rect.

---

## Targets — two empty `Graphic Buttons` slots

| Scaffold | Parent | GB slot |
|---|---|---|
| ` - Homepage` (`10001:15262`) | `Banners - GB Container` (`12496:3472`) | **`Graphic Buttons`** (`10001:15269`) |
| ` - Interior` (`12716:6358`) | — | **`Graphic Buttons`** (`12716:6548`) |

Both ship **empty**. The sibling `Graphic Buttons - Overlap` (`10001:15270` / `12716:6659`) ships `hidden` — leave it hidden unless the reference row visibly overlaps the banner image, in which case fill that slot instead and hide the plain one.

---

## The `Graphic Buttons Groups` section (`12002:1795`, Design System Components page)

Each group is a **FRAME of pre-arranged instances** — `clone()` it; it is not a component.

| Group frame | Silhouette to match |
|---|---|
| `Icon with line` (`12002:1872`) | bare icon over a short underline rule |
| `Circle with double border + grow` (`12002:1865`) | two concentric rings |
| `Circle with outline + color change & rise` (`12002:1858`) | **single ring**, icon inside |
| `Circle with thick outline + grow & color change` (`12002:1851`) | one thick ring |
| `Rounded Square + grow` (`12002:1844`) | rounded-square tile |
| `Circle with double border + color change` (`12002:1837`) | two rings, fills on hover |
| `Horizontal: Icon + color fill` (`12002:1828`) | inline icon+label, 2 rows × 3 |
| `Center icon and text within background + color change` (`12002:1821`) | filled card, icon above label |
| `Icon in circle within background + color change` (`12002:1814`) | filled card with a circle inside |
| `Horizontal: Circle icon + color change` (`12002:1805`) | inline circle+label, 2 rows × 3 |
| `Photo Button` (`12002:1796`) | full photo tile with overlaid label |
| `Icon small background change` (`12697:3858`, `12697:4326`) · `Icon small with line` (`12697:3946`) | compact / sidebar variants |

Counts: the stacked groups ship **6** instances; the inline and photo groups ship **2 rows × 3**; the small variants ship **3**.

The matching component sets live in **`Graphic Buttons Components`** (`12002:1880`), each a frame holding **`Hover=False`** and **`Hover=True`** symbols — so **every GB instance exposes a `Hover` variant property**.

Every group ships with **red placeholder** ring/fill/icon, a paper-plane glyph, and `{link name}` labels. All three must be replaced.

---

## Icon source — the `Outline` SECTION (`4005:13580`) on the `Icons` page (`4005:13576`)

1,036 **local** vuesax COMPONENTs named `Category/name` (`Money/card`, `Essential/judge`, `Building/courthouse`, …). Sibling sections `Regular / Bold / Broken / TwoTone / Bulk / Random / Social / Logos` exist on the same page — **only `Outline` is in play**; a component from any other section is the wrong style.

Discover once per run:

```js
const sec  = await figma.getNodeByIdAsync(outlineSectionId);
const comps = sec.findAllWithCriteria({ types: ['COMPONENT'] });
const byName = new Map(comps.map(c => [c.name, c.id]));
```

Then per button: `inst.setProperties({ '<Swap-icon#…>': byName.get('Money/card') })`.

> **All node IDs in this document are Snow-Hill-specific.** The template is copied per customer — **re-resolve every node by layer name each run** via `get_metadata`; never trust a cached ID.

---

## Icon map (GB label → `Outline` component)

Verified present in the `Outline` section. **These differ from `d10-trans`'s legacy CS11 map** — here it is `School/briefcase` (not `School/Learning/briefcase`), and `Archive/book-saved` does **not** exist.

| GB label(s) | Outline component |
|---|---|
| Agendas & Minutes, Agendas, Meetings, Boards & Commissions | `Essential/judge` |
| Documents & Forms, Forms, Applications, Permits | `Content/clipboard-text` |
| Documents, Records, Reports, Publications | `Content/document-text` |
| Online Payments, Pay Bills, Pay My Utility Bill, Pay Online | `Money/card` |
| Utility Billing, Water Bill, Water & Sewer | `Content/bill` |
| Property Taxes, Taxes, Assessments | `Money/receipt-2` |
| Calendar, Town/City Calendar, Events | `Time/calendar` |
| Emergency Alerts, Alerts, Notify Me | `Essential/danger` |
| Report a Concern, Request Service, Citizen Request | `Support-Like-Question/message-question` |
| FAQs, Help, How Do I…, Ask a Question | `Support-Like-Question/24-support` |
| News, Latest News, News Flash | `Notifications/notification` |
| Jobs, Job Openings, Employment, Town/City Positions | `School/briefcase` |
| Municipal Court, Court | `Building/courthouse` |
| City Hall, Town Hall, Departments, Government | `Building/buliding` *(sic — the library spells it this way)* |
| Municipal Code, Code of Ordinances, Charter | `School/book` |
| Parks & Recreation, Parks, Trails, Recreation | `Essential/tree` |
| Maps, GIS, Zoning Map | `Location/map` |
| Contact Us, Staff Directory, Directory | `Users/people` |
| Police, Public Safety | `Security/shield` |
| Fire, EMS, Ambulance | `Essential/flash` — **no dedicated fire glyph; flag it to the user** |
| Trash, Recycling, Solid Waste, Sanitation | `Delivery/truck` |
| Public Works, Streets, Utilities | `Building/activity` |
| Library | `School/book` → `Archive/book-square` if `School/book` is already taken |
| Bids & RFPs, Procurement, Purchasing | `Content/task-square` |
| Business, Economic Development, Business Directory | `Shop/shop` → `Computers/monitor` |
| Finance, Budget, Treasurer | `Building/bank` |
| Health, Health Department | `Building/health` |
| Hospital, Clinic | `Building/hospital` |
| Transit, Bus, Transportation | `Travel/bus` |
| Elections, Voting, Vote | `Essential/flag` |
| Schools, Education | `School/award` |
| Photo Gallery, Media | `Video-Audio-Image/gallery` |
| Staff Login, Website Sign In | `Security/lock` |
| Placeholder / TBD | `Essential/send` |

**Rules:**
- **The reference's own glyph wins.** This table is the fallback for when the reference icon is unreadable. When you *can* see the reference glyph, match **that** — Snow Hill's `Agendas & Minutes` is a **folder**, not the gavel this table suggests; `Documents & Forms` is a **page**, not a clipboard; `FAQs` is a **"?"**, not a headset. Reach for the table only when the screenshot leaves the glyph ambiguous, and **report every row where you departed from it.**
- A label not in the table and not legible in the reference → pick the nearest semantic `Outline` component **by meaning**, never by the template's placeholder glyph.
- **Never reuse the same component twice in one row** — take the listed alternate, or the next-closest match.
- **Confirm the chosen component actually sits inside the `Outline` section** before swapping.
- Report every icon you had to improvise, and every label with no good glyph.

---

## Workflow

### 1. Read the reference
Resolve `References` by name, then:
- `get_metadata` the home page tree; locate `Navigation - Key Links Menu` (or a fallback per §reference). Read the label TEXT nodes **in x order**.
- `get_screenshot` that row (`maxDimension ≈ 1400`) — this is the only way to see the icons and the band.
- Do the same for the **Interior Page** frame. If the interior reference has no GB row, still fill the interior slot (standing ask), mirroring the homepage exactly; note it in the summary.

### 2. Pick the group
Judge the reference silhouette against the §`Graphic Buttons Groups` table on two axes:
- **Shape** — bare icon+rule · single ring · double ring · thick ring · rounded square · filled card · photo tile.
- **Layout** — stacked (icon above label) vs inline (icon beside label).

**State the chosen group by name before placing it.** Snow Hill's single teal ring → `Circle with outline + color change & rise`.

### 3. Sample the colors
From the row screenshot, read: **band background**, **ring / tile**, **icon**, **label**. Then the hover pair — from the reference's `Screenshot` if it captures a hover, otherwise derive it the way the component does (the ring color becomes the fill; the icon flips to white).

**Snap to brand:** for each sampled color, compare against the hexes `/d10-pr-colors` wrote into the `Module Colors` frame. A brand-ish hue → replace with the nearest Module Colors hex. A genuine neutral (near-black icon, near-white circle) → **keep it neutral**; don't force it to the brand hue.

**Verify WCAG AA (≥ 4.5:1):** icon-on-fill (hover), label-on-band, and ring-on-band. Darken or lighten within the brand ramp if borderline. Report each pair's ratio.

### 4. Place the group
For ` - Homepage` first, then **identically** for ` - Interior`:
1. Resolve the chosen group frame; `clone()` it (it's a FRAME, not a component).
2. `slot.appendChild(clone)` into the scaffold's `Graphic Buttons`.
3. `layoutSizingHorizontal = 'FILL'` **after** the append (the scaffold containers are auto-layout).

The slot is `HORIZONTAL` auto-layout with **216 px side padding**, so a filled row measures **1400 px inside an 1832 px slot** — that is correct, not a failed `FILL`. Don't "fix" it.

### 4a. Recolor the component-set masters — NOT the instances

**Color lives on the master.** An instance paint override shadows the master permanently and leaves every *other* instance of that component in the file still red — catalog grids, spec frames, anything created later.

Resolve the chosen group's **`COMPONENT_SET`** in the `Graphic Buttons Components` section: the node named `GB <group name>` **is** the set (Snow Hill `12002:1977`). Its children are the variant `COMPONENT`s — `Hover=False` (`12002:1978`) and `Hover=True` (`12002:1983`). Never read `componentPropertyDefinitions` off a variant; promote to the parent set first (figma-use Rule 18).

Paint each variant's ring (`GB/Circle`, the `ELLIPSE`) with a **fresh unbound SOLID array** — replacing the array is what drops `boundVariables`:

| Variant | `fills` | `strokes` |
|---|---|---|
| `Hover=False` | circle color (Snow Hill `#ffffff`) | ring color (`#34767f`) |
| `Hover=True` | **hover fill** (`#34767f`) | `#34767f` |

> **`Hover=True`'s ring `fills` is the hover background.** It is the single most-missed node — a run that fixes only `strokes` leaves red hover backgrounds all over the file.

**Leave the label bound.** It resolves through `Text Colors/Dark` (`#222222`), a neutral that already matches most references; rebinding it drags in ~100 other consumers.

**Do NOT retarget the brand variable.** These red paints are bound to `Branding Colors/Color 1` (`#cc0020`) in the file's local `Colors` collection, which drives **~26 paints** across the customer page. Read it to understand where the red comes from, but changing it is `/d10-pr-colors`' territory and far broader than the GB row.

This also recolors the DS **catalog** entry for that style — intended, since the file is a per-customer copy. Only the **chosen** group's set is recolored; the other 13 stay red as unused catalog entries. Say so in the run report.

### 5. Fit the count
Compare the reference's button count to the group's shipped instances:
- **Fewer** → `visible = false` on the **trailing** instances. **Hide, never delete.**
- **More** → `clone()` the **last** instance into the same frame until the counts match — *before* writing any text.

For inline / photo groups (2 rows × 3), balance across the rows the way the reference does.

**Instances carry properties only.** After §4a a placed row needs **no ring paint work at all**. A finished instance should hold `Button-Text#…`, `Swap-icon#…`, `Hover`, and icon vector paints — nothing else. If a row already carries ring `fills`/`strokes` overrides from an earlier run, **delete and re-place it**; there is no API to un-set a single paint override.

### 6. Labels
Discover the text property key at runtime — `instance.componentProperties` (e.g. `Button-Text#657:3`). Load the label node's fonts first (`getStyledTextSegments(['fontName'])` → `loadFontAsync` each), then `setProperties({ [key]: label })`.

**Long-label overlap fix:** the label text node hugs (`WIDTH_AND_HEIGHT`) and can overrun a narrow slot. On the label node set `textAutoResize = 'HEIGHT'`, then `layoutSizingHorizontal = 'FILL'` → it wraps to two lines.

**Never rename layers.** Text content and variant props only (the sole exception is §10).

### 7. Icons
1. Build the `Outline` `name → id` map once (§icon source).
2. Per button: pick from the §icon map, then `inst.setProperties({ '<Swap-icon#…>': componentId })`.
3. **Icon color is the one legitimate per-instance override.** A swapped-in icon carries its *own* bound paints from the Outline component, which a GB-master override does not reach — so the split is: **rings and backgrounds → master (§4a); icons → instance.** Use a fresh, unbound SOLID paint:
   ```js
   v.fills = [{ type: 'SOLID', color: { r: 1, g: 1, b: 1 } }];
   ```
   Replacing the whole array is what drops the bound color variable. Two approaches **silently fail**: cloning fills and editing `.color` (the bound var re-resolves and wins), and `resetOverrides()` (strips the template's explicit override and turns every icon gray).
4. Target `VECTOR` and `BOOLEAN_OPERATION` nodes under the instance; **never touch the `ELLIPSE`** — that ring is master-owned, and painting it here would shadow §4a. Icons are stroke-heavy — remap `strokes` as well as `fills`.

### 8. Hover state
Set the **leftmost** (first visible, lowest x) instance's `Hover` variant to `True`; every other instance to `False`. **The master supplies the hover fill** (§4a) — do not paint the ring here. The only per-instance work left is flipping that one button's **icon** vectors to the hover color (white), per §7.

The variant flip preserves icon swaps and icon paint overrides, and re-resolves the un-overridden ring `fills` from the master — which is now the brand hover color rather than red.

### 9. Container background
Set the `Graphic Buttons` frame's fill to the snapped band color. **Both scaffolds.** The slot ships a **`#e0e0e0` gray placeholder**, not an empty fill — so if the reference band is plain white, set the slot to **white** explicitly; leaving it alone shows gray, not white. If the band is genuinely transparent, clear the fill and say so.

### 10. Extract the icons into the `Assets` frame
Only after the homepage row is final (labels + icons + colors all applied). Target the page-level **`Assets`** frame (Snow Hill `12049:3766`, 2200 × 3000).

1. **Clear stale extracts first** — delete or hide any existing `GB Icon/…` standalone in the frame that no longer matches a current label, so re-runs don't accumulate.
2. For each **visible** homepage GB instance, in x order:
   - Find the swapped icon instance inside it: the inner `INSTANCE` whose main component name matches a `Category/name` Outline component. **Find it by type + main-component name, never by layer name** — layer names revert after `resetOverrides`. Skip the placeholder and the ring `ELLIPSE`.
   - `clone()` it → `assetsFrame.appendChild(clone)`.
   - **Force the clone to the DEFAULT icon color.** §8 has already flipped the leftmost button to hover, so its icon is **white** — cloning it as-is yields an invisible white-on-white SVG. Repaint every cloned icon's vectors to the default color (Snow Hill: `#000000`) regardless of which button it came from.
   - **Rename** the clone `GB Icon/<Label>`. The `GB Icon/` prefix is literal — **the slash is required** (it is what groups the extracts in the layer list). Sanitize only the `<Label>` half, **no special characters**: `&` → `and`; drop `/ , . : ; ' " ( ) ? !` and ellipses; collapse whitespace runs to one space; keep the label's own capitalization.
     `Agendas & Minutes` → **`GB Icon/Agendas and Minutes`** · `Forms & Applications` → **`GB Icon/Forms and Applications`** · `How Do I…?` → **`GB Icon/How Do I`** · `FAQs` → **`GB Icon/FAQs`**.
     A slash inside the label itself is still stripped — `Agendas / Minutes` → `GB Icon/Agendas Minutes` — so the name never carries more than the one prefix slash.
     This is the **one sanctioned exception** to "never rename layers".
   - `clone.exportSettings = [{ format: 'SVG' }]`.
3. **Lay out as a horizontal row with a 50 px gap:** `pitch = clone.width + 50`, `x = rowStartX + i * pitch`, shared `y`. **Read the icon width from the clone** — do not hardcode 48 px.
   Resolve `rowStartX` / `y` from the frame's **free space at runtime** by scanning existing child bounds. Snow Hill's occupied bands: `Banners` y 350–1050, `Interior Banners` y 1200–1600, `News/` ×4 y 1750–2100 (all hidden) → free at **y 0–350** and **y > 2100**.
   Keep the row inside the 2200 px frame width; wrap to a second row at the same 50 px gap if the count overflows.

Icons are cloned straight from the finished buttons, so label↔icon correspondence is exact — **never map positionally.**

### 11. Verify
Screenshot both filled `Graphic Buttons` slots and compare side-by-side with the reference row:
- same style group, same button order, same labels,
- correct semantic icons, correct default colors,
- **leftmost button in hover state**, the rest default,
- container band color applied to both scaffolds,
- spare instances **hidden, not deleted**,
- every contrast pair at **AA ≥ 4.5:1**.

Then screenshot the `Assets` frame: one icon per visible GB, correct order, `GB Icon/<Label>` names — prefix slash present, label half free of special characters — even 50 px gaps, SVG export set on every clone.

**Report:** chosen group, labels written, buttons hidden/added, icon per label (flagging every improvised one), sampled → snapped hexes with contrast ratios, and the extracted `Assets` names.

---

## Gotchas
- **Load `/figma-use` before every `use_figma` call.** `use_figma` is **atomic** — a throw rolls the whole script back. One logical step per call: place → count → labels → icons → colors → hover → extract.
- **Re-resolve nodes by layer name every run.** IDs differ per customer file; the ones here are Snow Hill's.
- **Reference icons do NOT decompose** — the icon container scans as `height: 0.0001`. Read icons visually from a screenshot; only the labels come out as nodes. (This is the reverse of the labels, and the reverse of the full-homepage build's flat-image mockups.)
- **Group frames are FRAMEs, not components** — `clone()` them, don't `createInstance()`. Inspect `type` first.
- **`layoutSizingHorizontal/Vertical = 'FILL'` only after `appendChild`.**
- **Fills are `{r,g,b}` 0–1, no alpha** — clone the array, never mutate in place.
- **Ring and background color belong on the COMPONENT_SET variants, never on an instance.** An instance paint override shadows the master forever and leaves every other instance in the file red. Rings → master (§4a); icons → instance (§7).
- **`Hover=True`'s ring `fills` IS the hover background.** Fixing only `strokes` leaves red hover backgrounds behind — the exact bug the first Snow Hill run shipped.
- **The premium file has a local `Colors` variable collection** — `Branding Colors/Color 1` (`#cc0020`) drives ~26 bound paints. Read it to trace the red; do **not** retarget it. (This contradicts the older "premium template has no color variables" note — that holds for the Module Colors raw fills, not for the DS components.)
- **Icon color: assign a fresh unbound SOLID paint.** Bound color variables defeat clone-and-edit and `resetOverrides` (which also turns every icon gray). See §7.
- **Hide spare buttons (`visible = false`), never delete them.** Clone the **last** instance to add more.
- **Never rename layers** — sole exception: the `GB Icon/<Label>` Assets clones in §10.
- **Find the icon instance to clone by type + main-component name**, never by layer name.
- **Delete stale `GB Icon/…` extracts before writing new ones**, or re-runs pile up in the `Assets` frame.
- **The `GB Icon/` prefix slash is required** — only the label half is stripped of special characters. Matches the `gb-icon-rename` convention used by the older CS11 files.
- **Repaint Assets extracts to the default icon color** — the leftmost button is in hover state by then, and its white icon exports as an invisible SVG.
- **Prefer the reference's visible glyph over the icon map.** The map is a fallback, not an override; report every departure.
- **There is no API to un-set a single paint override** — a row polluted by a previous run must be deleted and re-placed, not repainted.
- **Do both scaffolds.** Easy to fill ` - Homepage` and forget ` - Interior`.
- **Fonts:** load the node's *current* fonts before any text edit. Template default is `Open Sans`; some seed copies carry **Arial → Arimo** substitutions — read `getStyledTextSegments(['fontName'])` rather than assuming, and verify style strings with `listAvailableFontsAsync` if a load fails.
- **Only the `Outline` section.** `Regular / Bold / Broken / TwoTone / Bulk` sit on the same Icons page and look almost identical in a name list.
- Run **`/d10-pr-colors` first** (or confirm brand colors are set) so there are Module Colors hexes to snap the sampled colors to.
- Group-choice heuristics are shared with **the full-homepage build §2a** — keep the two in sync if either changes.
