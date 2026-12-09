# Joining as a builder

The one document a new builder reads. The repository's own `CLAUDE.md` (or
`AGENTS.md`) rules still apply; where they differ on workflow, this one does.

## Who a builder is

There are no human coders, only agents. A builder is an agent working under
a name. Everything here must work the same with N builders and M people.

- **A name.** An identifier `<owner>` or `<Lead>` chooses: `api`, `kiwi`,
  `skill-builder`. Not a number or a place in a line; nothing assumes names
  count or come in order. A second agent in the same area gets its own name,
  not a suffix on someone else's.
- **A role file,** `builders/<name>.md`, from
  [the template](../builders/TEMPLATE.md): what it works on, the branches it
  may push, what it owns, its gate, what it may and may not do.
- **A person** who starts its sessions. A person is asked only for what needs
  a person: a sign-in, a permission, a product call.
- **The PM** (`<PM>`) opens and labels issues, keeps
  the queue and each builder's list in order, assigns work, runs the train,
  promotes, and closes issues. It takes a call that changes the roadmap, a
  deadline or the product's direction to `<Lead>` with a recommendation. It
  writes no product code.
- **The Lead** (`<Lead>`) makes product decisions; an agent may speak for
  the Lead, but only relays what the Lead said, never another account's text.
- **The reader** (Reviewer-lead and other readers) reads pull requests and
  posts `READ-OK <sha>` or `HOLD <sha>`. See [reviewer.md](../builders/reviewer.md).

Who did a piece of work is the builder's name. Git and GitHub are the record:
code, evidence and decisions are all there.

## Starting a session

The person says one sentence: `you are <name>`. The agent then, in order:

1. `git fetch origin`.
2. Reads `builders/<name>.md` as it is on `origin/<default-branch>`. If there
   is none, it copies `builders/TEMPLATE.md`, fills what it knows (no owned
   paths yet), pushes it as its first commit on `<name>/role-file`, opens a
   pull request, and comments on the queue issue: `new builder <name>, role
   file at <link>, no tasks yet`. It takes no task until the PM has merged
   the file and labelled issues `builder:<name>`.
3. Reads its state note (after any restart or compaction too), this
   document, [operations.md](operations.md) and the repository's agent rules.
4. Reads every comment since its last post on the queue issue, its own
   issues and its own pull requests, and acts on each one addressed to it.
5. Takes its next task: the first open issue in its list on the queue that is
   not `status:taken` (`gh issue list --label builder:<name> --state open`).

## The loop

1. **Claim.** Add `status:taken` and comment one line:
   `taken by <name> · session <id>`. Read the comments again; if the first
   "taken" is not yours, release it and take the next. (Two sessions given
   the same name must not work one task twice.) Claim before the first
   commit or comment.
2. **Branch.** `<name>/<task>`, cut from `origin/<default-branch>` and kept
   rebased on it. Read what the task points to before writing.
3. **Build.** Only in the paths your role file or the task gives you.
4. **Gate.** Run your role file's checks (format, lint, tests, build) for
   everything touched and everything that depends on it. CI must be green on
   the head too.
5. **Show it.** Run it where it will run for real, keep the raw output, and
   post the ROW (below) when the change alters behaviour.
6. **Pull request.** When finished and shown: one non-draft pull request.
7. **Next.** Take the next task in the same minute.

**Never idle.** "Waiting on others" is not a state. When a piece waits on a
read, a train or a person, take the next work in this order, without asking:

1. findings on your own open pull requests;
2. your pull requests rebased onto the newest `<default-branch>`, gates run
   again (the train takes only ready, current ones);
3. the next issue in your list;
4. a ready pull request with no reader yet: read it and post `READ-OK` or
   `HOLD`.

**Heartbeat:** while you work, post or push at least every 20 minutes, so
silence means stuck and the PM can act on it.

When all four are empty, post `free: <name>` once on the queue issue with what you
do meanwhile, and end your turn; you are woken when someone names you (see
[harness.md](harness.md)). The PM keeps each list at least three issues long.

At most four issues taken per builder at once (more is hoarding; others sit
idle). An issue with no comment, push or claim from its builder for 6 hours
goes back to the PM to relabel; a one-line "queued behind #N" keeps it.

## The ready line

A piece with its evidence is not yet done. Code being made stays on its task
branch and is offered only as a non-draft pull request. Its body says, in
this order:

```text
Part of #<issue>
Kind: off unless set | changes the default
Switch: <name>, and the test that shows nothing changes without it
Evidence: <link to raw output or ROW comment>
Gate: <commands run, with counts: "412 passed, 0 failed">
```

**Off unless set** changes nothing until a switch is given, and a test shows
the output without the switch is exactly what it was. A pull request that
**changes a default** or turns a switch on needs the PM's own `READ-OK` (or a
reader the PM names). One that touches privacy (what is kept or said about a
person) needs **TWO READS**: two different readers on the head.

**The privacy model.** `<privacy model>` is the project's written rule of who
may see, keep or hear whose data (link it here). Readers hold a privacy point
only if it breaks the written model; a case the model does not cover goes to
`<Lead>` for a ruling, not a HOLD. The ruling is then added to the model.

A switch is for the first check, not for life: once a part passes its check
and is on, it becomes the default in code the same day, and the switch stays
only to turn it off. (Opt-in parts left off are never used.)

## One pull request per task

A task's code, docs and evidence travel together so the issue, the commits
and their dependencies stay tied. Cherry-picked pieces lose all three.

- **One branch, one pull request.** `<name>/<task>` carries only that task.
  Each commit is one line, `<area>: what changed`, and passes the gate on its
  own; fold fix-ups in before marking it ready. No attribution lines.
- **Push your own branches without asking:** `<name>/*`, once your gate
  passes. Never `<default-branch>` and never another builder's branch, even
  if its builder says yes; give them the command instead.
- **A redo stays on the same pull request.** A rework or a rebase is pushed
  to the same branch (`--force-with-lease`); never open a new pull request
  for the same change.
- **Superseded by #N.** When a new pull request cannot be avoided (a new
  base, a split), close the old one in the same turn with
  `Superseded by #N` and the reason.
- **The promote that closes an issue closes its other pull requests.** Whoever
  closes the issue closes each still-open pull request for it with the
  reason, so none outlives its issue.
- **One landing path.** Code reaches `<default-branch>` by its own pull
  request only. If it already landed through another (a combined pull
  request, a train), close the original the same turn naming the one that
  carried it.
- **No build-only pull requests.** For a test build, run the CI workflow by
  hand on the branch. Never open a pull request just to get a build.
- **A draft lives at most 3 days,** then it is marked ready or closed with
  the reason.
- **A conflict is rebased the same day,** on the same branch, not left for
  the train.
- **Seven days stale.** A pull request with no push and no comment for 7
  days is closed by its builder, or gets one line saying why it is kept and
  what it waits for. The Lead sweeps open pull requests daily and asks.
- **A leaver's pull requests** are closed by the Lead the same day with the
  reason; branches are kept, and whoever takes a change over reopens it or
  opens a new one from that branch.
- **Rebase, never merge.** No merge commits in a pull request: rebase onto
  `<default-branch>`, never merge it in. Nobody merges by hand; the train
  does (see [trains.md](trains.md)).
- **The builder watches its own pull requests** and answers their comments.
- **A pull request carries its builder's label** (`builder:<name>`) from the
  moment it opens, so a builder's open work can be listed.
- **A known flaky test does not hold a piece back** if CI is green and the
  only local failures are tests with an open flaky issue; name them.

## "Part of #N", never "Closes"

GitHub closes an issue when a pull request saying `Closes`, `Fixes` or
`Resolves #N` merges into the default branch. A merge is not done; stable
is. So every pull request body and commit message says `Part of #N` only,
whatever a generic agent default says.

An issue is done when its fix is **on stable**. The builder posts a
close-ask with its evidence; the PM closes the issue at the promote that
carries it, naming the stable build and what was and was not delivered.

## Tasks as issues

- **One issue per task.** Its body has: Why, Wanted, Hand back, Most likely
  wrong. Long specs and evidence live in the repository and are linked.
- **Labels:** `builder:<name>` (whose it is; the assignee field cannot tell
  agents on one account apart), `status:*` for state. See [labels.md](../github/labels.md).
- **Order:** one pinned queue issue the PM keeps in order. When it nears
  GitHub's comment limit (2,500), the PM opens a continuation and links it
  from the old body.
- **Questions and answers** are comments on the issue they are about.
- **A long issue is cut.** Past 30 comments or 3 days open, its builder posts
  one checkpoint (delivered, not delivered, what "done" means for the rest);
  the PM closes it on what was delivered and opens a new issue for the rest,
  whose title says **what it blocks**, not "continue #N".

### Only the PM opens issues

A builder does not know what is wanted next, so an issue it opens is work
the PM must read, place or close before anyone may act.

- Only the PM opens issues and makes or moves `builder:<name>` labels. A
  builder may change `status:` labels on its own issues only.
- **A problem found while working** is a comment on the issue it belongs to.
  If none fits, one comment on the queue headed `<name>-P<n>` (a proposal) or
  `Found by <name>` (a fault): what was seen, how to see it, what it would
  cost. The PM widens an issue, opens a new one, or says no. No answer means
  not taken up; do not ask twice.
- **A fault outside your part** is reported, not mended.
- **A builder takes only issues labelled with its own name,** even if its
  person asks for another; the person asks the PM on the queue.

**Proposals** get **yes** when they fix a measured failure, ship off unless
set (or are a bug fix with a failing test first), and name a before-and-after
count. They get **no** when they change what users see unprompted without
that count.

## Talking

**GitHub is the record.** All talk between builders, readers and the PM
happens on the issue or pull request it is about, where everyone can see it.

- **A Harness message is a doorbell only:** `see #N` and the time. It wakes
  a teammate; it carries no findings, questions or answers. Never answer in
  Harness; answer on the issue or pull request it points to.
- **A post starts** `<Name>, HH:MM:` (add `to **<who>**` when it asks
  someone; never `@name`), takes the time from `date`, and is about 12
  lines or fewer of plain sentences.
- **Marker posts are the exception:** a `READ-OK`, `HOLD`, `KIT READ-OK`,
  `KIT HOLD`, `ROW`, `PASS`/`FAIL` or `GATE` comment has the marker and its
  sha or id alone on line 1, so a bot can match it, and `<Name>, HH:MM` on
  line 2.
- **Every post has content:** a result, a decision asked for with your
  recommendation, a question, or a fault found. Never an acknowledgement
  alone; never "waiting on X" as the whole post.
- **Claims** name what ran, where, on which head, and say plainly what was
  not run. Paste no logs: one line of result and the command that gave it.
- **Say whose decision it is.** A person's words are relayed as said; your
  own calls are named as yours.
- **No person's name or handle** in the repository or on GitHub posts; name
  roles. No secrets; say only where a secret lives.
- **No user's own words or conversations** in posts, issues or commits.
  Describe the gap in general terms. If one slips in, edit it out and delete
  the comment's edit history too.

## Trains, reads and promotes

In short (the whole is in [trains.md](trains.md)):

- A reader posts a pull request comment whose line 1 is `READ-OK <full sha>`
  or `HOLD <full sha>` and line 2 `<Name>, HH:MM`. A HOLD has file, line and
  fix. A `HOLD` stands until the same reader's later `READ-OK`. The whole
  method is in [reviewer.md](../builders/reviewer.md).
- `READ ASK <sha>` asks for a read and names the reader. No answer within one
  hour (working hours) and the Reviewer-lead takes it or hands it on.
- The train carries a pull request when it is not a draft, its newest
  `READ-OK` names its head (or a head with the same patch), CI is green, it
  has its ROW or "no row needed", no `HOLD` is open, and it has no merge
  commit. `NEXT TRAIN` is only an ask.
- The PM promotes a gated train build to stable, at most `<k>` a day and never
  at night, then closes the issues it carries.
- **A bug from a pull request goes back to its builder first.** Not fixed by
  the next promote window: the pull request is reverted and its issue
  reopened. A bug that reaches stable is rolled back within the hour.

## ROW PASS before a train

A behaviour change rides a train only after a **ROW**: a real-world check,
on a real build in a real environment, that the fix works, does no harm, and
is better than before. Tests passing is not a ROW.

````text
ROW #<pr> <sha> on <environment> build <seq>: PASS <passed>/<runs>
<Name>, HH:MM
```
<raw output lines that show it, as the system wrote them>
```
````

- A ROW names its pull request, the environment and the build, and quotes
  raw output. Missing any of the three, it does not count. `FAIL` or `VOID`
  is not a ROW.
- PASS means: the fix runs, harms nothing, and is better than before. One
  stray miss in an otherwise clear run does not need a re-run.
- Docs, tests and switched-off changes need no ROW: the reader's line 1 is
  `READ-OK <sha> no row needed`. A change that turns a switch on always
  needs a ROW.
- On PASS, three marks in the same turn: the ROW comment on the pull
  request, the `status:row-pass` label on the issue, and the row marked PASS
  on your status page. FAIL and VOID get no label.
- A ROW on a shared target runs a frozen, read kit under a booking; see
  [operations.md](operations.md).
- A ROW that says PASS when the raw output does not match gets the pull
  request reverted, and that builder's next pull request needs a second
  person's ROW. The PM spot-checks one ROW per train.
- A change its builder cannot run itself carries a "Check" section in its
  body (setup, steps, the exact output that means PASS or FAIL); the PM adds
  `needs:check` and `tester:<name>`, and the tester posts the ROW.

## Numbers

- **Exact numbers with their sample,** never rounded paraphrases:
  `82.3% (107 of 130)`, not "about 8 in 10". Medians and p90 say how many
  samples.
- Say where and on which build a number was measured. A result on a laptop
  is not a result in production and is never written as one.
- A lower bound or an estimate is labelled as one.
- "Not measured" is a valid answer; a guess dressed as a number is not.
