---
status: accepted
date: 2026-12-07
---
# Run blocking and hours-long jobs in the Terminal panel, not as agent background jobs

## Context and Problem Statement
`got abtest` serves the A/B page until it is stopped (`docs/agent-tools.md:89`), and `got album` takes hours on an album (`docs/agent-tools.md:111`). The session skill says to run both "in the background" (`.claude/skills/remaster-session/SKILL.md:19`, `:79`, `:106`). Started from the agent's shell tool as a background job, `got abtest` was killed at the end of the agent's turn twice, with exit 144, while the person was still listening (`.ai/handoff.md:22` at commit 4024e92). The handoff proposed the Claude desktop app's Terminal panel instead, "if the user agrees". The question was where these jobs should run.

## Considered Options
* Background jobs of the agent's shell tool, as the skill's wording implies
* A tab in the Terminal panel of the Claude desktop app (`run_in_terminal`)

## Decision Outcome
Chosen option: "A tab in the Terminal panel of the Claude desktop app (`run_in_terminal`)", because the job is the person's as much as the agent's. They listen on the A/B page and can stop the job there, and it must outlive the agent's turn. In the session that followed the handoff note, every A/B round (nine servers) and the first full album run ran in the panel, and none was killed (inferred from the session log, where each round's result came back after a turn end).

Scope: `got abtest`, and `got album` when it splits (hours). The album run went under `caffeinate -i`, so the Mac doesn't idle-sleep, with `tee` to a log file that a short background watcher in the agent's shell polled to learn the run had finished. Jobs of minutes that end on their own stay in the agent's shell: in that same session, a 1100 s split and a 9-minute album re-render, run as background jobs, finished after turn ends. The cause of the exit-144 kills is not known (inferred: it hit only the server, which never ends by itself).

### Consequences
* Good, because the person can see the job, watch its output and stop it with Ctrl-C in a tab they control.
* Good, because the A/B server stays up between turns, while the person listens and answers.
* Bad, because the Terminal panel exists only in the Claude desktop app. Without it (for example the CLI), the skill's "in the background" wording stands, and the kill risk returns.
* Bad, because the agent has to read the tab (`read_terminal`) for the port and stop the tab (`stop_terminal_tab`) when the round is done. A tab can also be gone after days away, and then a new one is needed.
* Bad, because `caffeinate -i` stops only idle sleep: closing the lid still pauses an album run. The run is resumable (`docs/agent-tools.md:111`).

## More Information
Evidence: `.ai/handoff.md:22` at 4024e92 (the kills and the proposal), dropped without a decision in 6234cf7. The session log is `notes.md` in the gitignored work folder of the album remastered 2026-11-16 to 2026-11-21 ("Run in the Terminal panel under `caffeinate -i`, log `album-run.log`"). Not yet changed by this ADR: the skill's rule 8 and steps 5 and 7, and `docs/agent-tools.md:57`, `:89` and `:111` still say "in the background". Related: ADR-0008 (the blind A/B the server exists for), ADR-0009 (the person decides by ear).
