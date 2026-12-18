# Pull latest from remote (`@git-commands-pull`)

Use this command to fetch all updates from the remote and check out the `main` branch in the **shared commands submodule** (`.cursor/commands/shared`) — the `cursor_commands` repository.

## Submodule path

All steps operate inside the shared commands submodule. Resolve the path relative to the workspace root:

```python
from pathlib import Path

submodule_path = str(Path(workspace_root) / ".cursor" / "commands" / "shared")
```

## Step 1 — Fetch all from remote

Fetch all updates from the remote inside the submodule:

```python
import sys
from pathlib import Path

_git_helpers = Path(workspace_root) / ".cursor" / "commands" / "shared" / "git"
if str(_git_helpers) not in sys.path:
    sys.path.insert(0, str(_git_helpers))

import git_commands as gc

gc.git_fetch(all_remotes=True, cwd=submodule_path)
```

If the fetch fails, stop and tell the user.

## Step 2 — Check out `main`

Switch to the `main` branch inside the submodule:

```python
gc.git_switch("main", cwd=submodule_path)
```

If the switch fails (e.g. the branch does not exist or there are conflicting local changes), stop and tell the user.

## What it does (summary)

Fetches all updates from the remote and checks out the `main` branch in the shared commands submodule. This is useful for syncing the local submodule to the latest released state before using other commands.