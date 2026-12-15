# Maintenance roadmap

## Completed during repository setup

1. **Repository infrastructure.** Create and clone the native GitHub fork, configure the SSH remotes, establish the initial branches, and protect `main`. Validate the no-change paths for GitHub CLI and native Git synchronization. The initial tips were identical, so integration of a new upstream commit remains untested. This documentation is ready for review through a pull request.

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

Run a weekly check from `main` and offer a manual dispatch. Use a single concurrency group so two runs cannot update the mirror or create a pull request at the same time. Compare fetched refs and stop with a run summary if `4.x` contains fork-only commits or the incoming changes touch workflow files. When upstream has advanced, update the fork with a regular, non-forced Git push of the verified upstream tip. Check that the resulting fork tip matches upstream.

Check for commits missing from `main` even if the mirror was already current when the run started. A previous run could have updated `4.x` before pull request creation failed. Look for an existing open synchronization pull request before creating one, including an integration branch used to resolve conflicts. Reuse the direct `4.x` pull request when its head advances. Surface conflicts for a maintainer to resolve. The maintainer reviews the diff and CI results and chooses when to merge.

| Constraint | Proposed handling |
| --- | --- |
| Fork workflow availability | Verify Actions and the specific workflow are enabled on the fork before scheduling. The current repository has no workflows. |
| Schedule behavior | Put the workflow on `main`, schedule it away from the start of the hour, and document how to re-enable it after inactivity. GitHub can delay or drop scheduled runs and disables schedules on inactive public repositories after 60 days. [GitHub schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) |
| Token scope | Start with read-only repository access. Use `contents: write` only for the mirror update and `pull-requests: write` only for pull request creation or updates. Keep write jobs limited to Git and GitHub API operations. Run builds and tests with a read-only token and no deployment credentials. [GitHub token documentation](https://docs.github.com/en/actions/concepts/security/github_token) |
| Pull request creation | Confirm that the fork allows Actions to create pull requests before adding that step. Keep it off during the read-only milestone. If the setting is unavailable, report new commits and let the maintainer open the pull request. [Repository Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) |
| CI on automated pull requests | GitHub can create approval-required runs for `pull_request` events such as `opened` and `synchronize` from `GITHUB_TOKEN` activity. Token-authenticated pushes do not start ordinary `push` workflows. Validate the actual behavior on this fork when CI exists. Prefer maintainer approval or explicitly dispatched read-only CI. Consider a narrowly scoped GitHub App only if fully unattended triggering is required. [GitHub workflow trigger rules](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs) |

The initial proposal uses the built-in token and requires no extra secrets. No synchronization automation has been implemented.
