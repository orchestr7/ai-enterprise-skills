---
name: release-notes-writer
description: Draft release notes text from project changes. Use when asked to write release notes.
when_to_use: Use when asked to write release notes, changelog entries, "what changed" summaries, release text, or user-facing release announcements based on git commits, git history, diffs, tags, branches, dates, feature names, pull requests, issues, existing changelogs, or maintainer-provided notes. Example requests include "draft release notes since v1.2.0", "write a changelog entry for this branch", and "summarize what changed for the GitHub release".
argument-hint: "[date|commit|branch|feature]"
allowed-tools: Bash(git status *) Bash(git log *) Bash(git show *) Bash(git diff *) Bash(git tag *) Bash(git branch *) Bash(git rev-parse *) Bash(date *) Bash(mkdir *) Read Write
effort: high
---

# Release Notes Writer

## Workflow

Use this skill to write release notes, not to perform a release.

1. Establish the release anchor interactively when it is missing or ambiguous. Ask for exactly one of:
   - date: release notes from a date/time to `HEAD`
   - commit: release notes from a commit to `HEAD`
   - branch: release notes for changes on a branch relative to a base branch
   - feature: release notes starting from the first relevant commit or PR for a named feature
   If the user already provided one clear anchor, do not ask again.

2. Resolve the anchor into a concrete git range before drafting:
   - Date: use `git log --since=<date> --oneline --decorate` and `git diff --stat <first-matching-commit>^..HEAD` when a diff is needed. If no commit exists after the date, say so.
   - Commit: validate with `git rev-parse --verify <commit>` and use `<commit>..HEAD`, unless the user explicitly wants to include the commit itself; then use `<commit>^..HEAD`.
   - Branch: inspect `git branch --all --list '*<branch>*'`, infer the base only when obvious, and use `<base>...<branch>` for branch-specific changes. Ask for the base branch if multiple bases are plausible.
   - Feature: search commit subjects, bodies, PR references, issue IDs, branch names, and changelog text for the feature name. Prefer a precise commit/PR boundary when found; otherwise ask the user to choose a commit, branch, or date.

3. Prefer an explicit full range from the user over inferred anchors. Otherwise inspect tags with `git tag --sort=-creatordate` and compare the newest prior tag to `HEAD`.

4. Check the working tree with `git status --short`. Treat local changes as draft input only when the user asks for unreleased/current changes.

5. Gather raw changes from the most reliable available sources:
   - `git log --oneline --decorate <range>`
   - `git diff --stat <range>` and targeted diffs for unclear changes. If the text message is unclear, always look at the diff.
   - existing `CHANGELOG`, release docs, PR titles, issue IDs, and commit messages

6. Classify each change by user impact before wording them. Group them. Prefer these groups when relevant: Breaking Changes, New Features, Improvements, Bug Fixes, Performance, Documentation, Internal, Deprecations, Migration Notes.

7. Write from the reader's perspective. Explain observable behavior and project impact, not implementation trivia.

8. Preserve uncertainty. If a commit message or diff does not prove user impact, mark it as internal or omit it from user-facing notes.

9. Include upgrade or migration notes only when the evidence shows an API, config, behavior, dependency, platform, or compatibility change.

10. Create or use an existing directory `releases/` and create a timestamped subdirectory for the draft, using a sortable timestamp such as `YYYYMMDD-HHMMSS`. Use `mkdir -p releases/<timestamp>/`. Write both output files into that directory:
   - `changelog.md`: the release notes in Markdown.
   - `changelog.html`: a polished standalone HTML page containing the same release notes. Use `assets/template.html` as the starting template and replace its placeholders with the release title, date, summary, grouped release notes, and optional migration notes.

## Output Formats

Ask for format only when the target is ambiguous and a wrong format would be costly. Otherwise choose a practical default:

- GitHub release: concise title, short overview, grouped bullets, optional upgrade notes.
- CHANGELOG entry: version heading, date if known, grouped bullets.
- Maintainer draft: include "Needs confirmation" bullets for ambiguous items.
- Marketing/user announcement: fewer categories, more outcome-oriented wording.

## Evidence Rules

Do not invent release dates, version numbers, issue links, or compatibility guarantees.

Use exact file paths, commit SHAs, PR numbers, or tags while drafting internally, but keep the final text clean unless the user asks for traceability.

When commits are noisy, squash related commits into one release note. When a change is purely refactor, CI, formatting, or dependency maintenance with no clear user impact, put it under Internal or omit it from public notes.

## References

Read `references/templates.md` when choosing a concrete release-notes template or when the user asks for a specific style.

## Assets

Use `assets/template.html` as the base for `releases/<timestamp>/changelog.html`.
