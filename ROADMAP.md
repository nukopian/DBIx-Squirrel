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

Nothing yet.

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

Part of it too: a public way to have our row objects in a worker. A
row from `results` arrives in a worker with its class's name but none
of its methods, as a worker is a fresh perl, so Workers' guide sends
hashes from `iterate` instead, and doesn't use `class_for`, which our
POD keeps for DBIx::Squirrel's own use. Our checks on
`experiment/2026-0067-worker-checks` (283a0e2) found that a class made
in `init`, or a `STORABLE_thaw` hook on our row classes, gives a
worker working rows, and that a row sent back is a row again; the
branch's `hook-cost.pl` measures what the hook adds. If we give one,
the guide can show it (Ekorn-Pipeline's message of 2026-11-29,
Ekorn-Pipeline 745d8c93bdbe38888dc484875613c3a19fb699cc).
