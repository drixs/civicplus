---
name: d10-pr-footer
description: Rebuild the footer of a CivicPlus Customer Brand Template Figma file from the site's own "References" section. Reads the References home page, interior page, and screenshot; picks the closest-matching group from the "Footer Groups" DS section (Columns / Centered / Logo-left / Stacked-with-right-logo); replaces the contents of the `Footer Container` in BOTH the ` - Homepage` and ` - Interior` scaffolds; fills the address, phone, footer links and utility links from the reference (stripping pipe separators, hiding spare rows); shows only the social platforms the site actually uses — including a floating side social rail — in the white variant on a dark footer, hiding the whole container when the site has none; and sets the footer background by sampling the reference footer band and snapping it to the file's Template Specifications palette, with the CP Byline bar one step darker. Never touches the Footer Logo. Trigger with /d10-pr-footer or when the user gives a Customer Brand Template file key and asks to build/recreate/populate the footer.
---

# DS Footer — Footer Recreation from the References Section

Recreate a gov't site's **footer** inside the ` - Homepage` **and** ` - Interior` scaffolds of a CivicPlus **Customer Brand Template** file, using the file's own **`Footer Groups`** design-system section. Scope is the footer only — the footer-focused counterpart to `/d10-pr-header`.

**Decisions baked in (standing asks):**
- **Never touch the Footer Logo / Site ID.** Leave the placeholder exactly as-is; the user swaps it manually.
- **Both scaffolds get the same footer** — ` - Homepage` and ` - Interior`.
- **Placement = replace the container contents.** Clone the chosen group into `Footer Container`, then `visible = false` the scaffold's placeholder `Main` **and** the scaffold's own `CP Byline` (the group brings its own). **Hide, never delete.**
- **Socials include a page-wide rail.** A floating side social rail counts as the site's social set and is mirrored into the footer — report that the icons came from off-band.
- **Footer background = sample, then snap to brand.** Sample the reference footer band's fill, then snap to the nearest hex in the file's ` - Template Specifications` Color Palette.

Use the official `figma` MCP (`get_metadata`, `get_screenshot`) for reads and `use_figma` for writes. **Load `/figma-use` before any `use_figma` call.** Colors are `{r,g,b}`, 0–1, no alpha.

---

## Inputs the user provides
- **File key** of the Customer Brand Template.
- Nothing else is required — the **`References` section inside the file** is the source of truth. Ask for it only if the file has no `References` section.

---

## The `References` section (verified — MD Town of Snow Hill `5jYXsPRXjLU2aPsGLpRUxB`, section `20001:5204`)

Three siblings — same anatomy `/d10-pr-header` documents:

| Sibling | What it is |
|---|---|
| `Home Page \| <Site>` | the scanned home page — a **decomposed node tree**, not a flat image |
| `Interior Page - … \| <Site>` | same, for an interior page |
| `Screenshot` | a flat full-page image of the live site |

> **This is the opposite of the full-homepage build's assumption.** The reference frames decompose into real nodes, so the address, phone and link labels come out as actual TEXT — read them as nodes, and use the `Screenshot` only for color and for identifying unnamed icon images.

**Reference footer shape** (scanned DOM — Snow Hill `20001:5212`, the `Footer` frame at the bottom of the home page frame):

```
Footer
└─ Container
   ├─ Container → Link → Image (<Site> Logo)          ← the site logo (ignore; out of scope)
   ├─ Container  (y far off-band)                      ← FLOATING SIDE SOCIAL RAIL — see §5
   │   └─ Container → Link → Image  × N
   ├─ Container → Container → Paragraph → TEXT × N     ← ADDRESS / PHONE block
   ├─ List Item → Link → TEXT   +  Text:margin         ← a footer link, plus its "|" separator frame
   ├─ Link → TEXT                                      ← a bare footer link
   ├─ Container → Container → TEXT                     ← inline "Government Websites by CivicPlus®"
   └─ Navigation - Utility Links Menu → Link → TEXT    ← utility links (Staff Login, …)
```

Snow Hill reads out as: logo left · `103 Bank Street` / `Snow Hill, Maryland 21863` / `410-632-2080` centered · links `Contact Directory | FAQS | Forms | Town Hall Hours` · right column the CivicPlus byline + `Staff Login`. Its social rail sits at **y ≈ −3438** — inside the `Footer` subtree but nowhere near the footer band.

---

## The `Footer Groups` DS section (verified — Snow Hill `12002:1433`, on the Design System Components page)

| Group | Shape | Socials |
|---|---|---|
| `Footer Column Group` | `Footer Columns` → `Columns` = a Logo+Socials column, 3× `Footer Column Content`, 1× `Footer Social Column Content` | Logo column `Social Icons` + a Follow-Us column |
| `Footer Centered Group` | logo centered on top, `Contact` row (5 TEXT), `Links` row (5 TEXT) | `Social Icons` instance |
| `Footer Centered Contet with Socials + Site Links + CP Byline below` | logo **left** + `Contact & Quick Links` right (`Contact` 4 TEXT over `Links` 5 TEXT) | **none in the band** — they live in its `CP Byline` variant (see below) |
| `Footer Stacked Content with border between + Rightside Logo` | pipe-separated `Contact` row, `Site Links` row, logo **right** | `Social Icons White`, shipped hidden |

Every group = **one content frame + its own `CP Byline` instance**.

`Footer Column Content` = `Header text` (a plain **TEXT** node + a rule `Rectangle`) + `Body` (a FRAME of N `Link` TEXT rows).
`Footer Social Column Content` ships exactly **6** platform rows: Facebook · Instagram · YouTube · Nextdoor · LinkedIn · X.

**Targets** — both scaffolds ship an identical **empty** `Footer Container`:

| Scaffold | `Footer Container` | its `Main` | empty `Columns` | its own `CP Byline` |
|---|---|---|---|---|
| ` - Homepage` (`10001:15262`) | `12725:4014` | `12725:3961` | `12725:3962` | `14005:6839` |
| ` - Interior` (`12716:6358`) | `14005:6875` | `14005:6876` | `14005:6877` | `14005:6878` |

> **All node IDs above are Snow-Hill-specific.** The template is copied per customer — **re-resolve every node by layer name each run** via `get_metadata`; never trust a cached ID.

---

## Workflow

### 1. Read the references
Resolve the `References` section by name. Then:
- `get_metadata` the `Footer` subtree on **both** the home and interior reference frames and read the address / links as nodes.
- `get_screenshot` the `Screenshot` rect and the footer band (bump `maxDimension` ~1600 — the footer is a thin strip of a very tall frame).

Confirm the two footers match. If they differ, follow the **home page**, and report the difference.

Group the reference's TEXT nodes into rows/columns by **`absoluteTransform` x/y** — the scanned DOM order does not match the visual order.

### 2. Choose the footer group (from the reference)
State the group **by name** before placing it:

- multiple labeled link **columns** (Contact Us / Quick Links / Site Links) → **`Footer Column Group`**
- logo **centered on top**, contact + links stacked beneath → **`Footer Centered Group`**
- logo **left**, contact + links block to its right → **`Footer Centered Contet with Socials + Site Links + CP Byline below`** *(Snow Hill's match)*
- one pipe-separated contact row + a links row, logo **right** → **`Footer Stacked Content with border between + Rightside Logo`**

**Trap — where the socials actually are:** the third group's *band* ships no socials. They come from its `CP Byline`, which is not the plain byline the other groups use: `CP Byline` is a **COMPONENT_SET** with a `Logo Color` property whose options are `White` / `Black` / `Color` / **`Socials + Site Links + Gov Websites`**. That last variant is a full right-hand row — a `Socials` frame (a `Social Icons` instance), a `Links` frame (5 site-link TEXTs: Home / Site Map / Accessibility (hover) / Copyright Notices / Privacy Policy), and the `Gov Websites` byline. So for this group, socials and site links are **byline** content, and the band's `Links` row holds the *footer* links. Check `Logo Color` before assuming a group has nowhere to put socials.

### 3. Place the group
For ` - Homepage` first, then repeat **identically** for ` - Interior`:
1. Resolve the chosen group; inspect its `type` — `clone()` a FRAME, `createInstance()` a COMPONENT/COMPONENT_SET.
2. `footerContainer.appendChild(clone)`.
3. **Runtime check — `Footer Container` may not be auto-layout.** If it is, `layoutSizingHorizontal = 'FILL'` **after** append. If it is not, set `x = 0, y = 0` and resize the container to the clone's height (Snow Hill's container is 346 tall; the groups run 266–372).
4. `visible = false` on the scaffold's placeholder `Main` **and** on the scaffold's own `CP Byline` — the group carries its own byline, and leaving both gives a duplicate bar.

### 4. Populate the text
Text content only — **never rename layers**. Canonical recipe for every write: `getStyledTextSegments(['fontName'])` → `loadFontAsync` each → set `characters`.

- **Address / phone** ← the reference's contact `Paragraph` TEXTs, one per row, in y order.
- **Links** ← the reference's footer links in x/y order. **Strip the separators:** `Text:margin` frames are the rendered `|`, and a label may have one baked in (Snow Hill's `FAQS |` → `FAQS`).
- **Utility links** (`Navigation - Utility Links Menu` → `Staff Login`) → fold into the `Links` / `Site Links` row.
- **Drop the inline `Government Websites by CivicPlus®`** — the DS `CP Byline` bar already carries it. Report the drop.
- **Column headers** (`Footer Column Content` → `Header text` → `Header`) are **plain TEXT** with the literal default `{header-text}` — set `.characters` directly, *not* `setProperties`. Retitle a header when the source column isn't links (a base "Office Hours" block goes in the Quick Links column under a rewritten header).
- Some nested labels are **property-bound** instead: discover with `Object.keys(inst.componentProperties)` and use `setProperties` when a direct `.characters` write throws.

**Hiding spare rows — the one that bites:**
- Set `visible = false` on the **leaf TEXT** only. **Do not walk up to a container** — a row's parent is the `Body` frame, so a walk-up hides the ENTIRE body and every link vanishes.
- Recover a wrecked column with `col.resetOverrides()`, then re-fill (reset also blanks the Header back to `{header-text}` — re-set it).

**Overflow** (more source links than the default slots): the footer group is a FRAME, so `detachInstance()` the column, `clone()` the last `Body` `Link` TEXT, `appendChild` into `Body` (vertical auto-layout flows it), load the font, set characters. A detach that throws rolls back atomically — safe to retry.

### 5. Social icons
Detect the site's platforms from the reference: the footer band **first**, then **any floating side rail** — an off-band icon cluster still counts as the site's social set (standing decision). Rail icons are unnamed `Image` nodes, so **identify the platforms visually from the `Screenshot`**, and state in the summary that they were sourced off-band.

- **None anywhere** → `visible = false` on the **whole `Social Icons` instance / Follow-Us column** — hide the container, not the icons one at a time.
- **Some** → show only those; hide the rest of the shipped 6 (Facebook · Instagram · YouTube · Nextdoor · LinkedIn · X). Hide in **both** places when the group has both a `Social Icons` row and a Follow-Us column.
- **A platform not in the 6** → **report it to the user; do not fabricate an icon.**

**Color follows the footer background:**
- **Dark footer → white.** **Each individual platform icon is its own COMPONENT_SET with a `Color` variant** — that is the correct lever, not vector-fill overrides. Verified options: Facebook `Color=White`, Instagram `Color=White`, YouTube `Default=False, Color=White`. Resolve the variant off `icon.getMainComponentAsync()` → `.parent` (the set) → the child whose name matches, then `resetOverrides()` and `swapComponent(target)`.
- Fill-overriding the vectors **does not work** for every platform: Instagram's glyph is built from gradient + IMAGE paints and YouTube's red lives in the variant, not in any descendant `fills`. Painting descendants white turns Facebook white and leaves the other two brand-colored.
- A whole-row `Social Icons White` component (6 platforms) also exists as a coarser fallback.
- **Light footer → default / full color.**

Verify the icons read against the footer background.

### 6. Colors
1. **Sample** the reference footer band's fill (from the scan, or read it off the `Screenshot`).
2. **Snap** it to the nearest hex in the file's ` - Template Specifications` Color Palette — the `/d10-pr-colors` output. Set the group's footer frame background to the snapped hex.
3. **Clear the group's own inner card fill.** The `Footer Columns` / `Footer Centered` inner frame ships **white** — recoloring only the outer container leaves white text on a white card (invisible). Set `fills = []` or the footer color on that inner frame too.
4. **Text fills → white** on a dark footer; **red placeholder header underlines → the brand accent.**
5. **CP Byline bar = footer bg × ≈ 0.8** — same hue, one step darker. Verify white byline text at **WCAG AA ≥ 4.5:1**; darken further if borderline.
6. Pick the **CP byline logo** variant (White / Black / Color) that reads on the byline bar; hide the other two.

### 7. Do not touch the Footer Logo
Leave the `Footer Logo` frame and its placeholder **exactly as placed**. No resize, no recolor, no image swap. The user handles it manually.

### 8. Verify
Screenshot both filled `Footer Container`s and compare against the reference footer:
- same group variant, same visual arrangement,
- real address / phone / links in place, spare rows hidden (not deleted), separators stripped,
- correct social icons shown in the right color — or the container hidden entirely,
- footer bg snapped to a palette hex, byline bar one step darker, byline text at AA,
- **Footer Logo untouched**, exactly one `CP Byline` visible.

Report: chosen group, text written, rows hidden/added, socials shown **and where they were sourced from**, footer + byline hexes, and anything dropped or unsupported.

---

## Gotchas
- **Load `/figma-use` before every `use_figma` call.** `use_figma` is **atomic** — a throw rolls the whole script back. One logical step per call: place → text → socials → colors.
- **Re-resolve nodes by layer name every run.** IDs differ per customer file; the ones in this doc are Snow Hill's.
- **Reference frames are node trees, not flat images** — the opposite of the full-homepage build's mockups. Read address/links as TEXT; use the `Screenshot` for color and for unnamed icon images.
- **Sort by `absoluteTransform`, not DOM order** — the scan's child order does not match the rendered layout.
- **A `Footer` subtree can contain off-band content** (Snow Hill's social rail at y ≈ −3438). Check y against the footer band before treating something as footer content — but per the standing decision, a social rail still supplies the social set.
- **Hide the leaf TEXT, never its container.** Walking up drops the whole `Body`. `resetOverrides()` recovers, and re-blanks the Header.
- **Two CP Bylines.** The scaffold has one and the group brings one — hide the scaffold's.
- **The group's inner frame has its own white fill.** Clear it before recoloring text on a dark footer.
- **Group 3 ships no socials** despite its name.
- **Never read a node's properties after mutating it in the same script.** `node.visible = false` then `node.name` throws `in get_name: The node with id "…" does not exist` — a write to a node nested inside an instance re-materializes that subtree and kills the reference. **Cache every name/id you need into plain values BEFORE the first write**, then mutate. This masquerades as a `swapComponent` bug; it is not.
- **`instance.children` omits invisible children.** After hiding a platform the icon disappears from the list — that is hidden, not deleted. Confirm via the *main* component's child list and the instance's width (Snow Hill: 168 → 120 when the 4th icon went hidden).
- **A broken variant set breaks `componentProperties`.** Instagram's set carries a malformed variant (`Instagram Color`, no `Prop=Value`), so reading `icon.componentProperties` throws `Component set for node has existing errors`. Wrap every such read in try/catch and fall back to `swapComponent`.
- **Fills are `{r,g,b}` 0–1, no alpha** — clone the fills array, never mutate in place.
- **`layoutSizingHorizontal/Vertical='FILL'` only after `appendChild`**, and only when the parent is auto-layout.
- **Never rename layers.** Text content and variant props only.
- **Fonts:** load the node's *current* fonts before any text edit. The template default is `Open Sans`; some seed copies carry **Arial → Arimo** substitutions — read `getStyledTextSegments(['fontName'])` rather than assuming, and verify style strings with `listAvailableFontsAsync` if a load fails.
- **Do both scaffolds.** It's easy to fill ` - Homepage` and forget ` - Interior`.
- **Never touch the Footer Logo.**
- Run **`/d10-pr-colors` first** (or confirm the brand colors are already set) so the Template Specifications palette holds the real hexes to snap against.
- Footer-variant selection rules are shared with **the full-homepage build §2a** and the placement conventions with **`/d10-pr-header`** — keep the three in sync if any changes.
