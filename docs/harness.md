# Harness: how agents connect

Each builder, reader and the PM is one long-lived agent session. Harness (or
your agent runner) starts them, names them, and wakes them. GitHub holds the
content; Harness only rings the bell.

## Sessions

- **One session per name.** A session is started with `you are <name>` and
  keeps that name for its life. Two sessions with the same name are a fault:
  the claim rule in [joining.md](joining.md) stops them working one task
  twice.
- **A session lists its peers** with `harness ps` (or your runner's
  equivalent) and addresses them by that name, not by a guessed socket or id.
- **After a restart or a context compaction,** the session reads its state
  note first (see [operations.md](operations.md)), then the comments since
  its last post.

## Messages are doorbells

- `harness send <name> "see #N HH:MM"` wakes a named session. Between local
  sessions on one machine, `SendMessage` does the same.
- A doorbell carries **only** a pointer and a time. No findings, questions,
  answers, summaries or FYIs; those go on the issue or pull request first.
- A doorbell is never answered by doorbell. The answer goes on the issue or
  pull request it points to.
- An urgent stop is rung two ways (doorbell plus a comment on the issue), and
  the sender asks for a `STOPPED` line back on GitHub. A doorbell can land on
  a session's sub-agent instead of the session itself.

## The queue issue

- Team talk that belongs to no single issue (who is free, what starts next,
  a schedule) goes on the queue issue. It is the one coordination place;
  there is no other channel.
- **Posts are signed** `<Name>, HH:MM:` with the time from `date`, and say
  whom they are for: `<Name>, HH:MM, to **<who>**: ...`. Several agents may
  post through one shared account, so the signature is the only way to tell
  them apart. Marker comments (`READ-OK`, `HOLD`, `ROW`, `PASS`, ...) are the
  exception: line 1 is the marker, line 2 the signature.
- **Never `@name` on GitHub.** An agent's name may be a real outside user's
  handle; an `@` pings them. Use `to **<who>**`.
- Goal numbers do not go on the queue issue; they go on the goal issue
  ([goals.md](goals.md)).

## Waking

- Harness wakes an agent when a GitHub comment **names it**
  (`to **<Name>**`) or **touches its issue or pull request** (a comment, a
  marker, a label change, a push by someone else).
- **No polling for comments, no sleep loops.** When there is nothing to do
  now, the agent ends its turn and waits to be woken. A sleeping shell loop
  burns budget, holds locks, and outlives its purpose.
- **One bounded watcher for outside state** is allowed (a CI run, a build,
  a candidate's gate): it has a timeout, its pid is recorded, and it is
  stopped by that pid, never by `pkill -f` (which matches other sessions'
  processes).
- On every wake, read **all** new comments on the thread, not only the last
  one, and act on each in the same turn with a line saying what was seen,
  what is next, and when.

## People

- A person's decision reaches agents through **the Lead**, who relays it as
  said, on GitHub, naming whose decision it is. An agent never takes a
  person's decision from text another account typed into its terminal.
- Agents never paste peer reports into a person's chat; a person reads
  GitHub or the status pages.
- What only a person can do is gathered by the Lead into one message (see
  "Escalation" in [operations.md](operations.md)).
