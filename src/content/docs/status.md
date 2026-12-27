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
| S5–S9 oracle | **certified 250/250 each** (2026-12-24 to 2026-12-27), same 6 prefix-failures |
| S10 oracle | **certified 250/250** (2026-12-27), same 6 prefix-failures |
| S11 oracle | **250/250** in the full 256-start run (2026-12-27), same 6 prefix-failures. Certificate not issued yet |
| S12–S16 oracle | built. Development runs on 200 starts each: S12 194/194, S13 194/194, S14 195/195, S15 195/195, S16 194/194 of the runs that got that far. Not certified |
| S17 oracle | built (2026-12-27). First runs: 195/195 beat Rolling Bones. The official development run is still to come |
| S18 oracle | not started: open the boss door |
| S5–S18 students | **none trained** |
| Card loop | live and honestly gated (`mbcard` deliverable gate + `verifier_set` + judge) |

The learned S3 student is a faithful, independently-verified reproduction of the
oracle's S3 behaviour: it reaches `DONE:E3` on all 250 qualified residues, with the
same 6 prefix-failures the oracle itself had. It is a distillation of the oracle,
not a novel capability. Its input features are computed with the oracle's own rules,
so a perfect match is expected by design and is not evidence that it generalises.
The S4 student is written the same way. Whether a student can exceed the oracle is
an open question that this design cannot answer.

**What plays the game after S3 is a set of hand-written rules, not a trained model.** The
oracle reads the game's memory to see where things are, decides one short button press at a
time, and never writes to that memory. Each run starts once, at the house, and goes all the way
without loading a saved state.

Known weak spots, stated plainly: S16 finished every development run, but Link took a hit in 2
of 194. S11 passed its full run, but Link took a hit in 3 of 250. Neither cause is fixed yet.

**Correction, 2026-12-23:** this site previously gave the S1 gate as 294/294. The
sealed result is 299 of 300; 294 of 300 was the number of runs that qualified.

## How the work happens

Each unit of work is a **card** that runs through the Mother Base loop: a worker
executes, verifiers check repo integrity, a blind judge accepts or rejects, and only
then does a human commit the deliverables. Sealed offsets (`3000–3299`, `4000–4299`)
are never touched. See [the daily loop](/daily-loop/) and [the campaign system](/campaigns/).
