# Commit and release shared rules (`@git-rules-commit-and-push`)

Use this command to commit, merge, tag, and push a release of the **shared rules submodule** (`.cursor/rules/shared`) — the `cursor_rules` repository.

This is **not** the same as `@git-commit-and-push`, `@git-commands-commit-and-push`, or `@git-merge-to-main`, which operate on the main project or the commands submodule. This command targets the rules submodule's own repository only.

## Workflow overview

1. **Ensure `develop` branch** — verify the submodule is on `develop`; if not, switch to it.
2. **Commit and push on `develop`** — stage, commit (with an auto-composed message), and push.
3. **Determine version** — if the user supplied a version, use it. Otherwise, look up the latest version tag in the submodule and prompt the user for the new version, showing what the current one is.
4. **Merge to `main` and tag** — merge `develop` into `main` with a versioned merge commit and annotated tag.
5. **Stay on `main`** — after the merge, remain on `main` (do **not** return to `develop`).

It is not this command's job to edit files. If you spot an error, you may mention it, but continue running the workflow without editing any files.

## Submodule path

All steps operate inside the shared rules submodule. Resolve the path relative to the workspace root:

```python
from pathlib import Path

submodule_path = str(Path(workspace_root) / ".cursor" / "rules" / "shared")
```

## Step 1 — Ensure `develop`

Before doing anything else, check the current branch inside the submodule. If it is not `develop`, switch to it:

```python
import sys
from pathlib import Path

_git_helpers = Path(workspace_root) / ".cursor" / "commands" / "shared" / "git"
if str(_git_helpers) not in sys.path:
    sys.path.insert(0, str(_git_helpers))

import git_commands as gc

gc.git_switch("develop", cwd=submodule_path)
```

If the switch fails (e.g. the branch does not exist), stop and tell the user.

## Step 2 — Commit and push on `develop`

Use **`git_commit_and_push`** in **`commands/shared/git/git_custom_commands.py`**.

**Always pass `path`** pointing to the submodule. The two arguments you must always supply are **`path`** and **`message`** (composed below). Unless the user explicitly specifies other arguments, leave them out and let **`git_commit_and_push`** use the defaults.

If `git_commit_and_push` reports nothing to commit, that is fine — continue to the next step (the user may have already committed manually).

### Composing the commit message

Analyze the staged changes (or the full working tree if staging everything) **inside the submodule** to determine the appropriate type, scope, and details.

#### Type prefixes (conventional commit format):
- `feat:` — New rule or major rule addition
- `fix:` — Bug fix in a rule or supporting content
- `refactor:` — Restructuring without changing behavior
- `docs:` — Documentation or rule description changes
- `chore:` — Maintenance tasks (formatting, housekeeping, etc.)
- `style:` — Formatting or cosmetic changes

#### Message structure:

```
type: brief summary

- Detailed bullet points explaining changes
- Technical details about implementation
- Benefits and improvements
- Any breaking changes or important notes
```

The summary line should be concise (under 50 characters when possible). Include enough detail in the bullet points for meaningful code review and future reference.

Do not add a trailing tool or editor signature to the message.

## Step 3 — Determine version

If the user provided a version when invoking the command, use it and skip this step.

Otherwise, look up the **latest version tag** in the submodule using functions from **`commands/shared/git/git_commands.py`**.

**Primary** — use `git_describe`:

```python
r = gc.git_describe(tags=True, abbrev=0, cwd=submodule_path, capture_output=True, check=False)
if r.returncode == 0:
    current_version = r.stdout.strip()
```

**Fallback** (if `git_describe` fails, e.g. no tags exist yet) — list all tags sorted by version:

```python
r = gc.git_tag(list_tags=True, sort="-v:refname", cwd=submodule_path, capture_output=True, check=False)
if r.returncode == 0 and r.stdout.strip():
    current_version = r.stdout.strip().splitlines()[0]
else:
    current_version = None  # no tags exist yet
```

Then **ask the user** for the new version, showing the current one. For example:

> The current version of `cursor_rules` is **v1.2.0**. What version should this release be?

If no tags exist yet, tell the user this is the first release and ask what version to use.

Do **not** invent a version yourself.

## Step 4 — Merge to `main` and tag

Use **`git_merge_to_main`** in **`commands/shared/git/git_custom_commands.py`**.

**Always pass `path`** pointing to the submodule, and pass the **`version`** from Step 3. Leave all other arguments at their defaults unless the user specifies otherwise.

```python
git_merge_to_main(
    path=submodule_path,
    version=version,
)
```

`git_merge_to_main` will merge `develop` into `main` with `--no-ff`, create an annotated tag, push `main` and the tag, and then return to `develop`.

## Step 5 — Stay on `main`

After `git_merge_to_main` returns (it checks out back to `develop`), switch to `main` inside the submodule:

```python
gc.git_switch("main", cwd=submodule_path)
```

The final state of the submodule should be on the `main` branch at the newly tagged merge commit.

## Superproject pointer

After this workflow, the superproject (the main project) will show a dirty submodule pointer because the submodule's HEAD has moved. This command does **not** commit in the superproject — that is a separate step the user can handle with `@git-commit-and-push` when ready.

## What it does (summary)

Ensures the submodule is on `develop`, stages and commits any changes there, merges into `main` with `--no-ff` and an annotated version tag, pushes everything, and leaves the submodule on `main`. If the user did not supply a version, the agent prompts for one after showing the current latest tag.