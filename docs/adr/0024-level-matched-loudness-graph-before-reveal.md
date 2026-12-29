---
status: accepted
date: 2026-12-28
---
# Show a loudness graph in the A/B page, level-matched until Reveal

## Context and Problem Statement
The person asked for a loudness graph like `docs/images/loudness.svg` in the A/B page while they make picks. The page hides which file is which until Reveal (ADR-0018), and every version plays at the same loudness (ADR-0008). A graph of the real levels would undo both: a render at -10.5 LUFS sits visibly above one at -11. The question was what the graph may show before Reveal.

## Considered Options
* No graph until Reveal
* The real levels of every version throughout
* Level-matched curves before Reveal, real levels and file names after

## Decision Outcome
Chosen option: "Level-matched curves before Reveal, real levels and file names after", because it gives the person the graph while they listen without showing what the blind test hides.

The graph draws two curves, the reference and the version being heard. Measured on six renders of one track (*Divine Intervention* 02, 2026-12-28), level-matched against the v2a render at -11 LUFS, the largest short-term difference was 0.05 to 0.30 LU for the other five renders, and 1.10 LU for the CD original, which is labelled in the page anyway.

### Consequences
* Good, because the person can find loud and quiet passages, see the position in the song and compare a version with the original while picking.
* Good, because the curves reuse `measure.ebur128` and `plot.curve`, so the page and `got plot` show the same measurement.
* Bad, because before Reveal the graph hardly separates two renders of the same preset family, so it can't help choose between them.
* Bad, because the shape is still a visual cue: a render limited much harder than the others would look flatter. That case was not measured.
* Bad, because each file is measured once more when a round starts (seven files took 1.9 s, three at a time).

## More Information
Evidence: `Library.measure` and `Library.state` in `src/gain_of_thrones/abtest/__init__.py`; `drawChart` in `src/gain_of_thrones/abtest/ab_blind_template.html`; `test_curves_are_level_matched` in `tests/test_abtest.py`. The slot's loudness and playback gain were already in the page's source before Reveal, though never displayed; this change doesn't alter that. Related: ADR-0008 (blind level-matched A/B), ADR-0018 (the server holds file names until Reveal), ADR-0019 (picks after Reveal).
