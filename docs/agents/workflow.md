# Implementation workflow

Every implementation runs on its own branch in its own git worktree, so several Claude sessions can work locally at the same time. The main worktree (the original clone) stays on an up-to-date `develop`; don't implement there.

## Types

The issue type and the branch prefix always match.

| GitHub issue type | Branch prefix | Use for                                            |
| ----------------- | ------------- | -------------------------------------------------- |
| `Feature`         | `feature/`    | New functionality                                  |
| `Bug`             | `bug/`        | Something that doesn't work as intended            |
| `Task`            | `task/`       | Everything else: docs, refactoring, config, chores |

Branch name: `<type>/<issue number>-<few word description>`, lowercase and hyphenated, e.g. `feature/12-wake-on-http-request`.

## 1. Start

1. Make sure the issue exists and has a type. If the type is missing, set it: `gh issue edit <n> --type <Feature|Bug|Task>`.
2. From the main worktree, create the branch and its worktree from the latest `develop`. The folder name is the branch name with `/` replaced by `-`:

   ```bash
   git fetch origin
   git worktree add --no-track -b feature/12-wake-on-http-request .claude/worktrees/feature-12-wake-on-http-request origin/develop
   ```

3. Switch the session into it with the `EnterWorktree` tool, passing the folder as `path`. If the branch already has a worktree, enter that one instead of creating another.

## 2. Commit

Commit everything onto that branch with the `commit` skill.

## 3. Open the PR

1. Always rebase onto the latest `develop` before pushing, including later pushes to an open PR: `git fetch origin && git rebase origin/develop`. Re-run the checks if the rebase brought in changes.
2. Push: `git push -u origin HEAD`. If the rebase rewrote commits that were already pushed, use `git push --force-with-lease origin HEAD`. Only ever force-push your own implementation branch, never `develop` or `main`.
3. Open the PR against `develop`, with `Closes #<n>` in the body: `gh pr create --base develop --title "<gitmoji> <short description>" --body "..."`.

## 4. Merge

The user merges the PR, or explicitly approves Claude merging it. Approval covers that one PR only.

## 5. Clean up after the merge

1. Confirm the PR is merged: `gh pr view <pr> --json state` reports `MERGED`. Otherwise stop.
2. Return the session to the main worktree: `ExitWorktree` with `action: "keep"`. In a session that never entered the worktree, `cd` to the first path in `git worktree list`.
3. Update `develop`, then remove the worktree folder and both branches:

   ```bash
   git checkout develop
   git pull --ff-only origin develop
   git worktree remove .claude/worktrees/feature-12-wake-on-http-request
   git branch -D feature/12-wake-on-http-request
   git push origin --delete feature/12-wake-on-http-request
   git fetch --prune
   ```

   `-D` is needed because squash and rebase merges look unmerged to git. The remote branch may already be gone; that's fine.
4. Check the issue with `gh issue view <n> --json state` and close it if the PR didn't: `gh issue close <n> --comment "Implemented in #<pr>"`. If the PR covered only part of the issue, leave it open and say so.

If `git worktree remove` or `git checkout` refuses because of uncommitted changes, don't force it: report what is there and ask. Only clean up the worktree of the merged PR; the others belong to other sessions.
