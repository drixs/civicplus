# Government Website → Figma Mockup Workflow

## Purpose
Translate existing US local government websites into Figma mockups, 1:1 match as closely as possible. One site at a time.

---

## Figma File Reference
**Working file:** `zSx0ynBdUntKsNKxnE4BTM` (TX - Malakoff 2026)

| Element | Node ID |
|---|---|
| Components page | `17-223` |
| Icons page | `1-548` |
| Template frame | `17-1691` |
| Footer component | `17-1798` |

Use the **official `figma` MCP** (`use_figma`, `get_metadata`, `get_screenshot`, `upload_assets`, `search_design_system`) — NOT figma-console. Load `/figma-use` skill before any `use_figma`. Pass `fileKey=zSx0ynBdUntKsNKxnE4BTM`.

### Key component IDs (in template file)
| Component | ID |
|---|---|
| Header: One Tier, Menu Background Change | `17-598` (Site ID + Main Nav slot of 5 items + Search/Social) |
| Header: One Tier, Menu Animated Underline | `17-587` |
| GB Icon in circle within background + color change (set) | `17-379`; Hover=False comp `17-380`. Props: `Button-Text`, `Swap-icon` (INSTANCE_SWAP), `Hover` |
| Other graphic-button styles | section `17-356` |
| Social icons (Facebook etc.) | section `17-1839` |

Template `17-1691` is a VERTICAL auto-layout: **Header / Banner / Graphic Buttons / Simple Footer** (+ 2 hidden variants: "Separate Search/Social", "Graphic Buttons - Banner Overlap"). Header/Banner/Graphic-Buttons are **empty containers** to fill; Footer is a populated instance.

### Icons — use `search_design_system`, import by key
Icons live in the **Design System-CP** published library (the on-page Icons `1-548` only holds vehicle icons). `search_design_system query="<concept>"` → `importComponentByKeyAsync(key)`. Examples used: gavel=`Essential/judge`, copy=`Content/document-copy`, briefcase=`School/briefcase`, question=`/linear/message-question` (Haley lib).

### Execution gotchas (learned)
- **Slot nav items invalidate siblings on every edit.** Setting text/font on one Main-Nav item changes the others' node ids. Edit **one nav item per `use_figma` call** (re-query fresh each call). Within a single script, only the first edit succeeds.
- **ANY single mutation on a slot/instance TEXT node invalidates that node's own ref for the next op in the same script.** Setting `characters` then `fills` (or `fills` then `characters`) on the same nav-item text throws `Node … not found` on the 2nd op and rolls back the whole atomic script. Do **one mutation per node per call** — e.g. set `characters` only; apply color in a separate pass or skip it. (Default nav text is dark gray, usually fine to leave.)
- **INSTANCE_SWAP via `setProperties` rejects imported library components** ("value invalid"). Instead find the inner placeholder icon instance (`mainComponent.name==='PlaceholderIcon'`) and call `iconInstance.swapComponent(importedComp)`.
- **Can't `appendChild` into an instance** (Site ID is inside the header instance). Logos go as an **IMAGE fill override** on the Site ID frame. SVG logos: rasterize to PNG first (`magick -background none -density 400 logo.svg -resize 640x out.png`), upload, apply hash.
- **`upload_assets` with `nodeId` does NOT apply to auto-layout frames** (e.g. Banner). Upload to get the `imageHash`, then set `frame.fills=[{type:'IMAGE',scaleMode:'FILL',imageHash}]` via `use_figma`.
- **`upload_assets` nodeId regex rejects nested-instance ids** (those with `;`). Upload without nodeId → get hash → apply via `use_figma`.
- Recolor button parts directly (overrides): root fill, `GB Icon` frame fill+stroke, icon VECTOR fills/strokes, `Button-Text` fill.
- **Slot nav-item *visibility* toggling also reindexes siblings** (same as text/font edits). Hide one item per `use_figma` call AND do **not** read any sibling's properties after the mutation in the same script (the post-mutation `.id`/`.visible` read throws "Node … not found" and rolls back the whole atomic script). Just set visibility and `return` a static literal.
- **Swapped-icon root frame can mask the recolored glyph.** Imported icons — especially `… Illustration /…` components — carry their own root-instance fill (e.g. light-gray plate). Recoloring child VECTORs white isn't enough; the plate shows as a white/gray blob on the circle. Fix: also set the swapped icon **instance root `fills=[]`** (transparent). Single-glyph line icons (`Time/calendar`, `Money/card`, `Call/call`, `Notifications/notification-bing`, `Essential/tick-square`, `Content/note`) recolor cleanly; multi-layer illustrations need the transparent-root fix.
- **Template GB buttons ship with a white rounded "card" (component root fill `#FFF`).** Sites that show bare circles on a colored band have no card — set each button **instance `fills=[]`** to drop it. Set the `Graphic Buttons` container fill to the band color (Williston: gold `#DAB75E`) and the `GB Icon` frame fill to the circle color; widen room by lowering container side padding (default 216 is too tight for 7 buttons → ~80).
- **Banner photos from saved single-file HTML are often WebP mislabeled `.jpg`.** `upload_assets` accepts WebP, but converting first is safest: `magick in.jpg out.png` (verify with `file`).
- **Footer (`Simple Footer` instance) is light-themed by default** (dark text, black CP byline). For a colored footer bar: set instance root `fills=[red]`, set inner `Footer Quick Links` frame `fills=[]`, recolor all visible TEXT white, hide unused links (`Home`/`Contact Us`/`Google Translate` + stray pipes), switch CP byline to the **White Logo** variant (hide Black, show White). Social row: one `Logo and Socials` holds a 6-icon set (FB/IG/YT/Nextdoor/LinkedIn/X) with only some visible — toggle visibility to match the site, then recolor icon vectors white.
- **GB button text = component TEXT property — use `setProperties`, NOT direct `characters`.** The button label is a component property (`Button-Text#…`). `instance.setProperties({[textPropKey]: 'Label'})` sets it cleanly (load the node's font first). Re-query the `Button-Text` TEXT node *after* `setProperties` to recolor it (white on dark cards). Icon swap stays the `PlaceholderIcon.swapComponent(imp)` path; recolor swapped vectors white + set icon instance root `fills=[]`.
- **`upload_assets` (no `nodeId`) returns `{imageHash, placedOnNodeId}` and drops a temp frame** on the current page. Capture the `imageHash`, apply it as an IMAGE fill on the real target (logo→Site ID `scaleMode:'FIT'`; banner→Banner frame `scaleMode:'FILL'`), then **delete the temp `placedOnNodeId` frames**. POST assets via `curl -F "file=@x.png"` to each `submitUrl`.
- **Header `17-598` (One Tier, Menu Background Change)** = `Site ID` frame + `Main Nav` SLOT (5 `Nav Item` instances) + `Search/Social` frame (`Social Icons` 6-icon set + `Search`). To match a site with no header socials: set `Social Icons` frame `visible=false`, keep `Search`. Logo → IMAGE fill on `Site ID`. Header bg = set both the instance root fill and the `Header` container fill.
- **Most sites use the `Header: Two Tier, One Color, Menu Animated Underline` component** (logo + utility row + main nav with animated underline) — closer 1:1 for two-tier gov headers than the one-tier `17-598`.

### Layer-naming + componentization audits (recurring asks)
- **Naming audit:** walk the page; flag nodes whose name matches `^(Frame|Group|Rectangle|Ellipse|Vector|Line|Image|image|Layer|Text|Boolean…)(\s?\d+)?$`. Rename **only non-instance** nodes (skip anything where an ancestor is an `INSTANCE` — those names are component-inherited, can't change without detaching). Derive names from context: ELLIPSE under `GB Circle` → `Outer/Inner Circle` (by width); RECTANGLE `image*` → by parent (`Logo`/`Banner Image`/`Select Language Image`); FRAME wrapping a TEXT → that text's chars; FRAME with VECTOR child → `Icon`; VECTOR → `Icon Glyph`; empty FRAME → `Spacer`/`Banner Placeholder`. **Note:** a GROUP/FRAME with no usable context falls back to a name that *still matches the default regex* (`Group`) — re-scan and hand-name leftovers (e.g. `Icon Group`).
- **Componentization audit:** for each site frame check the main sections are component INSTANCEs, not detached FRAMEs. A FRAME **named after a component** (e.g. `Header: Two Tier…`, `GB tile with overlap`, `Footer`) is a **detached instance** — re-instancing is **lossy** (resets logo/labels/colors/icons), so report + ask, don't auto-convert. Classify: GB section children INSTANCE vs `detached FRAME (GB tile with overlap)`; Footer INSTANCE vs detached FRAME (inner social/byline often still instances even when root is detached); Header almost always detached at root.
- **Components page = page named `Components`, node `17-223`, ~120 components** (header variants, `GB *` button styles incl. `GB tile with overlap`, `Footer`, `Social Icons`, nav items, `Newsflash Horizontal`, `Accordion`). Footer instances often pull from the published **LIBRARY** rather than this local page — inconsistent source, worth flagging.

### Cloudflare-blocked sites
Many CivicPlus/Drupal gov sites sit behind Cloudflare managed challenge — curl, WebFetch, Jina, and web.archive.org all blocked from this env. Fallback: **ask the user to save the page** ("Save as → Web Page, Single File" embeds images as base64). Extract logo (inline SVG) + banner (body `background-image` data:jpeg) from the saved HTML.

---

## Per-Site Workflow

### Step 0 — Setup
1. User provides: site URL + state initials + city/town name
2. Page name format: `[State] - [City] 2026` (e.g. `TX - Malakoff 2026`)
3. Duplicate template frame `17-1691` into new page
4. Rename duplicated frame to match page name (prepend state/city to frame name)

### Step 1 — Fetch Live Site
- Fetch site from live URL
- If unreachable: **alert user immediately, do not proceed**
- Extract all of the following before touching Figma

### Step 2 — Asset Extraction

#### Logo
- Download/extract logo from site header
- Format: prefer SVG, fallback PNG
- Destination: image fill inside the **Site ID frame** in the header component

#### Banner / Hero
- Extract hero/banner background image
- Note any text overlays or CTA buttons on banner — replicate them
- Destination: **Banner frame** background image fill

#### Navigation
- Extract all nav link labels from primary navigation
- Apply labels to nav component in header

#### Graphic Buttons (Quick Links)
- Extract all quick-link/graphic buttons from site homepage
- Count is variable — use however many the site has
- For each button:
  - Extract label text
  - Select most semantically appropriate icon from node `1-548`
  - Use components from node `17-223`

#### Footer
- Extract all footer content: address, phone, email, social links, nav links, copyright
- Social icons: include only if site has them
- Use footer component `17-1798` as base, adjust content and layout to match site

### Step 3 — Colors & Branding
- Extract all colors used on site (inspect CSS custom properties / computed styles)
- Key roles to identify: primary, secondary, header background, footer background, button fill, button text, body text, link color, nav background
- Apply extracted colors to corresponding elements in Figma
- If site uses named CSS variables, note them for reference

### Step 4 — Typography
- Identify font families used (body, headings, nav)
- Most sites use Google Fonts — note exact family + weight names
- Apply matching fonts to text elements in Figma

### Step 5 — Spacing Polish
- Check CSS for padding, margin, and gap values on key layout sections: header, banner, button grid, footer
- Adjust Figma component spacing to match site values as closely as possible

### Step 6 — Side-by-Side Reference
- Render the live site (or the user-saved single-file HTML) to a PNG screenshot.
  - Headless Chrome works on the saved HTML: copy the file to a simple path (the saved name has fullwidth chars), then `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=1600,1400 --screenshot=out.png "file://<path>"`.
- Upload the PNG, create a frame named exactly **`Screenshot of the Current Site`**, image fill `FILL`, sized to the mockup's height (preserve the screenshot's aspect ratio to avoid crop).
- Wrap **both** the mockup frame and the screenshot frame in one **Section**, placed side-by-side (mockup left, screenshot right). Name the Section in the page-name format: `[State] - [City] 2026` (e.g. `TX - Uhland 2026`).

---

## Icon Selection Guide
Icons live at node `1-548`. Pick based on semantic meaning of button label:
- Government/Civic: use official/seal-type icons
- Utilities: water/electric icons
- Parks & Recreation: tree/activity icons
- News/Events: calendar/megaphone icons
- Contact/Staff: person/phone icons
- Documents/Forms: document icons
- When ambiguous: pick the closest match, note it for user review

---

## Alerts & Edge Cases
- **Can't fetch site:** Alert user with message: `"Cannot fetch [URL] — please provide screenshots or asset files manually."`
- **Logo not extractable:** Alert user, placeholder in frame
- **Font not on Google Fonts:** Note font name, flag for user to license/provide
- **Unusual layout (accordion in banner, logo overlaps banner, etc.):** Note deviation, approximate in Figma, flag for user polish

---

## Sites List
Reference spreadsheet tab: `Priority—No-Scroll` (and `Priority—Standard Scroll`)
Columns: site name | pages | price | license count | scroll type | special features | URL | score

---

# CivicStandard 11 Template Recreation (D10 Transition)

Second, distinct workflow: recreate a current CivicPlus site inside a **CivicStandard 11** template Figma file, driven by variables + a supplied mockup. Not the same as the "Website → Mockup" flow above. **Full runbook lives in the `/d10-st-v2` skill** — load it before executing. (`/d10-st` is the superseded v1; v2 adds the sanctioned design latitude — gradients, outlines, opacity, pseudo accents, sourced hover colors, icon weight, banner crop, module presentation.) Summary below is v1-era and abbreviated — the skill wins on any conflict.

> **NEVER rename layers.** Do not change any layer/node name unless the user explicitly tells you to. This applies to the entire D10 workflow.

## Setup / isolation
- **One Figma FILE per site** (variables are file-scoped, so a new file keeps each site's palette isolated). User provides the new file key per site.
- Reference file: `gZux3LxwMEX4FIG3xIG5eH` (**OH - City of Logan**) — finished example frame `158-864`, base mockup `15010-305`, **Module Color Usage guide** `160-1926`.
- Read the mockup's **actual Figma fills/variables** for exact colors (mockup is a real node, not just an image).
- figma-console MCP variable tools need the Desktop Bridge plugin (fails here) — use the **official figma MCP** (`get_variable_defs`, `get_screenshot`, `get_metadata`, `use_figma`, `upload_assets`). Load `/figma-use` before any `use_figma`.

## Step order
1. **Colors** — read mockup fills, map to variables, enforce **AA WCAG contrast**. **Ignore alert/notification banners** (usually a thin red strip at the very top, e.g. "PARK SURVEY") — they are warning UI, NOT brand color. Don't sample them and don't reproduce them. Edit ONLY these 9: `Illustrative Colors/Main 1`,`Main 2`,`Main 3`,`Main 4`,`Main 5`,`Secondary 1`,`Secondary 2`,`Tertiary 1`,`Hyperlink`. Module Colors (`Module Colors/Color 1…13`) alias the Illustrative set and update automatically (verified: `Color 6` = `Main 1` = `#391260` in Logan). **⚠️ GB default vs hover must be VISIBLY DISTINCT:** GB **default** bg = Main 2 (Color 10); GB **hover** bg = Main 1 (Color 6 "Background slider"). So Main 1 and Main 2 must NOT be close shades — pick clearly different colors (e.g. maroon default + dark-gold hover, not `#3d0f21` vs `#51152c`). Both stay dark enough for white text (Main 1 is also module-feature bg + headline). Verify on components-page GB `1-286` (`Hover=False`/`Hover=True`).
2. **Banner** — export banner from mockup → apply to the **inner photo RECTANGLE** inside `Header Artwork Home Page` and `Header Artwork Interior` (each frame contains one child RECTANGLE — that is the target, NOT the frame's own fill). IMAGE fill, `scaleMode:'FILL'`, preserve aspect (no stretch).
3. **Navbar** — relabel items to mockup. Fewer → **hide** the extra items (do NOT delete). More → duplicate last item + add, rename. **Utility row** (Home / Staff Login / Contact Us / Social + Search, in `Search/Social` beside the search bar): set each item's visibility to match the mockup on BOTH homepage + interior — do NOT assume template default (Homepage often ships with Home + Contact Us HIDDEN even when the mockup shows them; verify actual `.visible`).
4. **Logo** — export from mockup → Site ID image (navbar) **and** Site ID frame on the Assets frame. **Vectorized site-ID logos: copy/rasterize as PNG** (don't keep as vector).
5. **Graphic Buttons (GB)** — relabel to mockup, **keep icons** (user swaps manually). Odd GB count → add one extra labeled **"TBD"** to keep the total even.
6. **Footer** — address line = `City/Town, State` (e.g. `Town of Sunset, LA`). Phone → line below address (if mockup has one); **KEEP the `Phone: ` prefix**, set `Phone: (xxx) xxx-xxxx`, retain underline on the **number segment only** (prefix stays un-underlined). Full address (e.g. `211 Marie St. | Sunset, LA 70584`) → line below phone (if present). Social icons row: toggle `Show <Platform>` per mockup, others off. Quick-links row: toggle each text on/off per mockup; **footer `Staff Login` always hidden**.
7. **Interior frame** — after finishing home nav + footer, make the ` - Interior` frame's Header nav and Simple Footer **match the homepage exactly** (labels, visibility, address/phone/full-addr, socials, quick links).
8. **Assets frame** — replace both GB rows to match home GBs (top row = default, row below = hover). Then rename each standalone `GB Icon` container → **`GB Icon/<GB button label>`** (slash + the label of the Homepage GB whose icon it is, NOT the icon glyph — e.g. `GB Icon/Agendas & Minutes`, `GB Icon/News`). **Mapping: glyph-match first** (read each home GB's icon glyph via `mainComponent.name`, e.g. `School/Learning/briefcase`, then match each standalone's glyph to the GB using that glyph → use that GB's label); fall back to positional (rank by dominant axis) only when glyphs are stale/template defaults that don't correspond to any real GB. Positional rule: more distinct x → row ranked by x; more distinct y → column ranked by y; Nth icon ↔ Nth home GB label; GBs with no icon (e.g. `TBD`) skipped; 2-row default/hover grid → both copies of a column share the label. Detect standalone icons across naming conventions (`GB Icon <glyph>` OR icon-path names like `Content/document-text`): icon-sized (`≤64px`) INSTANCE in `Assets`, not inside a `GB Horizontal` and not nested in another `GB Icon`. Keep the inner icon group's own name clean. Arrange them in a row below the GB rows (right of the logo, avoid nav/logo samples), 50px gap. **This container rename is the one sanctioned exception to "NEVER rename layers."** Also add `Search Button` Default + Hover instances (named `Search Button/Default`/`/Hover`) beside the default/hover GB rows.
9. **Export settings** — each asset exported once from its Assets source: social icons → **no export**; Site ID → Assets copy only; banners → the two `Header Artwork` frames (JPG); standalone Assets `GB Icon` instances + Assets `Search Button/Default`/`/Hover` → **SVG** (`{format:'SVG'}`).
10. **References section links** — add a `Reference Links` TEXT node in the top-left of the `References` SECTION listing the **user-supplied** current-site URL and social links (`Socials: None` when there are none). Never scrape them — ask if not given.

## Module Color Usage guide (`160-1926`) — shade rules (verification reference only)
Use this to sanity-check shade/contrast choices — **you still only edit the 9 Illustrative variables** in step 1; Module Colors update via their aliases.
Color 1 = Color 4; same range as 2 & 5 but darker (or vice-versa). Color 2 = Color 5; same range as 1 & 4 but lighter. Color 3 = range of 1 & 2, dark enough that white text is compliant. Color 4 = Color 1. Color 5 = Color 2. Color 6 = module layout background, must be dark and darker than 4. Color 7 = reversed-out heading on Color 6. Color 8 = reversed-out text on Color 6, VERY light (near white). Color 9 = reversed-out links on Color 6 (lighter version of 6). Color 10 = reversed-out HR on Color 6 (subtle, same range as 6). Color 11 = HR under content header. Color 12 = module subtext (e.g. news dates), lighter value of headline/sub1. Color 13 = module headline (= headline). HR = module rule on Color 4, darker shade of 4. Table Header = text color contrasting Color 3, usually black or white.
