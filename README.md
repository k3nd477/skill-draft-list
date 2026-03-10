# draft-list

Scan your Hugo project for draft content, review what's waiting to be published, and flip selected posts live — all from Claude Code.

## What It Does

- Finds all markdown files with `draft: true` in their frontmatter
- Displays a numbered list sorted by date with titles and paths
- Lets you select which drafts to publish (one, many, a range, or all)
- Sets `draft: false` and updates the `date` to today or a date you specify

## Installation

### As a Git Submodule (Recommended)

```bash
# From your project's .claude/skills directory
git submodule add https://github.com/k3nd477/skill-draft-list .claude/skills/draft-list
```

### Manual

Clone or copy this repository into your Claude Code skills directory:

```bash
~/.claude/skills/draft-list/
```

## Configuration

1. Copy the configuration template to your project root:
   ```bash
   cp config.template.json config.json
   ```

2. Edit `config.json` to match your project:
   ```json
   {
     "content_dir": "./content",
     "date_format": "YYYY-MM-DD"
   }
   ```

### Configuration Options

| Key | Default | Description |
|-----|---------|-------------|
| `content_dir` | `./content` | Root directory containing your Hugo markdown files |
| `date_format` | `YYYY-MM-DD` | Format used when writing the publish date |

If no `config.json` is found, sensible defaults are used automatically.

## Usage

### List all drafts

```
/draft-list
```

### List drafts and interactively publish

```
/draft-list --publish
```

### Publish with a specific date

```
/draft-list --publish 2026-03-15
```

### Example: List only

```
Draft Content
=============

  #   Title                        Date         Path
  --  ---------------------------  -----------  ----------------------------------------
  1   How to Use Hugo Shortcodes   2026-02-20   content/blog/hugo-shortcodes.md
  2   Episode 008: Alex Rivera     2026-02-28   content/episodes/0008-alex-rivera/index.md
  3   Getting Started Guide        (no date)    content/guides/getting-started.md

3 draft(s) found.
```

### Example: Publish mode

```
/draft-list --publish

Draft Content
=============

  #   Title                        Date         Path
  --  ---------------------------  -----------  ----------------------------------------
  1   How to Use Hugo Shortcodes   2026-02-20   content/blog/hugo-shortcodes.md
  2   Episode 008: Alex Rivera     2026-02-28   content/episodes/0008-alex-rivera/index.md
  3   Getting Started Guide        (no date)    content/guides/getting-started.md

3 draft(s) found.

Which drafts would you like to publish?
Enter numbers separated by commas, a range (e.g. 1-3), "all", or "none" to cancel:
> 1,2

Publish date: 2026-03-02 (today)
Press Enter to confirm, or type a date (YYYY-MM-DD) to use a different date:
>

Publish Complete
================

Published 2 file(s) with date 2026-03-02:
  ✓ How to Use Hugo Shortcodes       → content/blog/hugo-shortcodes.md
  ✓ Episode 008: Alex Rivera         → content/episodes/0008-alex-rivera/index.md

Errors: None
```

## Frontmatter Requirements

This skill reads and updates standard Hugo YAML frontmatter (delimited by `---`).

**Supported `draft` values:**
- `draft: true` — will be updated to `draft: false`
- `draft: True` — also recognized and normalized

**Date handling:**
- Date-only values (`2026-01-10`) are replaced with the new date
- Date-time values (`2026-01-10T00:00:00-07:00`) have only the date portion replaced; time and timezone are preserved
- If no `date` key exists, one is added

**Not supported:**
- TOML frontmatter (`+++`) — files using TOML are skipped with a warning

## Troubleshooting

**No drafts found**
- Confirm your `content_dir` points to the right directory
- Check that your files use `draft: true` (not `draft: "true"` as a string)

**File not updated**
- Verify write permissions on the content files
- Ensure frontmatter uses `---` delimiters, not `+++`

## Development

See `CLAUDE.md` for architecture notes and developer guidance.

## License

[Add your license information here]
