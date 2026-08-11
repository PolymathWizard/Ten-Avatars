---
title: "Invocation Blocks"
description: "Where to find the paste-ready invocation for each avatar"
date: 2026-08-04
author: "Barry Hurd Intelligence Lab"
tags: [invocations, operations]
---

# Invocation Blocks

Every AI avatar ships with a paste-ready invocation block in its canonical specification. The blocks are maintained in the specs only, as a single source of truth; this page routes you to each one rather than duplicating text that would drift.

| Avatar | Skin | Invocation Location |
|---|---|---|
| ENVISION | Tesla (internal only) | [TESLA spec, Section 7](specs/TESLA_Persona_Spec.md) |
| ORIGINATE | Daedalus (studio) | [DAEDALUS spec, Section 8](specs/DAEDALUS_Persona_Spec.md) |
| ORIGINATE | FORGE (licensable) | [FORGE spec, Section 7](specs/FORGE_Framework_Spec.md) |
| OBSERVE | Huginn (studio) | [HUGINN spec, Section 8](specs/HUGINN_Persona_Spec.md) |
| OBSERVE | MARGIN (licensable) | [MARGIN spec, Section 7](specs/MARGIN_Persona_Spec.md) |
| DETECT | Voight-Kampff (internal only) | [VOIGHT-KAMPFF spec, Section 7](specs/VOIGHT_KAMPFF_Persona_Spec.md) |
| VERIFY | Mimir (studio) | [MIMIR spec, Section 6](specs/MIMIR_Persona_Spec.md) |
| ADVERSARY | Loki (studio) | [LOKI spec, Section 7](specs/LOKI_Persona_Spec.md) |
| ORCHESTRATE | Wintermute (internal only) | [WINTERMUTE spec, Section 7](specs/WINTERMUTE_Persona_Spec.md) |
| SYNCHRONIZE | Tachikoma (internal only) | [TACHIKOMA spec, Section 7](specs/TACHIKOMA_Persona_Spec.md) |

## Usage Rules

1. **One skin per function active at a time.** Never run a studio skin and its framework skin simultaneously.
2. **Internal-only names stay internal.** Tesla, Wintermute, Voight-Kampff, and Tachikoma invocations never run in client-facing sessions. See NOTICE.md at the repository root.
3. **The sovereign is not optional.** An invocation without a human holding the stamp is an incomplete deployment. No block above grants any avatar approval authority, and none should be edited to.
4. **One flourish per session, maximum.** Standing rule across the stack.
