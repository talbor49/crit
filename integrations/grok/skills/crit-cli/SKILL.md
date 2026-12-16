---
name: crit-cli
description: Use when an agent needs to author or reply to crit inline comments programmatically (including multi-agent workflows commenting on shared code/plans/docs/proposals), sync a crit review to or from a GitHub PR or GitLab MR, or read/interpret a crit review JSON file. Covers crit comment, crit describe, crit pull, crit push, review file format, severity tags, and resolution workflow. Not for invoking an interactive review loop — that's the `crit` skill.
user-invocable: false
---

# Crit CLI Reference

> If a plan was just written and the user said "crit" or "review", use the `$crit` skill instead — it covers the full review loop. This skill covers CLI operations like `crit comment` and `crit pull`/`push`.

Comments have three scopes:

- **Line comments** (`scope: "line"`) — tied to specific lines, stored in `files.<path>.comments`
- **File comments** (`scope: "file"`) — about a file overall, stored in `files.<path>.comments` with `start_line: 0`
- **Review comments** (`scope: "review"`) — general feedback, stored in the top-level `review_comments` array

The review file path is shown by `crit status`.

## Reading comments

When `crit` completes a review round, read **stdout** and follow its instructions. Unresolved comments are often embedded in that prompt as JSON. Check **stderr** for `approved: true` or `approved: false`.

When you need to read comments separately:

```bash
crit comments            # human-readable, unresolved only (default)
crit comments --json     # flat JSON for agents
crit comments --all      # include resolved comments
crit comments --plan <slug>   # plan reviews
crit comments [path]     # explicit review.json or .crit directory
```

Review-level comments are listed first — easy to miss in raw `review.json`. Uses the same review resolution as `crit comment` (`--output`, `--plan`, daemon session).

## Review header (`crit describe`)

Give the reviewer a title and summary above the file list so they know what they are looking at
before they scroll. Set it right after the review opens.

```bash
crit describe --title 'PR #412 — fix the auth token refresh race' \
  --body '**What changed:** the refresh path now holds the mutex for the whole round trip.

**Review focus**
- `internal/auth/refresh.go` — the lock now spans a network call'

crit describe --title 'PR #412' --file summary.md   # body from a file ("-" reads stdin)
crit describe --clear                               # remove it
```

The body is markdown. Add `--session <id>` when several sessions match (same rule as `crit comment`).
Setting it on a live session updates the open tab immediately — no reload.

## Severity tags on comments

A comment whose **first line** starts with a severity tag renders as a coloured badge plus a bold
headline, with the tag stripped from the body:

| Tag | Colour |
|---|---|
| `[Critical]` | red |
| `[Important]` | yellow |
| `[Suggestion]` | green |
| `[Missing test]` | blue |
| `[Simplification]` (or `[Sim]`) | purple |

```bash
crit comment src/auth.go:42 '[Critical] Nil deref when the tenant is missing

Why it matters: every request on a fresh tenant panics before the handler runs.'
```

Put the claim on the tag's line — that line becomes the headline. Untagged comments render normally.

**Don't write "Reply `fix` to apply, `skip` to decline" into comment bodies.** Every comment has
**Fix**, **Skip** and **PR comment** buttons in its reply box; one click posts that reply and
advances to the next comment. So a bare `fix` or `skip` reply is a deliberate decision, not a
truncated one — treat `fix` as accept and `skip` as decline. **PR comment** posts
"comment inline on the github PR for me as a separate comment": escalate that finding to an inline comment on the GitHub PR.

## Multiple active sessions

When more than one review session matches the current directory and branch, headless commands (`crit comment`, `crit comments`, `crit push`, `crit pull`) refuse to guess. Run `crit status` (or `crit status --json`) to list every active session, then target the intended review with `--session <id>`:

```bash
crit comment --session <id> --author <name> <path>:<line> <body>
crit comment --session <id> --json --file comments.json --author <name>
crit comments --session <id>
crit push --session <id>
crit pull --session <id>
```

The JSON status output exposes the candidates in `sessions`.



Use `read_file` on the path printed by `crit`. Example structure:

```json
{
  "review_comments": [
    {
      "id": "r_f1e2d3",
      "body": "Overall the architecture looks good",
      "scope": "review",
      "author": "User Name",
      "resolved": false,
      "replies": [
        { "id": "rp_b4a5c6", "body": "Thanks, addressed the minor issues", "author": "Grok" }
      ]
    }
  ],
  "files": {
    "path/to/file.go": {
      "comments": [
        {
          "id": "c_a1b2c3",
          "start_line": 5,
          "end_line": 10,
          "body": "Comment text",
          "quote": "the specific words selected",
          "anchor": "The sessions table needs a complete rewrite...",
          "author": "User Name",
          "resolved": false,
          "replies": [ ... ]
        }
      ]
    }
  }
}
```

Field rules:
- `resolved`: `false` or **missing** both mean unresolved. Only `true` means resolved.
- `quote` (optional): the exact text the reviewer highlighted.
- `anchor` (line comments): the full text of the commented lines at the time the comment was placed. Use the anchor to locate content after edits.
- `drifted: true`: content was removed or heavily rewritten — treat line numbers as approximate.
- Unresolved comments may have `replies` — read them before acting.

<important if="you are authoring or replying to comments via crit comment">

Use `run_terminal_cmd` with the following patterns. Always pass `--author 'Grok'`.

```bash
# Review-level (general feedback)
crit comment --author 'Grok' 'Overall feedback here'

# File-level (whole file, no line numbers)
crit comment --author 'Grok' path/to/file.md 'The whole file needs X'

# Line (single line or range)
crit comment --author 'Grok' path/to/file.go:42 'Missing null check'
crit comment --author 'Grok' path/to/file.go:50-55 'Extract to helper'

# DOM pin (live review or HTML preview). File:line is rejected there.
crit comment --author 'Grok' --selector '<css>' '<body>'
crit comment --author 'Grok' --selector '<css>' --route <path> '<body>'

# Reply to an existing comment
crit comment --reply-to <id> --author 'Grok' 'Fixed — added the helper and tests'
```

Hard rules:
- **Always pass `--author 'Grok'`**.
- **Always single-quote the body** in the shell command (double quotes break on backticks, `$`, etc.).
- Line numbers are 1-indexed file lines on disk (not diff lines).
- Reply bodies support full markdown.
- Point at another comment by its id. `crit comment` prints the new id (`Added comment c_1a2b3c on …`). Write `c_1a2b3c`, or a link like `[the first case](#c_1a2b3c)`, in a body and the reviewer can click it to jump to that comment. When one problem repeats, explain it once and point the other comments at it. Don't write full URLs: you don't know which host the reviewer opened.
- Only pass `--resolve` when the user explicitly asks you to.
- **Live reviews and HTML preview** do not take `<path>:<line>`. Pin with `--selector <css>`. `--route` is the page path (default `/` for live, `/preview-content` for preview). In `--json`, use `"selector"` and `"route"`.
</important>

<important if="you are leaving 3+ comments in one operation">

Use `--json` for atomicity and speed. Two ways to feed JSON:

```bash
# Short bodies — pipe via stdin
echo '[
  {"body": "overall feedback", "scope": "review"},
  {"path": "session.go", "body": "restructure the round logic", "scope": "file"},
  {"file": "src/auth.go", "line": 42, "body": "Missing null check"},
  {"file": "src/auth.go", "line": "50-55", "body": "Extract to helper"},
  {"reply_to": "c_a1b2c3", "body": "Fixed — added null check"}
]' | crit comment --json --author 'Grok'
```

**Prefer `--file <path>` for any multi-paragraph body** (shell quoting of newlines in JSON is fragile). Write the JSON with `write`, then point crit at it:

```bash
crit comment --json --file /tmp/replies.json --author 'Grok'
```

`--file -` reads stdin (same as omitting the flag).

Per-entry schema:

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `file` / `path` | string | line/file comments | Relative path. `path` alone → file-level. |
| `line` | int/string | line comments | `42` or `"45-47"` |
| `end_line` | int | optional | Defaults to `line` |
| `body` | string | always | |
| `author` | string | optional | Per-entry override |
| `scope` | string | optional | `"review"` / `"file"` — usually inferred |
| `reply_to` | string | replies | Comment ID (`c_…` or `r_…`) |
| `resolve` | bool | optional | Only when user explicitly asks |
| `quote` | string | optional | Line comments only: the exact text the comment is about, when it is part of the lines |
| `quote_offset` | int | optional | Where `quote` starts in the lines' text, whitespace collapsed (as the web UI records it); needs `quote` |

Scope inference (when `scope` omitted): has `reply_to` → reply; no `file`/`path` and no `line` → review-level; `path` but no `line` → file-level; `file`/`path` + `line` → line.
</important>

<important if="crit comment errored with 'comment found in multiple files'">

Comment IDs are unique per session, but the same ID can appear in multiple files. Disambiguate with `--path`:

```bash
crit comment --reply-to c_a1b2c3 --path src/auth.go --author 'Grok' 'Fixed the null check'
```

In `--json` mode, set the `file` field on the entry. Review-level IDs (`r_…`) are globally unique.
</important>

<important if="you are responding to plan-mode comments (review file in crit's plans/ folder)">

Plan reviews (via `crit plan` or the `exit_plan_mode` hook) store the review file in `<state>/plans/<slug>/` (`<state>` is crit's state folder: `~/.local/state/crit/` on new installs, `~/.crit/` on existing ones). **Always pass `--plan <slug>`** — without it `crit comment` looks in the project root and will not find the comments. The slug is shown in the review feedback prompt and in the output of `crit plan-hook`.

```bash
crit comment --plan my-plan-2026-05-14 --reply-to c_a1b2c3 --author 'Grok' 'Updated the plan'
```

When you are in a Grok plan-mode session, the plan file itself lives at `~/.grok/sessions/<cwd>/<session-id>/plan.md`. The `--plan <slug>` flag tells `crit comment` which Crit-managed review file to write to.
</important>

<important if="you are syncing with a GitHub PR or GitLab MR (pull or push)">

```bash
crit pull [number|url]                                   # Fetch PR/MR review comments into the review file
crit push [--dry-run] [--event <type>] [-m <msg>] [n]    # Post review comments to a PR/MR
crit push --viewed [n]                                   # Also tick files marked viewed on the GitHub PR
crit push --commit <sha> [n]                             # Pin the review to the reviewed commit; in CI pass the PR/MR head SHA, not the merge commit
crit pull --viewed [n]                                   # Also fetch files ticked viewed on the GitHub PR
crit pull --forge gitlab 42                              # Force GitLab when auto-detect is ambiguous
```

Requires `gh` (GitHub) or `glab` (GitLab) installed and authenticated. Change number is auto-detected from the current branch when possible. Set `"forge"` / `"gitlab_url"` in config for self-managed hosts, or pass `--forge`.

`--event` values: `comment` (default), `approve`, `request-changes`. `-m` adds a review-level body message. With `--commit`, GitHub records the review (approval included) on the pinned commit; GitLab refuses `--event approve` unless the pin is still the MR head.
</important>

## Review file location quick reference

- `<state>` is crit's state folder: `~/.local/state/crit/` on new installs, `~/.crit/` on existing ones.
- Normal git/files mode: `<state>/reviews/<key>.json`
- Plan mode (via `crit plan` or hook): `<state>/plans/<slug>/review.json` (the `current.md` symlink points at the latest plan version)
- The exact path is always printed by the `crit` command and by `crit status --json`.

Use `read_file` on the printed path, then act on the `review_comments` and per-file `comments` arrays as described above.

This reference skill is automatically available whenever the agent needs to manipulate Crit comments or reviews programmatically. Pair it with the main `crit` skill when the user wants the interactive browser review experience.
