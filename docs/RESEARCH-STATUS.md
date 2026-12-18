# Research Status

[English](RESEARCH-STATUS.md) | [简体中文](RESEARCH-STATUS.zh-CN.md)

**Overall project status:** `IN_PROGRESS` — architecture reconstruction has matured; functional modification of an existing camera setting has not been achieved or validated on hardware.

Status vocabulary is restricted to: `COMPLETE`, `COMPLETE_WITH_LIMITATIONS`, `IN_PROGRESS`, `BLOCKED_EXTERNAL_DEPENDENCY`, `BLOCKED_EVIDENCE_GAP`, `DEFERRED`, `SUPERSEDED`, `DISPROVEN`, `NOT_STARTED`, `HISTORICALLY_REPORTED_SOURCE_INCOMPLETE`, `UNKNOWN`.

## Current state

- **Latest completed milestone:** EX-35, `COMPLETE_WITH_LIMITATIONS`.
- **Active research task:** none executing at audit time (`NOT_STARTED` for proposed EX-36).
- **Official engine snapshot:** 54 complete tasks, 2 blocked; 314/314 evidence records validated; no ready/next task.
- **Modification boundary:** firmware understanding and isolated data/resource modification are demonstrated offline; functional modification readiness is partial; camera-validated firmware changes are **not achieved**.

## Route status

| Route / area | Status | Evidence summary |
|---|---|---|
| Firmware baseline and filesystem inventory | `COMPLETE_WITH_LIMITATIONS` | Images and hashes recorded; 7 auxiliary baseline logs missing |
| Firmware census, module catalog, PLT/Thumb conventions | `COMPLETE_WITH_LIMITATIONS` | ELF/library/function-boundary inventory; some declarations remain untyped |
| Tooling: ELF tools, deterministic validators | `COMPLETE` | Reproducible inventory/hash/validation runs |
| GPU analysis benchmarking | `COMPLETE_WITH_LIMITATIONS` | Selected workloads accelerated; cold-run caveat; not production-integrated |
| Synthetic patch lab | `COMPLETE` | 16/16 deterministic synthetic tests; no real firmware image |
| Menu registration architecture | `COMPLETE_WITH_LIMITATIONS` | Thousands of nodes/records/roots mapped; runtime consumer unknown |
| Menu creation consumer / input loop | `BLOCKED_EVIDENCE_GAP` | No in-corpus reader for root-pointer array; factory callers largely unresolved |
| Generic handler dispatch | `COMPLETE_WITH_LIMITATIONS` | 334/234/233/109 census; 12 extra samples spot-checked only |
| Property-key semantics | `COMPLETE` | 0x0E / 0x0F / 0x10 roles established and used in reconstruction |
| UXC type-8 format | `COMPLETE` | Byte-level format reconstructed; deterministic tests |
| UXC parser/editor tool | `COMPLETE` | Generalized tool, 12/12 tests, copy-isolated edit and rollback |
| UXC isolated edit / integrity | `COMPLETE_WITH_LIMITATIONS` | Equal-length-only string replacement; language/resolver edges unknown |
| UXC runtime loader / language selection | `BLOCKED_EVIDENCE_GAP` | Partial loader chain only; selection edge not found |
| Menu descriptor mapping to UXC labels | `BLOCKED_EVIDENCE_GAP` | Namespace separation established; exact widget binding unknown |
| ModelExecute request transport | `COMPLETE` | Request → event → ParamList → ModelManager path established and independently audited |
| Model registry / plugin loader | `COMPLETE_WITH_LIMITATIONS` | Counts method-dependent; plugin absence established |
| External model plugin consumer | `BLOCKED_EXTERNAL_DEPENDENCY` | `modelStillRec.so` family absent from approved corpus |
| AF Drive Speed handler path | `BLOCKED_EXTERNAL_DEPENDENCY` | Request submitted; backend unknown; consumer external |
| AELW Shutter handler path | `BLOCKED_EXTERNAL_DEPENDENCY` | Request path established; consumer external |
| HFR backend setting identification | `BLOCKED_EVIDENCE_GAP` | Handler write ordering known; setting ID/attr semantics unknown |
| C11 GridLine renderer | `BLOCKED_EXTERNAL_DEPENDENCY` | `modelGridLine.so` absent |
| PAL/NTSC candidate execution | `BLOCKED_EXTERNAL_DEPENDENCY` | `appFw.so` absent |
| Auto power-off candidate | `BLOCKED_EVIDENCE_GAP` | No menu node/capability evidence |
| BackupManager write API definitions | `COMPLETE_WITH_LIMITATIONS` | Bounds/disassembly located; semantics unknown |
| BackupManager attribute mapping | `BLOCKED_EVIDENCE_GAP` | Attribute schema and stored representation unknown |
| BackupManager read/restore/default lifecycle | `NOT_STARTED` | Highest-priority next route (EX-36) |
| Still/JPEG control path | `COMPLETE_WITH_LIMITATIONS` | Closed to DCF interface; encoder body external |
| RAW handle identity / DMM / stream mapping | `COMPLETE_WITH_LIMITATIONS` | Handle chain traced; payload filler not proven in corpus |
| RAW producer / payload writer | `DEFERRED` | External artifacts absent; no static writer proven |
| SD/MMC clock and seven-layer SD path | `DEFERRED` | Static baseline preserved; paused by priority reset |
| Video/AVI, sensor/DSP/Liro/Beaune, gamma, boot/init, optics packages | `DEFERRED` | Not on current critical path |
| First existing-feature functional modification | `NOT_STARTED` | Requires a closed setting lifecycle and isolated modification proof |

## Unknowns that must not be marketed as achievements

- Whether any specific menu change alters camera behavior.
- The behavior of external model plugins (`modelStillRec.so`, `modelGridLine.so`, `appFw.so`, etc.).
- Exact BackupManager storage format, attribute schema, defaults, restore logic and persistence triggers.
- Runtime menu attachment, runtime input loop, language-mode selection and widget binding.
- RAW pixel-payload writer and encoder internals.
- Higher-layer update signing/acceptance and bootability of any modified image.
- Any device-validated firmware modification.

## Status summary

| Status | Route count |
|---|---:|
| `COMPLETE` | 9 |
| `COMPLETE_WITH_LIMITATIONS` | 22 |
| `BLOCKED_EXTERNAL_DEPENDENCY` | 8 |
| `BLOCKED_EVIDENCE_GAP` | 6 |
| `DEFERRED` | 7 |
| `NOT_STARTED` | 2 |

The route register contains 54 registered routes across 11 research families. Milestones EX-30 through EX-35 are each `COMPLETE_WITH_LIMITATIONS` as delivered tasks; that milestone status does not mean the underlying research questions are solved.