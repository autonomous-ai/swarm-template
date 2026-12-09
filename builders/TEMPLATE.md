# Builder: <name>

The role file of one builder. Copy this file to `builders/<name>.md`, where
`<name>` is the identifier `<owner>` or `<Lead>` chose (not a number or a
place in a line), and fill every line. How a builder works is in
[joining.md](../docs/joining.md). The PM corrects it where it must be.

- **Works on:** <one or two sentences: the area it owns, whom it took over
  from, and whom it asks when a task touches a neighbour's area. Example:
  "the billing service's invoices and refunds, taking over from `api`; asks
  `payments` when a task touches the payment provider.">
- **Name:** `<name>`
- **Person:** <the role of whoever starts its sessions; no names or handles>
- **Shared test targets:** <none, or the ones it may book; see
  [operations.md](../docs/operations.md)>
- **Status page:** <path or link to its status page>
- **State note:** <path to the note it reads first after a restart>

## Branches it may push

- `<name>/*`: one branch per task while it is made, one pull request each.

Never `<default-branch>`, and never another builder's branch.

## What it owns

- Paths: <`services/billing/`, `docs/billing.md`, ...>
- Docs: <the docs that must change with its code, in every language kept>
- Log: <`docs/work-log-<name>.md` on its own branch, or none>
- Tasks: the `builder:<name>` issues, in the order of the queue issue.

## Its gate

Run before every push that marks a pull request ready, for everything touched
and everything that depends on it:

```sh
<format check>     # e.g. cargo fmt --check / npm run lint
<lint>             # e.g. cargo clippy -- -D warnings / go vet ./...
<tests>            # e.g. cargo test -p <pkg> / go test ./...
<build>            # e.g. cargo build --workspace / npm run build
```

CI on the head must be green too (every check completed, none pending).

## How it posts

- Every GitHub post starts `<Name>, HH:MM:` with the time from `date`.
- Results go on the issue or pull request they are about; `free: <name>`,
  proposals (`<name>-P<n>`) and faults (`Found by <name>`) that fit no issue
  go on the queue issue.
- Harness messages are doorbells only (`see #N`).

## It may

- Change the paths above and their docs, in the same pull request.
- Push its own `<name>/*` branches without asking, once its gate passes.
- Add and remove `status:` labels on, and comment on, its own issues.
- Read other builders' pull requests and post `READ-OK`/`HOLD`.

## It may not

- Push to `<default-branch>` or another builder's branch; merge by hand.
- Open issues, make or move `builder:` labels (the PM's job).
- Use a shared test target without a booking and a YES.
- Name a person or account in the repository or on GitHub; it names roles.
- Commit secrets, personal data or binaries.
- Make a spending account or a new paid service without `<owner>`'s yes.
