---
name: d10-pr-body
description: Rebuild the homepage BODY of a CivicPlus Customer Brand Template Figma file from the site's own "References" section. Reads the reference home page's `Article` band stack, classifies each band (News / Calendar / Tabs / Facebook feed / quick-link grid), picks the closest group from the "News Flash Groups", "Calendar Groups", "Quick Links Groups" and "Utilities Groups" DS sections, and fills the ` - Homepage` scaffold's `Body Container`s in reference order — cloning extra containers when the site has more bands than the two shipped. Freely detaches and reshapes a group to match the reference's column count (2→3 columns, full-width vs two-up), writes the reference's real event dates/titles/times and news headlines/summaries, wraps a band in Tabs when the reference tabs it, drops in the Facebook Feed component, and repaints the template's red placeholders to the brand palette at WCAG AA. Keeps placeholder images. Spotlight/slideshow bands are reported, not built. Trigger with /d10-pr-body or when the user gives a Customer Brand Template file key and asks to build/recreate the homepage body, news section or calendar section.
---

# DS Body — Homepage Body Recreation from the References Section

Recreate a gov't site's **homepage body** — the band stack between the graphic-button row and the
footer — inside the ` - Homepage` scaffold of a CivicPlus **premium Customer Brand Template** file,
using that file's own `News Flash Groups`, `Calendar Groups`, `Quick Links Groups` and
`Utilities Groups` design-system sections. Scope is the body only — the body-focused peer of
`/d10-pr-header`, `/d10-pr-gbs` and `/d10-pr-footer`.

Header, GB row and footer are fixed in layout. **The body is the region where every site differs** —
different band count, different news layout, different calendar layout, sometimes tabs, sometimes a
Facebook feed. So this skill classifies rather than defaults, and reshapes rather than accepts.

**Decisions baked in (standing asks):**
- **` - Homepage` only.** The ` - Interior` scaffold body is a fixed 3-column
  `Sub Nav / Content / Feature` layout with nothing news- or calendar-shaped in it — **out of scope**.
  This is the one place DS Body departs from its siblings, which always do both scaffolds.
- **Band count matches the reference 1:1.** The scaffold ships two `Body Container`s; **clone more**
  when the reference has more bands.
- **Reshape freely.** Detaching a group and adding/removing columns to match the reference is
  expected, not a last resort.
- **Build set:** News · Calendar · Tabs · Facebook feed · quick-link / photo-tile grids.
  **Spotlight / slideshow bands are reported, not built.**
- **Images stay placeholders** — the user swaps them (same as the full-homepage build, `/d10-pr-footer`).

Use the official `figma` MCP (`get_metadata`, `get_screenshot`) for reads and `use_figma` for writes.
**Load `/figma-use` before any `use_figma` call.** Colors are `{r,g,b}`, 0–1, no alpha.

---

## Inputs the user provides
- **File key** of the Customer Brand Template.
- Nothing else is required — the **`References` section inside the file** is the source of truth.
  Ask for a mockup only if the file has no `References` section.

---

## The reference body (verified — MD Town of Snow Hill `5jYXsPRXjLU2aPsGLpRUxB`)

Path: `References` (`20001:5204`) → `Home Page | <Site>` (`20001:5205`) → `Body` (`20001:5206`) →
`Main Content` (`20001:5258`) → `Container` → **`Article` (`20001:5263`)**.

> **Never `get_metadata` the whole `References` section.** Snow Hill's is **206 k characters** and
> hard-fails the token cap. Drill straight to `Article`, then query one band at a time.

**`Article`'s children, in y order, are the body bands.** Snow Hill:

| Node | y / h | What it is |
|---|---|---|
| `Container` `20001:5264` | 0 / 500 | banner + slideshow — **skip**, `/d10-pr-header` owns it |
| `Navigation - Key Links Menu` `20001:5390` | 500 / 180 | GB row — **skip**, `/d10-pr-gbs` owns it |
| `Container` `20001:5439` | 680 / 931 | **"Snow Hill Calendars"** — `Heading 2` + `Tab List` (Meetings / Events) + `Tab Panel` + View-All |
| `Container` `20001:5601` | 1611 / 627 | "Find an Adventure" photo-tile grid — **scans with NO children**; read it visually |
| `Container` `20001:5646` | 2239 / 413 | "Project Spotlight" full-bleed carousel — **report only** |
| `Container` `20001:5760` | 2652 / 811 | **"Snow Hill News"** — `Heading 2` + `List - carousel` + arrow `Button`s + View-All |

**Band anatomy** (any of these may be absent):

```
Container                       ← one body band
├─ Container → Heading 2 → TEXT       ← the section title ("Snow Hill News")
├─ Tab List → Tab × N → TEXT          ← tab labels, when the band is tabbed
├─ Container → Tab Panel → …          ← the active tab's content
│   or  List - carousel → …           ← a carousel of items
│   or  List → …                      ← a plain list of items
└─ Container → … → TEXT               ← the View-All CTA ("View Full Calendar")
```

**Calendar item** — `List Item - slide N` → `Article` → `Link`, all real TEXT:
month `Sep` · day `8` · title `Mayor and Town Council Town Meeting` · time `7pm`.
**News item** — `List Item - slide N` → `Article` → `Link`: `Image` + title + summary + `Read More`.

### The carousel trap
A `List - carousel` holds **empty `Placeholder for List Item - slide N` stubs** *and* real
`List Item - slide N` nodes, and the real ones **repeat** — Snow Hill's news carousel renders
slides 5,6,7,8,1,2,3,4,5,6,… because the carousel is mid-scroll when scanned.

```
keep only nodes named `List Item - slide N`  →  dedupe by N  →  order by N ascending
```

**Never order by x, and never count the `Placeholder for …` stubs.** Snow Hill's news band holds
20 `Placeholder` stubs and 24 real slide nodes that reduce to **8 unique** items (slides 1–8) —
of which the page *renders* **4** at a time. **Build the number the reference renders, not the number
the DOM holds**, and take them in slide order from 1.

---

## The DS sections (page `Design System Components` `8359:12725`)

| Section | id | Members |
|---|---|---|
| **News Flash Groups** | `12002:1362` | `News Carousel` (4× `Newsflash Vertical` + arrows) · `News List (two column)` (2 col × 2 `Newsflash Horizontal`) · `News List` (1 col × 4, 606 w) |
| News Flash Components | `12002:1395` | `Newsflash Vertical` · `Newsflash Horizontal` |
| **Calendar Groups** | `12002:1465` | `Strip List (date overlap)` (5 up) · `Strip List` (5 up) · **`Strip List (horizontal`** *(real name — the paren is unclosed)*, 2 col × 3 · `Left Grid w/ List` · `Top Grid w/ List` |
| Calendar Components | `12002:1507` | `Calendar Strip Item Horizontal / Default / Date Overlap` · `Calendar List Item Default` · `Calendar Grid Colored / Default / Boxes / Rounded Weekdays` · `Calendar Date Box / Circle / Circle with Border` |
| **Quick Links Groups** | `12002:1314` | `Quick Link Vertical List` (COMPONENT, 320 w) · `Quick Link + color change` (1400) · `Quick Link Arrow + border` (1400) |
| Quick Links Components | `12002:1341` | `Quick Link + background slide` · `Quick Link + color change` · `Quick Link Arrow + border` |
| **Utilities Groups** | `12002:1279` | `Tabs ` *(trailing space in the name)* and `Tabs with background` — both COMPONENT, 606 w · `Left Tabs` (COMPONENT, 1400) |
| **Utilities Components** | `12002:1283` | **`Facebook Feed`** `12049:3332` (350 × 450) · `Section Headline` `12049:3848` · `View All` `12002:1304` · `View All Border` `12002:1309` · `Tab Active` / `Tab Inactive` · `Left Tab Active` / `Left Tab Inactive` |
| Graphic Buttons Groups | `12002:1795` | `Photo Button` `12002:1796` — reuse for photo-tile body grids |
| Slideshow / Welcome Message | `12049:3320` / `12002:2081` | **out of build scope — report only** |

**Type matters.** News / Calendar / Quick-Link *groups* are **FRAME**s → `clone()`.
`Facebook Feed`, `Tabs `, `Tabs with background`, `Left Tabs`, `Quick Link Vertical List` and
`Section Headline` are **COMPONENT**s → `createInstance()`. **Inspect `type` before deciding.**

Every group ships with **red placeholder** accents and lorem text — both must be replaced.

---

## Targets — the ` - Homepage` scaffold (`10001:15262`)

The scaffold is a **VERTICAL auto-layout** frame. Children, in order: alert bar · `Header` · `Banners - GB Container`
(`12496:3472`) · **`Body Container 1` (`10001:15271`, y 950, h 340)** ·
**`Body Container 2` (`10001:15295`, y 1290, h 340)** · `Footer Container` ·
`Fixed Side Graphic Buttons`.

Each Body Container:

```
Body Container N            1832 × 340
└─ Horizontal Section       1400 wide, x 216, y 64
   └─ Two Columns           1400
      ├─ Left               680, x 0
      └─ Right              680, x 720        (gap 40)
```

Both ship **empty**.

> **All node IDs in this document are Snow-Hill-specific.** The template is copied per customer —
> **re-resolve every node by layer name each run** via `get_metadata`; never trust a cached ID.

---

## Workflow

### 1. Read the reference
Resolve `References` by name, then drill — **never dump the whole section**:
- `get_metadata` on `Article` to get the band list (ids, y, h).
- `get_metadata` **per band** for the ones you intend to build.
- `get_screenshot` the home page frame (`maxDimension` ~1100) — needed for band background colors
  and for any band that doesn't decompose.

Read the **interior** reference too, only to confirm its body carries no modules; if it does, report
that and leave it — the interior body is out of scope.

### 2. Segment and classify
List `Article`'s children in y order. Drop the banner band and `Navigation - Key Links Menu`.
Classify each remaining band by its item shape:

| Signal | Band type | Action |
|---|---|---|
| items = month abbrev + day number + title + time | **Calendar** | build |
| items = image + title + summary + `Read More` | **News** | build |
| band wrapped in a `Tab List` | **Tabs** | build the wrapper, then the inner band |
| an `Iframe` / embed, facebook in the URL or label | **Facebook feed** | build |
| image tiles or rows + a short label, **no summary** | **quick-link / photo-tile grid** | build |
| full-bleed carousel: headline + body + CTA over a photo | **Spotlight / slideshow** | **report only** |
| band scans with **no children** | read it off the `Screenshot`, then classify | — |

**State each band's classification and chosen group by name before placing anything.**

### 3. Pick the group

**News** — by the reference's item silhouette:

| Reference | Group |
|---|---|
| horizontal carousel of image-on-top cards, arrows on the flanks | `News Carousel` |
| two columns of thumbnail-left rows | `News List (two column)` |
| one column of thumbnail-left rows | `News List` |

**Calendar** — by grid-vs-strip, then row-vs-card:

| Reference | Group |
|---|---|
| month grid with a list beside it | `Left Grid w/ List` |
| month grid with a list beneath it | `Top Grid w/ List` |
| rows: date block left, title + time right | `Strip List (horizontal` |
| cards: date box stacked above the title | `Strip List` |
| cards with the date badge overlapping the card edge | `Strip List (date overlap)` |

**Quick links / photo tiles** — photo tiles with an overlaid label → `Photo Button`
(from `Graphic Buttons Groups`); text rows with an arrow or a color change →
`Quick Link Arrow + border` / `Quick Link + color change`; a narrow sidebar stack →
`Quick Link Vertical List`.

Snow Hill: `Strip List (horizontal` (calendar) + `News Carousel` (news) + `Photo Button`
("Find an Adventure").

### 4. Place into containers
Bands go into `Body Container N` → `Horizontal Section` → `Two Columns` → `Left` / `Right`, in
reference y order.

1. Resolve the group; `clone()` a FRAME, `createInstance()` a COMPONENT.
2. `appendChild` into the column slot.
3. `layoutSizingHorizontal = 'FILL'` **after** the append, and only when the slot is auto-layout —
   check `layoutMode` at runtime.

- **Full-width band** → group into `Left`, `visible = false` on `Right`, `Left` → FILL (or width
  1400). Most News/Calendar groups are already 1400 wide.
- **Two bands side by side** (e.g. news left, Facebook feed right) → `Left` + `Right` as shipped.
- **More bands than containers** → `clone()` `Body Container 2` once per extra band and
  `insertChild` it after. The scaffold is **VERTICAL auto-layout**, so the clone positions itself and
  the `Footer Container` slides down on its own — do **not** hand-set `y`. (Guard anyway: if
  `home.layoutMode === 'NONE'`, reposition every sibling below and grow the scaffold height.)
  A clone inherits the source's name — **rename the new container** (`Body Container 3`); a duplicate
  name breaks name-based re-resolution. This is a new node, so it is not the "never rename" rule.
- **Grow, don't resize.** The containers ship **FIXED at 340 / 212** and will clip. Set
  `layoutSizingVertical = 'HUG'` up the chain — `Left` → `Two Columns` → `Horizontal Section` →
  `Body Container` — and every height resolves itself.
- **Clear the column placeholder fills.** `Left` and `Right` carry their own fills (`#e0e0e0` in
  `Body Container 1`, `#ffffff` in `Body Container 2`). Setting only the container fill leaves a gray
  or white slab sitting on top of the band color. Set `fills = []` on both.

### 5. Reshape to match the reference
This is the point of the skill — **detach and modify freely**; a group is a starting shape, not a
constraint.

- **Fewer columns than the group ships** → `visible = false` on the trailing `Column N` frame, then
  widen the survivors to fill 1400.
- **More columns** → `clone()` the last `Column N` into the group's `List` frame, then re-lay-out
  every column: `w = (1400 − gap × (n − 1)) / n`, reposition at `x = i × (w + gap)`, and cascade the
  new width down into each item instance inside. *(Snow Hill needs 2 → 3 on
  `Strip List (horizontal`.)*
- **Item count per column** → hide the trailing instances, or `clone()` the last one, **before**
  writing any text. **Hide, never delete.**
- If a group is a COMPONENT instance and a structural edit throws, `detachInstance()` it first —
  a detach that throws rolls back atomically, so it is safe to retry.

### 6. Tabs
When a band is wrapped in a `Tab List`:

1. **Compose the row from the atomic component sets, not the `Tabs ` group.** `Tabs ` and
   `Tabs with background` are 606-wide COMPONENTs built on **SLOT** children (`Tab List#…`,
   `Tab Panel#…`); slots resist edits on an instance, and both ship an `Arrow` glyph a plain
   full-width tab bar doesn't have. Instead: `figma.createAutoLayout('HORIZONTAL')` named
   `Tab List`, `layoutSizingHorizontal = 'FILL'`, `fills = []`, and append one instance per tab —
   `Tab Active` (`12035:3289`) for the first, `Tab Inactive` (`12035:3291`) for the rest. Both are
   COMPONENT_SETs: pick the `Hover=False` child (fall back to `defaultVariant`) and
   `createInstance()`. Set each tab to `FILL` so they split the width evenly.
   Reach for `Tabs ` / `Tabs with background` / `Left Tabs` only when the reference actually shows
   that shape (a narrow tab card, or a vertical rail).
2. One tab per reference `Tab`, labelled from its TEXT (Snow Hill: `Meetings`, `Events`).
3. `visible = false` the `Arrow` frame in each tab unless the reference shows a caret.
4. Put the band's content group **after the row** in the same column, not inside a slot.

**Only the active tab's content exists in the reference DOM** — Snow Hill's `Events` panel is not in
the scan. Build the active tab and say so in the summary.

### 7. Write the text
Canonical recipe for every write: `getStyledTextSegments(['fontName'])` → `loadFontAsync` each →
set `characters`. When a label is property-bound, discover the key with
`Object.keys(inst.componentProperties)` and use `setProperties`.

| Target | Source |
|---|---|
| section heading — a `Section Headline` instance (`12049:3848`) at the top of the column | the band's `Heading 2` TEXT |
| calendar month / day / title / time | the item's four TEXT nodes — match the DS's own casing (`SEP`, not `Sep`) |
| news title / body / `Read On` | the item's title, summary, CTA TEXT |
| `View All` button | the band's trailing CTA TEXT (`View Full Calendar`, `View All News`) |

Truncate long summaries to the component's line budget rather than letting the card grow. Keep the
reference's own `…` truncation — that is what the live site renders.

**`Section Headline` needs three fixes every time:** it has **no component properties**, so write
`.characters` directly; it ships a `Line 19` rule and a `{secondary-text}` TEXT that most bands don't
have (`visible = false` both); and its text is **centred** with a 300-wide box, so set
`textAlignHorizontal = 'LEFT'` **and** `layoutSizingHorizontal = 'FILL'` on the TEXT node — the align
alone leaves the heading floating mid-band. Set `textCase = 'UPPER'` when the reference renders the
heading uppercase (that is CSS `text-transform`, so the source string stays mixed-case).

**Clear the DS hover styling.** Several groups ship one item in a `(hover)` state whose title and
CTA carry an underline the reference doesn't have — set `textDecoration = 'NONE'`.
**`textDecoration` needs the same font load as `characters`** (see Gotchas).

**Never rename layers** — text content and variant props only.

### 8. Colors
The cloned groups arrive carrying the template's **red placeholder `#cc0020`**: the `View All`
button fill, the `Rectangle 1846` / `Rectangle 1755` title underlines, and the active-tab fill.
Sweep for it rather than hunting node by node — match any SOLID fill/stroke with
`r > 0.45 && g < 0.35 && b < 0.35`. (Snow Hill: 16 nodes across three bands.)

1. **Sample** the reference band's background and its accents from the `Screenshot`.
2. **Snap** each to the nearest hex in the file's ` - Template Specifications` Color Palette — the
   `/d10-pr-colors` output. A genuine neutral (white band, near-black body text) **stays neutral**.
3. Set the `Body Container` fill to the snapped band color. The container ships **empty**, so a
   white band must be set to white explicitly.
4. Repaint every red placeholder to the snapped brand hex.
5. A **light brand tint** the reference uses (Snow Hill's `#e6edf2` item cards, `#d3e3ed` inactive
   tab, `#92d4dd` caption bar) is neither a ramp hex nor a neutral — **keep the sampled tint**.
   Snapping it to the nearest palette entry would drop the hue and read as gray.
6. **Verify WCAG AA (≥ 4.5:1)** on every pair: heading-on-band, body-on-card, View-All-label-on-fill,
   active-tab-label-on-fill. Report each ratio; darken or lighten within the brand ramp if borderline.

### 9. Images stay placeholders
Do not export or set images — news thumbnails, photo tiles and the Facebook feed keep their DS
placeholders. The user swaps them manually.

**One exception: make an invisible placeholder visible.** `GB Photo Button`'s `Place Image Here`
RECTANGLE ships with **no fill**, so on a colored band the tile renders as nothing but its caption
bar. Give it a neutral placeholder fill (Snow Hill: `#d6d6d6`, the palette's light neutral) so the
tile reads. That is still a placeholder, not an image.

### 10. Verify
Screenshot the filled body region and compare band-by-band with the reference `Article`:
- same band **order and count**,
- the stated group per band, at the reference's **column count**,
- real event dates / titles / times and real news headlines in place, deduped,
- spare items and columns **hidden, not deleted**,
- band backgrounds snapped to the palette, red placeholders gone,
- every contrast pair at **AA ≥ 4.5:1**,
- footer and side GB repositioned correctly if containers were cloned.

**Report:** the band list with the group chosen for each, columns added/removed, items hidden/cloned,
text written, sampled → snapped hexes with contrast ratios, and **every band reported-not-built**.

---

## Gotchas
- **Load `/figma-use` before every `use_figma` call.** `use_figma` is **atomic** — a throw rolls the
  whole script back. One logical step per call: place → reshape → text → colors.
- **Never `get_metadata` the whole `References` section** — 206 k chars at Snow Hill, a hard
  token-cap failure. Drill to `Article`, then one band at a time.
- **Carousel dedupe.** `Placeholder for List Item - slide N` stubs are empty; real
  `List Item - slide N` nodes repeat. Key by the slide number in the layer name, **never by x**.
- **`Strip List (horizontal`** really is missing its closing paren. Match the literal layer name.
  `Tabs ` carries a trailing space. Do not "fix" either.
- **Some bands don't decompose** — Snow Hill's "Find an Adventure" scans with zero children. Read
  those off the `Screenshot`, the way `/d10-pr-gbs` reads GB icons.
- **Groups are FRAMEs; tabs / feed / section-headline / vertical-list are COMPONENTs.** Inspect
  `type` before `clone()` vs `createInstance()`.
- **The scaffold is VERTICAL auto-layout** — a cloned Body Container positions itself and pushes the
  footer down. Don't hand-set `y`. Do rename the clone; it inherits the source's name.
- **Containers ship FIXED at 340 / 212** — set `layoutSizingVertical = 'HUG'` up the chain
  (`Left` → `Two Columns` → `Horizontal Section` → `Body Container`) rather than resizing.
- **`Left` and `Right` carry their own placeholder fills** (`#e0e0e0` / `#ffffff`). Clear them, or a
  slab covers the band color you just set on the container.
- **`textDecoration` needs a font load too.** `set_textDecoration: Cannot write to node with unloaded
  font` — the canonical recipe covers every property on a text node, not just `characters`. The whole
  script rolls back, so load fonts before the decoration sweep.
- **`Tabs `/`Tabs with background` are SLOT-based, 606 wide, and carry arrow glyphs** — compose a
  full-width tab bar from the `Tab Active` / `Tab Inactive` COMPONENT_SETs instead. See §6.
- **`Section Headline` centres its text in a 300-wide box** — `textAlignHorizontal='LEFT'` alone is
  not enough; the TEXT node also needs `layoutSizingHorizontal='FILL'`.
- **`GB Photo Button`'s image placeholder has no fill** — invisible on a colored band. See §9.
- **A DS group may ship one item in a `(hover)` state** — clear its underline.
- **Calendar reference order is row-major; DS columns run vertically.** Item `i` goes to
  column `i % nCols`, row `i / nCols` — not straight down column 1.
- **The container fill ships empty**, so a white reference band must be set white explicitly.
- **Re-resolve nodes by layer name every run.** IDs differ per customer file; the ones here are
  Snow Hill's.
- **Never read a node's properties after mutating it in the same script** — a write to a node nested
  inside an instance re-materializes the subtree and kills the reference. Cache every name/id you
  need into plain values **before** the first write.
- **`instance.children` omits invisible children** — a hidden item is hidden, not deleted. Confirm
  against the main component's child list.
- **Fills are `{r,g,b}` 0–1, no alpha** — clone the fills array, never mutate in place; assign a
  fresh unbound SOLID paint to defeat bound color variables.
- **`layoutSizingHorizontal/Vertical='FILL'` only after `appendChild`**, and only into auto-layout.
- **Hide, never delete.** **Never rename layers.**
- **Fonts:** load the node's *current* fonts before any text edit. The template default is
  `Open Sans`; some seed copies carry **Arial → Arimo** substitutions — read
  `getStyledTextSegments(['fontName'])` rather than assuming, and verify style strings with
  `listAvailableFontsAsync` if a load fails.
- **` - Interior` is out of scope** — unlike every sibling skill, DS Body touches one scaffold only.
- Run **`/d10-pr-colors` first** (or confirm the brand colors are set) so the Template Specifications
  palette holds the real hexes to snap against.
- Band-classification and group-choice heuristics overlap **the full-homepage build §2a** — keep the two in
  sync if either changes.
