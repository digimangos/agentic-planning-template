# Home repository template

Use this template to create a **Home** repository: the one place where your team keeps shared skills, `AGENTS.md`, shared docs and architecture decisions, and the backlog for work across your other repositories. You run your agent from Home, and its `AGENTS.md` points at each implementation repository so the agent can find, clone or open an isolated worktree of it as needed.

The Home concept is based on Matt Pocock's [Home Repo pattern](https://www.aihero.dev/the-home-repo-pattern). This template adds a worktree layout for parallel agent work, Copilot cloud setup, and two Copilot-powered backlog workflows.

| Path | Purpose |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Always-on guidance: backlog, pull request and ADR conventions, the **Other Repos** pointers, and how to locate or isolate a checkout |
| [`.agents/skills/`](.agents/skills/) | Shared skills, loaded by Copilot CLI and Codex. Includes skills deployed by APM |
| `.claude/skills/` | Shared skills deployed by APM for Claude Code |
| [`apm.yml`](apm.yml) | Shared skills installed with [APM](https://microsoft.github.io/apm/) |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Copilot guidance for backlog and cloud sessions |
| [`.github/workflows/`](.github/workflows/) | Copilot cloud setup and the Clarify Backlog and Plan Backlog workflows |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Story and Task issue forms |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Pull request template with the `Closes` and `Refs` conventions |
| [`LICENSE`](LICENSE) and community files | ISC license, [code of conduct](CODE_OF_CONDUCT.md), [contributing guide](CONTRIBUTING.md), [security policy](SECURITY.md) and [support](SUPPORT.md) for the template |
| `docs/adr/` | Architecture decisions, created when the first one is recorded |

## Set up your Home

**Prerequisite:** [APM](https://microsoft.github.io/apm/) is required to download the shared skills. Install it with `brew install apm`, or see [Install APM](https://microsoft.github.io/apm/getting-started/installation/) for Linux and Windows. `/repo-setup` installs it if it is missing.

1. Select **Use this template → Create a new repository**. Create a private repository with Actions and Issues enabled. Variables and secrets are not copied from the template.
2. Clone it beside your other repositories and start Copilot CLI from it:

   ```sh
   git clone https://github.com/<owner>/home.git
   cd home
   copilot
   ```

3. Run `/repo-setup`. The [repo-setup skill](.agents/skills/repo-setup/SKILL.md) finds your repositories and shared skills itself, puts its decisions to you in numbered rounds with a recommended answer, and changes nothing until you approve its plan. It then writes the **Other Repos** section, installs APM and the shared skill packages, moves shared skills and docs into Home, walks you through each secret and variable, and runs a setup check and an optional backlog smoke test. It never asks you to paste a secret into the chat.

```mermaid
flowchart LR
    Template[Use this template] --> Clone[Clone beside your repos]
    Clone --> Inventory["/repo-setup: inventory repos and shared material"]
    Inventory --> Rounds[Decision rounds]
    Rounds --> Plan[Approve plan and AGENTS.md]
    Plan --> Apply[Write AGENTS.md, move shared skills, clone missing repos]
    Apply --> APM[Install APM and shared skill packages]
    APM --> Configure[Configure secrets and variables]
    Configure --> Verify[Run Copilot Setup Steps and a smoke-test Story]
```

Run `/repo-setup` again to add or remove a repository or to reconfigure credentials.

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

Manage skills with APM rather than editing deployed files: `apm install <owner>/<repo>/<path-to-skill>#<tag>` adds one skill, `apm uninstall` removes one, `apm outdated` lists newer releases, and `apm update` moves to them. Keep the four `digimangos/agent-skills` entries on the same tag, because the skills link to each other. Skills that belong only to this Home, such as [`repo-setup`](.agents/skills/repo-setup/SKILL.md), live in `.agents/skills/` directly.

## Work across repositories

The [**Locate a checkout**](AGENTS.md#locate-a-checkout) rules in `AGENTS.md` tell the agent where each repository lives:

- **Local:** each repository is cloned once, beside Home (`../<repo>`). For parallel edits, the agent creates a linked worktree from that clone on a task branch under Home's ignored `.worktrees/<repo>` directory, so several agents can work in one repository at once. These are independent repositories, not submodules.
- **Copilot cloud:** [Copilot Setup Steps](.github/workflows/copilot-setup-steps.yml) shallow-clones the configured repositories into ignored `.copilot-context/<repo>/` directories for read-only reference, without persisting credentials. It installs the pinned [Graphify](https://github.com/Graphify-Labs/graphify) CLI and Copilot skill, and builds an offline code graph in each copy's `graphify-out/`. The clone and Graphify steps come from the shared [code context action](https://github.com/digimangos/agentic-planning-workflows#code-context-action), which the backlog workflows also use. Copilot cloud agent picks up this file from the default branch.

## Backlog workflows

**Clarify Backlog** asks questions and routes Stories to implementation repositories; **Plan Backlog** turns clarified Stories into native Task sub-issues with dependencies. A readiness check promotes the Story when no open Task is blocked on clarification. Implementation repositories are read-only context. The two workflows run independently of Copilot Setup Steps. They use the same code context action to fetch their own copies into `.workflow-context/<repo>/` with code graphs, and they follow the shared skills committed in `.agents/skills/`.

```mermaid
flowchart LR
    Story[Open a Story] --> Clarify[Clarify Backlog]
    Clarify -->|Questions remain| Reply[awaiting-clarification]
    Reply -->|Human replies| Clarify
    Clarify -->|Story is clear| Plan[ready-for-planning → Plan Backlog]
    Plan -->|Story decision needed| Reply
    Plan -->|Native Task sub-issues| Sync[Check Story readiness]
    Sync -->|Task needs clarification| Reply
    Clarify -->|Task clarified| Sync
    Sync -->|No open Task blockers| Ready[ready-for-implementation]
```

### Configuration

The repo-setup skill guides you through these. **Actions** values are under **Settings → Secrets and variables → Actions**; **Agents** values, under **Agents** in the same menu, are what Copilot cloud agent sessions and their setup steps read.

| Name | Kind | Where | When to set it |
| --- | --- | --- | --- |
| `COPILOT_GITHUB_TOKEN` | Secret | Actions | Required to run the [GitHub Copilot engine](https://github.github.io/gh-aw/reference/auth/#copilot_github_token). A fine-grained personal access token owned by your user account with **Account permissions → Copilot Requests: Read**, from an account with a Copilot license. |
| `IMPLEMENTATION_REPOSITORIES` | Variable | Actions and Agents | JSON array such as `["your-org/web","your-org/api"]`. Leave unset for backlog-only use. Use at most 20 distinct repository names, ignoring case; do not use lifecycle label names as repository names. |
| `TECHNICAL_CONTACT` | Variable | Actions | Optional GitHub username without `@` for clarification questions that need an architectural decision. |
| `CONTEXT_APP_CLIENT_ID` | Variable | Actions and Agents | Client ID of a GitHub App that reads the private implementation repositories, for both the backlog workflows and **Copilot Setup Steps**. Each run mints a short-lived token limited to the listed repositories. Omit for public-only or backlog-only use. |
| `CONTEXT_APP_PRIVATE_KEY` | Secret | Actions and Agents | Private key for that App. Set both App values or neither. Install the App on the owner of the listed repositories, granting access only to those repositories and only **Contents: Read-only**. The App covers one implementation repository owner. |
| `SOURCE_READ_TOKEN` | Secret | Actions | Alternative to the App for the backlog workflows only: a fine-grained token limited to **Contents: Read-only** on the listed private repositories. The App takes precedence when both are set. |

### Open a Story

Choose **New issue → Story**. The form adds the `[Story] ` title prefix, and `/repo-setup` sets the `Story` issue type on it when your organization has that type. Without the form, use the `Story` issue type if your organization has it (also enable `Task` for native Task typing), or leave the type unset and prefix the title with `[Story] `. For example: `[Story] Let customers download invoices as PDFs`. Include a user outcome, known constraints, and acceptance criteria. Check the first clarification run, then reply on the issue if it asks questions.

### Operate the backlog

- Add `awaiting-clarification` to an existing Story or Task to request a pass. A human reply while that label is present triggers another pass.
- When clarification marks the Story `ready-for-planning`, the same **Clarify Backlog** run plans it and checks Story readiness. Planning runs as part of that run because a label applied with `GITHUB_TOKEN` does not trigger a new workflow, and gh-aw does not accept a planning run started by `github-actions[bot]`. If planning needs a retry, run **Plan Backlog** manually with the number of an open Story labelled `ready-for-planning`; resolve any outstanding clarification first.
- Review the generated sub-issues, dependency links, repository labels, and `ready-for-implementation` transition on a disposable Story before using the workflows on a production backlog.

## Update the shared workflows

The local clarification and planning workflows, their Markdown sources and `shared/project-context.md`, and `sync-story.yml` come from [`agentic-planning-workflows` commit `2ae2efc`](https://github.com/digimangos/agentic-planning-workflows/commit/2ae2efcc43883eaa6920bd217e260b72c83aede0) and are distributed under the [ISC license](LICENSE). To upgrade, review a newer revision of [agentic-planning-workflows](https://github.com/digimangos/agentic-planning-workflows). Copy the sources, compiled lock files, shared context, and readiness helper from that same revision, then update this link and the code context action pin in Copilot Setup Steps, and test both callers. Do not edit the generated lock files directly.

## Contributing and license

To report a problem with the template or propose a change, see [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md) for private reporting. The template, including its copies of the backlog workflows, is licensed under [ISC](LICENSE). Keep `LICENSE` in repositories created from it: the ISC notice must stay with the template's files.

## Acknowledgements

The Home repository concept, and the inventory, decision-round and approval steps in the repo-setup skill, are based on Matt Pocock's [Home Repo pattern](https://www.aihero.dev/the-home-repo-pattern). The `domain-modeling` and `grilling` skills are his, installed from [`mattpocock/skills`](https://github.com/mattpocock/skills) under its MIT license. The worktree conventions, the App-authenticated Copilot cloud setup and the shared skills in [`digimangos/agent-skills`](https://github.com/digimangos/agent-skills) are improvements by [@digimangos](https://github.com/digimangos).
