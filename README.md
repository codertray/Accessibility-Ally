# Accessibility Ally

Agent skill (also packaged as a Cursor plugin) that audits **custom** UI components and fills missing
**keyboard behavior** and **accessibility semantics** so they match the closest
standard control pattern — without replacing those components.

It targets one of the largest real-world accessibility gaps: custom widgets that
work with a pointer but are incomplete for keyboard and assistive technologies.

## What it does

1. Detects platform (web, iOS, macOS, Windows, Android, Chrome OS)
2. Finds custom interactive components in the source tree
3. Matches each to a standard pattern (WAI-ARIA APG, Apple HIG / SwiftUI / AppKit, Windows UI Automation, Android / Chrome OS)
4. Diffs against a bot-readable requirements table
5. Lists proposed **additive** changes for approval (or proceeds if you already said to fix everything)
6. Adds roles, states, focus, and key handling — keeping your custom UI and behavior

## What it does **not** do

- Rewrite **content** / copy
- Fix **color contrast**
- Invent or rewrite **alt text** / image descriptions

Those need a separate content or design pass.

## Install

### Codex and Google Antigravity

Copy the entire `skills/accessibility-ally` folder from this repository into
`.agents/skills/` in the project you want to audit. The resulting path should
be `.agents/skills/accessibility-ally/SKILL.md`, with `references/` beside it.
In Codex you can also install under `~/.agents/skills/` for personal use.

### ChatGPT and other agents

Where ChatGPT Skills uploads are enabled, zip the standalone folder from
this repository and upload it through Skills.

```bash
(cd skills && zip -r ../accessibility-ally.zip accessibility-ally)
```

For other Agent Skills clients, install the same complete folder in the
client’s skill directory. For a single chat without installation, attach
`SKILL.md`, `patterns.json`, `sources.md` and your component source, then
ask the agent to follow Accessibility Ally.

To check setup, ask for a proposal only on
`<div onClick={save}>Save</div>` in React. Expect the web button pattern,
missing role, keyboard focus and Enter/Space activation, with no edits.

### Cursor marketplace (after listing)

In Cursor: **Customize → Plugins** (or Skills), search **Accessibility Ally**, install.

Or: `/add-plugin accessibility-ally`

### Cursor local (development)

```bash
mkdir -p ~/.cursor/plugins/local
ln -s /absolute/path/to/this/repo ~/.cursor/plugins/local/accessibility-ally
```

Reload the window, then ask the agent to run **Accessibility Ally** on a project.

### Cursor personal skill only

```bash
mkdir -p ~/.cursor/skills
cp -R skills/accessibility-ally ~/.cursor/skills/accessibility-ally
```

## Usage

> Use Accessibility Ally on this repo.

The skill proposes a change list first. Approve all, a subset, or add constraints
before it edits.

## Package layout

```
.cursor-plugin/plugin.json
skills/accessibility-ally/
  SKILL.md
  references/patterns.json
  references/sources.md
assets/logo.svg
```

## Priority platforms

Web, iOS, and macOS first; Windows, Android, and Chrome OS included.

## Publish / marketplace

1. Host this repo as a **public** Git repository.
2. Submit at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).
3. After review it appears on [cursor.com/marketplace](https://cursor.com/marketplace).

Team-only: copy the skill to `~/.cursor/skills/accessibility-ally`, then
**Customize → Skills → Publish**.

For help designing a **Grok Bot** that wraps this skill, open
[Dr. Eggbot](https://cursor.com/marketplace) (search **Dr. Eggbot**) or your
team’s bot marketplace. Dr. Eggbot designs bots; it does **not** submit Cursor
plugins for you — use the publish form above for a public plugin listing.

## License

MIT © Tray Cook
