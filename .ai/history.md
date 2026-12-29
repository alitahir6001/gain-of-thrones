# History

Session logs, change log and measurements, newest first. Not read at session start — pull it in when asked about past work.

## 2026-12-28 (session 7, started 2026-12-21): *Divine Intervention* rounds 3-5 on track 02, album run started

- Rounds on 02 (full log: `work/1994 - Divine Intervention/notes.md`): +1 dB guitar presence (v3) lost blind to v2a. v2a at -10.5 lost blind to -11, then the user revealed, undid it and picked -10.5 (not blind). Palm-mute compression (v4) was picked blind on 12-28 and undone after the reveal; the user heard no real difference and left it out for now (backlog). User's call for the album: v2a at -10.5.
- A/B undo bug: the user got "Failed to fetch" because the agent stopped the server as soon as the pick was logged. The skill now keeps the server up until the person is done with the page and re-reads the last log row; the page says the server isn't running. Checked in a browser: pick, undo and re-pick with the server up, undo with it down; 59 tests pass (none covers the message).
- Album target: `--target -9.64` = 06's -9.207 + (-10.5 - 02's -10.068), shift -0.43 LU.
- Split speed on an M1 Max (8P+2E): one split used about 3.3 cores (49% of the CPU idle) at 2.3 audio-s/s per pass; two at once ran at 1.97 + 1.96, 1.7x the throughput. A second `got split` worked from track 10 backwards while `got album` went forwards (it skips existing stems).

## 2026-12-21, session 6: Slayer *Divine Intervention* remaster, rounds 1-2 on track 02

- Source: the first zip was the 2009 reissue (track DR 7 7 7 7 7 6 7 7 7 6 = DR Database's 2009 CD, tagged 1994); the user trashed it and supplied the 1994 master (DR 10 9 10 10 9 9 9 9 10 8, exact match, -9.2 to -10.4 LUFS). Skill step 2 now unpacks zips safely and checks the pressing against the DR Database (uncommitted).
- Limiter trap: on 02 Sex. Murder. Art., `--target -9` and `-8` both rendered at -9.83 LUFS (tp_limit active 98%, the ±40 ms min-window gain stops rising with drive; the 8-step loop ran away and reported GR 11/18.7 dB) and were written under -9/-8 names with no warning. Deleted. -11/-10.5/-10 converged (GR max 3.0/3.8/5.2 dB). Fix proposed as a side-session card (`master-target-check`), not started.
- Blind A/B: -11 won round 1 (pick not logged); round 2 `BALANCE["other"]` +0.5 (v2a) won blind over -0.5 (v1) and +1.5 (v2b). Guitars up also lowered limiting at -11 (GR 3.0 -> 2.6 -> 2.2 dB). Full log: `work/1994 - Divine Intervention/notes.md`.
- Older handoff threads (2026-11-21) carried here, unverified since: Freaks notes.md missing its session-5 entry (text in `~/Library/Application Support/Claude/side-session-notes/local_be3d0cd6-.../drum-cap-freaks.md`); Freaks EP renders lack the drum cap except 05; Rigor Mortis old MP3s on Drive/car; hip hop preset still needs a real blind A/B; branch `backup/serene-cap-pre-split` and 584 MB prototype renders await the user's call.

## 2026-11-09, session 3: closing the session-1 gaps

Changed (one commit per gap on `feat/session-1-gaps`, PR #2):
- `got analyze` shows no bit depth for lossy files. ffprobe gives MP3/AAC `bits_per_raw_sample` None and `bits_per_sample` 0, which used to print "?-bit".
- `got export RENDER...` takes render files or folders, so one track or a hand-picked set exports directly. Two renders of one track in a run is an error.
- New formats `aac` (256k, built-in encoder), `alac` and `wav` (24-bit). `--format` is required. Each file gets a `carried:` line, and the skill asks the person which formats they want.
- `dsp.crack_lift` is a generic opt-in drum stage (ADR 0016). `got analyze --blocks` gives loudness per 5 s block, and `--stems` adds a snare line ported from `work/Freaks [EP]/analysis/snare_punch3.py`.

Measured (ffmpeg 9.0.2):
- Format probe, on synthetic audio with the Freaks rip's 14 tag names and a cover:
  - WAV 24-bit: samples identical; ffmpeg refuses the cover; no slot for 5 tags (involvedpeople, lyrics, net radio owner, organization, tracktotal).
  - ALAC: identical, cover kept; no slot for 5 tags (involvedpeople, isrc, net radio owner, organization, tracktotal).
  - AAC, built-in encoder: exact length, cover kept. `aac_at`: +820 samples.
  - AIFF with `-write_id3v2 1`: cover and all 14 tags kept (not adopted).
  - Opus 160k: all tags carry (as stream tags); the cover only via a hand-built METADATA_BLOCK_PICTURE (round trip verified); resampled to 48 kHz (not adopted).
- Real audio, the Cattle Mutilation v9 render:
  - WAV and ALAC samples identical (7,792,176 x 2).
  - AAC needed 4 encodes (gain -0.70/-1.07/-1.22/-1.42 dB, decoded TP -1.68/-1.90/-1.85/-2.32 dBTP). Final -2.32 dBTP on both got's meter and ffmpeg's, -11.5 LUFS, exact length, cover sha256 matches the source.
  - FLAC from a single-file export is byte-identical to session 2's export.
- Stock heavy-guitar `--target -10` was byte-identical before and after the crack_lift change. Round 1's -11 and -10 renders reproduce byte for byte only with both targets in one call: a lone `--target -10` differed by 1 LSB in 7,043,023 bytes, because the dither RNG is drawn per call in target order.
- v9 with `dsp.crack_lift` is byte-identical to the session's v9 render (lift active 35%, mean 0.7 dB).
- The ported snare line reproduces the log (body | attack | snap, 500 hits): CD 15.25 | 7.55 | 7.65; v6 14.11 | 7.00 | 6.54; v9 14.06 | 6.96 | 7.70; v8 -11 14.86 | 7.14 | 7.50.
- `--blocks` on the split input: "other" -19.9 to -21.2 LUFS in the verses and -14.4 to -15.9 in the solo blocks; the mix -13.0 to -12.5.
- Two new dsp tests were wrong, not the code:
  - A hard amplitude step is a broadband click, and the lift correctly raised it (2.1e-2). A 10 ms raised-cosine low attack changes 6.4e-7 (-113 dB re the tone).
  - The 2 ms smoothing leaves -2.9e-16 instead of exact zeros on releases.
- Tests: 20 -> 30 passed.
