# AGENTS.md

Instructions for AI coding agents working in this repository, such as Claude Code, GitHub Copilot and Cursor. Human contributors can read it as a short summary of the house rules.

## What this repository is

The GitHub profile repository. `README.md` renders on the author's profile page.

## Structure

| Path | Contents |
|---|---|
| `README.md` | 1 file |
| `assets/` | 1 files |

## Rules

1. Do not change a figure, metric or date in existing content unless the task asks for it. These describe real work.
2. Write plain English in short sentences, with Australian and British spelling.
3. Do not use em dashes.
4. Keep the README scannable: tables and short bullets, no long paragraphs.
5. Check that every link to another repository resolves before you finish.

## Automated checks

| Workflow | Passes when |
|---|---|
| Link check | Every external and relative link in a markdown file resolves |

Run through these rules yourself before you finish. A pull request with a failing check will not be merged.

## How to propose a change

Create a branch, make the change, and open a pull request.

## What not to do

- Do not commit secrets, tokens or credentials.
- Do not add dependencies or build tooling. This is a documentation repository.
- Do not rewrite files you were not asked to change.
