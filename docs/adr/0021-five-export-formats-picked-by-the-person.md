---
status: accepted
date: 2026-11-10
---
# Export in five formats, picked by the person

## Context and Problem Statement
Export first wrote MP3 and FLAC every time, without asking (commit ded1abf; the reason for the change in commit 0555681). People listen on different things: Apple Music and iPhones want ALAC or AAC, some programs only open WAV, and an archive wants lossless. The question was which formats `got export` offers, who chooses, and which encoders write them.

## Considered Options
* MP3 and FLAC every time, unasked
* MP3, AAC, FLAC, ALAC and WAV, with the format as the person's choice
* AIFF, written with ID3v2 tags (`.ai/history.md:18`)
* Opus at 160 kbit/s (`.ai/history.md:19`)

## Decision Outcome
Chosen option: "MP3, AAC, FLAC, ALAC and WAV, with the format as the person's choice", because each fits a real listening setup, and the person knows their setup better than the agent (commit 0555681). `--format` is required and takes one format per run (`docs/agent-tools.md:127`). The session skill explains the choices in plain words before asking (`.claude/skills/remaster-session/SKILL.md:114-122`).

Formats and encoders (`src/gain_of_thrones/export.py:15-21`): MP3 at 320 kbit/s with `libmp3lame`; AAC at 256 kbit/s with ffmpeg's built-in `aac`, because Apple's `aac_at` added 820 samples to a 3 s file while the built-in one decoded to the exact length (`.ai/history.md:17`; `CLAUDE.md:23`); FLAC, ALAC and WAV at 24-bit, which keep every rendered sample (`.ai/history.md:21`). The lossy formats share one gain measured after encoding (ADR-0012).

### Consequences
* Good, because the person gets the files their player needs, and nobody gets a format they didn't ask for.
* Good, because the lossless formats are exactly the render: WAV and ALAC samples were identical to the render on a real track (`.ai/history.md:21`).
* Good, because each exported file reports what came along: a `carried:` line says whether the cover was kept and which source tags have no slot in the format (commit 0555681).
* Bad, because some formats lose tags or art. WAV can't hold the cover (`src/gain_of_thrones/export.py:22`), and WAV and ALAC have no slot for some of the source's tags, such as ISRC or the track total (`.ai/history.md:15-16`).
* Bad, because one run writes one format, so several formats take several runs.

## More Information
Evidence: commits ded1abf (MP3 and FLAC export) and 0555681 (five formats; its message gives the reason); `.ai/history.md:15-19` (format probe on synthetic audio with real tag names and a cover), `:20-23` (real-track checks); `src/gain_of_thrones/export.py:1-2`, `:15-22`; `docs/agent-tools.md:127`, `:138`. AIFF kept the cover and all 14 tags in the probe, and it was not adopted; the reason was not recorded. Opus carried every tag, but the cover only through a hand-built picture block, and it resampled to 48 kHz. It was not adopted and stays out of scope (`.ai/handoff.md:29`). Related: ADR-0012 (one lossy gain, measured after encoding).
