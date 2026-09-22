---
name: d10-tasks-today
description: Produce the end-of-day pair for D10 transition work — a Slack hand-off message listing the site files finished today with their reference-site links, plus a concise EOD report. Trigger with /d10-tasks-today or when the user asks for their EOD, daily wrap-up, or "what did I work on today" for CivicPlus site files.
---

# D10 Tasks Today — Slack hand-off + EOD report

Generate **two deliverables** for the day's D10 transition work:

1. **Slack message** — short greeting + the list of finished site files.
2. **EOD report** — a concise write-up of everything worked on.

Output both as plain text the user can copy. **Do not post to Slack** — the user sends it themselves.

---

## Step 1 — Find today's sessions

Use `mcp__ccd_session_mgmt__list_sessions` (limit ~25) and keep sessions whose `lastActivityAt` falls on today's date.

- The **D10 files** are the sessions with `cwd` ending in `d10-transition`.
- Sessions in other project dirs (e.g. `ds-premium`) are **different workflows** — do not list them as site files. Mention them in the EOD report's "Also touched" line only, and only if the user did work there today.
- A session title is the site name (e.g. `FL - Town of Micanopy`). A `🚧` prefix means in progress — note it, don't strip it silently.

If a title is ambiguous or a session looks unrelated, ask rather than guess.

## Step 2 — Get each file's Figma link

Search transcripts for the file key: `mcp__ccd_session_mgmt__search_session_transcripts` with query `figma.com/design`. Each D10 session's opening `/d10-trans` args carry the file URL.

Normalize every link to the site frame:

```
https://www.figma.com/design/<fileKey>/<File-Name>?node-id=158-863
```

`158-863` is the standard CivicStandard 11 site page node. Strip `&t=` tracking params.

## Step 3 — Get each file's reference site link

**Read it from the Figma file — never from memory, and never guess a domain.**

Every CS11 site page carries a TEXT node named **`Reference Links`** holding:

```
Reference site: https://www.example.gov/
Socials: None
```

Load `/figma-use`, then run this read-only script per file (the site page is the file's first page, so no page switch is needed):

```js
const page = figma.currentPage;
const hits = page.findAll(n => n.type === 'TEXT' && /https?:\/\//.test(n.characters))
  .map(n => ({ id: n.id, name: n.name, chars: n.characters }));
return { page: page.name, hits };
```

Take the hit whose `name` is `Reference Links`. Ignore the CivicPlus boilerplate text node (the one mentioning `civicplus.help` / `fonts.google.com/icons`).

Fan these out as **parallel `use_figma` calls — one per file, in a single message.**

If a file has no `Reference Links` node, print `Reference site: —` for it and say which file is missing one. Do not substitute a plausible domain.

## Step 4 — Slack message

```
Hello! I've finished these sites today, kindly check when you're free 🙏

[FL - Town of Micanopy](<figma link>)
Reference site: <site link>

[IA - Cherokee](<figma link>)
Reference site: <site link>

[MN - Becker Township](<figma link>)
Reference site: <site link>
```

Rules:
- One blank line between entries.
- Order by session activity, earliest finished first.
- Files still in progress (`🚧`) go in a separate `Still in progress:` block below the finished ones — don't imply they're ready for review.
- Keep the greeting to one line. No status tables, no emoji beyond the greeting.

## Step 5 — EOD report

Two sections, bullets only. Target **120–200 words total**.

```
Today:

* <thing worked on>
* <thing worked on>

Tomorrow:

* <thing likely next>
* <thing likely next>
```

### Today bullets
- **One bullet per site file**, named with its state prefix: `FL - Town of Micanopy — <what was distinctive>`.
- Distinctive means what actually varied on that file: palette direction, nav item count, GB count, anything reworked or unusual. `Green + dark-teal palette, nav 4 → 5 items, 6 GBs trimmed to 4` beats `set colors, set nav, set GBs`.
- **One bullet** covering the standard pass applied across all files, so each site line stays short — colors mapped to the 9 Illustrative variables with AA contrast, banner + logo, navbar + GB relabels, footer content, interior sync, Assets icon clones, export audit.
- **One bullet per flag** — real deviations or open decisions only, each traceable to the session (a contrast-forced color change, a missing asset, an unanswered question). No flags is fine; omit rather than write "none".
- Non-D10 work (e.g. `ds-premium` sessions) gets its own bullet, labeled with the file name and what was done.
- **Review / comment rounds** are real work — bullet them as `<File> — addressed <reviewer>'s comments`, adding a short clause on what changed only when the transcript actually shows it. Never invent the substance of someone else's feedback.

### Tomorrow bullets
Derive these — never invent commitments the user did not signal. Valid sources, in order:
1. **Files still marked `🚧`** in their session title → `Finish <site>`.
2. **Flags raised today that need the user's or a reviewer's decision** → `Confirm <the decision> on <site>`.
3. **Work the user explicitly said was next** anywhere in today's transcripts.
4. **Next sites from the queue**, only if the user named them today.

If none of these apply, write a single bullet: `* Next site files from the queue`. Do not pad with invented tasks or dates.

### Rules
- **Emit the EOD as plain text.** No markdown anywhere in it: no bold, italics, backticks, headings, tables, or markdown links. Bare `*` bullets and bare URLs only. It gets pasted into a plain-text field — markdown syntax shows up as literal characters.
- Bullets are fragments, not sentences — no trailing periods on short items.
- Keep `Today:` and `Tomorrow:` exactly as written, each followed by a blank line.
- No padding, no "productive day" filler, no word counts or metrics the user did not ask for.
- The Slack message (Step 4) keeps its `[Name](link)` format — that rule is for the EOD only.

---

## Gotchas

- **Date boundary:** "today" is the local date in `lastActivityAt`, not the last 24 hours. A session from late yesterday does not count.
- **Don't invent reference-site URLs.** Micanopy is `micanopytown.com`, not `micanopy.gov` — the pattern is unguessable. Always read the `Reference Links` node.
- **Session titles are the source of truth for site names**, including the state prefix format `XX - Name`.
- The user asked for **plain text** — emit the blocks bare, ready to paste. Don't wrap them in extra commentary.
