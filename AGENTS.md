# AGENTS.md

Instructions for every AI coding agent in this repo: Claude Code, GitHub Copilot and Gemini/Antigravity. The tool-specific files (`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`) only point here, so this is the one file to keep current.

## Project

<!-- One or two sentences: what this is, who it's for, and the stack. -->

## Commands

<!-- Fill these in once the stack exists. Agents run them before opening a PR. -->

- Install: `TODO`
- Run locally: `TODO`
- Test: `TODO`
- Lint / typecheck: `TODO`

## Workflow

- Never commit directly to `main`. Work on a branch named `<engine>/<issue>-<slug>`, e.g. `claude/12-add-login` or `copilot/7-fix-export`.
- One issue per branch and PR. Put `Closes #<issue>` in the PR body.
- Stay inside the issue's scope. Mention unrelated problems in the PR description instead of fixing them.
- Commit in small, logical steps with imperative messages ("Add login form", not "added stuff").

## Definition of done

- Install, test, lint and typecheck commands above all pass.
- New behavior has a test, or the PR says exactly how it was verified.
- Every acceptance criterion in the issue is checked off or explained.
- The PR template is filled in, including anything left undone.

## Rules

- Never commit secrets. Config goes in `.env` (gitignored); add every new variable to `.env.example` with a placeholder.
- Don't change `.github/workflows/` unless the issue asks for it.
- Don't add a dependency without a one-line reason in the PR.
- Code must work on Windows, macOS and Linux: use path helpers, not hard-coded separators or shell-specific scripts.

## Learned conventions

<!-- When an agent gets something wrong in this repo, add a one-line rule here so no agent repeats it. -->
