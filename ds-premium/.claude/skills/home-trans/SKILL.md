---
name: home-trans
description: Recreate a current government website's homepage (a supplied base mockup) inside the " - Homepage" scaffold frame of a CivicPlus Customer Brand Template Figma file, using the file's own "Design System Components" (Groups first, atomic Components as fallback). Fill each scaffold slot — header, banner/slideshow, graphic buttons, body sections (spotlight/news/calendar/quick links), footer — with the closest-matching DS group, then swap in the mockup's real text/labels. Choose each multi-variant family FROM the mockup: header one-tier vs two-tier, graphic-button shape (circular/rectangular) + layout (inline/stacked/photo), footer columns vs centered; default icons to the Outline style. Fill the footer's contact/links, hide unused social icons, and recolor the footer background to the site's footer (CP byline ~20% darker). Keep DS placeholder images (user swaps them manually). Trigger with /home-trans or when the user gives a Customer Brand Template file key + a homepage mockup and asks to rebuild the homepage with the design-system components.
---

# Home Trans — Homepage Recreation from Base Mockup

Recreate a current gov't site's **homepage** (a base mockup the user supplies) inside the **` - Homepage`** scaffold frame of a CivicPlus **Customer Brand Template** file, assembled from that file's **Design System Components**. This is essentially: *reproduce their old homepage design using the new component library.*

**Decisions baked in (standing asks):**
- **Full page** — header (Site ID / nav / search-social), banner (slideshow) + graphic buttons, both body sections, footer.
- **Match TEXT, keep placeholder images.** Reproduce the mockup's real headlines / nav labels / button labels / event & news titles / footer text. **Do NOT swap images** — leave each DS component's default placeholder image; the user swaps images manually.
- **Groups first, Components fallback.** Use a pre-composed DS **Group** whose layout matches the mockup section; only drop to atomic **Components** when no group fits.

Use the **official `figma` MCP** (`get_screenshot`, `get_metadata`, `use_figma`). **Load `/figma-use` before any `use_figma` call.** This is component-assembly work — also load **`/figma-generate-design`** (screen-building workflow) and **`/figma-generate-library`** (component instantiation / properties) when composing.

## Inputs the user provides
- **File key** of the Customer Brand Template file.
- **Base mockup** — the `Home Page | <County …>` reference frame on the content page (often a **single flattened image**, e.g. Shasta file `18001:129`). Read it **visually via `get_screenshot`** (bump `maxDimension`, or screenshot vertical bands) — don't assume it's decomposed into nodes.

## File layout (verified — Shasta file `qYxffwv7yk78FNsb0cCs5w`)
Two pages:
- **Content page** (`CA - Shasta County`) — holds the **` - Homepage`** scaffold (`10001:15262`), the ` - Interior` frame, and the base mockup (`Home Page | Wallowa County OR` `18001:129`).
- **`Design System Components`** page (`8359:12725`) — the component library, organized as **SECTION** pairs: a `… Components` section (atomic component sets) and a `… Groups` section (pre-composed layouts) per feature.

### The ` - Homepage` scaffold — empty named slots to fill
| Container | Slots (empty frames to populate) |
|---|---|
| `Header` (`10001:15263`) | `Site ID`, `Main Nav`, `Search/Social` |
| `Banner/GB Container` (`12496:3472`) | `Banner` (hero/slideshow), `Graphic Buttons`, `Graphic Buttons - Overlap`, `Separate Search/Social` — pick the variant the mockup uses, leave the others empty/hidden |
| `Body Container 1` (`10001:15271`) | `Horizontal Section` → 2 column slots |
| `Body Container 2` (`10001:15295`) | `Horizontal Section` → 2 column slots |
| `Footer Container` (`12725:4014`) | `Main` + CP Byline logo variants (White/Black/Color — keep the one matching the design) |
| `Fixed Side Graphic Buttons` (`12509:3463`) | optional floating side buttons if the mockup has them |

### DS Components page — feature sections (Components + Groups)
Header · Mega Menu · Social · Graphic Buttons · Slideshow · Welcome Message · News Flash · Calendar · Quick Links · Utilities · Footer · Text Styles.

Group catalogs are rich — each feature offers several layout/style variants. Verified samples:
- **Header Groups:** One Tier (Animated Underline / Background Change), Two Tier (Two Color / One Color), Separate Search/Social (One/Two Color).
- **Graphic Buttons Groups:** ~14 button styles (Photo Button, Circle icon + color change, Rounded Square + grow, Icon with line, etc.).
- **Slideshow Components:** `Slideshow` component set (the hero carousel).
- **Welcome Message Components:** `Welcome - Text Only` set (the intro/"Spotlight" text panel).
- **News Flash Groups:** News Carousel, News List, News List (two column).
- **Calendar Groups:** Strip List, Strip List (date overlap), Strip List (horizontal), Left Grid w/ List, Top Grid w/ List.
- **Quick Links Groups:** Quick Link Vertical List, Quick Link + color change, Quick Link Arrow + border.
- **Footer Groups:** Footer Centered, Footer Columns.

> Section node ids can drift as the library evolves — **re-discover each run**: traverse the `Design System Components` page's SECTION children (or `search_design_system`) and match by section/group name, don't trust cached ids.

---

## Workflow

### 1. Confirm inputs & read state
Confirm file key + base mockup node + that the target is ` - Homepage`. Screenshot the mockup end-to-end (tall — capture in bands) and screenshot the current ` - Homepage` scaffold. Read the scaffold's slot tree (`get_metadata` / a read `use_figma`) and the DS page's section list.

### 2. Segment the mockup into regions
From the mockup screenshot, list the homepage top-to-bottom regions and label each with its CivicPlus feature type. Typical Wallowa/Shasta-style layout:
1. **Top alert/announcement bar** (usually red) — **skip it** (not a brand section; same exclusion as `/ds-colors`), unless the user says otherwise.
2. **Header** — Site ID logo, main nav labels, search + social/utility row. **One-tier vs two-tier — decide from the mockup** (see Variant selection below).
3. **Hero** — big image carousel → **Slideshow**.
4. **Quick-link button row** under the hero → **Graphic Buttons** (or Quick Links). **Match the button shape + layout** from the mockup (see Variant selection below).
5. **Intro / "Spotlight" panel** → **Welcome Message**.
6. **Feature/news cards** (e.g. "Fire Update", evacuation levels) → **News Flash** (Carousel / List / two-column).
7. **"Upcoming Events"** list → **Calendar** (Strip List variants).
8. **Photo gallery / secondary quick links** → closest Graphic Buttons / Quick Links group.
9. **Footer** → **Footer** group — **Columns vs Centered, decided from the mockup** (see Variant selection) + correct CP byline logo variant.

**Each site differs — decide the variant per region by what the mockup actually shows** (column count, card vs list, grid vs strip, underline vs background-change nav). Don't hardcode; match visually.

### 2a. Variant selection (choose these families FROM the mockup)

**Header — one-tier vs two-tier:**
- **One-tier** — Site ID, nav, and search/social all sit on a **single row** → use a **Header One Tier** group (Animated Underline / Background Change).
- **Two-tier** — nav sits on a **separate bar below** the Site-ID row → use a **Header Two Tier** group.
  - Sub-variant by **nav-bar color vs the Site-ID row**: nav bar is a **distinct color band** → **Two Color**; nav bar shares/continues the header background → **One Color**.
- *"Background Change" / "menu background change" variants are hacky*: after entering real labels, **adjust menu-item padding manually** to match, or set menu items to **FILL** (not hug) when headings are close in length.

**Graphic Buttons — shape × layout:** pick the single GB group closest on both axes:
- **Shape:** circular icon badge **vs** rectangular / rounded-square tile — match the mockup's button silhouette.
- **Layout:** **inline** (icon beside label) **vs** **stacked** (icon above label). Use a **photo button** group if the mockup buttons are full image tiles with an overlaid label.
- Fill the matched group; leave the other GB slots hidden (see §3.3).

**Icons — default Outline:** for GB icons and any other icon instances, default to the **Outline** style (vuesax `outline` family; the icon component exposes a style/type variant — select Outline) **unless the user says otherwise**. Match each icon by **meaning/label**, not by the template's placeholder glyph.

**Footer — Columns vs Centered:**
- **Footer Columns** — mockup footer has **multiple labeled link columns** (Contact Us / Quick Links / Site Links).
- **Footer Centered** — mockup footer is a **single centered stack** (logo + inline address/phone + one link row).

### 3. Fill each slot (Groups first)
For each region, in scaffold order:
1. Find the DS **Group** whose layout best matches the mockup region (fallback: assemble from atomic **Components**).
2. **Instantiate** it (`component.createInstance()` for a component/set; for a Group FRAME, `clone()` it or instantiate its inner component) and place it into the matching scaffold slot (`slot.appendChild(instance)`), sizing to fill (`layoutSizingHorizontal='FILL'` after append where the slot is auto-layout).
3. For the banner region, populate the variant the mockup uses (e.g. `Banner` slideshow) and **leave the unused sibling slots empty or `visible=false`** (`Graphic Buttons - Overlap`, `Separate Search/Social`) so only the used layout shows.
4. **Footer** — after placing the chosen Columns/Centered group:
   - **Fill text (text only):** **Contact Us** ← the mockup's address + phone; **Site Links / Quick Links** ← the site's footer page links.
   - **Social icons:** template ships a fixed set — **Facebook, Instagram, YouTube, Nextdoor, LinkedIn, X**. Set `visible=false` on each icon the site does **not** have. If the site has a platform **not** in that set, **do not invent an icon — report it to the user** to add manually.
   - **Footer logo:** leave the placeholder — user swaps it manually.
   - **Footer background:** set to match the site's **current footer background** (read the footer color from the interior/home mockup).
   - **CP Byline bar:** set to the **same hue as the footer bg but ~20% darker** (multiply footer-bg RGB by ≈0.8); then verify white byline text passes **WCAG AA ≥ 4.5:1** — darken more if borderline.
   - Pick the **CP byline logo** variant (White/Black/Color) that reads on the byline bar; hide the other two.

### 4. Swap in real text (match the mockup)
Reproduce the mockup's real copy — **text only**:
- Nav labels, search/utility labels, Site ID text (if the logo is text).
- Graphic-button / quick-link labels.
- Welcome/Spotlight heading + intro copy.
- News card titles, Event titles/dates, section headings ("Upcoming Events", etc.).
- Footer contact (address / phone) + site/quick links (see §3.4 for footer fill + social-icon hide + recolor).

Text lives in **component TEXT properties** or nested TEXT nodes. Use `instance.setProperties({ [propKey]: value })` for exposed text props; for direct nested text, follow the **canonical recipe**: `getStyledTextSegments(['fontName'])` → `loadFontAsync` each → set `characters` → return ids. **Never rename layers** — change text content only.

### 5. Leave images as placeholders
Do **not** export or set images. Keep every DS component's default placeholder image (hero, news thumbnails, gallery, logo). The user swaps images manually afterward. (If a slot needs the Site ID logo as text and the mockup logo is graphical, leave the placeholder — don't rasterize.)

### 6. Verify against the mockup
Screenshot the filled ` - Homepage` frame and compare region-by-region to the mockup: same section order, same layout variant per region, real labels in place, images still placeholders. Fix mismatches with targeted edits. Confirm no scaffold slot was left with its gray wireframe placeholder where the mockup has content.

---

## Gotchas
- **Load `/figma-use` before every `use_figma`.** Work incrementally — one region per call, `return` created/mutated instance ids, screenshot, then next region. Don't build the whole page in one script.
- **`use_figma` is atomic** — a throw rolls the entire script back. Keep each call to one logical region.
- **Slot/instance mutations reindex siblings** — one text/property mutation per node per call; don't read a sibling's props after mutating in the same script.
- **Component instances vs Group frames:** a "Group" in the catalog may be a `FRAME` (clone it) or a `COMPONENT`/`COMPONENT_SET` (instantiate via `createInstance`). Inspect `type` before deciding. For component sets, pick the right variant with `setProperties`.
- **`layoutSizingHorizontal/Vertical='FILL'` only after `appendChild`** into an auto-layout slot. Scaffold containers are auto-layout — append first, then set FILL.
- **Fonts:** load the instance's *current* fonts before any text edit (`Open Sans` is the template default per `Brand Fonts`, but read segments to be sure). Verify style strings via `listAvailableFontsAsync` if unsure.
- **Don't rename layers/nodes.** Text content and variant props only.
- **Re-discover DS group/section ids each run** — traverse `Design System Components` SECTIONs by name; ids drift.
- **Base mockup is usually a flat image** — read it with `get_screenshot`, not by expecting child nodes.
- **Pick variants from the mockup, not by default** — header one/two-tier (two-tier sub-variant by nav-bar color), GB shape×layout, footer Columns/Centered. See §2a.
- **Default icons = Outline** (vuesax `outline` family) unless the user says otherwise; select the icon component's Outline style variant.
- **Footer socials:** hide the template icons the site lacks; if the site has a platform the template doesn't ship, **flag it to the user** — don't fabricate an icon.
- **Footer byline color = footer-bg × ~0.8** (one step darker, same hue); keep white byline text at **AA ≥ 4.5:1**.
- Run **`/ds-colors` first** (or confirm brand colors are already set) so instantiated components pick up the correct brand palette — the DS components consume the `Customer Brand Template` variables.
