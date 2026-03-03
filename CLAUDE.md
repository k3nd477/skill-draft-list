# CLAUDE.md

Developer guidance for the `draft-list` skill.

## Overview

`draft-list` is an instruction-based Claude Code skill that scans a Hugo project for markdown files with `draft: true` in YAML frontmatter, presents them as an interactive numbered list, and updates selected files to `draft: false` with a refreshed publish date.

## Architecture

Follows the standard K3ND477 instruction-based skill pattern:
- **No executable code** — Claude interprets `SKILL.md` directly
- **YAML frontmatter** in `SKILL.md` defines name, description, argument-hint, and allowed tools
- **Configuration-driven** via `config.template.json` → user copies to `config.json`
- **Modular** — installable as a git submodule into any Claude Code project

## Skill Behavior

### Invocation

```
/draft-list [YYYY-MM-DD]
```

The optional date argument pre-fills the publish date, skipping the date confirmation prompt.

### Processing Flow

1. **Config load** — reads `config.json` or falls back to defaults (`./content`, `YYYY-MM-DD`)
2. **Glob scan** — recursively finds `*.md` files under `content_dir`
3. **Frontmatter parse** — reads each file, extracts YAML between `---` delimiters
4. **Filter** — collects files where `draft: true` (case-insensitive)
5. **Display** — numbered table sorted by date descending, `(no date)` at bottom
6. **Selection** — user enters numbers, ranges, `all`, or `none`
7. **Date confirm** — user confirms or overrides publish date
8. **Edit** — for each selected file, replaces `draft: true` with `draft: false` and updates `date:`
9. **Summary** — reports successes and any errors

### Frontmatter Editing Rules

The skill uses targeted string replacement — it does not re-serialize the entire frontmatter block. This preserves formatting, comments, and key ordering.

- `draft: true` → `draft: false` (replaces first occurrence only)
- `date: YYYY-MM-DD` → `date: [new-date]`
- `date: YYYY-MM-DDTHH:MM:SS±TZ` → `date: [new-date]THH:MM:SS±TZ` (preserve time/zone)
- If no `date:` key exists → insert `date: [new-date]` immediately after the `draft:` line

### Allowed Tools

| Tool | Purpose |
|------|---------|
| `Read` | Read markdown file contents |
| `Glob` | Find `*.md` files recursively |
| `Edit` | Update `draft` and `date` in frontmatter |
| `Bash` | Create output directories if needed (minimal use) |

### Exclusions

Files excluded from scanning:
- Anything inside `node_modules/`
- Dotfiles (`.filename`)
- `README.md`, `CLAUDE.md`, `SKILL.md`

### TOML Frontmatter

Files using `+++` delimiters are skipped with a warning. Only YAML (`---`) frontmatter is supported.

## Configuration Schema

```json
{
  "content_dir": "./content",
  "date_format": "YYYY-MM-DD"
}
```

`date_format` is currently informational — the skill always writes ISO 8601 date strings. This key is reserved for future format flexibility.

## Testing

Since there is no executable code, testing is manual:

1. Create sample markdown files with `draft: true`, `draft: false`, and no `draft` key
2. Include files with date-only and date-time frontmatter values
3. Include files with no `date` key
4. Invoke `/draft-list` and verify:
   - Only `draft: true` files appear
   - Sort order is date descending
   - Selection parsing handles numbers, ranges, commas, `all`, `none`
   - Updated files have correct `draft: false` and updated date
   - Time/timezone is preserved when present

### Edge Cases to Test

- `draft: True` (capitalized) — should be recognized and normalized
- No frontmatter — file should be silently skipped
- TOML frontmatter (`+++`) — should be skipped with warning
- Read-only file — should report error and continue
- File with no `date` key — should add `date:` after `draft:`
- All drafts selected via `all`
- No drafts found — clean exit message

## Related Skills

This skill works well alongside:
- **episode-prep** — creates episode stubs with `draft: true`; use `draft-list` to publish them
- **seo-content-drafts** — generates article drafts; use `draft-list` to manage publication

## Maintenance Notes

- If Hugo changes its frontmatter conventions, update the date-time parsing rules in `SKILL.md`
- The `date_format` config key is reserved for future use — do not remove it
- Breaking change: any change to how `draft` or `date` keys are written is a breaking change for Hugo builds
