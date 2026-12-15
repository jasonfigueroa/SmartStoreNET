# Upstream synchronization

Run these PowerShell commands from the fork checkout with a clean working tree. Fetch from `upstream` and push only to `origin`. Work through one command block at a time and stop on errors.

## Check for changes and divergence

```powershell
git status --short
git remote -v
git fetch upstream
git fetch origin
git rev-list --left-right --count origin/4.x...upstream/4.x
git log --oneline origin/4.x..upstream/4.x
git diff --name-status origin/4.x..upstream/4.x -- .github/workflows
```

The two counts are commits unique to the fork and upstream, in that order. A left count of zero allows synchronization. If both counts are zero, the remote branches already match. If the left count is nonzero, stop and inspect both sides of the history.

If the diff lists workflow changes, review the incoming workflows before advancing `4.x`. Check their triggers, permissions, integrations, credentials, and publish or deploy steps. Pause the update if it could activate an unreviewed workflow.

```powershell
git log --left-right --graph --oneline origin/4.x...upstream/4.x
```

Before either update path, confirm the local branch also has no commits outside upstream's history.

```powershell
git merge-base --is-ancestor 4.x upstream/4.x
$LASTEXITCODE
```

Proceed only on exit code `0`. Exit code `1` means the local tip is outside upstream's ancestry. A higher code indicates a Git error. Keep all branch tips intact while you investigate. Escalate an upstream history rewrite or a fork-only commit for a maintainer decision.

## Synchronize 4.x

### GitHub CLI

Always run the ancestry checks first. Synchronize the selected branch without `--force`, then pull the fork's result into the local branch.

```powershell
gh repo sync jasonfigueroa/SmartStoreNET --branch 4.x
git switch 4.x
git pull --ff-only origin 4.x
```

If the sync reports a conflict, stop and fetch both remotes to check which refs changed. [GitHub CLI sync reference](https://cli.github.com/manual/gh_repo_sync)

### Native Git

Fetch and run the same checks before using this path. The merge stops unless it can fast-forward. The regular push protects against overwriting a fork branch that moved after you fetched.

```powershell
git fetch upstream
git switch 4.x
git merge --ff-only upstream/4.x
git push origin 4.x
```

### Verify the mirror

```powershell
git fetch upstream
git fetch origin
git rev-parse 4.x origin/4.x upstream/4.x
```

All three IDs should match. If upstream moved during the update, rerun the checks against the new tip. If either copy of `4.x` has commits outside upstream's history, leave it intact and investigate.

## Bring upstream commits into main

Fetch `origin`, then check which upstream commits are missing from the maintained branch. The tip IDs of `main` and `4.x` can differ after normal development.

```powershell
git fetch origin
git log --oneline origin/main..origin/4.x
gh pr list --repo jasonfigueroa/SmartStoreNET --state open --base main --head 4.x
```

Open a pull request only when the log lists commits to integrate and there is no open synchronization pull request for those changes. If a pull request from `4.x` is already open, GitHub will show the latest commits when its head advances. Review the updated diff before merging.

```powershell
gh pr create --repo jasonfigueroa/SmartStoreNET --base main --head 4.x --title "Merge upstream updates" --body "Integrate changes from upstream SmartStoreNET."
```

Review the changes and run the applicable checks. Select **Create a merge commit**, or use `gh pr merge` with `--merge`. Leave `4.x` in place after the merge. Squash or rebase merging changes commit IDs or omits the original upstream ancestry, which makes later comparisons include commits you have already integrated.

### Resolve a conflict on a separate branch

If GitHub reports conflicts with `main`, create a temporary integration branch from the current `origin/main`. Avoid GitHub's **Update branch** and conflict editor on the direct `4.x` pull request, since those can write to its head.

```powershell
git fetch origin
git switch -c chore/upstream-sync-YYYY-MM-DD origin/main
git merge --no-ff --no-commit origin/4.x
```

Use the actual date for the branch name. Resolve the conflicts on that branch, stage the resolved files, inspect the staged diff, and run applicable checks. Use `git merge --abort` if you need to abandon the in-progress merge. When ready, commit the merge, push the integration branch to `origin`, and open a replacement pull request to `main`. Link and close the original pull request once the replacement is ready. Merge the replacement with a regular merge commit.

### Verify upstream ancestry after merging

Note the full upstream commit ID included in the pull request. Replace `UPSTREAM_COMMIT_SHA` below with that ID. Exit code `0` confirms that the merged upstream commit is an ancestor of the fork's `main`.

```powershell
git fetch origin
git merge-base --is-ancestor UPSTREAM_COMMIT_SHA origin/main
$LASTEXITCODE
```

Repeat the mirror verification independently. A later upstream tip can be newer than the one integrated in the pull request.
