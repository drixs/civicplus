# CivicPlus

Tooling for CivicPlus government-website design and delivery work — a Chrome extension plus two collections of Claude Code skills, each scoped to a specific stage of the site-build workflow.

## Contents

### `mv3-toolkit/` — CivicPlus Internal Toolkit (Chrome extension)

Manifest V3 browser extension used by CivicPlus employees on live CivicPlus admin sites. Detects a CivicPlus site, then exposes on-load and on-demand tools for theme/widget setup, snippet and CSS deployment, fancy-button and graphic-link authoring, sitemap/timeline generation, and bulk content upload. Popup UI under `html/`, tools under `js/tools/`, config under `data/`.

### `ds-premium/` — Premium Customer Brand Template skills

Claude Code skills that rebuild a CivicPlus **premium** Customer Brand Template Figma file from a government site's own "References" section (and/or a supplied mockup). One skill per page region:

| Skill | Purpose |
|---|---|
| `/ds-header` | Header / top nav — one-tier vs two-tier, nav labels, hover recolor, socials |
| `/ds-body` | Homepage body — news, calendar, tabs, quick-link and utility bands |
| `/ds-footer` | Footer — matching group, contact/links, socials, background |
| `/ds-graphic-buttons` | Banner graphic-button row — style, labels, semantic icons, hover states |
| `/ds-colors` | Recolor premium template (raw fills, no variables) to the brand palette at WCAG AA |
| `/home-trans` | Full homepage rebuild from a base mockup using the file's design-system groups |

### `d10-transition/` — CivicStandard 11 / D10 transition skills

Claude Code skills for the D10 transition: recreating a current CivicPlus website inside a CivicStandard 11 template Figma file from a supplied mockup.

| Skill | Purpose |
|---|---|
| `/d10-trans` | Recreate a site in a CivicStandard 11 template — brand color variables (AA), banner/logo swap, navbar + graphic-button labels, footer |
| `/d10-tasks-today` | End-of-day Slack hand-off + EOD report of site files finished today |

`d10-transition/CLAUDE.md` holds the detailed Figma MCP workflow, component/node references, and hard-won execution gotchas for the mockup work.

## Usage

The skills are Claude Code skills (`.claude/skills/`). Invoke by slash command (e.g. `/ds-header`) inside the relevant subfolder, or describe the task and supply the Figma file key. Each skill's `SKILL.md` documents its exact trigger and inputs.

The extension loads unpacked: Chrome → `chrome://extensions` → Developer mode → **Load unpacked** → select `mv3-toolkit/`.
