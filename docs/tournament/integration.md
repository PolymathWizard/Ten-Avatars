---
title: "Tournament Integration"
description: "How the Ten Avatars govern an AgentTeam-Tournament run"
date: 2026-08-11
author: "Barry Hurd Intelligence Lab"
tags: [tournament, integration, avatars, agentteam]
related: ["avatar-postures.md", "../avatars/originate.md"]
---

# Tournament Integration

The [AgentTeam-Tournament](https://github.com/PolymathWizard/AgentTeam-Tournament) package is BHIL's multi-agent competitive harness: three isolated contestants attack the same brief from mutually incompatible postures, a blind judge scores them against a weighted rubric, and the winner is upgraded with the best organs of the losers under a coherence veto. This page defines how that harness and the Ten Avatars operate as one system.

The short version: **the tournament is the ORIGINATE station, mechanized.** It is an industrial furnace bolted into the forge. Everything upstream and downstream of it is avatar territory, and everything it produces remains CANDIDATE under stack law until it clears the avatar gates and receives the stamp.

## When to Run a Tournament Instead of a Straight Commission

A standard FORGE commission returns three divergent castings from one session. A tournament returns three isolated builds, a blind scorecard, a transplant synthesis, and a decision log, at several times the token cost. The tournament's own [Cost & Fit](https://github.com/PolymathWizard/AgentTeam-Tournament/blob/main/docs/operations/cost-and-fit.md) doctrine governs, and the avatars sharpen it:

| Signal | Route |
|---|---|
| Routine work, reversible, internal | Single-shot generation. No avatar ceremony, no tournament. |
| Output is reused, client-facing, or expensive to reverse | FORGE commission: three castings, stress ratings, avatar gates |
| All of the above, plus you do not yet know what good looks like, or the stakes justify a decision log | Tournament run, wrapped by the avatars as below |

The Laboratory's Meter Check applies before either route: a WARDENCLYFFE-CLASS vision does not earn a tournament by being beautiful. Fund it as research or decline it; do not spend contest tokens on an unmetered future.

## The Concordance: Phases to Avatars

| Tournament Phase | What Happens There | Governing Avatar(s) | Doctrine |
|---|---|---|---|
| **Pre-flight** | Deciding whether this brief deserves a tournament at all | ENVISION (Meter Check), ORCHESTRATE (gate placement) | Cost & Fit is a Meter Question. The Board schedules the run as a gate on the calendar; the run never schedules itself. |
| **0: Brief Lock** | Brief normalized, gaps closed by numbered assumption, rubric frozen | DECIDE commissions; OBSERVE annotates the draft brief | Assumptions carry evidence tiers. A rubric weight is a stated assumption, and it freezes at lock like any other locked object. |
| **1: Isolated Contestants** | Three subagents build in parallel, no shared state | ORIGINATE | The contestants are FORGE's three-divergent-castings rule with isolation enforced by the runtime instead of requested by the prompt. Postures are the divergence discipline, industrialized. See [Avatar Postures](avatar-postures.md). |
| **2: Blind Judge** | Fresh agent scores unlabeled candidates, evidence per score, ties disallowed | Referee inside the ORIGINATE station | The blind judge grades quality against the frozen rubric. It is not VERIFY: it rules on better and worse, never on true and false. Factual challenges it surfaces are packaged for the head, not resolved in the scorecard. |
| **3: Championship Synthesis** | Deficits fixed, transplants applied, incoherent ones vetoed | ORIGINATE | The champion is a casting. The coherence veto is the stress-rating discipline applied to borrowed organs: a coherent 93 beats an incoherent 96. The synthesis ships flagged CANDIDATE, exactly like everything else the forge produces. |
| **4: Optimization Loop** | Re-judged blind, capped passes, regression rollback | ORIGINATE, bounded by ORCHESTRATE | The pass cap and minimum-improvement gate are Turing Locks in miniature: the loop cannot run forever, and it cannot advance its own gate. |
| **5: Delivery** | Decision log first, deliverable second, archive preserved | Hand-off to the avatar gates | Delivery from the tournament is arrival at the stack's ship sequence, not the end of it. |

## After Phase 5: The Avatar Gates

The tournament's champion enters the standard ship sequence as a CANDIDATE. In order:

1. **OBSERVE** annotates the champion: reader lenses on the passages that will carry the argument, catalog links, market notes. The ES queue built here becomes the verification docket.
2. **DETECT** runs the Provenance Scan. A synthesis assembled from three machine contestants arrives with machine texture by definition; the docket tells the author which passages need the human pass before the stamp. The coherence veto caught Frankenstein logic; the Test catches Frankenstein prose.
3. **ADVERSARY** takes a bound commission against the champion before any external exposure. The blind judge scored it; Loki tries to break it. Different questions. Exploits arrive with hardenings, and hardenings above trivial size return to the forge as new commissions.
4. **VERIFY** assays every load-bearing claim. The scorecard's evidence citations locate the claims; the head rules on them. Nothing in a winning variant is promoted past STATED by having won.
5. **DECIDE** stamps, scraps, or overrides. The decision log and the avatar dockets meet on one desk, and the stamp does not delegate.

**SYNCHRONIZE carries the whole run forward.** Decision logs, transplant lists, fired vetoes, posture performance, and rubric calibrations are Squad-carried objects. A posture trio that converged once is flagged before it is reused; a transplant pattern that worked is on the table next session. The tournament's own doctrine says the decision log is the real product; the Squad is where that product compounds.

## Jurisdiction Lines, Stated Plainly

- **The blind judge is not Mimir.** Quality is graded inside the tournament; truth is assayed after it. A variant can win the bracket and fail the assay, and both findings stand.
- **The scorecard is not the stamp.** No tournament artifact carries approval authority. The controller runs the bracket; the sovereign runs everything.
- **Contestants are not avatars.** The three contestants are disposable posture instances inside one ORIGINATE run. Avatars are standing functions. A contestant losing says nothing about the Workshop; a posture converging says something about the trio design.
- **Broken isolation is declared, not concealed.** Tournament law and stack law agree here word for word: the record shows what happened, and concealment is the one unforgivable failure in both systems.

## Machine-Readable Map

The mapping on this page is mirrored in [`integrations/agentteam-tournament/avatar-map.yaml`](https://github.com/PolymathWizard/BHIL-Ten-Avatars/blob/main/integrations/agentteam-tournament/avatar-map.yaml) for tooling that wires the two repositories together, alongside installation notes and the Avatar posture trio in drop-in form.

## Related Reading

- [Avatar Postures](avatar-postures.md): the Avatar-register posture trio and rubric guidance
- [Originate](../avatars/originate.md): the avatar the tournament mechanizes
- [AgentTeam-Tournament architecture](https://github.com/PolymathWizard/AgentTeam-Tournament/blob/main/docs/architecture.md)
