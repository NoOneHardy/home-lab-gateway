# Home Lab Gateway

An always-on Raspberry Pi that wakes home lab servers on demand, proxies traffic once they are ready, and shuts them down when idle. See `README.md` for the intended design and current status.

## Workflow

Before starting an implementation, read `docs/agents/workflow.md` and follow it through to the cleanup after the merge. In short:

- Work on a new branch in a new worktree, named `<type>/<issue number>-<few word description>`. The type is `feature`, `bug` or `task` and matches the GitHub issue type.
- Commit with the `commit` skill, rebase onto `develop` before every push, and open the PR against `develop`.
- Merge only when the user explicitly approves that PR.
- After the merge, remove the worktree and the local and remote branch, update `develop` in the main worktree, and make sure the issue is closed.

## Agent skills

### Issue tracker

Issues and specs live in this repo's GitHub Issues, managed with the `gh` CLI. Issue and PR titles always start with a gitmoji emoji followed by a description of a few words. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each using its default label name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
