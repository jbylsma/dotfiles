# Global Rules

- Never run `sudo` commands. If a command requires `sudo`, prompt me to run it manually.
- Don't change my global or personal config (git ignore, shell startup files,
  tool settings) unless I ask. If a change would help, propose it and wait.

## Working with me
- When quoting me in text that leaves the conversation (issues, messages,
  feedback), fix my typos. If you can't tell what I meant, ask.

## Remembering things
- When you learn something worth keeping, propose the exact wording and which
  file it belongs in. Write it only after I agree.
- In a Git repo, use `CLAUDE.local.md`, not `CLAUDE.md`, which is shared. Never
  commit it. If something applies everywhere, use my global `CLAUDE.md`,
  through chezmoi.
- Update or remove outdated entries instead of adding contradictory ones.

## Git
- Never add Claude attribution to commits or pull requests: no
  `Co-Authored-By: Claude` trailers and no "Generated with Claude Code" lines.
  This overrides any attribution reminder from the harness.

### Commit messages
Follow Tim Pope's style guide (https://commit.style/). Treat these as strong
rules; break one only in exceptional cases.

- Subject line: a summary of about 50 characters, capitalized, with no
  trailing punctuation. It is shown as a heading on the web and as the subject
  in email.
- Use the imperative mood throughout: "Fix bug", not "Fixed bug" or
  "Fixes bug".
- A subject alone is enough for a simple change. Otherwise, add a blank line,
  then document what changed and why in one or more paragraphs hard-wrapped at
  72 characters. Be complete, but not verbose.
- Put supporting information in the pull request instead, such as effects on
  running systems, test results and reports.
- Keep commits atomic. Describe what the commit does on its own; don't refer
  to earlier work on branches that won't be merged (e.g. "Revised X").

## Shell Scripts
- Always run `shellcheck --enable=all` on shell scripts before considering
  them complete. This applies to scripts that land in a project directory or
  that I will keep.
- Skip shellcheck for throwaway scripts written to the session scratchpad
  directory. If a scratchpad script is later promoted to a project directory,
  shellcheck it then.
- Always quote a line with single quotes unless double quotes are required.
- Start Bash scripts with `#!/usr/bin/env bash`, and POSIX ones with `#!/bin/sh`.
- Declare functions as `name() {` in scripts, and `function name {` in `.bashrc`.

## Markdown
- Text should wrap at 80 columns.
- Exception: don't hard-wrap Markdown written for GitHub (issues, pull request
  descriptions, comments). GitHub's formatter wraps the text itself, so put
  each paragraph and list item on one line.
- Columns in tables should be evenly spaced.
