# dsh-self-improve 配置参考

`@aiwayds/dsh-self-improve` 的技术参考：设置键、门控语义、`/improve-review` 命令、触发引擎、jev 决策层、落盘文件与红线。以下事实以 `main` 分支源码为准（核对日期 2026-12-21，包版本 0.3.3）。

English version: [configuration.md](configuration.md)

## 设置命名空间

插件把配置投影到 `dsh-self-improve` 设置命名空间（与设置页、`cordis.patch.yml` 里的拼写一致）。**三个键，全部 volatile**——宿主把活跃引用交给插件，设置页改动原地换引用，绝大多数翻档在下一次 turn end 或命令调用时生效。

| 键 | 默认 | 语义 |
|---|---|---|
| `improveLoop` | `off` | 回路总闸：`off` \| `shadow` \| `on`。不是三个值之一的任何取值都降级为 `off`（写错只会收窄，绝不会放宽回路的触达范围）。 |
| `improveJevBackend` | `''` | jev 决策层后端。`''` = 增强层关（纯码路径）；`zen` = opencode-zen 免费档。 |
| `improveJevModel` | `''` | 钉死的判定模型 id。`''` 是哨兵，调用时解析后端默认（`zen` → `jev-1.13-free`）。 |

`cordis.patch.yml` 挂载示例（bundle patch 以稳定 id `dsh-self-improve` 注册插件）：

```yaml
- insert:
    - id: dsh-self-improve
      name: '@aiwayds/dsh-self-improve'
```

在该条目上设置键（如 `improveLoop: 'on'`）。

## 门控语义（`improveLoop`）

| 档位 | firehose 监听器 | 行动账 | 投喂 |
|---|---|---|---|
| `off`（默认） | **不注册**——宿主行为逐字节不变（守卫测试钉死） | — | — |
| `shadow` | 注册 | 每条信号一行 | **从不** |
| `on` | 注册 | 每条信号一行 + 每次投喂结果一行（accepted/duplicates/rejected） | `feedObservations(obs, { actor: 'dsh-self-improve' })`，每 turn/end 一批（绝不逐事件） |

- **启动时 `off` = 零守卫。** `apply()` 在注册任何 firehose 监听器、探测任何 peer、触碰任何文件之前就返回——守卫测试钉死「apply 后零监听器」。从启动时 `off` 状态开启回路必须重载 dsh；这是零监听器保证的代价。
- **热切换。** `shadow` ↔ `on` 在下一个事件生效（每个事件重读活跃闸值）。会话中途切**进** `off`：监听器保留但全惰性（逐事件重读闸值后直接退出）。
- **peer 降级。** topics-memory 是可选 peer。peer 缺失/不可加载是进程内一次性粘滞结果：采集照跑、投喂跳过、按 key 节流落一行 `feed-degraded`——没有重试风暴，也没有补投。
- **fail-open 硬编码**（无键）：回路所有 lane 异步、即发即忘、吞自己的错。投喂、账本或命令坏了最多损失遥测，不影响会话功能。

## `/improve-review` 命令参考

**所有档位**都注册（人发起面，只在被调用时行动）。`off` 档下队列恒空、起稿被拒（落账）、处置动作被拒。

| 命令 | 行为 |
|---|---|
| `/improve-review` | 队列列表：技能草稿 + peer hint 教训 + jev 退役复审建议（如有） |
| `/improve-review show <id>` | 全文 + 证据摘要（机器拼恒在；有条件时附 LLM 正反方各一句，按 id+digest 缓存） |
| `/improve-review approve <id>` | skill → 装机 `~/.dsh/skills/<name>/`；lesson → hint 升 established（固化前先过 jev 矛盾检测：只警示不拦截，人审优先） |
| `/improve-review reject <id>` | skill → 草稿归档 `.archived/`；lesson → removed；已装机但无草稿的 auto skill → 退役卸装（归档备份、可回滚；手写技能永不碰） |
| `/improve-review draft` | 手动起稿：近 7 天行动账信号 → `SKILL.md` 草稿（自验门，再过 jev 质量门）。手动起稿不经触发引擎，但其余门照过 |
| `/improve-review triggers` | 触发引擎干跑：当前候选 + 判定依据。只读，零落账 |

队列来源：技能草稿是 `~/.dsh/skills-drafts/<name>/SKILL.md` 里带 `source: auto-generated` 标记的（只有这些入队）；lesson hint 是对 peer bundle `topics/*.md` 的文件级直读（`type: lesson ∧ confidence: hint`——hint 只供审批展示，永不注入）。

## 触发引擎（什么时候学）

把重复痛点变成一张技能草稿，且非常节制：

- **聚类**：行动账 `tool-error` 信号按 `(toolName + errorCode)` 在 **7 天滑动窗**内聚类（`errorName` 兜底）。聚类成员 **≥3** 成为候选。
- **BL-3 合取**：候选 ∧（无相关 established lesson ∨ established lesson 仍复发）。「相关」= 聚类键与教训 triggers/title 的词面交集（ASCII 词 run + CJK run ≥2 字符）；「仍复发」= 窗口内存在晚于该教训账内批准时间的失败。
- **节奏**：扫描挂 turn/end，**每 session 每分钟 ≤1 次**（mtime 缓存的 roster 读；不是 LLM 热路径）。无候选的扫描零落账。
- **每日 fire 上限**：**≤1 次/天**。引擎先自查账本（当日 `trigger.fired` / `draft-created` 行），已花则记 `already-fired-today`，不再进草稿通道。
- **影子带**：`improveLoop=shadow` 下引擎照算，但行落 `wouldFire: true, fired: false`——不 fire、不产草稿、不调 LLM。
- **聚类清关**：只有引擎清关的 cluster 才能生成 cluster 草稿（未清关拒绝码 `cluster-not-cleared` 落账）；生成通道自身没有自动起稿能力。

### 打断对快速通道

`interruption-pair` 信号（你打断助手后紧跟转向）→ 立即产 hint 级教训，不等批量蒸馏（仅 gate `on`）：

- v1 最小实现 = **占位 hint**（`pending-refine`）：condition =「用户在 turn N 打断了助手」，action 待冷读提炼补全；对话原文绝不落任何账本。
- **每 session ≤3 条**（上限挡的是「生成」，不是「生效」）；hint 不参与注入——只为审批面存在。
- 旧版 peer 无 lesson 数据面时降级落账 `seam-unavailable`，其他 lane 不受影响。

## 技能草稿与装机

管线：证据（只有计数）→ LLM → 自验门 → secret gate → 每日上限 → jev 质量门 → 队列。

- **LLM 路由**：`glm-5.3-flash`，走 bigmodel coding endpoint，凭证 ref `ZAI_CODING_CN_API_KEY`。出网请求只带计数与草稿正文——绝无对话原文。
- **Secret gate**：出网请求全文先对本机凭证值与通用 token 形状扫描，命中即断不发送；响应落盘前再扫一道。
- **自验门**：frontmatter 可解析、name 是合法的宿主 kebab-case 技能名、`description`/`whenToUse`/正文齐备、证据指针存在。不过 → 永不入队。
- **每日草稿上限**：**≤1 张/天**（按账内 `draft-created` 行 + 草稿区扫描计数；超限拒绝落账）。
- **jev 质量门**（仅增强层开启时）：应答低于 0.10 的草稿永不入队（归档 `.archived/<name>-<stamp>-quality` + 落账）；调用失败则自验门结论即终局。
- **装机保护**：装机绝不覆盖已存在目录——同名冲突强制 `-auto` 后缀（frontmatter `name` 同步改写）；`-auto` 也存在则拒绝并提示合并。缺 `source: auto-generated` 标记的草稿拒绝装机。装机 = 复制 + 草稿移入 `.installed/<name>-<stamp>/` 作写前备份（回滚指针落账）。
- **驳回**：草稿归档 `.archived/`；lesson 置 `removed`。对已装机但无草稿的 auto skill，`reject` 执行退役卸装：装机目录整体移入 `.archived/<name>-<stamp>-uninstalled/`（可回滚）。手写技能永不碰。

## jev 决策层（可选，默认关）

[`@aiwayds/dsh-jev-core`](https://www.npmjs.com/package/@aiwayds/dsh-jev-core) 之上的类型化 fail-open 客户端。`improveJevBackend: ''`（默认）时整个增强层跳过：**零远程调用、零判定账行、纯码路径逐字节一致**（守卫钉死）。

- **后端**：opencode-zen 免费档——endpoint `https://opencode.ai/zen/v1/systemone`，model `jev-1.13-free`（`improveJevModel: ''` 哨兵在调用时解析到这里）。
- **凭据**：key 解析梯子 `JEV_ZEN_API_KEY` 环境变量 → macOS 钥匙串服务 `opencode-zen-inference`。值只进 Authorization 头——绝不打印、不落日志、不落账。
- **超时**：每次判定 15 秒。任何失败（无 key / 超时 / HTTP / 坏响应）= 该次判定 fallback band + 机器 outcome 码——绝不抛、绝不阻塞回路。
- **Band**：`adopt` ≥ 0.60 · `record` 0.10–0.60 · `fallback` 其余（或任何调用失败）。
- **24 小时复查窗**：同一目标的既有判定直接沿用、不重复问询（zen 故障不会每分钟刷一条 fallback 行）。

| 门 | 挂点 | 问什么 | adopt（≥0.60） | record（0.10–0.60） | fallback |
|---|---|---|---|---|---|
| ① 触发聚类 | 引擎 fire 前（增强层开且每日额度未花） | 「这 N 次失败是同一个问题吗」 | 放行 fire | 仍 fire（band 留账） | **不 fire**（防噪音优先；唯一一个调用失败也归入不 fire 的门） |
| ② 矛盾检测 | `/improve-review approve lesson:` 固化前 | 「与现有 established lessons 矛盾吗」 | 静默放行 | 警示行 + 放行 | 警示行 + 放行（人审优先，永不拦截） |
| ③ 草稿质量 | 自验门之后、入队之前 | 「质量够格进审批队列吗」 | 进队列 | 进队列（判定留账） | 应答 <0.10 → **不入队**；调用失败 → 自验结论即终局 |
| ④ 90 天退役复审 | 周期槽（每 session 一次） | 已装机 auto skill（frontmatter `created` ≥90 天，最老优先，每批 ≤10 条）：「仍有存在价值吗」 | 保留 | 保留 | 应答 <0.10 → 进队列标注「退役复审建议」（**绝不自动卸载**）；调用失败 → 不建议 |

人为裁决：进队列的退役建议由人处置——`reject skill:<名字>`（无草稿时）执行上文退役卸装；处置完成或出现新 adopt 行后建议自动出队。

### 审批证据摘要

`/improve-review show skill:<名字>` 在机器拼证据之上追加 LLM 正反方各一句（蒸馏 `glm-5.3-flash` 路由，`ZAI_CODING_CN_API_KEY`，15 秒超时，每句截 200 字）。缓存于 `meta/improve-summaries.jsonl`（id+内容 digest 为键）防重复调用；任何失败回退机器拼原文。该路由独立于 jev 层，不占其额度。

## 信号（采什么）

五条活跃信号，全部白名单形状（只特征，绝无原文）：

| # | 信号 | 缝 | 落盘特征 |
|---|---|---|---|
| 1 | `tool-error` | firehose `tool/call`（callId → 名）+ `tool/result` isError | toolName / errorName / errorCode / turn；`error.reason` 不落 |
| 2 | `turn-end-negative` | `turn/end` reason ∈ {error, max-tokens, aborted} | reason / errorCode / cancelKind / turn；message 不落 |
| 3 | `repeat-call` | 旁听宿主 `dsh-repeat-tool-reminder` 注入消息 | 从有界 summary 元数据解析 toolName × count；解析不了只计一次 |
| 4 | `interruption-pair` | aborted turn/end（或被打断的 assistant 消息）+ 下一条人类消息 | 只记发生 + turn 位置 + 触发标记 |
| 5 | `unused-injection` | 周期型（每 session ≤1 次，首个 turn end 触发；dsh-cron 友好） | peer usage 聚合（30 天窗）：hits ≥1 且 opens = 0 的 slug，按 hits 降序 ≤20 条 |

## 落盘文件

| 路径 | 内容 |
|---|---|
| `<bundle root>/meta/improve-actions.jsonl` | 行动账：信号行、投喂结果行、降级行、审批行（带回滚指针）、触发行、快速通道行。字段白名单的类型化字面量；超 **512 KB** 紧缩到最新四分之三；写失败静默。审批拒绝码即使 `off` 档也落账（人发起的拒绝计入，读面不计） |
| `<bundle root>/meta/improve-decisions.jsonl` | jev 判定账：`{ at, gate, ref, digest, probability?, band, outcome, latencyMs? }`——只有有界 ref id 与 digest，绝无被判定的原文 |
| `<bundle root>/meta/improve-summaries.jsonl` | 证据摘要缓存（`{ at, id, digest, pro, con }`） |
| `~/.dsh/skills-drafts/<name>/SKILL.md` | 草稿区（与手写技能隔离） |
| `~/.dsh/skills/<name>/` | 装机目标（绝不覆盖已存在目录） |
| `~/.dsh/skills-drafts/.installed/<name>-<戳>/`、`.archived/…` | 写前备份与归档（回滚指针在行动账里） |

bundle root 沿 topics-memory 的解析顺序：`$DSH_TOPICS_HOME` → `$DSH_HOME/topics` → `~/.dsh/topics`。

## 红线

1. 快道默认零远程调用；fail-open 硬编码（无键）。
2. secret gate 硬性：本机凭证 ref + 通用 token 形状，出网请求全文先扫，响应落盘前再扫。
3. 自动写资产恒可识别（`source: auto-generated` 机器钉）且可回滚（归档 + 卸载 + 回滚指针）。
4. 对话原文不出进程——只有字段白名单（tool/call 参数、user/assistant 正文、error 原因、reminder 内容一律不过进程边界；守卫测试用带原文的 mock 事件钉死）。
5. jev 判定账只存有界 id 与 digest，绝不存判定原文。

## 纯本地模式

回路的每一环都不依赖 GitHub：信号来自本机 firehose、教训/草稿落在本地 bundle 与目录、判定账在本地 `meta/`。GitHub 只出现在 topics-memory 的**可选**同步功能里——不配同步（或 onboard 选 local-only）就是彻底的纯本地。回归测试 `test/pure-local.test.mjs` 钉死本地全路径：观察 → 投喂 → hint 教训落库 → established。

另一台电脑的装机清单：

1. profile 装 `@aiwayds/dsh-topics-memory`（≥0.24.0）+ `@aiwayds/dsh-self-improve`（均 npm latest）。
2. profile `cordis.patch.yml` 加 `dsh-self-improve` 挂载条目，设 `improveLoop: 'on'`（`improveJevBackend` 可留空 = 纯码判定）。
3. 配好 topics-memory 的蒸馏模型路由（教训提炼用）；**不配** GitHub 同步。
4. zen 钥匙串凭据可选——没有则 jev 门 fail-open 退纯码，回路照跑。

注意：某台机器的 bundle 若**已**配同步，回路产出会随（私有）仓同步一起上去；要让那台机器的产出留在本地，用 `/topics onboard` 的 local-only 模式重置该 bundle。

## 依赖要求

- dsh peer 包 `>=0.3.0-rc.1 <0.4.0`（commands / session / settings / skill / tools / util-values），cordis `^4.0.2`，topics-memory `>=0.24.0`（可选），`@aiwayds/dsh-jev-core ^0.2.0`（随包发布）。
- Node `^24.22.3 || >=26.13.1`。
