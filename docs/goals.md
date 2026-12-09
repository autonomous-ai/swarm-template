# Goals

How goals and key results (OKRs) are run. The table lives in `Goals.md`,
started from [Goals.template.md](../Goals.template.md).

## Where

- **`Goals.md` lives on its own branch** (`goals`), not on
  `<default-branch>`: it changes daily and must not ride trains or need
  reads. Only the PM writes it.
- **One goal issue** collects the updates. Each goal may also have its own
  issue for detail; the table links it.
- **Goal numbers go on the goal issue, not the queue issue.** The queue
  issue is for coordination; numbers there are lost.

## The table

One section per area, headed by the area name and its owner, with one line
saying what "good" means for users. Then:

| Column | Holds |
|---|---|
| Goal | What users get, in plain words. |
| Key result | One number, one bar, one date: `>= 95% of X, on <where>; due <date>`. |
| Progress | The latest exact number with its sample, where and when measured, and a link to the comment with the raw data: `82.3% (107 of 130), staging, 9 Dec`. "Not measured" if so. |
| Owner | The builder or agent that moves it. A shared goal names both. |
| Next step | The next action with its time: `Run the 144-case set Thu 21:30`. |

One short line per cell; detail goes on the issue.

## The daily rhythm

1. **Each area's owner posts one update a day** on the goal issue by a set
   time (for example 07:00): the area's rows, each with its number, sample,
   link and next step.
2. **The PM copies them into `Goals.md`** by a later set time (for example
   07:30), and sets the header's "Updated" time from the clock.
3. An area with no update keeps its old number, marked `no update <date>`.
   Never carry an old number forward unmarked.

## Numbers

- Exact, with the sample: `60.7% (17 of 28)`, not "about 60%".
- Say where it was measured and on which build. A number from a test
  environment is not a production number.
- A lower bound or an estimate is labelled as one; a median or p90 says how
  many samples.
- A number moves up only with a real measurement; a failure users or a
  tester see moves it down at once.

## Shared goals

A goal shared by two teams names **both owners** and **splits the target**
into each team's part (`team A's part <= 10/day; team B's part <= 2/day;
together <= 12/day`), so each part has one owner and one number.

## A goal that will be missed

Say so as soon as it is likely, with the real number: "3.23 s median on 107,
2.2 s by Friday is likely to miss". Do not round it up or go quiet. At the
due date, the owner and the PM decide together: carry it over with a new
date and a reason, change the bar (the Lead's call), or drop it. Each is a
line on the goal issue.

## Review

Before each goal is set, check no other team already owns the same goal; a
duplicate is merged into one shared goal with both owners.
