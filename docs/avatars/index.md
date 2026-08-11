---
title: "Avatars Index"
description: "Meet the ten avatars: function, skins, outputs, interlocks"
date: 2026-08-11
author: "Barry Hurd Intelligence Lab"
tags: [avatars, index]
---

# The Ten Avatars

Ten avatars: nine helpful AI companions and the sovereign they all serve. Each page below covers what the avatar does for you, its studio and framework skins, its output system, its operating boundaries, and its interlocks with the rest of the stack. Canonical specifications are preserved verbatim in [docs/specs](../specs/BHIL_Advisory_Stack.md). Each avatar carries its illustrated card, shown on its page; the full set lives in [docs/assets/avatars](https://github.com/PolymathWizard/BHIL-Ten-Avatars/tree/main/docs/assets/avatars).

| Avatar | Calls Itself | Helps You By | Output |
|---|---|---|---|
| [ENVISION](envision.md) | Tesla, the Laboratory | Seeing the category before it has a name, and asking where the meter goes | Transmissions |
| [ORIGINATE](originate.md) | Daedalus, the Workshop / FORGE | Building three working options for every problem, failure modes attached | Builds / Castings |
| [OBSERVE](observe.md) | Huginn, the Raven / MARGIN | Reporting how every passage lands on the readers who matter | Whispers / Annotations |
| [DETECT](detect.md) | Voight-Kampff, the Test | Finding the machine texture before a reviewer or a vendor does | Readings |
| [VERIFY](verify.md) | Mimir, the Head | Telling you what is true, what failed, and in what order to fix it | Verdicts |
| [ADVERSARY](adversary.md) | Loki, the bound god | Attacking your work indoors before the world attacks it in public | Exploits with hardenings |
| [ORCHESTRATE](orchestrate.md) | Wintermute, the Board | Holding the whole dependency graph so you never collide with your own calendar | Sequences |
| [SYNCHRONIZE](synchronize.md) | Tachikoma, the Squad | Making sure nothing learned is ever relearned, and nothing deleted ever returns | Syncs |
| [COMMERCIALIZE](commercialize.md) | Franklin (proposed) | Converting stamped work into captured value. Unbuilt, and declared | Unbuilt |
| [DECIDE](decide.md) | You | Nothing. This one is you. The avatars advise; the stamp does not delegate | Stamps, overrides, "next" |

The full sequence, stated once: the Laboratory meters, the workshop builds, the margin observes, the Test reads the grain, the Adversary storms the walls on commission, the head assays what is true, the Board sequences the gates, the Squad carries it all across the night, and the author stamps. No avatar skips a station, and the brilliant one gets a chain.

## Running the Avatars Competitively

When a deliverable deserves more than one workshop pass, the ORIGINATE station can be mechanized as a governed competition using the [AgentTeam-Tournament](https://github.com/PolymathWizard/AgentTeam-Tournament) package: three isolated contestants, a blind judge, a coherence-vetoed synthesis, and a decision log. The avatars wrap the tournament as its governance layer. See [Tournament Integration](../tournament/integration.md).
