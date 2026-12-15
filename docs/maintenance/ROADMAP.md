# Maintenance roadmap

## Completed during repository setup

1. **Repository infrastructure.** The native GitHub fork, SSH remotes, initial branches, and branch protections are in place. The GitHub CLI and commit-pinned native Git no-change paths have been validated. A real fast-forward update to the protected fork mirror remains untested.

## Original upstream baseline

| Item | Value |
| --- | --- |
| Upstream repository | [smartstore/SmartStoreNET](https://github.com/smartstore/SmartStoreNET) |
| Original upstream branch | `4.x` |
| Baseline commit | [`b6520754a3793da1bd4157589459b6cac7f2ef8c`](https://github.com/smartstore/SmartStoreNET/commit/b6520754a3793da1bd4157589459b6cac7f2ef8c) |
| Git committer date | February 27, 2023 at 19:28:06 UTC |

The baseline is the fixed starting point of the maintained fork and the original base of [PR #1](https://github.com/jasonfigueroa/SmartStoreNET/pull/1). The current `4.x` mirror moves as upstream advances. Keep using the full baseline SHA for historical comparisons.

Use the baseline to reproduce the original build and measure what has changed in the fork. Compare it with `main` during modernization, architecture and dependency assessments, security and technical debt reviews, and regression investigations.

```powershell
$baselineSha = 'b6520754a3793da1bd4157589459b6cac7f2ef8c'
git show --no-patch --format=%cI $baselineSha
git diff --stat $baselineSha main
git log --oneline "$baselineSha..main"
```

## Planned milestones

2. **Build the original application.** Use the unmodified source and the [upstream build instructions](../../how-to-build.txt). Record the toolchain versions and the command that reproduces the build.
3. **Set up local development.** Document the Windows prerequisites, restore process, local run steps, and debugging setup.
4. **Configure and initialize a development database.** Identify supported database engines, schema initialization and sample data steps. Document secure local configuration.
5. **Inventory architecture and dependencies.** Map the solution, modules, plugins, runtime dependencies, and external services. Record versions, ownership, and support status.
6. **Assess security and technical debt.** Review dependency advisories and configuration, assess exposure, and prioritize findings in issues.
7. **Establish automated tests and CI.** Capture a build and test baseline, add checks for critical behavior, and make reliable checks required on `main`.
8. **Plan Windows Server and IIS deployment.** Validate hosting and database requirements for the InterServer VPS. Test backup and recovery, rollout, and rollback procedures before a production release.
9. **Modernize incrementally.** Use the inventory and test baseline to pick small changes, track compatibility, and deliver them through focused pull requests.
10. **Automate upstream monitoring and synchronization.** Start with a read-only weekly check. Add branch updates and pull request creation after testing permissions and CI behavior.

## Proposal for upstream monitoring

Run a weekly check from `main` and offer a manual dispatch. Use a single concurrency group so two runs cannot update the mirror or create a pull request at the same time. Fetch both refs and capture the upstream SHA as the candidate. Stop with a run summary if the fork has commits outside that candidate's ancestry. Apply automation checks to the captured commit range and pause for maintainer review when it touches workflow, build, publishing, or deployment files. Record approval against the candidate SHA.

Before updating the fork, recheck the remote tips and stop for a new review if either moved. Push the approved SHA to `refs/heads/4.x` with a regular, non-forced push. Read the fork ref back and compare it with the approved SHA. If upstream advances during the update, review the new tip separately. [Commit-pinned synchronization procedure](UPSTREAM-SYNC.md)

Check for commits missing from `main` even if the mirror was already current when the run started. A previous run could have updated `4.x` before pull request creation failed. Look for an existing open synchronization pull request before creating one, including an integration branch used to resolve conflicts. Reuse the direct `4.x` pull request when its head advances. Surface conflicts for a maintainer to resolve. The maintainer reviews the diff and CI results and chooses when to merge.

| Constraint | Proposed handling |
| --- | --- |
| Fork workflow availability | Verify Actions and the specific workflow are enabled on the fork before scheduling. The current repository has no workflows. |
| Schedule behavior | Put the workflow on `main`, schedule it away from the start of the hour, and document how to re-enable it after inactivity. GitHub can delay or drop scheduled runs and disables schedules on inactive public repositories after 60 days. [GitHub schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) |
| Token scope | Start with read-only repository access. Use `contents: write` only for the mirror update and `pull-requests: write` only for pull request creation or updates. Keep write jobs limited to Git and GitHub API operations. Run builds and tests with a read-only token and no deployment credentials. [GitHub token documentation](https://docs.github.com/en/actions/concepts/security/github_token) |
| Pull request creation | Confirm that the fork allows Actions to create pull requests before adding that step. Keep it off during the read-only milestone. If the setting is unavailable, report new commits and let the maintainer open the pull request. [Repository Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) |
| CI on automated pull requests | GitHub can create approval-required runs for `pull_request` events such as `opened` and `synchronize` from `GITHUB_TOKEN` activity. Token-authenticated pushes do not start ordinary `push` workflows. Validate the actual behavior on this fork when CI exists. Prefer maintainer approval or explicitly dispatched read-only CI. Consider a narrowly scoped GitHub App only if fully unattended triggering is required. [GitHub workflow trigger rules](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs) |

The initial proposal uses the built-in token and requires no extra secrets. No synchronization automation has been implemented.
