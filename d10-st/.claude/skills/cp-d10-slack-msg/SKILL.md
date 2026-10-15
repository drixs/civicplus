---
name: cp-d10-slack-msg
description: Draft the end-of-day Slack hand-off message for D10 sites the user finished — one entry per site with the Figma file link inline on the site title and the "Reference site" link looked up in the D10 Pickup List (Slack List). Input is the list of sites (a screenshot of the Figma tabs, or names). Output is paste-ready rich text; never posts it. Trigger with /cp-d10-slack-msg or when the user asks for a Slack message / update / hand-off listing the D10 sites they completed today.
---

# CP D10 — Slack Completion Message

Produce a paste-ready Slack message telling the team which D10 sites the user finished, in the user's usual style. **Draft only — never post or send it.**

## Output format

```
Finished <N> more sites in the Top Prio Queue today. Kindly check.

[<ST> - <Site Name>](<figma link>)
Reference site: [<display domain>](<https://reference url>)

[<ST> - <Site Name>](<figma link>)
Reference site: [<display domain>](<https://reference url>)

Thanks!
```

- **One list** with every site. Don't split finished vs. in-progress.
- **Title text = Figma file name without the emoji** (e.g. `PA - Borough of Bechtelsville`). The `🚧`/other emoji prefix is the user's own file marker — ignore it, don't ask about it, don't copy it.
- Figma link goes **inline on the title** (Slack rich-text hyperlink), not on a separate line.
- Reference link: display text = the domain as written in the list (`springfieldfl.net`), href = `https://www.<domain>/` unless the list already holds a full URL (use that as-is).
- Number word in the intro matches the count ("two", "four", "six"…). Keep the user's tone: short, friendly, "Kindly check." / "Thanks!".
- Tell the user to **paste as rendered text** (not raw markdown) so links stay inline on the titles.

## Step 1 — Get the site list

Accept either:
- a **screenshot of the Figma tab strip** — read the file names off the tabs (tab titles may be truncated, e.g. `PA - Borough of Bechtels…`; confirm the full name in Step 3), or
- a plain list of names.

Keep the user's order (tab order, left → right) unless told otherwise.

## Step 2 — Reference sites from the D10 Pickup List

List: `https://app.slack.com/client/T09GFB7RMB7/unified-files/list/F0BCG3WPBJR` (Slack List "D10 Pickup List", Board view grouped by Stage; the user's finished sites usually sit in **Top Priority Queue**; field **Reference Materials** holds the URL).

**Browser order: built-in browser first** (`mcp__Claude_Browser__*`, the user is signed in to Slack there). Load the `built-in-browser` skill. Only fall back to Claude in Chrome (`mcp__claude-in-chrome__*`, load the `chrome-browser` skill) if the built-in browser is not signed in or can't reach the page. Sign-in check: page title `Find your workspace | Slack` or a login page = not signed in → fall back (tell the user which browser you used).

Procedure (worked reliably):
1. Open the list URL (`preview_start` with `url` in the built-in browser; `navigate` in Chrome). Wait for the board to render.
2. Click the toolbar **Search** button (`find` "Search" in the View-actions toolbar) → a "Search list" dialog with a textbox appears. Keep this textbox's ref; reuse it for every site.
3. For each site: `triple_click` the textbox to select old text → `type` a **distinctive keyword** (city/county name, e.g. `Springfield`, `Bechtel`, `Rabun` — not the state/prefix) → take a small screenshot (this gives the board time to re-render) → read the board via JS:
   ```js
   const t=document.body.innerText; const s=t.slice(t.indexOf('Hidden:'), t.indexOf('Add group'));
   s.split('\n').filter(l=>l.trim() && l!=='Add item').join(' | ') + '\nLINKS: ' + [...document.querySelectorAll('a[href]')].map(a=>a.href).filter(h=>!/slack\.com|sharepoint/.test(h)).join(' ')
   ```
   Expect exactly **1 item** under the stage with `Reference Materials | <domain>` and the real `https://…` href in `LINKS`.
4. Check the card's **Designer** is the user and the name matches (e.g. `City of Springfield, FL`). If 0 or >1 cards match, or the state differs, don't guess — report it and ask.

Gotchas:
- `get_page_text` / `read_page` right after typing returns the **stale unfiltered board** — read the DOM via JS after a screenshot instead. Reading JS in the same turn as `type` also returns the previous search's results.
- The unfiltered board is **virtualized** (only a few cards per column render) — always use the search filter, never scrape the unfiltered board.
- The Slack Lists web API from the page (`slackLists.items.list` with the client token) fails with `not_allowed_token_type` — don't try it.
- Sites in other stages (Site Complete, Design In Progress…) can match too; the search shows every stage — use whichever card matches and mention if it isn't in Top Priority Queue.

## Step 3 — Figma file links

The user's finished files are in their Figma recents. Use the same browser as Step 2 (signed in to Figma there? If not, fall back to Chrome).

1. Open `https://www.figma.com/files/recents-and-sharing` and wait ~3s for tiles to render.
2. Each file tile has an element `aria-label="<file name>, Design file"`. Filter by your keywords and read the **file key from the React fiber key** (`TileGridCard<fileKey>`):
   ```js
   const re=/springfield|rabun|…/i;
   [...document.querySelectorAll('[aria-label]')]
     .filter(e=>/, Design file$/.test(e.getAttribute('aria-label')) && re.test(e.getAttribute('aria-label')))
     .map(e=>{ let key=null; let f=e[Object.keys(e).find(k=>k.startsWith('__reactFiber'))];
       for(let i=0;i<15&&f&&!key;i++,f=f.return){ if(f.key&&/^TileGridCard/.test(f.key)) key=f.key.replace('TileGridCard',''); }
       return e.getAttribute('aria-label').replace(', Design file','')+' => '+key; }).join('\n')
   ```
   (`a[href]` on tiles is empty — tiles are click handlers, so the fiber key is the source.)
3. Link = `https://www.figma.com/design/<fileKey>`. Figma resolves the slug on open, so the bare key link is fine. **Verify one** by navigating to it and checking `document.title` is the expected file name (also confirms the key format) — then close any tab you opened (Chrome tabs are yours to clean up).
4. Use the **full file name from here** (not the truncated tab title) as the link text, minus the emoji.
5. If a site isn't in recents, search the file name in Figma's search or ask the user for the link. Don't invent keys.
6. Don't use the figma-console MCP (Desktop Bridge not connected) — the official `figma` MCP has no "recent files" call.

## Step 4 — Deliver

Reply with the full message in a rendered/markdown block (links inline), then a one-line note on anything odd (a site with no list match, a card outside Top Priority Queue, which browser was used). Don't mention the emoji. Don't post to Slack — the user pastes it into their monthly thread themselves.
