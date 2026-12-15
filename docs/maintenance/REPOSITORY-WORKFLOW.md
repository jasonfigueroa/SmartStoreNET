# Repository workflow

This native fork of SmartStoreNET is a long-term project for working on a legacy .NET commerce application. The upstream maintainers have deprecated SmartStoreNET. Keep its history available while developing the maintained version in this fork. [Upstream README](https://github.com/smartstore/SmartStoreNET/blob/4.x/README.md)

## Remotes and branches

| Remote | GitHub repository | Use |
| --- | --- | --- |
| `origin` | [jasonfigueroa/SmartStoreNET](https://github.com/jasonfigueroa/SmartStoreNET) | Push development branches and open pull requests here. |
| `upstream` | [smartstore/SmartStoreNET](https://github.com/smartstore/SmartStoreNET) | Fetch the original project's history. Treat this remote as read-only. |

| Branch | Use |
| --- | --- |
| `4.x` | Keep it identical to upstream's `4.x`. Advance it only by fast-forward. |
| `main` | Maintained version and default branch. Merge changes through pull requests. |
| `feature/*` | New functionality and modernization. |
| `fix/*` | Bug fixes and technical debt. |
| `chore/*` | Tooling, dependencies, and maintenance. |
| `docs/*` | Documentation changes. |

## Make a development change

1. Use an issue to record the change and its acceptance criteria when it needs tracking.
2. Start from an up-to-date local `main`. Choose a branch prefix from the table and use a short, descriptive name.

   ```powershell
   git switch main
   git pull --ff-only origin main
   git switch -c docs/update-build-notes
   ```

3. Review your diff, run the checks applicable to the change, and commit it. Push the topic branch to the fork.

   ```powershell
   git push -u origin docs/update-build-notes
   gh pr create --repo jasonfigueroa/SmartStoreNET --base main --head docs/update-build-notes
   ```

4. In the pull request, explain why the change is needed, summarize the diff, and list the checks you ran. Link the issue if one exists.
5. Use squash merge for ordinary development when one commit captures the change. For upstream integration, select **Create a merge commit** so the upstream commits keep their original IDs. [Upstream synchronization](UPSTREAM-SYNC.md)

## Repository settings

- GitHub Issues, regular merge commits, and squash merging are enabled.
- GitHub requires pull requests for `main`, including for administrators. The rule requires zero approvals and no status checks. It blocks force pushes and deletion and permits merge commits.
- GitHub blocks force pushes and deletion on `4.x`, including for administrators. Fast-forward updates need no pull request, approvals, status checks, signatures, deployment, or linear history. The branch remains unlocked with no extra push restrictions.
- Automatic deletion of merged pull request branches is off to preserve `4.x`.
- The initial upstream `4.x` tree had no GitHub Actions workflow files. Review workflow triggers, permissions, dependencies, credentials, integrations, and deployment targets before enabling a future workflow.
- Keep credentials and deployment configuration containing secrets out of commits. Use the fork as the target for branch pushes and pull requests.

## License and attribution

The upstream README identifies Smartstore Community Edition as GPLv3. Retain the license text, copyright notices, and attribution. When distributing modified source, follow the GPLv3 notice and licensing requirements. When distributing binaries, use a corresponding-source method permitted by the license. See sections 4 through 6 for the exact conditions. [License](../../LICENSE.txt) · [Credits](../../CREDITS.txt)
