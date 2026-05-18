# Mentorship POC: `everestctl` as a database-management CLI

> Doc-only PR — flagging a runnable POC for
> [issue #1818](https://github.com/openeverest/openeverest/issues/1818)
> and the corresponding LFX 2026 Term 2 mentorship slot.
> Not asking to merge code into this repo. Just making the POC
> visible to maintainers and looking for early direction.

## The POC

**Repo:** https://github.com/alokkumardalei-wq/everestctl-poc

It's a standalone Go module that uses an in-memory backend, so the
whole command surface runs without a Kubernetes cluster. The README
at the top of that repo has a ~75-second demo GIF and a few Mermaid
diagrams (command tree, architecture, `db create` flow).

What it covers from the issue brief:

- `db list / get / create / delete / logs` (PostgreSQL, MySQL, MongoDB)
- `cluster list / register / status`
- `plugin list / install / configure`
- Shell completion (bash, zsh, fish, powershell)
- Multiple output formats (`table`, `json`, `yaml`)
- ~88% test coverage on the new packages

## What's in this PR

Just this note. No changes to `commands/`, `pkg/cli/`, or anywhere
else in the tree.

## Asks for maintainers

1. Is the direction shown in the POC compatible with your plans for
   `everestctl`?
2. If yes, which slice would you want to see implemented first —
   `db`, `cluster`, or `plugin`?
3. If you'd prefer a formal proposal under `docs/process/` using
   `short_proposal_template.md` before any implementation PRs,
   happy to write one based on the POC and your feedback.
