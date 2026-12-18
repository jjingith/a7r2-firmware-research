# Public Research Route Tree

[English](RESEARCH-ROUTE-TREE.md) | [简体中文](RESEARCH-ROUTE-TREE.zh-CN.md)

This diagram is a simplified, public-facing view of the project's research structure. It shows the nine major branches and their current status. It does not include internal route identifiers, addresses, private evidence references, or firmware content.

Status labels: `COMPLETE`, `COMPLETE_WITH_LIMITATIONS`, `IN_PROGRESS`, `BLOCKED_EXTERNAL_DEPENDENCY`, `BLOCKED_EVIDENCE_GAP`, `DEFERRED`, `NOT_STARTED`.

```mermaid
flowchart TD
    ROOT["Sony α7R II / ILCE-7RM2 — firmware 4.01<br/>Independent static reverse-engineering research"]

    ROOT --> A["A. Firmware Structure<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> B["B. Reverse Engineering Toolchain<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> C["C. Menu and UI Architecture<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> D["D. UXC Resource Engineering<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> E["E. ModelExecute and Backend Dispatch<br/>BLOCKED_EXTERNAL_DEPENDENCY"]
    ROOT --> F["F. Existing Feature Investigation<br/>BLOCKED_EXTERNAL_DEPENDENCY / EVIDENCE_GAP"]
    ROOT --> G["G. BackupManager and Persistent Settings<br/>IN_PROGRESS — read lifecycle NOT_STARTED"]
    ROOT --> H["H. Validation and Modification Engineering<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> I["I. Deferred Research<br/>DEFERRED"]

    A --> A1["Structure, libraries, ELF conventions<br/>COMPLETE_WITH_LIMITATIONS"]
    A --> A2["Update container and integrity picture<br/>COMPLETE_WITH_LIMITATIONS"]

    B --> B1["Deterministic analysis tools and validators<br/>COMPLETE"]
    B --> B2["Synthetic isolated patch lab<br/>COMPLETE"]

    C --> C1["Menu registration database<br/>COMPLETE_WITH_LIMITATIONS"]
    C --> C2["Property semantics and handler dispatch<br/>COMPLETE_WITH_LIMITATIONS"]
    C --> C3["Runtime menu consumer and input loop<br/>BLOCKED_EVIDENCE_GAP"]

    D --> D1["UXC type-8 byte-level format<br/>COMPLETE"]
    D --> D2["Parser and isolated reversible edit<br/>COMPLETE"]
    D --> D3["Runtime loader and label binding<br/>BLOCKED_EVIDENCE_GAP"]

    E --> E1["Request transport to event dispatch<br/>COMPLETE"]
    E --> E2["Camera-side model consumer<br/>BLOCKED_EXTERNAL_DEPENDENCY"]

    F --> F1["AF / AELW request paths<br/>BLOCKED_EXTERNAL_DEPENDENCY"]
    F --> F2["Other existing setting candidates<br/>BLOCKED_EVIDENCE_GAP"]
    F --> F3["First genuine feature modification<br/>NOT_STARTED"]

    G --> G1["Write API definitions and wrappers<br/>COMPLETE_WITH_LIMITATIONS"]
    G --> G2["Attribute mapping<br/>BLOCKED_EVIDENCE_GAP"]
    G --> G3["Read / restore / default lifecycle<br/>NOT_STARTED"]

    H --> H1["Isolated copy and rollback integrity<br/>COMPLETE"]
    H --> H2["Read-only safety rules and gates<br/>COMPLETE_WITH_LIMITATIONS"]
    H --> H3["Independent session and semantic audit<br/>COMPLETE_WITH_LIMITATIONS"]

    I --> I1["SD / clock line — DEFERRED"]
    I --> I2["RAW payload producer — DEFERRED"]
    I --> I3["Video, sensor/DSP, gamma, boot/init, optics — DEFERRED"]

    E1 --> F1
    E2 --> F3
    C2 --> E1
    D2 --> C1
    G1 --> G2
    G2 --> G3
    G3 --> F3
    C3 --> F2
    D3 --> F2
```

## Reading the graph

- **Completed** work means a static research question was answered with evidence; it does not mean a camera-validated modification exists.
- **Blocked external** means the necessary consumer or module is absent from the approved corpus, so the question cannot be closed from that corpus.
- **Blocked evidence gap** means the relevant edge or identifier was not located.
- **Deferred** work is intentionally paused by research priority, not proven impossible.
- The first genuine existing-feature modification remains `NOT_STARTED`.

For full detail, see [Research status](RESEARCH-STATUS.md) and [Project roadmap](PROJECT-ROADMAP.md). This graph is a public simplification of a 54-route internal register across 11 families; internal identifiers and evidence references are deliberately omitted.
