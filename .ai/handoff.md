# Handoff — live state snapshot

## Last updated
2026-12-28, session 7 of `.ai/`: *Divine Intervention* (1994 master), album run in progress.

## Current state
On 02 Sex. Murder. Art. the user settled on `work/1994 - Divine Intervention/presets/v2a.py` (heavy-guitar with `BALANCE["other"]` 0.5) at -10.5 LUFS. The album run with that preset at `--target -9.64` started 2026-12-28; its renders are unchecked until step 2 below is marked done. Every number and pick is in `work/1994 - Divine Intervention/notes.md`.

## Active task
Remaster *Divine Intervention*, following `.claude/skills/remaster-session/SKILL.md`. Owner: agent runs tools, user listens and decides.
- Source: `~/Music/Slayer - Divine Intervention (1994) [FLAC] [16B-44.1kHz]/` (10 FLAC + cover.jpg), the confirmed 1994 master. `got album`, `split` and `abtest` need `--work "work/1994 - Divine Intervention"`.
1. [~] Album run (agent). Resumable, skips finished stems and renders:
   `uv run got album "<source>" --target -9.64 --preset "work/1994 - Divine Intervention/presets/v2a.py" --work "work/1994 - Divine Intervention"`
2. [ ] Check every track's printout against skill rule 1; targets are in the work folder's `targets.tsv`. Watch 06 (loudest, -9.6): read the printed LUFS and limiter GR (agent)
3. [ ] Blind A/B of 06 Circle Of Beliefs, album render vs original, asked for by the user (agent sets up, user listens). A track's own pick overrides the album shift (ADR 0020)
4. [ ] Loudness charts (`got plot`) of the album's tracks for the user (agent)
5. [ ] Export in the formats the user picks (agent + user)

## Open threads
- Loudness graph in the A/B page: the user wants one while picking, like `docs/images/loudness.svg`. Open design question: per-version curves can give away which slot is which before Reveal. Needs an approved plan (3+ files).
- Limiter trap: targets `tp_limit` can't reach land short under the requested name (-9/-8 both -> -9.83 on 02). Read the printed LUFS. The fix is in the backlog (`master-target-check`), not started.
- Skill step 5's "render about 1 LU above the original" doesn't fit loud masters: 02 (-10.0) already passed 3 dB of limiting at -10.5 with v2a.
- Proposed, not applied: `CLAUDE.md`, htdemucs_ft lesson, append: "One split uses about 3.3 of an M1 Max's 10 cores; two at once gave 1.7x the throughput."
- Threads from 2026-11-21 (Freaks notes and cap re-render, Rigor Mortis MP3s, hip hop blind A/B, leftover branch/renders) are in `history.md`, session 6 entry; unverified since. PR 9 (ADRs 0021-0023) is open, so the next ADR is 0024.

## Next recommended step
Check the album renders, then open the 06 A/B.

## Out of scope
Changing the limiter design, other separators (UVR5/RoFormer, MVSEP), gating "other", narrow notches, rebuilding the bass, palm-mute compression (parked in the backlog).
