---
status: accepted
date: 2026-11-12
---
# Bisect the lossy export gain back up toward the -2 dBTP ceiling

## Context and Problem Statement
Lossy exports get one gain per run, lowered until every decoded file measures at or under -2 dBTP (ADR-0012; `src/gain_of_thrones/export.py:13`). The loop stopped at the first passing gain, which can land well under the ceiling: on one real track AAC needed 4 encodes and ended at -2.32 dBTP (`.ai/history.md:22`). A decoded true peak doesn't fall in step with the gain; in that run a lower gain gave a higher peak (-1.07 dB gave -1.90 dBTP, -1.22 dB gave -1.85), so the next gain can't be predicted from the last one. The question was whether to keep the first passing gain or spend more encodes to get closer to the ceiling.

## Considered Options
* Stop at the first passing gain
* Bisect back up between the highest passing gain and the lowest failing one above it

## Decision Outcome
Chosen option: "Bisect back up between the highest passing gain and the lowest failing one above it", because it gets the files closer to the ceiling without predicting peaks: on the v9 render AAC landed at -1.25 dB (-2.06 dBTP) instead of -1.42 dB (-2.32), 0.17 dB louder, and MP3 gained 0.08 dB (commit f32530a). The search stops within 0.05 dB, or at 9 encodes in all (`src/gain_of_thrones/export.py:23`, `:26-38`, `:128`; `docs/agent-tools.md:125`).

### Consequences
* Good, because lossy files lose less loudness to the ceiling, and every file still measures at or under -2 dBTP after decoding.
* Good, because the rule is a pure function with tests built from the real AAC tries (`tests/test_export.py:83-97`, commit 64bdae9).
* Bad, because export takes more encodes: up to 9 in all, 38 s for one AAC track (commit f32530a).

## More Information
Evidence: commits f32530a (the change and its measured payoff) and 64bdae9 (tests); `src/gain_of_thrones/export.py:1-5` (docstring), `:26-38` (`next_gain`); `.ai/history.md:22` (the 4 AAC tries); `docs/agent-tools.md:125`. Refines ADR-0012 (one lossy gain per run, measured after encoding), which still holds.
