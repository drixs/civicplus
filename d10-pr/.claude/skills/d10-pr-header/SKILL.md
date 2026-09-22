---
name: d10-pr-header
description: Rebuild the top header/navbar of a CivicPlus Customer Brand Template Figma file from the site's own "References" section. Reads the References home page, interior page, and screenshot; decides **one-tier vs two-tier** (and the nav sub-variant); places the matching group from the "Header Groups" DS section into the empty `Header` slot of BOTH the ` - Homepage` and ` - Interior` scaffolds; rewrites the Nav Menu Item texts from the reference's top-level nav (hiding spare items, duplicating the last item when the site has more); recolors the nav items' red `#cc0020` **hover** state to the brand (fill or underline stroke on the nav-item component set); reproduces the reference's utility text links (`Contact Us`, `Home`, `Staff Login`) beside the search bar as `Nav Item Text Underline` instances; shows only the social icons the site actually uses (hiding the whole container when it has none) in white on a dark header or charcoal on a light one; and recolors the **background of the search icon's hover state** (the `Search/Hover` variant's circle fill) to the header's accent. Never touches the Logo / Site ID — the user swaps that manually. Trigger with /d10-pr-header or when the user gives a Customer Brand Template file key and asks to build/recreate the header or navbar.
---

# DS Header — Header / Top Nav Recreation from the References Section

Recreate a gov't site's **top header** inside the ` - Homepage` **and** ` - Interior` scaffolds of a CivicPlus **Customer Brand Template** file, using the file's own **`Header Groups`** design-system section. Scope is the header only — this is the header-focused counterpart to the full-homepage build.

**Decisions baked in (standing asks):**
- **Never touch the Logo / Site ID.** Leave the placeholder exactly as-is; the user swaps it manually.
- **Both scaffolds get the same header** — ` - Homepage` and ` - Interior`.
- **Nav sub-variant is inferred from the reference** (see §2), not defaulted.
- **Sub-captions are dropped** — primary label only; report every dropped one.
- **Social icon color:** dark header → **white**; light header → **neutral charcoal/black** (`#000000`/`#383838`), *not* the brand hue.
- **Never recolor the `Create a Website Account` banner** (the account/sign-in strip above the header) or the **`Website sign in ADA Check`** block. Out of scope — see §7.

Use the official `figma` MCP (`get_metadata`, `get_screenshot`) for reads and `use_figma` for writes. **Load `/figma-use` before any `use_figma` call.** Colors are `{r,g,b}`, 0–1, no alpha.

---

## Inputs the user provides
- **File key** of the Customer Brand Template.
- Nothing else is required — the **`References` section inside the file** is the source of truth. Ask for it only if the file has no `References` section.

---

## The `References` section (verified — MD Town of Snow Hill `5jYXsPRXjLU2aPsGLpRUxB`, section `20001:5204`)

Three siblings:

| Sibling | What it is |
|---|---|
| `Home Page \| <Site>` | the scanned home page — a **decomposed node tree**, not a flat image |
| `Interior Page - … \| <Site>` | same, for an interior page |
| `Screenshot` | a flat full-page image of the live site |

> **This is the opposite of the full-homepage build's assumption.** These reference frames decompose into real nodes, so nav labels come out as actual TEXT — read them as nodes first, and use the `Screenshot` only for color/visual judgement.

**Reference header shape** (scanned DOM, `Header` frame appears on both the home and interior frames):

```
Header
├─ Container → Link → … → Image            ← the site logo (ignore; Site ID is out of scope)
├─ Container → List                        ← MAIN NAV
│   └─ List Item × N
│        ├─ Button → Text → TEXT           ← the top-level nav label
│        └─ Container → …                  ← its mega-menu (ignore)
├─ List Item / Link → [icon] + TEXT        ← UTILITY LINK ("Contact Us") — §5b, sits in the search row
└─ Form → … Text Input / Submit Button     ← the search bar
```

Two shapes seen in the wild:
- **Snow Hill** (`20001:6099`, mirrored at `20001:6522`): one-tier, 4 nav labels — Government · Residents · Business · How Do I… — **no social icons**, one search `Form`.
- **Manchester** (`iaVQSHTga2eAPuj0pAa40P`, `49003:1116`): two-tier — logo row, a **utility `List`** (Home / Contact Us, icon+text `Link`s), then the nav `List` of 3 `List Item`s, plus a `Form`.
- **Walsenburg** (`PjxUmmwVgQrvRCzntl5FlG`, `22003:2933`): two-tier — logo `Link`, an icon-only `Link` (x898), a **`Contact Us` utility `List Item`** (x945, icon + TEXT), the nav `List` of 3 (x1023), and the search `Form` `Container` (x1276). Utility link **left of** the search → §5b.

---

## The `Header Groups` DS section (verified — Snow Hill `12002:2014`, on the Design System Components page)

| Group | Nav item instance name | Count |
|---|---|---|
| `Header: One Tier, Menu Animated Underline` | `Nav Item Graphic Underline` | 5 |
| `Header: One Tier, Menu Background Change` | `Nav Item Background Change` | 5 |
| `Header: Two Tier, One Color, Menu Animated Underline` | `Nav Item Graphic Underline` (under `Frame 10227 > Main Nav`) | 5 |
| `Header: Two Tier, Two Color, Menu Background Change` | `Nav Item Background Change` (under `Main Nav`) | 5 |
| `Separate Search/Social One Color` / `… Two Color` | — (search + social only) | — |

Every group carries **`Site ID`**, **`Main Nav`**, **`Search/Social`** (a `Social Icons` instance + a `Search` instance). Two-tier nests `Site ID` + `Search/Social` inside a `Top` frame with `Main Nav` below it.

**`Social Icons` ships a fixed set of 6, full-color:** Facebook · Instagram · YouTube · Nextdoor · LinkedIn · X.

**`Header Components` section** ships exactly five: `Nav Item Background Change`, `Nav Item Text Underline`, `Nav Item Graphic Underline`, `Search Button`, `Search`. There is **no dedicated utility-link component** — `Nav Item Text Underline` is the stand-in (§5b). `Social Components` ships `Social Icons` in three color builds: default (brand-color), `Social Icons Black`, `Social Icons White`.

**Targets** — both scaffolds ship an identical **empty** `Header` slot with `Site ID` / `Main Nav` / `Search/Social` children:
`- Homepage` → `Header` (Snow Hill `10001:15263`) · `- Interior` → `Header` (`12716:6359`).

> **All node IDs above are Snow-Hill-specific.** The template is copied per customer — **re-resolve every node by layer name each run** via `get_metadata`; never trust a cached ID.

---

## Workflow

### 1. Read the references
Resolve the `References` section by name. Then:
- `get_screenshot` the `Screenshot` rect and the top band of the home + interior page frames (bump `maxDimension` ~1600 — the header is a thin strip of a very tall frame).
- `get_metadata` the reference `Header` subtree on **both** the home and interior frames and read the nav `List` as nodes.

Confirm the two headers match. If they differ, follow the **home page**, and report the difference.

### 2. Decide the header variant (from the reference)

**Tier:**
- **One Tier** — Site ID, nav and search/social all sit on a **single row**.
- **Two Tier** — nav sits on a **separate band below** the logo row (Manchester).
  - **Two Color** — the nav band is a **distinct color block** against the logo row.
  - **One Color** — the nav band continues the logo row's background.

**Nav sub-variant (infer, don't default):**
- Nav label sits on a **colored band/pill** (Snow Hill's teal "How Do I…" block) → **Menu Background Change**.
- Plain text nav, underline or nothing on hover → **Menu Animated Underline**.

> The template's own note: *the "menu background change" options are a little hacky* — after real labels are in, hand-adjust menu-item padding, or set the items to **FILL** instead of hug when the labels are close in length. (Same rule as the full-homepage build §2a.)

State the chosen group by name before placing it.

### 3. Place the group into the `Header` slot
For ` - Homepage` first, then repeat **identically** for ` - Interior`:
1. Resolve the chosen `Header Groups` group; inspect its `type` — `clone()` a FRAME, `createInstance()` a COMPONENT/COMPONENT_SET.
2. `slot.appendChild(instance)` into the scaffold's `Header`.
3. `layoutSizingHorizontal = 'FILL'` **after** append (the scaffold containers are auto-layout).

### 4. Nav items
Extract the top-level labels from `List > List Item > Button > Text > TEXT`, **in x order**.
- **Concatenate split text nodes** — a single label can be two sibling `Text` frames (Snow Hill's "How Do I…" = `How` + `Do I…`).
- **Drop sub-captions** — Magnolia's `ABOUT` / *Our Community* becomes `About`. **List every dropped sub-caption in the run summary.**
- **Keep the utility list out of Main Nav** — Manchester's / Walsenburg's `Home` · `Contact Us` icon+text `Link`s are **utility links, not main nav**. They don't belong in `Main Nav` — they go **beside the search bar**; see §5b.

Then fit the count to the component's **5** nav item slots:
- **Fewer than 5** → set `visible = false` on the **trailing** `Nav Item …` instances. **Hide, never delete.**
- **More than 5** → `clone()` the **last** nav item instance (append into the same `Main Nav`) until the counts match, *before* writing any text.

Write each label through the instance's **TEXT component property** — but **read the key, never hardcode it**: it differs per nav-item family (`Header-Text#432:0` on Background Change, `Header-Text#465:1` on Graphic Underline, `Header-Text#680:4` on Text Underline). Get it from `inst.componentProperties` / the set's `componentPropertyDefinitions`, then `inst.setProperties({[key]: label})` with the label font loaded first (`getStyledTextSegments(['fontName'])` → `loadFontAsync`). **Never rename layers**; text content only.

### 4b. Nav item HOVER colors — recolor the red placeholders
The placed nav items ship with the template's **red `#cc0020` hover**. It does **not** live on the instances you just placed — it is on the **nav-item `COMPONENT_SET`'s hover variant**, on the Design System Components page. Recolor it after choosing the group, or the header keeps a red hover under a branded site.

Each family stores the hover color somewhere different, and names its variant property differently:

| Component set | Hover variant prop | Where the red lives |
|---|---|---|
| `Nav Item Background Change` | `hover` = `True` | the hover variant's **root FILL** (`#cc0020`); its label is `#ffffff` |
| `Nav Item Graphic Underline` | `Hover-line` = `True` | the `Line 21` **STROKE** (`#cc0020`) — present in **both** variants (the False one is zero-width) |
| `Nav Item Text Underline` | `Hover` | no color placeholder — labels are `#222222` in both variants |

- **Match the brand, after `/d10-pr-colors`.** Take the exact hex from the ` - Template Specifications` **Color Palette** (brand bright for the underline stroke and the hover background) so the header agrees with the rest of the file. If the reference nav shows a **colored pill** behind a nav item (Snow Hill's teal "How Do I…"), use that pill's sampled color — it *is* the site's nav hover.
- **Recolor the set you actually placed**, and any other nav-item set still holding `#cc0020` — otherwise switching families later resurfaces the red.
- **Strokes, not fills, on the underline family** — clone the strokes array the same way you clone fills, and do **both** variants so the zero-width default matches.
- **Contrast:** the Background Change hover puts a **white label on the new fill** — verify **≥ 4.5:1** (`#34767f` → 5.20:1 ✓). If the brand bright is too light for white, use the brand dark instead and say so.

> Same shared-component caveat as the search hover: you are editing a variant, so every nav item in the file follows. That is the point — an instance renders one variant at a time.

### 5. Social icons
Detect which platforms the reference **header** shows (icon `Image`/`Link` nodes in the scan; fall back to reading the `Screenshot` visually when the scan yields no names).
- **None** (Snow Hill) → set `visible = false` on the **whole `Social Icons` instance** — hide the container, not the icons one by one.
- **Some** (Magnolia = Facebook only) → show only those; `visible = false` on the rest of the 6.
- A platform **not** in the shipped 6 → **report it to the user; do not fabricate an icon.**

**Color** — the icons ship full-color; recolor them monochrome to suit the header background:
- **Dark header background → white.**
- **Light header background → neutral charcoal/black** (`#000000` / `#383838`). Not the brand hue.

Use a color/style **variant property** if the `Social Icons` component exposes one (discover via `instance.componentProperties`); otherwise override the icon vectors' fills (clone the fills array). Verify the icons read against the header background.

### 5b. Utility text links beside the search bar
Many reference headers carry one or two **short text links next to the search** — `Contact Us`, `Home`, `Staff Login`, `Translate`. They are part of the header and **must be reproduced**; they are simply not nav items.

**Spot them in the reference.** They sit *outside* the main nav `List`, in the search row — a `List Item` (or bare `Link`) holding an optional small icon plus a TEXT, positioned near the `Form`. Walsenburg (`22003:2933`) is the canonical shape: an icon-only `Link` at x898, then a `List Item` at x945 = icon + **`Contact Us`** TEXT, with the search `Form` `Container` at x1276 — so the utility link sits **left of the search**. Read their **x order** and their side relative to the `Form`; reproduce both.

**Build them from `Nav Item Text Underline`.** The `Header Components` section ships no dedicated utility-link component — the right stand-in is **`Nav Item Text Underline`** (`COMPONENT_SET`, variant prop `Hover`, text prop `Header-Text#680:4`, plain `#222222` label, underline on hover). Instantiate its `Hover=False` variant per link.

1. `createInstance()` the `Hover=False` variant.
2. Append into the **`Search/Social`** frame (the same auto-layout that holds `Social Icons` + `Search`), then **`insertChild` at the index that matches the reference's left/right order** — before the `Search` instance when the reference puts the text left of the search, after it when right.
3. Set the label with `inst.setProperties({'Header-Text#680:4': 'Contact Us'})` — read the key off the instance rather than trusting this doc, and load the font first.
4. Set `layoutSizingHorizontal = 'HUG'` **after** append so the pill doesn't stretch.

**Rules**
- **Text only.** The reference's little glyph next to the label (envelope, house) has **no component in `Header Components`** — drop it and **report it**; don't fabricate one. If the glyph is a *social* platform, it belongs in `Social Icons` (§5) instead.
- **Match the label text verbatim** from the reference TEXT node, including case.
- **Two links max** in practice — if the reference has more than two, place them all and flag the crowding; the `Search/Social` frame hugs, so a long row can push the search out of the header width. Check the header screenshot afterwards.
- **Color follows the header**, same rule as the social icons: dark header → white label; light header → the component's default `#222222`. The underline-on-hover picks up whatever `/d10-pr-colors` set (see §4b).
- If the reference has **no** text beside the search, add none — this section is a no-op.

### 6. Search bar — recolor the search icon's HOVER BACKGROUND
The **only** search change is the **background color of the search icon's hover state** — the filled circle behind the magnifier, not the glyph.

**What to change.** Inside the `Search` instance sits a `Search Button` instance whose main component belongs to a **component set** with a `Property 1` variant: `Search/Default` | `Search/Hover`. The color lives on the **`Search/Hover` variant's own root fill** — that root frame *is* the circle background, and it ships as the red placeholder `#cc0020`. Set that root fill to the accent:

```js
const hover = <the Search/Hover variant COMPONENT>;
const fills = JSON.parse(JSON.stringify(hover.fills));
fills[0].color = ACCENT;            // {r,g,b} 0-1
hover.fills = fills;
```

- **Discover the variant at runtime** — from the `Search Button` instance: `getMainComponentAsync()` → its parent `COMPONENT_SET` → the child whose name matches `/Hover/`. Fall back to the red-filled node inside the instance's subtree. Never hardcode a node id or a child path.
- **The circle background is the target, the glyph is not.** The hover glyph (`Path 6489`) is `#ffffff` and **stays white**; the `Search/Default` variant (white bg, `#222222` glyph) is untouched.
- Pick the **accent from the reference header** — the accent color used in the header itself (Snow Hill teal `#34767f`). **Ignore the top alert/announcement strip** (same exclusion as `/d10-pr-colors`). If `/d10-pr-colors` already ran, prefer the exact bright hex from the Template Specifications palette so the header agrees with the rest of the file.
- Leave the field background, border, placeholder text and the default icon color alone.
- Verify the **white glyph on the new hover background** passes **WCAG AA (≥ 4.5:1)**; darken the accent if borderline. (`#34767f` → 5.20:1 ✓)

> **This edit is file-wide by design.** You are recoloring a shared component variant, so every `Search` instance in the file picks it up — that is the intended result, not a leak. Recoloring the *instance* cannot work: an instance renders one variant at a time.

### 7. Out of scope — do not touch

**Logo / Site ID.** Leave the `Site ID` frame and its placeholder logo **exactly as placed**. No resize, no recolor, no image swap. The user handles it manually.

**The `Create a Website Account` banner.** A FRAME named **`Create a Website Account`** sits as a **sibling directly above** the `Header` slot in both ` - Homepage` and ` - Interior` — the thin dark strip reading *"Create a Website Account - Manage notification subscriptions, save form progress and more."* with a `Website Sign In` button at the right. It looks like header chrome and is the easiest thing to grab by mistake. **Leave every color in it alone** — the `Rectangle 745` bar instance, the `Create a Website Account` link text, and the `Website Sign In` label. It is not part of the header, and its color is deliberately independent of the brand.

**The `Website sign in ADA Check` block.** In `Web Dev Assets / Module Colors`, the swatch beside the `Website sign in ADA Check` label (plus the `Website Sign In` demo rectangle and its label) is a **contrast-verification sample**, not a brand slot. `/d10-pr-header` never goes near `Web Dev Assets` — if a scan-and-recolor sweep reaches it, **skip it**.

> Both of these have bitten a previous run. When a "leftover placeholder" sweep turns up `#383838` or `#cc0020` inside either, that is **not** a leftover — report it, don't recolor it.

### 8. Verify
Screenshot both filled `Header` slots and compare side-by-side against the reference header:
- same tier + sub-variant,
- same nav labels, same order, spare items hidden (not deleted),
- correct social icons shown, correct mono color — or the container hidden entirely,
- utility text links (`Contact Us` etc.) placed beside the search on the reference's side, labels verbatim,
- nav item **hover** recolored off `#cc0020` to the brand (fill on Background Change, `Line 21` stroke on Graphic Underline),
- hover accent applied to the search icon's **background circle** (glyph still white),
- **Site ID untouched**, and the `Create a Website Account` banner + `Website sign in ADA Check` block **unchanged**.

Report: chosen group, nav labels written, items hidden/added, social icons shown/hidden, hover hex, and any dropped sub-captions or unsupported platforms.

---

## Gotchas
- **Load `/figma-use` before every `use_figma` call.** `use_figma` is **atomic** — a throw rolls the whole script back. One logical step per call: place → labels → socials → hover.
- **Re-resolve nodes by layer name every run.** IDs differ per customer file; the ones in this doc are Snow Hill's.
- **Reference frames are node trees, not flat images** — the opposite of the full-homepage build's mockups. Read nav labels as TEXT; use the `Screenshot` for color only.
- **A nav label can be split across sibling `Text` nodes** — concatenate before writing.
- **Utility links ≠ nav items** (Home / Contact Us with icons) — keep them out of `Main Nav`, but **do place them beside the search** as `Nav Item Text Underline` instances (§5b). Their accompanying glyph has no component: drop it and report.
- **Hide spare nav items (`visible=false`), never delete them.** Clone the **last** item to add more.
- **Never rename layers.** Text content and variant props only.
- **Fills are `{r,g,b}` 0–1, no alpha** — clone the fills array, never mutate in place.
- **`layoutSizingHorizontal/Vertical='FILL'` only after `appendChild`.**
- **Fonts:** load the node's *current* fonts before any text edit. The template default is `Open Sans`; some seed copies carry **Arial → Arimo** substitutions — read `getStyledTextSegments(['fontName'])` rather than assuming, and verify style strings with `listAvailableFontsAsync` if a load fails.
- **Nav item hover red `#cc0020` lives on the COMPONENT SET's hover variant**, not on the placed instances — fill on `Nav Item Background Change`, `Line 21` **stroke** (both variants) on `Nav Item Graphic Underline`. Recolor it or the header hovers red on a branded site.
- **Nav-item TEXT property keys differ per family** (`Header-Text#432:0` / `#465:1` / `#680:4`) — read the key off the instance, never hardcode it.
- **Search hover = the `Search/Hover` variant's ROOT fill** (the circle background, red `#cc0020` placeholder) — not the glyph, not the instance. Editing it is file-wide by design.
- **Do both scaffolds.** It's easy to fill ` - Homepage` and forget ` - Interior`.
- **Never touch the Site ID / logo.**
- **Never recolor the `Create a Website Account` banner** — the strip sitting immediately above the `Header` slot in both scaffolds (bar `Rectangle 745`, plus its link + `Website Sign In` texts). It reads as header chrome but is out of scope, and its color is independent of the brand.
- **Never recolor the `Website sign in ADA Check` block** in `Web Dev Assets / Module Colors` — it is a contrast sample, not a brand slot.
- Run **`/d10-pr-colors` first** (or confirm the brand colors are already set) so the header chrome is already branded before the header is assembled.
- Variant-selection rules are shared with **the full-homepage build §2a** — keep the two in sync if either changes.
