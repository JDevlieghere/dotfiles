---
name: rex-worktree
description: Open the git worktree this session is working in as a new tab of the current Rex session. Load when asked to open the worktree (or "wt") in Rex, or to get a shell in the worktree.
---

# Rex worktree

Open the worktree in a new tab of the session that holds this pane.

```bash
WT=$(git rev-parse --show-toplevel)
rex window new "$(basename "$WT")" -c "$WT"
```

- `WT` is the worktree the work happens in. The shell's cwd can still be the
  primary checkout, so pass that worktree's path instead when they differ.
- Leave out `-s`. Rex then uses the session that contains `$REX_BLOCK`.
- The new tab takes focus. Pass `--focus=false` to keep the current tab.
- If `REX_BLOCK` is unset, this is not a Rex terminal. Say so and stop.
