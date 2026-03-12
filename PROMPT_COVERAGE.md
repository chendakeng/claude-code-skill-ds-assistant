# Positron Prompt Coverage

This document tracks which Positron prompts are covered in the ds-assistant skill.

## Coverage Summary

**Total Positron prompts:** 29 files across 5 directories
**Covered in skill:** 24 files
**Missing:** 5 files (completion and git prompts)

---

## Chat Prompts (`chat/`): 21 files

| File | Status | Skill Reference |
|------|--------|-----------------|
| `agent.md` | ✅ | `references/agent-mode.md` |
| `ask.md` | ✅ | `references/ask-mode.md` |
| `attachments.md` | ✅ | `references/attachments.md` |
| `default.md` | ✅ | Merged into `communication.md` |
| `edit.md` | ✅ | `references/edit-mode.md` |
| `editor.md` | ✅ | `references/editor-mode.md` |
| `instructions-python.md` | ✅ | `references/python-style.md` |
| `instructions-r.md` | ✅ | `references/r-style.md` |
| `mapedit.md` | ✅ | `references/mapedit.md` |
| `notebook-mode-agent.md` | ✅ | `references/notebook/notebook-mode-agent.md` |
| `notebook-mode-ask.md` | ✅ | `references/notebook/notebook-mode-ask.md` |
| `notebook-mode-edit.md` | ✅ | `references/notebook/notebook-mode-edit.md` |
| `notebook.md` | ✅ | `references/notebook/notebook-context.md` |
| `participantDetection.md` | ⚠️ | Not included (internal routing) |
| `quarto.md` | ✅ | Merged into `references/quarto-shiny.md` |
| `selection.md` | ✅ | `references/selection.md` |
| `sessions.md` | ✅ | `references/sessions.md` |
| `shiny.md` | ✅ | `references/shiny.md` |
| `terminal.md` | ✅ | `references/terminal-mode.md` |
| `tools.md` | ✅ | Merged into `references/tools-and-safety.md` |
| `warning.md` | ✅ | Merged into `references/tools-and-safety.md` |

---

## Commands (`commands/`): 4 files ✅

| File | Status | Skill Reference |
|------|--------|-----------------|
| `doc.md` | ✅ | `references/commands/doc.md` |
| `explain.md` | ✅ | `references/commands/explain.md` |
| `fix.md` | ✅ | `references/commands/fix.md` |
| `quarto.md` | ✅ | `references/commands/quarto.md` |

---

## Notebook (`notebook/`): 2 files

| File | Status | Notes |
|------|--------|-------|
| `ghost-cell.md` | ❌ | Ghost cell generation (specialized feature) |
| `suggestions.md` | ❌ | Inline suggestions (specialized feature) |

---

## Completion (`completion/`): 1 file

| File | Status | Notes |
|------|--------|-------|
| `fim.md` | ❌ | Fill-in-middle completion (not applicable to Claude Code) |

---

## Git (`git/`): 1 file

| File | Status | Notes |
|------|--------|-------|
| `commit.md` | ❌ | Commit message generation (covered by /commit skill) |

---

## Not Included (Intentionally)

These prompts are not included because they serve specialized purposes that don't apply to Claude Code:

1. **`participantDetection.md`** - Internal routing mechanism for Positron's participant system
2. **`fim.md`** - Fill-in-middle completion for IDE autocomplete (not applicable)
3. **`ghost-cell.md`** - Ghost cell generation for notebooks (Positron-specific feature)
4. **`suggestions.md`** - Inline code suggestions (IDE-specific feature)
5. **`commit.md`** - Commit message generation (covered by Claude Code's built-in /commit skill)

---

## Skill Structure

```
skills/ds-assistant/
├── SKILL.md
└── references/
    ├── agent-mode.md
    ├── ask-mode.md
    ├── attachments.md
    ├── commands/
    │   ├── doc.md
    │   ├── explain.md
    │   ├── fix.md
    │   └── quarto.md
    ├── communication.md
    ├── edit-mode.md
    ├── editor-mode.md
    ├── mapedit.md
    ├── notebook/
    │   ├── notebook-context.md
    │   ├── notebook-mode-agent.md
    │   ├── notebook-mode-ask.md
    │   └── notebook-mode-edit.md
    ├── python-style.md
    ├── quarto-shiny.md
    ├── r-style.md
    ├── selection.md
    ├── sessions.md
    ├── shiny.md
    ├── terminal-mode.md
    └── tools-and-safety.md
```

23 reference files organized following Positron's prompt architecture.
