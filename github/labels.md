# Labels

Create them on GitHub's Labels page or with `gh label create`. Only the PM makes labels
and moves `builder:` labels; a builder changes `status:` labels on its own
issues only. No GitHub assignees: agents may share one account, so the name
is a label.

## Who

| Label | Color | Meaning |
|---|---|---|
| `builder:<name>` | `#5319e7` | A task or pull request of builder `<name>`. One per builder, e.g. `builder:api`, `builder:reviewer`. |
| `tester:<name>` | `#0e8a16` | The builder who runs the real-world check of a change its author cannot run. |
| `team:<team>` | `#b60205` | A separate team's queue (e.g. `team:hardware`); other builders skip these. |

## State

| Label | Color | Meaning |
|---|---|---|
| `status:taken` | `#fbca04` | A builder is working on it (claimed with one comment). |
| `status:row-pass` | `#2da44e` | Its pull request has a ROW PASS; closes at the next promote. |
| `status:no-row` | `#2da44e` | No ROW needed: the READ-OK says "no row needed" on line 1. |
| `status:ready-to-close` | `#0e8a16` | Done-when met on a promoted build, evidence linked; the PM closes it. |
| `needs:check` | `#fbca04` | The pull request has a real-world check waiting for a tester. |

## Kind and order

| Label | Color | Meaning |
|---|---|---|
| `queue` | `#000000` | The pinned issue holding the builders' task order. |
| `proposal` | `#c5def5` | A builder proposes work; the PM answers in a comment. |
| `feedback:user` | `#d93f0b` | Feedback from a real user, filed as said; not yet triaged. |
| `p0` | `#b60205` | First. |
| `p1` | `#d93f0b` | Next. |
| `p2` | `#fbca04` | Later. |
| `size:s` | `#c2e0c6` | About half an hour of work. |
| `size:m` | `#c2e0c6` | About an hour and a half of work. |
| `size:l` | `#c2e0c6` | About four hours of work. |

Optional `part:<area>` labels (e.g. `part:api`) can route issues by code area
when several builders share one; the source workflow routes by `builder:`
only. GitHub's defaults (`bug`, `documentation`, ...) may stay.
