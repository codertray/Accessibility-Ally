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

### Codex, Google Antigravity and Claude Code

Copy the complete `skills/accessibility-ally/` folder into **one** of the
directories below. Project paths start at the root of the project you want
to audit. Personal paths start in your home directory (`~`).

| Agent | Project directory | Personal directory |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` | `~/.agents/skills/` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `.agents/skills/` | `~/.gemini/config/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` |

For example, a project install for Claude Code puts `SKILL.md` at
`.claude/skills/accessibility-ally/SKILL.md`, with `references/` beside it.
For other Agent Skills clients, copy the same folder into their skill directory.

### ChatGPT Skills

Check **Skills → Add** in your ChatGPT account. If **Upload from your computer**
is available, follow the steps below to install Ally for your own use.
This does not publish Ally to a workspace or the public plugin directory.

[OpenAI’s Skills guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
lists eligible Business, Enterprise, Edu and Healthcare users and notes that
availability varies by product and workspace settings. On personal plans,
including Plus, check for the upload option too. If it is unavailable, see
[Use in a single chat](#use-in-a-single-chat).

From the repository root, package the standalone skill.

```bash
(cd skills && zip -r ../accessibility-ally.zip accessibility-ally)
```

Select **Skills → Add → Upload from your computer** and choose the ZIP.

### Use in a single chat

Attach the complete `skills/accessibility-ally/` folder if supported, or
attach the ZIP above if the agent can extract it. Otherwise, attach these
three files individually or paste their contents labeled with these paths.

- [SKILL.md](skills/accessibility-ally/SKILL.md)
- [references/patterns.json](skills/accessibility-ally/references/patterns.json)
- [references/sources.md](skills/accessibility-ally/references/sources.md)

Include your component and its handlers. Ask the agent to follow `SKILL.md`,
treat the two reference attachments as files in `references/`, and confirm
it can read the pattern table before proposing changes.

### Check setup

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
