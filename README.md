# Agentic Planning Template

This GitHub template turns a rough idea into a specification and an implementation plan, using GitHub Issues and Copilot-powered workflows. I built it to settle questions about behaviour and scope before an agent starts writing code, when changing an assumption is still as simple as replying to an issue.

A Story like “Let customers download their invoices” is enough to start. It isn't enough to know which invoices a customer can see or what happens when there are none. **Intent classification** is the triage step: separate what the requester has already specified, what the code and docs can answer, and what still needs a decision. If the work spans repositories, clarification also identifies which configured repositories need changes and asks about scope if it can't tell.

## From intent to implementation

1. **Open a Story.** Describe the outcome you want, along with any constraints or acceptance criteria you already know.
2. **Clarify the intent.** [Clarify Backlog](.github/workflows/clarify-backlog.yml) checks the available code and docs before asking short, numbered questions in the issue, with options and a recommendation. Reply there (for example, `Q1: A, Q2: invoices from the last 12 months`). Once the decisions are settled, the workflow rewrites the Story as a spec with a user story, Given/When/Then acceptance criteria and a decision log.
3. **Plan the work.** [Plan Backlog](.github/workflows/plan-backlog.yml) turns the spec into bounded Task sub-issues with relevant file paths, acceptance checks and native `blocked by` links. A plan comment explains the key decisions and maps each acceptance criterion to the Tasks that cover it. Decisions that change the Story's scope go back to the Story; questions that block only one Task stay with that Task.
4. **Choose how to build it.** Once the Story has sub-issues and no open Task is waiting for clarification, the readiness check can mark it `ready-for-implementation`. Pick it up in Copilot CLI, Codex or Claude Code, or assign it to Copilot cloud agent. The workflows prepare the spec and plan; they don't start implementation.

```mermaid
flowchart LR
    Story[Open a Story] --> Clarify[Clarify intent and scope]
    Clarify -->|Decision needed| Reply[awaiting-clarification]
    Reply -->|Human replies| Clarify
    Clarify -->|Story clarified| Plan["ready-for-planning: plan Tasks"]
    Plan -->|Story decision needed| Reply
    Plan -->|Task sub-issues linked| Sync[Check Story readiness]
    Sync -->|Task needs clarification| Reply
    Clarify -->|Task clarified| Sync
    Sync -->|No open Tasks awaiting clarification| Ready[ready-for-implementation]
```

<a name="set-up-your-home"></a>

## Get started

**Prerequisite:** [APM](https://microsoft.github.io/apm/) is required to download the shared skills. Install it with `brew install apm`, or see [Install APM](https://microsoft.github.io/apm/getting-started/installation/) for Linux and Windows. `/repo-setup` installs it if it is missing.

1. Select **Use this template → Create a new repository**. Create a private repository with Actions and Issues enabled. Variables and secrets are not copied from the template.
2. Clone it and start Copilot CLI in the checkout. If you plan work across repositories, clone it beside your implementation repositories.

   ```sh
   git clone https://github.com/your-org/your-planning-repo.git
   cd your-planning-repo
   copilot
   ```

3. Run [`/repo-setup`](.agents/skills/repo-setup/SKILL.md). It proposes a setup for you to approve, installs the shared skills with APM, and guides you through adding the `COPILOT_GITHUB_TOKEN` Actions secret and any optional [configuration](#configuration). It never asks you to paste a secret into chat. Run it again to change repository context or credentials.
4. Choose **New issue → Story**. The form adds the `[Story] ` title prefix, and `/repo-setup` configures the `Story` issue type where available. Without the form, use the `Story` issue type or leave the type unset and prefix the title with `[Story] `. Enable the `Task` issue type if your organisation supports it and you want native Task typing.

I'd start with a disposable Story. Answer a clarification question, then check the rewritten spec, Task sub-issues, dependency links, repository labels (if configured) and the `ready-for-implementation` transition before using the workflows on a live backlog.

## Workflow reference

- Add `awaiting-clarification` to an existing Story or Task to request a pass. A human reply while that label is present triggers another pass.
- When clarification marks the Story `ready-for-planning`, planning and readiness checks run within the same **Clarify Backlog** run. A label applied with `GITHUB_TOKEN` does not trigger a new workflow, and gh-aw does not accept a planning run triggered by `github-actions[bot]`. To retry planning after outstanding questions are resolved, run **Plan Backlog** manually with the number of the open Story labelled `ready-for-planning`.

### Configuration

The repo-setup skill guides you through these. **Actions** values are under **Settings → Secrets and variables → Actions**; **Agents** values, under **Agents** in the same menu, are what Copilot cloud agent sessions and their setup steps read.

| Name | Kind | Where | When to set it |
| --- | --- | --- | --- |
| `COPILOT_GITHUB_TOKEN` | Secret | Actions | Required to run the [GitHub Copilot engine](https://github.github.io/gh-aw/reference/auth/#copilot_github_token). A fine-grained personal access token owned by your user account with **Account permissions → Copilot Requests: Read**, from an account with a Copilot licence. |
| `IMPLEMENTATION_REPOSITORIES` | Variable | Actions and Agents | JSON array such as `["your-org/web","your-org/api"]`. Leave unset to use only the planning repository as context. Use at most 20 distinct repository names, ignoring case; do not use lifecycle label names as repository names. |
| `TECHNICAL_CONTACT` | Variable | Actions | Optional GitHub username without `@` for clarification questions that need an architectural decision. |
| `CONTEXT_APP_CLIENT_ID` | Variable | Actions and Agents | Client ID of a GitHub App that reads the private implementation repositories, for both the backlog workflows and **Copilot Setup Steps**. Each run mints a short-lived token limited to the listed repositories. Omit for public-only or backlog-only use. |
| `CONTEXT_APP_PRIVATE_KEY` | Secret | Actions and Agents | Private key for that App. Set both App values or neither. Install the App on the owner of the listed repositories, granting access only to those repositories and only **Contents: Read-only**. The App covers one implementation repository owner. |
| `SOURCE_READ_TOKEN` | Secret | Actions | Alternative to the App for the backlog workflows only: a fine-grained token limited to **Contents: Read-only** on the listed private repositories. The App takes precedence when both are set. |

## Shared skills

APM is required to download these skills: a new repository from this template contains only [`apm.yml`](apm.yml), not the skills themselves. `apm.yml` installs each skill on its own, pinned to a release. `apm install` deploys them into `.agents/skills/` for Copilot and Codex and `.claude/skills/` for Claude Code, and records the exact commit in `apm.lock.yaml`. Commit `apm.yml`, `apm.lock.yaml`, `.gitattributes` and the deployed skills, so cloud sessions, teammates and the backlog workflows get the same versions without running APM themselves. The backlog workflows follow these skills and stop before the agent starts if `github-issue-clarification`, `github-backlog-planning` or `repository-understanding-and-adrs` is missing from `.agents/skills/`. The template installs six skills:

| Skill | Source | Purpose |
| --- | --- | --- |
| `github-backlog-planning` | [digimangos/agent-skills](https://github.com/digimangos/agent-skills) | Capture requirements and plan or triage work as User Stories and Tasks |
| `github-issue-clarification` | [digimangos/agent-skills](https://github.com/digimangos/agent-skills) | Turn an issue into a plain-English user story with testable acceptance criteria |
| `github-issue-delivery` | [digimangos/agent-skills](https://github.com/digimangos/agent-skills) | Implement ready issues and review or merge their pull requests |
| `repository-understanding-and-adrs` | [digimangos/agent-skills](https://github.com/digimangos/agent-skills) | Trace repository structure for code context and record architecture decisions |
| `domain-modeling` | [mattpocock/skills](https://github.com/mattpocock/skills) | Sharpen domain terminology and record glossaries and architectural decisions |
| `grilling` | [mattpocock/skills](https://github.com/mattpocock/skills) | Stress-test plans and ideas through structured decision rounds |

Manage skills with APM rather than editing deployed files: `apm install <owner>/<repo>/<path-to-skill>#<tag>` adds one skill, `apm uninstall` removes one, `apm outdated` lists newer releases, and `apm update` moves to them. Keep the four `digimangos/agent-skills` entries on the same tag, because the skills link to each other. Template-specific skills, such as [`repo-setup`](.agents/skills/repo-setup/SKILL.md), live in `.agents/skills/` directly.

## Work across repositories

You can plan in one repository without configuring any others. For work across repositories, the template adapts Matt Pocock's [Home Repo pattern](https://www.aihero.dev/the-home-repo-pattern): keep Stories, Tasks, shared skills and architecture decisions in one planning repository, and leave the application code in its own repositories. Clarification can route a Story to several repositories using repository labels; planning scopes each Task to one.

- **Backlog workflows:** the shared [code context action](https://github.com/digimangos/agentic-planning-workflows#code-context-action) fetches read-only copies into `.workflow-context/<repo>/`, independently of Copilot Setup Steps. [Graphify](https://github.com/Graphify-Labs/graphify) builds offline code graphs to help the workflows find relevant code and tests, then the workflows check what they find against the source.
- **Local:** [the checkout rules in `AGENTS.md`](AGENTS.md#locate-a-checkout) point agents at sibling repositories for ordinary work and linked worktrees under `.worktrees/` for isolated work.
- **Copilot cloud:** [Copilot Setup Steps](.github/workflows/copilot-setup-steps.yml) shallow-clones the configured repositories into ignored `.copilot-context/<repo>/` directories for read-only reference, without persisting credentials. It installs the pinned [Graphify](https://github.com/Graphify-Labs/graphify) CLI and Copilot skill, and builds an offline code graph in each copy's `graphify-out/`. The clone and Graphify steps come from the shared [code context action](https://github.com/digimangos/agentic-planning-workflows#code-context-action), which the backlog workflows also use. Copilot cloud agent picks up this file from the default branch.

## Update the shared workflows

The local clarification and planning workflows, their Markdown sources and `shared/project-context.md`, and `sync-story.yml` come from [`agentic-planning-workflows` commit `2ae2efc`](https://github.com/digimangos/agentic-planning-workflows/commit/2ae2efcc43883eaa6920bd217e260b72c83aede0) and are distributed under the [ISC license](LICENSE). To upgrade, review a newer revision of [agentic-planning-workflows](https://github.com/digimangos/agentic-planning-workflows). Copy the sources, compiled lock files, shared context, and readiness helper from that same revision, then update this link and the code context action pin in Copilot Setup Steps, and test both callers. Do not edit the generated lock files directly.

## Contributing and licence

To report a problem with the template or propose a change, see [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md) for private reporting. The template, including its copies of the backlog workflows, is licensed under [ISC](LICENSE). Keep `LICENSE` in repositories created from it: the ISC notice must stay with the template's files.

## Acknowledgements

The Home repository concept, and the inventory, decision-round and approval steps in the repo-setup skill, are based on Matt Pocock's [Home Repo pattern](https://www.aihero.dev/the-home-repo-pattern). The `domain-modeling` and `grilling` skills are his, installed from [`mattpocock/skills`](https://github.com/mattpocock/skills) under its MIT license. The worktree conventions, the App-authenticated Copilot cloud setup and the shared skills in [`digimangos/agent-skills`](https://github.com/digimangos/agent-skills) are improvements by [@digimangos](https://github.com/digimangos).
