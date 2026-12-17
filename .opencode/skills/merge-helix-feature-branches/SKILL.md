---
name: Merge Helix Feature Branches
description: Integrate the Git buffer staging, Git chunk staging, and Vim-style buffer completion branches into feat/jak0b-helix.
---

## Workflow

1. Check `git status` and preserve any uncommitted work. Fetch `origin`, then verify the local and remote tips of:
   - `feat/git-buffer-staging`
   - `feat/git-chunk-staging`
   - `feat/vim-buffer-completion`
2. If `feat/jak0b-helix` already exists, inspect its history and tree before changing it. Delete local or remote refs only when the user explicitly asks for that; preserve the old merge commit long enough to reuse its conflict resolutions.
3. Create or check out `feat/jak0b-helix`. When a prior integration commit already includes these branches, use it as the base and merge any newer source tips with `git merge --no-ff <branch>`. This avoids re-resolving conflicts already handled in that integration.
4. Do not use an octopus merge for these branches without first checking for overlapping changes. They modify shared command documentation and Git staging code, so an octopus merge from `master` may conflict. If no prior integration commit exists, merge the branches individually and resolve conflicts while retaining all three features.
5. Verify every source tip is included with `git merge-base --is-ancestor <branch> HEAD`, inspect the final diff, and run relevant tests.
6. Push the resulting branch only when requested. If publishing, confirm the remote branch points to the completed integration.
