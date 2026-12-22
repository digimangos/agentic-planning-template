# Home

This is the team's starting point for work across our repositories, and its planning repository: the backlog, the clarification and planning workflows in `.github/workflows/`, shared skills and architecture decisions all live here. Run your agent from here. Shared skills live in `.agents/skills/`, with copies for Claude Code in `.claude/skills/`; see [Shared skills](#shared-skills) for how they are installed. Shared docs and architecture decisions live in `docs/`. Application code, infrastructure and repository-specific guidance stay in their own repositories, listed under [Other Repos](#other-repos).

If the Other Repos section still says no repositories are configured, use the [repo-setup skill](.agents/skills/repo-setup/SKILL.md) before anything else.

Resolve workspace paths below from the active Home checkout's root (`git rev-parse --show-toplevel` when run inside Home), not from the shell's current directory. Before changing another repo, read its local guidance and work on a branch there. Leave `.env` files, credentials, signing keys and other secrets unread and in place.

Before pushing any changes, ensure that the changed project builds, meets its linting rules where present, and passes its tests.

## Shared skills

[APM](https://microsoft.github.io/apm/) (`microsoft/apm`) is required to install the shared skills declared in `apm.yml`. If any are missing from `.agents/skills/`, check `apm --version`, ask the user before installing APM if needed ([Install APM](https://microsoft.github.io/apm/getting-started/installation/)), then run `apm install` and commit the result. Change these skills only through `apm`, never by editing the deployed files. In Copilot cloud sessions, use the committed skills and report any that are missing.

## Backlog and issues

- All backlog management happens in this repository. Create Stories and Tasks only here, even when the work concerns code in another repository.
- Use the `Story` and `Task` issue types where the organization has them. Otherwise prefix titles with `[Story] ` or `[Task] `.
- Link each Task to its Story with GitHub's native sub-issue links.
- The **Clarify Backlog** and **Plan Backlog** workflows ask clarification questions, plan Tasks and manage the `awaiting-clarification`, `ready-for-planning` and `ready-for-implementation` labels. Do not set those labels by hand unless you intend to trigger the workflows.
- Do not create or edit issues in the repositories under Other Repos.

## Pull requests

- Reference every Task and Story the PR addresses in the PR description, not just in a comment. When the PR targets the default branch and meets all of an issue's acceptance criteria, use `Closes` for that issue. Repeat the keyword for each issue: `Closes #41, Closes #43` for a PR in Home, or `Closes <owner>/<home-repo>#41` to reference a Home issue from another repository.
- Use `Refs` for partial work, a Story with outstanding criteria, or a PR that does not target the default branch. Use the same repository-qualified syntax for cross-repository references.

## Architecture decisions (ADRs)

Record significant decisions in this repository, under `docs/adr/`, even when the decision affects another repository.

- **When to record:** the decision is hard to reverse, a future reader would wonder why it was done that way, and there was a real trade-off. This includes architecture shape, service boundaries, data ownership and storage, API contracts, redundancy and resilience, and deliberate deviations from the obvious approach.
- **Skip:** routine implementation details, easily reversible choices, and work tracking. Track work through issues instead.
- **File:** `docs/adr/NNNN-short-slug.md`, numbered sequentially. Scan `docs/adr/` for the highest number and add one. Create the directory when the first ADR is needed.
- **Content:** a title, a status (`proposed`, `accepted`, `deprecated` or `superseded by NNNN`), the context, the decision, the reasons, the alternatives considered where the rejection is non-obvious, the consequences, and a link to the related issue or pull request.
- **Changing a decision:** do not rewrite an accepted ADR. Add a new ADR and mark the old one `superseded by NNNN`.

## Other Repos

No repositories are configured yet. The repo-setup skill replaces this paragraph with one row per repository:

| Repository | Sibling path | Read first |
| --- | --- | --- |
| [example-api](https://github.com/example-org/example-api.git) (TypeScript API) | `../example-api` | `AGENTS.md` and `README.md` |

### Locate a checkout

1. **Copilot cloud:** Use the pre-provisioned read-only copy in `.copilot-context/<repo>`, and query its code graph with `graphify` where `graphify-out/` exists. If it is missing or inaccessible, report it; do not clone a replacement or edit application code from a Home cloud task.
2. **Local:** Prefer an existing `.worktrees/<repo>` in the active Home checkout. Otherwise use `../<repo>` when it is the intended checkout (the default in an ordinary workspace). A linked Home worktree does not imply its siblings are isolated; for parallel edits, use a nested checkout unless a specific sibling is explicitly designated for the task. For ordinary local work, clone a missing repo into its sibling path.
3. **Isolated local work:** Run `git worktree list` in Home to find its primary checkout, even when the workspace tool put the active worktree elsewhere. If the primary checkout has a sibling clone of the repo, create a linked worktree from that clone on a fresh task branch. Otherwise clone only the needed repo under `.worktrees/<repo>` and create a task branch there. Do not edit the shared clone or reuse another task's checkout. Before using any candidate, confirm its Git root and `origin` match the intended repository.

For example, from the active Home root, with `REPO` set to the absolute path of the primary Home checkout's `example-api` sibling:

```sh
mkdir -p .worktrees
git -C "$REPO" fetch origin
git -C "$REPO" worktree add -b task/my-change \
  "$PWD/.worktrees/example-api" origin/main
```

Use the task's branch name and intended base ref in place of `task/my-change` and `origin/main`. Run Git commands for application changes in the child checkout. Home ignores `.worktrees/`: these are independent repos, not submodules. Before deleting a Home workspace, preserve any child changes you need and remove linked children through their owning repo (for example, `git -C "$REPO" worktree remove "$PWD/.worktrees/example-api"`). Do not force-remove dirty worktrees.
