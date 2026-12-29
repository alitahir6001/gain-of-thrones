# Handoff — live state snapshot

## Last updated
2026-12-28, session 7 of `.ai/`: *Divine Intervention* (1994 master), album re-rendered with less limiting; export level decided, export not built.

## Current state
All 10 tracks are in `work/1994 - Divine Intervention/renders/album/` with `presets/v2a.py` at `--target -10.14` (0.93 LU under the CD) and pass skill rule 1; the louder first run (`-9.64`) is kept in `renders/album_-9.64/`. The user likes the drums, cymbals and snare, and wants the MP3s at CD loudness. Every number and pick is in the work folder's `notes.md`.

## Active task
Remaster *Divine Intervention*, following `.claude/skills/remaster-session/SKILL.md`. Owner: agent runs tools, user listens and decides.
- Source: `~/Music/Slayer - Divine Intervention (1994) [FLAC] [16B-44.1kHz]/` (10 FLAC + cover.jpg), the confirmed 1994 master. `got album`, `split` and `abtest` need `--work "work/1994 - Divine Intervention"`.
1. [x] Album run, then re-rendered quieter. The same command is resumable:
   `uv run got album "<source>" --target -10.14 --preset "work/1994 - Divine Intervention/presets/v2a.py" --work "work/1994 - Divine Intervention"`
2. [x] All 10 checked: within 0.03 LU of target, -1.30 dBTP, null 0, flat-tops 0. Limiter GR max 1.6-3.0 dB
3. [x] Spot-check A/Bs: 10 Mind Control's quieter render won blind; the user is also testing `listening-test/cd-level/` (02, 03, 10) on a Zune and in the car
4. [x] Loudness charts for all 10 in the work folder's `plots/album/`
5. [~] MP3s at CD loudness made in the work folder's `export/mp3-cd-level/` (`export.encode` at +0.93 dB; worst TP +0.26 dBTP, 5 samples over full scale on the album). Waiting for the user's Zune/car verdict. `got export` can't do this level yet: it stops at -2 dBTP and never raises gain (agent + user)

## Open threads
- Loudness graph in the A/B page (ADR 0024): used by the user on 06, works. Not fixed: the reveal table makes the page 410 px wide on a 375 px phone; the README's `docs/images/ab-page.png` predates the graph.
- Limiter trap: targets `tp_limit` can't reach land short under the requested name (-9/-8 both -> -9.83 on 02). Read the printed LUFS. The fix is in the backlog (`master-target-check`), not started.
- Skill step 5's "render about 1 LU above the original" doesn't fit loud masters: 02 (-10.0) already passed 3 dB of limiting at -10.5 with v2a.
- Proposed, not applied: `CLAUDE.md`, htdemucs_ft lesson, append: "One split uses about 3.3 of an M1 Max's 10 cores; two at once gave 1.7x the throughput."
- Threads from 2026-11-21 (Freaks notes and cap re-render, Rigor Mortis MP3s, hip hop blind A/B, leftover branch/renders) are in `history.md`, session 6 entry; unverified since. ADRs run to 0024, so the next is 0025.

## Next recommended step
Get the user's Zune/car verdict on the MP3s; then, with their OK, give `got export` a level setting.

## Out of scope
Changing the limiter design, other separators (UVR5/RoFormer, MVSEP), gating "other", narrow notches, rebuilding the bass, palm-mute compression (parked in the backlog).
