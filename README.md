# CivicPlus

Tooling for CivicPlus government-website design and delivery work — a Chrome extension plus two collections of Claude Code skills, each scoped to a specific stage of the site-build workflow.

## Contents

### `mv3-toolkit/` — CivicPlus Internal Toolkit (Chrome extension)

Manifest V3 browser extension used by CivicPlus employees on live CivicPlus admin sites. Detects a CivicPlus site, then exposes on-load and on-demand tools for theme/widget setup, snippet and CSS deployment, fancy-button and graphic-link authoring, sitemap/timeline generation, and bulk content upload. Popup UI under `html/`, tools under `js/tools/`, config under `data/`.

### `d10-pr/` — D10 premium site skills

Claude Code skills that rebuild a CivicPlus **premium** Customer Brand Template Figma file from a government site's own "References" section. One skill per page region:

| Skill | Purpose |
|---|---|
| `/d10-pr-header` | Header / top nav — one-tier vs two-tier, nav labels, hover recolor, socials |
| `/d10-pr-body` | Homepage body — news, calendar, tabs, quick-link and utility bands |
| `/d10-pr-footer` | Footer — matching group, contact/links, socials, background |
| `/d10-pr-gbs` | Banner graphic-button row — style, labels, semantic icons, hover states |
| `/d10-pr-colors` | Recolor premium template (raw fills, no variables) to the brand palette at WCAG AA |
| `/d10-pr-check` | Final-polish QA pass — verify every region against the References, flag gaps |

### `d10-st/` — D10 standard site skills

Claude Code skills for the D10 standard workflow: recreating a current CivicPlus website inside a CivicStandard 11 template Figma file from a supplied mockup.

| Skill | Purpose |
|---|---|
| `/d10-st-v2` | **Current.** Everything `/d10-st` does, plus the sanctioned design latitude — gradients, outlines, opacity, pseudo accents after headers, sourced hover colors, icon weight, banner crop/focal point, module presentation, CP banner color, accessibility sweep |
| `/d10-st` | Superseded by `/d10-st-v2`. Original scope — brand color variables (AA), banner/logo swap, navbar + graphic-button labels, footer |
| `/d10-st-check` | Final-polish QA pass — design fidelity *and* completeness: customization, colors, nav, banner, GB, footer, accessibility, exports |

`d10-st/CLAUDE.md` holds the detailed Figma MCP workflow, component/node references, and hard-won execution gotchas for the mockup work.

## Usage

The skills are Claude Code skills (`.claude/skills/`). Invoke by slash command (e.g. `/d10-pr-header`) inside the relevant subfolder, or describe the task and supply the Figma file key. Each skill's `SKILL.md` documents its exact trigger and inputs.

The extension loads unpacked: Chrome → `chrome://extensions` → Developer mode → **Load unpacked** → select `mv3-toolkit/`.
