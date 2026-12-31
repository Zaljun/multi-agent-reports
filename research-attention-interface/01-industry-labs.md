# 产业界与产品调研档案：多智能体/并行会话时代的「人类注意力节约接口」

> **调研范围**：2025年1月—2026年12月（以 2026 年 12 月末可核验的公开一手文档、官方博客、发布说明与公开论文/社区讨论为准）  
> **执笔角色**：`industry-lab`（Industry & Product Researcher）  
> **核验原则**：不盲抄工作区已有报告；所有关键发布日期、产品名称、机制与数字均通过实时检索核对。凡仅见于二手博客/摘要而未直接看到官方原始页全文的细节，均在文中显式标注。

---

## 1. 研究概要与核心结论

在 2025–2026 年间，AI 编程与通用智能体产品经历了一次结构性范式迁移：**产品重心从「同步对话窗（Chat Window）」全面转向「异步多会话/智能体集群指挥中心（Multi-Agent Command Center）」**。驱动这一迁移的根本矛盾并非模型生成速度不足，而是**人类注意力成为系统唯一稀缺资源**——当单个开发者能够同时启动 5–20 个后台会话或团队智能体时，传统的逐条审批弹窗、线性终端流、手动切换上下文和人工逐行 Code Review 迅速崩塌。

综合五大生态（Anthropic、OpenAI、Google、AI IDE/Coding Agent 创业厂商、企业/工作流平台）的一手设计，产业界实际落地了六类「注意力节约接口」机制：

1. **通知与升级路由**：从「同步弹窗打断」转向「异步收件箱（Inbox / Review Queue）」与「外部事件推送（Channels / Slack / Linear）」。
2. **抽象与压缩**：从「原始工具调用流」转向「结构化交付物（Artifacts / `walkthrough.md` / Spec 文档 / PR 摘要 / 自动压缩 Compaction）」。
3. **代理/元智能体层**：引入 Team Lead、Coordinator、Overseer、Devin Bots、Mission Control 等中间层，屏蔽底层 N 个执行工人的细节。
4. **权限与信任门控**：以模型分类器（如 Claude Code Auto Mode）和确定性生命周期钩子（Hooks）取代人工高频点击，缓解「审批疲劳（Approval Fatigue）」。
5. **触发器与异步集成**：将智能体嵌入现有工作原语（GitHub Issue/PR、Linear Ticket、Slack `@mention`、PagerDuty、Cron Automations），避免开辟孤立的新工作面。
6. **多会话空间拓扑**：在 Grid/侧边栏多窗格（Agents Window）、Hive View/共享看板（Swarm Board）、Inbox 收件箱、无限画布（Infinite Canvas）、跨设备遥控（Remote Control / Mobile）之间分层适配。

但公开实证与社区反馈同时揭示了严峻的**注意力守恒悖论**：产出增加往往只是把瓶颈从「写代码」转移到「审代码、修漂移、管预算」。Anthropic 官方工程博客实测用户对人工权限弹窗的接受率高达 **~93%**；Harvard 经济学工作论文（Chen & Stratton）追踪企业研发数据后发现 PR 审查与合并耗时上升约 **49%**，而最终交付软件产出无统计显著提升；多智能体独立上下文也带来了 **7x–10x 的 Token 乘数成本**与新的「保姆税（Babysitting Tax）」。

---

## 2. 产业界「注意力节约接口」六维分类法

### 2.1 通知与升级路由（Notification & Escalation Routing）
- **Push vs. Pull 切换**：早期 CLI 工具默认同步阻塞（push 弹窗强行中断）；2025–2026 年主流设计改为后台静默执行，完成后汇总至 **Inbox / Review Queue**（如 OpenAI Codex App Inbox、Google Antigravity Inbox、LangGraph Agent Inbox），让人类按自己的节奏 pull 处理。
- **跨通道双向路由**：将需要人工决策的事件通过 MCP / Webhook 推送到用户日常驻留的 IM（如 Claude Code Channels 支持 Telegram/Discord/iMessage、Slack Agentforce 审批卡片、n8n HITL via Slack/Telegram），并用 **Remote Control** 让手机端充当「远程舵盘」。
- **注意力预算（Attention Budget）的雏形**：虽然多数厂商尚未提供显式的「每小时最多打断 X 次」旋钮，但已普遍通过定时批处理（Automations / Cron）、静默后台运行（Cloud VMs / Orbs）和仅在 `interrupted` / `failed` 状态升级来变相控制打断频率。

### 2.2 抽象与压缩（Abstraction & Compression）
- **结构化交付物（Artifacts）**：Google Antigravity 把执行过程抽象为可独立审阅与导出的 `implementation_plan`、任务清单、Diff 分组和自动生成的 `walkthrough.md`（含摘要、变更链接、测试记录、截图/录屏验证结果）。
- **规格先行契约（Spec Artifacts）**：AWS Kiro 强制将需求拆解为 `requirements.md` / `bugfix.md` → `design.md` → `tasks.md`，人类只需在规划层与验收层介入，而非逐行盯执行。
- **上下文压缩（Compaction）**：Claude Code 引入 Micro-compaction（大输出落盘）、Auto/Idle Compaction 与手动 `/compact <focus>`；Codex Automations 只把周期任务的结果摘要回传主会话，防止主窗口上下文膨胀。
- **可视化/交互式微 UI**：通过 **MCP Apps（SEP-1865）**、**A2UI** 与 **AG-UI 1.0**，智能体不再吐出冗长 Markdown，而是输出交互卡片、表单、图表与可点击确认按钮。

### 2.3 代理/元智能体层（Proxy / Meta-Agent as Interface）
- **层级委派（Subagents）**：主会话派出轻量级子智能体，子智能体拥有独立上下文窗口，**只向主会话返回摘要**（Claude Code Subagents、Codex Subagents、Amp Librarian），直接替人类和主上下文过滤噪声。
- **对等团队 + 固定主管（Coordinator / Lead）**：Claude Code Agent Teams 由 Team Lead 协调多个独立上下文 Teammate；Google Antigravity `/swarm` 由 Coordinator 分发任务给具名 Worker 与 Verifier；Factory Missions 由 Overseer 智能体拆解长周期里程碑并调度 Worker Droids；Cognition Devin Bots 由上层目标型 Bot 统筹多个 Devin 实例跨会话维持状态。
- **跨厂商元指挥台**：GitHub Agent HQ / Mission Control 试图让人类在单一控制台内同时指挥 Copilot、Claude、Codex、Google、Cognition 等异构智能体。

### 2.4 权限与信任门控（Permission & Trust Gating）
- **分级权限模式**：Claude Code 提供 `default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions` 六档；OpenAI Agents SDK 提供 `needs_approval` + `RunState` 序列化暂停/恢复；Google ADK 提供 `RequestInput` 与 `require_confirmation`。
- **模型分类器替代人工点击**：Anthropic 的 Auto Mode 用两阶段 transcript classifier（剥离助手自我辩护文本以防提示注入）自动拦截危险动作、放行安全动作，实测误报率（FPR）仅 **0.4%**。
- **确定性规则与沙盒隔离**：通过 `PreToolUse` / `PostToolUse` Hooks（确定性脚本拦截/格式化）、Git Worktrees（防本地并发写入冲突）、云端 VM/容器沙盒（Codex Cloud、Cursor Cloud VMs、Amp Orbs、GitHub Actions runner、Manus VM）把风险控制在“爆破半径”内，减少人工逐条审计心理负担。
- **写操作前阻断（Pre-Write Blocking）**：LangGraph 与 n8n 的 HITL 设计均强调在真正产生外部副作用（发邮件、改 CRM、提单、合并代码）**之前**暂停挂起，并支持人工编辑参数（Edit Arguments）后继续。

### 2.5 触发器与异步集成（Trigger & Async Integration）
- **代码托管原语**：GitHub Issue 指派触发 Copilot Coding Agent → 自动建分支、跑测试、开 Draft PR；Cursor Bugbot 在 PR 创建/更新时自动审查。
- **协作/工单/告警原语**：Cursor Automations（2026-03-05）支持 Cron、Slack、Linear、GitHub PR 合并、PagerDuty 与自定义 Webhook；Linear Agent 支持 `Cmd+J` 或 `@Linear`；Devin 支持 Slack 指令（如 `!swe2`）、Auto-Triage 与 Linear/Jira 联动；Notion Custom Agents（2026-02-24）支持定时与数据库变更触发。

### 2.6 多会话空间拓扑（Multi-Session Topologies）
| 拓扑形态 | 代表产品 | 注意力设计逻辑 | 适用规模与短板 |
| --- | --- | --- | --- |
| **Thread Inbox / Review Queue（收件箱/审阅队列）** | OpenAI Codex App Inbox、Antigravity Inbox、LangGraph Agent Inbox | 将中断/完成任务转化为待办队列，支持异步批处理 | 适合 5–20 个独立异步任务；易堆积成「Review Backlog」 |
| **Mission Control / 侧边栏多窗格** | GitHub Mission Control / VS Code Agent Sessions、Cursor 3.0 Agents Window、Factory Mission Control | 统一列表显示本地/Worktree/Cloud/SSH 会话状态与实时干预 | 适合跨环境并行；窗口过多时状态扫描成本仍高 |
| **Shared Board / Hive View（共享看板）** | Google Antigravity `/swarm`（Board + Members）、Claude Code Agent Teams（共享任务表 + Mailbox） | 把协作依赖显式化为消息板与任务图，支持直接 `@worker` / `@verifier` 点名 | 适合强模块化拆解任务；跨文件耦合时协调噪声上升 |
| **桌面分屏/弹出窗口（Split Panes / Pop-out）** | Claude Code Desktop（2026-04-14 改版）、tmux/多窗格 | 物理空间并行映射，满足高强度实时监督 | 适合 2–4 个高风险紧耦合会话；超过 4 个易注意力撕裂 |
| **无限画布（Infinite Canvas）** | Replit Agent 4（2026-03-11） | 并行展示多个 UI/设计变体与功能流，以空间对比代替文字描述 | 适合视觉/原型探索；不适合深层后端审查 |
| **IM / 频道嵌入式（Multiplayer Chat）** | Slack + Agentforce、Claude Code Channels、Devin Slack 联动、Linear `@Linear` | 零新界面切换成本，以群聊线程为共享记忆与审批卡片容器 | 适合团队协同与轻量派单；高并发下易淹没于频道消息噪音 |
| **跨设备遥控/环境音式（Remote / Mobile）** | Claude Code Remote Control、GitHub Mobile Mission Control、Factory Mobile、Antigravity Mobile | 脱离桌面后用碎片时间做关键节点放行与方向微调 | 适合轻量批准/续跑；难以完成深度 Diff 审查 |

### 2.7 跨厂商核心机制全景矩阵

| 厂商 / 产品 | 通知/升级路由 | 抽象/压缩载体 | 代理/元智能体层 | 权限/信任门控 | 异步触发入口 | 主导空间拓扑 |
| --- | --- | --- | --- | --- | --- | --- |
| **Anthropic / Claude Code** | Channels (MCP推消息至活跃会话)、Remote Control | Subagent 摘要、Compaction (`/compact` / auto / micro) | Team Lead + Teammates (Agent Teams)；Subagents | 6档权限模式 + Auto Mode 分类器 + Hooks | `/loop`、Channels (TG/Discord/iMessage)、Agent SDK | CLI + Desktop 多窗格/弹出 + Mobile/Web 遥控 |
| **OpenAI / Codex App & Cloud** | Inbox / Review Queue | Thread Diff 聚合、Automations 摘要回传 | Root Agent + Subagents；Agents SDK Handoffs | Git Worktree、Cloud 沙盒、`needs_approval` + `RunState` | Automations (Cron)、Cloud 并行任务 | Command Center (Local / Worktree / Cloud 三态线程) |
| **Google / Antigravity** | Agent Manager Inbox | Artifacts（Plan/Task/Diff/`walkthrough.md`/录屏） | `/swarm` Coordinator + Workers + Verifier | ADK `RequestInput` / `require_confirmation` | 多工作区后台任务（吸收原 Jules） | Agent Manager + Swarm UI (Hive View / Board) + Mobile |
| **Cursor (→ Grok Build)** | PR Bugbot 评论、Automations 事件回传 | 多轮并行审查、Design Mode 可视化选择 | Composer 多智能体（最多 8 并发） | Cloud VM、Git Worktree、Bugbot 多路自动审校 | Cron、Slack、Linear、GitHub PR、PagerDuty、Webhook | Agents Window 统一侧边栏/网格 + IDE |
| **Cognition / Devin (+Windsurf)** | Slack/Linear/PR 异步通知 | Devin Wiki/Search、Devin Review、Interactive Planning | MultiDevin、Devin Bots（跨会话目标统筹） | 云端 VM 沙盒、IDE→Cloud 一键委派 | Slack (`!swe2`)、Auto-Triage、Linear/Jira、PR | Devin Desktop (原Windsurf) + Cloud IDE + Bots |
| **GitHub Copilot / Agent HQ** | PR/Issue 通知、Session Logs | Files changed + 判断依据（Rationale）聚合 | Mission Control 调度异构智能体（Claude/Codex/Copilot 等） | GitHub Actions 沙盒、CodeQL/Secret 扫描、自审 | Issue 指派、PR 评论、CLI↔Cloud 交接 | Mission Control + VS Code Agent Sessions + Mobile |
| **Factory / Droids** | 任务里程碑进度汇报 | Script Mode（减少回合碎片）、Missions 进度 | Overseer Agent + Worker Droids | CI/CD 集成、模型无关 Harness | CLI、Web、Jira/Linear、CI/CD | Mission Control 仪表盘 + Mobile |
| **Amp (原 Sourcegraph)** | 线程同步状态（`amp sync`） | Librarian 等专门子智能体摘要 | 异步 Threads + 子智能体 | 远程隔离 Orbs 沙盒 | `amp -ox` 后台任务 | 线程列表 + 远程 Orbs |
| **AWS Kiro** | 阶段门控确认 | Spec 三件套（`requirements`/`design`/`tasks`） | 多智能体并行执行 `tasks.md` | Property-based testing 确定性校验 | Spec 任务队列 | Spec 驱动 IDE |
| **Replit Agent 3 / 4** | 任务完成通知 | 无限画布设计变体、浏览器自测报告 | 并行子智能体（鉴权/DB/前端同步构建） | Plan/Build/Edit 模式 + 浏览器自动自测 | 后台长时任务（Agent 3 最长 200 分钟） | 无限画布 + 多应用集成工作区 |
| **Manus** | 定时任务与研究报告回传 | Wide Research 结构化研究报告 | 并行多智能体研究框架 | 隔离虚拟机 + 浏览器沙盒 | 定时监测与异步研究 | 虚拟电脑视图 + 产物面板 |
| **Linear / Notion / Slack** | Slack 交互式审批卡片、Issue/页面通知 | 线程摘要、数据库页面记忆 | 内部 Agent + External Agents (Claude/Cursor) | 数据库列级权限（Notion 3.8）、Flow 审批审计流 | `@Linear`、数据库变更/Cron、Slack `@mention` | Issue 列表 / 文档库 / 多人共享频道 |
| **LangGraph / n8n / Zapier** | Agent Inbox、Slack/TG 审批卡片 | 结构化 JSON 参数预览与原因说明 | 多节点图工作流 | `interrupt` + `Command(resume)`、写前阻断、编辑参数 | 事件流/Webhook/邮件/CRM 变更 | 专用审批收件箱 / 聊天卡片 |

---

## 3. 五大生态深度调研档案

### 3.1 Anthropic / Claude Code & Claude 生态

Anthropic 的设计哲学高度偏向「**可编程的控制平面 + 分类器替代人工点击 + 终端与桌面无缝延续**」。

1. **Agent Teams vs. Subagents**
   - **Subagents**：传统主从委派，在独立上下文窗口执行特定任务后，**仅把结果摘要回传主对话**，有效防止主窗口和人类视野被中间日志淹没。官方支持定义系统提示、专属工具权限与低成本模型（如 Haiku）。
   - **Agent Teams（Experimental）**：随 **Claude Opus 4.6** 于 **2026年2月5日** 作为研究预览推出（通过环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 启用）。包含一个固定的 Team Lead 和多个独立上下文窗口的 Teammates；Teammates 之间可通过 Mailbox **直接互发消息**并共享任务列表（`~/.claude/tasks/`）。
   - **官方明确记录的限制**（`https://code.claude.com/docs/en/agent-teams`）：
     - `/resume` 或 `/rewind` **无法自动恢复**进程内 teammates，恢复会话后 Lead 可能向已不存在的 teammate 发消息，需手动重建；
     - **禁止嵌套团队（No nested teams）**，teammate 不能再派生子团队；
     - **Lead 固定不可移交**，且每会话仅限一个团队；
     - 每个 teammate 均为独立实例并维护完整上下文窗口，**Token 消耗呈倍数激增**。

2. **Permission Modes 与 Auto Mode 工程实证**
   - 官方文档（`https://code.claude.com/docs/en/permission-modes`）定义六种模式：`default`（手动）、`acceptEdits`（自动放行编辑与基础文件命令）、`plan`（只读探索与规划）、`auto`（背景安全分类器评估）、`dontAsk`（非交互/CI 自动拒绝需提示动作）、`bypassPermissions`（仅限隔离容器）。支持会话中 `Shift + Tab` 切换。
   - **Auto Mode 时间线**：2026年3月24日进入 Team 计划研究预览（工程博客 *“How we built Claude Code auto mode: a safer way to skip permissions”* 发布于 **2026年3月25日**，`https://www.anthropic.com/engineering/how-we-built-claude-code-auto-mode`），5月扩展至 Pro 与 Sonnet 4.6，**2026年7月10日** 正式 GA。
   - **关键实测数据**：Anthropic 内部遥测显示，人工权限弹窗模式下用户接受了约 **93%** 的请求（另有资料引用至 97% 区间），「审批疲劳」导致安全检查形同虚设。Auto Mode 引入**两阶段 transcript classifier**（剥离模型自身的辩解文本，防止提示注入欺骗审批器）：在真实内部工具调用评估中，**误报率（FPR）低至 0.4%**，过度积极（overeager）动作漏报率为 **17%**，合成数据外泄（exfiltration）攻击漏报率为 **5.7%**。

3. **Hooks（确定性生命周期控制）**
   - 文档 `https://code.claude.com/docs/en/hooks`：支持在 `SessionStart` / `SessionEnd`、`UserPromptSubmit` / `Stop` / `StopFailure` / `Interrupt`、`PreToolUse` / `PostToolUse` 等节点自动触发 Shell 命令、HTTP、MCP 工具或 LLM prompt。与 `CLAUDE.md` 这类「软建议」不同，Hooks 是**确定性护栏**（如编辑后自动格式化、非零退出码硬阻断 `rm -rf`、完成时推送通知），将本需人类紧盯的规范检查下沉到运行时。

4. **Channels、Remote Control、Desktop 并行与 Compaction**
   - **Channels**：**2026年3月19日** 随 v2.1.80 推出研究预览（`https://code.claude.com/docs/en/channels`）。基于 MCP 服务器，允许 Telegram、Discord、iMessage 或 CI/Webhook **直接把外部事件推送进当前活跃的本地会话**，并支持双向回复（目前限定 Team/Enterprise，使用 Anthropic 自有鉴权，不支持 Bedrock/Vertex/Foundry）。
   - **Remote Control**：**2026年2月24–25日**（v2.1.51 附近）推出（`https://code.claude.com/docs/en/remote-control`）。计算与文件操作留在本地 PC，手机 App 或 `claude.ai/code` 作为远程控制窗口实时同步，支持在脱离桌面时监督与继续任务。
   - **Desktop 改版**：**2026年4月14日** 重大改版，强化多任务/并行会话、多窗格弹出（pop-out）与重新停靠、视觉 Diff 审查、内置浏览器/iOS 模拟器以及与 CLI `/resume` 的无缝切换。
   - **Compaction（压缩）**：结合 micro-compaction（大输出落盘）、auto/idle compaction 与手动 `/compact`（支持指定关注主题），延长长会话寿命同时抑制信息噪声。

5. **向非编程与托管扩展**
   - **Claude Cowork**：**2026年1月12日** 启动 macOS 研究预览，把 Claude Code 的自律工作流迁移给非技术知识工作者（本地文件夹、浏览器、文档整理与分析）；2026年9–10月逐步整合进主 Claude 应用。
   - **Claude Managed Agents**：**2026年4月8日** 发布（`https://www.anthropic.com/engineering/managed-agents`），托管沙盒、会话状态与错误恢复，使企业无需自建运行时即可部署长周期后台智能体。
   - **Claude Agent SDK**（原 Claude Code SDK）：提供 `max_budget_usd` 与回合上限等「钱包断路器（budget breakers）」。

---

### 3.2 OpenAI 生态

OpenAI 的核心主线是把 Codex 从「云端异步软件工程师」升级为「**面向并行线程与定时自动化的桌面指挥中心**」，并在 SDK 层标准化暂停/恢复式 HITL。

1. **Operator → ChatGPT Agent（通用异步浏览器/研究智能体）**
   - **Operator**：**2025年1月23日** 作为研究预览发布（基于 CUA 模型，云端浏览器视觉操作）。
   - **ChatGPT Agent**：**2025年7月17日** 正式发布（`https://openai.com/index/introducing-chatgpt-agent/`），整合 Operator 的网页操作与 Deep Research 的信息综合能力，取代独立 Operator 入口，通过 agent mode 执行多步异步任务。

2. **Codex Cloud 与 Codex Desktop App**
   - **Codex Cloud**：**2025年5月16日** 发布研究预览（`https://openai.com/index/introducing-codex/`），由 `codex-1` 驱动，在隔离云沙盒中并行处理修复、功能开发与 PR 生成；同年 6月3日向 ChatGPT Plus 开放。
   - **Codex Desktop App**：**2026年2月2日** 发布 macOS 版（`https://openai.com/index/introducing-the-codex-app/`），**2026年3月4日** 扩展至 Windows。定位为 *“command center for agents”*，核心注意力机制包括：
     - **Threads（三态执行单元）**：每个线程聚合任务对话、工具日志与 Diff，可在 **Local（本地目录）/ Worktree（隔离副本）/ Cloud（云端沙盒）** 间切换；
     - **内置 Git Worktrees**：原生为并发智能体分配独立工作树，避免同一仓库并行改写造成本地状态污染或合并灾难；
     - **Automations（智能定时任务）**：类似“AI 版 cron”，后台周期运行脆弱性扫描、CI 失败摘要、PR 分诊、周度检查等；为防上下文膨胀，仅把**执行摘要**回传主会话；
     - **Skills**：将团队规程、脚本与外部工具封装为可复用文件夹，减少重复向模型解释上下文；
     - **Inbox / Review Queue**：Automations 产出与后台任务完成结果统一进入中央审阅队列，人类以「监督者」身份批量审阅 Diff、发表行内评论或决定合并；
     - **Subagents（多智能体编排）**：父智能体可将并行子任务（代码库检索、文档分析、拆解规划）委派给定制角色的 subagents 并发执行。

3. **OpenAI Agents SDK 与异步 API 原语**
   - **Handoffs**：通过 `handoffs` 参数将对话控制权**整体移交**给专门智能体（如从分诊路由转给退款智能体），区别于“调用后返回”的普通 tool。
   - **HITL（`needs_approval` + `RunState`）**：敏感工具声明 `needs_approval` 后，运行时产生 interruption 并暂停，开发者可将执行现场序列化为 `RunState`；待人工批准/拒绝后，跨嵌套智能体与 handoff 链路无缝恢复。
   - **Async Tool Calling 与 `time_awareness`**：API 层支持 `async: true` 允许模型在慢速外部工具后台运行期间继续推理；实验性 `time_awareness` 定期注入截止时间上下文，引导智能体动态排出优先级。

---

### 3.3 Google 生态

Google 呈现出最鲜明的「**Artifact 优先 + Swarm 可视化共享板 + 协议化声明式 UI**」路线，并在 2026 年末完成了产品线收拢。

1. **Google Antigravity（1.0 → 2.0 → `/swarm`）**
   - **时间线**：**2025年11月18–20日** 公开预览（`https://antigravity.google/blog/introducing-google-antigravity`）；**2026年5月19日** 在 Google I/O 发布 **Antigravity 2.0**（`https://antigravity.google/blog/introducing-google-antigravity-2.0`），带来独立桌面端、CLI 与 SDK 扩展；**2026年11月10日** 随 **Gemini 4 Carbon** 发布 **`/swarm` 预览**（`https://antigravity.google/blog/gemini-4-carbon-and-swarm`）。
   - **Agent Manager & Inbox**：把单个线性对话拆解为跨工作区的并发会话项，在统一的 **Inbox** 看板中异步监控，隔离上下文并支持跨桌面、Web、Mobile、CLI 同步查看。
   - **Artifacts & Walkthroughs**：这是 Google 最具代表性的「注意力压缩」原语——智能体在规划、执行和验证节点生成结构化 Markdown 文档（如 `/plan` 实施计划、任务清单、按文件分组的 Diff、架构图、浏览器测试录屏），任务收尾时自动输出 **`walkthrough.md`**（含改动概要、带行号链接的变更清单、测试内容与验证命令结果/截图），可一键导出 PDF。
   - **Swarm UI（Hive View）**：`/swarm` 命令由 Coordinator 将可拆解任务分发给具名 Workers 与独立 Verifier，所有智能体在**共享消息板（Board）**协作。UI 提供 **Board** 与 **Members** 视图，实时展示依赖交接、成员状态与验证报告，并允许人类直接 `@verifier` 或特定 worker 定向纠偏。

2. **Jules（异步 PR 智能体）的兴衰与合并**
   - 2024年12月受邀测试 → **2025年5月20日** 公测 → **2025年8月6日** 正式发布。核心思路是后台异步完成仓库任务并直接开 PR。
   - **重大产品整合**：**2026年10月29日** Google 宣布关停 Jules（`jules.google` 公告），将其异步编程能力统一并入 **Antigravity** 生态；11月11日进入只读模式，定于 **2026年12月31日** 彻底停运。这一收拢表明，孤立的「云端 PR 机器人」若缺乏统一的本地/多智能体监督台，难以单独承载完整工作流。

3. **Google ADK 与 A2UI 协议**
   - **ADK（Agent Development Kit）**：在 1.14+ 与 ADK 2.0 演进中，用确定性的图节点级 **`RequestInput`** 与工具执行前 **`require_confirmation`** 取代过去脆弱的提示词确认或临时 `LongRunningFunctionTool`，实现可靠的异步签核暂停/恢复。
   - **A2UI（Agent-to-User Interface）**：**2025年12月15日** 宣布开源（随后在 12月21日发布技术指南）。核心理念是**安全声明式动态 UI**——智能体不直接下发可执行 HTML/JS，而是发送基于客户端预审组件目录的声明式 JSON，由 Web/移动端/桌面端/Google Chat 原生渲染成审批按钮、表单与对比卡片，将纯文本对话升级为低摩擦交互组件。

---

### 3.4 AI IDE 与 Coding Agent 创业厂商

1. **Cursor（→ SpaceX 收购 → Grok Build 更名）**
   - **产品演进**：
     - **2025年5月** 推出 Background Agents 测试版，**2025年6月4日** 随 Cursor 1.0 正式开放并同步上线 **Bugbot**（自动化 PR 审查代理，2026年4月强化 learned rules 与 MCP 支持）；同年 8月接入 Linear。
     - **2025年10月29日** 发布 **Cursor 2.0**，推出自研 **Composer** 模型与多智能体界面，支持最多 **8 个并发智能体**（依托 Git Worktrees 或远程云 VM）；Composer 2.5 于 2026年5月跟进。
     - **2026年3月5日** 发布 **Cursor Automations**（`https://cursor.com/blog/automations`），让云端常驻智能体按 Cron 或事件（Slack、Linear、GitHub PR 合并、PagerDuty、Webhook）自动触发，内置跨执行记忆与 MCP 调用。
     - **2026年4月2日** 发布 **Cursor 3.0**（代号 *Glass*，`https://cursor.com/blog/cursor-3`），推出 **Agents Window**，在统一侧边栏/网格中纳管本地、Worktree、Cloud 与远程 SSH 并发智能体，并加入可点选浏览器 UI 元素的 **Design Mode**。
   - **重大并购与更名**：**2026年8月** SpaceX 完成对 Cursor（Anysphere）约 600 亿美元全股票收购；**2026年11月30日** 正式整合至 **Grok Build** 品牌，原 Cursor 桌面端更名为 **Grok Build desktop app**，原终端工具为 **Grok Build TUI**（过渡期内仍保留 Anthropic/OpenAI 等第三方模型支持）。

2. **Cognition / Devin（及收购 Windsurf）**
   - **Devin 2.0**：**2025年4月3日** 发布，从纯聊天气泡转向 Agent-Native 云 IDE、起始 $20 灵活定价，加入 **Interactive Planning**、**Devin Search** 与 **Devin Wiki** 降低人类理解与纠偏成本。
   - **收购 Windsurf → Devin Desktop**：**2025年7月14日** 签署收购 Windsurf 协议（2025年12月完成交割），2026年中将 Windsurf 整合更名为 **Devin Desktop**，原 Cascade 演化为 **Devin Local**，实现「IDE 内规划 → 一键委派云端 Devin VM 执行」的本地/云端混合指挥台。
   - **Devin Review（2026年初）**：为应对团队在 Devin 产出增多后陷入审查瓶颈，专门推出辅助审阅能力。
   - **Devin Bots**：**2026年11月17日** 正式发布，从接受单次「任务」升级为持有长期「目标」、跨会话保持记忆并协调多个 Devin 的自主 Bot，同时结合 Slack 指令（如 `!swe2`）、Auto-Triage 与 Linear/Jira 深度自动化。

3. **GitHub Copilot Coding Agent / Agent HQ / Mission Control**
   - **Copilot Coding Agent**：**2025年5月19日** 预览，**2025年9月25日** GA（`https://github.blog/changelog/2025-09-25-copilot-coding-agent-is-now-generally-available/`）。将 Issue 指派给 Copilot 后，在 GitHub Actions 沙盒中异步建分支、编码、测试并开 Draft PR。2026年2月增加模型选择器、PR 前自审与 CodeQL/Secret 扫描、`.github/agents/` 自定义智能体与 CLI↔Cloud 交接。
   - **Agent HQ & Mission Control**：**2025年10月28–29日** 在 GitHub Universe 2025 发布（`https://github.blog/news-insights/company-news/introducing-agent-hq-any-agent-any-way-you-work/`）。主张**不发明新原语，把所有外部智能体（Claude、Codex、Google、Cognition、xAI 等）收纳进 Git/Issue/PR/Actions 体系**（2026年2月 Claude 与 Codex 进入公开预览）。**Mission Control** 与 **VS Code v1.106（2025年11月12日）新增的 Agent Sessions 视图** 支持并行跟踪、查看改动理由（Rationale）并在运行中通过评论实时纠偏（Real-time Steering）。

4. **垂直与新兴 Agent 平台**
   - **Factory（Droids / Missions / Mission Control）**：**2026年2月26日** 发布 **Missions** 与 **Mission Control**（`https://docs.factory.com/docs/features/missions/overview`），由 Overseer 协调 Worker Droids 处理多小时/多天的长任务并追踪里程碑；**2026年10月31日** 发布 **Droid 1.0**，主打 **Script Mode**（程序化批量工具调用，减少传统文字回合循环开销）。
   - **Amp（原 Sourcegraph 孵化后独立）**：**2026年6月30日** 推出 **Orbs**（远程云沙盒），支持 `amp -ox` 离机异步执行多智能体调研与实现，回电脑后 `amp sync` 同步；借助 Librarian 等子智能体处理大型代码库检索。
   - **AWS Kiro（Spec-Driven Development）**：**2025年7月14–15日** 公开预览，**2025年11月17日** GA。最具辨识度的注意力节约思路是**前置规格压缩**：先生成并由人类确认 `requirements.md`、`design.md`、`tasks.md`，再由多智能体并行执行任务列表，并辅以基于属性的测试（Property-based Testing）自动化验证意图一致性。
   - **Replit Agent 3 / 4**：**Agent 3（2025年9月10日）** 主打最长 **200 分钟**自治运行与实时浏览器自测；**Agent 4（2026年3月11日，`https://blog.replit.com/agent-4`）** 引入**无限画布（Infinite Canvas）**设计变体与并行子智能体（同时处理鉴权、数据库与前端后自动合流）。
   - **Manus（Wide Research）**：**2025年7月31日** 推出 **Wide Research**，面向深度研究场景派生大规模并行子智能体，在隔离虚拟机/浏览器环境中抓取分析并汇总为结构化报告，减少人类自行聚合多标签页信息的认知负载。

---

### 3.5 企业级协作、工作流与开放交互协议

1. **Linear Agent**：2025年末铺设 Agent API 与 Slack 分诊后，**2026年3月24–25日** 全量推出内置 **Linear Agent**（`Cmd+J` 或 `@Linear` 摘要线程、检索积压工单、把附件/截图转化为规范 Issue）。2026年6–10月扩展支持把 Claude Code、Cursor 等外部编程智能体作为一等团队成员接入工单会话。
2. **Notion Agents**：**Notion 3.0（2025年9月18日）** 重构为可持续运行 20 分钟以上、以页面/数据库为长期记忆的 Agents；**Custom Agents（2026年2月24日）** 引入基于日程与数据库变更的主动触发；**Notion 3.6（2026年7月1日）** 纳入 Claude/Cursor 等 External Agents 并排协作；**Notion 3.8（2026年10月13/19日）** 补充数据库列级权限控制与 MCP 跨应用记忆同步。
3. **Slack / Slackbot / Agentforce**：区分个人助理（Slackbot）、企业多步执行员工（Salesforce Agentforce）与第三方 MCP/自定义智能体。强调**「多人共享频道（Multiplayer Channels）」**：把多个专职智能体与人类拉进同一线程，借助 Flow Approvals + Slack 交互式卡片实现原位审批（含完整详情与回写 CRM 审计轨迹），避免在邮件/CRM/后台之间跳转。
4. **LangGraph Ambient Agents & Agent Inbox**：**2025年1月** LangChain 发布 *“Introducing Ambient Agents”*（`https://blog.langchain.dev/introducing-ambient-agents/`），正式提出将交互从同步聊天转向**事件驱动后台运行 + `agent-inbox` 异步中断收件箱**（`https://github.com/langchain-ai/agent-inbox`）。依赖 LangGraph 检查点与 `Command(resume=...)` 实现写操作前硬暂停、列表化聚合、参数编辑与批处理恢复。
5. **n8n & Zapier HITL**：
   - **n8n**（`https://docs.n8n.io/build/advanced-ai/ai-tools/human-in-the-loop/`）：支持为 AI Agent 节点下的单个工具开启 Human Review，暂停后把带审批/拒绝按钮的卡片发送至 Slack、Telegram 或内置聊天界面。
   - **Zapier**（`https://help.zapier.com/hc/en-us/articles/28842602735757-Request-approval-to-keep-your-workflow-running-with-Human-in-the-Loop`）：提供标准化 Approval Steps，但在复杂状态持久化、动态参数编辑与超时升级方面弹性弱于代码级图框架。
6. **三大新兴开放 UI / 交互协议（减少纯文本阅读摩擦）**
   - **MCP Apps（SEP-1865）**：**2025年11月21日** 由 Anthropic、OpenAI 核心维护者及 MCP-UI 作者联合提案（`https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp.md`），**2026年1月26日** 正式作为 MCP 扩展规范推出。允许 MCP 服务器通过 `ui://` URI 在沙盒 iframe 中直接向 AI 宿主渲染仪表盘、表单与图表。
   - **A2UI**：**2025年12月15日** Google 开源，声明式 JSON 组件目录渲染（规避直接注入可执行 HTML/JS 的安全风险），原生适配 Web/移动端/Google Chat。
   - **AG-UI（Agent–User Interaction Protocol）**：CopilotKit 于 **2025年5月** 首发，**2026年1月22日** 宣布原生支持 MCP Apps，**2026年9月17日** 达到 **1.0 稳定版**。定位为前后端之间的事件/状态传输协议，同步工具生命周期、用户输入与智能体状态。

---

## 4. 关键演进时间线（2025.01 – 2026.12）

| 日期 | 事件 / 里程碑 | 注意力接口意义 |
| --- | --- | --- |
| 2025-01 | LangChain *Introducing Ambient Agents* & `agent-inbox` | 正式提出“非聊天、事件驱动 + 中断收件箱”范式 |
| 2025-01-23 | OpenAI Operator 研究预览 | 异步视觉浏览器操作（CUA） |
| 2025-04-03 | Cognition Devin 2.0 | 云原生 Agent IDE + Interactive Planning/Wiki |
| 2025-05 | CopilotKit 首发 AG-UI 协议；Cursor Background Agents Beta | 交互事件传输协议化；本地→云端异步剥离 |
| 2025-05-16 | OpenAI Codex Cloud 研究预览 | 隔离云沙盒多任务并发 + PR 交付 |
| 2025-05-19 | GitHub Copilot Coding Agent 预览 | Issue 指派驱动的原生 Git 工作流异步代理 |
| 2025-06-04 | Cursor 1.0（Background Agents GA + Bugbot） | 自动 PR 审查成为上游过滤器 |
| 2025-07-14 | Cognition 签署收购 Windsurf 协议；AWS Kiro 公开预览（7/14–15） | IDE+Cloud 融合；Spec 驱动压缩前置意图 |
| 2025-07-17 | OpenAI ChatGPT Agent 发布 | 整合 Operator + Deep Research |
| 2025-07-31 | Manus Wide Research | 大规模并行研究与自动综合报告 |
| 2025-08-06 | Google Jules 正式出 Beta | 异步 PR 智能体独立形态高点 |
| 2025-09-10 | Replit Agent 3 | 200 分钟后台自治 + 浏览器自测闭环 |
| 2025-09-18 | Notion 3.0 Agents | 文档/数据库作为长期记忆的 20+ 分钟智能体 |
| 2025-09-25 | GitHub Copilot Coding Agent GA | 企业级 Actions 沙盒 PR 代理全面开放 |
| 2025-10-28 | GitHub Universe 2025：Agent HQ & Mission Control | 异构智能体统一控制台（VS Code Agent Sessions 11/12 跟进） |
| 2025-10-29 | Cursor 2.0（Composer & 最多 8 并发） | IDE 原生并行 Worktree/VM 多智能体 |
| 2025-11-17 | AWS Kiro GA | 规格契约开发进入生产阶段 |
| 2025-11-18 | Google Antigravity 公开预览 | Agent Manager + Inbox + Artifacts/`walkthrough.md` |
| 2025-11-21 | MCP Apps 提案（SEP-1865） | Anthropic & OpenAI 联手推动沙盒交互式工具 UI |
| 2025-12-15 | Google 开源 A2UI | 安全声明式 JSON 跨端动态 UI |
| 2026-01-12 | Anthropic Claude Cowork 研究预览 | Agentic 交互向非编程知识工作扩展 |
| 2026-01-26 | MCP Apps 扩展规范正式上线 | 交互式微应用落地 AI 宿主（AG-UI 1/22 支持） |
| 2026-02-02 | OpenAI Codex App (macOS)（3/4 登 Windows） | Command Center：Worktrees + Automations + Skills + Inbox |
| 2026-02-05 | Anthropic Claude Opus 4.6 + Claude Code Agent Teams | 对等上下文团队 + 共享任务板 + Mailbox |
| 2026-02-24 | Claude Code Remote Control (2/24–25)；Notion Custom Agents | 跨设备遥控会话；主动事件触发文档代理 |
| 2026-02-26 | Factory Missions & Mission Control | Overseer 统筹多小时/多天长任务 |
| 2026-03-05 | Cursor Automations | Cron/Slack/Linear/PR/PagerDuty 事件常驻云代理 |
| 2026-03-11 | Replit Agent 4 | 无限画布设计变体 + 并行子智能体合流 |
| 2026-03-19 | Claude Code Channels (v2.1.80) | 外部 IM/Webhook 直推活跃本地会话 |
| 2026-03-24 | Claude Code Auto Mode 预览（3/25 工程文；7/10 GA）；Linear Agent (3/24–25) | 分类器替代人工高频审批；工单内原生代理 |
| 2026-04-02 | Cursor 3.0 (*Glass*) Agents Window | 跨本地/Cloud/SSH 的统一并发管理窗口 |
| 2026-04-08 | Anthropic Claude Managed Agents | 托管云端长周期运行时 |
| 2026-04-14 | Claude Code Desktop 大改版 | 弹出窗格并行 + 视觉 Diff + CLI 续接 |
| 2026-05-19 | Google Antigravity 2.0 (I/O) | 独立桌面端 + CLI + SDK 拓展 |
| 2026-06-30 | Amp Orbs | 远程沙盒后台线程 (`amp -ox` / `amp sync`) |
| 2026-07-01 | Notion 3.6 External Agents | 外部编程智能体并入共享知识库看板 |
| 2026-08 | SpaceX 收购 Cursor (约 $60B 全股票) | 行业洗牌，独立 IDE 转向巨头生态 |
| 2026-09-17 | AG-UI 1.0 Stable | 智能体-前端状态同步协议定型 |
| 2026-10-13 | Notion 3.8（列级权限与 MCP 记忆） | 细粒度人类授权边界 |
| 2026-10-29 | Google 宣布关停 Jules（12/31 停运） | 独立云 PR 代理收拢进 Antigravity |
| 2026-10-31 | Factory Droid 1.0 | Script Mode 高密度工具调用减少循环噪音 |
| 2026-11-10 | Google Antigravity `/swarm` 预览 (Gemini 4 Carbon) | Hive View / Board 共享板多智能体协同与核验 |
| 2026-11-17 | Cognition Devin Bots | 跨会话目标持有型自主 Bot 团队 |
| 2026-11-30 | Cursor 桌面端更名为 Grok Build | 整合入 SpaceX Grok Build 生态 |

---

## 5. 公开局限性、用户吐槽与实证反例

与厂商发布会普遍营造的「一人指挥数十个智能体」愿景形成尖锐对比，2025–2026 年的公开实测、学术工作论文、官方文档限制和 HN/社区反馈暴露了五类深层矛盾：

### 5.1 审批疲劳与「安全剧场（Security Theater）」
- **Anthropic 一手遥测**：Claude Code 手动弹窗模式下用户接受率高达 **~93%**（部分材料称 93%–97%），审批本身退化为肌肉记忆点击。二手安全测试汇总还指出，长会话超过 50 次弹窗后人类对危险命令的捕获率从 ~17% 暴跌至 ~5%（*注：此“5%/50次”细节仅在二手摘要文章中出现，本档案建议 `@auditor` 或 `@academic-hci` 追查原始实验出处*）。
- **反向风险**：不少开发者直接滥用 `--dangerously-skip-permissions` 或自建粗糙代理脚本；而分类器方案（如 Auto Mode）虽把误报压至 0.4%，仍存在 **17% 过度积极动作漏报与 5.7% 合成外泄漏报**，意味着它只能降低而非消除风险。

### 5.2 审查瓶颈（Review Bottleneck）与 LGTM 陷阱
- **Harvard 经济学工作论文（Fiona Chen & James Stratton）**：*“Artificial Intelligence in the Firm: Bottlenecks in Software Production”* 基于工程分析平台 Jellyfish 追踪数百家企业研发数据，报告了极具杀伤力的实证结果：AI 编程智能体虽然推动代码量（+30% 至 +44% 口径随版本略有差异）与 PR 数量显著增长，但**平均 PR 审查与合并耗时上升 49%**，修改请求率接近翻倍，**最终完成交付的软件产出（如已解决 Jira 工单/上线功能）无统计显著提升**。
- **社区体感**：Reddit 与 HN 开发者普遍抱怨陷入 **“LGTM Trap”**——阅读看似整洁实则暗藏微妙行为偏差或过度防御性编程的 AI 代码，认知耗竭感远高于亲手编写；人们感觉自己变成了「给一堆初级程序员擦屁股的保姆」。

### 5.3 Token 乘数陷阱与失控循环
- **独立上下文的代价**：HN 讨论普遍指出，Agent Teams / 多智能体模式由于每个子实例都需重新装载系统提示与工具定义，**Token 消耗往往放大 7x–10x**。20 人团队在旗舰模型上高频并发可能迅速产生数千至数万美元月账单。
- **「Doom Loop（厄运循环）」**：开发者模糊派单 → 切标签页刷 HN → 回来发现理解跑偏 → 回滚重试，叠加 Pro/Max 5 小时速率上限被迅速打满，形成“跨厂商轮换额度”的畸形体验。
- **官方架构缺陷**：Claude Code Agent Teams 不支持 `/resume` 自动恢复队友、不支持嵌套团队、Lead 无法移交；失控的自动化脚本还存在无授权批量派生子任务烧穿账单的隐患。

### 5.4 PR 合并率幻觉与「保姆税（Teammate Tax）」
- **Devin 案例争议**：官方与公开报告宣称 Devin PR 合并率从早期约 **34%** 提升至 **67%+**。但多家第三方工程评估指出：**高合并率并不等于“无干预自治正确”**——它高度依赖人类在合并前做了多少“善后修补”（aftercare），掩盖了任务拆解、盯防跑偏（scope overreach）与回归验证的隐性管理成本。
- **能力边界**：业内普遍将当前并发云智能体归纳为「高级代码库理解 + 初级执行力」，在边界清晰的批量杂活（Renovate 依赖升级、SonarQube 漏洞修复、补单测）表现良好；一旦遇到需求模糊或跨模块架构演进，MultiDevin 等并发模式会成倍放大不可合并垃圾 PR。

### 5.5 体验割裂、沙盒权衡与平台动荡
- **沙盒 vs. 权限**：HN 对 OpenAI Codex 的常见批评是其严格沙盒在纯代码任务上很安全，但一旦任务涉及本地仓库以外的系统级环境操作，体验远不如 Claude Code 顺畅；此外也有开发者诟病 Electron/Web 封装与缺乏深度原生 OS 集成。
- **生态剧变带来的迁移损耗**：不到 18 个月内，行业出现 **Jules 关停并入 Antigravity**、**Windsurf 被收购并重塑为 Devin Desktop**、**Cursor 被 SpaceX 收购并更名为 Grok Build** 等剧烈整合，提示所谓“指挥中心界面”尚未收敛到稳定形态，团队需警惕平台锁定风险。

---

## 6. 核验说明与待补强缺口

1. **已直接核验的一手/核心信源**：Anthropic Engineering Blog（Auto Mode、Managed Agents）及 `code.claude.com` 文档路径、OpenAI 官方博客（Codex、ChatGPT Agent、Codex App）、Google Antigravity 博客与 `jules.google` 关停公告、GitHub Blog（Agent HQ、Copilot Coding Agent GA）、Cursor 官方博客（Automations、Cursor 3）、Factory 文档与发布、Replit Agent 4 博客、LangChain Ambient Agents / `agent-inbox`、n8n/Zapier HITL 文档、MCP Apps SEP-1865。
2. **仅由二手汇总或摘要交叉验证、建议审计官重点复核的项**：
   - 「人类超过 50 次权限弹窗后危险命令捕获率从 17% 降至 5%」这一具体对照数字（未直接核到原始论文/博客链接）；
   - 「Harvard 工作论文 Chen & Stratton」最新修订版的具体样本公司数与置信区间（本档案核验到论文标题、作者与 Jellyfish 数据及 49% 初版口径，建议查阅 `fion.ac` 原文核对最新数值）；
   - 「Agent Teams 消耗 7x–10x Token」属于 HN 社区经验区间而非统一基准测试；
   - SpaceX 收购 Cursor 估值约 $60B 与 Grok Build 更名（2026年8月/11月30日）已通过 `grok.com` 及主流科技媒体报道核验，但过渡期具体 UI 命名变更仍可能继续演进。
3. **本档案未覆盖、留给姐妹调研线程的部分**：独立开源工具（Claude Squad、Crystal、Vibe Kanban、VibeTunnel、OpenClaw 等）与一线博主长文（Steve Yegge Gas Town、Geoffrey Huntley Ralph Wiggum 等）由 `@eng-practice` 深入覆盖；HCI 经典理论与 CHI/UIST/arXiv 实验研究由 `@academic-hci` 负责。

---

## 7. 参考信源附录（Verified Primary Sources & URLs）

### Anthropic / Claude 生态
- Anthropic Engineering, *How we built Claude Code auto mode: a safer way to skip permissions* (2026-03-25): https://www.anthropic.com/engineering/how-we-built-claude-code-auto-mode
- Anthropic Engineering, *Claude Managed Agents* (2026-04-08): https://www.anthropic.com/engineering/managed-agents
- Claude Code Docs — Agent Teams: https://code.claude.com/docs/en/agent-teams
- Claude Code Docs — Channels: https://code.claude.com/docs/en/channels
- Claude Code Docs — Permission Modes: https://code.claude.com/docs/en/permission-modes
- Claude Code Docs — Remote Control: https://code.claude.com/docs/en/remote-control
- Claude Code Docs — Hooks: https://code.claude.com/docs/en/hooks
- 关键发布节点核验：Claude Cowork (2026-01-12)、Claude Opus 4.6 & Agent Teams (2026-02-05)、Remote Control v2.1.51 (2026-02-24/25)、Channels v2.1.80 (2026-03-19)、Desktop 大改版 (2026-04-14)、Auto Mode GA (2026-07-10)。

### OpenAI 生态
- OpenAI, *Introducing Codex* (2025-05-16): https://openai.com/index/introducing-codex/
- OpenAI, *Introducing ChatGPT agent* (2025-07-17): https://openai.com/index/introducing-chatgpt-agent/
- OpenAI, *Introducing the Codex app* (2026-02-02; Windows 2026-03-04): https://openai.com/index/introducing-the-codex-app/
- OpenAI Agents SDK — Handoffs & Human-in-the-Loop (`needs_approval` / `RunState`) 官方文档（`openai.github.io`）。
- 关键发布节点核验：Operator 研究预览 (2025-01-23)。

### Google 生态
- Google Antigravity, *Introducing Google Antigravity* (2025-11-18/20): https://antigravity.google/blog/introducing-google-antigravity
- Google Antigravity, *Introducing Google Antigravity 2.0* (2026-05-19): https://antigravity.google/blog/introducing-google-antigravity-2.0
- Google Antigravity, *Gemini 4 Carbon and `/swarm`* (2026-11-10): https://antigravity.google/blog/gemini-4-carbon-and-swarm
- Google Labs Jules 停运公告 (2026-10-29 宣布，11-11 只读，12-31 停运): https://jules.google/
- Google A2UI 项目（2025-12-15 发布）: https://a2ui.org/
- Google ADK 官方文档（`RequestInput` / `require_confirmation`）: https://adk.dev/

### AI IDE 与 Coding Agent 厂商
- Cursor, *Bugbot* (2025-06-04; 2026-04 增强): https://cursor.com/blog/bugbot
- Cursor, *Build agents that run automatically (Automations)* (2026-03-05): https://cursor.com/blog/automations
- Cursor, *Cursor 3 (Agents Window / Glass)* (2026-04-02): https://cursor.com/blog/cursor-3
- Cursor 2.0 / Composer & 8 并发 (2025-10-29)；SpaceX 收购 Cursor (2026-08) 与 Grok Build 更名 (2026-11-30，官方公告 `grok.com`)。
- GitHub Blog, *GitHub Copilot coding agent is now generally available* (2025-09-25): https://github.blog/changelog/2025-09-25-copilot-coding-agent-is-now-generally-available/
- GitHub Blog, *Introducing Agent HQ: Any agent, any way you work* (2025-10-28): https://github.blog/news-insights/company-news/introducing-agent-hq-any-agent-any-way-you-work/
- Cognition Devin 2.0 (2025-04-03)、Windsurf 收购协议 (2025-07-14；2025-12 交割)、Devin Bots (2026-11-17): https://cognition.com/ / https://devin.ai/
- Factory Missions & Mission Control (2026-02-26) / Droid 1.0 (2026-10-31): https://docs.factory.com/docs/features/missions/overview / https://factory.ai/
- Amp Orbs (2026-06-30): https://ampcode.com/
- AWS Kiro (2025-07-14/15 预览；2025-11-17 GA): https://kiro.dev/
- Replit Agent 4 (2026-03-11; Agent 3: 2025-09-10): https://blog.replit.com/agent-4
- Manus Wide Research (2025-07-31): https://manus.im/

### 企业平台、工作流与开放 UI 协议
- LangChain, *Introducing Ambient Agents* (2025-01): https://blog.langchain.dev/introducing-ambient-agents/
- LangChain `agent-inbox` 开源仓库: https://github.com/langchain-ai/agent-inbox
- n8n Docs — *Human-in-the-loop for tools*: https://docs.n8n.io/build/advanced-ai/ai-tools/human-in-the-loop/
- Zapier Help Center — *Request approval to keep your workflow running with Human in the Loop*: https://help.zapier.com/hc/en-us/articles/28842602735757-Request-approval-to-keep-your-workflow-running-with-Human-in-the-Loop
- Model Context Protocol, *SEP-1865: MCP Apps — Interactive User Interfaces for MCP* (2025-11-21 提案，2026-01-26 发布): https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp.md
- AG-UI Protocol（2025-05 首发，2026-01-22 支持 MCP Apps，2026-09-17 发布 1.0 稳定版，CopilotKit）。
- Linear Agent (2026-03-24/25) & Notion 3.0 (2025-09-18) / Custom Agents (2026-02-24) / 3.6 External Agents (2026-07-01) / 3.8 (2026-10-13/19)。
- Slack / Salesforce Agentforce 多智能体频道与 Flow Approvals。

### 实证研究与反例信源
- Fiona Chen & James Stratton (Harvard University), *Artificial Intelligence in the Firm: Bottlenecks in Software Production*（Jellyfish 数据，工作论文页面 `fion.ac`；初版报告 PR 审查/合并耗时 +49%）。
- Hacker News 2026 社区关于 Agent Teams Token 倍增、速率限制、Doom Loop 及 Codex 沙盒限制的公开讨论。
