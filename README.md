# ds-assistant

A Claude Code skill that optimizes AI assistant behavior for data science work in R and Python.

## What it does

Loads targeted guidance based on the task at hand:

| Task | Reference loaded |
|------|-----------------|
| Any interaction | Communication style & code output rules |
| R / tidyverse code | R style, ggplot2 patterns, dplyr idioms |
| Python data science | polars, seaborn, plotnine patterns |
| Tool use / code execution | Safety rules, destructive-action warnings |
| Quarto documents or Shiny apps | Quarto formatting, Shiny guidance |
| Jupyter / Quarto notebooks | Notebook-specific tool protocols |

Uses progressive disclosure — only the relevant reference files are loaded per task, keeping context lean.

## Source

Skill content is sourced directly from [Positron](https://github.com/posit-dev/positron)'s official AI assistant prompts (`positron/src/vs/workbench/contrib/positronAssistant/common/prompts/chat/`), maintained by [Posit, PBC](https://posit.co). The wording follows Posit's originals closely; this repo reorganizes them for use as a Claude Code skill.

## Installation

Add to your Claude Code config (`.claude/settings.json` or equivalent):

```json
{
  "skills": [
    "https://github.com/chendakeng/claude-code-skill-ds-assistant/tree/main/skills/ds-assistant"
  ]
}
```

Or copy `skills/ds-assistant/` into `~/.claude/skills/`.

## License

Apache 2.0 — see [LICENSE](LICENSE).
