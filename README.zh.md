<div align="center">

  # dsh-self-improve

  **[dsh](https://github.com/deepseek-ai/deepseek-harness) 的自我改进回路：会话信号沉淀为教训（低风险自动生效）与技能草稿（人工审批后才装机）——让助手从自己的错误里变好。**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-self-improve.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-self-improve)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | 简体中文
</div>

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-self-improve/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

## 亮点

- **两种学习产物，一个总闸。** 重复痛点变成技能草稿，用 `/improve-review` 审批后装机；低风险教训自动汇入 [topics-memory](https://github.com/fan56/dsh-topics-memory)。**技能装机永远要人审——不存在自动装机路径。**
- **默认 off = 零存在感。** `improveLoop: off`（默认）时插件不注册任何监听器——宿主行为与插件不存在时逐字节一致。`shadow` 只旁听 + 落本地账本，不投喂任何东西；`on` 全通。`shadow` ↔ `on` 热切换。
- **有节制的触发引擎。** 同一工具失败在 7 天内重复 ≥3 次、且没有已生效教训覆盖（或教训治不住）才会起一张技能草稿——单次坏体验永不触发，每天最多 fire 一次。
- **安全是构造出来的。** 每次出网 LLM 请求全文先扫凭证，命中即断不发送；对话原文不出进程（只落特征字段）；全链路 fail-open——回路炸了最多损失遥测，不影响你的会话。
- **可选 LLM 裁判，默认关闭。** jev 增强层提供四个判定门（该不该 fire、矛盾检测、草稿质量、90 天退役复审）。`improveJevBackend: ''`（默认）时纯码路径，零远程调用。
- **打断即教训。** 你打断助手并转向的那一刻，立即记一条 hint 教训（每会话 ≤3 条），纠正不会丢给下一批蒸馏。
- **自动资产可回滚。** 每张生成的技能都带机器钉的 `source: auto-generated` 标记，装机绝不覆盖手写技能，每次装机/驳回都留回滚备份。
- **纯本地设计。** 整个回路不依赖 GitHub；topics-memory 是可选 peer——缺了它回路照跑，只是不投喂。

## 安装

要求 **dsh >= 0.3.0-rc.1**（插件的 dsh peer 包针对 0.3.0 RC 线）与 Node `^24.22.3 || >=26.13.1`。按你的版本复制一条命令。

**Web**

```bash
dsh plugin --profile web add @aiwayds/dsh-self-improve
```

**Desktop**

```bash
dsh plugin --profile desktop add @aiwayds/dsh-self-improve
```

装完重启 dsh，用 `dsh --profile <你的 profile>` 启动。

建议同 profile 安装 [`@aiwayds/dsh-topics-memory`](https://www.npmjs.com/package/@aiwayds/dsh-topics-memory)（>= 0.24.0）——它的账本是回路的教训输入。缺 peer 时回路照常本地运行，只跳过投喂。

## 开启

| 场景 | 做什么 |
|---|---|
| 设置页 | 在 `dsh-self-improve` 命名空间里翻 `improveLoop`——先 `shadow` 观察，再 `on` 全通。`shadow` ↔ `on` 即时生效；从启动时的 `off` 首次开启需要重启一次 dsh |
| `cordis.patch.yml` | 在 profile patch 的 `dsh-self-improve` 条目里加 `improveLoop: 'on'` |
| 推荐节奏 | `off` → `shadow`（看本地行动账）→ `on` |
| 日常使用 | `/improve-review` 看审批队列 · `/improve-review triggers` 看引擎在想什么 · `/improve-review draft` 手动起稿 |

## 更多细节

- **配置参考、命令、触发引擎、jev 四门、账本文件、红线与纯本地清单**——[简体中文](docs/configuration.zh.md) · [English](docs/configuration.md)
- **设置页**——插件向 `dsh-self-improve` 设置命名空间投影三个键（`improveLoop` / `improveJevBackend` / `improveJevModel`），全部 volatile，改完即热更。

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-self-improve/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

---

本项目基于 [Apache 2.0-NC 许可证](./LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
