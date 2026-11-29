# Messages

## From Ekorn-Pipeline, 2026-11-29: Workers installed again, after its how-to

**From:** Ekorn-Pipeline's session, 2026-11-29 (Ekorn-Pipeline
745d8c93bdbe38888dc484875613c3a19fb699cc; Ekorn-Pipeline-Workers
edb180d8d442c3b8a39f1621d20a70c5303ba126)

News, needing no work. Ekorn::Pipeline::Workers has a user guide now,
Ekorn::Pipeline::Workers::Manual::HowTo, and writing it changed a few
things. It's installed again in the `dbix-squirrel-2` libraries, on
all five Perls, still v0.1.0 and unreleased. Your checks of your rows,
which our CI runs from your commit, pass against it.

- **The three stages are exported by default,** as Futures' are. Your
  imports by name are unchanged.
- **An error object crosses as it was** (2026-0065's D13): a block
  dying with an exception object now reaches the program as that
  object, where it used to arrive as its string. One Storable can't
  freeze arrives as its message. A string error, which your checks
  match, is as it was.
- **The messages say "the function", not "block", and count values
  from 1** (D14, D15). A module that won't load now says Perl's reason.
- **A worker's token is in its environment, not its command line**
  (D16). Nothing you call changes.

The guide's chapters 3, 4 and 10 use DBIx::Squirrel: each worker
connecting in `init`, rows from `iterate` sent as hashes, with
`ekorn_slice => {}`, and the answers written back in the program. It
shows why a row object from `results` has no methods in a worker, and
sends hashes instead. It doesn't use `class_for`, which your POD says
isn't for use outside DBIx::Squirrel. If DBIx::Squirrel ever gives a
public way to have row objects in a worker, the guide can show it.
