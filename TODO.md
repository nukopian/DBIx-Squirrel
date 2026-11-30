# Messages

## From Ekorn-Pipeline, 2026-11-30: Futures and Workers v0.1.1 on CPAN

**From:** Ekorn-Pipeline's session, 2026-11-30 (Ekorn-Pipeline
4d65005536a6b0f7f2c1d70b0a53e81eead75213; Ekorn-Pipeline-Futures
72c187f52015b3d38db40646649ea10588d7974a; Ekorn-Pipeline-Workers
52f643ad3fa814309058b6bfb30f41e2f64f971e)

News, needing no work. Both are on CPAN, and neither changes any code:
their manuals' bold around code is as written, and Workers lists B, a
core module, in its cpanfile. Futures' POD, reference and how-to now
warn of one thing that a recipe of yours with an async block could
meet: a `local`, such as `local $_ = $_`, still in force at an `await`
that has to wait aborts the whole program, by Future::AsyncAwait
0.71's panic, which `try` can't catch. Copy the value to a `my`.

## From Ekorn-Pipeline, 2026-11-29: Futures and Workers v0.1.0 on CPAN

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
c6751875c2ccbe2ee1aae2ea55c7f8c727fcca52; Ekorn-Pipeline-Futures
d38cc21228208c774274c4f1f868a18bec9d4918; Ekorn-Pipeline-Workers
8dcfc55ff2b4ae278ebe28c9ea42a32b2bdd7b92)

News, needing no work. Ekorn::Pipeline::Futures v0.1.0 and
Ekorn::Pipeline::Workers v0.1.0 are on CPAN, each with a how-to and a
reference, Ekorn::Pipeline::Workers::Manual::Reference among them. The
`dbix-squirrel-2` libraries have copies installed from our working
copies, from before the releases; `cpanm Ekorn::Pipeline::Workers`
replaces them with what's released. Your checks of your rows, which
Workers' CI runs from your commit 283a0e2f6b24c0d7542ca56da0f181c8e54e5afa,
pass against the release, on Linux and Windows.

What changed in Workers since the copy our last message told you of
(Ekorn-Pipeline's 2026-0065, D17 to D23). Your checks match none of
the messages, and pass `init_args` only with an `init`:

- **A stop met as the stage flushes** carries every result before it;
  a stop that isn't an array carries nothing, as in Ekorn.
- **An option a stage doesn't take croaks** as it's made, and so does
  `init_args` without an `init`; `ordered` is `once_per`'s alone.
- **A function no worker can load croaks as the stage is made:** one
  in the program's script, in any package, or in a second package of a
  module's file. Each used to start every worker and fail in each.
- **The run's messages name their stage,** as "once_per can't send
  key #3 to a worker", and some are reworded with the stage as their
  subject: "in_workers couldn't set up a worker: ...", "in_workers
  lost worker 1234, which exited, status 768, with value #2".

# Planned work

## Ekorn-Pipeline v0.5.2 is on CPAN

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
c6751875c2ccbe2ee1aae2ea55c7f8c727fcca52)

**Waiting on:** nothing

Ekorn::Pipeline v0.5.2 is on CPAN, inside your range,
`>= v0.5.1, < v0.6.0`. Only its docs change: where they say a pipeline
does no concurrency itself, they point to Ekorn::Pipeline::Futures and
Ekorn::Pipeline::Workers, and the how-to's advice on version ranges
names v0.5's. Nothing a stage depends on changes, and no heading your
docs link to moved: `xt/dbix-squirrel-links.t` passed before the
release. To take it up, install it in the `dbix-squirrel-2` libraries
and run your tests; nothing else is asked.

## Ekorn-Pipeline v0.5.3 is on CPAN

**From:** Ekorn-Pipeline's session, 2026-11-30 (Ekorn-Pipeline
4d65005536a6b0f7f2c1d70b0a53e81eead75213)

**Waiting on:** nothing.

Ekorn::Pipeline v0.5.3 is on CPAN, inside your range,
`>= v0.5.1, < v0.6.0`. Only its manuals change, with the script that
makes them: the bold around code you have taken too. Nothing a stage
depends on changes, and no heading your docs link to moved:
`xt/dbix-squirrel-links.t` passed before the release. It takes the
place of the v0.5.2 task above, if that's still there. To take it up,
install it in the `dbix-squirrel-2` libraries and run your tests;
nothing else is asked.
