# 公开研究路线树

[English](RESEARCH-ROUTE-TREE.md) | 简体中文

[![在爱发电支持本项目](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E6%94%AF%E6%8C%81%E6%9C%AC%E9%A1%B9%E7%9B%AE-946CE6?style=for-the-badge)](https://afdian.com/a/jiajun2160)

本图是项目研究结构的简化公开视图，展示九个主要分支及其当前状态。不包含内部路线标识符、地址、私有证据引用或固件内容。

状态标签：`COMPLETE`、`COMPLETE_WITH_LIMITATIONS`、`IN_PROGRESS`、`BLOCKED_EXTERNAL_DEPENDENCY`、`BLOCKED_EVIDENCE_GAP`、`DEFERRED`、`NOT_STARTED`。

```mermaid
flowchart TD
    ROOT["索尼 α7R II / ILCE-7RM2 — 固件 4.01<br/>独立静态逆向研究"]

    ROOT --> A["A. 固件结构<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> B["B. 逆向工程工具链<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> C["C. 菜单与 UI 架构<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> D["D. UXC 资源工程<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> E["E. ModelExecute 与后端分发<br/>BLOCKED_EXTERNAL_DEPENDENCY"]
    ROOT --> F["F. 既有功能研究<br/>BLOCKED_EXTERNAL_DEPENDENCY / EVIDENCE_GAP"]
    ROOT --> G["G. BackupManager 与持久设置<br/>IN_PROGRESS — 读取生命周期 NOT_STARTED"]
    ROOT --> H["H. 验证与修改工程<br/>COMPLETE_WITH_LIMITATIONS"]
    ROOT --> I["I. 延期研究<br/>DEFERRED"]

    A --> A1["结构、库、ELF 约定<br/>COMPLETE_WITH_LIMITATIONS"]
    A --> A2["更新容器与完整性图景<br/>COMPLETE_WITH_LIMITATIONS"]

    B --> B1["确定性分析工具与验证器<br/>COMPLETE"]
    B --> B2["合成隔离补丁实验<br/>COMPLETE"]

    C --> C1["菜单注册数据库<br/>COMPLETE_WITH_LIMITATIONS"]
    C --> C2["属性语义与处理器分发<br/>COMPLETE_WITH_LIMITATIONS"]
    C --> C3["运行时菜单消费方与输入循环<br/>BLOCKED_EVIDENCE_GAP"]

    D --> D1["UXC type-8 字节级格式<br/>COMPLETE"]
    D --> D2["解析器与隔离可逆编辑<br/>COMPLETE"]
    D --> D3["运行时加载与标签绑定<br/>BLOCKED_EVIDENCE_GAP"]

    E --> E1["请求传递到事件分发<br/>COMPLETE"]
    E --> E2["相机侧模型消费方<br/>BLOCKED_EXTERNAL_DEPENDENCY"]

    F --> F1["AF / AELW 请求路径<br/>BLOCKED_EXTERNAL_DEPENDENCY"]
    F --> F2["其他既有设置候选<br/>BLOCKED_EVIDENCE_GAP"]
    F --> F3["首次真正的已有功能修改<br/>NOT_STARTED"]

    G --> G1["写入 API 定义与包装<br/>COMPLETE_WITH_LIMITATIONS"]
    G --> G2["属性映射<br/>BLOCKED_EVIDENCE_GAP"]
    G --> G3["读取 / 恢复 / 默认生命周期<br/>NOT_STARTED"]

    H --> H1["隔离副本与回滚完整性<br/>COMPLETE"]
    H --> H2["只读安全规则与门槛<br/>COMPLETE_WITH_LIMITATIONS"]
    H --> H3["独立会话与语义审计<br/>COMPLETE_WITH_LIMITATIONS"]

    I --> I1["SD / 时钟线路 — DEFERRED"]
    I --> I2["RAW 载荷生产者 — DEFERRED"]
    I --> I3["视频、传感器 / DSP、伽马、启动 / 初始化、光学 — DEFERRED"]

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

## 如何阅读本图

- **已完成**指某个静态研究问题在证据支撑下得到答案；不表示存在实机验证过的修改。
- **外部阻断**指必要消费方或模块不在已批准语料中，因此无法仅凭该语料闭合问题。
- **证据缺口**指相关边缘或标识符未被定位。
- **延期**指因研究优先级而有意暂停，不代表被证明不可能。
- 首次真正的既有功能修改仍为 `NOT_STARTED`。

完整细节见[研究状态](RESEARCH-STATUS.zh-CN.md)与[项目路线图](PROJECT-ROADMAP.zh-CN.md)。本图是对 54 条内部路线、11 个家族的公开简化；内部标识符与证据引用有意省略。
