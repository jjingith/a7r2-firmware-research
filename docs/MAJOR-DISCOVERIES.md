# Major Discoveries

[English](MAJOR-DISCOVERIES.md) | [简体中文](MAJOR-DISCOVERIES.zh-CN.md)

These summaries are written for external reverse-engineering contributors. They describe what the evidence establishes and, equally important, what it does not establish. Address-level evidence and complete internal references remain in the private research workspace.

## 1. Menu registration architecture

**What was found.** Firmware constructor code builds a large menu/setting database of thousands of menu nodes and tens of thousands of setting-property records. Root descriptors and property lists define a hierarchical menu structure; separate UI modules appear to render and process parts of it.

**Why it matters.** This gives a stable map of menu nodes, labels, property keys and candidate feature surfaces without modifying or running firmware.

**What it does not prove.** It does not prove how the menu creation consumer attaches every node at runtime, nor which hidden/disabled settings become accessible, nor any new camera behavior.

## 2. UXC resource format and reversible isolated edits

**What was found.** The UXC string resource format was decoded at byte level: a table of records with type, length and payload fields, padding and language-string directories. A deterministic parser/editor was built. In copy-isolated offline experiments, one existing label string was replaced with same-length text, the working copy hash changed as expected, and rollback produced a byte-identical baseline hash. Generalized tests passed.

**Why it matters.** It establishes a reproducible foundation for safe, isolated data-resource engineering and integrity checking.

**What it does not prove.** It is data-resource modification, not functional feature modification. It does not prove the runtime loader path, language-mode selection, widget binding, or any camera-validated behavior.

## 3. Property-key semantic correction

**What was found.** Three property keys previously conflated are now separated:

| Key | Established role |
|---|---|
| `0x0E` | Root-node process type ID |
| `0x0F` | Per-item integer/option enum value |
| `0x10` | Selected child-item value |

**Why it matters.** The earlier interpretation treated `0x0F` as a generic selector, which misdirected handler reconstruction. Correcting it redirected the reconstruction to the root-node process-type ID and the generic dispatch table.

**What it does not prove.** It does not map every property value to a camera behavior or prove runtime interpretation of every record.

## 4. Generic menu handler dispatch

**What was found.** A generic dispatcher bounds a root process-type ID against a 334-entry table, resolves 234 handler singletons, and dispatches through a handler virtual function (233 targets resolved; one handler missing). Of the resolved handlers, 109 contain direct backend calls: 26 call both ModelExecute and BackupWrite paths, 54 call ModelExecute only, and 29 call BackupWrite only. Remaining handlers are indirect, leaf, child-process, external-module, or non-backend.

**Why it matters.** It provides a taxonomy for finding candidate menu functions and shows that most handlers do not call backend APIs directly.

**What it does not prove.** **109 direct-backend handlers are not 109 confirmed modifiable features.** A direct call identifies a request site, not the full behavior, consumer, storage or safe modification surface.

## 5. Menu-to-ModelExecute request transport

**What was found.** A handler constructs a `ParamList` (a small container of parameter IDs and values), passes it to `requestModelExecute`, which creates an event, enqueues it through the event manager, and wakes a model thread. `ModelManager` processes the event, resolves the target model, and dispatches it. `@Mxxx` identifiers map by formula to a base address plus model ID and resolve through a model/plugin table.

**Why it matters.** It separates the request-submission side from actual execution and provides a clear point to determine whether a camera-side consumer exists in the analyzed corpus.

**What it does not prove.** A submitted request is not proof that a camera function executes, that a parameter is accepted, or that the device behavior changes.

## 6. External model-plugin boundary

**What was found.** AF Drive Speed and AELW Shutter handlers construct requests targeting model identifiers whose registry entries map to external `model*.so` plugins, including `modelStillRec.so`. Those `model*.so` files are **not present** in the approved 640-file userland corpus; the only prefix-matching library is `ModelCautionConfig.so`. The user/HMI request construction is internal, but the actual parameter consumer is external.

**Why it matters.** This is a rigorous negative boundary. It ends broad in-corpus searching for AF/AELW consumers and shifts priority toward in-corpus routes, especially BackupManager and persistence.

**What it does not prove.** It does not prove what the external plugin does, whether a request is accepted, or that a functional modification is possible. It also does not justify repeating broad scans of the same corpus.

## 7. BackupManager write path

**What was found.** BackupManager write API definitions were located and disassembled inside the approved corpus, including setting-attribute write and general write functions, plus read APIs and helper chains. Several menu handlers call these APIs with specific attribute identifiers.

**Why it matters.** Unlike the external model plugin path, this path lies inside the corpus and is a strong candidate for closing a complete menu → attribute → storage → read/restore lifecycle.

**What it does not prove.** Function bounds and call sites are established, but exact serialization, attribute schema, default values, restore logic, stored-state representation and camera-observable effect remain unknown.

## 8. Still/JPEG and RAW control boundaries

**What was found.** The still/JPEG control path was closed to the DCF interface, with writer routines private to the imaging library; the encoder body is external. For RAW, a resource handle was traced through DMM allocation, extent/IO mapping to the still-info structure, but no static CPU/DMA payload write was proven within the approved corpus, and several external config/firmware artifacts are absent.

**Why it matters.** These negative results establish exact boundaries, preventing repeated broad scanning and focusing work on ownerable, testable interfaces.

**What it does not prove.** They do not identify the payload producer/filler or encoder body and do not predict camera output.

## 9. Update container and synthetic patch lab

**What was found.** Update-container structure, checksum coverage, encryption container behavior, and a CRAMFS inner image were characterized. An isolated synthetic patch lab verified edit/verify/rollback determinism on synthetic inputs. A checksum-plus-AES container representation was demonstrated synthetically.

**Why it matters.** It created a safe offline workflow for testing modification mechanics without real firmware images or flashing.

**What it does not prove.** It does not establish bootability, flashability, update acceptance, signing-key recovery, or any camera-validated modification. Higher-layer signature semantics remain unknown.

## 10. Independent Agent execution and semantic audit

**What was found.** The EX-35 milestone used five real independent CLI sessions with a maximum concurrency of two and an independent semantic audit. The audit and reconciliation corrected four substantive issues, including a model-mapping misattribution, a corrected PLT/module identity and a corrected registry-count interpretation.

**Why it matters.** It demonstrates that independent session artifacts and semantic audits catch errors that self-review or official evidence validation alone can miss.

**What it does not prove.** Independent audit covers only the specific reviewed claim groups; it is not blanket correctness for the whole project.

## 11. XDB language directory and label/UXC namespace separation

**What was found.** The XDB database contains a language/filename directory and a string resource. A menu label key and a UXC string resource ID share only a lower 24-bit value; their upper namespace bytes differ, so they are not the same identifier. A root-pointer array in one UI module appears to have no in-corpus reader.

**Why it matters.** It prevents false label-to-UI bindings and corrects an earlier simplified resource lookup model.

**What it does not prove.** Exact language selection and runtime label resolver behavior remain unknown.