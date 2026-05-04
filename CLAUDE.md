# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code (and OpenCode) skill that removes AI writing patterns from text. The skill ships as a single file: `SKILL.md`. Users install it by cloning into `~/.claude/skills/humanizer/`.

There is no build step, no package manager, and no test suite. The deliverable is the skill file itself.

## Testing changes

To test edits to `SKILL.md`, install it locally and invoke it in Claude Code:

```bash
cp SKILL.md ~/.claude/skills/humanizer/SKILL.md
```

Then use `/humanizer` in a Claude Code session with a sample of AI-generated text. The skill's two-stage process (draft → audit → final) should produce clearly less AI-sounding output.

Quick mode (`--quick`) skips the audit loop; standard mode is the default.

## SKILL.md structure

The file has two sections:

1. **YAML frontmatter** — declares metadata (`name`, `version`, `description`, `license`, `compatibility`) and `allowed-tools` (the tools the skill may invoke). Changes here affect how Claude Code loads and exposes the skill.

2. **Skill body** — the behavioral specification Claude follows when the skill is invoked. Organized as:
   - Input mode detection (pasted text / single file / glob)
   - Voice calibration (optional user writing sample)
   - Personality and soul guidance
   - 29 numbered anti-patterns with before/after examples
   - Process steps (quick mode vs standard mode)
   - Output format

## Key design constraints

- **Protected regions** — code blocks, inline code, YAML frontmatter, and URLs must never be rewritten. The skill explicitly marks these as untouchable before processing prose.
- **Two-pass standard mode** — draft, then self-critique ("What makes this obviously AI generated?"), then final revision. This loop is intentional and must be preserved; `--quick` is the escape hatch.
- **Voice calibration** — when the user supplies a writing sample, the rewrite should match their existing style rather than applying generic "clean" output. This is distinct from just removing bad patterns.
- **Pattern numbering** — the 29 patterns are numbered and referenced in output ("Changes made" summaries). Keep numbering consistent if adding or removing patterns.
