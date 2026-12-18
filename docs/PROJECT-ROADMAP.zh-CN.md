# 项目路线图

[English](PROJECT-ROADMAP.md) | 简体中文

[![在爱发电支持本项目](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E6%94%AF%E6%8C%81%E6%9C%AC%E9%A1%B9%E7%9B%AE-946CE6?style=for-the-badge)](https://afdian.com/a/jiajun2160)

本路线图概述已完成、活跃、延期与受阻的研究路线及后续里程碑。状态标签：`COMPLETE`、`COMPLETE_WITH_LIMITATIONS`、`IN_PROGRESS`、`BLOCKED_EXTERNAL_DEPENDENCY`、`BLOCKED_EVIDENCE_GAP`、`DEFERRED`、`SUPERSEDED`、`DISPROVEN`、`NOT_STARTED`、`HISTORICALLY_REPORTED_SOURCE_INCOMPLETE`、`UNKNOWN`。

## 已完成路线

| 路线 | 结果 | 状态 |
|---|---|---|
| 固件基线、文件系统提取与库清单 | 已取得分区基线，建立用户态清单；部分历史辅助日志缺失 | `COMPLETE_WITH_LIMITATIONS` |
| 固件普查、ELF / PLT / Thumb 约定 | 已记录模块目录、函数边界、PLT 与调用约定 | `COMPLETE_WITH_LIMITATIONS` |
| 静态 / JPEG 控制路径 | 控制路径闭合至 DCF 接口；编码器主体在外部 | `COMPLETE_WITH_LIMITATIONS` |
| UXC type-8 格式与解析器 | 已在字节级重建格式，构建确定性解析器与测试 | `COMPLETE` |
| UXC 资源隔离编辑 | 副本隔离的等长替换；字节完全一致的回滚验证 | `COMPLETE` |
| 属性键语义更正 | 区分根流程类型 ID、单项选项值与选中子项值 | `COMPLETE` |
| 通用菜单处理器分发 | 334 项分发表、234 个处理器单例、233 个已解析目标、109 个直连后端处理器 | `COMPLETE_WITH_LIMITATIONS` |
| ModelExecute 请求传递 | 请求 / 事件 / ParamList / ModelManager 路径追踪至外部插件边界 | `COMPLETE` |
| 合成补丁实验 | 确定性的隔离副本编辑 / 验证 / 回滚实验，仅合成输入 | `COMPLETE` |
| BackupManager 写入 API 定义 | 已定位写入 / 读取 API 定义与辅助调用链 | `COMPLETE_WITH_LIMITATIONS` |
| 知识库与工具 | 证据台账、验证器、知识索引、领域技能 | `COMPLETE` |

## 活跃工作

在图集生成时，官方研究引擎显示**没有就绪或正在执行的研究任务**；最近完成的里程碑是 EX-35（`COMPLETE_WITH_LIMITATIONS`）。168 小时的父级研究窗口形式上仍开放，但当前没有新任务在执行。**EX-36 仅为提议，尚未开始（`NOT_STARTED`）。**

## 受阻工作

| 路线 | 精确阻断原因 |
|---|---|
| AFDriveSpeed 与 AELWShutter 相机侧行为 | `modelStillRec.so` 及相关 `model*.so` 插件不在已批准语料中（`BLOCKED_EXTERNAL_DEPENDENCY`） |
| 其他 ModelExecute 参数消费方 | 外部模型插件缺失（`BLOCKED_EXTERNAL_DEPENDENCY`） |
| C11 GridLine 渲染器 | `modelGridLine.so` 缺失（`BLOCKED_EXTERNAL_DEPENDENCY`） |
| PAL / NTSC 候选执行 | `appFw.so` 缺失（`BLOCKED_EXTERNAL_DEPENDENCY`） |
| RAW 载荷生产者 / 填充者 | 外部 DMM 配置、`/system/av-cam.bin`、LIRO 消费方缺失；暂停（`DEFERRED`） |
| 菜单创建消费方 / 运行时输入循环 | 根指针数组在语料中没有读取方（`BLOCKED_EVIDENCE_GAP`） |
| UXC 语言选择与精确控件解析器 | 精确边界未定位（`BLOCKED_EVIDENCE_GAP`） |
| HFR 后端设置 ID 与属性语义 | 消费方在外部；属性身份未知（`BLOCKED_EVIDENCE_GAP`） |
| 自动关机候选 | 没有菜单节点或能力证据（`BLOCKED_EVIDENCE_GAP`） |
| BackupManager 读取 / 恢复 / 默认生命周期 | 尚未重建（`NOT_STARTED` / 证据缺口） |

## 延期工作

因修改就绪度优先级重置而暂停：

- SD / MMC 主机时钟与七层 SD 写入路径（静态基线保留；运行时测量未授权）。
- RAW 像素载荷生产者搜索（身份 / 外部边界已保留）。
- 视频录制 / AVI 路径、传感器 / DSP / Liro / Beaune 引导边界、伽马 / LUT / 图像配置文件、启动 / 初始化 / 线程映射、AF / AE / AWB / 镜头机械包。

不要以同一已批准语料的宽范围扫描重启这些工作；只有在选定功能、更新路径或新的授权证据源提出需求时才重启。

## 后续里程碑

1. **EX-36 — 持久设置与 BackupManager 生命周期重建。** 重建写入 / 读取 / 默认 / 恢复语义与属性结构，梳理 29 个 BackupWrite-only 处理器中的 5–8 个并对候选排序。**仅为提议，尚未开始。**
2. **EX-37 — 语料内既有功能路径闭合。** 以字节级复核 29 个处理器，深入 3–5 个候选，尝试闭合一条完整的菜单 → 处理器 → 属性 → 读写 → 存储状态路径。以 EX-36 为前置条件。
3. **EX-38 — 首次真正的既有功能修改工程里程碑。** 只有在 EX-37 闭合一条设置生命周期后才启动：定义精确、带版本号的修改单元，并在隔离副本中用确定性补丁 / 回滚 / 哈希证据证明。不生成固件镜像、不刷机、不连接相机。

## 社区贡献机会

- 构建原创工具、确定性解析器、合成夹具与证据检查工具。
- 改进公开文档、架构图与候选排序方法。
- 在自己合法取得的材料上独立复现或批评公开方法学。
- 审查安全与发布分类，带证据提出更正。
- 帮助设计 UXC 工具、证据结构与静态分析配方的测试。

详见[开放研究任务](../OPEN-RESEARCH-TASKS.zh-CN.md)与[贡献指南](../CONTRIBUTING.zh-CN.md)。请勿上传专有固件、提取出的二进制、完整反汇编、相机备份、序列号或私有日志。赞助为自愿行为：[爱发电](https://afdian.com/a/jiajun2160)。
