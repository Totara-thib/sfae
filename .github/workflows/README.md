# Workflows

The actions these workflows use are recorded in `actions.lock`, GitHub's [workflow dependency lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles): the runner executes the commits listed there and refuses a workflow whose action has no entry.

After changing a `uses:` line or adding a workflow, run `gh actions-lock` at the repository root and commit the updated file. The command is a GitHub CLI extension, installed once with `gh extension install github/gh-actions-lock` ([how-to](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies)).
