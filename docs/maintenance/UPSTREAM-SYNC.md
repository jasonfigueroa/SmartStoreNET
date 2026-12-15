# Upstream synchronization

Run the examples from the fork checkout. Use the same PowerShell session for capture and update. Check `git remote -v` first. Both `origin` URLs must point to the fork, and `upstream` must point to `smartstore/SmartStoreNET`. Keep other Git operations in this checkout paused until verification finishes.

## Synchronize the exact commit you review

Use native Git when you need to control which commit reaches the fork. Fetch both remotes, capture their tips, and check that the local and fork mirrors can both fast-forward to the captured upstream commit.

```powershell
. {
    $reviewedUpstreamSha = $null
    $worktree = git status --porcelain
    if ($LASTEXITCODE -ne 0 -or $worktree) { throw 'Start with a clean working tree.' }

    git fetch upstream
    if ($LASTEXITCODE -ne 0) { throw 'Upstream fetch failed.' }
    git fetch origin
    if ($LASTEXITCODE -ne 0) { throw 'Fork fetch failed.' }

    $upstreamTip = git rev-parse --verify 'refs/remotes/upstream/4.x^{commit}'
    if ($LASTEXITCODE -ne 0) { throw 'Cannot resolve upstream 4.x.' }
    $forkMirrorSha = git rev-parse --verify 'refs/remotes/origin/4.x^{commit}'
    if ($LASTEXITCODE -ne 0) { throw 'Cannot resolve fork 4.x.' }
    $localMirrorSha = git rev-parse --verify 'refs/heads/4.x^{commit}'
    if ($LASTEXITCODE -ne 0) { throw 'Cannot resolve local 4.x.' }

    foreach ($mirrorSha in @($forkMirrorSha, $localMirrorSha)) {
        git merge-base --is-ancestor $mirrorSha $upstreamTip
        if ($LASTEXITCODE -eq 1) { throw "Mirror tip $mirrorSha is outside upstream history." }
        if ($LASTEXITCODE -ne 0) { throw 'Git could not check ancestry.' }
    }

    $incoming = "$forkMirrorSha..$upstreamTip"
    git --no-pager log --oneline $incoming
    if ($LASTEXITCODE -ne 0) { throw 'Cannot list incoming commits.' }
    git --no-pager diff --stat $forkMirrorSha $upstreamTip
    if ($LASTEXITCODE -ne 0) { throw 'Cannot list incoming changes.' }
    git --no-pager log --full-history -m -p $incoming -- .github '*.yml' '*.yaml' '*.ps1' '*.cmd' '*.bat' '*.sh' '*.proj' '*.csproj' '*.props' '*.targets'
    if ($LASTEXITCODE -ne 0) { throw 'Cannot inspect automation changes.' }

    $reviewedUpstreamSha = $upstreamTip
    "Upstream commit for review $reviewedUpstreamSha"
}
```

If either ancestry check fails, stop. Compare the histories with `git log --left-right --graph --oneline origin/4.x...upstream/4.x`. Preserve both tips and investigate fork-only commits or an upstream rewrite.

Review the listed commits and file changes before continuing. The targeted log includes changes to GitHub workflows and common build, publish, deployment, and script files. Use the file list to inspect automation outside those paths and follow scripts called by any changed workflow. Check triggers, permissions, credentials, external integrations, and deployment targets before mirroring a change that could run automation.

After approving the displayed SHA, run the next block. It checks for branch movement, merges the approved commit, and pushes that exact SHA. The final checks read the local ref and query the fork directly.

```powershell
. {
    if (-not $reviewedUpstreamSha) { throw 'Capture and review the upstream commit first.' }
    $worktree = git status --porcelain
    if ($LASTEXITCODE -ne 0 -or $worktree) { throw 'The working tree must be clean.' }

    $liveUpstream = git ls-remote --exit-code --refs upstream refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $liveUpstream -cne "$reviewedUpstreamSha`trefs/heads/4.x") {
        throw 'Upstream moved or could not be read. Fetch and review again.'
    }
    $liveFork = git ls-remote --exit-code --refs origin refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $liveFork -cne "$forkMirrorSha`trefs/heads/4.x") {
        throw 'The fork mirror moved or could not be read. Fetch and review again.'
    }

    git switch 4.x
    if ($LASTEXITCODE -ne 0) { throw 'Cannot switch to local 4.x.' }
    $localTip = git rev-parse --verify HEAD
    if ($LASTEXITCODE -ne 0 -or $localTip -cne $localMirrorSha) {
        throw 'Local 4.x moved. Fetch and review again.'
    }

    git merge --ff-only $reviewedUpstreamSha
    if ($LASTEXITCODE -ne 0) { throw 'Fast-forward merge failed.' }
    $localTip = git rev-parse --verify refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $localTip -cne $reviewedUpstreamSha) {
        throw 'Local 4.x does not match the reviewed commit.'
    }

    $liveFork = git ls-remote --exit-code --refs origin refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $liveFork -cne "$forkMirrorSha`trefs/heads/4.x") {
        throw 'The fork mirror moved or could not be read. Fetch and review again.'
    }
    git -c push.followTags=false push origin "${reviewedUpstreamSha}:refs/heads/4.x"
    if ($LASTEXITCODE -ne 0) { throw 'Push failed. Fetch and inspect before retrying.' }

    $verifiedLocal = git rev-parse --verify refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $verifiedLocal -cne $reviewedUpstreamSha) {
        throw 'Local verification failed.'
    }
    $verifiedFork = git ls-remote --exit-code --refs origin refs/heads/4.x
    if ($LASTEXITCODE -ne 0 -or $verifiedFork -cne "$reviewedUpstreamSha`trefs/heads/4.x") {
        throw 'Remote verification failed. Fetch and inspect before retrying.'
    }
    "Local and fork 4.x verified at $reviewedUpstreamSha"

    $currentUpstream = git ls-remote --exit-code --refs upstream refs/heads/4.x
    if ($LASTEXITCODE -ne 0) { throw 'Could not recheck upstream after the push.' }
    if ($currentUpstream -cne "$reviewedUpstreamSha`trefs/heads/4.x") {
        Write-Warning 'Upstream moved after the pre-update check. Review the new tip in a separate run.'
    }
}
```

If a tip moves before the update checks, stop and start a new review. If upstream moves after the check, the current run can still publish only the reviewed SHA. Fetch and review the newer tip in a separate run. If Git rejects the push, leave the local tip intact and inspect both remotes. A normal push refuses to overwrite fork history outside the approved commit's ancestry. A concurrent push that advances the fork to an ancestor of the approved SHA can still allow the same safe fast-forward. [Git push rules](https://git-scm.com/docs/git-push#_push_rules)

## Synchronize with GitHub CLI

Use this convenience option only when you accept GitHub's live upstream tip. Run the capture and review checks first. `gh repo sync` takes a branch name and has no way to pin the SHA. GitHub can sync a newer commit that arrived after the review, including workflow changes. Use the commit-pinned procedure when review of the exact update is required.

```powershell
. {
    if (-not $reviewedUpstreamSha) { throw 'Run the capture and review step first.' }
    gh repo sync jasonfigueroa/SmartStoreNET --branch 4.x
    if ($LASTEXITCODE -ne 0) { throw 'GitHub sync failed. Fetch and inspect both remotes.' }
    git switch 4.x
    if ($LASTEXITCODE -ne 0) { throw 'Cannot switch to local 4.x.' }
    git pull --ff-only origin 4.x
    if ($LASTEXITCODE -ne 0) { throw 'Local fast-forward failed. Fetch and inspect before retrying.' }
}
```

Check the result with `git rev-parse 4.x` and `git ls-remote --exit-code --refs origin refs/heads/4.x`. If the tips differ, stop and inspect before retrying. [GitHub CLI sync reference](https://cli.github.com/manual/gh_repo_sync)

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

Check the current local and fork mirror tips independently. A later upstream tip can be newer than the one integrated in the pull request.
