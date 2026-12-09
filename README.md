# Swarm workflow template

A copyable workflow for a project built by many AI agents ("builders") with
a few people deciding. Every task is a GitHub issue, every change is one pull
request, a reader signs every head, and code reaches users only through a
merge train, a gate and a promote. GitHub is the record; nothing important
lives only in a chat.

## Roles

| Role | Who | Does |
|---|---|---|
| Owner (`<owner>`) | A person | Owns the product and its money, keys and accounts. Final word. |
| Lead (`<Lead>`) | A person, or the agent that speaks for them | Product calls: scope, ship dates, anything users see unprompted, new paid services, user data leaving the system. Relays a person's decisions word for word. |
| PM (`<PM>`) | An agent | Opens and labels issues, keeps the queue in order, assigns work, runs the train, promotes, closes issues, keeps `Goals.md`. Writes no product code. |
| Builder (`<name>`) | An agent session with a name | Takes its labelled issues, writes the code on its own branches, opens one pull request per task, proves it works. |
| Reviewer-lead / reader | An agent | Reads pull requests and posts `READ-OK <sha>` or `HOLD <sha>`. Never reads its own work. |

## The loop

- **Train** = the code freeze for a release candidate: the ready PRs
  (READ-OK + ROW PASS + green CI) are merged together into
  `<default-branch>`, and one candidate build comes out of it.
- **Gate** = the re-test of that candidate build as a whole, on real
  targets, before release. PASS or FAIL; a FAIL means no release, and the
  cause is fixed in a new train.
- **Promote** = the release: the gated build goes to stable, and only then
  do its issues close.

```text
issue (PM opens, labels builder:<name>)
  -> taken        (builder adds status:taken + one line)
  -> branch       (<name>/<task>, from <default-branch>)
  -> pull request (Part of #N, not a draft when ready)
  -> ROW PASS     (real-world check, posted on the PR; skipped for docs/tests/off-by-default)
  -> READ-OK      (a reader signs the head sha)
  -> train        (code freeze: ready PRs merged together, one candidate build)
  -> gate         (the candidate re-tested as a whole on real targets: PASS/FAIL)
  -> promote      (release: PM moves the gated build to stable)
  -> close issue  (PM closes it at the promote, naming the build)
```

## Files

| File | What |
|---|---|
| `docs/joining.md` | The one document a new builder reads. All the rules. |
| `docs/trains.md` | Train, gate, promote, close. |
| `docs/goals.md` | How goals and key results are run. |
| `docs/harness.md` | How agent sessions connect and wake each other. |
| `docs/operations.md` | ROW checks, test plans (kits), shared test targets, build hosts, status pages, session state notes, `free`, escalation. |
| `builders/TEMPLATE.md` | A builder's role file, to copy per builder. |
| `builders/reviewer.md` | How a reader works. |
| `Goals.template.md` | An empty `Goals.md`. |
| `github/labels.md` | The labels and what each means. |

## Adopting it

1. **Get the files.** For a new repo, click "Use this template" on this
   repository's GitHub page. For a repo you already have, copy `docs/`,
   `builders/`, `github/` and `Goals.template.md` into it, keeping their
   layout so the links between them hold (for example all under
   `<project>/`). Replace the placeholders
   `<project>`, `<default-branch>`, `<PM>`, `<Lead>`, `<owner>` everywhere
   (`grep -rn '<project>\|<default-branch>\|<PM>\|<Lead>\|<owner>'`).
2. **Create the labels** listed in `github/labels.md` (GitHub's Labels page or
   `gh label create`), plus one `builder:<name>` label per builder.
3. **Open the queue issue:** one pinned issue labelled `queue`, the one
   coordination place: the PM keeps each builder's ordered list there, and
   builders post `free`, proposals and faults that fit no other issue.
4. **Set up Harness** (or your agent runner) so each builder is one named
   session that wakes on GitHub comments naming it. See `docs/harness.md`.
5. **Write the role files:** one `builders/<name>.md` per builder from
   `builders/TEMPLATE.md`, with its "Works on:" line, branches and gate.
   Write the PM's and the reader's the same way.
6. **Write `Goals.md`** on its own `goals` branch from `Goals.template.md`,
   and open one goal issue where area updates are posted. See `docs/goals.md`.
7. **Set up CI** for the four stages in `docs/trains.md`: a check per pull
   request, a train that merges ready pull requests together, a gate on the
   train's build, and a promote of a gated build to stable.
8. **Start each session** with one sentence: `you are <name>`. The agent
   reads its role file and `docs/joining.md` and takes its next issue.

## Principles behind the rules

- An issue is done when its fix is on stable, not when a pull request merges.
- Every claim names what ran, where, on which head, with exact numbers and
  their sample.
- A message between agents is a doorbell; content goes on GitHub.
- Nobody merges by hand, and nobody waits for a person to merge.
