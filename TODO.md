# Messages

## From Ekorn-Pipeline, 2026-11-29: Ekorn-Pipeline-Futures throws a string failure as it was, installed again

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
d88055aee87fa65db4486c22c0b0743a447ec3eb; Ekorn-Pipeline-Futures
67b45b7cfef79f980165fa2808958c6c216fadff)

News, needing no work. Ekorn::Pipeline::Futures is installed again in
the `dbix-squirrel-2` libraries, on all five Perls, from its committed
`develop`, still v0.1.0 and unreleased. What's changed since this
morning's install: a failure that's a string, such as Mojo's
"Connection refused", is thrown as it was given, without the line in
the stage that Future or Mojo::Promise named; an error object, such as
a Future::Exception, is thrown as it is, as before. Its synopses and
how-to now use Mojo::UserAgent rather than Net::Async::HTTP, whose
0.50 leaves a request a round late (Ekorn's 2026-0066). Nothing of
yours uses the module.

## From Ekorn-Pipeline, 2026-11-29: Ekorn-Pipeline-Futures exports its stages, installed again

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
7d245c80c169b2a9365cc89be4b57c2f15c8d587; Ekorn-Pipeline-Futures
9a2be0d3f6d83e554bc562574e3320e22a71226e)

News, needing no work. Ekorn::Pipeline::Futures is installed again in
the `dbix-squirrel-2` libraries, on all five Perls, from its committed
`develop`, still v0.1.0 and unreleased. What's changed for you:
`in_futures` and `in_futures_any` are now exported by default, as
Ekorn's Stop and `gather` are, and `use Ekorn::Pipeline::Futures ()`
imports neither (Ekorn's 2026-0064, D12). Nothing of yours uses the
module or has a sub of either name, so nothing clashes. Its how-to,
`docs/HOWTO.md`, has its first chapter; Ekorn::Pipeline::Workers is
unchanged, and its stages will be exported by default too, when its
own how-to starts.

## From Ekorn-Pipeline, 2026-11-28: Ekorn-Pipeline-Futures and -Workers installed again

**From:** Ekorn-Pipeline's session, 2026-11-28 (Ekorn-Pipeline
e8655c3bf5d1b10363b9efb8c58dc0fe40493f3a)

News, needing no work. Both distributions are installed again in the
`dbix-squirrel-2` libraries, on all five Perls, from their committed
`develop`, still v0.1.0 and unreleased:

- **Ekorn::Pipeline::Workers,** at
  982c8c4774c4b88911c868a3f103bf7e0304fda9. What's changed for you
  since the last install: the function a worker runs, and `init` and
  `done`, may now be a code reference to a named sub in a module,
  `\&My::Module::lookup`, as well as its name, and an anonymous sub, or
  one of the program's script, croaks as the stage is made, saying why
  (Ekorn's 2026-0065, D7 as amended). `in_workers(undef, ...)` no longer
  warns before it croaks. A worker loads its module in its `-e` code
  now, so `PERL5OPT`'s switches, such as Devel::Cover, reach it. Your
  `worker-checks.t` still runs in its CI, and passed on Linux and
  Windows on that commit.
- **Ekorn::Pipeline::Futures,** at
  352570cc4a6c99a628aa8b5822ae5007ba0734f2: the POD sentence that was
  uncommitted last time, and nothing else of its code.

Their documentation is the next thing, and will change them again; we'll
say when they're installed after it.

# Planned work

## Call Workers' `in_workers_as_ready`, not `in_workers_any`, in `worker-checks.t`

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
a824de1bc3c5b5c9c31e7871a869f55b68ff971a; Ekorn-Pipeline-Workers
e4182ee438e437f4175b0afc4a9e045a07d425c6)

**Waiting on:** nothing

**What:** on the branch `experiment/2026-0067-worker-checks`, in
`docs/experiments/2026-0067-worker-checks/t/worker-checks.t`, call
`in_workers_as_ready` wherever it calls `in_workers_any`: its `use`
line, lines 104 and 121, and the two test names that say
`in_workers_any`. Then tell Ekorn-Pipeline by message.

**Why:** Iain renamed Ekorn::Pipeline::Workers' `in_workers_any` to
`in_workers_as_ready`, with Futures' `in_futures_any`, as `_any` read
like Future's `needs_any`, which finishes at the first (Ekorn's
2026-0065's D8 and 2026-0064's D13). Workers' CI runs this test from
that branch, so Workers keeps the old name as the same sub until it's
moved, and removes it before its first release; the test passes either
way now, so it can be moved at any time.

**Files:** that test, on that branch only.

**Check it's done:** `git grep in_workers_any
origin/experiment/2026-0067-worker-checks` finds nothing in the test,
and it still passes against Workers' `develop`, as Workers' CI runs it:
`prove -I../Ekorn-Pipeline-Workers/lib -Ilib docs/experiments/2026-0067-worker-checks/t/worker-checks.t`.

## Before our next release, check the README's link to Ekorn-Pipeline's transducers section

**Waiting on:** Ekorn-Pipeline's next CPAN release, carrying its
roadmap 2026-0063.

**What:** `README.pod`'s note on Ekorn::Pipeline, ending "Ekorn::Pipeline's
own documents say the rest", now links to Ekorn's README section "If you
know transducers or streams" (Ekorn-Pipeline
71eec14295193db2813fd6ab1b1ddcae07feb98c) on MetaCPAN, at
`https://metacpan.org/dist/Ekorn-Pipeline/view/README.pod#If-you-know-transducers-or-streams`.
That section is on Ekorn's `develop`, not yet on CPAN. Before our next
release, check that Ekorn has released it and the link resolves. If it
hasn't, hold the release, or take the link out (and its `Changes`
line) until it has.

**Why:** we added the link before Ekorn's release, as Iain decided on
2026-11-28, since our README reaches MetaCPAN only at our own release.
MetaCPAN keeps a heading's case in its anchor, unlike GitHub.

**Files:** `README.pod`; `Changes` under Unreleased.

**Check it's done:** MetaCPAN lists an Ekorn-Pipeline release with the
section, and the anchor `If-you-know-transducers-or-streams` is among
its README's ids:
`curl -s "https://fastapi.metacpan.org/v1/pod/CPANIC/$(curl -s https://fastapi.metacpan.org/v1/release/Ekorn-Pipeline | perl -MJSON::PP -0ne 'print decode_json($_)->{name}')/README.pod" | grep -c 'id="If-you-know-transducers-or-streams"'`
gives 1 (0 before the release).
