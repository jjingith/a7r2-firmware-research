# Open Research Tasks

[English](OPEN-RESEARCH-TASKS.md) | [简体中文](OPEN-RESEARCH-TASKS.zh-CN.md)

These are independent tasks suitable for external contributors. They are designed around original tooling, public methodology, documentation synthesis and reproducible verification. Proprietary firmware is **not** distributed here; any analysis of firmware content must be done by the contributor on their own lawfully obtained materials, with only original summaries or tooling contributed back.

Each task lists: Task ID, research question, current evidence, expected result, existing blockers, required skill, safety boundary, deliverable format and acceptance criteria.

---

## ORT-01 — Evidence-ledger consistency checker

- **Research question:** Can we provide a deterministic linter that validates an evidence register (IDs, claim references, status vocabulary, provenance categories, publication classes and missing-source markers) and fails on malformed or contradictory rows?
- **Current evidence:** The project already uses structured evidence records, claim IDs, status labels and validation scripts; its public package uses CSV registers and Mermaid diagrams.
- **Expected result:** A standalone original script plus synthetic fixture set that checks required columns, controlled vocabularies, duplicate IDs, broken parent references and classification completeness.
- **Existing blockers:** None; does not require firmware.
- **Required skill:** Python or another scripting language; CSV/JSON Schema basics; unit testing.
- **Safety boundary:** Public data and synthetic fixtures only. No firmware, no extracted binaries, no disassembly, no camera access, no private logs.
- **Deliverable format:** Source code, README, synthetic fixtures, test output transcript.
- **Acceptance criteria:** All fixtures produce expected pass/fail; controlled vocabularies match the public status and classification lists; deterministic run documented.

---

## ORT-02 — UXC parser test-harness hardening

- **Research question:** Can the UXC parser/editor tool be validated with an expanded suite of synthetic records covering edge cases (empty strings, maximum record lengths, padding, multiple languages, malformed lengths) while preserving equal-length replacement and rollback guarantees?
- **Current evidence:** A byte-level UXC type-8 format and a deterministic parser/editor have been documented; a copy-isolated edit and rollback test passed in project history.
- **Expected result:** Synthetic fixture generator and test harness demonstrating failure modes and ensuring the editor refuses non-equal-length replacements and verifies byte-identical rollback.
- **Existing blockers:** Project source tool may not yet be published; contributor can implement from the public format description or adapt original tooling.
- **Required skill:** Binary format parsing, Python, property/fuzz testing.
- **Safety boundary:** Synthetic bytes only. No proprietary UXC files uploaded or redistributed. No camera interaction.
- **Deliverable format:** Original code, synthetic fixtures, test report.
- **Acceptance criteria:** Positive, negative and rollback tests pass; malformed input is rejected safely without workspace side effects; no proprietary data included.

---

## ORT-03 — Menu property-key semantic review

- **Research question:** Does the corrected interpretation of property keys `0x0E`, `0x0F` and `0x10` hold consistently across independent menu-record samples described in the public discovery summary?
- **Current evidence:** The project reports that `0x0E` is a root-node process-type ID, `0x0F` is a per-item option/value enum, and `0x10` is a selected child-item value, correcting an earlier conflation.
- **Expected result:** A reproducible review template and consistency matrix showing how each key is used, which fields it references, and any counterexamples.
- **Existing blockers:** Raw menu tables are proprietary and not published; contributor must use their own lawful materials or limit work to methodology review of published claims.
- **Required skill:** Static binary analysis, data-structure reconstruction, ARM Thumb/ELF familiarity.
- **Safety boundary:** Read-only static analysis on lawfully obtained materials. No firmware upload, no execution, no camera connection, no disassembly dump in contribution.
- **Deliverable format:** Methodology, anonymized count/consistency table, claim-level report.
- **Acceptance criteria:** Every claim has a source pointer and confidence label; counterexamples are flagged; no proprietary identifiers or addresses in public output.

---

## ORT-04 — Model-dispatch boundary verification methodology

- **Research question:** What static checks reliably distinguish a "request submitted" path from a "camera-side consumer executed" path in an event-driven plugin architecture like the one summarized here?
- **Current evidence:** The project traced `ParamList` → request creation → event manager → model thread → `ModelManager`, and found that several model identifiers resolve to external `model*.so` plugins absent from the approved corpus.
- **Expected result:** A reusable checklist and static-analysis recipe (or symbolic test model) that other researchers can apply to classify handler paths as internal request, external consumer, or unknown.
- **Existing blockers:** No public firmware or plugin binaries; methodology-level work only unless contributor has lawful copies.
- **Required skill:** Static analysis, ELF/vtable/call-graph reasoning, event-driven architecture.
- **Safety boundary:** Public summary and synthetic examples only; no proprietary binaries or complete disassembly; no runtime execution.
- **Deliverable format:** Methodology document, decision table, optional synthetic test model.
- **Acceptance criteria:** Clearly separates evidence states, lists required proof elements for "consumer found", and demonstrates at least three worked synthetic examples (internal, external, unknown).

---

## ORT-05 — BackupManager lifecycle requirements specification

- **Research question:** What evidence is required to prove a complete persistent-setting lifecycle (menu input → attribute → write → stored state → read/restore → default → observable effect) from authorized static evidence alone?
- **Current evidence:** BackupManager write and read API definitions were located; several handlers call a BackupWrite API; attribute schema, read/restore/default semantics and stored representation remain unknown.
- **Expected result:** A formal requirements and evidence-gate specification with a candidate scoring rubric and a checklist for future in-corpus analysis.
- **Existing blockers:** Internal address-level evidence is restricted; task is methodology/public synthesis, not raw-data analysis.
- **Required skill:** Systems analysis, state-machine modelling, storage/persistence concepts, evidence methodology.
- **Safety boundary:** No firmware access required; do not request or upload proprietary artifacts; no device experiments.
- **Deliverable format:** Markdown specification, rubric, example filled scorecard.
- **Acceptance criteria:** Defines each lifecycle stage, minimum evidence per stage, acceptable evidence types, disqualifying gaps, and how to distinguish request from storage from observable behavior.

---

## ORT-06 — Candidate-ranking and false-confidence audit

- **Research question:** How can menu-backed feature candidates be ranked by evidence leverage while avoiding the false implication that "handler contains a backend call" equals "modifiable feature"?
- **Current evidence:** The project reports 109 handlers with direct backend calls and explicitly warns they are not 109 confirmed modifiable features; a 26/54/29 taxonomy was produced.
- **Expected result:** A transparent scoring rubric covering handler clarity, attribute identity, read-path evidence, state persistence, external dependency, testability and audit status, with sensitivity analysis.
- **Existing blockers:** No candidate address list is published; rubric can be applied to public aggregate counts or contributor's own lawful observations.
- **Required skill:** Decision analysis, spreadsheet/Python, research methodology.
- **Safety boundary:** Public aggregate data only; no proprietary addresses or binaries; no camera modification.
- **Deliverable format:** Rubric, worked example with aggregate data, limitation notes.
- **Acceptance criteria:** Rubric explicitly forbids equating call-site presence with modifiability; scores are reproducible; uncertainty and missing evidence lower confidence.

---

## ORT-07 — Publication-safety classification review

- **Research question:** Are the public documents complete and consistent with the project's publication-safety rules, and do they avoid redistributing proprietary content or overstating progress?
- **Current evidence:** The published documentation set includes README, roadmap, status, discovery summaries, contribution rules, this task board, sponsorship transparency notes and a public route-tree diagram. Publication classification is an internal owner process and is not part of the public evidence set.
- **Expected result:** A review checklist and issue list covering each public file for: absence of raw firmware/binaries/disassembly/private paths/credentials, wording that matches documented status, sponsorship link labeling, and presence of legal/safety disclaimers.
- **Existing blockers:** None; public review only.
- **Required skill:** Technical writing, open-source publication review, documentation audit.
- **Safety boundary:** Do not request restricted internal artifacts to verify claims; report suspected issues without quoting sensitive material.
- **Deliverable format:** Markdown review report and CSV checklist.
- **Acceptance criteria:** Every public file has a classification and pass/fail/needs-owner-review note; no legal conclusions are asserted; at least three concrete improvement suggestions if found.

---

## ORT-08 — Cross-repository glossary and route-map visualization

- **Research question:** Can the project's public terminology (route families, status labels, evidence grades, modification stages) be turned into a concise glossary and a Mermaid/HTML navigable map that helps a new contributor find a task within ten minutes?
- **Current evidence:** Public roadmap, status matrix and discovery summaries define the current structure; there are 11 top-level research families and a 54-route register internally.
- **Expected result:** An original glossary, a simplified public Mermaid graph, and a ten-minute onboarding walkthrough linking each public document to contributor tasks.
- **Existing blockers:** None; public material only.
- **Required skill:** Technical writing, Mermaid/diagramming, information architecture.
- **Safety boundary:** Public summaries only; no internal addresses, private paths, firmware content or disassembly.
- **Deliverable format:** Markdown glossary, `.mmd` diagram, onboarding checklist.
- **Acceptance criteria:** All status labels are defined exactly; no route is described as more complete than the public status table indicates; a new reader can pick an ORT task from the walkthrough in under ten minutes.

---

## Submission reminder

Do not upload firmware images, extracted ELF files, full filesystem copies, complete disassembly dumps, proprietary binary resources, camera backups, serial numbers, private logs, credentials or flashable packages. Propose your approach first if you are unsure whether material is safe to share. See [`CONTRIBUTING.md`](CONTRIBUTING.md).