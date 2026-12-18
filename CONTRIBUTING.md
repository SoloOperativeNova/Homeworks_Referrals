# Contributing

## Before making changes
- Read `New Website Protocols/New Website Protocols.txt` and `SECURITY.md`.
- Inspect the project structure and existing conventions before editing.
- For multi-step work, keep a visible plan and validate each meaningful change.

## Required change notes
For every modification, including documentation, configuration, dependencies, and security updates, create a new `.md` file in the root-level `version-notes/` folder in the same change/commit. Start with `00 New Website Protocols.md` for initial setup; increment the two-digit prefix by one for every subsequent change (for example, `01 Short Change Title.md`). Never skip, reuse, or overwrite a number. Include the date, concise summary, and relevant checks. Also update `New Website Protocols/VERSION_NOTES.md` as the concise chronological index/release log in that same change. See `New Website Protocols/New Website Protocols.txt` for the full protocol.

## Review and validation
- Run the checks appropriate to the changed files (tests, build, lint, type checks, and accessibility checks when applicable).
- Review the full diff and `git status` before committing. Confirm no secrets, private data, or unintended generated files are included.
- Use clear commit messages. PRs should explain intent, summarize changes, list validation results, and note risks or follow-up work.
- Do not publish, push, deploy, or configure external services without repository-owner approval.
