### 觉得有用？[去 GitHub 点个 Star](https://github.com/fan56/dsh-self-improve/stargazers) · 关注作者[小红书主页](https://xhslink.cn/o/Qf1iWPJZiM)

![功能预览](preview.zh.svg)

dsh 的自我改进回路：会话信号沉淀为教训（低风险自动生效）与技能草稿（人工审批后才装机），以 topics-memory 账本为输入。

## 亮点

- **默认 off = 零存在感。** `improveLoop: off`（默认）不注册任何监听器——宿主行为与插件不存在时逐字节一致。`shadow` 只旁听 + 落本地账本，不投喂；`on` 全通。`shadow` ↔ `on` 热切换。
- **装机永远人审。** `/improve-review` 是审批队列：show、approve、reject、draft、triggers。技能装机永远要人批——不存在自动装机路径，装机也绝不覆盖手写技能。
- **有节制的触发引擎。** 同一工具失败 7 天内重复 ≥3 次、且没有已生效教训覆盖才会起草稿。单次失败永不触发；每天最多 fire 一次。
- **安全是构造出来的。** 出网 LLM 请求全文先扫凭证，命中即断；对话原文不出进程；全链路 fail-open。
- **可选 LLM 裁判（默认关）。** jev 四门：该不该 fire、矛盾检测、草稿质量、90 天退役复审。后端留空 = 纯码路径，零远程调用。
- **打断即教训。** 打断并转向的时刻立即落一条 hint 教训（每会话 ≤3 条）。
- **纯本地。** 不依赖 GitHub；topics-memory 是可选 peer——缺了它降级为仅本地账本。

## 安装

要求 dsh >= 0.3.0-rc.1。复制一条命令。

Web：

```bash
dsh plugin --profile web add @aiwayds/dsh-self-improve
```

Desktop：

```bash
dsh plugin --profile desktop add @aiwayds/dsh-self-improve
```

装完重启 dsh。建议同 profile 安装 [`@aiwayds/dsh-topics-memory`](https://www.npmjs.com/package/@aiwayds/dsh-topics-memory)（>= 0.24.0）——教训账本输入。

## 开启

| 场景 | 做什么 |
|---|---|
| 设置页 | 在 `dsh-self-improve` 命名空间翻 `improveLoop`——先 `shadow` 观察，再 `on` 全通；shadow↔on 即时生效，从启动时 `off` 首次开启需重启一次 |
| `cordis.patch.yml` | 在 `dsh-self-improve` 条目加 `improveLoop: 'on'` |
| 日常使用 | `/improve-review` 审批队列 · `/improve-review triggers` 引擎视角 · `/improve-review draft` 手动起稿 |

完整配置参考：[简体中文](https://github.com/fan56/dsh-self-improve/blob/main/docs/configuration.zh.md) · [English](https://github.com/fan56/dsh-self-improve/blob/main/docs/configuration.md)
