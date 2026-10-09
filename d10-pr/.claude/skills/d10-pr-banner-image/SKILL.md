---
name: d10-pr-banner-image
description: Pull a government site's real banner photos off the live site and set them as IMAGE fills on the banner slots of a CivicPlus premium Customer Brand Template Figma file. Drives the user's own Chrome (Claude in Chrome) because CivicPlus D10 sites sit behind Cloudflare — plain curl and the in-app browser both get blocked — then strips Drupal's `/styles/<name>/public/` derivative path and `?itok=` token to download the untouched originals, uploads them with `upload_assets`, and applies them with `scaleMode: FILL` to `Banner/` in ` - Homepage`, `Interior Banners/` in ` - Interior`, and the `Banner - Home Page` / `Banner - Interior Page` frames, which are lifted out of the `Assets` frame with one extra frame created per extra banner photo. Falls back to cropping the References section's full-page `Screenshot` node when the live site cannot be reached. Trigger with /d10-pr-banner-image or when the user gives a Customer Brand Template file key plus a site URL and asks to extract, download or apply the banner images.
---

# DS Banner Image — Live-Site Banner Extraction → Figma Image Fills

Get the customer's **actual banner photography** out of their live CivicPlus D10 site and into the banner slots of their **premium Customer Brand Template** Figma file, at original resolution.

Covers the whole chain: browser → download → upload → fill → verify. Peer of `/d10-pr-gbs` (which does the graphic-button icons) and `/d10-pr-colors`.

**Decisions baked in (standing asks):**
- **Originals, not derivatives.** Always strip the Drupal image-style path. A `background_image_desktop` derivative is 1920×1080; the original is usually 2880×1920 or larger. Template Specifications asks for 2200px wide — take the bigger source.
- **Both scaffolds get a banner** — ` - Homepage` and ` - Interior`.
- **Every banner photo gets its own frame** next to the `Assets` frame, at both the home and interior crop sizes.
- **Never touch the Logo / Site ID.**

---

## Inputs

- **File key** of the premium Customer Brand Template.
- **Live site URL** (e.g. `https://www.townofbowlinggreenva.gov/`).

If only a Figma file is given, read the live URL off the References section's page title / header link before asking.

---

## 0. Confirm the file BEFORE writing

Figma node IDs are **identical across every file cut from this seed** — `10001:15267` resolves in every customer's file. A pasted link from the wrong project looks completely valid. Before any write, read the target file's `figma.root.name` / page name and say it back. Writing customer A's photography into customer B's template is the signature failure of this skill.

---

## 1. Resolve the banner slots

Resolve **by layer name**, not by the IDs below — they are seed defaults for sanity-checking only.

| slot | path | size | seed id |
|---|---|---|---|
| Home banner | ` - Homepage` / `Banners - GB Container` / **`Banner/`** | 2200×592 | `10001:15267` |
| Interior banner | ` - Interior` / `Banner - Interior Content - GB Container` / **`Interior Banners/`** | 2200×300 | `12716:6364` |
| Asset export, home | `Assets` / **`Banner - Home Page`** | 2200×440 | varies |
| Asset export, interior | `Assets` / **`Banner - Interior Page`** | 2200×300 | varies |

Both scaffold slots ship as empty frames with **no fills at all** (`fills: []`), so you are adding a fill, not replacing one. The two `Assets` frames ship with a SOLID placeholder fill.

> Some seeds also carry `Banners` / `Interior Banners` **groups** of three `Banner/` frames inside `Assets`. Those are the old multi-banner pattern — leave them alone unless the user asks.

---

## 2. Get past Cloudflare — use the user's Chrome

CivicPlus D10 sites sit behind Cloudflare Turnstile. What does and does not work:

| approach | result |
|---|---|
| `curl` from the shell | **403** on every asset, including images, whatever the User-Agent |
| built-in browser pane (`mcp__Claude_Browser__*`) | stalls on `Just a moment...` with a **"Verify you are human" checkbox** |
| **Claude in Chrome** (`mcp__claude-in-chrome__*`) | **works** — the user's profile already holds the clearance cookie |

**Never click the Turnstile checkbox.** That is bot-detection bypass. If Chrome is also uncleared, ask the user to click it and continue after they confirm.

Steps:
1. `list_connected_browsers` → `AskUserQuestion` listing **every** browser plus the "open a confirmation screen in every extension" option → `select_browser`. Never pick one yourself.
2. `navigate` to the site. It opens a tab in a fresh MCP tab group — **close it with `tabs_close_mcp` when done.**
3. If the page still shows `Just a moment...`, the profile is not cleared: ask the user to clear it.

---

## 3. Find the banner images and recover the original URLs

Banner photos are **not** in the `<img>` list the way you expect, and two things will trip you:

- Drupal serves an image-style derivative: `/sites/g/files/<siteid>/files/styles/<style>/public/<path>?itok=<token>`. The **original** is the same path with `/styles/<style>/public/` removed. Banners additionally carry a `.webp` suffix on the derivative — drop that too to reach the source `.jpg`.
- The Chrome tool's privacy filter **blanks any URL carrying a query string** (`[BLOCKED: Cookie/query string data]`), which is exactly what the `itok` token creates. Do not try to smuggle the URL out — read `new URL(src).pathname` instead and never move the query string across the boundary.

```js
// in-page, via javascript_tool
const rows = [];
for (const el of document.querySelectorAll('img')) {
  const u = new URL(el.currentSrc || el.src, location.href);
  const styled = u.pathname;                                        // .../styles/<style>/public/<path>.jpg.webp
  const base   = styled.replace(/\/styles\/[^/]+\/public\//, '/');  // .../<path>.jpg.webp
  const orig   = base.replace(/\.webp$/, '');                       // .../<path>.jpg   <- want this
  rows.push({ alt: el.alt, nw: el.naturalWidth, nh: el.naturalHeight, orig, base });
}
rows;
```

**Identify banners by path, not by size:** they live under `media/backgroundimage/`. A lazy-loaded second banner reports `naturalWidth: 0` — it is still a real banner, do not filter it out. CivicPlus rotates a **pair** of banner photos, and the same pair serves home *and* interior, so expect 2 images and do not expect a separate interior banner.

Also worth grabbing while you are there (hand off to `/d10-pr-gbs` and `/d10-pr-header`): `logo-update.png` (Site ID), the town seal, news photos, the `key-links-menu__link` inline SVGs, and the theme's `header-news.svg` / `header-calendar.svg` / `spotlight-bg.svg`.

---

## 4. Download — fetch in the page, save as a blob

The shell cannot reach these files. Fetch **inside the page context**, where the clearance cookie applies, and hand the bytes to a blob download:

```js
const save = (b, n) => { const a = document.createElement('a');
  a.href = URL.createObjectURL(b); a.download = n;
  document.body.appendChild(a); a.click(); a.remove(); };

for (const [path, name] of jobs) {
  const r = await fetch(location.origin + path, { credentials: 'include' });
  if (!r.ok) { log.push(name + ' HTTP ' + r.status); continue; }   // try `base` if `orig` 404s
  save(await r.blob(), name);
  await new Promise(res => setTimeout(res, 350));                  // Chrome throttles rapid downloads
}
```

Try `orig` first, fall back to `base`, and only then to the exact `currentSrc` the page is showing. Files land in `~/Downloads`. Verify with `ls -la ~/Downloads/<prefix>_*` and read dimensions with PIL — **confirm you got the original, not the 1920×1080 derivative.** De-dupe with `cmp -s`: the home and interior pages hand back byte-identical files.

---

## 5. Upload and apply the fills

Use `upload_assets` with `nodeIds` — it stores, commits and sets the fill in one shot. Do **not** reach for `figma.createImageAsync` (unsupported) or try to pass image bytes through `use_figma`.

```
upload_assets { fileKey, count: 4, currentPageId: <page guid>,
                nodeIds: [<home slot>, <interior slot>, <Assets home>, <Assets interior>],
                scaleMode: "FILL" }
```

Then POST each file to its `submitUrl` as `multipart/form-data` with a `file` field (the filename becomes the Figma layer name):

```bash
curl -sS -X POST -F "file=@banner.jpg" "<submitUrl>"
# -> {"success":true,"imageHash":"627d83…","placedOnNodeId":"10001:15267"}
```

**Keep the returned `imageHash`** — reuse it for any further frame instead of re-uploading the same photo. URLs are single-use and expire in 10 minutes; one asset per URL, so the same photo on two nodes needs two uploads (or one upload plus a hash reuse).

Assignment when the site rotates two photos: give the home slot and `Banner - Home Page` one photo, the interior slot and `Banner - Interior Page` the other, so the deliverable shows both. Check the References home-page mockup for which photo the scan caught and put that one on the home slot.

`scaleMode: "FILL"` always — the slots are wide, short crops of a 3:2 source.

---

## 6. The `Assets` banner frames come out of the `Assets` frame

Standing ask: every banner frame sits **beside** the `Assets` frame, not inside it, and **each banner photo gets a frame at each size**.

- Lift the shipped `Banner - Home Page` and `Banner - Interior Page` out with `page.appendChild(node)`, then set `x`/`y` explicitly — reparenting does not place them for you.
- Create one extra frame per extra photo: `Banner - Home Page 2` (2200×440), `Banner - Interior Page 2` (2200×300), reusing the stored `imageHash`:

```js
const f = figma.createFrame();
f.name = 'Banner - Home Page 2'; f.resize(2200, 440); f.x = X; f.y = Y;
f.fills = [{ type: 'IMAGE', scaleMode: 'FILL', imageHash: HASH }];
page.appendChild(f);
```

- Stack them in a column just right of the `Assets` frame (`Assets.x + Assets.width + ~200`), 120px gaps, home sizes above interior sizes.

---

## 7. Verify

Screenshot ` - Homepage`, ` - Interior`, and the new banner frames. Confirm the photo reads as the customer's own, the crop is not cutting the subject in half, and nothing landed on the Logo / Site ID. Report the applied resolution — if you shipped a 1920×1080 derivative instead of the original, say so.

---

## Fallback: no live site

The References section's **`Screenshot`** node is a full-page capture of the live homepage, typically **2232×4096**. `download_assets` on it returns that raster; crop the banner band out of it.

Usable as a comp only — the spotlight card and the graphic-button circles are **burned into** the pixels, and it is a page render, not the source photo. Say so plainly rather than passing it off as the real asset.

The References **page mockups** (`download_assets` on the home/interior frames) give you the Site ID, seal, news photos and ribbon graphics, but **not the banner** — the Figma chrome-extension scan captures the hero as an unresolved CSS background (the `Body` frame carries an IMAGE fill with a **null `imageHash`**). Do not waste a pass looking for it there.

---

## Gotchas

- **Verify the target file name before writing.** Seed node IDs resolve in every customer's file; a wrong link fails silently and visibly.
- **`curl` gets 403.** Cloudflare. Fetch in the page, every time.
- **Never click "Verify you are human."** Hand it to the user.
- **Query strings come back `[BLOCKED]`.** Work from `pathname`; never move the `itok` token across the tool boundary.
- **Strip `/styles/<name>/public/` *and* the trailing `.webp`** or you ship a half-resolution derivative.
- **`naturalWidth: 0` is still a banner** — the second of the rotating pair is lazy-loaded.
- **Home and interior share the banner pair.** Expect byte-identical downloads; de-dupe.
- **`upload_assets` URLs are single-use, 10 min, one asset each.** Reuse `imageHash` rather than re-uploading.
- **`figma.createImageAsync` is unsupported** — `upload_assets` is the only path for image bytes.
- **Reparenting does not reposition.** Set `x`/`y` after `appendChild`.
- **Close the Chrome tab** (`tabs_close_mcp`) when finished.
- **Name photos after their source path, not after who you think is in them.** Guessing at portraits produces confidently wrong filenames.
