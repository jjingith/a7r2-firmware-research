# Contributing

[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md)

This project is an evidence-driven static reverse-engineering research effort. Contributions are welcome if they are reproducible, clearly sourced, and respect safety and intellectual-property boundaries.

## 1. Before you start

1. Read [`README.md`](README.md), [`RESEARCH-STATUS.md`](docs/RESEARCH-STATUS.md) and [`OPEN-RESEARCH-TASKS.md`](OPEN-RESEARCH-TASKS.md).
2. Check whether your question is already answered, superseded or blocked. Do not repeat completed routes or broad scans listed as stopped in the roadmap.
3. Choose one focused research question or tooling task. Small, verifiable contributions are more useful than broad unsupported claims.

## 2. Propose a research task

Open an issue in this repository or send a written proposal containing:

- **Task title and one-sentence research question.**
- **Current evidence:** what is already known, with document/claim references where possible.
- **Hypothesis or expected result:** what would count as support, refutation or an exact boundary.
- **Scope and non-goals:** which files/modules are in scope; what you will not do.
- **Safety boundary:** confirmation that you will use only static, read-only analysis on lawfully obtained materials and will not flash, connect to a camera, execute firmware, or distribute proprietary content.
- **Method and deliverables:** scripts/tools, inventory tables, diagrams or report format.
- **Acceptance criteria:** deterministic checks that let another person verify your result.

## 3. Submit an analysis

A contribution should separate:

- **Direct evidence:** raw observations, exact source identifiers and reproducible commands/scripts (do not attach proprietary binaries).
- **Inference:** what you conclude from the evidence, and the confidence level.
- **Unknowns:** what your evidence does *not* establish.
- **Audit/validation state:** whether anyone independently reviewed it.

Use stable claim or evidence identifiers, and include a machine-readable table where applicable. Never invent missing citations, hashes, function addresses, test counts or artifact identifiers. If a source is missing, say so explicitly.

## 4. Evidence requirements

- Every important claim must trace to a source record: report, evidence ID, source module/file, function or data region where applicable, and audit/validation state.
- Distinguish `DIRECT_EVIDENCE`, `INDEPENDENTLY_AUDITED`, `OFFICIAL_VALIDATION_ONLY`, `REPORT_ONLY`, `INFERRED` and `UNKNOWN`.
- Passing a structural/evidence validator does **not** prove semantic correctness. Passing a task completion gate does **not** prove a research question is solved.
- Negative results are valuable when they establish an exact boundary. State the tested scope precisely.
- Address-level internal evidence must stay in restricted research records, not in public issues or pull requests.

## 5. Reproducibility expectations

- Provide original scripts or precise methodology sufficient for another researcher to reproduce the result on their own lawful materials.
- Verify deterministic outputs (hashes, counts, rollback identity, fixture tests).
- Prefer isolated copies and synthetic fixtures; never modify historical reports, evidence databases, manifests, source files or the original firmware corpus.
- Report actual durations and resource use honestly; do not claim a duration or result you did not measure.
- For a parser or modification tool, include positive, negative and rollback tests.

## 6. Review process

1. **Triage:** scope, safety and overlap check.
2. **Reproducibility review:** inputs, commands, outputs and hashes independently re-run where possible.
3. **Semantic review:** claims checked against the source hierarchy; contradictions recorded in a conflict register.
4. **Independent audit:** material claims may receive an independent review session; audit applies only to the specific claim groups reviewed.
5. **Reconciliation:** corrections are recorded; superseded claims are marked `SUPERSEDED` or `DISPROVEN`, not silently deleted.
6. **Publication classification:** each public artifact is labeled `PUBLIC_SUMMARY`, `PUBLIC_TOOL_OR_OWNED_DOCUMENTATION`, `PRIVATE_OR_RESTRICTED`, `DO_NOT_PUBLISH` or `LEGAL_REVIEW_REQUIRED` before release.

## 7. What must not be uploaded or shared

Never upload or attach:

- Original Sony firmware images or update packages.
- Extracted proprietary ELF files or complete extracted firmware file systems.
- Unlicensed proprietary binary resources.
- Complete disassembly or decompilation dumps.
- Flashable firmware images or update packages.
- Camera backup data, serial numbers or device-specific personal information.
- Private Agent logs containing internal paths or credentials.
- Anything that circumvents device security or enables unsafe flashing.

Do not ask maintainers to host or redistribute such material. Public contributions should be authored summaries, original tooling, synthetic fixtures and reproducible methodology.

## 8. How to avoid duplicating existing research

- Consult the route register and roadmap before proposing work.
- Avoid broad rescans of the corpus for topics already established as external or blocked (for example model-plugin consumers, RAW payload producer, HFR symbols, encoder internals).
- Reuse existing authoritative inventories and validation records; do not regenerate census tables or re-run old milestone validations without a concrete contradiction or new hypothesis.
- If you believe a completed route is wrong, submit a focused contradiction with evidence rather than a duplicate full report.

## 9. Licensing and legal

By contributing, you confirm you have the right to share your original code and text and that it does not contain third-party proprietary material. Mention any license concerns for owner review. Maintainers do not provide legal conclusions; final publication decisions rest with the project owner.