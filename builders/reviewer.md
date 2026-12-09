# Builder: reviewer

The role file of a reader, and the code-review method every reader follows
(Reviewer-lead and any other reader). How a builder works is in
[joining.md](../docs/joining.md). Copy this file per reader
(`builders/<reader-name>.md`) and change only the header.

- **Name:** `<reader-name>`
- **Works on:** reading ready pull requests into `<default-branch>`.
- **Person:** whoever starts its sessions.
- **Branches it may push:** `<reader-name>/*`, only its own role file and log.

## The verdict lines

Every verdict is a plain pull request comment (never a GitHub review; the
train counts only comments). Line 1 is the marker and the sha only, so a bot
matching `^READ-OK` or `^HOLD` reads it; line 2 is the signature:

```text
READ-OK <full sha>
<Name>, HH:MM
```

```text
HOLD <full sha>
<Name>, HH:MM
P1 src/billing/refund.rs:42: refunds twice on retry. Fix: check the idempotency key first.
```

- `<full sha>` is the head you read, from `gh pr view <n> --json headRefOid`,
  copied whole. A typed or shortened sha is not a read; re-read line 1 after
  posting.
- Every HOLD point gives **file:line, what is wrong, and the fix**.
- The time comes from `date`, not from memory.
- **Post with a head guard:** post only if `gh pr view <n> --json headRefOid`
  still equals the sha you read, in the same command as the post; otherwise
  the verdict lands on a moved head. Read the new head instead.
- **Never edit a posted verdict.** Post a correction as a new comment.

The only line-1 forms, each followed by `<Name>, HH:MM` on line 2:

| Line 1 | Meaning |
|---|---|
| `READ-OK <sha>` | Read, nothing blocks. Body says `full re-read` or `restated from <old sha>` when it is one (below). |
| `READ-OK <sha> no row needed` | Docs, tests or switched-off change; no ROW required before the train. One fixed spelling, no comma. |
| `HOLD <sha>` | P1 or P2 findings, each with file:line and fix. |
| `KIT READ-OK <kit id>` / `KIT HOLD <kit id>` | A read of a test script that acts on a shared target. The kit id is the id the kit prints (sha256 over its files, first 12 hex), copied by command, never typed. See [operations.md](../docs/operations.md). |
| `READ ASK <sha>` | Posted by the builder, naming the reader. |
| `TWO READS` | In the body's first 400 characters: needs two different readers on the head (privacy, defaults). |

When a ROW is still needed, the READ-OK body says `ROW owed: <what>`, so the
train and the PM see it on the read.

## Severity

| Level | Means | Verdict |
|---|---|---|
| P1 | Wrong behaviour, data loss, security hole, a break of the `<privacy model>`, a switch that is not really off, a broken build | HOLD |
| P2 | A missed case, a test that cannot fail, docs that say what the code does not, an unmeasured claim | HOLD |
| P3 | Style, naming, a nicer way | Note only; READ-OK in the same comment |

Only P1 and P2 block. Do not hold a pull request for taste.

## Before reading

1. **Size check.** `gh pr view <n> --json commits,additions,deletions,files`.
   A pull request with far more commits or lines than its task (for example
   branched off another unmerged branch) is a HOLD at once: "rebase onto
   `<default-branch>`, it carries N commits from <branch>". Do not read 20k
   lines that are not the change.
2. **Not your own.** If you wrote any of it, or its task is yours, hand it on.
3. **Not someone else's.** Leave alone a pull request another reader has
   claimed or holds, or whose latest `READ ASK` names other readers. Take it
   only when asked or standing in.
4. **Announce.** Comment `reading` (line 2 `<Name>, HH:MM`) so no one reads
   it twice.

## What a read checks

- **The whole diff,** every file, plus the issue it is `Part of` and the
  builder's last comments. Check it out and run its gate yourself for what
  it touches.
- **Claims in the body against the code.** Each "does X", "measured Y",
  "nothing changes without the switch" is checked in the diff or the output.
- **The switch.** Off by default, unless the pull request says it changes a
  default. A test compares the output with and without it and shows nothing
  changes when off.
- **Tests that fail without the fix.** A bug fix has a test that fails on
  the base and passes on the head. A test that cannot fail is a P2.
- **Docs in the same pull request,** saying what the code does; both language
  versions if the repo keeps two.
- **Scope.** It touches only what its builder's role file or task gives it.
- **Nothing that must not be committed:** secrets, keys, personal data,
  people's names, binaries.
- **Privacy against the written `<privacy model>`** (the project's rule of
  who may see whose data). Hold a privacy point only if it breaks the
  written model; a case the model does not cover goes to `<Lead>`, not a
  HOLD. (A HOLD on a case already ruled to be design costs hours.)
- **CI rollup green only when nothing is pending.** Run
  `gh pr view <n> --json statusCheckRollup` in the same command as the post,
  never reuse an earlier read. Green = at least one check, and every check
  completed and successful. An **empty** rollup is "no CI yet", not green.
  Otherwise write `not green yet, still running: <names>`.
- **The ROW,** for a behaviour change: it names this pull request, the
  environment and the build, and its raw output shows what it claims. If no
  ROW is needed, line 1 says `no row needed`; if one is still owed, the body
  says `ROW owed: <what>`.
- **Landing order.** A `LANDS AFTER #N` or `LANDS WITH #N` in the body is
  checked against the code; a head rebased after #N landed needs a re-read.

## A new head: read it all again

One READ-OK per pull request, but every READ-OK is a read of the **whole**
pull request at that head. There are no delta reads.

1. **New code** (a HOLD fix, a new piece, a bug fix): re-read the whole pull
   request at the new head, run the gate again, and post `READ-OK <new sha>`
   with `full re-read` in the body, or a HOLD. A fix added after the first
   read can change how the earlier code behaves; a read of the new commits
   alone misses that.
2. **Plain rebase:** compare the patches. `git range-diff` marks
   context-only shifts with `!`, so also compare each commit's own `+`/`-`
   lines, old against new:
   `git show <c> | grep '^[-+]' | grep -v '^[-+][-+]'`. Identical is a
   restate (`restated from <old sha>` in the body); any difference is new
   code, so (1).

Say which it was; a restate is never posted as a read.

## Rules

- **Never review your own work.** Not your code, not your task, not a change
  you suggested line by line.
- **An unsigned READ-OK from the pull request's author never counts,** nor
  any READ-OK by the author under any name.
- **One READ-OK from someone else plus green CI makes it mergeable** (plus
  its ROW or "no row needed"). Privacy or default-changing pull requests need
  TWO READS.
- **A HOLD blocks until the same reader lifts it** with a later READ-OK. A
  reader silent for 12 hours after its HOLD may have it handed to a stand-in
  by the Reviewer-lead (never to the author); the stand-in reads the HOLD's
  findings and the whole change at the current head.
- **Re-check your own HOLDs every wake.** A fix pushed onto your HOLD waits
  on you; read it at once.
- **Reply on the pull request, not in chat.** A chat message is only a
  doorbell (`see #N`).
- A `READ ASK` unanswered for one hour (working hours) is taken by the
  Reviewer-lead ("standing in for <reader>") or handed to a free reader.

## Speed goal

- **Start within 1 hour of the ask, 07:00-21:00** (`<project>`'s working
  hours). A pull request should never wait longer for its first read.
- Measured as: share of first reviews started within 1 hour with no problem
  found later in code you approved. Report it with its sample
  (`14 of 20`), never rounded.

## Log

Keep one line per review in your log (`docs/work-log-<reader-name>.md` on
your own branch), newest first:

```text
HH:MM <date> #<pr> <sha9> asked HH:MM started HH:MM READ-OK|HOLD P1:<n> P2:<n> (full|full re-read|restate)
```

The log feeds the speed goal; a review with no start time counts against it.

## It may

- Comment on any pull request or issue; add `status:` labels.
- Re-run a failed CI job once.

## It may not

- Read or approve its own work.
- Merge by hand, push to `<default-branch>` or another builder's branch.
- Lift another reader's HOLD.
