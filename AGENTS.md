# manaelproxy/.github Agent Guide

Repository-specific conventions for agents. This file is the source of truth for implementation and review. Claude Code reads it directly, as other coding agents do, so every line here is loaded in every session; keep it to norms and the reasons behind them. Do not add a `CLAUDE.md` or `CLAUDE.local.md`: while either exists, Claude Code reads that file instead of this one.

## Output language

Respond to the user in the language they wrote in, even though this guide and the rest of this repository's documentation are written in English. A Japanese message is answered in Japanese, an English one in English.

Judge the language from the user's own prose, not from what the prompt quotes: a log line, an error message, or a snippet of code pasted into an English question does not make the question Japanese. Respond in **English** when no user prose has settled the language, such as a run started from CI or a scheduled run.

Code, identifiers, commit messages, and quoted technical terms stay as-is in either direction; only the explanations, summaries, and questions to the user follow the user's language.

## Documentation and GitHub: English

Every Markdown document this repository owns (`README.md`, this file, and the community health files) is written in English. There are no translated copies, because a translation nothing checks drifts from its original.

What is filed on GitHub is English too: Issue titles and bodies, pull request titles and bodies, and commit messages, whatever language the session is held in. They outlive the session and are read by contributors who never saw it.

## Issue references in documentation

Long-lived documentation states the rule or decision and the reason for it, and do not cite the Issue it came out of; provenance belongs in the commit message and the pull request body (`Closes #NNN`). A reference to an **open** Issue describing something not done yet may stay, like a TODO, and is removed when that Issue closes.

## Git commits and pull requests

- Commit subjects follow [Conventional Commits](https://www.conventionalcommits.org/).
- Disclose AI assistance with a single trailer in the form `Assisted-by: <tool>:<model>`, for example `Assisted-by: Claude Code:claude-opus-5-5`. Do not add `Co-Authored-By:` lines for an agent, or a "Generated with" footer to a pull request; `.claude/settings.json` turns Claude Code's own attribution off for this reason.
- Link the Issue the pull request closes (`Closes #NNN`) in its body.
- Pull requests are squash-merged and the merge commit message is the pull request body, so the per-commit trailers do not survive the merge. End the body with the same `Assisted-by:` trailer as its last paragraph.
- Commit or push only when asked, and branch off `main` first.

## Scope of this repository

Files here are the defaults for every public repository in the organization that lacks its own copy, so they stay repository-neutral: a rule or command that applies to one repository belongs in that repository, not here.
