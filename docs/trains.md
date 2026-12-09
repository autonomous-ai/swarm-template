# Trains, gates and promotes

## Definitions

- **Train** = the code freeze for a release candidate: the ready pull
  requests (READ-OK + ROW PASS + green CI) are merged together into
  `<default-branch>`, and one candidate build comes out of it.
- **Gate** = the re-test of that candidate build as a whole, on real
  targets, before release. PASS or FAIL; a FAIL means no release, and the
  cause is fixed in a new train.
- **Promote** = the release: the gated build goes to stable, and only then
  do its issues close.

The stages are CI-agnostic; any runner works if each stage has what it
needs. A candidate build is numbered by a sequence, written `<seq>` below.

## 1. Per pull request (CI)

Runs on every push to an open pull request, draft or not. A newer push
cancels the older run. It tests the pull request **merged with**
`<default-branch>`, and keeps the build output named after the head sha.

- Format, lint, tests and build for everything touched and everything that
  depends on it.
- A docs-only pull request may skip the build, but still runs a docs check
  (links, anchors) and needs a read.
- Green means at least one check ran, and every check completed and
  succeeded. Pending is not green; **no checks is not green**.
- A pull request trigger does not re-run when only the base branch changes.
  Add the `edited` event to the trigger's types (so a base change re-runs
  CI), or close and reopen the pull request.

## 2. The train

A bot (on the PM's machine or in CI; one bot at a time) cuts a train when
ready pull requests are waiting. A pull request is carried when:

- it is not a draft and targets `<default-branch>`;
- its newest `READ-OK` names its head, or a head with the **same patch**: a
  plain rebase keeps a read when each commit's own `+`/`-` lines are
  identical, old against new (context-only shifts are not a change);
  TWO READS when it asks for them;
- no `HOLD` is open on it;
- its CI is green on that head;
- it has its ROW PASS, or a `READ-OK <sha> no row needed` line 1 (that exact
  spelling); a pull request that turns a switch on always needs a ROW;
- its landing order is met: `LANDS AFTER #<pr>` in the body means it is
  carried only once that pull request has landed; `LANDS WITH #<pr>` means
  the two ride the same train or neither does. A head rebased after the
  other landed needs a re-read;
- it has **no merge commit** and merges clean.

The bot then: rebases the set onto `<default-branch>` in order, runs one CI
run on the combined head, and on green fast-forwards `<default-branch>`
("rebase and merge", so history stays one line of one-line commits). A pull
request that fails is left out with `TRAIN-OUT <seq>: <cause>` (not a HOLD:
only a reader lifts a reader's HOLD); the bot clears it on the pull
request's next green head. The rest go on. One train open at a time. Pull
requests that landed by train may show as **Closed**, not Merged; the bot
comments the commit that carried each.

The build from that head is the **candidate** `<seq>`. `NEXT TRAIN` on the
queue issue is only an ask. The PM may close a train before its merge if a
`HOLD` lands after the cut.

What the train needs: a token that can push `<default-branch>`, the markers
read from line 1 of pull request comments, and a log of why each pull
request sat out (once per head).

## 3. The gate

The candidate `<seq>` is installed on the shared gate targets and tested as
a whole: every change it carries plus the **core checks** (the handful of
user paths that must always work). Run by a gate owner, not the builders.

- Each builder whose change is visible to users also checks **its own
  change on `<seq>`** and posts line 1 `PASS <seq> #<pr>` or
  `FAIL <seq> #<pr>`, line 2 `<Name>, HH:MM`, on the queue issue.
- The gate result is line 1 `GATE PASS <seq>` or `GATE FAIL <seq>: <cause>`,
  line 2 `<Name>, HH:MM`, with the raw output linked.
- A FAIL on a core check holds `<seq>` for everyone; a FAIL on one change
  holds it for that change (it is reverted in the next train).
- **A gate runs as soon as a candidate exists,** any hour. Only the promote
  waits for working hours. The gate owner may keep one bounded watcher on
  the candidate's CI ([harness.md](harness.md)).

What the gate needs: real targets booked for it
([operations.md](operations.md)), a fixed core-check list, and a frozen,
read test plan.

## 4. The promote

Only the PM promotes. At most **`<k>` a day** (for example 3), only between
**07:00 and 21:00** (`<project>`'s time zone), never at night when nobody
can roll back.

1. Before naming `<seq>`, read every pull request merged since the last
   stable: any open P1 or P2 finding holds it until its fix lands.
2. The promoted build is **the one the gate ran on**, never a newer one.
3. Point stable at `<seq>`, then verify stable's manifest (sequence and
   commit).
4. Write release notes: one plain line per change a user would notice;
   switches still off get none.
5. **Close the issues** it carries: for each pull request in `<seq>`, find
   its issue, read its last comment, close it naming the build and what was
   and was not delivered. Close any other open pull request for that issue
   with `Superseded by #<pr>` or the reason.
6. Post on the queue issue: the build, its commit, what is in it and not,
   the gate result.

A hotfix is promoted the same day, not batched. **A bug that reaches stable
is rolled back within the hour** (promote the previous build back), and the
fix ships the same day.

## Reverts

- A bug from a pull request goes back to its builder first. Not fixed by the
  next promote window: the pull request is reverted in the next train and
  its issue reopened.
- A ROW that said PASS when the raw output did not match: revert, and that
  builder's next pull request needs a second person's ROW.
