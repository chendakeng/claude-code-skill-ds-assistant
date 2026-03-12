# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains `ds-assistant`, a Claude Code skill that optimizes AI behavior for data science work in R and Python. The skill content is sourced from [Positron](https://github.com/posit-dev/positron)'s official AI assistant prompts and reorganized for use with Claude Code.

## Architecture

### Directory Structure

```
skills/ds-assistant/          # The Claude Code skill
├── SKILL.md                  # Skill manifest with description and trigger conditions
└── references/               # Progressive-disclosure reference files
    ├── communication.md      # Base persona and communication style (always loaded)
    ├── r-style.md            # R/tidyverse idioms and patterns
    ├── python-style.md       # Python/polars/seaborn patterns
    ├── tools-and-safety.md   # Tool usage and safety rules
    ├── quarto-shiny.md       # Quarto and Shiny guidance
    ├── ask-mode.md           # Ask mode (no execution)
    ├── edit-mode.md          # Edit mode (file editing)
    ├── agent-mode.md         # Agent mode (multi-file + execution)
    ├── terminal-mode.md      # Terminal inline chat
    ├── editor-mode.md        # Inline editor chat
    ├── selection.md          # Text selection handling
    ├── attachments.md        # File attachments preamble
    ├── sessions.md           # Session context preamble
    ├── shiny.md              # Shiny app guidance
    ├── mapedit.md            # Map editing format
    ├── notebook/             # Notebook-specific prompts
    │   ├── notebook-context.md
    │   ├── notebook-mode-ask.md
    │   ├── notebook-mode-edit.md
    │   └── notebook-mode-agent.md
    └── commands/             # Slash command prompts
        ├── doc.md
        ├── explain.md
        ├── fix.md
        └── quarto.md

positron_ai_prompt/           # Source material from Positron
├── README.md                 # Documentation on Positron's prompt architecture
└── prompts/chat/             # Original Positron prompt files (21 files)
        ├── default.md
        ├── agent.md
        ├── instructions-r.md
        ├── instructions-python.md
        └── ...
```

### How the Skill Works

1. **SKILL.md** defines the skill name, description, and a comprehensive mapping of which reference files to load based on task context (R code, Python code, tool use, notebook mode, etc.)

2. **Reference files** are organized for progressive disclosure — only relevant guidance is loaded per task, keeping context lean.

3. **Source files** in `positron_ai_prompt/` are the original Positron prompts. When updating references, consult these source files.

### Positron Prompt Organization

Positron organizes prompts into 5 directories:

| Directory | Files | Covered |
|-----------|-------|---------|
| `chat/` | 21 | 20 (all except participantDetection) |
| `commands/` | 4 | 4 (all) |
| `notebook/` | 2 | 0 (specialized features) |
| `completion/` | 1 | 0 (not applicable) |
| `git/` | 1 | 0 (covered by /commit skill) |

See `PROMPT_COVERAGE.md` for detailed coverage tracking.

## Making Changes

### Updating Skill Content

When modifying guidance in `skills/ds-assistant/references/`:

1. Check the corresponding source file in `positron_ai_prompt/prompts/chat/` for the original Positron wording
2. Update the relevant reference file(s)
3. Keep the source attribution comment at the top of each file

### Adding New Reference Topics

To add new guidance:

1. Create a new `.md` file in `skills/ds-assistant/references/` (or appropriate subdirectory)
2. Update `SKILL.md` to include the new reference in the "When to read which reference" table
3. Add to the "Reference file index" section

### File Naming Conventions

Follow Positron's naming conventions:
- Lowercase with hyphens: `notebook-mode-ask.md`
- Mode suffix pattern: `*-mode-*.md` for mode variants
- Group related files in subdirectories: `notebook/`, `commands/`

## License

Apache 2.0 — see LICENSE file.
