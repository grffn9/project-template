# project-template

[![CI](https://github.com/grffn9/project-template/actions/workflows/ci.yml/badge.svg)](https://github.com/grffn9/project-template/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A GitHub template repository for projects where several AI coding agents (Claude Code, GitHub Copilot and Gemini/Antigravity) work on the same code. Every agent reads one instruction file, `AGENTS.md`, picks up work from issues written in a fixed spec format, and reports back through the same pull request template, so a task started by one agent can be finished or reviewed by another.

## What a new repo gets

**One set of agent instructions.** `AGENTS.md` holds the project summary, the install, run, test and lint commands, the branch and PR workflow, a definition of done, and the rules every agent follows (no secrets in commits, new config in `.env.example`, no workflow edits unless asked, cross-platform code). It ends with a "Learned conventions" section where a one-line rule is added each time an agent gets something wrong. `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` only point at it, so there is one file to keep current.

**Issue and PR templates.** The "Agent task" issue form asks for a goal, checkable acceptance criteria, the files in scope and notes. The PR template asks what changed, how it was verified (commands and results), what was left undone, and which agent built it.

**CI that detects the stack.** `.github/workflows/ci.yml` runs on every pull request and push to `main`. It checks the repo root for `package.json`, `pyproject.toml` or `requirements.txt` and runs what it finds: install, then the `lint`, `typecheck` and `test` scripts that `package.json` defines, for Node; install and `pytest` for Python. A repo with no tests (no `test` script, or nothing for `pytest` to collect) still gets green checks, so green doesn't mean tested. Before any stack exists it passes with a note, so the first PR is not red. If the root has none of these files but a subfolder does (such as `web/package.json`), it fails and says what to change, because nothing would be checked. When the root has one, CI doesn't look at projects in subfolders.

**Dependency updates.** Where [Renovate](https://docs.renovatebot.com/) is installed, `renovate.json` has it merge minor and patch updates by itself once every check is green. In a repo with no tests, that means they merge untested. Major updates, 0.x versions and commit pins wait for a person, and npm and PyPI releases wait 3 days first.

**Cross-platform defaults.** `.gitattributes` keeps LF line endings on every OS (CRLF only for `.ps1`, `.bat` and `.cmd`). `.gitignore` covers `.env` files, common key and credential files, SQLite databases, Node, Python, editor and OS files, and per-machine agent settings. If a match is safe to commit, such as a test database, add it with `git add -f`. `.env.example` is the place to list every config variable with a placeholder.

| File | Purpose |
|---|---|
| `AGENTS.md` | The one set of instructions every agent follows |
| `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` | Point each tool at `AGENTS.md` |
| `.github/ISSUE_TEMPLATE/agent-task.yml` | Spec format for work handed to an agent |
| `.github/pull_request_template.md` | What every PR reports back |
| `.github/workflows/ci.yml` | Lint, typecheck and tests for Node; `pytest` for Python |
| `renovate.json` | Which dependency updates Renovate merges by itself, where it is installed |
| `.gitattributes` | Same line endings on every OS |
| `.env.example` | Placeholder for every config variable |

## Use it

Click **Use this template** on GitHub, or:

```bash
gh repo create my-app --private --template grffn9/project-template --clone
cd my-app
```

Templates don't copy labels, so create the agent labels from inside the new repo's folder:

```bash
gh label create agent-task --color 5319e7 --description "Work intended for an AI agent"
gh label create ready --color 0e8a16 --description "Spec is complete; an agent may pick this up"
gh label create engine:claude --color d97757 --description "Route to Claude Code"
gh label create engine:copilot --color 1f6feb --description "Route to GitHub Copilot"
gh label create engine:gemini --color 4285f4 --description "Route to Gemini / Antigravity"
```

(The owner wraps these steps in personal shell helpers, `newrepo` and `setup-repo`, that aren't part of this repo.)

Then:

1. Replace this README.
2. Fill in **Project** and **Commands** in `AGENTS.md`.
3. Add the stack. CI picks up `package.json`, `pyproject.toml` or `requirements.txt` at the repo root automatically. For a project in a subfolder, add `defaults: { run: { working-directory: your-folder } }` above `runs-on` in `.github/workflows/ci.yml`.
4. Keep or change `LICENSE` to suit the new project.

## Agent labels

| Label | Meaning |
|---|---|
| `agent-task` | Work intended for an AI agent |
| `engine:claude` / `engine:copilot` / `engine:gemini` | Which agent builds it |
| `ready` | Spec is complete; an agent may pick it up |

A typical loop: write an issue with the Agent task form, add an `engine:*` label, add `ready` once the spec is complete. The agent works on a branch named `<engine>/<issue>-<slug>` (for example `claude/12-add-login`), opens a PR with `Closes #12`, and CI and the PR template show what was checked.

## License

[MIT](LICENSE)
