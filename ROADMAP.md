# Roadmap

What DBIx-Squirrel means to do, and why. [Changes](Changes) says what
each release did, and the [README](README.md) what it is now.

Last id: 2026-0068.

Items come in four groups:

- **Now:** being worked on, each with a paragraph and a link to its
  [change record](docs/changes/README.md); never more than three, so
  that it stays a queue;
- **Next:** decided, but not started: what, why, and when it's done;
- **Later:** meant to be done, but not yet planned, in a line or two;
- **Ideas:** might be done, or never; kept so they aren't lost, in a
  line or two, newest last.

Now, Next and Later put the most useful first.

Each item has an id, its year and a serial, such as 2026-0001. The year
is when the item was added, and the serial counts from 0001, starting
again each year. An id is given when the item is added, whichever group
it goes in, and is kept as the item moves, so that 2026-0001 means the
same item in a commit message years later. It names the item's change
record, its line in Changes ("(roadmap 2026-0001)") and any branch for
it. The line above gives the last id allocated.

Each item has a size too, a guess at how much work it is, as a T-shirt
size and its story points: XS 1, S 2, M 3 and L 5. Sizes compare items
with each other; they aren't a measure of time. An item bigger than L
is split into items that aren't, each saying what it was split from.
An item that can't be done before another says so ("Depends on:"), and
is never in a group ahead of it.

An item whose questions aren't all settled says so, and its record
lists them. Work on it starts only once each is settled, or moved to
another item or task.

When an item ships, it leaves here for Changes. An item that's
dropped is deleted, and the commit that drops it names its id.

## Now

Nothing yet.

## Next

### 2026-0068. Ekorn::Pipeline v0.5.1, which brings Text::CSV

**Size:** XS (1). **Depends on:** Ekorn-Pipeline v0.5.1 on CPAN.
**Decisions:** D1 settled: raise the floor to v0.5.1.
[Record](docs/changes/2026-0068-ekorn-v0.5.1.md).

**What:** require Ekorn::Pipeline `>= v0.5.1, < v0.6.0`, drop our
`recommends 'Text::CSV'` and its comment, and say in the docs that
Text::CSV comes with Ekorn where they say we recommend it: HOWTO's
"Write the results to a file", Tooling's `:csv` and REFERENCE's
Tooling section.

**Why:** Ekorn v0.5.1 requires Text::CSV (Ekorn-Pipeline's 2026-0068),
so what's built on it needn't name it, and every install of
DBIx::Squirrel would have working `from_csv` and `to_csv`.

**Done when:** the `cpanfile` and docs say so, `Changes` has the line
under Unreleased, the manuals are regenerated, and the tests,
`xt/examples.t`, `xt/manuals.t` and the coverage floors pass against
v0.5.1, in the minimal CI job too.

## Later

Nothing yet.

## Ideas

An idea is a numbered heading, the date it was added, its size, and a
line or two on what and why. Each is kept, promoted to Later or Next
with its id, or dropped, as Iain decides.

### 2026-0067. Lookups and split reads in Ekorn's workers

Added 2026-11-28. **Size:** L (5). **Depends on:** Ekorn-Pipeline's
2026-0065, worker stages on MCE, in Ekorn-Pipeline-Workers.

Two uses of Ekorn's worker stages that need the DBI. A lookup: each
worker connects once in its `init`, from a DSN and options, and
`once_per` makes one query per distinct key, so 100,000 rows needing
another table's columns don't make 100,000 queries. A split read: a
large query divided by key range, each worker running its own
statement. Workers never use the parent's handle, so whether we set
`AutoInactiveDestroy` is part of the design. A transaction can't span
workers, and SQLite locks against concurrent writers. Raised in
Ekorn-Pipeline's message of 2026-11-28 (Ekorn-Pipeline
695d3640900ed050d4011cdeb4d16735d994b309); likely split in two when
planned.
