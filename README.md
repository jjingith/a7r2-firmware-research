# Sony α7R II Firmware Reverse Engineering

[简体中文](README.zh-CN.md) | [English](README.md)

**Status:** Independent research project — in progress. **Not a custom-firmware release, not a flashing tool, and not a completed feature-unlock project.**

[![Public Research Preview 0.1](https://img.shields.io/badge/Research%20Preview-0.1-6c4cc3)](docs/PUBLICATION-RELEASE-NOTES.md)

[![在爱发电支持本项目](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E6%94%AF%E6%8C%81%E6%9C%AC%E9%A1%B9%E7%9B%AE-946CE6?style=for-the-badge)](https://afdian.com/a/jiajun2160)

### 中文简介

本项目是针对 **索尼 α7R II / ILCE-7RM2 固件 4.01** 的独立逆向研究，目前仍在进行中。它不是已完成的自制固件、不是刷机工具，也不是已证实可解锁相机功能的项目。研究以静态、只读方式理解固件架构、菜单系统、资源格式、事件分发与设置存储；**不提供可刷写或可启动固件**。完整中文说明见 [README.zh-CN.md](README.zh-CN.md)。

支持完全自愿：[爱发电](https://afdian.com/a/jiajun2160)（直达链接，非 GitHub 原生 Sponsor 按钮）。

## Short description

An independent, evidence-driven static reverse-engineering study of the Sony α7R II (ILCE-7RM2) firmware version 4.01. The project studies firmware architecture, menu and UI systems, resource formats, event dispatch, setting storage, and existing camera feature behavior using reproducible static analysis. It does not distribute Sony firmware or extracted proprietary binaries.

## Project goals

The long-term objective is to understand the firmware architecture well enough to investigate and eventually modify existing camera functionality safely. Intended engineering capabilities include:

1. Understanding firmware modules and their relationships.
2. Reconstructing the camera menu architecture.
3. Understanding menu registration and event dispatch.
4. Investigating existing hidden or inaccessible settings.
5. Mapping menu settings to their actual backend consumers.
6. Understanding parameter storage and persistence.
7. Modifying existing UI resources.
8. Investigating existing functional behavior and supported options.
9. Building repeatable, evidence-driven modification tools.
10. Establishing a safe engineering process for future isolated modification experiments.

## Current status

| Area | Status |
|---|---|
| Firmware structure and module inventory | Largely reconstructed; some historical baseline artifacts are missing |
| Menu/UI registration architecture | Substantially mapped; runtime consumer/input loop still unknown |
| UXC resource format and isolated editing | Format decoded; copy-isolated string edit and rollback verified offline |
| Property-key semantics | Corrected (process type, per-item option value, selected child value separated) |
| Generic menu handler dispatch | Mapping established (334-entry dispatch table, 234 handler singletons, 233 resolved targets, 109 direct-backend handlers) |
| ModelExecute request transport | Traced to an exact external model-plugin boundary |
| Existing feature behavior | Several request paths identified; camera-side consumers external or unknown |
| BackupManager and persistence | Write APIs located; read/restore/default lifecycle not yet reconstructed |
| Firmware modification | Isolated synthetic data/resource edits only; **no flashable image, no bootable firmware build, no device-validated modification** |

The latest completed milestone is **EX-35** (ModelExecute request transport and handler taxonomy, with AF/AELW request paths closed at the external model-plugin boundary), delivered with documented limitations. The research atlas recommends **EX-36: BackupManager and persistent-settings lifecycle reconstruction** as the next investment; it is proposed and **not started**. See [Research status](docs/RESEARCH-STATUS.md) and [Publication release notes](docs/PUBLICATION-RELEASE-NOTES.md).

## Major technical achievements

- Reconstructed a constructor-derived menu database: thousands of menu nodes and setting-property records, with stable hierarchy and root identities.
- Decoded the UXC type-8 string resource format at byte level and built a deterministic parser/editor with equal-length-only replacement, reversible patch records, and byte-identical rollback verification.
- Established that property keys serve distinct roles: root process-type ID, per-item option/value enum, and selected child value.
- Identified a generic menu procedure dispatch table, handler singletons, and a taxonomy of handlers containing direct backend calls.
- Traced `ParamList` and `requestModelExecute` request construction through event dispatch to `ModelManager`, and mapped `@Mxxx` model identifiers to external `model*.so` plugins.
- Established an exact external boundary: the model plugins are not present in the approved corpus, so the camera-side parameter consumer cannot be closed from that corpus alone.
- Located and disassembled the BackupManager write API definitions inside the approved corpus, opening an in-corpus path to setting-lifecycle research.
- Closed the still/JPEG control path to the DCF interface and established writer privacy; identified the encoder body as external.
- Built a synthetic isolated patch lab with deterministic edit/verify/rollback checks (synthetic only; not a firmware release).
- Established an independent-session and semantic-audit workflow that caught substantive mapping/count errors before publication.

Detailed, evidence-bounded summaries are in [Major discoveries](docs/MAJOR-DISCOVERIES.md).

## Research route overview

| Family | Focus | Current state |
|---|---|---|
| A | Firmware acquisition and structural understanding | Largely complete with documented limitations |
| B | Reverse-engineering toolchain | Tooling and validators complete; GPU acceleration optional and bounded |
| C | Menu and UI architecture | Substantially mapped; runtime consumer/input loop blocked by evidence gap |
| D | UXC resource engineering | Format and isolated edit complete; runtime resolver/language edge unknown |
| E | ModelExecute and backend dispatch | Transport complete to external plugin boundary; external dependent |
| F | Existing camera feature investigation | Request paths identified; camera-side consumers external or unknown; no functional unlock |
| G | BackupManager and persistent settings | Write APIs located; read/restore/default lifecycle not started; highest-priority next route |
| H | Safety, validation and modification engineering | Isolated lab and readiness gates established; no device/flash work |
| I | Deferred or independent branches | SD/clock line, RAW producer, video, sensor/DSP, gamma and subsystem packages paused |
| J | Image pipeline, RAW and storage | Control paths mapped; payload producer and encoder body external/bounded |
| K | Communication, IPC and system architecture | Transports, queues and message dictionary mapped; some owners unknown |

A simplified, status-labelled route graph is available in [Research route tree](docs/RESEARCH-ROUTE-TREE.md). There are 54 registered routes across 11 families: 9 `COMPLETE`, 22 `COMPLETE_WITH_LIMITATIONS`, 8 `BLOCKED_EXTERNAL_DEPENDENCY`, 6 `BLOCKED_EVIDENCE_GAP`, 7 `DEFERRED`, 2 `NOT_STARTED`.

## Current blockers

- **External model plugins:** `modelStillRec.so` and related `model*.so` files are absent from the approved corpus; AF/AELW camera-side behavior is unknown.
- **Evidence gaps:** menu creation consumer/input loop, UXC language-mode selection and resolver/widget binding, HFR backend setting ID, C11 renderer, Auto power-off node.
- **BackupManager lifecycle:** read/restore/default paths and attribute semantics are not yet reconstructed.
- **RAW producer and SD/clock:** explicitly paused; external config/firmware content is unavailable and runtime validation is outside static-only rules.
- **No runtime validation:** all static conclusions remain unverified on camera hardware by design.

## What the project has not achieved

The project is **not** a completed custom-firmware release. It has **not** demonstrated:

- a custom firmware that boots or flashes;
- a working firmware update package or image;
- unlocked or newly enabled hidden camera features;
- working autofocus, AELW or other functional modifications;
- a complete menu-to-consumer-to-storage path for an existing setting;
- any camera-validated firmware change;
- unrestricted firmware modification or bypass of update/security mechanisms.

## How to contribute

We welcome technically capable contributors. Start with [Open research tasks](OPEN-RESEARCH-TASKS.md), then read [Contributing](CONTRIBUTING.md). You can help with original tooling, deterministic parsers and test fixtures, evidence-format linting, public documentation, candidate-ranking methods, and reproducible static-analysis recipes on your own lawfully obtained materials. **Do not upload firmware, extracted binaries, complete disassembly, camera backups, serial numbers, credentials, or private logs.** Avoid duplicating completed routes listed in [Research status](docs/RESEARCH-STATUS.md). See also the [Project roadmap](docs/PROJECT-ROADMAP.md).

## Sponsorship

If you would like to support continuing research voluntarily, the project owner's verified canonical Afdian creator page is:

**https://afdian.com/a/jiajun2160**

The canonical URL was verified before publication; no unverified alias is used here. Voluntary support helps sustain research tooling, AI-assisted analysis, local computing resources, documentation, evidence validation, and community research infrastructure; it does not guarantee any research result. See [Sponsorship and transparency](docs/SPONSORSHIP-AND-TRANSPARENCY.md).

## Safety and legal disclaimer

This is an independent research project and is not affiliated with, endorsed by, or sponsored by Sony. “Sony”, “α7R II”, “ILCE-7RM2” and related marks belong to their respective owners. The project does not distribute Sony firmware images, extracted proprietary binaries, complete disassembly dumps, unlicensed proprietary resources, camera backup data, or flashable update packages. Research is static and read-only; it does not connect to cameras, execute firmware/target code, use flashing or update-shell tooling, mount firmware partitions, write to camera storage or SD cards, or create firmware images. Public documentation is a high-level research summary; it is not legal advice. Anyone considering modification experiments must independently assess legal, warranty, safety, and regulatory obligations.

## Licensing

No reuse license has been declared for this repository at this time. Public visibility does not grant a broad right to redistribute or reuse the materials. Research findings and documentation are published for review and discussion. A license decision remains an outstanding owner decision; code or assets with uncertain rights must not be merged. Contributions may be proposed through Issues and pull requests, subject to review.

## Public documentation links

- [Project roadmap](docs/PROJECT-ROADMAP.md) — completed, active, deferred, blocked work and next milestones.
- [Major discoveries](docs/MAJOR-DISCOVERIES.md) — evidence-backed technical discoveries.
- [Research status](docs/RESEARCH-STATUS.md) — explicit status labels by research area.
- [Contributing](CONTRIBUTING.md) — proposal, evidence, reproducibility and review process.
- [Open research tasks](OPEN-RESEARCH-TASKS.md) — independent tasks suitable for contributors.
- [Sponsorship and transparency](docs/SPONSORSHIP-AND-TRANSPARENCY.md) — voluntary support and transparency.
- [Research route tree](docs/RESEARCH-ROUTE-TREE.md) — simplified public Mermaid map of the 11 research families.
- [Publication release notes](docs/PUBLICATION-RELEASE-NOTES.md) — scope and boundaries of this first documentation release.

### 中文文档 / Chinese documentation

[简体中文 README](README.zh-CN.md) · [中文贡献指南](CONTRIBUTING.zh-CN.md) · [中文开放研究任务](OPEN-RESEARCH-TASKS.zh-CN.md) · [中文项目路线图](docs/PROJECT-ROADMAP.zh-CN.md) · [中文重大发现](docs/MAJOR-DISCOVERIES.zh-CN.md) · [中文研究状态](docs/RESEARCH-STATUS.zh-CN.md) · [中文研究路线树](docs/RESEARCH-ROUTE-TREE.zh-CN.md) · [中文赞助说明](docs/SPONSORSHIP-AND-TRANSPARENCY.zh-CN.md) · [术语表](docs/术语表.zh-CN.md)
