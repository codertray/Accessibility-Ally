# Publishing Accessibility Ally

Cloud agents cannot list a plugin on the marketplace or return a live listing
URL. You finish publish in the Cursor UI (or with Dr. Eggbot for a Grok Bot
wrapper).

## A. Public Cursor marketplace (recommended for a skill/plugin)

1. Create a **public** GitHub repo, e.g. `https://github.com/codertray/Accessibility-Ally`.
2. Push this project (entire tree: `.cursor-plugin/`, `skills/`, `assets/`, `README.md`, `LICENSE`).
3. Open **https://cursor.com/marketplace/publish** and submit that repo.
4. Wait for Cursor review. When approved it appears at **https://cursor.com/marketplace**.

Template reference: https://github.com/cursor/plugin-template

## B. Team marketplace (fast, team-only)

1. Copy `skills/accessibility-ally` to `~/.cursor/skills/accessibility-ally`.
2. In Cursor: **Customize → Skills** → open **Accessibility Ally** → **Publish**.

## C. Grok Bot via Dr. Eggbot

1. Install / open **Dr. Eggbot** from the marketplace (search “Dr. Eggbot”).
2. Ask it to design a bot that includes the Accessibility Ally skill (point it at this repo or paste `SKILL.md`).
3. Publish that bot through Grok Bot / Connect apps flows as Dr. Eggbot instructs.

This path ships a **bot**, not the Cursor plugin listing. For the coding-agent
skill marketplace entry, still do **A** or **B**.
