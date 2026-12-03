---
status: accepted
date: 2026-11-12
---
# A track's own blind A/B pick overrides the album shift for that track

## Context and Problem Statement
ADR-0011 carries one loudness shift across the whole album, so the CD's song-to-song levels survive. The session skill then offers a blind A/B on one or two other tracks against their originals (`.claude/skills/remaster-session/SKILL.md:112`). Twice, on two albums, that A/B picked a level other than the shift had given the track. The question was what the album gets for that track: the album-consistent render, the track's own pick, or a new shift for every track.

## Considered Options
* Keep the album-consistent render for every track
* Re-render the whole album at the shift the second track picked
* Keep the album shift, and swap in that track's own blind winner

## Decision Outcome
Chosen option: "Keep the album shift, and swap in that track's own blind winner", because each time the person picked it with both alternatives in front of them, and the blind evidence on the other tracks still favored the album shift.

* First album (2026-11-12): the album ran at +1.0 LU. On the track already approved at -10.0 LUFS, a blind A/B against the album's -11.0 picked -10.0, so that render went into the album.
* Second album (2026-11-17): the album ran at +2.08 LU (first track's winner at -12.0). On the loudest track, a blind A/B against the album's -10.8 picked -11.3 (+1.58). A third track, A/B'd as a tiebreak, picked the album's +2.08 over +1.58. So two tracks backed +2.08 and one backed +1.58. The person chose to keep +2.08 and swap in -11.3, rather than move the whole album to +1.58.

The swap keeps one render per track in `renders/album/`: the overridden album render moves out (renamed with an `_album` suffix), and the winner is copied in byte for byte. `got export` of the folder then sees one render per track (two renders of one track is an error) and shares one lossy gain across the album (`docs/agent-tools.md:125`; ADR-0012).

### Consequences
* Good, because every track in the album is either at the album shift or at a level the person picked blind for that track.
* Good, because the album keeps the CD's song-to-song levels everywhere else, as ADR-0011 intends.
* Good, because export stays a single run with one shared lossy gain (ADR-0012).
* Bad, because the overridden track moves off the CD's song-to-song level: 0.5 LU quieter than the shift on the second album, 1.0 LU louder on the first.
* Bad, because `got album` doesn't know about the override. A re-run renders the shifted level again, so after any re-render the swap has to be redone by hand (`src/gain_of_thrones/album.py:38-39` skips only a render with the shifted target's name). On the second album it was redone after the album was re-rendered with a new preset.

## More Information
Evidence: the session logs (`notes.md` in each gitignored work folder). First album, "Session 4 (2026-11-12)": "v9 -10.0 won over the album-consistent -11.0" and the swap as a byte-identical copy. Second album: "-11.3 won (0.5 LU below the album render, +1.58 LU over the CD)", the tiebreak "album -11.5 won (+2.08)", the person's choice "Album, swap in 09 -11.3", and the swap redone after the re-render with the ADR-0017 preset. The options above are the ones put to the person in the second album's session. The first album's log records only the A/B and the swap (other options there: not recorded). The track on the second album was also the one whose limiter worked hardest at the album shift (active 55% of the time against 13-33% on the others, before the drum cap of ADR-0017). That is a plausible reason the track wanted less loudness (inferred, not tested). Related: ADR-0008 (blind level-matched A/B), ADR-0011 (one shift per album, refined here, not superseded), ADR-0012 (one lossy gain per export run).
