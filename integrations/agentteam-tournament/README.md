# AgentTeam-Tournament Integration

This directory wires the Ten Avatars to the
[AgentTeam-Tournament](https://github.com/PolymathWizard/AgentTeam-Tournament)
package. The tournament mechanizes the ORIGINATE station; the avatars wrap it
as the governance layer before and after the bracket. The full doctrine lives
in [docs/tournament/integration.md](../../docs/tournament/integration.md).

## Contents

| File | Purpose |
|---|---|
| `avatar-map.yaml` | Machine-readable mapping: tournament phases and agents to avatar functions, with the jurisdiction rules stated as data |
| `postures-avatar-trio.md` | The Avatar Trio (Builder / Far-Seer / Breaker) in drop-in form for the tournament's posture library |

## Wiring a Governed Run

1. Install AgentTeam-Tournament per its
   [installation guide](https://github.com/PolymathWizard/AgentTeam-Tournament/blob/main/docs/installation.md)
   (Claude Code users copy its `.claude/` into the project and invoke `/tournament-run`).
2. Before Phase 0, run the pre-flight avatars: the Laboratory's Meter Check on
   the brief, and a Board gate on the calendar. Invocation blocks are indexed in
   [docs/invocations.md](../../docs/invocations.md).
3. To use the Avatar Trio, reference `postures-avatar-trio.md` in the brief's
   posture assignments at Brief Lock.
4. Run the tournament through Phase 5 as documented in its own repository.
   Nothing in this directory modifies tournament behavior; the harness is the
   harness.
5. After Phase 5, route the champion through the avatar gates in order:
   OBSERVE, DETECT, ADVERSARY (bound commission), VERIFY, then the stamp.
   The decision log and the avatar dockets meet on the sovereign's desk.
6. Harvest the run: decision log, transplant list, fired vetoes, and posture
   performance enter the Squad's table so the next run starts smarter.

## Law of the Junction

Three rules keep the two systems honest at the seam:

1. **The scorecard is not the stamp.** No tournament artifact carries approval
   authority. The champion is a CANDIDATE until the sovereign stamps it.
2. **The blind judge is not the head.** Quality is graded inside the bracket;
   truth is assayed after it. Factual challenges surfaced in judging route to
   VERIFY uncommented.
3. **Broken isolation is declared.** Tournament law and stack law agree word
   for word: the record shows what happened.
