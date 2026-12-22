# Contributing

This repository is the Agentic Planning template. Repositories created from it are separate Home repositories: report problems with the template here, and keep each Home's own changes in that Home.

Report a bug or propose a change in an issue on this repository. Don't include real credentials, private repository names or private issue contents. Use a branch and open a pull request.

Where each part comes from:

- **Backlog workflows:** `clarify-issues`, `plan-tasks`, `shared/project-context.md` and `sync-story.yml` in `.github/workflows/` are copies from [agentic-planning-workflows](https://github.com/digimangos/agentic-planning-workflows). Change them there, then sync them here as described in the README's [Update the shared workflows](README.md#update-the-shared-workflows) section. Do not edit the `.lock.yml` files directly.
- **Shared skills:** `apm.yml` installs them from [agent-skills](https://github.com/digimangos/agent-skills). Change them there and update the pinned tag here.
- **Owned here:** `AGENTS.md`, the `repo-setup` skill, the callers `clarify-backlog.yml` and `plan-backlog.yml`, `copilot-setup-steps.yml`, the issue and pull request templates, and the README.

Before opening a pull request:

```sh
actionlint .github/workflows/clarify-backlog.yml .github/workflows/plan-backlog.yml .github/workflows/copilot-setup-steps.yml
cd "$(mktemp -d)" && git init -q && cp /path/to/template/apm.yml . && apm install
```

`apm install` should deploy every shared skill. For workflow or `repo-setup` changes, create a repository from your branch's version of the template, run `/repo-setup`, and test with a throwaway Story. Explain any change to permissions, actions or secrets in the pull request.
