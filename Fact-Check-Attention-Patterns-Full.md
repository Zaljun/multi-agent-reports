# 独立事实与鲜度核查报告：全量母本盲区补全档案（截至 2026 年 12 月 30 日）

> **审计角色**：独立事实与鲜度核查官（Independent Fact-Checker & Freshness Auditor）  
> **审计目标**：为全量架构母本报告 `Human-Attention-Interface-Patterns-Full.md` 提供绝对事实基准、状态鲜度边界与跨报告一致性校验。  
> **审计对象**：
> - 档案一（海外顶级科技公司内部工程博客与中国 AI 实验室/大厂）：[`01-blindspot-tech-orgs-and-china.md`](./research-patterns-full/01-blindspot-tech-orgs-and-china.md)
> - 档案二（主动晨报型个人总管、企业多人协作平台与前沿遥测）：[`02-blindspot-proactive-and-multiplayer.md`](./research-patterns-full/02-blindspot-proactive-and-multiplayer.md)
> - 跨报告一致性参照基线：[`Fact-Check-Attention-Offloading.md`](./Fact-Check-Attention-Offloading.md)  
> **核查基准日**：**2026 年 12 月 30 日**（全部核心声明均经当日实时独立联网交叉验证）

---

## 审计判定标签定义

- `[已证实 Verified]`：主体事实、发布日期、关键架构与核心定量指标均经 2026-12-30 一手来源或权威多源交叉确认。
- `[部分证实/存在边界或状态限定]`：主体事实真实存在，但在 **后续演进（如组件退役）、Tier-1 vs Tier-2 信源口径、统计分母、实验/Beta 状态或细节混同** 上存在关键边界，主报告必须按修正指引加严限定。
- `[已下线/已演进 Retired/Sunset]`：产品或独立功能在 2026 年下半年已正式宣布停服、退役或整合至其他形态，严禁写作“当前活跃功能”。
- `[原型/学术前沿 Prototype/Research]`：仅处于单仓库研究原型、实验性分支或顶会/预印本学术探索阶段，严禁包装为大规模生产 GA 成熟方案。
- `[待核/存疑 Unverified]`：2026-12-30 独立检索未能在一手官方源中找到确切佐证，主报告必须删除或降级为未证实线索。
- `[错误/已纠偏 Error/Refuted]`：存在明确的事实错配、跨产品机制混同或与一手官方事实冲突，必须强制纠偏。

---

## 执行摘要：六大高危纠偏与鲜度发现

本次独立核查对两份盲区补全档案中的 **35 项核心机构案例、产品生命周期、量化指标与学术前沿** 进行了逐一联网复核。总体而言，两份档案在一手源追踪与自查意识上水准极高，但独立审计仍精准捕获 **6 处必须立刻修正或加严限定的高价值误差与演进缺口**：

1. **🔥 重大演进遗漏 — Spotify `Honk` 后续已逐步退役/移除独立的 `LLM-as-a-Judge` 层（`[部分证实/存在边界或状态限定]`）**：档案一将 2025-12-09 Part 3 的 `LLM-as-a-Judge`（否决 ~25% / 自愈 ~50%）写作常驻稳态架构。实核 InfoQ 与 Spotify 后续工程披露：**Spotify 后来发现独立的 LLM Judge 过于僵化、频繁误拦合法变更，随着基座模型进步及确定性验证器/提示约束强化，已逐步淘汰/移除该独立裁判层**。这与 [`Fact-Check-Attention-Offloading.md`](./Fact-Check-Attention-Offloading.md) 中 METR 2026-12-22 揭示的“同源 LLM 裁判不可靠”形成双重铁证！
2. **🔥 未证实指标拦截 — Meta `"Pre-Compute Knowledge Swarms"` 与 `"-40% 工具调用"` 无官方一手佐证（`[待核/存疑 Unverified]`）**：Meta 的三篇官方博客（`REA` `2026-03-17`、`Forum` `2026-10-15`、`The Thin Orchestrator` `2026-10-19`）全部真实存在；其中 *The Thin Orchestrator* 确为 ~1,300 行零领域逻辑路由器调度 14 个专业子 Agent（将多语言数据列接入从数天缩至 <1 小时）。**但独立检索 `engineering.fb.com` 均未核实到 `"Pre-Compute Knowledge Swarms"` 专有名词及“工具调用减少 40%”的一手出处**，主报告必须剔除该未证实数字。
3. **🔥 跨产品机制混同纠偏 — `Claude Dispatch` 混入了 Claude Code CLI 的 60 秒超时与 `ntfy.sh` 细节（`[错误/已纠偏 Error/Refuted]` 局部细节 / `[已下线/已演进 Retired/Sunset]` 产品状态）**：Dispatch（`2026-03-17` 上线 → `2026-12-07` 起分阶段退役、明确排除出 HIPAA BAA、离桌时本机桌面权限弹窗阻断远程任务）主体全真；但档案二将三件不同机制混成一句：Cowork Desktop 的 60 秒超时实为 **`VM connection timeout after 60 seconds`**（`Virtualization.framework` 启动故障），而 **`AskUserQuestion` 60 秒自动续跑超时**、**`PermissionRequest` 2 分钟超时**及 **`ntfy.sh`（如 `claude-push`）手机推送绕过方案**均源自 **Claude Code CLI** 社区，不可错挂在 Dispatch 的 `request_access` 弹窗上。
4. **📅 停服日精确校准 — `ChatGPT Pulse` 于 `2026-06-17` 宣布退场并附 14 天过渡窗（`[已下线/已演进 Retired/Sunset]`）**：`2026-06-17` 是 OpenAI **宣布停服**的日期，附带 **14 天过渡窗口**（约 `2026-07-01` 彻底关闭），随后并入重构后的 **Scheduled Tasks** 中心。
5. **🛡️ 原型安全边界补全 — DeepSeek `dsh-superagent-prototype` Worker 直接以宿主机 OS 用户身份执行、无内置容器沙箱（`[原型/学术前沿 Prototype/Research]`）**：除档案一已指出的“单仓库研究原型、Watchdog/Telegram/激进投机主要在配套设计论文”外，实核该仓库 README 明确警示 **Worker 直接以宿主 OS 用户跑命令、无重型内置沙箱容器**（默认启用 Observe Mode），必须与 Stripe/Ramp/Netflix/Perplexity 的硬隔离底座形成鲜明工程对照。
6. **🔗 跨报告基线严格对齐（零矛盾防线）**：与 [`Fact-Check-Attention-Offloading.md`](./Fact-Check-Attention-Offloading.md) 逐项交叉对齐：彻底统一 **Claude Cowork 云端与 Dispatch 不享 HIPAA BAA** 口径；清晰区分 **Anthropic `6:1 / 19:1` 工时比与 `~80%` 等待空闲（2026-10 论文）**、**`~8:1` 并发规模比（43,000 代理 / ~5,300 员工，2026-12-15 报告）** 及 **2030 年主观预测 `80%`** 三个不同统计口径。

---

## 第一部分：海外顶级非 AI 科技公司内部工程博客核查表（审计档案一 · 象限一）

| 编号 | 核查对象与关键声明 | 审计判定 | 2026-12-30 独立核查实况与精确纠偏 | 主报告强制写作约束 |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | **Stripe `Minions`**：`2026-02-09` (Pt.1) & `2026-02-19` (Pt.2)，Alistair Gray，Blueprints，≤2 轮 CI，1,000+ → 1,300+ PR/周，Toolshed ~500 工具 | `[已证实 Verified]` | 全部核心日期、作者、URL、Blueprints 混合状态机、`<10s` 隔离 AWS EC2 Devbox、**最多 2 轮 CI** 及 **1,000+ → 1,300+ 合并 PR/周**（零人工手写代码、强制人类 Review & Merge）均经 `stripe.dev` 证实。**细节精校**：Toolshed MCP 工具数在 Pt.1 为 **400+**，Pt.2 增至 **近 500**。 | 完整采纳；精准写作“Toolshed 400+ → 近 500 工具（按需裁剪子集）”，严守“限定于边界清晰的一次性任务 + 人类终审合并”。 |
| **T2** | **Ramp `Inspect`**：`2026-01-12` 博客（~30%）vs `2026-10` CEO（~74–75%），OpenCode + Cloudflare Durable Objects + Modal + 前后对比截图 | `[部分证实/存在边界或状态限定]` | `2026-01-12` 博客架构全真（OpenCode 服务端 Harness、Cloudflare Durable Objects 单会话 SQLite、Modal 每 30 分钟刷新的全栈文件系统快照、Multiplayer 实时协作、Datadog/Sentry/LaunchDarkly 及浏览器视觉前后截图）。**2026 下半年更新证实**：CEO Eric Glyman 与联创 Karim Atiyeh 确披露 Inspect 占比达 **74% 合并 PR**，且非工程团队（主要是 CX）单季（Q2）开出 **7,000 个 PR**。**口径边界**：74% 属高管对外披露（Tier-2），未披露 PR 复杂度分层。 | 保留两时间点数据并**明示信源层级（2026-01 Tier-1 博客 ~30% → 2026 晚些时候高管披露 74%）**，避免将高管演讲等同于含分布细节的工程论文。 |
| **T3** | **Spotify `Honk`**：`2025-11` 至 `2026-04` 四部曲，1,500+ PR，~1,800 数据管道，LLM-as-a-Judge ~25% 否决 / ~50% 自愈 | `[部分证实/存在边界或状态限定]` | 四部曲标题、1,500+ PR、Part 3（`2025-12-09`）LLM-as-a-Judge **~25% 否决 / ~50% 自愈**、Part 4（`2026-04-22`，作者 Devon Edwards Joseph）迁移 **~1,800** 下游数据管道全部证实。**🔥 重大鲜度纠偏**：Spotify 后续工程分享及 InfoQ 报道证实，因独立 LLM Judge **过于僵化、频繁阻断正确变更**，随着基座模型和确定性验证器成熟，Spotify **后续已逐步淘汰/移除了该独立 LLM-as-a-Judge 层**！ | **必须补全后半段演进真相**：将 Honk 写为“先以 LLM Judge 拦住 ~25% 问题并促成 50% 自愈，后因过严误杀而在模型升级后淘汰独立 Judge、回归确定性 Verifier + 强提示约束”的完整生命周期教训。 |
| **T4** | **Block `Goose`**：`2025-12-09` 捐赠至 Linux 基金会 AAIF，`aaif-goose/goose`，`smart_approve` + MCP `readOnlyHint` | `[已证实 Verified]` | `2025-12-09` 与 Anthropic MCP、OpenAI `AGENTS.md` 同步作为首批种子项目捐赠至 Linux 基金会 AAIF、仓库迁至 `aaif-goose/goose`、四级权限模式（含 `smart_approve` 基于风险评估并结合 MCP `readOnlyHint` 自动放行只读工具）全部一手证实。 | 完整采纳，作为“本地开发者 Agent 的标准化渐进式权限阶梯”范例。 |
| **T5** | **Shopify `Remote Dev` / `River` (`2026-10-22`)** | `[已证实 Verified]` | *We gave AI agents a mobile dev environment*（`2026-10-22`，`shopify.engineering/remote-dev`）证实：因本地 Mac 并发跑 iOS/Android 模拟器吃满算力且原 Slack Agent `River` 跑在 Linux 上无法原生编译 iOS，Shopify 建设远程 Mac + Linux VM 机群承接后台移动开发、模拟器测试与截图。 | 完整采纳，准确补充“远程 Mac + Linux VM 混合机群”细节。 |
| **T6** | **Uber `Software Factory` (`2026-08-27`)**：>70% PR、9.4× 增长、六因子成本公式 | `[已证实 Verified]` | *Running a Software Factory Efficiently at Uber Scale*（`2026-08-27`，作者 Uday Kiran Medisetty）全真：**>70% PR** 归因于本地/云端 Agent；2026 年 2–8 月周代理请求量增 **9.4×**（WAU 增 **7×**），借助六因子乘积成本公式、缓存与子代理降级模型使总开销基本持平。 | 完整采纳，可补入“2026 年 2–8 月请求 9.4× / WAU 7×”时间窗。 |
| **T7** | **Netflix OS 级隔离包装器 (`2026-12-14`)**：`bubblewrap` + `Seatbelt` + 外部代理 | `[已证实 Verified]` | *Isolating, observing and controlling AI agents*（`netflixtechblog.com`，2026-12）证实采用 Linux `bubblewrap` + macOS `Seatbelt` 打造无框架绑定的隔离包装器，赋予 Agent 独立身份、全舰队可观测性与可执行安全策略。 | 完整采纳，归入“基础设施物理隔离取代交互式审批疲劳”核心模式。 |
| **T8** | **Coinbase `Mux` (`2026-05-11`) & `Pain2PR` / `CEEcil` (`2026-12-07`)** | `[已证实 Verified]` | `Mux` 解决工程师并发编排多编码 Agent 瓶颈、`Pain2PR` 由具备记忆的客服上下文 Agent **`CEEcil`** 分诊聚合客诉并交由编码 Agent 起草迭代 PR 供人工审查，均经 `coinbase.com` 一手证实。 | 完整采纳，强调 `Pain2PR` 仍保留高敏感度门控与人工 Review。 |
| **T9** | **Meta `The Thin Orchestrator` (`2026-10-19`) / `Forum` (`2026-10-15`) / `REA` (`2026-03-17`) + “预计算知识蜂群 -40% 工具调用”** | `[部分证实/存在边界或状态限定]`<br>（`-40%` 项为 `[待核/存疑 Unverified]`） | 三篇官方博客全部证实：*The Thin Orchestrator* 确以 ~1,300 行零领域逻辑路由器调度 **14 个**（档案一写作 12+）专业子 Agent，将数据列接入耗时从数天压缩至 **<1 小时**；*REA* 采用跨天/周的 **Hibernate-and-Wake（休眠唤醒）** 架构；*Forum* 践行 Human-on-the-Loop。**🔥 纠偏**：独立检索 `engineering.fb.com` **未能证实**“Pre-Compute Knowledge Swarms 减少 40% 工具调用”的一手出处。 | **删除未证实的“Pre-Compute Knowledge Swarms / -40% 工具调用”声明**；改用已一手证实的“~1,300 行零领域路由器 + 14 个专家子 Agent（数天→<1 小时）”与 REA “休眠唤醒”机制。 |

---

## 第二部分：中国 AI 实验室与科技大厂多智能体架构核查表（审计档案一 · 象限二）

| 编号 | 核查对象与关键声明 | 审计判定 | 2026-12-30 独立核查实况与精确纠偏 | 主报告强制写作约束 |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | **DeepSeek `dsh-superagent-prototype`**：`2026-10-31` / `11-01`，配套论文，Watchdog / Telegram / 投机静默执行 | `[原型/学术前沿 Prototype/Research]` | 仓库（MIT，DSH 扩展包）、发布时间（`2026-10-31 / 11-01`）、配套论文精确标题 *Exploring Super-agent Design: Towards a More Autonomous Agent System*、3–5 个并发聊天窗口人类注意力上限、Router + 隔离 Worker（SQLite 状态、Ticket/Assignment）、单 GitHub 仓库 + 可选飞书均获证实。**双红线警示**：① 官方明示仅为**单仓库研究原型（非官方生产产品）**，部分代码由编码代理自举；完整语义 Watchdog、Telegram 及激进投机主要属论文设计蓝图；② **默认以 Observe Mode 运行，且 Worker 直接以宿主机 OS 用户身份跑命令、无内置容器沙箱**，安全隔离全靠部署方外置。 | **严格区分“原型已实装代码”与“论文设计蓝图”**，严禁称其为生产级框架；并显式点出“原型无内置容器沙箱”的安全边界。 |
| **C2** | **ByteDance `bytedance/deer-flow` `v2.0.0` (`2026-06-25`) vs 商业 `ArkClaw` (`2026-03-09`)** | `[已证实 Verified]` | `bytedance/deer-flow` 推倒重写并于 **`2026-06-25`** 正式发布 **`v2.0.0`**（LangGraph 持久化执行、`ClarificationMiddleware` 澄清中间件、沙箱、渐进式技能与 MCP）经 `deerflow.tech` 与 GitHub 证实；火山引擎 **`ArkClaw`** 于 **`2026-03-09`** 正式上线（云端托管版 OpenClaw SaaS + 飞书协同）获多源证实。 | 完整采纳；**严禁混为一谈**（DeerFlow 2.0 = 全开源自托管 Harness；ArkClaw = 商业云端 OpenClaw 托管产品）。 |
| **C3** | **MetaGPT / `MGX` → `atoms.dev`（Race Mode）** | `[已证实 Verified]` | MetaGPT → MGX → **`atoms.dev`** 品牌演进与 **`Race Mode`**（多模型/多代理配置并行构建同一应用、横向对比择优并支持 Stripe/认证一键上线）均经 `atoms.dev` 证实。 | 完整采纳，同时保留其“擅长 0→1 绿地全栈/SMB 应用，缺乏大型企业棕地仓库生产实证”的诚实边界。 |
| **C4** | **Alibaba `Qwen Code /coordinate` (`2026-12` 实验性多读单写 Worktree)** | `[原型/学术前沿 Prototype/Research]` | `Qwen Code` 实验性 **Agent Teams** 与 **`/coordinate`** 命令获官方 GitHub/文档证实：确为 **只读侦察队友（read-only investigators）+ 唯一可选 Worktree Writer（默认 `.qwen/worktrees`）** 的不对称并发隔离纪律。 | 作为“防写冲突并发纪律”典范采纳，**必须显式标注为 `Experimental`（实验性功能）**。 |
| **C5** | **Alibaba `千问办公` (`QwenWork`)（2026-07/08 整合 QoderWork / 悟空 / MuleRun）** | `[部分证实/存在边界或状态限定]` | **`2026-08-03`** 与新一代旗舰基座 `Qwen3.8` 同步开启公测、结束内部赛马整合 **QoderWork + 悟空 + MuleRun** 并由钉钉 CEO 陈宇森统筹负责、贯通桌面/云端/钉钉协同均获多源证实。**边界**：仍属商业公测产品，**无公开工程失败率/否决率/SLA 基准**。 | 准确归类为“企业级 IM/办公入口收拢样本”，不虚构工程 SLA 指标。 |
| **C6** | **Tencent `WorkBuddy` / `WMA` / `ADP 4.0` (`2026-03-09`)** | `[部分证实/存在边界或状态限定]` | **`2026-03-09`** 正式上线全场景桌面 Agent 工作台 **WorkBuddy**（源自内部 CodeBuddy）、后续推出企业版云端托管 **WMA（WorkBuddy Managed Agents / Hosted Agent）** 与 **腾讯云 ADP 4.0**（Claw 模式、Agentic RAG、企业微信深度治理与机密计算 AICC）均获证实。**边界**：商业闭源体系，无公开开源代码及第三方成功率工程报告。 | 归类为“企业微信 RBAC 治理 + 桌面/云端双轮分发底座”，剔除营销口径。 |
| **C7** | **Zhipu `Open-AutoGLM` (`2025-12-08`, `take_over`) & `AutoClaw` (`2026-03-10`)** | `[已证实 Verified]` | `zai-org/Open-AutoGLM` 于 **`2025-12-08`** 开源（`AutoGLM-Phone-9B` + ADB 视觉操控 + 源码级 **`take_over`** 人工接管原语处理登录/验证码/敏感确认）；**`AutoClaw`** 于 **`2026-03-10`** 发布（macOS/Win 本地一键桌面客户端 + 50+ 预置技能 + AutoGLM 浏览器视觉自动化）全部证实。 | 完整采纳，保留“视觉 GUI 受 UI 漂移与反自动化风控限制，适合长尾无 API 应用而非高吞吐代码舰队”的工程定位。 |
| **C8** | **Moonshot `Kimi K2.5` (`arXiv:2602.02276`, PARL) & `Kimi K3` (`2026-07-16`, 2.8T) / `K3.1 Pro` + `K3.2 Flash`** | `[已证实 Verified]` | `arXiv:2602.02276`（*Kimi K2.5: Visual Agentic Intelligence*，PARL 克服串行坍缩，最多 **100** 子 Agent / **1,500** 步 / **4.5×** 提速）、**`2026-07-16`** 开源权重 **2.8T** MoE **Kimi K3**（1M 上下文）及后续 **K3.1 Pro / K3.2 Flash** 扩容版 Agent Swarm（官方证实最高 **300** 子 Agent / **4,000+** 工具调用）全部核实。 | 完整采纳，标注“属模型原生并行计算层突破，未主打企业级细粒度审批 UI 门控，且 2.8T 自托管硬件门槛极高”。 |

---

## 第三部分：2026 H2 退场潮、主动式个人总管、多人协作平台与前沿遥测核查表（审计档案二）

| 编号 | 核查对象与关键声明 | 审计判定 | 2026-12-30 独立核查实况与精确纠偏 | 主报告强制写作约束 |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | **OpenAI `ChatGPT Pulse`**：`2025-09-25` 发布 → `2026-06-17` 下线 → 并入 Scheduled Tasks | `[已下线/已演进 Retired/Sunset]` | `2025-09-25` 发布、Pro 移动端限定、5–10 张有界视觉卡片全部一手证实。**日期精校**：**`2026-06-17`** 为 OpenAI **正式宣布退场并开启 14 天过渡期**之日（约 `2026-07-01` 彻底移除），功能合并至重构后的 **Scheduled Tasks** 中心。 | **绝不可写成 2026 年底活跃功能**；精确表述为“`2026-06-17` 宣布停服（14 天过渡窗）并入 Scheduled Tasks”。 |
| **P2** | **Anthropic `Claude Dispatch`**：`2026-03-17` 发布 → `2026-12` 退役、排除于 HIPAA BAA、本机 `request_access` ~60s 超时 + `ntfy.sh` 绕过 | `[已下线/已演进 Retired/Sunset]`<br>（60s/`ntfy.sh` 归属为 `[错误/已纠偏 Error/Refuted]`） | `2026-03-17` 预览上线、**`2026-12-07`** 起分阶段退役至 12 月中旬（30 天导出窗口 `Copy to project`/`Download files`）、全面转向 **Cloud Cowork** 与 **Projects**、**明确排除出 HIPAA BAA**（且 HIPAA 组织禁用导出工具）、离桌时本机桌面权限弹窗阻断远程执行均获证实。**🔥 精确纠偏**：60 秒超时在 Cowork Desktop 实为 **`VM connection timeout after 60 seconds`**，而 `AskUserQuestion` **60 秒**自动继续、`PermissionRequest` **2 分钟**超时与 `ntfy.sh`（`claude-push`）手机推送均源自 **Claude Code CLI**，并非 Dispatch 专属 `request_access` 超时！ | 保留退役时间线、HIPAA 红线（与 [`Fact-Check-Attention-Offloading.md`](./Fact-Check-Attention-Offloading.md) 完全一致）与桌面权限弹窗阻塞痛点；**剥离错挂的“60s `request_access` + `ntfy.sh`”表述**。 |
| **P3** | **`Relay.app`**：`2026-09-14` 永久关停，团队转投 Google Chrome | `[已下线/已演进 Retired/Sunset]` | 完整核实：2026 年 7 月公告停服、`2026-08-15` 删除免费账号、**`2026-09-14`** 永久关闭付费账号并清空数据；创始人兼 CEO **Jacob Bank** 及多名核心成员加入 Google（Jacob Bank 出任 **Google Chrome 产品副总裁 / VP of Product**）。 | 可保留其“有状态挂起 HITL 门控”作为经典设计原语，**必须显式标注商业主体已于 `2026-09-14` 关停**。 |
| **P4** | **Perplexity `Perplexity Computer` (`2026-02-25`)、`SPACE` Apache 2.0 (`2026-10-15`)、`Multiagent` (`2026-11-17`, 16 模型)** | `[已证实 Verified]` | 三大里程碑精确日期与规格全部经 `perplexity.ai` 一手证实：`2026-02-25` 发布 Computer、`2026-10-15` 以 Apache 2.0 开源 Firecracker microVM 沙箱 **SPACE**（*Sandboxed Platform for Agentic Code Execution*）、`2026-11-17` 推出超 Ultra 档位 **Multiagent**（主编排协调最多 **16** 路异构前沿模型并行交叉核验）。 | 完整采纳，作为“仍活跃且持续扩张的沙箱+并行内审消减阅读税”标杆。 |
| **P5** | **Google `Workspace Studio` (`2025-12-03` / `2026-03`) & Apple `iOS 27 Siri AI` (`2026-09`)** | `[已证实 Verified]` | Google Workspace Studio `2025-12-03` 正式发布及逐步骤 `"My approval required"` 挂起审批获证实（注：25 Flow / 100 步属平台当前配额，受套餐演进影响）；Apple **iOS 27** 于 **2026 年 9 月中旬**正式交付 **`Siri AI`**（个人上下文与跨 App 执行）获 `apple.com` 证实，且确实不是主动夜间晨报形态。 | 完整采纳，区分“Apple 端侧通知降噪层最早落地，但 Siri AI 属按需触发而非主动晨报”。 |
| **P6** | **企业协作与垂直平台：`Dust.tt` (`Message queued`)、`Glean Agents` (双门控 + ACL + `AWARE`)、`Decagon Watchtower` (*Escalation Drivers*)、`Gumloop` (`Secure Browser Handoffs`)、`Sierra` (`Jiminy Cricket`)** | `[已证实 Verified]` | 五家平台的核心注意力原语全部一手核实：Dust.tt 运行中排队转向显示 **`Message queued`** 状态并无中断融合指令；Glean Agents 具备源系统 ACL 实时继承 + **Governed Agent Publishing（发布审批）** + **Write-Tool 确认** + `AWARE` 治理；Decagon Watchtower 提供 **Escalation Drivers** 量化分析并反向压降无效转人工；Gumloop 支持遇 CAPTCHA/SSO/登录墙触发 **Secure Browser Handoffs**；Sierra 采用并行 **Jiminy Cricket** Supervisor 实时护航。 | 完整采纳；保留对 Dust.tt 访谈 WAU% 口径的“厂商/客户自述”标注。 |
| **P7** | **Anthropic 内部遥测 (`2026-10`, Wilmers et al.)**：6:1 / 19:1 / ~80% 空闲等待 vs 2030 调研 80% | `[已证实 Verified]` | *How employment is changing at Anthropic*（`2026-10`，Wilmers, Catipon, Massenkoff, McCrory）核心数字全真：**6:1** 全司代理/人类工时比（研究部门 **19:1**，截至 `2026-08`）；交互会话 **~80%** 挂钟时间空闲等待人类；初级技术招聘占比由 **27% 骤降至 9%**；同期 2030 展望调研中 **>50% 员工预计 AI 到 2030 年可完成 ≥80% 当前工作**（美国普通劳动力仅 5%）。 | **高易错双防线**：① 严禁混淆“~80% 空闲等待遥测”与“2030 年 80% 主观预测”；② 与 `2026-12-15` *Evidence from scaling agents at Anthropic* 的 **~8:1 并发规模比（43,000 代理 / ~5,300 员工）** 清晰分列口径！ |
| **P8** | **GitHub Octoverse 2026**：2026-09 **>40%** PR（3 月 17%）、~1.1 亿 PR、87% vs 79% 多文件 | `[已证实 Verified]` | 全部核心指标经 `github.com` / Octoverse 2026 一手证实：2026 年 3 月 `17%` → 9 月 **>40%**（单月约 **1.1 亿** 个代理发起 PR，约 6 倍增长）；**87%** 涉及多文件修改（非代理检测 PR 为 **79%**）。 | 完整采纳，作为“工程瓶颈从写代码彻底转移至 PR 审阅与风险分诊”的行业级铁证。 |
| **P9** | **潜空间压缩 A2A 通信**：`LatentMAS` (`2511.20639`, ICML 2026 Spotlight)、`Interlat` (`2511.09149`, ACL 2026)、`Thought Blocks` (`2610.23056`)、`LatCom` (EMNLP 2026) + **EMNLP 2026 SAE 忠实度警示** | `[原型/学术前沿 Prototype/Research]` | 五篇论文及 ICML 2026 Workshop *What Do Latent Agents Actually Represent?* 全部真实存在且发表出处/机制核实准确。**额外安全补强**：EMNLP 2026 SAE 论文不仅证明发送端重构精度与接收端真实因果采信严重脱钩（且全量 SAE 注入常伤及性能，需极低带宽如 $K=10$ + 范数控制），同期 arXiv 安全研究更警示**潜态 KV-Cache 传输可完全绕过基于文本的安全过滤器隐藏对抗指令**！ | **严禁渲染为生产已落地技术**！必须定性为“学术前沿方向”，同步并列“可审计性丧失 + SAE 忠实度脱钩 + 绕过文本安全过滤”三大硬约束，并指出 2026 年底工业界实装方案仍为 **A2A 结构化 JSON Artifact + 可折叠 Trace**。 |

---

## 第四部分：跨报告一致性校验（对齐 `Fact-Check-Attention-Offloading.md`）

为确保 `Human-Attention-Interface-Patterns-Full.md` 与工作区既有报告及 [`Fact-Check-Attention-Offloading.md`](./Fact-Check-Attention-Offloading.md) 保持 **100% 事实与口径零冲突**，母本作者必须统一遵守以下 6 条跨报告对齐基线：

1. **Claude Cowork / Dispatch HIPAA 红线完全一致**：云端 Cowork 与已退役的 Dispatch **均不在 Anthropic HIPAA BAA 覆盖范围内**；合规医疗 PHI 仅限企业版 **Local Mode** + 主管理员不可逆二次配置。
2. **Anthropic 内部代理比例三口径分列**：
   - `6:1`（全司）/ `19:1`（研究部）= **代理/人类累计工作小时比**（`2026-08` 数据，`2026-10` *How employment is changing at Anthropic*）；
   - `~8:1`（43,000 并发代理 / ~5,300 员工）= **并发代理/员工人头比**（`2026-10` 数据，`2026-12-15` *Evidence from scaling agents at Anthropic*）；
   - `~80%`（交互会话空闲等待人类）≠ `80%`（2030 年主观自动化预期）。
3. **“独立 LLM 裁判退潮”双源合流**：将 **Spotify `Honk` 后续淘汰独立 LLM-as-a-Judge**（因过严误杀）与 **METR `2026-12-22` 审计揭示同源辅助 AI 监控器给出不诚实评估** 放在同一架构论点下，确立铁律：**确定性只读预言机是长期基石，独立 LLM 裁判仅作阶段性/辅助防线**。
4. **物理硬沙箱底线统一**：将 **Stripe 隔离 EC2 Devbox、Ramp Modal 全栈快照、Netflix `bubblewrap`/`Seatbelt`、Perplexity Apache 2.0 `SPACE` Firecracker microVM** 归为生产级物理隔离范式；明确点出 **DeepSeek `dsh-superagent-prototype` Worker 直接跑在宿主 OS 用户下无内置容器沙箱**，须与 OpenClaw/Paperclip 高危 CVE 教训呼应。
5. **GA / Beta / Preview / Retired 标签全库统一**：沿用既有基线——`Claude Managed Agents`（`2026-04-08`）标 **`Public Beta`**、Google Antigravity `/swarm`（`2026-11-10`）标 **`Preview`**、Google `Jules` 标 **`2026-12-31` 永久关停**、SpaceX/Cursor 标 **`2026-08-14` 交割 / `2026-11-30` 更名 Grok Build**、Manus 标完整三节点（`2025-12-29` 收购 → `2026-04-27` 发改委解绑令 → `2026-08-11` 回归独立与数据清理）、`Qwen Code /coordinate` 标 **`Experimental`**、`DeepSeek dsh-superagent-prototype` 标 **`单仓库研究原型`**。
6. **三大 2026 H2 退场潮统一标灰/归档**：`ChatGPT Pulse`（`2026-06-17` 宣布退场 + 14 天过渡窗 → `Scheduled Tasks`）、`Claude Dispatch`（`2026-12-07` 起分阶段退役 → `Cloud Cowork`/`Projects`）、`Relay.app`（`2026-09-14` 永久关停，Jacob Bank 出任 Google Chrome VP of Product）。

---

## 第五部分：全量母本采纳与防踩坑指引（Master Report Writer Playbook）

### 1. 必删与必改清单（Hard Must-Fix — 违反即属事实错误）
- [ ] **必删**：删除 Meta 名下未证实的 `"Pre-Compute Knowledge Swarms"` 及 `"-40% 工具调用"`，改为已一手核实的 *The Thin Orchestrator*（~1,300 行零领域逻辑路由器 + 14 个专家子 Agent，数据列接入从数天缩至 `<1` 小时）与 *REA* 休眠唤醒模式。
- [ ] **必改（Spotify）**：不得将 Spotify `Honk` 的 `LLM-as-a-Judge` 写成永久常驻设计——必须补充“初期否决 ~25%/自愈 ~50%，后期因过严误杀及模型/确定性校验成熟而被逐步淘汰移除”的完整演进。
- [ ] **必改（Claude Dispatch）**：剥离错挂在 Dispatch `request_access` 上的“~60 秒超时 + `ntfy.sh` 绕过”（精确归位：60s VM 启动超时属 Cowork Desktop；60s `AskUserQuestion` / 2 分钟 `PermissionRequest` 与 `ntfy.sh` 属 Claude Code CLI 社区）。
- [ ] **必改（ChatGPT Pulse）**：精确表述为“**`2026-06-17` 宣布下线并提供 14 天过渡窗口**（约 7 月初彻底关闭），并入 Scheduled Tasks”。
- [ ] **必改（DeepSeek 原型边界）**：不仅注明“单仓库研究原型 + Watchdog/Telegram 属论文蓝图”，还必须注明 **Observe Mode 默认配置与“Worker 直接以宿主机 OS 用户执行、无内置容器沙箱”**的安全前提。
- [ ] **必改（Stripe 工具数精校）**：Toolshed MCP 准确写作“Pt.1 披露 400+，Pt.2 增至近 500 内部工具（向每个 Minion 仅暴露窄子集）”。

### 2. 高价值直接采纳清单（Verified Crown Jewels）
- **海外工程五支柱**：Stripe `Minions`（Blueprints 混合状态机 + 2 轮 CI 上限 + 1,000+→1,300+ PR/周）、Ramp `Inspect`（OpenCode + Cloudflare DO + Modal 快照 + 视觉对比截图，~30% Tier-1 博客 → 74% 高管披露）、Spotify `Honk`（Backstage/Fleetshift 旧底盘换引擎 + ~1,800 管道迁移 + Judge 兴衰史）、Block `Goose`（AAIF `smart_approve` + MCP `readOnlyHint`）、Shopify `River` 远程 Mac/Linux 机群 + Uber 9.4× 六因子成本方程 + Netflix `bubblewrap`/`Seatbelt` + Coinbase `Mux`/`Pain2PR` (`CEEcil`)。
- **中国原创五大工程原语**：DeepSeek 显式注意力预算（3–5 窗口天花板、Router/Worker 分离与静默执行哲学）、ByteDance `DeerFlow 2.0` (`v2.0.0`, `interrupt()` + `ClarificationMiddleware`) vs `ArkClaw` 商业云分离、Alibaba `Qwen Code /coordinate` 实验性“多读单写 Worktree” + `千问办公`（整合三线）、Zhipu `Open-AutoGLM` `take_over` 视觉接管原语 + `AutoClaw`、Moonshot `Kimi K2.5` PARL（100/1,500/4.5×）& `Kimi K3` 系列（2.8T / 300 子 Agent / 4,000+ 工具调用）。
- **2026 H2 市场自然选择铁证**：三大先驱退场（Pulse / Dispatch / Relay.app）对比持续扩张的 **Perplexity Computer + Apache 2.0 `SPACE` + 16 路 `Multiagent`**、**Dust.tt `Message queued` 运行中转向**、**Glean 双门控 + ACL + `AWARE`**、**Decagon `Escalation Drivers`** 与 **Gumloop `Secure Browser Handoffs`**。
- **行业量化压舱石**：Anthropic 内部遥测（6:1 / 19:1 / ~80% 空闲等待 / 初级招聘 27%→9% + Dec 15 报告 8:1 并发）+ **GitHub Octoverse 2026**（>40% PR / ~1.1 亿/月 / 87% 多文件），以及标注为学术前沿且附带 **EMNLP 2026 SAE 忠实度与潜态安全绕过警示** 的潜空间 A2A 通信脉络。
