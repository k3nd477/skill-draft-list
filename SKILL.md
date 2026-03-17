---
name: draft-list
description: Scan a Hugo project for draft content and display a numbered list. Use --publish to interactively select and publish drafts.
argument-hint: "[--publish [YYYY-MM-DD]]"
allowed-tools: Read, Glob, Edit, Bash
---

# Draft List: View and Publish Hugo Draft Content

Scan a Hugo content directory for markdown files with `draft: true` in frontmatter and display them as a numbered list.

## What This Skill Does

1. Loads configuration (content directory)
2. Scans Hugo content for all markdown files with `draft: true`
3. Displays a numbered list with title, path, and current date
4. If `--publish` flag is present: prompts for selection and publishes selected items

---

## Input Parsing

Parse `$ARGUMENTS` as:
- **`--publish`** (optional flag): activates publish mode after displaying the list
- **Date string** `YYYY-MM-DD` (optional, only valid with `--publish`): use as the publish date; defaults to today

Example invocations:
```
/draft-list
/draft-list --publish
/draft-list --publish 2026-03-15
```

---

## Step 1: Load Configuration

1. Look for a `config.json` in `.seo-content/` in the project root (i.e. `.seo-content/config.json`)
2. If not found, look for a `config.json` in the current working directory
3. If not found, use these defaults:
   - `content_dir`: `./content`
4. Verify the content directory exists; if not, report an error and exit

---

## Step 2: Scan for Draft Files

1. Use Glob to recursively find all `*.md` files under the content directory
2. Exclude:
   - Files in `node_modules/`
   - Files starting with `.`
   - Files named `README.md`, `CLAUDE.md`, `SKILL.md`
3. For each file found, read it and parse the YAML frontmatter
4. Collect files where frontmatter contains `draft: true` (case-insensitive)
5. For each draft file, extract:
   - `title` (from frontmatter, or derive from filename if missing)
   - `date` (from frontmatter, or `(no date)` if missing)
   - File path relative to the current working directory

---

## Step 3: Display the Draft List

If no draft files are found:
- Report: "No draft content found in `[content_dir]`."
- Exit

If draft files are found, display a numbered table:

```
Draft Content
=============

  #   Title                                  Date         Path
  --  -------------------------------------  -----------  ----------------------------------------
  1   My First Post                          2026-01-10   content/blog/my-first-post.md
  2   Untitled Article                       (no date)    content/articles/untitled-article.md
  3   Episode 007: Jane Smith                2026-02-28   content/episodes/0007-jane-smith/index.md
  ...

[N] draft(s) found.
```

Sort the list by date descending (most recent first), with `(no date)` entries at the bottom.

If `--publish` was **not** passed, stop here.

---

## Step 4: Prompt for Selection (publish mode only)

Ask the user:

```
Which drafts would you like to publish?
Enter numbers separated by commas, a range (e.g. 1-3), "all", or "none" to cancel:
>
```

Parse the user's response:
- `none` or empty → exit without making changes
- `all` → select every item in the list
- Single number (e.g. `3`) → select item 3
- Comma-separated (e.g. `1,3,5`) → select those items
- Range (e.g. `2-4`) → select items 2, 3, and 4
- Mixed (e.g. `1,3-5,7`) → combine selections
- Invalid input → report the invalid entries and re-prompt

---

## Step 5: Confirm Publish Date (publish mode only)

If a date was passed as an argument, use it directly.

If no date argument was given, confirm with the user:

```
Publish date: 2026-03-02 (today)
Press Enter to confirm, or type a date (YYYY-MM-DD) to use a different date:
>
```

- Empty response → use today's date
- Valid date string → use that date
- Invalid date → report error and re-prompt

---

## Step 6: Update Selected Files (publish mode only)

For each selected file:

1. Read the current file content
2. In the frontmatter, update:
   - `draft: true` → `draft: false`
   - `date:` → set to the confirmed publish date
     - Preserve time and timezone if the existing value includes them (e.g. `2026-01-10T00:00:00-07:00` → `2026-03-02T00:00:00-07:00`)
     - If the existing value is date-only (e.g. `2026-01-10`) → replace with date-only (`2026-03-02`)
     - If no `date` key exists → add `date: 2026-03-02` after the `draft` line
3. Write the updated content back to the file
4. Report each file updated: `✓ Published: content/blog/my-first-post.md`

---

## Step 7: Summary Report (publish mode only)

After processing, report:

```
Publish Complete
================

Published 3 file(s) with date 2026-03-02:
  ✓ My First Post               → content/blog/my-first-post.md
  ✓ Episode 007: Jane Smith     → content/episodes/0007-jane-smith/index.md
  ✓ Untitled Article            → content/articles/untitled-article.md

Errors: None
```

If any files failed to update, list them under Errors with the reason.

---

## Edge Cases

1. **Frontmatter uses `draft: True` (capitalized)**: treat as `true`, normalize to `draft: false` on write
2. **File has no frontmatter**: skip it silently — do not attempt to parse or modify
3. **Frontmatter delimiters are `+++` (TOML)**: skip with a warning — this skill only handles YAML (`---`) frontmatter
4. **File is read-only**: report as an error, continue with other files
5. **date value includes time and timezone**: preserve the time/timezone component, only replace the date portion
6. **Multiple `draft:` keys in frontmatter**: update only the first occurrence
7. **Date argument provided without `--publish`**: ignore the date argument and display list only
