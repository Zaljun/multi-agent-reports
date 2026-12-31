# 盲区补全调研档案：主动晨报型个人总管、企业多人协作代理平台与前沿注意力遥测（截至 2026 年 12 月）

> **调研范围与定位**：本档案针对主报告《多智能体系统的人类注意力节省接口与架构（Human-Attention-Saving Interfaces & Architectures for Multi-Agent Systems）》前期调研遗漏的两大真实生产象限进行一手信源核验：
> 1. **主动晨报型 & 跨端接力型个人总管（Proactive Digest-First & Cross-Device Personal Super-Agents）**：OpenAI `ChatGPT Pulse`、Anthropic `Claude Dispatch`（含 Cowork / Remote Control 演进）、Perplexity `Perplexity Computer`（含 `Comet` / `Labs` / `SPACE` / `Multiagent`），以及 Google（`Gemini Scheduled Actions` / `Google Workspace Studio`）与 Apple（`Apple Intelligence` / `Siri AI`）已实际交付能力。
> 2. **企业多人协作、知识图谱与个人工作流代理平台 + 前沿注意力遥测与通信压缩**：`Dust.tt`、`Glean Agents`、`Lindy AI`（及 `Relay.app`、`Gumloop`、`Sierra AI`、`Decagon` 的差异化 HITL 机制），以及 Anthropic 内部代理遥测、GitHub Octoverse 2026 与“内部压缩表达、外边界人类可读翻译”的多智能体通信范式。
>
> **核验原则**：严格区分**一手官方事实（First-Party Verified）**、**学术同行评审/预印本（Peer-Reviewed / arXiv）**与**二级媒体/社区观察（Secondary / Community）**；完整记录 2025–2026 年间已发生的**下线/退场事件（Sunsets）**，防止主报告引用过时产品形态。

---

## 执行摘要：2025–2026 关键生命周期真相与架构收敛

2025 年下半年至 2026 年底，消费级与企业级“省注意力（Attention-Saving）”代理接口经历了一次残酷的真实市场筛选——**三款曾被高度炒作的先驱形态在 2026 年下半年相继下线或转型**：

| 产品 / 平台 | 初始发布时间 | 截至 2026-12 状态 | 核心注意力节省范式 | 关键教训 / 演进方向 |
| :--- | :--- | :--- | :--- | :--- |
| **OpenAI `ChatGPT Pulse`** | 2025-09-25 | **已于 2026-06-17 下线** | 夜间异步研究 → 晨间 5–10 张有界视觉卡片（反无限滚动） | 纯算法推断的被动晨报留存/相关性受限，能力并入显式配置的 **Scheduled Tasks** 中心 |
| **Anthropic `Claude Dispatch`** | 2026-03-17 | **已于 2026-12 分阶段退役** | 移动端单线程遥控常驻桌面 Cowork 本地执行 | 离桌时本地 OS 权限弹窗（约 60 秒超时）阻断无人值守流程 + 无法纳入 HIPAA BAA，全面迁往 **Cloud Cowork & Projects** |
| **Perplexity `Perplexity Computer`** | 2026-02-25 | **活跃并持续扩张**（11 月推 Multiagent） | 高层目标分解 → `SPACE` 微虚机沙箱 → 最多 16 路前沿模型并行交叉核验 → 单一综合交付物 | 用并行异构模型内部辩论与纠错替代人类多标签检索与长文阅读（削减 Search Tax & Reading Tax） |
| **Google `Scheduled Actions` / `Workspace Studio`** | 2025-06-06 / 2025-12-03 | **全面可用（GA）** | 原生 Workspace 事件触发 + 逐步骤 `"My approval required"` 挂起门控 | 外部域名发信强制审批 + 多端红点/Chat DM 审批中心，但受限于配额（25 Flow/人）与外部 Webhook 短板 |
| **Apple `Apple Intelligence` / `Siri AI`** | 2024-10 / 2025-03-31 / 2026-09 | **iOS 27 已交付 Siri AI** | 端侧通知降噪（`Priority Notifications` / `Reduce Interruptions`）+ 跨 App 个人上下文 | 端侧“注意力守门人”落地最早，但跨 App 个人上下文延期逾一年至 2026-09（iOS 27）才正式上线，仍偏按需触发而非主动晨报 |
| **Dust.tt** | 持续演进（2025–2026） | **企业高活跃生产** | **Multiplayer AI** 共享线程 + **运行中队列转向（Mid-run Steering）** + 原生 Webhook 触发 | 允许人类在代理执行中途排队注入纠正指令而无需中止重启，降低“推倒重来”的交互税 |
| **Glean `Glean Agents`** | 2025-02-12（GA: 2025-05-20） | **企业全面可用** | 企业知识图谱 + 实时 ACL 权限继承 + **发布审批 + 写工具确认**双门控 + `AWARE` 治理 | 以“零越权”和默认拦截外部写操作（Write-Tool Confirmation）解决企业级信任与审计焦虑 |
| **Relay.app** | 2023–2026 | **已于 2026-09-14 永久关停** | 状态机挂起型原生 HITL 审批节点（Approve / Edit / Reject） | 商业上独立工作流 SaaS 承压；创始人 Jacob Bank 与核心团队于 2026 年中转投 Google Chrome 团队 |

---

## 第一象限：主动晨报型 & 跨端接力型个人总管（Proactive Digest-First & Cross-Device Personal Super-Agents）

### 1.1 OpenAI — `ChatGPT Pulse`

* **Verbatim 英文官方标题**：*Introducing ChatGPT Pulse*
* **发布与生命周期日期**：
  * **发布**：**2025 年 9 月 25 日**（移动端预览版，仅限 iOS / Android App，从未登陆 Web 端）。
  * **可用层级**：首发仅面向高价订阅层级 **ChatGPT Pro** 用户。
  * **下线（Sunset）**：**2026 年 6 月 17 日**正式停服（上线约 9 个月），官方将主动定时简报能力整合至重构后的 **Scheduled Tasks（定时任务）** 中心，原 `help.openai.com` 专属 Pulse 文档页随后归档下线。
* **一手主源 URL**：
  * `https://openai.com/index/introducing-chatgpt-pulse/`（官方发布公告）
* **核心架构流（Overnight Async Research → Bounded Morning Digest）**：

```text
[ 用户历史上下文层 ]
  ├── Chat History & Stored Memories（长期记忆与近期对话）
  ├── Direct Curation Feedback（赞/踩评分 + "Curate for tomorrow" 显式指令）
  └── Opt-in External Connectors（默认关闭：Gmail / Google Calendar 沙箱读取，明确不用于基础模型训练）
            │
            ▼ （夜间用户睡眠期间：后台异步研究与情境分诊）
[ Asynchronous Overnight Research & Triage Pipeline ]
  ├── 交叉比对次日日程、邮件往来与长期兴趣
  ├── 自主执行后台网络检索与议程起草（如会议议程草稿、行程冲突提醒、礼物/后勤待办）
  └── 去重、降噪并压缩为有限条目
            │
            ▼ （次日清晨单次推送）
[ Ephemeral Visual Cards Feed（5–10 张短视觉卡片）]
  ├── 点击任意卡片 → 展开标准 Chat 对话执行后续动作
  ├── 默认阅后即焚（每日刷新，除非用户主动 Save）
  └── 强边界终止符："Great, that's it for today"（反无限滚动）
```

* **如何对抗通知疲劳（Anti-Notification-Fatigue Design）**：
  1. **批处理取代实时打断**：把原本分散全天的检索、提醒与建议折叠为**每日清晨一次的异步批处理简报**。
  2. **显式有限边界（Bounded Feed）**：刻意拒绝社交媒体式的无限瀑布流，固定输出 **5–10 张**可扫读视觉卡片，阅读完毕后明确呈现 **"Great, that's it for today"** 结束提示，防止“刷信息流上瘾（doom-scrolling）”。
  3. **轻量化负反馈闭环（Curation Loop）**：通过单次点击赞/踩与 **"Curate for tomorrow"** 显式主题微调，在低认知成本下校正后台代理次日的信噪比。
* **何时打断人类？（Exact Escalation Triggers）**：
  * **仅在每日清晨简报就绪时触达一次**（pull-first 移动端独立标签页，非高频实时弹窗）；
  * 连接器（Gmail / Calendar）采用**严格 Opt-in（默认关闭）**机制，且 Pulse **不直接代表用户发送外部邮件或修改日历**——所有外部写动作均需人类点击卡片进入对话后显式确认触发。
* **一手事实 vs 二手观察与局限**：
  * **一手事实**：2025-09-25 首发、Pro 移动端限定、异步夜间研究、Gmail/Calendar 默认关闭且不用于训练、视觉卡片与有界停止设计。
  * **二级媒体/行业观察**：2026-06-17 下线日期与向 Scheduled Tasks 合并的细节主要由多家科技与营销监测媒体追踪记录（因原 `help.openai.com` 专属页面已撤下）；从产品演进看，纯“猜你想要”的夜间黑盒推送难以稳定匹配高频变化的工作重心，最终让位于用户显式可控的定时任务。

---

### 1.2 Anthropic — `Claude Dispatch`（及 Cowork / Remote Control 架构谱系）

* **Verbatim 英文官方标题 / 文档**：*Claude Cowork / Dispatch*；退役帮助文档 *What happened to Dispatch in Claude Cowork*（`support.claude.com`）
* **发布与生命周期日期**：
  * **前置相关能力**：**2026 年 2 月 24 日**，Anthropic 为 `Claude Code` 推出 **Remote Control**，将本地终端 CLI 会话桥接至手机端。
  * **`Claude Dispatch` 发布**：**2026 年 3 月 17 日**作为 `Claude Cowork` 研究预览功能上线。
  * **云端扩张**：**2026 年 7 月**，Claude Cowork 扩展云原生跨 Web/移动会话管理。
  * **正式退役**：**2026 年 12 月上中旬**起分阶段关停（账号关闭前 7 天在 Dispatch 内弹出预告横幅；提供 30 天迁移窗口，可在 Claude Desktop `Settings > Desktop app` 选择 *Copy to project* 或 *Download files* 导出 ZIP），用户迁移至 **Cowork in the cloud** 与统一后的 **Claude Projects**。
* **一手主源**：
  * `support.claude.com`（*What happened to Dispatch in Claude Cowork*；Claude Enterprise / HIPAA 配置与 Cowork 安全文档，域名 `claude.com` / `anthropic.com`）。
* **核心架构流（Mobile-to-Desktop Cross-Device Relay）**：

```text
[ 人类移动端（Claude iOS/Android App）]
  └── 单一持久化连续对话线程（Single Persistent Thread）
            │  下发自然语言任务 / 远程查看进度
            ▼ （加密中继通道；要求桌面主机保持唤醒与在线）
[ 本地桌面端（Claude Desktop + Cowork Local Runtime）]
  ├── 本地虚拟化隔离执行层（macOS Virtualization.framework / Windows Hyper-V / Linux QEMU-KVM）
  ├── 访问授权本地文件夹、连接器（Connectors）及内置浏览器 / Computer Use 屏幕控制
  └── 执行本地定时任务（Dispatch 退役后此类本地定时任务停止运行）
            │
            ▼ （当触及敏感文件、终端命令或新应用权限时）
[ 权限拦截层（Permission Boundary）]
  └── [架构痛点] 本地弹出 OS / App 级 `request_access` 桌面对话框（约 60 秒超时）
      → 早期缺乏完善的移动端双向一键 Push-Approve，导致离桌任务静默卡死/失败
```

* **何时打断人类？（Exact Escalation Triggers & Real-World Failure Mode）**：
  1. **工具写操作与高风险动作拦截**：连接器写工具默认要求**逐任务显式审批（explicit user approval per task）**；涉及 bash 命令执行、敏感文件修改或打开新应用上下文时触发权限检查。
  2. **跨端审批错位（The Screen Dialog Bottleneck）**：社区与 GitHub 反馈指出，Dispatch 预览期最大的注意力/可用性反模式在于——尽管任务由手机远程发起，但 macOS/Windows 上的本地 `request_access` 文件夹或屏幕授权弹窗仍只出现在桌面主机屏幕且带有约 **60 秒超时**。人类离开工位后既收不到原生可交互的手机审批推送，也无法远程放行，逼迫极客用户通过自定义 webhook + `ntfy.sh` 搭建外部推送桥接。这一沙箱与远程授权架构顽疾，正是 Anthropic 在 2026 年 12 月放弃本地中继式 Dispatch、转向 **Cloud Cowork** 的核心工程原因之一。
* **隐私与合规红线（Privacy & HIPAA Caveats — 一手核实）**：
  * **明确排除出 HIPAA BAA**：Anthropic 官方文档明确规定，尽管标准 Chat、本地模式 Claude Code 及特定管理员配置下的本地模式 Claude Cowork 可纳入 HIPAA 配置路径，但 **`Claude Dispatch` 与云端 Cowork 会话明确不在 Anthropic 的 BAA（Business Associate Agreement）覆盖范围内**。
  * 启用了 HIPAA 合规配置的企业组织不仅被禁用 Dispatch，且在退役期间同样受限于数据防泄漏策略，**无法使用常规 Dispatch 导出/迁移工具**。
  * 本地执行模式下，会话执行历史驻留于用户本地文件系统，脱离云端集中式留存控制（Enterprise 管理员可配置“Require trusted devices”用于 Claude Code Remote Control，但该策略独立于云端 Cowork）。

---

### 1.3 Perplexity — `Perplexity Computer`（含 `Labs` / `Comet` / `SPACE` / `Multiagent` 生态）

* **Verbatim 英文官方标题**：
  * *Introducing Perplexity Labs*（2025-05-29）
  * *Introducing Perplexity Computer* / *The AI is the Computer*（2026-02-25）
  * *How We Built Security Into Computer* / `SPACE` Sandbox Open-Source（2026-10-15）
  * *Introducing Computer's Multiagent effort level*（2026-11-17）
* **关键发布时间线（全部经一手站点核实）**：
  * **2025-05-29**：**`Perplexity Labs`** 正式面向 Pro 订阅者发布，定位为产出报告、看板与轻量 Web 应用的实验性项目工作台。
  * **2025-07-09**：**`Comet`** AI 原生浏览器发布，作为环境感知（ambient）前端界面，支持 `Comet Assistant` 跨标签页观察上下文与自主网页操作。
  * **2026-02-25**：**`Perplexity Computer`** 正式发布（CEO Aravind Srinivas 宣布），定位为可跨数小时乃至数天/数月持续运行的通用型“数字员工（digital worker）”多模型编排平台。
  * **2026-07 & 2026-10-15**：自研 Firecracker microVM 安全执行沙箱 **`SPACE`** 于 2026 年 7 月集成进 Computer，并于 **2026 年 10 月 15 日以 Apache 2.0 协议开源**。
  * **2026-08**：联合 NVIDIA 推出本地优先硬件形态 **`Portable Computer`**。
  * **2026-11-17**：推出超越 Ultra 档位的 **`Multiagent` 算力/努力层级（effort level）**，支持多路前沿模型并行协作。
* **一手主源 URL**：
  * `https://www.perplexity.ai/hub/blog/introducing-perplexity-labs`
  * `https://perplexity.ai/hub/blog/introducing-perplexity-computer`
  * `https://perplexity.ai/hub/blog/the-ai-is-the-computer`
  * `https://perplexity.ai/hub/blog/how-we-built-security-into-computer`
  * `https://perplexity.ai/hub/blog/introducing-computers-multiagent-effort-level`
  * `https://perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai`
* **核心架构流（Goal Decomposition → SPACE Sandboxes → Multiagent Cross-Checking）**：

```text
[ 人类输入高层目标（High-Level Goal）+ 选择 Effort Level（含 Multiagent 档）]
            │
            ▼
[ Lead Orchestrator Agent（主编排代理）]
  ├── 将底层的 Claude / GPT / Gemini / Perplexity 后训练模型视为可互换工具（Model-Agnostic）
  └── 自动拆解子任务并动态派生最多 16 个并行专业子代理（Up to 16 Parallel Sub-Agents）
            │
            ▼
[ SPACE 执行沙箱群（Apache 2.0, Firecracker microVM）]
  ├── 隔离执行：文件系统（FUSE 持久化）、CLI、代码纠错、Comet 浏览器自动化、连接器 API
  ├── 零信任网络出站边界（Zero-Trust Egress）+ 滚动快照（Rolling Snapshots）
  └── 有状态暂停与恢复（Stateful Pause / Resume），支撑跨天/跨月长程任务
            │
            ▼ （Multiagent 专属对抗核验层）
[ Cross-Check & Debate Layer（内部交叉核验与辩论）]
  ├── 异构前沿模型共享中间发现、互相挑战假设、标记事实分歧
  └── 剔除矛盾与低置信度噪声，避免将半成品扔给人类复核
            │
            ▼
[ 单一综合交付物（Synthesized Deliverable / Matrix / Dashboard / Web App）]
```

* **如何削减检索税（Search Tax）与阅读税（Reading Tax）**：
  * **搜索→交付坍缩**：传统搜索要求人类自行打开数十个标签页、横向比对数据并拼装表格；Perplexity Computer 将这一过程封装进 `SPACE` 沙箱与 `Comet` 浏览器代理，直接输出结构化对比矩阵、可视化仪表盘或完整报告。
  * **用机器内审替代人眼交叉核验**：2026 年 11 月的 `Multiagent` 层级通过最多 **16 个异构前沿模型子代理**在交付前相互质询假设与标记冲突，显著降低了人类在多源信息中手动“捉虫”的阅读税。
* **何时打断人类？（Exact Escalation Triggers）**：
  * **任务启动前**：人类设定高层目标、Effort Level 及连接器授权范围；
  * **沙箱边界与认证墙**：涉及零信任网络边界外的敏感操作、外部账号登录/凭据授权或明确需人类裁决的歧义分歧点时，借助 `SPACE` 的**有状态暂停/恢复（pause/resume）**机制挂起等待人类介入；
  * **交付终态**：在长程异步执行完毕后一次性呈现综合产物及标注出的未决分歧点，而非在每个中间检索步骤打断用户。

---

### 1.4 生态横向核验：Google 与 Apple（2025–2026 仅纳入已实际交付能力）

#### A. Google — `Gemini Scheduled Actions` & `Google Workspace Studio`（原 `Workspace Flows`）

* **确切发布时间线（一手核实）**：
  * **`Gemini Scheduled Actions`**：**2025 年 6 月 6 日**上线（面向 Gemini Pro/Ultra 及符合条件的 Workspace 订阅者），支持一次性或按日/周/月定时自动执行保存的提示词，充当轻量级主动晨报与后台摘要助手。
  * **`Google Workspace Studio`（前身 `Workspace Flows`）**：2025 年底先以 *Workspace Flows* 预览，**2025 年 12 月 3 日**正式更名为 **Google Workspace Studio** 发布，并于 **2026 年 3 月**完成 Rapid 与 Scheduled Release 域的全量推送。
* **一手主源 URL**：
  * `https://blog.google/products/gemini/gemini-app-scheduled-actions/`
  * `https://workspaceupdates.googleblog.com/2025/07/google-workspace-updates-weekly-recap-july-11-2025.html`
  * `https://support.google.com/a/users/answer/14603995`（Google Workspace Studio 官方帮助文档）
* **关键架构、审批触发机制与硬性配额**：
  * **触发源**：支持定时触发以及 Gmail 邮件/自定义标签、Calendar 日程、Drive 文件变更等原生 Workspace 事件（**短板**：对外部第三方 CRM/自定义 Webhook 原生触发支持受限）。
  * **何时打断人类？（Exact Escalation Triggers）**：
    1. **逐步骤审批开关（`"My approval required"`）**：流创建者或管理员可对任意高敏动作（修改共享文档、更新外部日历、发送外部邮件）开启人工审批；**向组织域外发送外部邮件默认自动要求复核**。
    2. **有状态挂起 + 多端触达中心**：触发审批门控时流程自动暂停，同时通过 **Google Chat 私信（DM）**、Gmail/Chat 侧边栏 Workspace Studio **红点徽章**以及 **Workspace Studio Web Approvals Hub** 提醒用户；用户“批准”则继续执行，“拒绝”则跳过或终止该步骤。
  * **已核实平台硬限制**：每账号最多 **25 个总 Flow**（含启用与停用）、最多 **25 个活跃的 Gmail 触发 Flow**、单 Flow 最多 **100 步**（部分嵌套配置下为 20 步）、按 Workspace 版本设 **24 小时总执行次数上限**；`Gemini Scheduled Actions` 每用户上限为 **10 个并行活跃定时动作**。

#### B. Apple — `Apple Intelligence`（通知降噪层）与 `Siri AI`（个人上下文层）

* **确切交付时间线（严格区分已交付 vs 延期）**：
  * **2024 年 10 月（iOS 18.1）**：正式交付 **Notification Summaries（通知摘要）** 与 **"Reduce Interruptions" Focus Mode（减少打扰专注模式）**——通过端侧小模型识别真正紧急的通知放行、将其余长串消息折叠摘要。
  * **2025 年 3 月 31 日（iOS 18.4 / iPadOS 18.4 / macOS Sequoia 15.4）**：正式交付 **Priority Notifications（优先通知）**，在端侧分析入站通知并将高优先级卡片置顶于锁屏通知堆顶部（`Settings > Notifications > Prioritize Notifications`）。
  * **2026 年 9 月（iOS 27 / iPadOS 27 / macOS 27）**：此前在 2025 年及 2026 年春（传闻的 iOS 26.4/26.5）多次公开延期的 **Siri 个人上下文（Personal Context）、屏幕感知（Onscreen Awareness）与跨 App 动作执行**，最终以 **`Siri AI`** 形态随 **iOS 27** 正式面向用户推送（后续 iOS 27.3 进一步扩展至 Health 与 Fitness 上下文）。
* **注意力架构评估**：Apple 是全球唯一在 **OS 锁屏与通知中心层**大规模普及端侧“注意力防火墙”（`Reduce Interruptions` + `Priority Notifications` + `Summaries`）的厂商；但截至 2026 年 12 月，Apple **并未推出类似 ChatGPT Pulse 的夜间云端自主研究晨报产品**，`Siri AI` 仍以用户主动唤起后的跨 App 上下文检索与执行为主。

---

## 第二象限：企业多人协作、知识图谱与工作流代理平台

### 2.1 Dust.tt — `Multiplayer AI` 共享线程与运行中转向架构

* **核心定位**：企业级“多人协作代理操作系统（Agent Operating System）”，打破单人单聊范式，让多名员工与多模型代理（OpenAI、Anthropic、Google、Mistral）在同一上下文空间（Workspace / "Pods"）与原生协作渠道中共生。
* **一手主源 URL**：
  * `https://docs.dust.tt/docs/user-documentation/agents/steering-conversations.md`（运行中转向官方指南）
  * `https://docs.dust.tt/docs/user-documentation/agents/triggers/index.md`（触发器总览）
  * `https://docs.dust.tt/docs/user-documentation/agents/triggers/webhooks.md`（Webhook 触发机制）
  * `https://docs.dust.tt/docs/user-documentation/agents/triggers/filter-webhooks-payload.md`（载荷过滤）
  * `https://docs.dust.tt/docs/user-documentation/agents/triggers/rate-limiting.md`（触发器限流）
* **三大注意力节省核心机制**：
  1. **跨渠道 Multiplayer 共线程（Co-Thread）**：
     * 团队成员在 Dust Web 端、**Slack**（`@Dust` 或 `@Dust +agent_name`）以及 **Microsoft Teams**（`@Dust +agent_name`）的同一频道或子线程（Thread）内直接召唤不同专业代理接力协作（例如先 `@dust +data_analyst` 再 `@dust +report_writer`）。
     * 代理直接读取该 Slack/Teams 线程历史作为共享上下文并原位回复，**消除了人类在 Chat UI 与办公 IM 之间来回复制粘贴上下文的“上下文搬运税”**。
  2. **运行中队列转向（Mid-Run Steering — 极具代表性的低损耗交互原语）**：
     * 当代理正在执行多步检索、工具调用或文件操作时，人类**无需点击 Stop 强行中断、也无需等整轮跑完重来**。
     * 用户可实时观察工具执行步骤并直接发送新指令，界面标记为 **`Message queued`**；代理在完成当前原子步骤后自动读取排队消息并继承完整历史上下文，即时收窄检索范围、修正逻辑或切换输出格式。
  3. **去中间件化的事件驱动触发（No-Middleware Triggers & Webhooks）**：
     * 支持**自然语言定时触发**（如 *"Every weekday at 8 AM"* 自动汇总工单）与**原生 Webhook 触发**（内置 GitHub、Jira、Linear、Zendesk、Fathom 及自定义 HTTP 源）。
     * 具备 **HMAC 签名校验（SHA-1 / SHA-256 / SHA-512）**、**自然语言或表达式级载荷过滤器（Payload Filters）**（仅在满足关键条件时唤醒代理，避免无意义噪声运行）与速率限制。
     * **每次 Webhook 触发都会生成一条独立且全程可追溯的对话线程**，展示数据访问、推理轨迹与工具调用，人类可随时“踏入（step into）”该后台线程进行接管或转向。
* **何时打断人类？（Exact Escalation Triggers）**：
  * **默认静默过滤**：通过 Payload Filter 屏蔽不达标外部事件，不产生任何人类通知；
  * **推理护栏拦截**：内置 PII / API Key 敏感信息检测、提示注入（Prompt Injection）防御及自定义推理 Webhook；
  * **异常/结果交付触达**：仅在 Webhook 触发产出需人工协同的结论、草稿或异常标记时，将结果写回目标 Slack/Teams 线程或提醒指定负责人进入对应审计线程接管。
* **真实企业落地核实**：
  * Dust 官方案例库明确验证的企业客户包括 **Clay**（加速 GTM 与法务工作流）、**Qonto**（大幅削减多语种翻译与客服运营瓶颈）、**Alan**（将销售与 PMM 对话转化为可执行情报）、**PayFit**（产品运营与内部知识协同）以及 **Vanta**（安全合规连接基础设施）。
  * *审慎标注*：二级访谈（如 SaaStr）中提及的极高全员周活跃率（WAU%）属客户或创始人访谈口径，并非独立第三方审计数据。

---

### 2.2 Glean — `Glean Agents`（企业知识图谱 + 实时权限继承 + 双层治理门控）

* **Verbatim 英文官方标题**：
  * *Glean introduces Glean Agents and advances Work AI platform with the most comprehensive access to work and world knowledge*（2025-02-12）
  * *Glean Expands Horizontal Agent Platform, Delivers Dozens of Agents and Open Interoperability Across the Enterprise*（2025-05-20, Glean:GO）
  * *How to Deploy AI Agents With Confidence: Introducing AWARE and New Glean Protect Capabilities*
* **发布时间线（一手核实）**：
  * **2025 年 2 月 12 日**：正式发布水平化企业代理平台 **Glean Agents**。
  * **2025 年 5 月 20 日（Glean:GO 大会）**：宣布 **Glean Agents 全面可用（GA）**，同步推出 **Agent Library**、自定义工具集成与企业级互操作能力。
* **一手主源 URL**：
  * `https://www.glean.com/blog/glean-agents`
  * `https://www.glean.com/press/glean-expands-horizontal-agent-platform-delivers-dozen-of-agents-and-open-interoperability-across-the-enterprise`
  * `https://www.glean.com/blog/how-to-deploy-ai-agents-with-confidence-introducing-aware-and-new-glean-protect-capabilities`
* **核心架构流**：

```text
[ 100+ 企业 SaaS 数据源（Drive / Confluence / Jira / Salesforce / Slack...）]
            │  实时索引 + 源系统 ACL 权限镜像
            ▼
[ Enterprise Knowledge Graph（企业知识图谱）]
  └── 不仅映射文档，更实时关联“人 — 团队 — 项目 — 沟通历史”四维关系
            │
            ▼ （每次查询与每次工具调用时动态校验）
[ Per-Query & Per-Action Runtime Permission Enforcement ]
  ├── 严格继承调用者本人的源系统 ACL，杜绝越权检索与信息泄露
  └── 技能/脚本入库与运行时扫描（拦截隐蔽数据外泄与过度提权）
            │
            ▼
[ Agent Builder / Agent Library + AWARE 治理平面 ]
  ├── 对齐监测模型（Alignment Models）持续校验代理是否偏离预设任务边界（防 Task Drift）
  ├── Gate 1（分发前）：Publish Approval Gate（Creator → Departmental Moderator / Admin 审批）
  └── Gate 2（执行中）：Write-Tool Confirmation Gate（Web 环境默认开启，外部写操作强暂停审批）
```

* **何时打断人类？（Exact Escalation Triggers）**：
  1. **外部状态变更前强制暂停（Write-Tool Confirmations）**：在 Web 应用环境中默认启用；凡涉及写入 CRM、更新数据库、发送外部消息等具有外部副作用的写工具，系统强制挂起执行并要求触发用户人工核对参数后点击批准。
  2. **代理公开发布前治理审批（Publish Approval Gates）**：采用三权分立角色（*Agent Creators*、*Departmental Agent Moderators*、*Admins*），普通员工构建的代理在推广至部门或全公司前必须经过指定审核人签批，从源头防止“影子 AI（Shadow AI）”泛滥制造组织级噪声。
  3. **范围漂移与风险拦截（AWARE Framework）**：依托 **AWARE**（*Actor intent, Work context, Autonomous guardrails, Real-time risk, Ecosystem observability*）框架与内置 Alignment 模型，当代理行为偏离预设范围或触发实时风险策略时立即拦截并记录全链路审计日志。

---

### 2.3 工作流与垂直客服代理平台的差异化 HITL / 省注意力机制对比

除 Dust 与 Glean 外，我们在调研中横向比对了五家以**低损耗人工介入（HITL）与精准升级（Escalation）**见长的代表平台，提炼出四种可直接复用的工程原语：

| 平台 | 截至 2026-12 状态 | 核心注意力节省 / HITL 架构原语 | 何时打断人类？（Exact Escalation Triggers） |
| :--- | :--- | :--- | :--- |
| **Lindy AI** (`lindy.ai`) | 活跃 | **按集成工具粒度的策略护栏（App Guardrails）**：针对 Gmail、Slack、Snowflake、Zoom 等连接器分别配置 **`"Always allow"`** 或 **`"Ask for approval / Ask for confirmation"`** | 读操作或低风险内部整理全自动执行；命中标记为 `"Ask for confirmation"` 的对外发信、付款或库表修改动作时暂停挂起，待用户批准/编辑后放行 |
| **Relay.app** (`relay.app`) | **已于 2026-09-14 永久关停**（7 月 16 日公告，8 月 15 日删免费账号；CEO Jacob Bank 等加入 Google Chrome） | **有状态工作流挂起门控（Stateful Suspension Gate）**：持久化序列化执行上下文 + 加密时效 Resume Token，向 Slack/Email 推送人读友好的“做什么 + 为什么”卡片及 **`Approve / Edit / Reject`** 确定性按钮 | 仅在显式编排的 HITL 检查点暂停，避免靠 LLM 聊天文本“口头确认”的安全反模式；支持配置 SLA 超时自动升级至二级审批队列，防止“孤儿审批队列”卡死业务 |
| **Gumloop** (`gumloop.com`) | 活跃 | **策略审批暂停 + 安全浏览器接管（Secure Browser Handoffs）** | 除常规高风险动作暂停审批外，当网页执行代理遭遇 **CAPTCHA、MFA 验证或网站特定授权墙**时，直接将**实时浏览器会话（live browser）**安全移交给对应责任人接管完成验证，随后交还代理继续跑完 |
| **Sierra AI** (`sierra.ai`) | 活跃（企业 CX） | **`Agent OS` + 实时伴随式 `Supervisor`（"Jiminy Cricket" 架构）+ `Agent Traces`** | 独立并行运行的 Supervisor 模型在回复生成瞬间校验事实、政策合规与用户挫败感；一旦触发安全红线、低置信度或用户显式要求人工，自动打包**用户意图 + 摘要 + 已执行步骤**执行热转接（Warm Handoff），避免客服与客户重复沟通 |
| **Decagon** (`decagon.ai`) | 活跃（企业 CX） | **自然语言 `AOP`（Agent Operating Procedures）+ 全量质检 `Watchtower`** | CX 业务团队直接用自然语言在 AOP 中声明精确升级规则（如*“争议金额 > \$100 或持续不满则转人工”*）；事后 **`Watchtower`** 100% 审计所有对话并追踪 **Escalation Drivers（升级诱因）**，持续剔除不必要的假阳性转人工，反向压缩人工客服的打断频次 |

---

## 第三象限：前沿注意力瓶颈遥测与内部压缩通信范式

### 3.1 独立核验一：Anthropic 内部大规模代理遥测（6:1 / 8:1 与 ~80% 人类等待瓶颈）

* **一手主源报告与作者（已核实精确 URL 与标题）**：
  1. ***How employment is changing at Anthropic***（**2026 年 10 月**，作者：Nathan Wilmers, Regina Catipon, Maxim Massenkoff, Peter McCrory）
     * 官方 URL：`https://www.anthropic.com/research/employment-at-anthropic`
  2. ***Evidence from scaling agents at Anthropic***（**2026 年末**，发布方：The Anthropic Institute）
     * 官方 URL：`https://www.anthropic.com/institute/scaling-agents`
* **已核实核心定量指标（精准区分口径！）**：
  1. **6:1 交互工时比（2026 年 8 月）**：由员工指挥的交互式 AI 代理累计工作小时数，在公司整体层面已达到人类员工工时的 **6:1**；在研发/研究部门内部，这一比例飙升至高达 **19:1**。
  2. **~8:1 并发规模比（2026 年 10 月）**：截至 2026 年末，Anthropic 约 **5,300 名**人类员工在内部核心平台上并发运行着约 **43,000 个**活跃 AI 代理，原始并发代理/人类比接近 **8:1**。
  3. **~80% 会话空闲等待人类（Idle Waiting Bottleneck）**：跨交互式代理会话的遥测数据显示，**代理生命周期中约 80% 的流逝时间（elapsed time）处于空闲状态，单纯等待人类输入、审批反馈或下一步方向**。生产力瓶颈发生了根本性反转：不再是人类盯着慢速进度条等机器，而是机器在几分钟内跑完任务后，花数小时等待稀缺的人类注意力。
  4. **阅读税危机（Reading Tax）与角色转型**：即便是非技术岗位员工，若要通读名下代理生成的全部产出与审阅请求，也将耗费超过**半个标准工作周**。人类工作重心被迫从“亲手执行”转向“代理管理者 / 保姆式监督（manager-of-agents / babysitting）”，直接导致 Anthropic 内部大幅缩减初级技术岗位招聘占比，将人才溢价集中于架构判断与高阶监督能力。
* **给审计员的口径警示（Auditor Disambiguation Flag）**：
  * **切勿混淆两个不同的“80%”数字！**
    * 数字 A（行为遥测）：交互式代理会话中 **~80% 流逝时间处于空闲等待人类**（来自内部会话遥测）；
    * 数字 B（主观调研）：在同期内部调研中，**超过 50% 的 Anthropic 员工预计到 2030 年 AI 将能完成其当前至少 80% 的工作**（作为对比，美国普通劳动力群体中持此预期的仅占 **5%**）。
  * 部分二手媒体在转述时将两者混为一谈，主报告引用时务必清晰标明指标口径。

---

### 3.2 独立核验二：GitHub Octoverse 2026（>40% AI 代理发起 Pull Requests）

* **一手主源报告（已核实精确 URL 与标题）**：
  * ***Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents***（统计周期：截至 2026 年 9 月 30 日的 12 个月）
  * 官方 URL：`https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/`
* **已核实核心定量指标**：
  * **>40% 代理首稿里程碑**：2026 年 9 月，GitHub 全站**超过 40% 的 Pull Requests** 由 AI 代理生成首版草稿（initial draft）发起，较 **2026 年 3 月的 17%** 在半年内翻倍跃升。
  * **绝对规模**：仅 2026 年 9 月单月，代理发起的 PR 总量即达约 **1.1 亿（110 million）** 个，约为 3 月体量的 **6 倍**。
  * **复杂度与合并速度**：代理发起的 PR 并非仅限于琐碎单行改动——其中 **87%** 涉及多文件修改（未检测到代理参与的 PR 该比例为 **79%**）；截至 9 月，约 **90%** 的代理参与 PR 在两周内完成合并（非代理 PR 为 **~86%**）。
  * **渗透率**：截至 2026 年底，**55%** 的 GitHub Copilot 月活跃用户已在使用代理式功能（agentic features）。
* **对注意力架构的启示**：当超过 40% 的代码变更且高达 87% 的多文件复杂 PR 均由代理批量生产时，软件工程的绝对瓶颈彻底从“写代码（Authoring）”转移到了**“审阅与风险分诊（Review & Triage）”**——若无机器预审、结构化差异摘要与风险分级门控，人类 Reviewer 将被 1.1 亿量级的 PR 洪流淹没。

---

### 3.3 独立核验三：内部压缩代理间通信 vs 外边界人类可读翻译（Cutting Reading Tax & Token Chatter）

传统多智能体系统（如 AutoGen / CrewAI 早期范式）让代理之间用冗长的自然语言英语互相“客套、复述与辩论”，不仅造成严重的序列化开销与延迟，一旦暴露给人类监督者更会产生灾难性的**阅读税（Reading Tax）**。2025 年底至 2026 年底，学术前沿与工业协议沿着**两条截然不同但目标一致的路径**推进“内部去冗余、边界才翻译”：

#### 路径 A：学术前沿 —— 连续潜空间 / KV-Cache 零自然语言内部通信（2025–2026 顶会爆发）

| 论文 / 框架 | 发表出处与时间 | 精确标识 / URL | 核心机制 | 已报告量化收益 |
| :--- | :--- | :--- | :--- | :--- |
| **`LatentMAS`** (*Latent Collaboration in Multi-Agent Systems*) | **ICML 2026 Spotlight**（arXiv: 2025-11） | `https://arxiv.org/abs/2511.20639` | 免训练（training-free）框架；代理利用末层隐藏嵌入自回归生成“潜思维”，经由共享潜工作记忆（KV Cache）无损传递，彻底跳过中间文本生成 | 输出 Token 减少 **70%–84%**，端到端推理提速 **4×–4.3×**，同时提升数学/科学/代码准确率 |
| **`Interlat`** (*Enabling Agents to Communicate Entirely in Latent Space*) | **ACL 2026**（Alibaba Group, arXiv: 2025-11） | `https://arxiv.org/abs/2511.09149` | 直接以连续末层隐藏态作为“思想”在异构模型间传递，辅以可学习压缩模块保留高密度推理信息 | 优于微调后的 CoT 文本基线，显著压降通信延迟并促进更强的探索行为 |
| **`Thought Blocks`** (*Non-Autoregressive Latent Communication for Multi-Agent Systems via Trajectory-to-State Compilation*) | **arXiv 预印本**（Zhenhan Guan et al., 2026-10） | `https://arxiv.org/abs/2610.23056` | 解决自回归潜思维依然慢的问题；通过“轨迹到状态编译（trajectory-to-state compilation）”单步一次性构造定长潜 KV 续写块 | 自回归步数减少 **84.8%**，相比传统文本多智能体平均提速 **8.6×** |
| **`LatCom`** (*Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration*) | **EMNLP 2026** | ACL Anthology `2026.emnlp-main.1068` | 解决多发送者潜向量简单拼接导致的跨代理冗余；通过两阶段训练将多方潜态压缩融合为接收者可读的定长任务槽位 | 在保持任务效用前提下，推理速度较 `LatentMAS` 再提速 **2.46×** |

#### 路径 B：外边界可解释性张力 & 工业生产现实（必须诚实呈现的权衡！）

1. **学术界对“潜空间黑盒化”的严厉警示（2026 下半年）**：
   * ***Unveiling Communication Faithfulness in Latent Multi-Agent LLMs via Sparse Autoencoders***（**EMNLP 2026**）引入接收端“通信忠实度（communication faithfulness）”指标，利用稀疏自编码器（SAE）与激活修补（activation patching）发现：**潜向量的高重构精度往往与接收代理实际是否采信该特征严重脱钩**。
   * ***Latent Communication Between LLM Agents: Channels, Alignment, and the Limits of Text***（2026-09）与 ***What Do Latent Agents Actually Represent?***（ICML 2026 Workshop）指出，虽然潜空间传输可消除内部英语废话、只在最外层“人类边界（outer human boundary）”解码为人可读结论，但它**直接牺牲了中间过程的原生人类可审计性（human auditability）**——在高合规企业环境中，若没有可靠的边界解码器或 SAE 忠实度审计，纯潜态黑盒通信难以通过合规审查。
2. **截至 2026-12 的工业界实际落地形态**：
   * 生产系统**尚未大规模部署 KV-Cache / 隐状态共享**（受限于跨供应商闭源模型异构、无共享显存及审计要求）。
   * 相反，工业界通过**协议层结构化载荷 + 终端综合渲染**来消解内部废话：
     * **Google A2A Protocol v1.0**（2026 年交由 Linux Foundation / Agentic AI Foundation 标准化）：代理间通过机器可读的 `Agent Cards` 发现能力，基于 JSON-RPC/HTTP 交换结构化 Task Artifacts，并结合短期作用域令牌隔离人类隐私边界（参见 *ProtocolBench*, ICML 2026）。
     * **Perplexity `Multiagent` / Sierra `Agent OS` / Dust.tt**：内部子代理辩论或工具调用链路默认折叠于可按需展开的 **Trace / 后台线程**中，仅在**最外层人类界面**渲染高信息密度的单一决策矩阵、热转接摘要卡或待审批 Diff。

---

## 四、给主报告审计员的核验清单：一手事实 vs 二手宣称与避坑标红

| 审计条目 | 核验评级 | 具体说明与写作约束 |
| :--- | :--- | :--- |
| **ChatGPT Pulse 生命周期** | **高（但停服日属多源二级交叉确认）** | 2025-09-25 首发与核心机制经 `openai.com/index/introducing-chatgpt-pulse/` 一手证实；**2026-06-17 下线**由多家独立监测媒体交叉印证（因原 OpenAI 帮助页已撤下），主报告**绝不可**把 Pulse 写成 2026 年底仍活跃的独立功能。 |
| **Claude Dispatch 生命周期与 HIPAA** | **一手证实** | 2026-03-17 预览上线、2026-12 分阶段退役、明确排除于 HIPAA BAA 之外均经 `support.claude.com` 一手文档核实；本地 `request_access` 约 60 秒超时及 `ntfy.sh` 绕过方案属社区/GitHub 实测证据，写作时应标明为社区实测反馈。 |
| **Relay.app 关停事实** | **一手证实** | 经 `relay.app` 公告及 TechCrunch 核实，**已于 2026-09-14 永久关闭**（团队并入 Google Chrome）。主报告可引用其“有状态挂起 HITL 门控”作为经典架构模式，但必须注明其商业主体已停服。 |
| **Anthropic 80% 指标双口径** | **一手证实（高易错点）** | 必须严格区分“交互会话中 **~80% 时间空闲等待人类**”（遥测）与“**>50% 员工认为 2030 年 AI 可做 ≥80% 工作**”（主观问卷），并准确引用 `employment-at-anthropic` 与 `scaling-agents` 两篇报告。 |
| **GitHub Octoverse 2026 PR 数据** | **一手证实** | **>40%**（2026-09）、**17%**（2026-03）、**~1.1 亿/月**、**87% vs 79%** 多文件占比、**90% vs 86%** 两周合并率均直接来自 `github.blog` 2026 Octoverse 报告。 |
| **潜空间 A2A 通信（LatentMAS / Thought Blocks 等）** | **顶会论文证实，但禁止夸大为生产现状** | 确为 2025–2026 最前沿研究方向且量化提速惊人（4×–8.6×），但必须同步注明 **2026 EMNLP SAE 忠实度警示**及“截至 2026-12 仅限学术/同构开源权重实验，生产环境仍以 A2A JSON Artifact + 折叠 Trace 为主”。 |
| **Dust.tt 客户全员采用率** | **部分二级口径** | Clay / Qonto / Alan / PayFit / Vanta 案例经 `dust.tt` 官方站证实；具体全员周活百分比若引用需标注为访谈自述（self-reported）。 |

---

## 五、已核验一手主源索引（共 21 条核心一手与顶会信源）

1. **OpenAI (2025-09-25)**: *Introducing ChatGPT Pulse* — `https://openai.com/index/introducing-chatgpt-pulse/`
2. **Anthropic (`support.claude.com`, 2026-12)**: *What happened to Dispatch in Claude Cowork* & Claude Cowork / HIPAA Compliance Documentation（`claude.com`）
3. **Anthropic (2026-10)**: Wilmers, Catipon, Massenkoff, McCrory — *How employment is changing at Anthropic* — `https://www.anthropic.com/research/employment-at-anthropic`
4. **The Anthropic Institute (Late 2026)**: *Evidence from scaling agents at Anthropic* — `https://www.anthropic.com/institute/scaling-agents`
5. **Perplexity AI (2025-05-29)**: *Introducing Perplexity Labs* — `https://www.perplexity.ai/hub/blog/introducing-perplexity-labs`
6. **Perplexity AI (2026-02-25)**: *Introducing Perplexity Computer* — `https://perplexity.ai/hub/blog/introducing-perplexity-computer`
7. **Perplexity AI (2026)**: *The AI is the Computer* — `https://perplexity.ai/hub/blog/the-ai-is-the-computer`
8. **Perplexity AI (2026-08)**: *Introducing Portable Computer for Local-First AI* — `https://perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai`
9. **Perplexity AI (2026-10)**: *How We Built Security Into Computer* (`SPACE` Firecracker Sandbox, Apache 2.0) — `https://perplexity.ai/hub/blog/how-we-built-security-into-computer`
10. **Perplexity AI (2026-11-17)**: *Introducing Computer's Multiagent effort level* — `https://perplexity.ai/hub/blog/introducing-computers-multiagent-effort-level`
11. **Google (2025-06-06)**: *Gemini app Scheduled Actions* — `https://blog.google/products/gemini/gemini-app-scheduled-actions/`
12. **Google Workspace Updates / Help (2025–2026)**: *Google Workspace Studio Documentation* — `https://support.google.com/a/users/answer/14603995` & `https://workspaceupdates.googleblog.com/2025/07/google-workspace-updates-weekly-recap-july-11-2025.html`
13. **Dust.tt Official Docs (2025–2026)**: *Steering Conversations* (`https://docs.dust.tt/docs/user-documentation/agents/steering-conversations.md`) & *Triggers / Webhooks / Payload Filtering* (`https://docs.dust.tt/docs/user-documentation/agents/triggers/webhooks.md`, `https://docs.dust.tt/docs/user-documentation/agents/triggers/filter-webhooks-payload.md`)
14. **Glean (2025-02-12)**: *Introducing Glean Agents* — `https://www.glean.com/blog/glean-agents`
15. **Glean (2025-05-20)**: *Glean Expands Horizontal Agent Platform (Glean:GO GA)* — `https://www.glean.com/press/glean-expands-horizontal-agent-platform-delivers-dozen-of-agents-and-open-interoperability-across-the-enterprise`
16. **Glean (2025–2026)**: *How to Deploy AI Agents With Confidence: Introducing AWARE and New Glean Protect Capabilities* — `https://www.glean.com/blog/how-to-deploy-ai-agents-with-confidence-introducing-aware-and-new-glean-protect-capabilities`
17. **GitHub Blog (2026)**: *Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents* — `https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/`
18. **Zou et al. (arXiv 2025-11 / ICML 2026 Spotlight)**: *Latent Collaboration in Multi-Agent Systems (`LatentMAS`)* — `https://arxiv.org/abs/2511.20639`
19. **Alibaba Group (arXiv 2025-11 / ACL 2026)**: *Enabling Agents to Communicate Entirely in Latent Space (`Interlat`)* — `https://arxiv.org/abs/2511.09149`
20. **Guan et al. (arXiv 2026-10)**: *Thought Blocks: Non-Autoregressive Latent Communication for Multi-Agent Systems via Trajectory-to-State Compilation* — `https://arxiv.org/abs/2610.23056`
21. **Zhang et al. (EMNLP 2026)**: *LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration* — ACL Anthology `2026.emnlp-main.1068`（另辅以 EMNLP 2026 SAE Communication Faithfulness 与 ICML 2026 `ProtocolBench` 文献交叉验证）
