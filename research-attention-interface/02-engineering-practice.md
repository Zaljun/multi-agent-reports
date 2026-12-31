# 工程实践与开源社区调研：多 Agent / 并发会话时代的人类注意力接口（截至 2026 年底）

> **调研范围与方法说明**：本文档由 `@eng-practice` 独立完成，基于 2025–2026 年公开可查的一手博客、GitHub 仓库、协议规范与行业遥测报告撰写。所有日期、作者归属、仓库状态及关键数据均经实时网络检索核验；对无法直接访问原始页而仅见二手汇总的条目，均已显式标注 `[二级汇总]` 或说明波动范围。文档**未**盲目复制工作区既有报告的论断。
>
> **验证日期**：2026-12-29

---

## 核心发现摘要

1. **工程范式从 Prompt Engineering 转向 Harness / Loop Engineering**：2025–2026 年间，核心实践者（Boris Cherny、Mitchell Hashimoto、Geoffrey Huntley、Jesse Vincent、Steve Yegge、Dan Shipper 等）普遍认为，**生成代码已接近零成本，稀缺资源转移到了人类注意力（审查、决策与心智模型维护）**。主流解法不是让人盯紧 N 个聊天窗，而是构建外部化状态账本（Beads、Markdown Specs、Git Worktrees）、确定性背压（测试/类型检查/Lint/CI 门禁）与结构化审批门（Plan → Review → Approve）。
2. **开源工具栈按“抽象层”剧烈分化，但普遍遵循状态隔离与异常显性化**：从终端复用层（`cmux`、`herdr`、`claude-squad`）→ 跨端工作区/看板层（`paseo`、`vibe-kanban`、`Nimbalyst`、闭源商业 `Conductor`）→ 组织/任务治理层（`paperclip`、`multica`）→ 人在回路收件箱（`agent-inbox`）→ IM/语音桥接层（`OpenClaw`、Claude Code Channels、`VibeTunnel`）。
3. **人机交互协议在 2025–2026 年迅速分层收敛**：`ACP`（编辑器⇄编码 Agent）、`AG-UI`（后端 Agent⇄前端实时事件流）、`A2UI`（声明式生成 UI）、`MCP Apps / MCP-UI`（工具内嵌 `ui://` 沙箱微应用）、`MCP Elicitation`（JSON Schema 表单 / URL 带外授权）各自占据不同边界，共同将“自由文本追问”改造为“类型化、可暂停恢复、低阅读负担的决策卡片”。
4. **反噬与证伪信号同样强烈**：Gas Town 暴露出约 **$100/小时** 的 token 燃烧、“AI Vampire” 式认知疲惫及“主要只用来造自己”的质疑；Faros AI 对 10,000+ 开发者的遥测揭示“AI 生产力悖论”（PR 审查耗时飙升 **91%+**）；cURL 于 **2026-01-21** 因“AI slop”淹没维护者注意力而关闭运行 6 年的漏洞赏金计划；Armin Ronacher 直言大量子 Agent / Slash Command 自动化反而制造混乱并应果断删除。

---

## 一、核心实践者论述与概念谱系（2025–2026）

### 1.1 总览矩阵

| 实践者 | 代表概念 / 作品 | 核心日期 | 原始来源 / 仓库 | 解决的核心注意力问题 | 已知局限 / 争议 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Steve Yegge** | Gas Town / Beads / Gas City / Wasteland | 2026-01-01 首发；2026-04 v1.0 | *Welcome to Gas Town* (`steveyegge.medium.com`，完整文章 hash 未在重定向摘要露出)、`https://github.com/gastownhall/gastown`、`https://github.com/gastownhall/beads` | 用 `Mayor` 代理总控 20–30 个短命 `Polecat` 工人，用 Git/Dolt 账本 `Beads` 消除会话失忆 | ~$100/h 烧钱、“AI Vampire”疲劳、主要只造了自己、加密货币迷因币争议 |
| **Geoffrey Huntley** | Ralph Wiggum Loop / Backpressure / "Everything is a Ralph Loop" | 2025 年中首发，持续至 2026 | `ghuntley.com/ralph`、`ghuntley.com/loop`、`ghuntley.com/backpressure` | 用每轮全新上下文的 `while` 循环抵抗 Context Rot；用编译器/测试“背压”替代人眼 | 缺乏可靠背压时会盲目提交垃圾；并行跑构建会制造噪声 |
| **Peter Steinberger** | OpenClaw（原 Warelay/Clawd → Clawdbot → Moltbot）& VibeTunnel | 2025-11 起始；2026-02 加入 OpenAI，项目转独立基金会 | `https://github.com/openclaw/openclaw`、`https://github.com/amantus-ai/vibetunnel`、`steipete.me` | 抛弃专用 Dashboard，以 22+ 日常 IM（WhatsApp/Telegram/Discord/Slack/iMessage/Signal）作为主界面 | 本地高权限代理的安全边界风险；自托管配置与 token 治理成本 |
| **Dex Horthy (HumanLayer)** | *12-Factor Agents* / Outer Loop（Plan → Review → Approve → Implement） | 2025–2026 持续演进 | `https://github.com/humanlayer/12-factor-agents`、`humanlayer.dev` | 用显式暂停/恢复 API 与“人类也是工具调用”控制打断；先审计划再执行代码 | 需自建控制流而非套黑盒框架，初期工程成本高 |
| **Simon Willison** | Parallel Coding Agent Lifestyle / Subagents / Cognitive Debt / *Agentic Engineering Patterns* | 2025-10 起至 2026 | `simonwillison.net`（2025-10 并行代理文章、2026 认知债与指南系列） | 识别适合并行的低风险任务；用子 Agent 隔离上下文与模型分层；警惕“认知债” | 强调人类审查速度是终极瓶颈，不可无脑并行核心逻辑 |
| **Boris Cherny** | 5 个本地 Claude Code + Worktrees + 5–10 个云端会话 / Loop Engineering | 2026-01-02 X 线程及 2026 后续更新 | X 线程整理站 `howborisusesclaudecode.com` | 用 `git worktree` 消除多任务上下文污染；从写 Prompt 转向写 Loop | 高并发模式高度依赖 Anthropic 内部工具链与配额条件，存在幸存者偏差 |
| **Mitchell Hashimoto** | *My AI Adoption Journey*（6 步法 / Harness Engineering）& Ghostty AI Policy | 2026-02-05 博文；2025 年中 Ghostty 政策 | `https://mitchellh.com/writing/my-ai-adoption-journey`、Ghostty 官方仓库 AI 贡献政策 | 出错即固化为环境规则（`AGENTS.md`/脚本）；**明确关闭桌面通知以保护专注力** | 渐进保守路径与“20+ 代理工厂”派形成鲜明对照 |
| **Armin Ronacher** | *Agentic Coding Recommendations* / *Things That Didn't Work* / *A Year of Vibes* | 2025-06、2025-07-30、2025-12-22 | `lucumr.pocoo.org` | 直言应删除无效 Slash Command / 复杂子 Agent 编排，保留简单直觉的语音直说 | 质疑过度编排和盲目并行带来的审查认知极限 |
| **Andrej Karpathy** | *Vibe Coding* → *Agentic Engineering* | 2025 初 → 2025 末/2026 初 | 公开推文与演讲讨论 | 将原型期“氛围编程”与生产期严谨的“代理工程（架构+监督）”区分开 | 概念定性为主，缺少可量化的多 Agent 界面设计 |
| **Dan Shipper & Kieran Klaassen (Every)** | Compound Engineering（Plan → Work → Assess/Review → Compound） | 2025–2026 | `every.to/chain-of-thought/compound-engineering`、`https://github.com/EveryInc/compound-engineering-plugin` | 通过“Compound”步骤把每次排错/评审沉淀到持久规则，减少人类重复纠偏 | 若规则文件不断膨胀未加修剪，可能触发上下文噪声 |
| **Jesse Vincent (`obra`)** | Superpowers（`SKILL.md` 强制工程纪律插件） | 2025-10-09 首发，2026 持续迭代 | `https://blog.fsck.com/2025/10/09/superpowers/`、`https://github.com/obra/superpowers` | 强制 Agent 在写代码前先头脑风暴、出 Spec、严格 Red/Green TDD 并做多阶段评审 | 强纪律流程增加 token 消耗与小任务的等待延迟 |
| **Lauren Tan (`poteto`)** | `pstack` / `/poteto-mode` / "Trust First, Then Parallel" | 2026 | `pstack` / 社区移植 `pstack-claude` 与公开演讲 | 先要求 Agent 产出可验证证据建立信任，再允许大规模并行推进 | 公开演讲中的“单月数千 PR”案例具有极强个人/团队情境依赖，不可直接外推 |
| **Addy Osmani** | *Agentic Code Review* | 2026-06 | `addyosmani.com/blog/agentic-code-review` | 指出瓶从“写”转到“审与信任”；揭示单一 AI 审查器存在盲区 | 并行跑多个审查 Bot 若不分层过滤，反而会放大告警噪声 |
| **Hamel Husain** | AI Evals / Trace Error Analysis（开放/轴向编码 + 双阶段评估） | 2025–2026 | `hamel.dev`（与 Shreya Shankar 合著评估材料） | 不盲信通用榜单，从真实执行 trace 中定位“首个上游失败（first upstream failure）” | 人工开放编码初始成本高，但可大幅减少后期重复看冗长日志的注意力损耗 |
| **Dan Shapiro** | *The Five Levels: from Spicy Autocomplete to the Dark Factory* | 2026-01 | `danshapiro.com/blog/2026/01/the-five-levels` | 借用自动驾驶 L0–L5 分级定位“人类注意力介入点”，指出 ~90% 自称 AI-native 者停留在 L2 | L5 “暗工厂”在非可形式验证的软件业务中仍具高度争议 |

> **注**：所有仅能通过域名定位而未在检索返回中露出完整文章路径的博文，均只保留规范域名与标题，避免拼凑断链。

### 1.2 关键概念深拆

1. **Steve Yegge 的 Gas Town 与 Beads（2026-01-01）**：
   - 采用 *Mad Max* 隐喻将多 Agent 工厂角色化：人类只把高阶目标交给 **Mayor**（总控/工头代理）；Mayor 拆解史诗任务为 **Convoy** 并调度短命工人 **Polecats** 在隔离的 Git worktree 中并发执行、提交 MR 后自毁；**Rigs / Crew** 管理长期项目工作区与架构规划；**Refinery** 负责合并/评审巡检；**Witness** 负责状态监督与巡检真值；**Wisps** 是仅存数据库、不污染 Git JSONL 的临时编排分子。
   - **Beads**（后从 `steveyegge` 组织迁至 `gastownhall/beads`，GitHub 约 **29.9k stars**；`gastownhall/gastown` 约 **19.2k stars**）是底层 Git/Dolt 支持的本地优先结构化议题账本（如 `gt-abc12`），解决多 Agent 重启失忆与跨会话交接。
   - **演进**：2026 年 4 月达成 v1.0.0 里程碑，衍生出联邦信任网络 *Wasteland* 与多模型/多供应商 SDK **Gas City**。
   - **核心注意力洞察**：把“人类 ⇄ 30 个终端”坍缩为“人类 ⇄ 1 个 Mayor + 可查询的结构化账本”。（但其实际反噬见第五章。）

2. **Geoffrey Huntley 的 Ralph Wiggum Loop 与 Backpressure**：
   - 最极简形式为一行 Bash：`while :; do cat PROMPT.md | claude -p --dangerously-skip-permissions; done`。
   - **核心反直觉点**：长对话必然遭遇 **Context Rot**（遗忘早期约束、虚假宣告完成）。Ralph 强制**每轮清空上下文、每次只做 1 个原子任务、将全部记忆外置到文件系统与 Git 历史**。
   - **Backpressure（背压）**：人类不再用眼睛充当质检员，而是把编译器、类型系统、Linter、单元测试、快照/属性测试接进循环；失败输出即“物理阻力”，迫使下一轮全新实例修复。若代理反复犯某类错误，人不跟它“辩论”，而是在 `PROMPT.md` 里“挂一块警示牌（putting up a sign）”。
   - **警示**：Huntley 明确反对“bad form”背压——不要让几百个子 Agent 同时跑构建/测试制造混沌噪声，验证应通过单一受控通道串行收敛。

3. **Dex Horthy（HumanLayer）的 *12-Factor Agents***：
   - 对标 Heroku 经典 12-Factor App，主张生产级 Agent 本质是**“带少量 LLM 决策点的确定性软件”**，而非失控的黑盒循环。
   - 经逐条核验的完整 12 条（尤其与人类注意力接口强相关的第 6–12 条）：
     - F1: Natural Language to Tool Calls / F2: Own your prompts / F3: Own your context window / F4: Tools are just structured outputs / F5: Unify execution state and business state
     - **F6: Launch/Pause/Resume with simple APIs**（通过检查点安全挂起等人，而非死占线程）
     - **F7: Contact humans with tool calls**（把求审批、澄清问题统一建模为显式工具调用，而非靠自由文本猜）
     - **F8: Own your control flow**（由代码掌控状态转移、重试与终止）
     - **F9: Compact errors into context window**（压缩堆栈与冗长日志，既省 token 也减轻排查负担）
     - **F10: Small, focused agents**（3–20 步窄职责代理，拒绝万能单体）
     - **F11: Trigger from anywhere, meet users where they are**（Webhook/Cron/Slack/Discord/CLI/CI）
     - **F12: Make your agent a stateless reducer**（`state + event → next_state`，天然支持回放、调试与水平扩展）
   - 外环（Outer Loop）工作流原则：**Plan → Review → Approve → Implement**，强调先审计划而非事后硬啃巨型 PR。

4. **Simon Willison 的“并行边界”与“认知债（Cognitive Debt）”**：
   - 将并行任务严格划分为**不挤占审查带宽的安全区**（PoC 库调研、代码路径探查、低风险弃用警告清理）与**必须串行深审的核心区**。
   - 用 **Subagents** 为主代理腾出干净工作记忆，并实践模型分层（高阶模型做架构判断，廉价小模型子代理做机械编辑/探索）。
   - 引用 Margaret-Anne Storey 与 MIT Media Lab 相关讨论，指出 **Cognitive Debt** 存在于**开发者脑中而非代码里**：即使代码能跑，如果生成速度远超人类建立心智模型的速度，团队就会在自己的项目里迷路。解药是 Geoffrey Litt 提炼的 **"Understand to participate"**（用线性的代码演练/交互式解释/手写测试维持参与感）。

5. **Mitchell Hashimoto 的务实六步法（2026-02-05）**：
   - *Drop the Chatbot* → *Reproduce Your Own Work* → *End-of-Day Agents*（下班前 30 分钟派发调研/分拣任务）→ *Outsource the Slam Dunks* → *Engineer the Harness*（每次出错就修补 `AGENTS.md` 或小脚本防复发）→ *Always Have an Agent Running*。
   - **关键注意力纪律**：在第六步专门强调**关闭桌面通知（turning off desktop notifications）**，改为人类在自身工作节律空隙主动“拉取（pull）”状态，拒绝被异步 Agent 反客为主地打断心流。

6. **Addy Osmani 的并行审查发现（2026-06）**：
   - 援引 2026 年多审查 Agent（CodeRabbit、Greptile、Sentry Seer、Cursor BugBot）并行实测数据：**超过 93% 的唯一问题仅被单一工具捕获**，3 个以上工具同时命中的重叠率几乎为零。说明不同审查视角（AST 符号图、生产遥测、规则追踪）互补而非冗余，因此成熟工作流应在**高风险路径（鉴权、支付、核心数据层）**选择性启用多模型/多工具交叉审查，而非对所有 PR 全量叠加造成噪声风暴。

---

## 二、开源多 Agent / 并发会话界面工具图谱

> **说明**：Star 数为 2026 年公开检索快照的近似值，仅用于衡量社区声量（需警惕 Star 膨胀与营销效应），而非工程成熟度的直接证明。

### 2.1 按抽象层分类的工具矩阵

| 层级 | 工具 / 项目 | GitHub / 官网 | 协议 / 形态 | 约略热度（2026 快照） | 注意力节省机制与特色 | 状态与重要备注 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **终端复用 / 运行时层** | **Claude Squad** | `https://github.com/smtg-ai/claude-squad` | OSS (Go, TUI) | 活跃（未固定精确 star） | `tmux` + 隔离 `git worktree` 封装 Claude Code/Codex/Aider；单仪表盘看差异与提交 | 轻量化键盘派首选 |
| | **Herdr** | `https://github.com/herdrdev/herdr` | OSS (Rust `herdr-core`) | ~56k+ stars | 持久化后台服务端（断 SSH/合盖不丢会话）；自动解析面板状态（`working`/`blocked`/`idle`/`done`）；Socket API 支持 Agent 互相操控面板 | 专注“一个终端管整群牛（the whole herd）” |
| | **cmux** | `https://github.com/manaflow-ai/cmux` | OSS (macOS 原生, 基于 Ghostty) | ~29k+ stars | 垂直标签 + **通知光环（notification rings）**温和提示哪台 Agent 卡住/待授权 + 内嵌浏览器自验证 UI | 消除“隐藏在某 tab 里的卡顿权限弹窗”疲劳 |
| **桌面 / 看板 / 跨端工作区层** | **Paseo** | `https://github.com/getpaseo/paseo` | OSS (Daemon + 桌面/iOS/Android/Web/CLI) | 活跃 | 多机本地守护进程 + `git worktree` 隔离 + 插件架构（协调板、跨主机路由）；手机端远程看 diff 与审批 | 支持 Claude Code/Cursor/Codex/OpenCode |
| | **Vibe Kanban** | `https://github.com/BloopAI/vibe-kanban` | OSS (Rust, Apache 2.0) | 活跃（社区维护） | 看板式任务派发、Worktree 隔离与异步 Diff 审查合并 | **状态变更**：原公司 BloopAI 终止商业运营后转为社区维护 OSS 本地版 |
| | **Crystal → Nimbalyst** | `https://github.com/stravu/crystal` | 早期 OSS Desktop → 演进为 Nimbalyst | 已迁移 | 最早探索 Electron 类 GitHub Desktop UI 管理并行 Claude Code 会话 | **已弃用/转型**：仓库注明迁往 *Nimbalyst*（"IVE"：会话看板+内联审批+iOS 伴侣） |
| | **Conductor** | `https://conductor.build` | **闭源/商业软件**（Melty Labs, YC S24） | 商业主流 | macOS 桌面 + Conductor Cloud microVM 沙箱、多人协作链接、开销与活跃任务面板 | **重要区分**：非开源，勿与 OSS 工具混淆 |
| **组织 / 公司治理层** | **Paperclip** | `https://github.com/paperclipai/paperclip` | OSS | ~125k+ stars | 将 Agent 团队建模为虚拟公司：**组织架构图、汇报线、单 Agent Token 预算上限、治理策略、审计日志、定时心跳（heartbeats）** | 用组织控制面与预算熔断防止“失控烧钱” |
| | **Multica** | `https://github.com/multica-ai/multica` | OSS | ~60k+ stars | “AI 原生 Linear”：人类与 Coding Agent 共用同一议题看板、指派任务、协作审 PR、沉淀可复用技能 | 避免给 Agent 另建一套孤岛式管理 UI |
| **人在回路收件箱层** | **LangGraph Agent Inbox** | `https://github.com/langchain-ai/agent-inbox` | OSS | ~1.1k+ stars | 专接 LangGraph `interrupt()` 暂停点的统一审批队列：查看待决工具调用、编辑参数、Approve/Reject | 已与 MCP Elicitation 打通 |
| **远程 / IM / 语音桥接层** | **OpenClaw** | `https://github.com/openclaw/openclaw` | OSS（独立基金会托管） | ~300k–400k stars（2026 现象级） | **消息即界面**：接入 WhatsApp/Telegram/Discord/Slack/iMessage/Signal 等 22+ 通道 + 语音消息转写（Whisper/云端 STT） | GitHub 史上增速最快项目之一；注意安全与自托管成本 |
| | **VibeTunnel** | `https://github.com/amantus-ai/vibetunnel` | OSS | ~640+ stars | 将本地终端直接代理到手机/平板浏览器（常配 Tailscale/ngrok），免复杂 SSH 配置 | 由 Peter Steinberger、Mario Zechner、Armin Ronacher 等黑客松共创 |
| | **Claude Code Channels** | Anthropic 官方内置插件（v2.1.80+） | 官方 MCP 插件 | 生态标配 | 本地会话通过 MCP 插件直连 Telegram/Discord，手机发消息遥控本机环境与凭证 | 需保持本机/常开主机终端在线；敏感操作仍保留审批边界 |
| **编排 / 记忆 / 纪律框架层** | **Gas Town & Beads** | `https://github.com/gastownhall/gastown`、`https://github.com/gastownhall/beads` | OSS (Go / Dolt-Git) | ~19.2k / ~29.9k stars | 角色化总控（Mayor/Polecats/Refinery/Witness）+ 结构化跨会话记忆图谱 | 原 `steveyegge/*` 已迁至 `gastownhall/*` |
| | **Superpowers** | `https://github.com/obra/superpowers` | OSS (`SKILL.md` 插件) | 极高热度（2026 主流技能框架） | 自动触发的工程纪律（强制规格问答、计划、TDD、子 Agent 评审） | 兼顾 Claude Code/Cursor 等多宿主 |
| | **Compound Engineering Plugin** | `https://github.com/EveryInc/compound-engineering-plugin` | OSS | ~23k–26.5k stars | `/ce:plan` 等工作流命令封装 Plan→Work→Review→Compound 闭环 | 专注跨任务知识复利 |

### 2.2 界面范式的二元/三元分化趋势

1. **视觉看板 vs. 终端键盘派**：GUI 拥护者青睐 `Vibe Kanban`、`Multica`、`Nimbalyst`、`Conductor`；效率极客坚持 `Herdr`、`cmux`、`Claude Squad` 的零鼠标切换与低延迟渲染。
2. **被动拉取（Pull）vs. 移动推送（Push）**：桌面端倾向用 **cmux 通知光环** 或 **Agent Inbox** 做非打断式聚合，而在通勤/离座场景下，`OpenClaw`、`Claude Code Channels` 与 `VibeTunnel` 让用户通过 WhatsApp/Telegram 语音条异步下发指令。
3. **无声的共识——`git worktree` 是并发基础设施**：几乎所有 2025–2026 的本地多 Agent 工具都放弃了单目录切换分支，转而用 `git worktree`（或云端 microVM）为每个并行任务提供物理文件系统隔离。

---

## 三、新兴人机交互与通信协议（2025–2026）

这批协议并非相互替代，而是按**通信边界**清晰分层，共同解决“纯文本聊天框无法高效承载多 Agent 审批、状态与决策”的瓶颈：

```text
[IDE / 编辑器]  <── ACP (JSON-RPC 2.0) ──>  [Coding Agent (Claude Code/Gemini CLI/Copilot CLI)]
[Web/桌面宿主]  <── AG-UI (双向事件流) ──>  [后端 Agent 运行时]
                          │
                          └─ 载荷: A2UI (声明式安全 JSON UI 组件树)
[对话/宿主内]   <── MCP Apps / MCP-UI (ui:// 沙箱 HTML/JS 微应用) ──> [MCP 工具服务端]
[暂停/追问边界] <── MCP Elicitation (Form JSON Schema / URL 带外授权) ──> [LangGraph interrupt() / Agent Inbox]
```

| 协议 / 规范 | 官方仓库 / 归属 | 关键发布日期 | 传输与核心机制 | 如何节省人类注意力 |
| :--- | :--- | :--- | :--- | :--- |
| **AG-UI**（Agent-User Interaction Protocol） | `https://github.com/ag-ui-protocol/ag-ui`（CopilotKit 等主推） | **2025-05-12** 公开；**2026 年底** v1.0 规范定稿 | 实时双向事件流，标准化生命周期、消息、工具调用状态、状态同步与 HITL 审批事件 | 打破黑盒“转圈圈”，让前端按状态差异渲染而非把全部日志倾倒给用户 |
| **A2UI**（Agent-to-User Interface） | `https://github.com/google/A2UI`（Google 开源，Apache 2.0） | **2025-12-15** v0.8 预览；**2026-11-11** v1.0 稳定版（12 月续增双向函数调用） | 声明式安全 UI 协议：LLM 不吐危险自由 HTML，而是返回组件结构与数据模型 JSON，由客户端可信渲染器原生绘制表单/图表/选择器 | 用一眼可扫读的表单、选择器与可视化替代冗长 Markdown 段落 |
| **MCP Apps / MCP-UI** | `https://github.com/modelcontextprotocol/ext-apps` | **2025-11-21** SEP-1865 提案；**2026 初起**正式 SDK 与规范迭代 | 融合 OpenAI Apps SDK 与 MCP-UI 思路，通过 `ui://` 资源协议在宿主（如 Claude/ChatGPT）内嵌沙箱化（iframe）交互式微应用 | 把工具操作与结果确认直接收束进内联微界面，减少跨窗口切换与复制粘贴 |
| **ACP**（Agent Client Protocol） | `https://github.com/agentclientprotocol/agent-client-protocol`（Zed 发起，JetBrains 共治） | **2025-08-27** 首发；**2026** v1 稳定、年底 v2 预览 | 被誉为“**Agent 版 LSP**”，基于 JSON-RPC 2.0，统一编辑器与外部 Coding Agent 的会话、实时流与文件变更权限管理 | 消除各家编辑器/Agent 碎片化插件，将差异评审、权限确认统一收归熟悉的 IDE 界面 |
| **MCP Elicitation** | Model Context Protocol 规范（2026-07-28 无状态核心更新进一步强化） | 2025 引入，2026-07-28 强化无状态架构 | **Form Mode**：用 JSON Schema 向用户动态请求结构化缺失字段；**URL Mode**：引导带外安全链接完成 OAuth/支付/凭证输入，防止敏感信息泄入对话记录 | 无状态可扩展（人类隔几小时/几天再批也不丢状态），自动渲染标准决策卡（如映射进 LangGraph `interrupt()` 与 Agent Inbox） |

> **附注（协议层与 A2A 的关系）**：社区通常将 `A2A`（Agent-to-Agent）置于后台代理间协作层，人类仅需通过 `AG-UI` / `A2UI` / `MCP Apps` / `ACP` / `MCP Elicitation` 与“聚合后的决策边界”打交道，避免把 Agent 间通信噪音直接暴露到人类界面。

---

## 四、七大注意力节省工程模式（跨工具与论文实践提炼）

1. **Chief-of-Staff / Mayor / Coordinator / Router 模式（代理层坍缩）**
   - **做法**：人类只对话 1 个高阶协调者（如 Gas Town 的 `Mayor`、多代理编排插件中的协调板），由其拆解任务、调度下属工人（`Polecats`/Subagents）并聚合状态。
   - **代价**：协调者本身会成为单点故障与“二手失真过滤器”——若它吞掉关键异常或产生乐观摘要，人类反而更晚发现系统性跑偏。

2. **Exception-Only / Management-by-Exception（异常驱动升级）**
   - **做法**：正常进度保持静默或折叠在状态徽章中（如 `herdr` 的 `working`/`idle`/`done` 与 `cmux` 通知光环），**仅当进入 `blocked`、权限越界、连续失败重试超限或超出预算上限（如 Paperclip 预算熔断）时才升级为人眼干预**。
   - **关键约束**：必须搭配合理的信心阈值与预算上限，避免“静默失败”和“告警疲劳”两极摇摆。

3. **Backpressure（确定性门禁替代人眼）**
   - **做法**：以编译器、强类型、Linter、单元测试、快照/属性测试、CI 脚本及运行证据截图（如 `cmux` 内嵌浏览器自验证、`pstack` 的证据要求）作为硬性反馈墙。
   - **价值**：把可机械判定的正确性检查从人类注意力预算中彻底剥离，人类只审“意图是否匹配、架构是否合理、风险边界是否妥当”。
   - **防滥用**：避免让大量子代理同时并发跑重型构建/测试造成噪声；警惕奖励黑客（Agent 为过测试而改弱测试）。

4. **结构化决策卡 / 多选澄清 / Plan-Then-Execute 契约**
   - **做法**：结合 `MCP Elicitation`（JSON Schema 表单）、`A2UI`、`LangGraph Agent Inbox` 的 Approve/Reject/Edit 卡片，以及 `Superpowers` / `HumanLayer` 的 **Plan → Review → Approve → Implement** 合同，把开放式“我接下来怎么做？”改造成有明确选项、影响范围与回滚路径的短决策卡。
   - **收益**：相比在 200 行聊天输出里找问题，结构化表单大幅降低理解与决策切换成本。

5. **异步批处理审查 / Inbox Zero / 通知节流**
   - **做法**：践行 Mitchell Hashimoto 的“关闭桌面通知”、下班前集中派发（End-of-Day Agents），以及 `Agent Inbox` / `Multica` / `Vibe Kanban` 的**拉取式收件箱队列**。
   - **收益**：保护连续深度思考块（消除 Attention Residue），把碎片化的“每秒被 5 个终端敲门”合并为固定的批处理窗口。

6. **外置记忆与状态账本（External Memory & State Ledgers）**
   - **做法**：`Beads`（Git/Dolt 结构化议题图谱）、Markdown Specs/`PRD.json`/`AGENTS.md`、不可变事件日志（12-Factor F12 stateless reducer）、共享消息板、`Compound Engineering` 的知识沉淀文件。
   - **收益**：人类在跨天、跨会话或接管崩溃 Agent 时，无需重读上万行聊天记录来“重建上下文”，只需查阅当前状态图谱与决策记录。

7. **可观测性、溯源回放、Diff 最小化与证据演练**
   - **做法**：
     - Hamel Husain 的 **Trace Error Analysis**：优先定位并展示“首个上游失败（first upstream failure）”，而非让人类从头翻到底。
     - 约束原子化任务与小 PR（Ralph 循环每轮只做 1 个原子任务、Superpowers 子任务拆分），避免巨型 Diff。
     - Simon Willison 的“交互式解释/线性代码演练”对抗认知债。
     - 严格区分 **生成时的低成本** 与 **审查时的可验证性**，强制附带执行输出与测试证据。

---

## 五、真实世界失败案例、社区反噬与警示信号

### 5.1 Gas Town：“$100/小时”烧钱、“AI Vampire”与自我循环悖论
- **资源失控**：Gas Town 在并发运转 20–30 个 Claude Code 实例（Polecats）时，Steve Yegge 本人与早期使用者报告了惊人的消耗速度——峰值可达自报约 **$100/小时**、日均数十亿 token、月支出数千美元，被 HN 社区批评为缺乏损失补贴 API 几乎无法在常规企业预算中立足的“富人游戏”。
- **认知负荷反升（“AI Vampire”）**：尽管有 `Mayor` 层，操作者仍陷入高频机速操控、合并带失败测试的代码、补救缺失设计及心理透支之中（Yegge 称之为伴随嗜睡/耗竭的 *AI Vampire* 效应）。
- **核心质疑（"Building Only Itself"）**：独立分析与批判文章（如 `paddo.dev` 及多篇复盘）指出一个尖锐悖论——耗费数月与巨额额度后，Gas Town 最成熟（甚至一度几乎唯一）成功构建出来的软件就是 **Gas Town 自己**；转向复杂外部业务时，缺乏强外部过程控制常导致级联错误与混乱回滚。
- **社区信任摩擦**：其生态后续还夹杂了与创作者相关的加密货币迷因币推广争议，加剧了理性工程社区对其“演示热度 vs 实用价值”的警惕。

### 5.2 Faros AI “AI 生产力悖论”（规模化遥测证据）
- 基于覆盖 **10,000+ 名开发者、1,255 个团队** 的遥测分析（`faros.ai`）：
  - **个体产出看似飙升**：高 AI 采用率团队完成任务数 **+21%**，合并 PR 数最高 **+98%**，每日触碰 PR 数 **+47%**。
  - **下游审查严重拥堵**：由于生成变快、变更更大更频繁、人类难以审计非己所写的机器代码，**PR 审查耗时飙升 91% 以上**（部分后续统计口子提及排队中位时间更高），公司级业务交付指标整体趋平。
  - **本质是阿姆达尔定律（Amdahl's Law）**：只加速编码前端而不改造审查、验证与发布后端，整体吞吐受制于最慢的人类审核瓶颈。

### 5.3 开源生态的“Slopageddon”：cURL 关闭漏洞赏金与 Ghostty 强制披露
- **cURL（2026-01-21）**：作者 Daniel Stenberg 在运行 6 年后正式关闭 cURL 漏洞赏金计划。据其博客（`daniel.haxx.se`），2025 年以来提交报告中约 **20% 为“AI slop”**（语法工整、看似专业但毫无真实漏洞的幻觉报告），有效漏洞比例从 **>15% 跌至 <5%**；每份报告仍需 7 人安全团队投入 30 分钟到数小时复现核查，形同“**遭到 DDoS 攻击（effectively being DDoSed）**”。
- **Ghostty（2025 年中）**：Mitchell Hashimoto 制定严格 AI 使用政策，要求除简单补全外**所有 AI 辅助贡献必须在 PR 中显式披露**，且提交者须完全理解所提交代码。其核心论据并非“反 AI”，而是拒绝让维护者把宝贵注意力浪费在替不懂代码的提交者调试机器垃圾上。

### 5.4 Armin Ronacher：失败的自动化应该果断删除（2025-07-30）
- 在 *Agentic Coding Things That Didn't Work*（`lucumr.pocoo.org`）中，Armin 总结出一线实践的逆向教训：
  - **Slash Commands** 大多闲置——长会话会稀释初始指令，僵化模板反而不如即时调整。
  - **Sub-tasks / Sub-agents** 在纯粹只读调研以外往往制造混乱——读写混合任务难以干净并行，他发现很多时候**不如干脆新开干净会话或手动换模型**。
  - **自动上下文抓取 Hook** 极其脆弱，总是拉取过多或过少信息。
  - **极简回归**：他自述约 **95% 的实际高效工作流** 就是“直接和机器说话 + 语音转文字倒出未润色思路 + 手动喂足高质量上下文”，并立下铁律：**一旦停止使用的自动化就立即删掉**。

### 5.5 Token Burn vs. Attention Burn（双重耗竭模型）
| 维度 | Token Burn（算力/财务耗竭） | Attention Burn（认知/精力耗竭） |
| :--- | :--- | :--- |
| **表现** | 递归自修循环、冗余上下文膨胀、多代理重复读库导致账单失控 | 审查海量“表面光鲜、缺乏人类意图线索”的 PR 成为“人肉合规审查器 / slop 搬运工” |
| **典型症状** | Gas Town $100/h、失控背景心跳 | 高级工程师倦怠、橡胶图章（rubber-stamping）、调试能力退化、认知债堆积 |
| **社区对策** | Paperclip 预算熔断、CLI 输出压缩工具（如 RTK/Caveman 模式）、Subagent 模型分层 | 关闭桌面通知、异步收件箱、结构化决策卡、强确定性背压、限制并发数与 PR 体积 |

### 5.6 调研局限与方法论警示（供独立审核参考）
1. **幸存者偏差**：极少数顶流工程师的病毒式帖子（如单人并行 15–30 代理、单月数千 PR）往往伴随着异常高的领域熟练度、宽裕的 API 预算、绿地/可测试项目属性或内部专属基建，**不能等同于中位数工程团队的现实体验**。
2. **指标混淆**：社区热衷晒 **Star 数**（如 `openclaw` 300k–400k、`paperclip` 125k+）、**PR 数量**、**代码行数**与**燃烧的 Token 量**，但真正决定界面是否成功的指标应是**“每单位人类注意力换取的净已验证业务价值（扣除返工、回滚与认知疲惫）”**。
3. **快速变动性**：如 `Crystal → Nimbalyst`、`BloopAI/vibe-kanban` 商业停运转社区 OSS、`steveyegge/* → gastownhall/*` 均表明该工具生态处于高周转淘汰期，选型时应优先考察开放协议（ACP/AG-UI/A2UI/MCP）与本地隔离原语（`git worktree`、外部账本），而非锁定单一时髦外壳。

---

## 六、已核验参考来源清单

### 实践者博文与公开声明
1. Steve Yegge — *Welcome to Gas Town* (2026-01-01, Medium; 并见后续 Gas City / Wasteland 系列及 `gastownhall` 组织仓库)
2. Geoffrey Huntley — Ralph Wiggum Technique / Loop / Backpressure (`https://ghuntley.com/ralph`, `https://ghuntley.com/loop`, `https://ghuntley.com/backpressure`, 2025–2026)
3. Mitchell Hashimoto — *My AI Adoption Journey* (2026-02-05): `https://mitchellh.com/writing/my-ai-adoption-journey`
4. Armin Ronacher — *Agentic Coding Recommendations* (2025-06), *Agentic Coding Things That Didn't Work* (2025-07-30), *A Year Of Vibes* (2025-12-22): `https://lucumr.pocoo.org/`
5. Simon Willison — Parallel coding agents (2025-10), Subagents, Cognitive debt, *Agentic Engineering Patterns* (2025–2026): `https://simonwillison.net/`
6. Jesse Vincent (`obra`) — *Superpowers: How I'm using coding agents in October 2025* (2025-10-09): `https://blog.fsck.com/2025/10/09/superpowers/`
7. Dan Shapiro — *The Five Levels: from Spicy Autocomplete to the Dark Factory* (2026-01): `https://danshapiro.com/blog/2026/01/the-five-levels`
8. Dan Shipper & Kieran Klaassen (Every) — *Compound Engineering* (2025–2026): `https://every.to/chain-of-thought/compound-engineering`
9. Addy Osmani — *Agentic Code Review* (2026-06): `https://addyosmani.com/blog/agentic-code-review`
10. Hamel Husain — Agent Evals & Trace Error Analysis (2025–2026): `https://hamel.dev/`
11. Boris Cherny — Parallel Claude Code & Git Worktrees X thread (2026-01-02; 社区归档 `https://howborisusesclaudecode.com/`) `[二级归档]`
12. Paddo — *GasTown and the Two Kinds of Multi-Agent* (2026-01): `https://paddo.dev/blog/gastown`
13. Daniel Stenberg — *The end of the curl bug-bounty* (2026-01-21): `https://daniel.haxx.se/` (具体路径归档于 2026-01 博客)
14. Peter Steinberger — OpenClaw / VibeTunnel 个人动态 (`https://steipete.me/`, 2025–2026)

### 开源工具与框架仓库
15. `gastownhall/gastown`: `https://github.com/gastownhall/gastown`
16. `gastownhall/beads`: `https://github.com/gastownhall/beads`
17. `humanlayer/12-factor-agents`: `https://github.com/humanlayer/12-factor-agents`
18. `obra/superpowers`: `https://github.com/obra/superpowers`
19. `EveryInc/compound-engineering-plugin`: `https://github.com/EveryInc/compound-engineering-plugin`
20. `smtg-ai/claude-squad`: `https://github.com/smtg-ai/claude-squad`
21. `stravu/crystal`（已迁至 Nimbalyst）: `https://github.com/stravu/crystal`
22. `BloopAI/vibe-kanban`: `https://github.com/BloopAI/vibe-kanban`
23. `Conductor`（闭源商业）: `https://conductor.build`
24. `amantus-ai/vibetunnel`: `https://github.com/amantus-ai/vibetunnel`
25. `openclaw/openclaw`: `https://github.com/openclaw/openclaw`
26. `getpaseo/paseo`: `https://github.com/getpaseo/paseo`
27. `herdrdev/herdr`: `https://github.com/herdrdev/herdr`
28. `manaflow-ai/cmux`: `https://github.com/manaflow-ai/cmux`
29. `paperclipai/paperclip`: `https://github.com/paperclipai/paperclip`
30. `multica-ai/multica`: `https://github.com/multica-ai/multica`
31. `langchain-ai/agent-inbox`: `https://github.com/langchain-ai/agent-inbox`

### 开放协议规范与行业遥测报告
32. AG-UI Protocol: `https://github.com/ag-ui-protocol/ag-ui` (2025-05-12 公开；2026 年底 v1.0)
33. Google A2UI: `https://github.com/google/A2UI` (2025-12-15 v0.8；2026-11-11 v1.0)
34. MCP Apps / MCP-UI (`ext-apps`): `https://github.com/modelcontextprotocol/ext-apps` (2025-11-21 SEP-1865；2026 SDK)
35. Agent Client Protocol (ACP): `https://github.com/agentclientprotocol/agent-client-protocol` (2025-08-27 首发；2026 v1 稳定 / v2 预览)
36. Model Context Protocol Elicitation Specification: `https://modelcontextprotocol.io/` (含 2026-07-28 无状态核心更新)
37. Faros AI — *AI Productivity Paradox* Telemetry Report (10,000+ developers / 1,255 teams): `https://www.faros.ai/` `[行业遥测]`
