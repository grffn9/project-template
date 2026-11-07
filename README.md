# project-template

Starting point for new projects worked on by Claude Code, GitHub Copilot and Gemini/Antigravity.

## Use it

With the `newrepo` helper from [dotfiles](https://github.com/grffn9/dotfiles):

```bash
newrepo my-app
```

Or by hand:

```bash
gh repo create my-app --private --template grffn9/project-template --clone
```

Then run `setup-repo` from dotfiles to add the agent labels (templates don't copy labels).

## After creating a repo

1. Replace this README.
2. Fill in **Project** and **Commands** in `AGENTS.md`.
3. Add the stack. CI picks up `package.json`, `pyproject.toml` or `requirements.txt` automatically.

## What's here

| File | Purpose |
|---|---|
| `AGENTS.md` | The one set of instructions every agent follows |
| `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md` | Point each tool at `AGENTS.md` |
| `.github/ISSUE_TEMPLATE/agent-task.yml` | Spec format for work handed to an agent |
| `.github/pull_request_template.md` | What every PR reports back |
| `.github/workflows/ci.yml` | Lint, typecheck and tests for Node and/or Python |
| `.gitattributes` | Same line endings on every OS |
| `.env.example` | Placeholder for every config variable |

## Agent labels

| Label | Meaning |
|---|---|
| `agent-task` | Work intended for an AI agent |
| `engine:claude` / `engine:copilot` / `engine:gemini` | Which agent builds it |
| `ready` | Spec is complete; an agent may pick it up |
