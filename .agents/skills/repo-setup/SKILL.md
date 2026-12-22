---
name: repo-setup
description: Set up a Home repository created from this template. Inventories local and GitHub repositories, agrees which repos and shared skills or docs Home holds, writes AGENTS.md Other Repos pointers and worktree layout, installs APM and the shared skills in apm.yml, then guides the user through the secrets, variables and checks the backlog workflows and Copilot cloud setup need. Use when someone has just created a repository from this template, asks to set up or reconfigure Home, add or remove a child repository, or configure its secrets.
---

# Home repository setup

Set up this repository as the user's Home: one git repository that holds shared skills, `AGENTS.md` and shared docs, owns the backlog, and points at the other repositories. The user runs their agent from it.

The Home concept and the inventory, bucket and approval steps below are based on Matt Pocock's [Home Repo pattern](https://www.aihero.dev/the-home-repo-pattern). This skill adds the template's worktree layout, APM-managed shared skills, backlog workflows and GitHub configuration.

## How to work

- Look up every fact yourself (filesystem, `git`, `gh`), using subagents for wide searches. Bring the user only decisions.
- Put decisions to the user in rounds. Number each question, give a recommended answer, and word it so "yes" accepts it. A question that depends on one still open waits for a later round. Use the structured question tool when available.
- Until the user approves the plan in Step 3, only read. Writing to GitHub settings also waits for that approval.
- Secrets stay where they are. Leave `.env` and other secret files unread. Never ask for a secret value in chat, never echo one, and never pass one as a command-line argument. The user enters secret values themselves, and you verify only their names.
- Keep this run's answers in the session workspace, not in the repository, so a later round can resume without asking again.

## Step 0: Check the starting point

Confirm from `git` and `gh`:

- Home's root (`git rev-parse --show-toplevel`), its `origin`, owner, visibility and default branch.
- That `gh auth status` succeeds, and the user's permission on Home (`gh repo view --json viewerPermission`). Configuring secrets and variables needs admin.
- Whether Issues and Actions are enabled, and whether the owner is an organization with the `Story` and `Task` issue types (`gh api orgs/<owner>/issue-types`, ignoring a 404 for personal accounts).
- Which secrets and variables already exist, by name only: `gh secret list`, `gh secret list --app agents` and `gh variable list`. Agents variables are only visible in **Settings → Secrets and variables → Agents**; ask the user to check them there.
- Whether the APM CLI is installed (`apm --version`). APM is required: the shared skills are listed in `apm.yml` but not stored in the template. Note which skills `apm.yml` declares; if `apm.lock.yaml` exists, they have already been installed once.
- Whether `AGENTS.md` still has the template's placeholder Other Repos section. If it has real rows, this is a reconfiguration: start from those rows and ask only about changes.

If Home is still the template repository itself (`gh repo view --json isTemplate` returns `true`), stop and tell the user to create their own repository with **Use this template** first.

## Step 1: Inventory the repos

Find every git repository in Home's parent folder and under the user's home directory, skipping dependency, build and cache folders (`node_modules`, `.venv`, `vendor`, `Library`, `.cache` and similar). Also list repositories the Home owner holds on GitHub (`gh repo list <owner> --limit 200`). For each repository, record its local path if cloned, its remote, visibility (public or private), owner and last commit date.

In the first round, ask:

1. Which repositories Home points at. Recommend those with recent commits that share Home's owner. Home is the planning repository: it holds its own copies of the planning workflows and the shared skills. So leave out the repositories they come from, such as `agentic-planning-template`, `agentic-planning-workflows` and `agent-skills`, unless the team develops them.
2. Whether Home is personal or shared with a team. Recommend shared when the owner is an organization.
3. Which file the user's harness loads at session start: `AGENTS.md`, `CLAUDE.md` or both. Copilot CLI and Codex read `AGENTS.md`; Claude Code reads `CLAUDE.md`. Recommend what their setup shows. The answer also confirms APM's `targets` in `apm.yml`. The template sets `copilot` and `codex` (`.agents/skills/`) and `claude` (`.claude/skills/`); recommend keeping all three, which suits teams using different agents.
4. Where child repositories live locally. Recommend sibling folders beside Home (`../<repo>`), with isolated parallel work in Home's ignored `.worktrees/<repo>`.

Done when every repository found is marked in or out, and the other questions are answered.

## Step 2: Inventory the shared material

Across the chosen repositories and the user's skill folders (`~/.copilot/skills`, `~/.agents/skills`, `~/.claude/skills`), list every skill (a folder with a `SKILL.md`), every `AGENTS.md`, `CLAUDE.md` and `.github/copilot-instructions.md`, every custom agent (`.github/agents/`), and every doc written for agents: coding standards, glossaries, ADRs.

Sort each item into one bucket:

- **shared:** true across repositories
- **duplicate:** the same item in several places; diff the copies and mark the newest
- **repo-specific:** about one repository's code, commands or domain
- **installed:** from a published skills repository, plugin or marketplace, including the packages already in `apm.yml`. A skill with the same name as one in an `apm.yml` package is a duplicate of that package's copy; recommend the package version.

Done when every item sits in exactly one bucket.

## Step 3: Agree the plan

Ask the second round of questions, which depend on Step 1:

1. Which repositories the backlog workflows may read for clarification and planning (`IMPLEMENTATION_REPOSITORIES`). Recommend the chosen repositories, up to 20. Repository names must be distinct ignoring owner and case, and must not be `awaiting-clarification`, `ready-for-planning` or `ready-for-implementation`.
2. Who answers architectural questions (`TECHNICAL_CONTACT`, a GitHub username). Recommend the user, or leave it unset for a personal Home.
3. If any of those repositories is private: how the backlog workflows and Copilot cloud agent sessions read them. Recommend one dedicated GitHub App for both, which mints short-lived read-only tokens. The alternative is a fine-grained `SOURCE_READ_TOKEN`, which covers the workflows only and leaves cloud sessions without private copies. Both cover one owner, so if the private repositories span several owners, raise it and recommend keeping the list to one owner.
4. Whether to adapt the community files that came from the template. Recommend: keep `LICENSE`, because its ISC notice must stay with the template's files; keep the issue forms and pull request template; and rewrite `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md` and `CODE_OF_CONDUCT.md` for this Home, with its maintainers as contacts, or remove them for a personal Home.

Then show:

- A table of every item from Step 2, where it is now, and its destination:
  - shared and duplicate: move to `.agents/skills/` or `docs/` in Home, one copy, newest version
  - repo-specific: stays in its repository
  - installed: stays installed. Recommend adding a published package to `apm.yml` when the team should share it and APM can install it (`owner/repo/path/to/skill#<tag>`, one entry per skill as the template does, or `owner/repo#<tag>` for a whole bundle).
- The new `AGENTS.md` sections that change: the title and intro, and **Other Repos** with one row per repository: `[<name>](<clone URL>) (<what it is>)`, its local path, and what to read first. Add a hint where a repository needs one. Keep the **Locate a checkout** rules and the `.worktrees/` example, changing only the example repository name. Past about 20 repositories, group the rows into one file per area under `docs/repos/` and point at those files instead.
- The community-file changes from question 4.
- The `apm.yml` changes: targets, and any packages added or removed. Say whether the APM CLI will be installed.
- The GitHub configuration from Step 5, listing each name, where it goes and why. Values come later.

Settle open items in further rounds. Done when the user approves the table, `AGENTS.md` and the configuration list.

## Step 4: Apply the plan

1. Update `AGENTS.md`. Replace the placeholder Other Repos paragraph and example row, and the `example-api` name in the worktree example. If the harness loads a different file, add that file as a one-line pointer to `AGENTS.md` (for `CLAUDE.md`, `@AGENTS.md`).
2. Apply the agreed community-file changes. If the organization has the `Story` and `Task` issue types, add `type: Story` to `.github/ISSUE_TEMPLATE/user_story.yml` and `type: Task` to `task.yml`, below `title:`.
3. Make sure `.gitignore` contains `/.worktrees/`, `/.copilot-context/`, `/.workflow-context/` and `apm_modules/`.
4. Initialise APM and pull the shared skills. APM is required; do not copy the skills in by hand instead.
   - If `apm --version` fails, install the CLI: `brew install apm` on macOS with Homebrew, otherwise `curl -sSL https://aka.ms/apm-unix | sh` on macOS or Linux (then open a new shell), or `irm https://aka.ms/apm-windows | iex` in PowerShell on Windows. See [Install APM](https://microsoft.github.io/apm/getting-started/installation/).
   - Apply the agreed `targets` and package changes to `apm.yml`. Add a skill with `apm install <owner>/<repo>/<path-to-skill>#<tag>` and remove one with `apm uninstall`, rather than editing by hand. Keep skills from the same repository on the same tag.
   - Run `apm install` from Home's root. It deploys each skill into `.agents/skills/` and `.claude/skills/`, writes `apm.lock.yaml` with the resolved commits, and marks deployed files as generated in `.gitattributes`. APM may also report personal skills it found in your home folder; those stay out of the lock file and git.
   - Check that every expected skill folder exists and that project skills such as `repo-setup` are untouched. In Copilot CLI, `copilot skill list` shows them as project skills.
   - If a package fails to resolve, report the error; a private package needs credentials (`apm auth github.com`).
5. Copy each shared item that is not available as a package in, keeping skill folders whole. Do not overwrite a folder APM deployed. List new skills in the README's skills table.
6. In each child repository, on a new local branch, remove the copies that moved, including skills now provided by an `apm.yml` package. Repository-specific material stays.
7. Clone any chosen repository that is missing locally into its agreed path.
8. Commit in Home, including `apm.yml`, `apm.lock.yaml`, `.gitattributes` and the deployed skills in `.agents/skills/` and `.claude/skills/`, so cloud sessions, teammates without APM and the backlog workflows get the same skills; the workflows stop if their skills are missing from `.agents/skills/`. Do not commit `apm_modules/`. Pushing Home and the child branches is the user's call. The cloud setup and backlog workflows read `AGENTS.md` and the workflow files from the default branch, so ask before continuing if the commit is not pushed there.

## Step 5: Configure GitHub

Work through only the items the user approved. Set variables yourself with `gh`; for each secret, give the user the exact command to run in their own terminal, and wait for them to say it is done. `gh secret set` without `--body` prompts for the value, so it never appears in chat or shell history.

Copilot cloud agent sessions read **Agents** secrets and variables. The backlog workflows and manual runs of **Copilot Setup Steps** read **Actions** ones. Set the setup-step names in both places.

| Name | Kind | Where | When |
| --- | --- | --- | --- |
| `COPILOT_GITHUB_TOKEN` | Secret | Actions | Always. The backlog workflows use it for Copilot. |
| `IMPLEMENTATION_REPOSITORIES` | Variable | Actions and Agents | When Home points at implementation repositories. |
| `TECHNICAL_CONTACT` | Variable | Actions | Optional. |
| `CONTEXT_APP_CLIENT_ID` | Variable | Actions and Agents | When a listed repository is private and the user chose the App. |
| `CONTEXT_APP_PRIVATE_KEY` | Secret | Actions and Agents | With `CONTEXT_APP_CLIENT_ID`. Set both or neither. |
| `SOURCE_READ_TOKEN` | Secret | Actions | When a listed repository is private and the user chose a token instead. |

### Copilot token

Ask the user to create a fine-grained personal access token from this prefilled link: <https://github.com/settings/personal-access-tokens/new?name=COPILOT_GITHUB_TOKEN&description=Home+backlog+workflows&user_copilot_requests=read>. Check with them that:

- **Resource owner** is their personal account, not an organization.
- **Account permissions → Copilot Requests** is **Read**. No repository permissions are needed.
- The account has an active Copilot license, and an expiry date suits the team. Tell them to note the expiry; the workflows fail at activation once it lapses.

Then they run:

```sh
gh secret set COPILOT_GITHUB_TOKEN --repo <owner>/<home>
```

### Implementation repositories and contact

Set these yourself. Use compact JSON with the exact `owner/name` values agreed:

```sh
gh variable set IMPLEMENTATION_REPOSITORIES --repo <owner>/<home> --body '["<owner>/<repo>","<owner>/<repo>"]'
gh variable set TECHNICAL_CONTACT --repo <owner>/<home> --body '<username>'
```

`gh variable set` cannot write Agents variables. Ask the user to add `IMPLEMENTATION_REPOSITORIES` with the same value under **Settings → Secrets and variables → Agents → Variables**, and confirm when done.

### Private source with a token

Only when the user chose a token instead of the App. Ask them to create a fine-grained personal access token with:

- **Resource owner:** the owner of the private repositories. An organization may need to approve the token.
- **Repository access:** only the listed private repositories.
- **Repository permissions → Contents:** **Read-only**. Metadata becomes read-only automatically. Nothing else.

Then they run:

```sh
gh secret set SOURCE_READ_TOKEN --repo <owner>/<home>
```

### Private source with a GitHub App

The backlog workflows and Copilot cloud agent sessions share this App. Ask the user to create a dedicated GitHub App owned by the repositories' owner:

- Turn off **Webhook**. Grant only **Repository permissions → Contents: Read-only**.
- Install it on that owner with **Only select repositories**, choosing just the listed repositories.
- Copy the App's **Client ID** and generate a private key (a `.pem` download). Do not open or read the key file.

Set the client ID variable yourself, then ask the user to add it as an Agents variable in the UI as above. For the key, give them:

```sh
gh secret set CONTEXT_APP_PRIVATE_KEY --repo <owner>/<home> < /path/to/key.pem
gh secret set CONTEXT_APP_PRIVATE_KEY --repo <owner>/<home> --app agents < /path/to/key.pem
```

Suggest they delete or securely store the downloaded key afterwards.

### Backlog conventions

- If the organization lacks the `Story` and `Task` issue types, tell the user that an organization owner can add them under **Organization settings → Planning → Issue types**. Until then, issue titles start with `[Story] ` or `[Task] `.
- The workflows create their lifecycle labels on first use; no label setup is needed.

Done when `gh secret list`, `gh secret list --app agents` and `gh variable list` show every approved name, and the user confirms the Agents variables.

## Step 6: Verify

1. If implementation repositories are configured, run **Copilot Setup Steps** and watch it:

   ```sh
   gh workflow run copilot-setup-steps.yml --repo <owner>/<home>
   gh run watch --repo <owner>/<home> --exit-status
   ```

   On failure, read the failed step's log and map it to the item that needs fixing: a clone failure usually means the App is not installed on that repository or lacks Contents read.
2. Offer a smoke test of the backlog. Recommend yes. Open a disposable Story that touches a configured repository, using the `Story` issue type or a `[Story] ` title prefix, written vaguely enough to draw questions. Watch **Clarify Backlog**, answer its questions with the recommended options, and confirm that the same run plans native Task sub-issues and moves the Story to `ready-for-implementation`. A failure at activation naming `COPILOT_GITHUB_TOKEN` means the secret is missing, expired or lacks Copilot Requests. Afterwards ask whether to close the test issues.

## Report

Report each plan row's outcome, the APM packages installed with their resolved versions, the child-repository branches created, the commit made in Home, each secret and variable configured (names only), the verification runs with links, and anything skipped with the reason. Note any token expiry dates the user gave you so they can diarise renewal.
