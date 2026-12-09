# Operations

The machinery around the loop: real-world checks, test plans, shared test
targets, build hosts, status pages, session continuity, and escalation.

## ROW: the real-world check

A behaviour change rides a train only after its ROW PASS
([joining.md](joining.md), "ROW PASS before a train").

- **PASS** = it works, does no harm, and is better than before, with exact
  numbers and their sample (`PASS 9/10`, `p50 1.2 s, p90 2.1 s, n=12`).
  Aim for about 10 runs when the change is about quality; one stray miss in
  a clear run needs no re-run.
- **FAIL** = it does not work, or harms something. Back to the builder.
- **VOID** = the run did not test the change (wrong build, wrong setup, the
  plan's own fault). Find the cause before running again; do not re-run
  blind.
- **On PASS, three marks in one turn:** the ROW line on the pull request,
  the `status:row-pass` label on the issue, and the row marked PASS on the
  builder's status page. FAIL and VOID get no label.
- A ROW measures the real user path, as a user would do it, not a shortcut
  around it.

## Test plans ("kits")

A kit is a script that acts on a shared target. A broken kit wastes the
target's time for everyone, so a second builder reads it first.

**The kit id** is the id the kit prints for itself: a sha256 over its files,
first 12 hex characters. It is always copied by command, never typed; a
typed id is not an id.

1. **Freeze it:** copy it to a frozen location named by its id; nothing
   runs from a working copy.
2. **DRY run** the exact launch line with stubs, so the first real run is
   not the first run. Syntax-check every part that runs on the target, not
   only the local part.
3. **A second builder reads it** (about 10 minutes, against the product's
   code) and posts, on the task's own issue or pull request, line 1
   `KIT READ-OK <kit id>` or `KIT HOLD <kit id>`, line 2 `<Name>, HH:MM`.
   The ask cites the product constants it relies on as `file:line`. A new
   or changed step needs a new read.
4. The kit asserts its preconditions **before** taking the target, stops
   itself if the target is not in the expected state, and **puts the target
   back** to the product's state when it ends, whatever the outcome. Verify
   the put-back by reading the found state, not by trusting the script's
   "OK".
5. **A dead-man on the target:** before any change, the kit arms a timer on
   the target itself that runs the put-back at the hard end, so a dead
   script or a lost connection still lets the target go. Test the dead-man
   command once on the target (a service manager may expand `$` and `%` in
   unit commands).
6. Replay a real, earlier output through the kit's judge before trusting its
   verdict.

**How a reader reads a kit:** in its own copy, never in the author's folder.
Check the frozen copy holds the id that was asked for. Link each `../`
sibling the kit uses next to your copy, and copy any fixture output folders
it reads. Start the DRY run in the first minute, then read while it runs.

## Shared test targets

Devices, environments or staging stacks that several builders use.

- **Booked through the Lead.** The builder asks with: target, minutes, the
  kit id with its `KIT READ-OK`, and a **fresh preflight**: a read-only run
  of the kit's checks on the real target, at most 15 minutes old, with no
  refusals. A preflight against stubs does not count.
- **The YES file.** The Lead writes `<target>-YES` whose **line 1 is the
  kit id**, copied by command. The builder's runner starts only when line 1
  matches its kit. The Lead says YES only to the builder's own ask, and only
  after any reader still reading has finished.
- **The lock.** Take the target's lock for every touch, the preflight
  included, and check the target's turn line first: never touch a target
  during another builder's run.
- **A hard end.** Every booking has an end time; the dead-man enforces it.
- **Stopping a run:** by its STOPFILE or its recorded pid, never by
  `pkill -f` (it matches other builders' processes).
- **Move aside, never delete** on a target: a file you replace is renamed
  with a backup suffix, so the put-back can restore it.
- **A target owned by a real person** gets no tests that touch that person's
  data; use test accounts and test data there.
- **START and END** are posted on the schedule issue by the builder, with the
  verdict at END. On END, the Lead asks what starts next in the same turn.
- **A target never sits idle.** Each day at about 16:30 the Lead plans every
  target's schedule to the next morning; an idle target is filled at once
  from ready kits. A guard that refuses a run over a minute is fixed (shrink
  the run), not waited out.
- Read-only reads of a target need no booking; any change does.

## Build hosts

- Builders never build on the coordinator's machine (the Lead's or PM's):
  its disk and CPU serve coordination.
- Builds go through a **shared remote build router** that picks a build host
  with a **per-host cap** on concurrent jobs. A refused job (host busy)
  is reported at once, not retried silently; CI on the pull request is the
  fallback.
- A build may run while a test runs on a target, unless the target is the
  build host.

## Status pages

- **One page per builder:** its open issues, each with state (taken, in
  review, ROW PASS, on stable), next step, and the time of that step. Short:
  one line per issue; detail stays on GitHub.
- **The header time is taken from the clock** (`date`) on every edit, never
  typed.
- **A script checks the pages:** every open `builder:<name>` issue appears,
  every row has a next step with a time, and the header time is recent.

## Session continuity

- Each agent keeps a **state note**: what it holds, what waits on whom, the
  next steps with times, and anything it promised. It updates the note when
  any of these change.
- After a restart or a context compaction, the agent **reads its state note
  first**, then GitHub (the issue itself, never a summary of it), before it
  says anything about status.

## free

A builder with no task posts `free: <name>` once on the queue issue, with what
it is doing meanwhile (a read, a test, a doc). The PM or the Lead gives the
next task within the hour. A builder may propose an unowned piece in one
line and start it unless the PM says no within 15 minutes; a piece another
builder holds is never taken.

## Escalation

A person is asked only for what agents cannot do: **hands** at a device,
**permissions** (sign-ins, access, sudo), **money** (a paid service, a
spending account) and **publishing** (anything public in the owner's name).

- The Lead gathers these into **one message** per round, each item with a
  recommendation and a default that applies at a stated time if there is no
  answer.
- Before asking a person, check the code, the issues and past decisions; a
  question already answered is not asked again.
- What a person says is a fact for the team; the Lead relays it as said and
  acts on it, rather than relaying an agent's doubt back.
