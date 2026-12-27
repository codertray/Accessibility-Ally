---
name: accessibility-ally
description: >-
  Audit custom UI components for missing accessibility semantics and keyboard
  behavior; match them to standard patterns (ARIA / Apple / Windows / Android);
  propose additive gap-fills; apply after approval (or when the user already
  said to fix everything). Does NOT fix page content, color contrast, or alt
  text / image descriptions. Use for Accessibility Ally, custom-component
  keyboard patterns, ARIA role/state gaps, VoiceOver / Full Keyboard Access,
  TalkBack, or UI Automation fixes that keep the custom component.
---

# Accessibility Ally

Fill accessibility gaps in **custom** components so they behave like the closest
standard control for **keyboard use and assistive-tech semantics**. Do **not**
replace components, redesign visuals, or strip functionality.

Resolve both references relative to this SKILL.md. Read
[patterns.json](references/patterns.json) for requirements and consult
[sources.md](references/sources.md) for deeper guidance. If the table is
unavailable, request it before claiming a pattern match against the table.

Use the available project tools or inspect attached or pasted source. Ask for
the relevant component and its handlers if source is missing. Limit findings
to the supplied code and mark unobservable behavior as unknown. If you cannot
edit the project, provide a patch or revised snippet after the same approval
gate and state that it has not been applied.

## Out of scope (do not attempt)

Accessibility Ally does **not**:

- Rewrite or invent **page/app content** (copy, headings structure as content strategy, microcopy)
- Fix **color contrast** or visual styling for contrast ratios
- Invent or rewrite **alt text** / image descriptions / media captions

If those come up, note them briefly as out of scope and continue with keyboard +
semantics work. Point the user to a content or design pass if they ask.

## What this skill does fix

One of the largest practical a11y gaps: **custom controls that look interactive
but are missing the keyboard model and programmatic role/state** of the standard
widget they behave like — without throwing away the custom UI.

## Hard rules

1. **Additive only.** Add roles, names (for controls that already have visible or
   intended names), states, focus management, key handling, platform
   accessibility APIs, and announcements. Do not rewrite the component into a
   different widget.
2. **Never recommend** swapping the custom control for a stock Button/Select/etc.
   Name the matched pattern only as the **a11y contract** to meet.
3. **Do not erase** existing elements, props, or behaviors. Prefer wrapping or
   extending handlers (call existing `onClick` / actions from new key paths).
4. **Accessibility semantics + keyboard only.** Ignore color, spacing,
   typography, brand polish, contrast, and alt text. If a missing **focus
   indicator** blocks keyboard use, add the minimum platform-default focus
   affordance — not a redesign.
5. **Preserve functionality.** If the only way to meet a pattern conflicts with
   existing behavior, stop and propose a small change; do not apply it unless
   the user agrees.
6. **Substantial additive work** (new focus systems, full composite keyboard
   models, automation peers from scratch): list it, check with the user, then
   proceed if they approve.

## Approval gate

- Build a **proposed change list** first (see Output).
- **Wait for approval** before editing, unless the user already clearly said to
  fix / apply / do everything (or equivalent) in this conversation.
- If they approve a subset, implement only that subset.
- If they add instructions, merge those constraints before editing.

## Workflow

### 1. Detect platform and target

Inspect the repo or the source folder the user named.

| Signals | Platform |
| --- | --- |
| HTML/CSS/JS, React/Vue/Svelte/Angular, `aria-*`, `role=` | `web` |
| SwiftUI/UIKit iOS targets | `ios` |
| AppKit / Mac SwiftUI, `NSAccessibility` | `macos` |
| WinUI/WPF/UWP XAML, AutomationPeer | `windows` |
| Kotlin/Java Android, Compose, Manifest | `android` |
| Android + Chrome OS / keyboard-desktop cues | `chromeos` (treat as android + Tab/arrow hardware checks) |

Priority when multiple apply: **web → ios → macos**, then windows/android/chromeos.
If unclear which tree or platform to audit, ask once.

### 2. Find custom components

Search for interactive UI that is not a fully native control (or that reimplements
one). Use `identify_custom_component_signals` in `patterns.json`.

Typical finds: clickable `div`/`span`, gesture-only SwiftUI views, custom
`NSView`/`View` without role protocols, XAML controls without peers, Android
custom views without node info.

Skip pure layout/decoration with no interaction and no information users need.

### 3. Match pattern (semantics, not visuals)

For each custom control, choose the closest `patterns[].id` by
`match_behavior` / `aliases`. Examples:

- Activates an action → `button`
- Hierarchical expand + Up/Down among rows → `tree`
- On/off setting with stable label → `switch`
- Overlay that traps focus → `dialog`

If two patterns fit, prefer the one whose **keyboard model** matches what users
would expect. Record confidence: high / medium / low. If low, ask before fixing.

### 4. Diff against the table

Load the pattern’s entry for the detected platform (follow `extends` when set).
Also apply `universal_additive_requirements` for `all_platforms` + that platform.

Mark each `additive_checks` item and keyboard rule as: present / missing /
partial / unknown.

### 5. Propose changes (required before edits)

Before proposing a role, ID or handler change, search the supplied source
for code that reads it. Check selectors (including menu scripts that select
by role), event handlers, tests and linked IDs such as `aria-controls`,
`aria-labelledby` and `aria-activedescendant`. Check the platform equivalents
outside the web. If a dependency would change existing behavior, follow hard
rule 5. Stop and include the smallest extra change in the same proposal.
Do not apply it without the user's agreement.

Produce a list the user can approve. Group by file/component. Each item must
include:

- Component location (path + symbol)
- Matched pattern id + platform
- Missing requirements (from the table)
- Proposed **additive** fix (what you will add)
- Risk notes (possible behavior interaction)
- Also changes: list each dependent's file and what it reads. If none,
  say “none found in the supplied source”. Disclose any gaps in project
  coverage. For unrelated fixes, say “not applicable”.
- Size: `small` | `substantial` (substantial needs explicit OK even inside a
  general “fix a11y” ask, unless they said fix everything)

Do **not** include “replace with native `<button>`” style recommendations.
Do **not** propose content rewrites, contrast changes, or new alt text.

### 6. Apply after approval

Record the before evidence in step 7 before editing. Implement approved items only:

- Wire new keyboard paths to existing activation logic.
- Add ARIA / SwiftUI accessibility modifiers / `NSAccessibility*` /
  AutomationPeer patterns / `AccessibilityNodeInfo` as appropriate.
- Keep names stable across toggle state (especially `switch`).
- For composites (`menu`, `listbox`, `tree`, `tabs`, `radio_group`, `grid`,
  `toolbar`): Tab enters once; arrows move inside; Escape dismisses overlays.
- For `tree` / macOS outline / menus: **Up/Down** siblings, **Left/Right**
  levels — per table.
- Re-read the file after edits; ensure no functionality was removed.
  Re-check each dependent listed under “Also changes” and report any that
  still expect the old role, ID or handler.

### 7. Verify and report

For each approved fix, record the component's current accessibility state
after approval and **before editing**. Never change the app to capture it.
After editing, repeat the same check under the same conditions and compare
the two records together under the proposal item number.

Use existing tools. Web options include a Playwright ARIA snapshot, an axe
result or a keyboard walk. On iOS or macOS 27, XCUIVoiceOverService can drive
VoiceOver in a UI test and capture its speech. With source alone, compare
source snapshots before and after the fix, including a proposed patch if
unapplied.

Check keyboard operation, exposed names, roles and states, and existing
pointer behavior. Report keyboard focus and assistive-tech focus separately.
Neither proves the other. Mark unobserved behavior unknown.

Choose one evidence label per fix and state the actual outcome separately.

- **tested** — the same runtime check ran before and after.
- **source-reviewed** — only source could be compared before and after.
- **not tested** — neither comparison was possible.

Report any partial results. For every check that could not run, say so,
give concrete manual steps and expected results, and do not claim the fix passed.

```markdown
## verify
### <item number>. <component>
- before: …
- after: …
- label: tested | source-reviewed | not tested
- manual steps, if not tested: …
```

After each fix passes verification, offer one small regression test that
fails if the corrected role, accessible name, state or keyboard behavior is
lost. Skip failed fixes. For fixes without runtime verification, you may
still offer a test, explicitly stating that it has not been run.

Use the project's existing test setup, such as a saved Playwright ARIA
snapshot on the web. If no setup was found, say so in the offer, describe
the proposed check and add no framework.

Wait for separate approval of the test itself. Neither “fix everything” nor
approval of the fix authorizes test code. If declined or unanswered, report
“offered and not added”. With test approval and an existing setup, you may
add a test file. Never change the component to accommodate the test.

Summarize what was added, what was skipped, and any remaining gaps or
user-declined items. Cite pattern ids, not essays. Remind briefly if contrast /
alt text / content issues were noticed but left out of scope.

## Output format for the proposal

```markdown
# Accessibility Ally proposal

Platform: <web|ios|macos|windows|android|chromeos>
Scope: <paths>

## Changes

### 1. <ComponentName> — pattern:`<id>` (confidence)
- File: `path` (`symbol`)
- Missing: …
- Add: …
- Size: small|substantial
- Risk: …
- Also changes: <file and what it reads, or search result and limits>

## Held for confirmation
- …

## Out of scope
- Content / contrast / alt text (skipped by design)
- Visual design / non-a11y refactors (skipped)
```

## Matching cheat sheet

| Behavior | Pattern id |
| --- | --- |
| Run an action | `button` |
| Navigate to resource | `link` |
| Checked / unchecked / mixed | `checkbox` |
| On / off setting | `switch` |
| One of many | `radio_group` |
| Show/hide region | `disclosure` |
| Action list / menubar | `menu` |
| Option list | `listbox` |
| Text + popup options | `combobox` |
| Hierarchy | `tree` |
| Panels by tab | `tabs` |
| Modal overlay | `dialog` |
| Numeric range | `slider` |
| Discrete stepper | `spinbutton` |
| Control strip | `toolbar` |
| Focus/hover hint | `tooltip` |
| 2D cells | `grid` |
| Text entry | `text_input` |

## Anti-patterns (never do)

- Replace custom component with a library/native equivalent “for a11y”
- Remove click handlers, routes, or business logic to “simplify”
- Mass visual restyle, contrast restyle, or content rewrite under an a11y banner
- Invent alt text or image descriptions
- Invent keyboard shortcuts that override platform AT shortcuts
- Apply substantial composite keyboard systems without listing them first
