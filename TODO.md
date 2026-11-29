# Planned work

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
