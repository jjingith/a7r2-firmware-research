# 研究状态

[English](RESEARCH-STATUS.md) | 简体中文

[![在爱发电支持本项目](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E6%94%AF%E6%8C%81%E6%9C%AC%E9%A1%B9%E7%9B%AE-946CE6?style=for-the-badge)](https://afdian.com/a/jiajun2160)

**项目总体状态：** `IN_PROGRESS` — 架构重建已趋于成熟；既有功能的修改尚未实现，也未在硬件上验证。

状态词表限定为：`COMPLETE`、`COMPLETE_WITH_LIMITATIONS`、`IN_PROGRESS`、`BLOCKED_EXTERNAL_DEPENDENCY`、`BLOCKED_EVIDENCE_GAP`、`DEFERRED`、`SUPERSEDED`、`DISPROVEN`、`NOT_STARTED`、`HISTORICALLY_REPORTED_SOURCE_INCOMPLETE`、`UNKNOWN`。

## 当前状态

- **最近完成的里程碑：** EX-35，`COMPLETE_WITH_LIMITATIONS`。
- **活跃研究任务：** 图集审计时没有任务执行（提议中的 EX-36 为 `NOT_STARTED`）。
- **官方引擎快照：** 54 个任务完成，2 个受阻；314/314 条证据已验证；没有就绪 / 下一步任务。
- **修改边界：** 固件理解与隔离数据 / 资源修改已在离线环境验证；功能修改就绪度只是部分达成；实机验证过的固件修改**未实现**。

## 路线状态

| 路线 / 领域 | 状态 | 证据摘要 |
|---|---|---|
| 固件基线与文件系统清单 | `COMPLETE_WITH_LIMITATIONS` | 已记录镜像与哈希；7 个基线辅助日志缺失 |
| 固件普查、模块目录、PLT / Thumb 约定 | `COMPLETE_WITH_LIMITATIONS` | ELF / 库 / 函数边界清单；部分声明未定型 |
| 工具：ELF 工具、确定性验证器 | `COMPLETE` | 可复现的清单 / 哈希 / 验证运行 |
| GPU 分析基准 | `COMPLETE_WITH_LIMITATIONS` | 选定工作负载有加速；冷启动限制；未生产集成 |
| 合成补丁实验 | `COMPLETE` | 16/16 确定性合成测试；无真实固件镜像 |
| 菜单注册架构 | `COMPLETE_WITH_LIMITATIONS` | 数千节点 / 记录 / 根节点已映射；运行时消费方未知 |
| 菜单创建消费方 / 输入循环 | `BLOCKED_EVIDENCE_GAP` | 根指针数组没有语料内读取方；工厂调用方基本未解 |
| 通用处理器分发 | `COMPLETE_WITH_LIMITATIONS` | 334/234/233/109 普查；另 12 个样本仅抽查 |
| 属性键语义 | `COMPLETE` | 0x0E / 0x0F / 0x10 角色确立并用于重建 |
| UXC type-8 格式 | `COMPLETE` | 字节级格式重建；确定性测试 |
| UXC 解析 / 编辑工具 | `COMPLETE` | 通用工具，12/12 测试，副本隔离编辑与回滚 |
| UXC 隔离编辑 / 完整性 | `COMPLETE_WITH_LIMITATIONS` | 仅等长字符串替换；语言 / 解析器边缘未知 |
| UXC 运行时加载 / 语言选择 | `BLOCKED_EVIDENCE_GAP` | 只有部分加载链；未找到选择边缘 |
| 菜单描述符到 UXC 标签映射 | `BLOCKED_EVIDENCE_GAP` | 命名空间分离确立；精确控件绑定未知 |
| ModelExecute 请求传递 | `COMPLETE` | 请求 → 事件 → ParamList → ModelManager 路径确立并独立审计 |
| 模型注册 / 插件加载 | `COMPLETE_WITH_LIMITATIONS` | 计数依赖方法；插件缺失已确立 |
| 外部模型插件消费方 | `BLOCKED_EXTERNAL_DEPENDENCY` | `modelStillRec.so` 家族不在已批准语料中 |
| AF Drive Speed 处理器路径 | `BLOCKED_EXTERNAL_DEPENDENCY` | 请求已提交；后端未知；消费方在外部 |
| AELW Shutter 处理器路径 | `BLOCKED_EXTERNAL_DEPENDENCY` | 请求路径确立；消费方在外部 |
| HFR 后端设置识别 | `BLOCKED_EVIDENCE_GAP` | 处理器写入顺序已知；设置 ID / 属性语义未知 |
| C11 GridLine 渲染器 | `BLOCKED_EXTERNAL_DEPENDENCY` | `modelGridLine.so` 缺失 |
| PAL / NTSC 候选执行 | `BLOCKED_EXTERNAL_DEPENDENCY` | `appFw.so` 缺失 |
| 自动关机候选 | `BLOCKED_EVIDENCE_GAP` | 没有菜单节点 / 能力证据 |
| BackupManager 写入 API 定义 | `COMPLETE_WITH_LIMITATIONS` | 已定位边界与反汇编；语义未知 |
| BackupManager 属性映射 | `BLOCKED_EVIDENCE_GAP` | 属性结构与存储表示未知 |
| BackupManager 读取 / 恢复 / 默认生命周期 | `NOT_STARTED` | 优先级最高的下一路线（EX-36） |
| 静态 / JPEG 控制路径 | `COMPLETE_WITH_LIMITATIONS` | 闭合至 DCF 接口；编码器主体在外部 |
| RAW 句柄身份 / DMM / 流映射 | `COMPLETE_WITH_LIMITATIONS` | 句柄链已追踪；语料中未证明载荷填充 |
| RAW 生产者 / 载荷写入 | `DEFERRED` | 外部产物缺失；未证明静态写入 |
| SD / MMC 时钟与七层 SD 路径 | `DEFERRED` | 静态基线保留；因优先级重置暂停 |
| 视频 / AVI、传感器 / DSP / Liro / Beaune、伽马、启动 / 初始化、光学包 | `DEFERRED` | 不在当前关键路径 |
| 首次既有功能修改 | `NOT_STARTED` | 需要闭合的设置生命周期与隔离修改证明 |

## 不得包装成成就的未知项

- 任何具体菜单变更是否改变相机行为。
- 外部模型插件的行为（`modelStillRec.so`、`modelGridLine.so`、`appFw.so` 等）。
- BackupManager 精确存储格式、属性结构、默认值、恢复逻辑与持久化触发条件。
- 运行时菜单挂载、运行时输入循环、语言模式选择与控件绑定。
- RAW 像素载荷写入与编码器内部。
- 更高层更新签名 / 接受度，以及任何修改镜像的可启动性。
- 任何实机验证过的固件修改。

## 状态汇总

| 状态 | 路线数 |
|---|---:|
| `COMPLETE` | 9 |
| `COMPLETE_WITH_LIMITATIONS` | 22 |
| `BLOCKED_EXTERNAL_DEPENDENCY` | 8 |
| `BLOCKED_EVIDENCE_GAP` | 6 |
| `DEFERRED` | 7 |
| `NOT_STARTED` | 2 |

路线登记表包含跨 11 个研究家族的 54 条注册路线。EX-30 至 EX-35 里程碑各自作为交付任务为 `COMPLETE_WITH_LIMITATIONS`；该里程碑状态不代表底层研究问题已解决。

详见[项目路线图](PROJECT-ROADMAP.zh-CN.md)与[研究路线树](RESEARCH-ROUTE-TREE.zh-CN.md)。赞助为自愿行为：[爱发电](https://afdian.com/a/jiajun2160)。
