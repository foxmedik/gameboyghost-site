---
title: Status
description: Current state of the GameBoyGhost project — the three layers and where each stands.
---

# Status

GameBoyGhost is one system at **three layers**:

> **B decides and accounts, C gates and seals, A proposes learned behaviour.**

| Layer | What it does | Where it lives |
|---|---|---|
| **B — the appliance** | governance, one-shot controlled execution, the local-model runtime | Studio (`GameBoyGhost-Lab`) |
| **C — the segments** | sealed gates, the oracle, the learned student, the card loop | `segments` repo — **this site documents C** |
| **A — learned behaviour** | imitation/RL policies, navigation, the trajectory dataset | `github.com/foxmedik/GameBoyGhost` |

## Current state

| Piece | Status |
|---|---|
| S1 gate | **SEALED** — 299/300 primary (bar: 291) |
| S2 gate | **SEALED** — 294/294 primary (bar: 286) |
| S3 oracle | **certified 250/250** (6 prefix-failure residues excluded: 59, 87, 106, 116, 139, 213) |
| S3 student | **certified 250/250** — trained on 186 residues, held out 64, 6 prefix-failures excluded |
| S4 oracle | **250/250 in a development run** (2026-11-09), same 6 prefix-failures. Not certified |
| S4 student | code written, **no model trained** |
| Card loop | live and honestly gated (`mbcard` deliverable gate + `verifier_set` + judge) |

The learned S3 student is a faithful, independently-verified reproduction of the
oracle's S3 behaviour: it reaches `DONE:E3` on all 250 qualified residues, with the
same 6 prefix-failures the oracle itself had. It is a distillation of the oracle,
not a novel capability. Its input features are computed with the oracle's own rules,
so a perfect match is expected by design and is not evidence that it generalises.
The S4 student is written the same way. Whether a student can exceed the oracle is
an open question that this design cannot answer.

**Correction, 2026-12-23:** this site previously gave the S1 gate as 294/294. The
sealed result is 299 of 300; 294 of 300 was the number of runs that qualified.

## How the work happens

Each unit of work is a **card** that runs through the Mother Base loop: a worker
executes, verifiers check repo integrity, a blind judge accepts or rejects, and only
then does a human commit the deliverables. Sealed offsets (`3000–3299`, `4000–4299`)
are never touched. See [the daily loop](/daily-loop/) and [the campaign system](/campaigns/).
