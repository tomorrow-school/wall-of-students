# Contributing

This repo accepts exactly one kind of contribution: a single message file from a student who is going through Day 11 of pre-piscine.kz.

## Rules (enforced by CI)

| Rule | Limit |
|---|---|
| Files changed | exactly 1 new file in `messages/` |
| Filename pattern | `messages/[A-Za-z0-9_-]+\.txt` |
| Branch name pattern | `add-[A-Za-z0-9_-]+` |
| File size | ≤ 1024 bytes |
| Content | printable ASCII + UTF-8 emoji only |
| Forbidden in content | URLs (`http://`, `https://`), `<script`, control characters |
| PR body | must contain a line matching `^Platform username: [A-Za-z0-9_-]+$` |

## What a bad PR looks like

- Edits other students' files → blocked, fix locally and force-push the branch
- Adds a file outside `messages/` → blocked
- Filename doesn't match the regex → blocked
- Two files in one PR → blocked, split into two PRs

## Reviewer guideline

If CI is green and content reads as a reasonable message, approve and let auto-merge run. Decline only on policy violations CI didn't catch (offensive content, doxxing, etc.).
