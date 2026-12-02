---
name: install
description: Install factory-reza skills from this repository into Cursor, Claude Code or another agent. Use when the user says install this skill, paste a factory-skill GitHub URL, or wants the toolkit available before running other factory-reza commands.
argument-hint: "[repo-url] [cursor|claude|all] [global|project|full] [skill-name ...]"
disable-model-invocation: true
---

# Install factory-reza

Arguments: $ARGUMENTS

You are onboarding an agent and a human to this toolkit. Follow every step in order. Do not skip verification.

Canonical repository:

- Repo URL: `https://github.com/Astro-Reza/factory-skill`
- Default branch: `main`
- Raw base: `https://raw.githubusercontent.com/Astro-Reza/factory-skill/main`

If you are not inside a checkout of this repo, load this file from the raw URL above before continuing.

## 1. Parse the request

| Input | Source | Default |
| --- | --- | --- |
| Repository URL | Arguments or user message | `https://github.com/Astro-Reza/factory-skill` |
| Agent surface | `cursor`, `claude` or `all` in arguments | Detect from context; if unknown, ask once |
| Install scope | `global`, `project` or `full` in arguments | `global` for Cursor; for Claude Code use the plugin path |
| Skill subset | Extra arguments after scope | All entry skills plus step skills the table below lists |

Normalize any GitHub URL to `owner/repo` and branch `main` unless the user names another branch.

## 2. What gets installed

Copy one folder per skill. Each folder contains `SKILL.md`. Include step skills that entry skills depend on.

| Folder | Type | Purpose |
| --- | --- | --- |
| `install` | entry | This installer |
| `help` | entry | Pick the next skill |
| `initial` | entry | New project from Figma |
| `existing` | entry | Audit an existing repo |
| `onboard` | entry | Agent arrives in a gated codebase |
| `handover` | entry | Switch coding agents |
| `pr-review` | entry | PR review or CI setup |
| `winning-product` | entry | Product / R&D scoring |
| `frontend-review` | entry | Mathematical UI review |
| `2d-pr-review` | step | Templates for `pr-review` |

Entry skills load prompts from the repository when `prompts/` is not beside them. A light install (skills only) is valid.

## 3. Choose install mode

| Mode | When | What you do |
| --- | --- | --- |
| `global` | User wants skills in every project (default for Cursor) | Copy or symlink skill folders into user-level skills directory |
| `project` | User wants skills only in the open repository | Copy or symlink into project-level skills directory |
| `full` | User wants offline prompts and templates without raw GitHub fetch | Clone the whole repository under the project or home directory, then symlink each `skills/<name>` into the agent skills directory |

Ask only if scope is missing and the user did not say “everywhere” or “this repo only”.

## 4. Install by agent surface

### 4.1 Cursor

User-level directories (first that exists on the machine):

1. `~/.cursor/skills/`
2. `~/.agents/skills/` (shared with some other agents)

Project-level directories:

1. `<workspace>/.cursor/skills/`
2. `<workspace>/.agents/skills/`

Procedure:

1. Obtain skill folders:
   - If already in a git checkout: copy from `./skills/<name>`.
   - Otherwise: clone shallow `git clone --depth 1 <repo-url> /tmp/factory-skill-install` or download each `skills/<name>/SKILL.md` and supporting files from raw GitHub.
2. For `full` mode: clone into `<target>/.factory-reza/` or `~/.factory-reza/`, then symlink `<clone>/skills/<name>` → skills directory as `<name>` (not nested `factory-reza/initial`).
3. For `global` or `project` light mode: `cp -R skills/<name> <skills-dir>/<name>` for each folder in section 2 (and `2d-pr-review/templates` when copying `2d-pr-review`).
4. Tell the user to enable **Sync Skills for Cloud Agents** in Cursor Settings → Agents if they use Cloud Agents with personal skills.

Invoke after install: type `/` in Agent chat and choose `help` or another skill name.

### 4.2 Claude Code

Do not copy folders by hand unless the user cannot use the plugin.

1. Run:

```
/plugin marketplace add Astro-Reza/factory-skill
/plugin install factory-reza@factory-skill
```

2. Skills appear as `/factory-reza:<name>`.
3. If marketplace install fails, copy skill folders into the plugin skills path the user's Claude Code documentation names, or run `global` Cursor procedure and tell the user to use skill names without the `factory-reza:` prefix.

### 4.3 Other agents

1. Find the agent's skills directory in its documentation.
2. Run the same copy or `full` symlink procedure as Cursor.
3. Invoke by the skill `name` in each `SKILL.md` frontmatter.

## 5. Verify

Run checks and record pass or fail.

| Check | Pass when |
| --- | --- |
| Folders exist | Every installed `<skills-dir>/<name>/SKILL.md` is present |
| Frontmatter | Each `name` field matches the folder name |
| `help` readable | Open `help/SKILL.md` and list all entry skills for the user |
| `2d-pr-review` | `templates/` exists if `pr-review` was installed |
| Full clone | If `full` mode, `prompts/for-initial-build.md` exists under the clone path |

If any check fails, fix before claiming success.

## 6. Onboard the user and the agent

Print this block to the user:

1. **Installed:** list skill names and paths.
2. **First command:**
   - Cursor: `/help` then follow its recommendation.
   - Claude Code: `/factory-reza:help`
3. **Typical paths:**
   - New codebase from Figma → `initial`
   - Existing repo → `existing`
   - Contest or R&D decision → `winning-product`
   - UI feels off → `frontend-review`
   - Agent joining a gated repo → `onboard` (in that product repo, not here)
4. **Re-install:** user can say `install this skill https://github.com/Astro-Reza/factory-skill` again; overwrite or merge skill folders only.

Then run the `help` skill logic yourself: recommend exactly one skill for the user's current workspace (product code vs this toolkit repo).

## 7. Stop

Do not edit the user's product application code during install unless the user asked for `project` install inside that repo and approved writing under `.cursor/skills/`.