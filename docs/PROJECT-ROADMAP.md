# Project Roadmap

[English](PROJECT-ROADMAP.md) | [简体中文](PROJECT-ROADMAP.zh-CN.md)

This roadmap summarizes completed, active, deferred and blocked research routes and the next milestones. Status labels: `COMPLETE`, `COMPLETE_WITH_LIMITATIONS`, `IN_PROGRESS`, `BLOCKED_EXTERNAL_DEPENDENCY`, `BLOCKED_EVIDENCE_GAP`, `DEFERRED`, `SUPERSEDED`, `DISPROVEN`, `NOT_STARTED`, `HISTORICALLY_REPORTED_SOURCE_INCOMPLETE`, `UNKNOWN`.

## Completed routes

| Route | Outcome | Status |
|---|---|---|
| Firmware baseline, filesystem extraction and library inventory | Partition baseline acquired; userland inventory established; some historical auxiliary logs missing | `COMPLETE_WITH_LIMITATIONS` |
| Firmware census, ELF/PLT/Thumb conventions | Module catalog, function boundaries, PLT and calling conventions documented | `COMPLETE_WITH_LIMITATIONS` |
| Still/JPEG control path | Control path closed to the DCF interface; encoder body external | `COMPLETE_WITH_LIMITATIONS` |
| UXC type-8 format and parser | Byte-level format reconstructed; deterministic parser and tests | `COMPLETE` |
| Isolated UXC resource edit | Copy-isolated same-length replacement; byte-identical rollback verified | `COMPLETE` |
| Property-key semantic correction | Process-type ID, per-item option value and selected child value separated | `COMPLETE` |
| Generic menu handler dispatch | 334-entry dispatch table, 234 handler singletons, 233 resolved targets, 109 direct-backend handlers | `COMPLETE_WITH_LIMITATIONS` |
| ModelExecute request transport | Request/event/ParamList/ModelManager path traced to external plugin boundary | `COMPLETE` |
| Synthetic patch lab | Deterministic isolated copy edit/verify/rollback lab; synthetic only | `COMPLETE` |
| BackupManager write API definitions | Write/read API definitions and helper chain located | `COMPLETE_WITH_LIMITATIONS` |
| Knowledge base and tooling | Evidence ledger, validators, knowledge indexes, domain skills | `COMPLETE` |

## Active work

At the time of this atlas, the official research engine shows **no ready or active research task** — the latest completed milestone is EX-35 (`COMPLETE_WITH_LIMITATIONS`). The 168-hour parent campaign window is formally open, but no new task is currently executing. **EX-36 is proposed, not started (`NOT_STARTED`).**

## Blocked work

| Route | Exact blocker |
|---|---|
| AFDriveSpeed and AELWShutter camera-side behavior | `modelStillRec.so` and related `model*.so` plugins absent from approved corpus (`BLOCKED_EXTERNAL_DEPENDENCY`) |
| Other ModelExecute parameter consumers | External model plugins absent (`BLOCKED_EXTERNAL_DEPENDENCY`) |
| C11 GridLine renderer | `modelGridLine.so` absent (`BLOCKED_EXTERNAL_DEPENDENCY`) |
| PAL/NTSC candidate execution | `appFw.so` absent (`BLOCKED_EXTERNAL_DEPENDENCY`) |
| RAW payload producer/filler | External DMM config, `/system/av-cam.bin`, LIRO consumer absent; paused (`DEFERRED`) |
| Menu creation consumer / runtime input loop | No in-corpus reader for root-pointer array (`BLOCKED_EVIDENCE_GAP`) |
| UXC language selection and exact widget resolver | Exact edges not located (`BLOCKED_EVIDENCE_GAP`) |
| HFR backend setting ID and attribute semantics | Consumer external; attribute identity unknown (`BLOCKED_EVIDENCE_GAP`) |
| Auto power-off candidate | No menu node or capability evidence (`BLOCKED_EVIDENCE_GAP`) |
| BackupManager read/restore/default lifecycle | Not yet reconstructed (`NOT_STARTED` / evidence gap) |

## Deferred work

Paused by the modification-readiness priority reset:

- SD/MMC host clock and seven-layer SD write path (static baseline preserved; runtime measurement not authorized).
- RAW pixel-payload producer search (identity/external boundary preserved).
- Video recorder/AVI path, sensor/DSP/Liro/Beaune bootloader boundary, gamma/LUT/picture-profile data, boot/initialization/thread mapping, AF/AE/AWB/lens mechanical packages.

Do not restart these with broad scans of the same approved corpus; restart only if a selected feature, update path or new authorized evidence source requires it.

## Next milestones

1. **EX-36 — Persistent Settings and BackupManager Lifecycle Reconstruction.** Reconstruct write/read/default/restore semantics, attribute schema and map 5–8 of the 29 BackupWrite-only handlers; rank candidates. **Proposed, not started.**
2. **EX-37 — In-Corpus Existing Feature Path Closure.** Reverify the 29 BackupWrite-only handlers, deep-dive 3–5 candidates, and attempt to close one complete menu → handler → attribute → read/write → stored-state path. Conditional on EX-36.
3. **EX-38 — First Genuine Existing-Feature Modification Engineering Milestone.** Only if EX-37 closes one setting lifecycle: define an exact versioned modification unit and prove it synthetically in an isolated copy with deterministic patch/rollback/hash evidence. No firmware image, flash or camera action.

## Community contribution opportunities

- Build original tooling, deterministic parsers, synthetic fixtures and evidence-linting utilities.
- Improve public documentation, architecture diagrams and candidate-ranking methods.
- Independently reproduce or critique published methodology using your own lawfully obtained materials.
- Review safety and publication classifications; propose corrections with evidence.
- Help design tests for the UXC tool, evidence schema and static-analysis recipes.

See [`OPEN-RESEARCH-TASKS.md`](../OPEN-RESEARCH-TASKS.md) for task details and [`CONTRIBUTING.md`](../CONTRIBUTING.md) for evidence rules. Do not upload proprietary firmware, extracted binaries, complete disassembly, camera backups, serial numbers or private logs.