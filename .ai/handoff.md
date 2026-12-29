# Handoff — live state snapshot

## Last updated
2026-12-28, session 7 of `.ai/`: *Divine Intervention* (1994 master), album rendered, spot-check A/Bs in progress.

## Current state
All 10 tracks are rendered in `work/1994 - Divine Intervention/renders/album/` with `presets/v2a.py` (heavy-guitar with `BALANCE["other"]` 0.5) at `--target -9.64` (02 at -10.5 LUFS) and pass skill rule 1. On 06 the user heard the drums better in the original than in the remaster. Every number and pick is in `work/1994 - Divine Intervention/notes.md`.

## Active task
Remaster *Divine Intervention*, following `.claude/skills/remaster-session/SKILL.md`. Owner: agent runs tools, user listens and decides.
- Source: `~/Music/Slayer - Divine Intervention (1994) [FLAC] [16B-44.1kHz]/` (10 FLAC + cover.jpg), the confirmed 1994 master. `got album`, `split` and `abtest` need `--work "work/1994 - Divine Intervention"`.
1. [x] Album run (87 min with a second split alongside). To re-render, the same command is resumable:
   `uv run got album "<source>" --target -9.64 --preset "work/1994 - Divine Intervention/presets/v2a.py" --work "work/1994 - Divine Intervention"`
2. [x] All 10 checked: within 0.03 LU of target, -1.30 dBTP, null 0, flat-tops 0, same length as the CD. Limiter GR max 2.1-3.7 dB, highest on 10 Mind Control
3. [~] Spot-check A/Bs: 06 heard (drums better in the original, no pick logged). 10 Mind Control open: original vs v2a at -9.9 (album) and -10.4; read the last row in `abtest-picks.tsv`. A track's own pick overrides the album shift (ADR 0020)
4. [x] Loudness charts for all 10 in the work folder's `plots/album/`
5. [ ] Export in the formats the user picks (agent + user)

## Open threads
- Loudness graph in the A/B page (ADR 0024): used by the user on 06, works. Not fixed: the reveal table makes the page 410 px wide on a 375 px phone; the README's `docs/images/ab-page.png` predates the graph.
- Limiter trap: targets `tp_limit` can't reach land short under the requested name (-9/-8 both -> -9.83 on 02). Read the printed LUFS. The fix is in the backlog (`master-target-check`), not started.
- Skill step 5's "render about 1 LU above the original" doesn't fit loud masters: 02 (-10.0) already passed 3 dB of limiting at -10.5 with v2a.
- Proposed, not applied: `CLAUDE.md`, htdemucs_ft lesson, append: "One split uses about 3.3 of an M1 Max's 10 cores; two at once gave 1.7x the throughput."
- Threads from 2026-11-21 (Freaks notes and cap re-render, Rigor Mortis MP3s, hip hop blind A/B, leftover branch/renders) are in `history.md`, session 6 entry; unverified since. PR 9 (ADRs 0021-0023) is open, so the next ADR is 0024.

## Next recommended step
Read the 10 Mind Control pick; if the drums still lose to the original, that is the next one-change round (skill's snare and dips rows).

## Out of scope
Changing the limiter design, other separators (UVR5/RoFormer, MVSEP), gating "other", narrow notches, rebuilding the bass, palm-mute compression (parked in the backlog).
