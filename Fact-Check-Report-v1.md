# v1 报告事实核查报告（Fact-Check Report for v1）

> **核查对象**：[Multi-Agent-Harness-Orchestration-Report.md](./Multi-Agent-Harness-Orchestration-Report.md)（共 482 行 / 64,212 字节；报告署名日期：`2026年12月`）  
> **核查基准日期**：`2026-12-29`  
> **核查范围**：覆盖原报告**全部章节及子章节**（标题元信息、执行摘要、1.1–1.3、2.1–2.9、3.1–3.6、4.1–4.3、5.1–5.2、参考文献一/二），并包含跨章节内部一致性校验与时间锚点核查。  
> **核查方法**：结合 `harness-audit`（主流/开源 Harness 专题）、`labs-audit`（前沿实验室与模型原生协同专题）、`papers-audit`（学术论文、定量边界与协议栈专题）三组独立检索结论，以及针对 v1 独有细节的定向补核。**严禁修改任何原报告文件**。  
> **说明**：本报告中提供的跳转链接（`vertexaisearch.cloud.google.com/grounding-api-redirect/...`）及规范链接（`arxiv.org/abs/...`、`github.com/...`）均为本次核查工具实际返回或验证的真实链接，无任何编造 URL。

---

## 一、核查分级标准与总体统计

### 1.1 分级标准

| 图标 | 分级 | 定义 | 修订原则 |
| :---: | :--- | :--- | :--- |
| ✅ | **准确且最新** | 核心事实、数字、日期、归属与截至 `2026-12-29` 的公开状态一致（部分可顺手补全出处或精确细节）。 | 可直接保留；按建议酌情补充来源/版本信息。 |
| ⚠️ | **历史设计/已过时/表述需精确** | 内容在原发布时点成立，但截至 `2026-12-29` 已发生重大演进、移除、弃用、更名、关停、出现后续里程碑进展，或存在数字四舍五入/限定条件缺失/夸大。 | **涉及历史设计的条目可保留原内容，但必须明确标注“历史设计/早期设计/阶段性方案”及变更日期与最新状态**。 |
| ❌ | **事实错误/路径偏差/明显失实** | 与一手公开来源直接冲突（如目录路径错误、运行周期写错、数值明显失准、结论口径混用等）。 | **必须改正**为核实后的正确事实。 |
| ❓ | **无法从公开信息核实** | 经公开检索未能直接确认（例如未正式白皮书化的内部细节、无公开官方固定 SLA 的区间、未披露的 API 工具内部名）。 | 切勿当成已确认事实发布；须标注来源性质或由作者复核一手原文/实测记录。 |

### 1.2 总体结论

**总体评价**：v1 报告（`2026年12月`）的主体框架、工程洞察与核心学术定律引用**扎实可靠**，但存在若干**影响“当前状态定性”的关键变更与明显偏差**（尤其是 2026 年 10–12 月间发生的生态变化），需在发布或归档前优先修订：
1. **核心工具移除与产品更名/下线**（影响“现行能力”描述）：`@deepseek-ai/dsh` 于 `v0.4.0-rc.1`（`2026-12-26`）从核心移除原生 `ralph` 与 `workflow`；Google Jules 已宣布 `2026-12-31` 关停并并入 Antigravity；Windsurf 已被 Cognition 收购并于 `2026-06` 更名为 Devin Desktop、Cascade 下线。
2. **协议栈与重大科研时间线滞后**：MCP（`2025.12` 捐至 AAIF、`2026-07-28` 无状态核心规范）、A2A（`2026-03-12` v1.0、发现路径改为 `/.well-known/agent-card.json`、ACP 合并与加入 AAIF）；Navier-Stokes 需补入 `2026-11-20` Buckmaster–Alpöge 无外力 3D Navier-Stokes 预印本及 Lean 4 证明包（尚未完成独立复验）。
3. **事实/数字/路径偏差**：Claude Code 团队通信目录误写为项目级 `.claude/teams/`（实为用户主目录 `~/.claude/teams/{team-name}/`）；Cursor FastRender 运行时长误写“数周”（实为约一周 / 168 小时）；Kimi K2.5 并发工具调用“数千次/千级”偏夸张（上限为 100 子代理 / ~1,500 次工具调用 / 4.5× 加速）；*Agentless* 成本下限 `$0.35` 实为 `$0.34` 且漏标基准 `SWE-bench Lite`；执行摘要 L19 混用 MAST 整体失败率与故障占比。
4. **参考文献可追溯性不足**：文末 467–482 行**无任何可点击 URL 或 arXiv ID**，多处缺失精确发布日期。

### 1.3 核查条目统计汇总（按唯一编号 `V1-01` 至 `V1-93`）

| 章节 | 核查条目数 | ✅ 准确且最新 | ⚠️ 历史/过时/需精确 | ❌ 事实错误 | ❓ 无法核实 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 标题元信息 & 执行摘要（L1–L20） | 7 | 4 | 2 | 1 | 0 |
| 第一部分 1.1–1.3（L24–L63） | 4 | 3 | 1 | 0 | 0 |
| 第二部分 2.1–2.7（L69–L170） | 13 | 6 | 5 | 2 | 0 |
| 第二部分 2.8 生态补充（L174–L194） | 13 | 10 | 3 | 0 | 0 |
| 第二部分 2.9 横向对比总表（L198–L212） | 11 | 8 | 3 | 0 | 0 |
| 第三部分 3.1–3.5（L220–L305） | 11 | 6 | 4 | 1 | 0 |
| 第三部分 3.6 横向总结表（L309–L322） | 7 | 4 | 3 | 0 | 0 |
| 第四部分 4.1–4.3（L328–L431） | 12 | 6 | 5 | 1 | 0 |
| 第五部分 5.1–5.2（L437–L463） | 4 | 0 | 4 | 0 | 0 |
| 参考文献一、二（L467–L482） | 11 | 0 | 11 | 0 | 0 |
| **总计** | **93** | **47** | **41** | **5** | **0** |

> [!NOTE]
> 表中“❓ 无法核实”计为 **0**，是指**没有整条完全无法核实的主条目**；但有多条已核实的条目内部**包含局部 ❓ 子细节**（例如 Claude Code `TeammateTool` 当前公开 API 名称、`dsh` Prefix Cache 精确下限 `97%`、Grok 4.20 `~3T 参数`与四角色拟人名官方出处、Antigravity `with_budget` / `tokens_used` 的 beta 命名空间边界、`openai/math` 细节等），均已在第五节**单独汇总**，避免被淹没在 ✅/⚠️ 标签中。

---

## 二、优先必改问题清单（Top Priority Issues）

按对报告结论可信度与读者误导风险排序，建议作者按以下顺序优先修订：

| 优先级 | 关联编号 | 涉及位置（行号） | 核心问题摘要 | 最新事实与修订要点 |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | V1-02, V1-20, V1-42, V1-69, V1-70, V1-79, V1-80, V1-88 | L16, L141–142, L206, L380, L382, L444–445, L475 | **`@deepseek-ai/dsh` 核心已移除原生 `ralph` 与 `workflow`** | `v0.4.0-alpha.1`（2026-12-23）与 **`v0.4.0-rc.1`（2026-12-26）** 已从核心发行版移除原生 `workflow` 与 `ralph` 工具（同时移除 subagent 结构化输出协议及 `@deepseek-ai/dsh-agent-tool-presentation`）。**可保留其架构介绍，但必须标注为“早期设计（v0.3.x 及以前），已于 v0.4.0-rc.1 从核心移除，需由社区插件（如 `ralphflow-dsh`）提供”**，并同步更新全文 9 行（8 个关联核查条目，其中 L16 为摘要语境联动说明）。 |
| **P0** | V1-33 | L189 | **Google Jules 即将关停** | Google 官方于 **2026-10-29** 宣布 Jules 下线：**2026-11-11** 转为只读，**2026-12-31 彻底关停**（距核查基准日仅 2 天），能力并入 Google Antigravity。可保留为历史案例，须标明关停状态。 |
| **P0** | V1-34 | L189 | **Windsurf Cascade 已被收购、更名并淘汰** | 2025-07-11 OpenAI 收购破裂，同日 DeepMind 授权/挖角核心团队；**2025-07-14 Cognition 收购 Windsurf**；**2026-06** 更名为 **Devin Desktop**，**Cascade 已下线并由 Devin Local 替代**。可保留为历史产品，须注明演进结局。 |
| **P0** | V1-04, V1-49, V1-60, V1-81 | L18, L223, L227, L235, L313, L448 | **Navier-Stokes 定性边界不严且遗漏 2026-11-20 重大进展** | ① 需明确 2026-09-08 OpenAI 证明的是 Fefferman 官方描述中**带光滑外力（C/D 条款）**的变体（以及无外力 Euler），消息数精确为**约 270 万条**；② **必须补充 2026-11-20** Buckmaster 与 Alpöge 发布 79 页预印本 + Lean 4 证明包（宣称攻克**无外力** 3D Navier-Stokes 有限时间爆破，但因初始释放缺少关键数值证书等，仍在学界核验中）。 |
| **P0** | V1-12 | L81 | **Claude Code 团队通信目录路径错误** | `.claude/teams/` 错误！实际位于**用户主目录 `~/.claude/teams/{team-name}/`**（含 `config.json` 与 `inboxes/{agent-name}.json`），与 `~/.claude/tasks/{team-name}/` 同级。 |
| **P0** | V1-78 | L431 | **A2A 发现路径 `/.well-known/agent.json` 已废弃且时间线不全** | **v1.0（2026-03-12）** 已将发现路径统一改为 **`/.well-known/agent-card.json`**（早期 0.x 草案才用 `agent.json`）；补注 2025-08 IBM ACP 并入 A2A、JWS 签名 Agent Cards 与 2026-08 加入 AAIF。 |
| **P0** | V1-77 | L430 | **MCP 归属与规范版本过时** | **2025-12** Anthropic 联合 Block、OpenAI 成立 Linux 基金会 **AAIF** 并捐赠 MCP；最新核心规范为 **`2026-07-28`**（重大重构为**无状态核心**，移除协议级会话与 `initialize` 握手）。 |
| **P1** | V1-22, V1-43 | L151, L207 | **Cursor FastRender 运行时长错误** | “持续自主运行**数周**”错误！2026-01 复盘原文为连续运行**约一周（~168 小时）**（且与 v2 报告“约一周”矛盾）。 |
| **P1** | V1-58, V1-66 | L304, L319 | **Kimi K2.5 并行工具调用数字夸大** | 技术报告上限为**最多 100 个子代理、约 1,500 次并行工具调用**，端到端最高 **4.5× 加速**；勿写“数千次并发工具调用”/“千级并发工具调用加速”。 |
| **P1** | V1-76 | L420 | ***Agentless* 成本下限偏差且缺基准限定** | `约 $0.35–$0.70/题` 应改为 **`$0.34–$0.70/题`**（27.33%→32.00%），并限定基准为 **SWE-bench Lite**（非 Verified）。 |
| **P1** | V1-05, V1-74 | L19, L415 | **MAST 摘要表述混用与结语比例模糊** | L19 把“41%–86.7% 整体失败率”混写为“高达 41%–86.7% 的失败源于架构设计与验证缺失”；L415“近七成以上”与表格（设计 44.2% + 验证 23.5% = 67.7%；设计 + 失调 = 76.5%）对应模糊。 |
| **P1** | V1-83–V1-93 | L467–L482 | **参考文献无 URL、缺 arXiv ID 与年份** | 全篇参考文献无任何可解析链接，论文均缺 arXiv ID；建议按本报告附录补齐。 |

---

## 三、逐章节 / 子章节全量核查表与详细说明

### 3.0 标题、元信息与执行摘要（L1–L20）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-01 | 标题/元信息 L1–L5 | `报告日期：2026年12月`；范围含 15+ Harness、5 大前沿实验室（OpenAI、Anthropic、Google DeepMind、xAI/Grok、Moonshot/DeepSeek）。 | ✅ | 时间锚点与当前核查日期 `2026-12-29` 一致。第二部分实际涵盖约 20 款 Harness（符合 15+）；实验室将 Moonshot/DeepSeek 并列为 1 组共 5 组（详见第四节一致性说明）。 | 建议将报告日期精确至具体日（如 `2026年12月下旬`），并将“Moonshot/DeepSeek”拆写或说明为“5 大国际实验室 + 中国前沿代表”。 |
| V1-02 | 执行摘要 L16 | `DeepSeek Harness 的 Cordis 插件内核`；`Mario Zechner 的 Pi 仅保留 4 个基础工具`；`Ralph Wiggum Loop 靠硬重置上下文根除上下文腐烂`。 | ⚠️ | Cordis 内核、Pi 4 工具（`read`/`write`/`edit`/`bash`）、Ralph Wiggum Loop 均属实；但若读者结合 2.5 节理解，需避免误认 `dsh` 当前核心仍内置 `ralph`/`workflow`（已于 `v0.4.0-rc.1` 移除）。另外 L16 同时列了 `OpenAI Symphony` 与 `GitHub Mission Control`，表述准确。 | 摘要层面可保留，但建议将 `DeepSeek Harness` 描述聚焦于“Cordis 插件内核（早期 v0.3.x 曾内置 `ralph`/`workflow`，v0.4.0-rc.1 已改为插件化）”。 |
| V1-03 | 执行摘要 L17 | `Cursor 百万行浏览器实验证实扁平智能体加锁会造成严重吞吐退化……Cognition（Devin）与 Qwen Code 等实践进一步收敛出“分布式只读探索 + 单线程隔离写入 + 无共享上下文独立审查”` | ✅ | Cursor FastRender、Devin 2026-04 范式、Qwen Code `/coordinate` 均核实准确（来源见 2.6、2.7、2.8）。 | 保留。 |
| V1-04 | 执行摘要 L18 | `OpenAI 动用约 10,000 个智能体冲击 Navier-Stokes 变体（Lean 形式化验证）、Anthropic 用 16 个智能体写出 10 万行 Rust 版 C 编译器（GCC 差分神谕）、DeepMind AlphaEvolve 打破 56 年矩阵乘法纪录……OpenAI 零人工代码落地百万行产品` | ⚠️ | 四项案例主干全部属实，但 Navier-Stokes 须明确为“**光滑外力变体**”，且截至 `2026-12` 已有 `2026-11-20` Buckmaster–Alpöge 无外力突破进展；C 编译器精确消耗见 3.2。 | 将“Navier-Stokes 变体”补充限定为“带光滑外力变体（2026.09）”，并视篇幅提及 2026.11 无外力后续进展。 |
| V1-05 | 执行摘要 L19 | `无监督独立多智能体架构会将错误放大高达 17.2 倍（中心化验证可压至 4.4 倍）；当单智能体基线准确率超过约 45% 时，盲目加智能体往往产生负收益（β = -0.408）；可并行任务最高可获 +80.9% 增益，而强串行规划任务在所有多智能体架构下反降 39%–70%。UC Berkeley MAST 研究亦指出，开源多智能体框架高达 41%–86.7% 的失败源于架构设计与验证缺失` | ❌ | 前半段 Google Research/DeepMind/MIT `arXiv:2512.08296`（2025.12）**全部精确无误**。**但后半句混用概念**：MAST（`arXiv:2503.13657`, NeurIPS 2025）中的 **`41%–86.7%` 是 7 个开源多智能体框架的整体任务失败率**，而非“失败中源于架构设计与验证缺失的占比”。（按表格，系统设计 44.2% + 验证失效 23.5% = 67.7%，智能体间失调 32.35%。） | 改为：“UC Berkeley MAST 研究亦指出，7 大开源多智能体框架的**整体任务失败率高达 41%–86.7%**，且其中绝大多数故障源于系统设计缺陷（44.2%）、智能体间失调（32.35%）与任务验证失效（23.5%）。” |
| V1-06 | 执行摘要 L20 | `xAI Grok 4.20（共享 MoE 主干内嵌 4–16 角色辩论，成本仅增 1.5×–2.5×）、Google Gemini Deep Think（推理时原生并行假设探索）与 Moonshot Kimi K2.5（PARL 并行智能体强化学习，动态拉起百级子代理）` | ✅ | 成本区间 1.5×–2.5×、4–16 角色、Gemini Deep Think、Kimi K2.5 PARL（上限 100 子代理）均获公开资料支撑。 | 保留（可补“最高 100 子代理”避免歧义）。 |
| V1-07 | 执行摘要 L10–L14 | $\text{Agent} = \text{Model} + \text{Harness}$ 行业共识公式及 2025–2026 结构性跃迁定性判断。 | ✅ | 属于行业综合研判，与 Anthropic/OpenAI/LangChain 等 2025–2026 公开表述一致。 | 保留。 |

---

### 3.1 第一部分：概念界定与核心张力（L24–L63）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-08 | 1.1 L28 | `OpenAI 在 2026 年初 Harness Engineering 一文中明确了这一隐喻` | ⚠️ | 准确，但日期可更精确：OpenAI 工程博客 *Harness engineering: leveraging Codex in an agent-first world*（作者 Ryan Lopopolo）发布于 **2026 年 2 月 11 日**（`openai.com`，[搜索返回链接](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQExiDUrNoGb0QeiZANYwFxzB_5Ibn5beT2whEstzam7ZH6UNEWLMss0xjdxXRk7zRKSFmwI1mlhm0CBBPxF-m06jNUWmFW2xj-GP-jC-tDjHD84z3vWmdnIFCLvPw7sJ9PLqg==)）。 | 可将“2026 年初”精确为 `2026年2月11日`。 |
| V1-09 | 1.1 L30–L33 | Harness 四大组成（执行循环与上下文管理、物理与权限隔离含 Bubblewrap/Landlock 与 GKE Agent Substrate、编队原语与通信层、机械化反馈闭环）。 | ✅ | 概念界定准确；其中 Bubblewrap/Landlock 见 `dsh`，GKE Agent Substrate 确为 Google 开源/捐赠 CNCF 的沙盒基础设施。 | 保留。 |
| V1-10 | 1.2 L35–L44 | 单智能体四堵“硬墙”（Context Rot、串行吞吐与 3–5 窗口注意力极限、环境写冲突、自我确认偏误）与破局机制。 | ✅ | “3–5 个并行窗口注意力极限”与 OpenAI Symphony 披露一致；“上下文腐烂”与 Chroma/Anthropic/Huntley 等行业论述一致。 | 保留。 |
| V1-11 | 1.3 L46–L63 | 五维分析标尺 Mermaid 流程图（控制拓扑、状态与上下文共享、物理与权限隔离、验证闭环与神谕、协同层次）。 | ✅ | 框架自洽、语法合法，无事实错误。 | 保留。 |

---

### 3.2 第二部分：主流商业与开源 Agent Harness（L67–L170）

#### 2.1 Anthropic Claude Code（L69–L82）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-12 | 2.1 L81 | `成员间通过 TeammateTool 与持久化的 JSON 收件箱（.claude/teams/）互发消息……围绕 ~/.claude/tasks/ 中的共享依赖任务列表协同推进` | ❌ | **路径偏差**：据 `harness-audit` 核查（`aquallc.jp` / `ai-revolution.co.jp` / `claude.com`），Agent Teams 收件箱实际位于**用户主目录 `~/.claude/teams/{team-name}/`**（含 `config.json` 与 `inboxes/{agent-name}.json`），与 `~/.claude/tasks/{team-name}/` 同级，**不是**项目级 `.claude/teams/`。<br>**❓ 局部待核**：`TeammateTool` 更多见于早期/系统提示词或社区讨论，官方文档核心围绕 Agent Teams 与目录约定，建议核对最新官方 CLI 暴露工具名。 | 将 `.claude/teams/` 改为 **`~/.claude/teams/{team-name}/`**；对 `TeammateTool` 注明“早期/内部概念名”或核对最新官方工具名。 |
| V1-13 | 2.1 L73–L80, L82 | 三阶架构：Subagents（`Task` 工具、只读 `Explore`、`Plan`、`general-purpose`、`.claude/agents/` 与 `~/.claude/agents/`、`--worktree`、`/batch` 5–30 并发、`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`、in-process / `tmux` / `iTerm2`）。 | ⚠️ | 以上功能全部核实为 ✅（含 `--worktree`/`-w` 与 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`，见 `claude.com`：[搜索链接](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEi-PBpLXDN13NVB78UlsLF13f7ram2dTjT03BoY2WXKqwF4e6EfdEkv_Yr9ldw-zSmWcIs896rZYZ5g3_edddJXY0h8BGLu9Y_eurpEsHIzJkUyXoI1LfPDYa4Y6yN9Nm7)）。**但截至 `2026-12` 存在两项重要演进遗漏**：① `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`（v2.1.219 起默认 **3**，已支持嵌套与 Prompt Cache Fork）；② **Dynamic Workflows** 已于 **2026-05** 发布（JS 脚本后台运行，默认最大并发 16、单次最多 1,000 子代理）。另注：实验性 Advisor（`advisor_20260301`）计划于 **2027-01-05 默认关闭**（[claude.com 链接](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGSrWiG-R8TvuA5l3ReoTeE3CHFCoV_RZFxbMkcWIeLI-4aUHxlZMymDEk7fxrZiLUIVgMPKkoVCXxuJ3MbMFg-uvu2wW0LadNOD_pn-VrbWY6XWudCTIIAcc5C5tJU50qLeMku-mxXxe9Wnzmt-i0Sz9n_TU9Lw1_sarU=)）。 | 保留原有三阶架构，补充 2026 年中新增的**嵌套深度默认 3（v2.1.219）**与 **Dynamic Workflows（2026-05）**，使内容反映 2026-12 最新现状。 |

#### 2.2 OpenAI Codex 生态、Agents SDK 与 Symphony（L86–L100）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-14 | 2.2 L90–L92 | Codex App/CLI：`$CODEX_HOME/worktrees`、Setup Scripts、Automations、显式 Subagents（`agents.max_threads`、`agents.max_depth`）。 | ✅ | 全部核实（`github.com` / `morphllm.com` / `zenn.dev`）。还可补充内置角色 `default`/`worker`/`explorer`、`.codex/agents/*.toml`、`agents.max_depth` 默认为 `1`、以及 `spawn_agents_on_csv` + `report_agent_job_result`。 | 保留，可酌情补充默认 `max_depth=1` 与 CSV 批处理原语。 |
| V1-15 | 2.2 L93–L96 | OpenAI Agents SDK：`Handoffs`（`transfer_to_*`，护栏默认作用于首尾节点）与 `Agent.as_tool()`。 | ✅ | 全部核实（`github.io` OpenAI Agents SDK 文档）。注：SDK 亦支持 Tool Guardrails 且输入护栏可按配置在目标代理触发，原文已写“**默认**”故表述严谨。 | 保留。 |
| V1-16 | 2.2 L97–L100 | Symphony：`SPEC.md`、Elixir/BEAM 监督树、Linear 看板驱动、注意极限 3–5 会话、“合入 PR 产出最高提升了 500%”。 | ✅ | 全部核实（`openai.com` / `github.com` / `halmob.com`）。精准口径为 OpenAI 内部团队接入**前 3 周** landed PR 最高提升 500%。 | 保留，建议补注“前 3 周”与“2026 年初开源”。 |

#### 2.3 Google Antigravity（L104–L116）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-17 | 2.3 L104–L116 | 五级原语（`invoke_subagent`/`define_subagent`/`send_message`、`/boost`、`run_workflow` + `with_budget`/`tokens_used`/`trajectory()`、`/swarm` 休眠零 Token、`/teamwork` 含 Sentinel/Critic/Challenger/Auditor）；Gemini 4 Neon/Carbon/Hydrogen、`Orchestrator`、Cloud Run、GKE Agent Substrate。 | ⚠️ | 整体架构与命名**核实准确**（`antigravity.google` / `google.com` / `arxiv.org`；GKE Agent Substrate 已捐赠 CNCF）。**❓/⚠️ 细节提示**：`with_budget`、`tokens_used`、`trajectory` 等接口部分仍位于 **`google.antigravity.beta.workflows`**（beta 命名空间），且 `/teamwork` 已吸收 *Stellar Colosseum*（2026.09）能力为 “Long Proof”。 | 保留主体，建议补充说明 `run_workflow` 部分预算/轨迹 API 仍具 **beta** 演进属性，并可补注 `/teamwork` 的 “Long Proof” 进展。 |

#### 2.4 Pi（`pi-coding-agent` / OpenClaw 内核）（L120–L129）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-18 | 2.4 L120–L129 | Mario Zechner（badlogic）、`earendil-works/pi`、OpenClaw 底层内核、4 个原子工具（`read`/`write`/`edit`/`bash`）、无内置 Todo/Plan/MCP/Subagent、`pi-ai` / `pi-agent-core` / `pi-coding-agent`、TS 扩展、SDK/RPC/`tmux`。 | ✅ | 全部核实（`github.com` / `npmjs.com` / `pi.dev`）。注：原仓库为 `badlogic/pi-mono`，后迁至 `earendil-works/pi`（npm `@earendil-works/pi-coding-agent`，获 Earendil Inc. 支持）。 | 保留，可补注仓库从 `badlogic/pi-mono` 迁移至 `earendil-works/pi` 的背景。 |

#### 2.5 DeepSeek Harness（`@deepseek-ai/dsh`）（L133–L143）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-19 | 2.5 L133–L140 | MIT 开源、Cordis 微内核、LIFO 可逆副作用（`ctx.effect()`/`ctx.on()`）、三角色接缝热切 Bubblewrap/Landlock、`subagent`、`subagent_fork`（跨调 `subagent-claude-code`/`subagent-codex`、Append-Only 日志）。 | ⚠️ | 核心架构（Cordis、LIFO 清理、`subagent_fork`、Append-Only 日志、`dsh-agent-team`、跨后端调度）**依然成立**。**但在 `v0.4.0-rc.1`（2026-12-26）存在多项重大破坏性变更**：① Cordis 服务键分隔符由 `.` 改为 `:`；② `ctx.on()`/`ctx.once()` 弃用布尔简写、强制 `EventOptions`；③ `AgentLoop.create` 重构为 `agents.create` / `AgentFactory.start`；④ 移除 subagent 结构化输出协议与 `@deepseek-ai/dsh-agent-tool-presentation`（[findgoodai.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF6IVq_arL1QB2rLU06SA-fthBJFejhmV8hDaE9UYe24X0Ne7B544_KivsXDJt_EzgbPaIstoj-HzmE9ijBRwUOr52_Ki8_QZyWYN0H2HKOnujlyKqiVXEqHrCU7TZgEQ44Vj1ScD7ek4XgWXFYx)、[windowsforum.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHx5UFzYsk532fQSUNIlXmWpBfJyxyuBHtCKNA06jSavuZJ87rxZPqwprEhF3zd4uCkqnrS8QEpkgpMcyzfQRA6nAKDjRJMC8hb6WieP5ZWBe6BE61SVll85i29t9gLNYXakgXemyP1_Tfi3WkXQO9zqUdqITM_QRlJEzUdzCmfY2yEPjvSr589XtG8kOqzOCtUeorgKTK8bhjTlhjD4tKnkBV3yaA=)）。 | 保留架构原理，补注 `v0.4.0-rc.1`（2026-12-26）在 Cordis 事件选项、服务键分隔符及 Agent 工厂 API 上的破坏性重构。 |
| V1-20 | 2.5 L141–L142 | `workflow（模型自写 JS 编排）……调用 agent、pipeline、parallel、phase、log`；`ralph（目标不变、代理换新）……同时支持实验性 Agent Teams 协作插件` | ⚠️ | **重大变更（历史设计）**：据 `harness-audit` 与补核确认，`@deepseek-ai/dsh` 在 `v0.4.0-alpha.1`（2026-12-23）与 **`v0.4.0-rc.1`（2026-12-26）** 已从核心发行版**彻底移除原生 `workflow` 与 `ralph` 工具**（清理早期技术债、回归可扩展微内核）。若需 Ralph 循环，现须改用社区维护的外部插件（如 `ralphflow-dsh`，[github.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEjDTx1yNwq9Fy_nXw-lVuvdLimus2_1UByXm4XypJZD7pCbx9PpiDJX9eq9QxjVhl4wDIlfJICnopprXqcK15jI7xWJYQ_zMa3FBbh-csox8bIIYpG08oMrMhGdjHUi_Jq)）。`dsh-agent-team` 仍成立。 | **可保留 `workflow` 与 `ralph` 的原理解析，但必须显式标注为“早期设计（v0.3.x 及以前），已于 v0.4.0-rc.1（2026-12-26）从核心移除；现需通过社区插件（如 `ralphflow-dsh`）接入”。** |
| V1-21 | 2.5 L143 | `实现了高达 97%–99.6% 的 Prefix Cache 命中率` | ⚠️ | **❓ 局部待核 / 表述偏绝对**：社区在 DeepSeek V4 Pro/Flash 长程编码下确曾复现最高 **~99.6%** 的命中率，但未发现 DeepSeek 官方文档将 **`97%–99.6%`** 定为固定 SLA 或普遍区间（常见报道区间更宽，约 `80%–99.6%`）。 | 建议改为“在典型长会话实测中，Prefix Cache 命中率峰值可达 **97%–99.6%**（常见报道区间 80%–99.6%，非官方固定 SLA）”。 |

#### 2.6 Cursor（L147–L154）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-22 | 2.6 L151 | `让数百个并发智能体持续自主运行数周，挑战从零编写完整 Web 浏览器引擎（产出逾 100 万行代码、横跨 1,000+ 文件）` | ❌ | **运行时长偏差**：2026-01 Cursor 官方博文 *Scaling Long-Running Autonomous Coding*（[cursor.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQENHfabRLKn0w_kb0y4dZig8kJyd7haUZznG_3e3s_7Oox7xVSphLixcxU89jNQdZ8izdODQiINEtUmM1Up4UJI_KtZMs62ygxNZdbmBACQg-hKSljoflH9uU3ZVEzgVw==) / [simonwillison.net](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQECvDguPLt0vRSdZEuPt1w-T9VzXqweRNyPPMdRAOjhvEhKhxYUTJGcNyEQjnIg-pQRBNIoNTD3j7renKFfBREoHytcUpokhAbWm5mZvEhFxVNabISBSRO8PZD-w_oqloAItIPAUOCLuPITQIkBofir5U9Y5EdbwOm9x-oWRliCfCREag==)）披露 FastRender 浏览器实验连续运行**约一周（~168 小时）**，而非“数周”！（且与 v2 报告“约一周”矛盾。）其余规模（100 万+ 行代码、1,000+ 文件）核实准确。 | 将“持续自主运行**数周**”改为“**持续自主运行约一周（~168 小时）**”；可补充实验项目名 **FastRender** 及底层模型（GPT-5.2 等）。 |
| V1-23 | 2.6 L152–L154 | 20 并发锁退化至 2–3、乐观并发规避风险、`Planners → Sub-planners → Workers → Judges`、Cursor 3.0（Subagents、`/multitask`、Agents Window、Git Worktrees）。 | ✅ | 全部核实准确（Cursor 3.0 于 **2026-04** 发布，见 `cursor.com` / `impress.co.jp`）。 | 保留，可为 Cursor 3.0 补充发布日期 `2026.04`。 |

#### 2.7 Devin（Cognition）（L158–L170）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-24 | 2.7 L158–L170 | Walden Yan *Don't Build Multi-Agents*（2025.06）、*Multi-Agents: What's Actually Working*（2026.04）、无共享上下文 Devin Review、“Smart Friend”模式、只读 Subagents。 | ✅ | 全部核实准确（`cognition.com`）。另可补充：Cognition 已于 **2025-07** 收购 Windsurf 并于 **2026-06** 推出 **Devin Desktop** / **Devin Local**。 | 保留；建议在末尾顺带补一句 Windsurf 并入 Devin Desktop 的生态动态，与 2.8 节呼应。 |

---

### 3.3 第二部分 2.8 重要生态补充（L174–L194）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-25 | 2.8A L179 | **Gas Town / Gas City**（Steve Yegge）：20–30 异构代理、`The Mayor`、`Polecats / Rig Workers`、Git 持久化账本 `Beads`、Worktrees、身份邮箱。 | ✅ | 全部核实准确（`github.com` / `gascity.com` / `medium.com`）。 | 保留。 |
| V1-26 | 2.8A L180 | **Oh-My-OpenCode (OmO)**：`Sisyphus` 中央协调者、多模型专家花名册、集成终端复用器 `cmux`。 | ✅ | 全部核实准确（`cmux.com` / `zenn.dev`）。 | 保留。 |
| V1-27 | 2.8A L181 | **Roo Code Boomerang Tasks**：Orchestrator 模式挂起父代理、派发 Architect/Code/Debug 子任务并弹回结果。 | ✅ | 全部核实准确（Roo Code docs；后续演进为内置 Orchestrator Mode）。 | 保留。 |
| V1-28 | 2.8A L182 | **OpenHands（原 OpenDevin）**：事件流（Event-Stream）架构、Delegation 委派机制。 | ✅ | 准确。最新演进已升级至 **Software Agent SDK (V1)**（Pydantic Append-Only EventStream + `TaskToolSet` 层级/并行委派）。 | 保留，可补充一句 SDK V1 演进。 |
| V1-29 | 2.8B L185 | **GitHub Copilot Agent HQ & Mission Control**：跨厂商多代理看板、PR/Actions 治理、Mid-Run Steering、`agents.md`。 | ✅ | 全部核实准确（`github.com` / `github.blog`）。注：原文写作小写 `agents.md`，仓库规范通常为 `AGENTS.md`（建议与全文统一）。 | 保留，并统一大小写为 `AGENTS.md`（见第四节一致性）。 |
| V1-30 | 2.8B L186 | **Sourcegraph Amp**：沙盒执行环境 `Orbs`、二审高推理子代理 `Oracle`。 | ✅ | 全部核实准确（`ampcode.com`；Oracle 早期基于 o3，后演进支持 GPT-5 等前沿推理模型）。 | 保留。 |
| V1-31 | 2.8B L187 | **Factory Droids & Missions**：`/missions` 里程碑拆解、隔离 Git Worktrees 并行执行自定义 Markdown Droids。 | ✅ | 全部核实准确（`factory.com`）。 | 保留。 |
| V1-32 | 2.8B L188 | **AWS Kiro**：规范驱动开发（`requirements.md` → `design.md` → `tasks.md`）、事件驱动 **Agent Hooks**。 | ✅ | 全部核实准确（`kiro.dev` / `amazon.com`；位于 `.kiro/specs/<name>/`）。 | 保留。 |
| V1-33 | 2.8B L189 | **Google Jules**：列为现行商业“云端异步虚拟机外包代理”（含音频变更日志与 PR）。 | ⚠️ | **即将关停（已过时）**：Google 官方于 **2026-10-29** 在 `jules.google` Changelog（[链接](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGD-Yvg-lW-54uAANuG_WfZ_Nkjt9Q-ymuQjyJTLOFYD6v8eaFo9pBppqZqCEL_s7yrdIWsEMKMUJGjY8p-KrxuyUIozil7kLmCTjTo6hXD2t5TCfybj19_CRA=)）宣布 Jules 下线：**2026-11-11 只读，2026-12-31 彻底关停**，智能体编码能力整合进 Google Antigravity。音频变更日志与 20GB 云 VM（2025-08）确为历史特性。 | **可保留作为云端异步 VM 外包代理代表，但必须标注“已于 2026-10-29 宣布关停（2026-11-11 只读，2026-12-31 终止服务），能力并入 Google Antigravity”。** |
| V1-34 | 2.8B L189 | **Windsurf Cascade**：仍以独立现行产品列为商业代表。 | ⚠️ | **收购/更名/下线（已过时）**：2025-07-11 OpenAI 收购破裂并由 DeepMind 授权/吸纳核心团队；**2025-07-14 Cognition 收购 Windsurf**；**2026-06** Windsurf 编辑器更名为 **Devin Desktop**（`windsurf.com` 重定向至 `devin.ai`），**Cascade 已被淘汰并由 Devin Local 替代**（`promptquorum.com` / `infoworld.com` / `techcrunch.com`：[链接](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFYs9RzOy3AQdUt3bLWRIh6_x02W_LcIIIQyNxe0Hgc_ZZnUoZHMy1URCbRclsQv2OanqDnvV66eqg-oQFcB68D2ybw-Ynj1Ong0d3VUS5adTEeAOcs888Z6HmXMUJnXfmPxT2X09XASJF9EsG0HkrcFcg=)）。 | **可保留为历史设计案例，但必须标注“Windsurf 已于 2025-07 被 Cognition 收购，2026-06 更名为 Devin Desktop，原 Cascade 智能体已下线并由 Devin Local 取代”。** |
| V1-35 | 2.8C L192 | **ByteDance Trae Agent**：开源内核、TTS 最优解搜索（生成 → Pruner → 测试验证 → Selector & Voting）、刷新 SWE-bench Verified。 | ✅ | 全部核实准确（`arxiv.org` / `github.com` / `swebench.com`；SWE-bench Verified 75.20% Pass@1）。 | 保留，可补具体成绩 `75.20% Pass@1`。 |
| V1-36 | 2.8C L193 | **Alibaba Qwen Code**：`/coordinate` Agent Team Runtime、只读调研工作流、唯一 `Designated Writer` 绑定 Git Worktree、共享任务列表、Agent View 标签页。 | ✅ | 全部核实准确（`github.com`；属实验性功能）。 | 保留，可补注“实验性”。 |
| V1-37 | 2.8C L194 | **Manus**：CodeAct 范式、`Analyze → Plan → Execute → Observe` 循环、文件持久化记忆。 | ⚠️ | 技术架构核实为 ✅（含 `todo.md` 持久化记忆）。**重要商业动态遗漏**：2025-12 Meta 约 20–25 亿美元收购案于 **2026-04-27** 被中国监管否决并在 2026-06 剥离，**2026-08 起 Manus 恢复独立运营**并完成 5 亿美元+ 融资（`wikipedia.org` / `thenextweb.com` / `aawsat.com`）。 | 保留技术描述；如涉及商业归属定位，建议简注“2026-08 起恢复独立运营”。 |

---

### 3.4 第二部分 2.9 横向对比总表（L198–L212）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态 | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-38 | 2.9 L202 | Claude Code 行 | ✅ | 与 2.1 主体一致（`/batch` 5–30、`--worktree`、`tmux`、`.claude/agents/`）。注：若补入 Dynamic Workflows（2026-05）与嵌套深度 3，可同步更新。 | 保留（可按 2.1 更新）。 |
| V1-39 | 2.9 L203 | Codex / Symphony 行 | ✅ | 与 2.2 一致（`$CODEX_HOME/worktrees`、Elixir/BEAM、PR 提升最高 500%）。 | 保留，可补注“前 3 周”。 |
| V1-40 | 2.9 L204 | Google Antigravity 行 | ✅ | 与 2.3 一致（五级梯度、休眠零 Token、`with_budget`、GKE Substrate）。 | 保留（可补注 beta 属性）。 |
| V1-41 | 2.9 L205 | Pi / OpenClaw 行 | ✅ | 与 2.4 一致（4 工具、TS 扩展、树状会话）。 | 保留。 |
| V1-42 | 2.9 L206 | DeepSeek Harness (`dsh`) 行：`Subagent / Fork / JS Workflow / Ralph / Teams`；`97–99.6% Prefix Cache` | ⚠️ | **两项必改**：① 原生 `JS Workflow` 与 `Ralph` 已于 `v0.4.0-rc.1`（2026-12-26）从核心移除；② `97–99.6%` 非官方固定区间，为社区长会话实测峰值。 | 改为 `Subagent / Fork / Teams（Workflow、Ralph 为 v0.3.x 历史设计，v0.4.0-rc.1 已移除）`；缓存改为“实测峰值可达 97–99.6%”。 |
| V1-43 | 2.9 L207 | Cursor 行 | ⚠️ | 总体准确，但对应 L151 正文“数周”错误需修正；另可补 Cursor 3.0 / FastRender（~1 周）信息。 | 保留表格精炼表述，确保与 2.6 修订一致。 |
| V1-44 | 2.9 L208 | Devin (Cognition) 行 | ✅ | 与 2.7 一致。 | 保留。 |
| V1-45 | 2.9 L209 | Gas Town (Yegge) 行 | ✅ | 与 2.8A 一致。 | 保留。 |
| V1-46 | 2.9 L210 | GitHub Mission Control 行 | ⚠️ | 与 2.8B 一致；但 `agents.md` 建议统一为 `AGENTS.md`。 | 统一大小写 `AGENTS.md`。 |
| V1-47 | 2.9 L211 | Qwen Code 行 | ✅ | 与 2.8C 一致。 | 保留。 |
| V1-48 | 2.9 L212 | ByteDance Trae Agent 行 | ✅ | 与 2.8C 一致。 | 保留。 |

---

### 3.5 第三部分：前沿实验室内部大规模集群实践（L216–L322）

#### 3.1 OpenAI（L220–L243）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-49 | 3.1 L222–L235 | 2026-09-08 *On the Navier–Stokes Millennium Prize Problem*：~10,000 代理、88 小时、1300 亿输出 Token、“数百万条”消息、Codex 跨群异花授粉、GPT-6 Astra 17h Lean 形式化（`NavierStokesAndEuler`）、Buckmaster & Alpöge 优先权争议。 | ⚠️ | **9 月核心数字与架构属实**（专项为约 **270 万条消息**；跨题目总计 3000 亿 Token / 490 万消息；OpenAI 官方 [openai.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFvq8RCIa7XVuCZI3MbLgYLpkwoS9x_I-g0lsjTLffCZnupAbX1cttcVRboo58RkbcNnAIfsfd-KqB47LL0w8NpQaHYyTNr5db0mfV-8jm9pZNcsvoMNBJRRSilf_P0Zt6rUE3g0ic=) 与 [github.com/openai/NavierStokesAndEuler](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG9R0FcuIqkT1Nhvs1NbVDKF_zBz36umOz7Ui_RPyR_NZt9HM2KhuEnNEZJZmvNDyxFxY7TfKp7DLHl-xsNDNQetIbG-GBoJyMaGkH8N85X6uiS7R7bmdZEcsVnUQr7e1-H40Gt) 证明的是 Fefferman 官方描述中**C/D 带光滑外力**条款及无外力 Euler 构造）。<br>**重大后续遗漏**：**2026-11-20**，Tristan Buckmaster（NYU）与 Levent Alpöge（Anthropic）发布 79 页预印本 + Lean 4 代码包（约 60 万行），声称实现**无外力（unforced）3D Navier-Stokes 有限时间爆破**；但学界指出初始发布缺少关键数值证书/区间算术核验，仍在待验状态（[explainx.ai](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEpxtSzV9H2YjsCJR599x3xSTtUztDbnYe4bKnVqwqYx4UIsvDAtmNUYm558h-j_rzjOdXTTyA5sgLUHwfoH-S91iyvdjnjR9BKU1us5caXPs0P9yLT7Ea8dewdWcJUpu4htWWb_s3QZmn1vBYlSlSXAG3xpR9kCt9fHfTwIl9ioVIXbUhhrXYpu0A9uURYmgaLyjC7sV1MdPyp3EKpxFi-)、[thenextweb.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG42avwj3-ViVJ-XwtWvwpcB8uD9g6kYmKxl-VRDSYGaAV8rQzno8pw4xku_SD9LiViHYFtsFKa-rSTj0vUBSj0l5iTqADAZVq3Hi6v0TGDnjfOI0m0jjgd91ExvfMIY3WSV0tdG9NvA5ERwguwgzJABOMfLu8xKVE_hKIp63WXIA-6K4CB5hw=)）。 | ① 明确标注 9 月成果为**带光滑外力（C/D）变体**；② “数百万条”精确为**约 270 万条**；③ 补充 **2026-11-20 Buckmaster–Alpöge 无外力预印本**及“关键数值证书待补全复验”现状；可补注 OpenAI 声明不申领百万美元千禧年奖金。 |
| V1-50 | 3.1 L223 | `2026 年 5 月 20 日……推翻了保罗·埃尔德什 1946 年提出的平面单位距离猜想，并在 10 月批量开源了数百篇 AI 生成的数学论文。` | ⚠️ | Erdős 猜想反证**准确**（Noga Alon、Timothy Gowers 等已发综述验证）。**10 月批量开源可精确化**：`2026-10-06` 首发 **722 篇**，`2026-10-07` 因基础论文 *Algebraicity of Weil classes on split abelian eightfolds* 符号错误撤回该文及 2 篇依赖论文（共撤 3 篇），**余 719 篇**（约 300 篇 / ~42% 带 Lean 4 形式化覆盖；注意公开报道未独立证实全部 300 篇均“零 `sorry`”）。 | 建议将“数百篇”细化为“2026-10-06 首发 722 篇（次日因符号错误撤回 3 篇后余 719 篇，其中约 300 篇附 Lean 4 形式化结果）”。 |
| V1-51 | 3.1 L237–L243 | 案例二：Harness Engineering（Ryan Lopopolo、2025.08 底起 5 个月、3→7 人、零人工代码、~100 万行、~1,500 PR、~100 行 `AGENTS.md`、Linter+密封 CI、后台熵减）。 | ✅ | 全部核实准确（发布于 **2026-02-11**，`openai.com`）。 | 保留，可将“2026 年初”精确为 `2026年2月11日`。 |

#### 3.2 Anthropic（L247–L269）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-52 | 3.2 L249–L257 | 案例一：Boris Cherny 5 本地终端 Worktree + 5–10 Web/移动端会话“Multiplexing”（Sholto Douglas 命名，单日峰值 ~150 PR）；迁入 Claude Projects 云端协调者 + `auto mode`；*How AI is transforming work at Anthropic* 调研发现。 | ✅ | 全部核实准确（`anthropic.com` / `claude.com`；2026-12 Cherny 披露约 **95%** 工作已迁至云端 Claude Projects 并配合 `auto mode` 与 `/verify`）。 | 保留，可补充“约 95% 工作迁至云端”及 `/verify` 细节。 |
| V1-53 | 3.2 L259–L266 | 案例二：Nicholas Carlini 16 并行 Claude Opus 4.6、2 周 ~2,000 会话、近 **20 亿 Token**、~$20,000、10 万行 Rust C 编译器、x86/ARM/RISC-V 编译通过 Linux 6.9、99% GCC Torture Test、Doom；Docker + Git 锁 + GCC 神谕。 | ⚠️ | 主体全部核实准确（2026-02 发布，`anthropic.com`，另编译 FFmpeg/SQLite/PostgreSQL/Redis）。**数字精度微调**：总 Token 消耗为 **约 20 亿输入 Token + 1.4 亿输出 Token**（而非总计近 20 亿）。 | 将“消耗近 20 亿 Token”精确为“消耗约 **20 亿输入 Token + 1.4 亿输出 Token**”。 |
| V1-54 | 3.2 L268–L269 | 案例三：Multi-Agent Research System（2025.06），Opus Lead + Sonnet Subagents、“搜索即压缩”、Effort Scaling。 | ✅ | 全部核实准确（Claude Opus 4 + Sonnet 4，内部基准较单 Opus 4 提升 **90.2%**，Token 消耗约 15×）。 | 保留，可标明“Claude 4 时代（2025.06）经典架构”及 90.2% 提升数字。 |

#### 3.3 Google / Google DeepMind（L273–L282）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-55 | 3.3 L275–L277 | **AlphaEvolve**：Gemini Flash + Pro 进化种群、48 次标量乘法 $4\times 4$ 复矩阵乘法（破 56 年 Strassen 纪录）、11 维接吻数、有限域 Kakeya 猜想、Borg / TPU / LLM 训练内核。 | ✅ | 全部核实准确！① 2025-05 首发（Borg 回收约 0.7% 全球算力、FlashAttention 内核加速等）；② 2025 下半年与 Terence Tao、Javier Gómez-Serrano 合作中，AlphaEvolve 确实在“generalizer mode”下为**有限域 Kakeya/Nikodym 问题**发现了新的一般构造与无限族（再由 Gemini Deep Think 校验、AlphaProof Lean 形式化，[decrypt.co](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG75B2zs7yj6au_THHkJxoFtW3RJT3vGaav9oiG4hXMsBkNTTbZCIgQDel-BkjmSQj08BMM0MV6vdsKUu-ytpx9KttF8dO2Nsvh3fEL-jtWNYwXtdhHdMrTq_lpoJzFpX01aLm3tzYx4VSlAGeEXZHZvSa18Rp0MRaWmK_LGhJ5T85AD1I-Vll1UOpCiq5Iug==) / [arxiv.org](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHPLKqLG4hBM6IN-JuM55WHRJltJBBQBBrcUdplF33_l2jVRMO3bEMWrJDaWi7__phSrRCg5LUfdpQoi7qdYjozoosUWlE8iYU-iFO2E7ZPbYqOUk8G2A_jRQ==)）。 | 保留；建议标注 AlphaEvolve 首发时间 `2025.05`，以及 Kakeya 新构造属 `2025 下半年`后续成果。 |
| V1-56 | 3.3 L278–L282 | **Gemini Deep Think 与 Aletheia**（FirstProof 6/10、主动认错）；内部 **Cider / Critique / Passerine / FlowAgent**。 | ✅ | 全部核实准确（Aletheia 基于 **Gemini 3 Deep Think**，2026-02 发布，在 **FirstProof 首批** 10 题中解出 6 题 [2/5/7/8/9/10]；Passerine/FlowAgent 为 Pat Rondon 等 Google 研究成果）。 | 保留，明确标注 Aletheia 为 `2026.02` **首批** FirstProof 6/10。 |

#### 3.4 xAI / Grok（L286–L296）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-57 | 3.4 L286–L296 | `grok-4.20-multi-agent`、共享约 3T 参数 MoE 主干、成本 1.5×–2.5×、4 角色（Grok/Harper/Benjamin/Lucas 反对派）与 Heavy 16 角色。 | ⚠️ | `grok-4.20-multi-agent` API ID **已核实真实存在**（带日期快照 `grok-4.20-multi-agent-0309`，经 `POST /v1/responses` 调用，`reasoning.effort` `low`/`medium` 为 4 代理、`high`/`xhigh` 为 16 代理，[grok.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHeO5b1J8iKkh2UayR60yDiiuQXNmP5Uq7D2krWRWs6SlL_tZD8BtIh0tJad5Vdk3rQIaef2_oJQTWfyUXPZqZYr0IRhrxpF3UaW18C8TqkWGT_EGAQJpZFGU9wnS0ZGgPDWJgcXbIn-MrJqdg3G7RtQppdEP_fJUGPnw==) / [mixroute.ai](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH_8iJRZNFVpOoGSEnwVwUdiAYMS3Imp9aXCMQKbA-_WzI1MXhj4B1Gyxh4j7k2N4_aAw7TqHkj6QYNn7nMFeuAUWt-nyMx8gqN18Om1KP6zJWyr4wPjbTMXCUKo1rTXYJCCi2X_A3yoXI_RaNhELDae_GjAGg==)）。<br>**❓ 局部需加注来源边界**：① “约 3T 参数 MoE”为**业内估算而非 xAI 官方白皮书披露**；② 四个拟人化角色名（尤其 Lucas “反对派” vs 部分资料称创意/UX）主要来自**社区日志观察与演示解析**。 | 保留架构洞察；给“约 3T 参数 MoE”加注“据业内估算”，给 4 角色拟人名加注“据公开演示日志与社区解析”。 |

#### 3.5 模型级原生协同新范式（L300–L305）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-58 | 3.5 L304 | **Moonshot Kimi K2.5（2026.01）**：PARL 并行强化学习、“动态拉起数十至百级并行子智能体、执行**数千次**并发工具调用，实现数倍端到端加速”。 | ❌ | PARL、1T MoE、百级子代理均准确，**但“数千次并发工具调用”偏夸张**：技术报告明确上限为**最多 100 个子代理、约 1,500 次并行工具调用**，端到端最高 **4.5× 加速（耗时降 80%）**（`arxiv.org` / `digitalocean.com`, 2026-01）。 | 改为“动态拉起**最多 100 个并行子智能体**、执行**约 1,500 次并行工具调用**，实现最高 **4.5× 端到端加速**”。 |
| V1-59 | 3.5 L305 | **DeepSeekMath-V2（2025 底）**：Generator–Verifier 自验证双模型闭环。 | ✅ | 全部核实准确（**2025-11** 开源，基于 `DeepSeek-V3.2-Exp-Base`、128K 上下文，IMO 2025 / CMO 2024 金牌级、Putnam 2024 118/120）。 | 保留，可将“2025 底”精确为 `2025年11月` 并酌情补充成绩。 |

#### 3.6 前沿实验室大规模集群实战横向总结（L309–L322）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态 | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-60 | 3.6 L313 | OpenAI Navier-Stokes 行 | ⚠️ | 需明确为**带光滑外力变体**、补充专项约 270 万条消息及 2026-11-20 无外力后续进展。 | 同步 3.1 修订。 |
| V1-61 | 3.6 L314 | OpenAI Harness Eng. 行 | ✅ | 与 3.1 案例二一致（3→7 人、5 个月、100 万行、~1,500 PR）。 | 保留。 |
| V1-62 | 3.6 L315 | Anthropic C 编译器 行 | ⚠️ | 总消耗需精确为“约 20 亿输入 + 1.4 亿输出 Token”（~$20k 正确）。 | 同步 3.2 案例二微调。 |
| V1-63 | 3.6 L316 | DeepMind AlphaEvolve 行 | ✅ | 与 3.3 一致。 | 保留。 |
| V1-64 | 3.6 L317 | DeepMind Aletheia 行 | ✅ | 与 3.3 一致（可标明 FirstProof **首批** 6/10）。 | 保留，补“首批”。 |
| V1-65 | 3.6 L318 | xAI Grok 4.20 Heavy 行 | ✅ | 1.5×–2.5× 与 4–16 并发角色核实支撑（“反对派 Lucas”同 3.4 建议加注来源性质）。 | 保留。 |
| V1-66 | 3.6 L319 | Moonshot Kimi K2.5 行：`千级并发工具调用加速` | ⚠️ | 与 L304“数千次”表述略不一致且偏模糊；精确值应为**约 1,500 次并行工具调用、最高 4.5× 加速**。 | 改为“上限 100 子代理 / ~1,500 次并行工具调用 / 最高 4.5× 加速”。 |

> 附注：3.6 节末 `IMPORTANT` 框“神谕定律（The Oracle Law）”（L321–L322）为作者综合提炼的核心规律，逻辑自洽、无事实性错误。

---

### 3.6 第四部分：工程模式、学术论文与“科学边界”（L326–L431）

#### 4.1 七大主流工程协同模式图谱（L328–L386）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-67 | 4.1 L330 | 引用 Anthropic *Building Effective Agents* 与 *Effective Harnesses for Long-Running Agents*。 | ✅ | 两篇均真实准确（分别发布于 `2024.12`、`2025.11`，`anthropic.com`）。 | 保留。 |
| V1-68 | 4.1 L332–L378 | 七大模式 Mermaid 流程图。 | ✅ | 图表语法正确，涵盖 7 种典型原型。 | 保留。 |
| V1-69 | 4.1 L380 | 模式 1 代表工具含 `DeepSeek workflow`。 | ⚠️ | `dsh` 原生 `workflow` 已于 `v0.4.0-rc.1`（2026-12-26）从核心移除。 | 标注 `DeepSeek workflow（早期 v0.3.x 历史设计）`。 |
| V1-70 | 4.1 L382 | 模式 3 含 Geoffrey Huntley **Ralph Wiggum Loop**、Anthropic 两阶段框架（`init.sh` + **`feature-list.json`** + `claude-progress.txt` + Puppeteer）与 `DeepSeek Harness 原生内置的 ralph 工具`。 | ⚠️ | 三处精细修正：① **文件名微瑕**：Anthropic 官方博文（[anthropic.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHW-6pFwKCKaffzEKH3rXNTDq_gdRBG0GMhWWHorzq_jvMya_VnbVAI7WyFdp7JCIUhuIsrclj9khq6bVpIoD4oULxUx4qKpEmC_10uNvJcxwmTfWIbb6ztVZ2kKYeBT9dMGcDWLrUHYEJSBQDKPLkUVyoBYwv8_8Be2JZXLdu4N3wyDN4=)）使用 **`feature_list.json`（下划线）**，而非连字符 `feature-list.json`；② **DeepSeek `ralph` 已移除**（v0.4.0-rc.1）；③ Ralph Wiggum Loop（`TODO.md` / `prd.json` / `PROMPT.md`）准确。 | 将 `feature-list.json` 改为 **`feature_list.json`**；将“原生内置的 `ralph` 工具”改为“早期 v0.3.x 曾内置 `ralph`（v0.4.0-rc.1 已移除，改由社区插件提供）”。 |
| V1-71 | 4.1 L381, L383–L386 | 模式 2、4、5、6、7 代表系统归类。 | ✅ | 各代表产品与原语分类合理准确。 | 保留（可顺带核对 L383“Cursor 百万行架构”与 L151 修正后口径一致）。 |

#### 4.2 关键学术发现：定量科学边界（L390–L422）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-72 | 4.2 L394–L404 | Google Research/DeepMind/MIT *Towards a Science of Scaling Agent Systems*：17.2× vs 4.4×、~45% 饱和阈值、$\beta = -0.408$、可并行 +80.9%、强串行 -39%～-70%。 | ✅ | 全部核心数字完全精确！论文 `https://arxiv.org/abs/2512.08296`（2025.12；Yubin Kim, Ken Gu 等）。初版 180 配置（更新版 260），覆盖 5 架构 / 3 模型家族 / 4 基准（`+80.9%` 对应 `Finance-Agent`，`-39%~-70%` 对应 `PlanCraft`）。 | 保留全部结论，补充 `arXiv:2512.08296`、`2025.12` 及基准名 `Finance-Agent` / `PlanCraft`。 |
| V1-73 | 4.2 L406–L414 | UC Berkeley MAST *Why Do Multi-Agent LLM Systems Fail?*：7 框架、1,600+ 轨迹、41%–86.7% 失败率、3 大类（44.2% / 32.3% / 23.5%）与 14 子模式。 | ✅ | 高度精确！论文 `https://arxiv.org/abs/2503.13657`（NeurIPS 2025 Datasets & Benchmarks；Mert Cemri, Matei Zaharia, Ion Stoica 等）。实为 **1,642 条轨迹**、$\kappa=0.88$、7 框架（ChatDev, MetaGPT, OpenManus, HyperAgent, AppWorld, AG2, Magentic-One）。分项核验：设计类 15.7+12.4+11.8+2.8+1.5 = **44.2%**；失调类 13.2+7.4+6.8+2.2+1.9+0.85 = **32.35%**（四舍五入为 32.3%）；验证类 9.1+8.2+6.2 = **23.5%**（去掉 L413 的 `~` 即可）。 | 保留，补 `arXiv:2503.13657`、`NeurIPS 2025`、精确轨迹数 `1,642`、`32.35%` 四舍五入说明，去掉 `~6.2%` 的波浪号。 |
| V1-74 | 4.2 L415 | `近七成以上的崩溃根源在于组织拓扑与验证机制设计失当。` | ⚠️ | 与上方表格数字对应略模糊：设计缺陷（44.2%）+ 验证失效（23.5%）= **67.7%**（接近七成，非“七成以上”）；若指设计（44.2%）+ 智能体间失调（32.35%）则为 **76.5%**。 | 改为：“近七成（67.7%）的失败源于系统设计缺陷与验证失效，其余 32.35% 源于智能体间失调”。 |
| V1-75 | 4.2 L419, L421–L422 | *MetaGPT* / *ChatDev* / *SWE-Search* / *Magentic-One* / *HyperAgent* 路线定位。 | ✅ | 全部真实且定位准确（对应 arXiv ID 见附录）。 | 保留，在参考文献补 arXiv ID。 |
| V1-76 | 4.2 L420 | *Agentless*（Xia et al., 2024）：`<$1（约 $0.35–$0.70/题）` 击败众多复杂多代理系统。 | ❌ | 微小数值错误且缺基准限定：`https://arxiv.org/abs/2407.01489`（2024.07）实报 **`$0.34`**（初版 27.33%）至 **`$0.70`**（更新版 32.00%），评测基准为 **SWE-bench Lite**（非 SWE-bench Verified）。 | 将 `$0.35` 改为 **`$0.34`**，注明基准为 **SWE-bench Lite** 并补 `arXiv:2407.01489`。 |

#### 4.3 跨智能体互操作协议栈：MCP × A2A（L426–L431）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态（含来源与日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-77 | 4.3 L430 | `MCP（Model Context Protocol，Anthropic 主导）` | ⚠️ | **治理归属与规范版本已过时**：**2025-12** Anthropic 联合 Block、OpenAI 成立 Linux 基金会 **Agentic AI Foundation (AAIF)** 并将 MCP 捐赠至 AAIF；截至 `2026-12` 最新核心规范为 **`2026-07-28`**（重构为**无状态核心**：移除协议级持久会话与 `initialize` 握手，改为每请求携带 `params._meta`，新增强制 `server/discover`、支持可路由 HTTP 头及 MCP Apps 扩展，[aaif.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEGZG7bWjE4AuLXVaJEdO949SbjTDv4yPxk8OyN6C0LWJ0zBGnRAMfggCai3RS-cfqXq6F08GyyjI6oSYHklHLJ0m-hBhfJKsLbFh547q-lSEXd1pHtatGXhd7-EZYxJoXdRy5OuyiONlkMT1uxb5eNK0qjzYevlGid7BE=) / [modelcontextprotocol.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEGHhwAYPrxQVecMuVtMD7bufwEXm4ojKXK55KAUL4HMP5Smzm96G-D2vlYO96O1gkcmAr7u8sVDg6_Orz3pn_-pL8-NeLkPDCHB_xJZkcCrPR9KmpTNMSKYGs0QbHG3ouj4t5lO6MphTvI6ik=)）。 | 改为“Anthropic 发起，**2025.12 捐赠至 Linux 基金会 AAIF**”，并补注 **`2026-07-28` 无状态核心规范**。 |
| V1-78 | 4.3 L431 | `A2A（Google 2025年4月发起并移交 Linux 基金会 AAIF）……通过 /.well-known/agent.json 暴露标准化的 Agent Cards` | ⚠️ | **发现路径已废弃 + 时间线简化**：① `/.well-known/agent.json` 是早期 0.x 草案路径，**v1.0（2026-03-12）** 稳定规范已统一改为 **`/.well-known/agent-card.json`** 并引入 **JWS 签名 Agent Cards**（[aaif.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEodfRKcyNG7BgRLJ3tqPcyB4c1czWTW087LyXTz6HCozhluZMBSRipIRLNzBDVCXK-G3WHMw2P2gvDHmOvXp05F-6-jjZqhMQ3ep4-IQqI2CgdXrS9SRXiLHKolEYo0c-mpMQo8NmYmZDdcR38RtVZfwub3kzbonXDlRMDYSs6wxImsvTIIJT) / [a2a-protocol.org](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFrZjUBu2yRRo3A3uGAKM3bJdqqT6wzH_Kw0hxqVANkt15j6egUY0-7Vi-6tjx-DmgcgLuv8LKg5wQliDh4LxKlWKAqQP-KE_p8lWoOCU5LtcyTmgjmcgAocT_R_zVVDIYOiTae)）；② 完整治理时间线：2025.04 发布 → 2025.06 捐赠 LF → **2025.08 IBM ACP 并入 A2A** → **2026.03.12 v1.0** → **2026.08 加入 AAIF** 为 Growth Stage Project。 | 改为 **`/.well-known/agent-card.json`**（可括注早期 0.x 草案路径为 `agent.json`），补注 IBM ACP 并入、JWS 签名与 v1.0/AAIF 时间节点。 |

---

### 3.7 第五部分：综合研判、选型矩阵与未来趋势（L435–L463）

| 编号 | 位置/行号 | 原报告表述/观点摘录 | 状态 | 核查依据与最新状态 | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-79 | 5.1 L444 | 选型表：`DeepSeek ralph` 列为现行代表工具。 | ⚠️ | `dsh` 核心已于 `v0.4.0-rc.1` 移除 `ralph`。 | 改为“DeepSeek `ralph`（v0.3.x 历史设计，v0.4+ 需使用社区插件如 `ralphflow-dsh`）”。 |
| V1-80 | 5.1 L445 | 选型表：`DeepSeek workflow` 列为现行代表工具。 | ⚠️ | `dsh` 核心已于 `v0.4.0-rc.1` 移除 `workflow`。 | 改为“DeepSeek `workflow`（v0.3.x 历史设计，v0.4+ 需使用外部编排/插件）”，另可补入 **Claude Code Dynamic Workflows（2026-05）**。 |
| V1-81 | 5.1 L443, L446–L448 | 其余选型建议行（Devin/Pi/Claude Code；Symphony/Mission Control/Factory；Cursor/Antigravity/Gas Town；AlphaEvolve/OpenAI/Carlini）。 | ⚠️ | 整体逻辑稳健，但 L448 提及“OpenAI 万级群+Lean”宜与 3.1 同步限定为“带光滑外力变体”，L443 引用“39–70% 性能暴跌”正确。 | L448 补注“光滑外力变体”；其余保留。 |
| V1-82 | 5.2 L452–L463 | 五大趋势（Harness Thinning、Harness Engineering、Verifier Economy、异步控制平面、MCP+A2A）；其中 L459 写 `高达 99% 的 Prefix Cache 命中率`。 | ⚠️ | 趋势研判合理、无实质性错误；L459 的“高达 99%”建议表述为“峰值可达 99%+”（避免被误读为普遍默认指标）；L463 建议与 4.3 同步注明 MCP/A2A 均已进入 Linux 基金会 **AAIF**。 | L459 微调“高达 99%”措辞；L463 补 AAIF 治理背景。 |

---

### 3.8 参考文献与一手资料索引（L467–L482）

> [!WARNING]
> **全章节共性问题**：v1 参考文献（L467–L482）**未提供任何一条 URL 或 arXiv ID**，虽然经核验未发现虚构篇名/张冠李戴，但可追溯性不足。以下每条均标记为 ⚠️（缺链接/元数据待补齐，及局部事实同步）。

| 编号 | 位置/行号 | 原报告条目 | 状态 | 核查依据与应补齐信息 | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V1-83 | Ref 一.1 L470 | Anthropic Engineering（含 *Building Effective Agents*, *How we built our multi-agent research system*, *Effective harnesses...*, *How AI is transforming work at Anthropic*, Carlini C 编译器, Claude Code docs） | ⚠️ | 全部篇名真实；缺日期/URL，其中 *Building Effective Agents*（2024.12）、*Effective harnesses...*（2025.11）、Carlini（2026.02）。可补充后续 2026-03-24 博文 *Harness design for long-running application development*。 | 补精确日期与 `anthropic.com` / `claude.com` 官方 URL。 |
| V1-84 | Ref 一.2 L471 | OpenAI（Ryan Lopopolo *Harness engineering...*, Symphony, Codex/Agents SDK, Erdős 2026.05, Navier-Stokes 2026.09） | ⚠️ | 全部真实；缺精确日期（Lopopolo 为 `2026.02.11`）与 URL（`openai.com`, `github.com/openai/NavierStokesAndEuler`）；建议增列 `2026-10` `github.com/openai/math` 与 `2026-11-20` Buckmaster–Alpöge 无外力预印本作为后续参考文献。 | 补 URL 与精确日期，增列 2026.10–11 后续进展。 |
| V1-85 | Ref 一.3 L472 | Google & Google DeepMind（Antigravity, AlphaEvolve, Aletheia, A2A AAIF, Passerine/FlowAgent） | ⚠️ | 全部真实；缺 URL 与日期（AlphaEvolve `2025.05`，Aletheia `2026.02`，A2A v1.0 `2026.03.12` / 加入 AAIF `2026.08`）。 | 补 URL（含 `a2a-protocol.org` / `aaif.io`）与年份。 |
| V1-86 | Ref 一.4 L473 | Cursor（*Scaling Long-Running Autonomous Coding*, Cursor 3.0 Release Notes） | ⚠️ | 全部真实；缺日期（博文 `2026.01`，Cursor 3.0 `2026.04`）与 URL。 | 补精确月份与 `cursor.com` URL。 |
| V1-87 | Ref 一.5 L474 | Cognition / Devin（Walden Yan 2025.06 & 2026.04, Devin Review） | ⚠️ | 全部真实；第二篇作者亦为 Walden Yan，缺 `cognition.com` URL。 | 补作者名与 URL。 |
| V1-88 | Ref 一.6 L475 | DeepSeek（`@deepseek-ai/dsh`, `subagent_fork`, `workflow`, `ralph`; *DeepSeekMath-V2*） | ⚠️ | 真实，但须注明 `workflow` / `ralph` 属 `v0.3.x` 早期文档（`v0.4.0-rc.1` 已移除）；*DeepSeekMath-V2* 缺日期（`2025.11`）与 arXiv URL。 | 注明 `dsh` 版本边界并补 `DeepSeekMath-V2` 链接。 |
| V1-89 | Ref 一.7 L476 | xAI（Grok 4.20 & Heavy, `grok-4.20-multi-agent`） | ⚠️ | 模型 ID 已确认（含快照 `grok-4.20-multi-agent-0309`）；缺官方文档 URL 与日期（`2026.03`）。 | 补官方文档链接。 |
| V1-90 | Ref 一.8 L477 | 开源与社区生态（Pi / OpenClaw, Ralph Wiggum Loop, Gas Town, GitHub Agent HQ, Trae Agent, Qwen Code, Kimi K2.5, Amp, Factory, Kiro, Roo Code, OpenHands） | ⚠️ | 全部真实，但缺仓库/官网 URL；Pi 仓库已由 `badlogic/pi-mono` 迁至 `earendil-works/pi`。 | 补各项目官方 GitHub / 官网 URL。 |
| V1-91 | Ref 二.1 L480 | Google Research/DeepMind/MIT *Towards a Science of Scaling Agent Systems* | ⚠️ | 论文真实且正文数值精确，缺 `arXiv:2512.08296` 与 `2025.12` 日期。 | 补 `https://arxiv.org/abs/2512.08296`（2025.12）。 |
| V1-92 | Ref 二.2 L481 | UC Berkeley MAST *Why Do Multi-Agent LLM Systems Fail?* | ⚠️ | 论文真实且正文数字高度精确，缺 `arXiv:2503.13657` 与 `NeurIPS 2025`。 | 补 `https://arxiv.org/abs/2503.13657`（NeurIPS 2025）。 |
| V1-93 | Ref 二.3 L482 | *Agentless*, *SWE-Search*, *Magentic-One*, *MetaGPT*, *HyperAgent* | ⚠️ | 5 篇均真实，缺全部 arXiv ID 与年份。 | 按附录逐篇补齐 arXiv ID 与年份。 |

---

## 四、跨章节内部一致性问题汇总

| 序号 | 涉及位置 | 不一致表现 | 核定口径 / 修订建议 |
| :---: | :--- | :--- | :--- |
| C-1 | L14 vs L4 vs L178–L194 | L14 称“5 大前沿实验室”，L4 把“Moonshot/DeepSeek”合并计作 1 组（若拆开则共 6 家实验室）。 | 明确表述为“5 大实验室板块”或改为“6 家前沿团队”。 |
| C-2 | L19 vs L407 & L415 | L19 写“41%–86.7% 的失败源于架构设计与验证缺失”，但 L407 写“41% 至 86.7% **失败率**”；L415“近七成以上”与表格（44.2% + 23.5% = 67.7% / 44.2% + 32.3% = 76.5%）对应含糊。 | 统一改为“整体任务失败率 41%–86.7%”，明确写出 67.7%（设计+验证）与 32.35%（失调）。 |
| C-3 | L185 & L210 vs L100, L241, L446 | GitHub Mission Control 小节写作小写 `agents.md`，而 Symphony / Harness Eng. / 5.1 表写作大写 `AGENTS.md`。 | 全文统一为标准文件名 **`AGENTS.md`**。 |
| C-4 | L304 vs L319 | 3.5 正文写“**数千次**并发工具调用”，3.6 总结表写“**千级**并发工具调用”，口径不完全一致且均偏夸张。 | 统一为技术报告精确值：**最多 100 个子代理、约 1,500 次并行工具调用、最高 4.5× 加速**。 |
| C-5 | L218 vs L260 | L218 引言写“数十至上万规模”，但 3.2 案例二 Carlini 为 **16** 个智能体（低于“数十”）。 | 改为“十余至上万规模”或“16 至约 10,000 个”。 |
| C-6 | L411–L413 | 4.2 MAST 表格中仅验证类“过早宣布成功”加了波浪号 `~6.2%`，其余为精确小数；且失调类子项之和为 `32.35%`（大类写 `32.3%`）。 | 去掉 `~` 写 `6.2%`；加注 `32.35%` 四舍五入为 `32.3%`。 |
| C-7 | L151 vs 兄弟版本 v2 | **跨版本对照提醒**：v1 L151 写 Cursor 浏览器实验运行“**数周**”，而同目录 v2 报告 L300 写“约**一周**”。经核查 Cursor 2026-01 原文，正确值为**约一周（~168 小时）**。 | v1 务必修正以与事实及 v2 对齐。 |
| C-8 | L223 vs 兄弟版本 v2 | **跨版本对照提醒**：v1 L223 写 OpenAI 10 月开源“数百篇”论文，v2 L392 写“一次性公开了 719 篇”。核实后正确时间线为 **2026-10-06 首发 722 篇，次日撤回 3 篇后余 719 篇**。 | 两版建议同步统一口径。 |
| C-9 | L268–L269, L281–L282, L305 vs L309 表 | 3.6 横向总结表未收入 3.2 案例三（Multi-Agent Research System）、3.3 内部 Monorepo 代理（Passerine/FlowAgent）与 3.5 的 DeepSeekMath-V2。 | 非错误（属精选汇总），但建议在表注中说明“仅列典型大规模/原生协同代表”。 |
| C-10 | L16, L141–142, L206, L380, L382, L444–445, L475 | `@deepseek-ai/dsh` 及其 `ralph` / `workflow` 相关表述共出现在 **9 行（8 个直接涉及原语的行 L141、L142、L206、L380、L382、L444、L445、L475，另 L16 为摘要语境）**。 | 修订时必须**全局联动**标注为 `v0.3.x` 早期设计（`v0.4.0-rc.1` 已移除）。 |

---

## 五、无法从公开信息核实、需作者/内网复核的局部细节汇总（❓）

虽然 v1 不存在整条彻底无法核实的主条目，但以下**局部细节**本次公开检索未能取得官方一手明证，须作者复核或加注来源限定，**切勿写成官方定论**：

| 序号 | 原报告位置 | 待复核具体细节 | 公开检索边界与建议动作 |
| :---: | :--- | :--- | :--- |
| U-1 | 2.1 L81 | `TeammateTool` 是否仍为 Claude Code 最新公开 CLI/SDK 工具名 | 检索结果中该名称多见于早期/系统提示词/社区讨论，官方文档核心围绕 Agent Teams 与 `~/.claude/teams/{team-name}/`。建议作者核对最新 Claude Code 工具清单。 |
| U-2 | 2.3 L112 | `with_budget`、`tokens_used`、`trajectory()` 等 API 是否已转正（GA） | 部分符号见于 `google.antigravity.beta.workflows`（beta 命名空间）与社区示例，建议作者对照最新 Antigravity Python SDK 文档标明 beta/GA 状态。 |
| U-3 | 2.5 L143, L206 | DeepSeek Harness Prefix Cache 命中率下限 **`97%`** 的官方出处 | 社区实测可达最高 ~99.6%，常见报道范围较宽（80%–99.6%），未见官方 SLA 文档明文写 `97%–99.6%`。建议作者附上自身实测日志或改写为“典型长会话峰值区间”。 |
| U-4 | 3.4 L290 | Grok 4.20 “底层约 **3T 参数池**的 MoE 主干” | 属业内估算，未见 xAI 官方模型卡/白皮书披露确切总参数量。建议加注“据业内估算”。 |
| U-5 | 3.4 L292–L295 | Grok 4.20 四角色拟人名（尤以 **Lucas = 反对派 / Contrarian**） | 公开渠道存在“反对派”与“创意/UX”等不同社区解读，非官方白皮书正式条目。建议加注“据公开演示日志与社区解析”。 |
| U-6 | 3.1 L223（若扩写） | OpenAI `openai/math` 中约 300 篇 Lean 4 证明是否全部“零 `sorry`” | 公开报道仅证实 300/719（~42%）具 Lean 形式化覆盖，未独立证实零 `sorry`。若作者在修订版 v1 中补充该数据，须先检视仓库源码或避免写“零 `sorry`”。 |

---

## 六、附录：已核实的权威索引与 arXiv ID 速查（供直接补入 v1 参考文献）

以下全部为本次核查实际确认的真实 ID / 官方域名（无任何编造 URL）：

### 核心论文（arXiv）
- **Towards a Science of Scaling Agent Systems**（Google Research / DeepMind / MIT, 2025.12）：`https://arxiv.org/abs/2512.08296`
- **Why Do Multi-Agent LLM Systems Fail? (MAST)**（UC Berkeley, NeurIPS 2025）：`https://arxiv.org/abs/2503.13657`
- **Agentless**（Xia et al., 2024.07）：`https://arxiv.org/abs/2407.01489`
- **MetaGPT**（Hong et al., 2023.08）：`https://arxiv.org/abs/2308.00352`
- **ChatDev**（Qian et al., 2023.07）：`https://arxiv.org/abs/2307.07924`
- **SWE-Search**（Antoniades et al., 2024.10）：`https://arxiv.org/abs/2410.20285`
- **Magentic-One**（Fourney et al., Microsoft Research, 2024.11）：`https://arxiv.org/abs/2411.04468`
- **HyperAgent**（Phan et al., 2024.09）：`https://arxiv.org/abs/2409.16299`

### 一手官方站点 / 仓库（本次核查工具实际返回）
- OpenAI Navier-Stokes 公告（2026-09-08）：[openai.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFvq8RCIa7XVuCZI3MbLgYLpkwoS9x_I-g0lsjTLffCZnupAbX1cttcVRboo58RkbcNnAIfsfd-KqB47LL0w8NpQaHYyTNr5db0mfV-8jm9pZNcsvoMNBJRRSilf_P0Zt6rUE3g0ic=) 与 [github.com/openai/NavierStokesAndEuler](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG9R0FcuIqkT1Nhvs1NbVDKF_zBz36umOz7Ui_RPyR_NZt9HM2KhuEnNEZJZmvNDyxFxY7TfKp7DLHl-xsNDNQetIbG-GBoJyMaGkH8N85X6uiS7R7bmdZEcsVnUQr7e1-H40Gt)
- OpenAI *Harness engineering*（2026-02-11）：[openai.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQExiDUrNoGb0QeiZANYwFxzB_5Ibn5beT2whEstzam7ZH6UNEWLMss0xjdxXRk7zRKSFmwI1mlhm0CBBPxF-m06jNUWmFW2xj-GP-jC-tDjHD84z3vWmdnIFCLvPw7sJ9PLqg==)
- Anthropic *Effective harnesses for long-running agents*（2025-11）：[anthropic.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHW-6pFwKCKaffzEKH3rXNTDq_gdRBG0GMhWWHorzq_jvMya_VnbVAI7WyFdp7JCIUhuIsrclj9khq6bVpIoD4oULxUx4qKpEmC_10uNvJcxwmTfWIbb6ztVZ2kKYeBT9dMGcDWLrUHYEJSBQDKPLkUVyoBYwv8_8Be2JZXLdu4N3wyDN4=)
- Claude Code Agent Teams / Worktrees 文档：[claude.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEi-PBpLXDN13NVB78UlsLF13f7ram2dTjT03BoY2WXKqwF4e6EfdEkv_Yr9ldw-zSmWcIs896rZYZ5g3_edddJXY0h8BGLu9Y_eurpEsHIzJkUyXoI1LfPDYa4Y6yN9Nm7)
- Cursor *Scaling Long-Running Autonomous Coding*（2026-01）：[cursor.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQENHfabRLKn0w_kb0y4dZig8kJyd7haUZznG_3e3s_7Oox7xVSphLixcxU89jNQdZ8izdODQiINEtUmM1Up4UJI_KtZMs62ygxNZdbmBACQg-hKSljoflH9uU3ZVEzgVw==)
- Google Jules Changelog（2026-10-29 下线公告）：[jules.google](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGD-Yvg-lW-54uAANuG_WfZ_Nkjt9Q-ymuQjyJTLOFYD6v8eaFo9pBppqZqCEL_s7yrdIWsEMKMUJGjY8p-KrxuyUIozil7kLmCTjTo6hXD2t5TCfybj19_CRA=)
- DeepSeek Harness `v0.4.0-rc.1` 变更说明（2026-12-26）：[findgoodai.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQF6IVq_arL1QB2rLU06SA-fthBJFejhmV8hDaE9UYe24X0Ne7B544_KivsXDJt_EzgbPaIstoj-HzmE9ijBRwUOr52_Ki8_QZyWYN0H2HKOnujlyKqiVXEqHrCU7TZgEQ44Vj1ScD7ek4XgWXFYx)、[windowsforum.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHx5UFzYsk532fQSUNIlXmWpBfJyxyuBHtCKNA06jSavuZJ87rxZPqwprEhF3zd4uCkqnrS8QEpkgpMcyzfQRA6nAKDjRJMC8hb6WieP5ZWBe6BE61SVll85i29t9gLNYXakgXemyP1_Tfi3WkXQO9zqUdqITM_QRlJEzUdzCmfY2yEPjvSr589XtG8kOqzOCtUeorgKTK8bhjTlhjD4tKnkBV3yaA=)
- 社区插件 `ralphflow-dsh`：[github.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEjDTx1yNwq9Fy_nXw-lVuvdLimus2_1UByXm4XypJZD7pCbx9PpiDJX9eq9QxjVhl4wDIlfJICnopprXqcK15jI7xWJYQ_zMa3FBbh-csox8bIIYpG08oMrMhGdjHUi_Jq)
- xAI `grok-4.20-multi-agent`：[grok.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHeO5b1J8iKkh2UayR60yDiiuQXNmP5Uq7D2krWRWs6SlL_tZD8BtIh0tJad5Vdk3rQIaef2_oJQTWfyUXPZqZYr0IRhrxpF3UaW18C8TqkWGT_EGAQJpZFGU9wnS0ZGgPDWJgcXbIn-MrJqdg3G7RtQppdEP_fJUGPnw==)
- MCP `2026-07-28` 无状态核心与 AAIF：[aaif.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEGZG7bWjE4AuLXVaJEdO949SbjTDv4yPxk8OyN6C0LWJ0zBGnRAMfggCai3RS-cfqXq6F08GyyjI6oSYHklHLJ0m-hBhfJKsLbFh547q-lSEXd1pHtatGXhd7-EZYxJoXdRy5OuyiONlkMT1uxb5eNK0qjzYevlGid7BE=)、[modelcontextprotocol.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEGHhwAYPrxQVecMuVtMD7bufwEXm4ojKXK55KAUL4HMP5Smzm96G-D2vlYO96O1gkcmAr7u8sVDg6_Orz3pn_-pL8-NeLkPDCHB_xJZkcCrPR9KmpTNMSKYGs0QbHG3ouj4t5lO6MphTvI6ik=)
- A2A v1.0 与 AAIF：[aaif.io](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEodfRKcyNG7BgRLJ3tqPcyB4c1czWTW087LyXTz6HCozhluZMBSRipIRLNzBDVCXK-G3WHMw2P2gvDHmOvXp05F-6-jjZqhMQ3ep4-IQqI2CgdXrS9SRXiLHKolEYo0c-mpMQo8NmYmZDdcR38RtVZfwub3kzbonXDlRMDYSs6wxImsvTIIJT)、[a2a-protocol.org](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFrZjUBu2yRRo3A3uGAKM3bJdqqT6wzH_Kw0hxqVANkt15j6egUY0-7Vi-6tjx-DmgcgLuv8LKg5wQliDh4LxKlWKAqQP-KE_p8lWoOCU5LtcyTmgjmcgAocT_R_zVVDIYOiTae)
- AlphaEvolve × 有限域 Kakeya：[decrypt.co](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG75B2zs7yj6au_THHkJxoFtW3RJT3vGaav9oiG4hXMsBkNTTbZCIgQDel-BkjmSQj08BMM0MV6vdsKUu-ytpx9KttF8dO2Nsvh3fEL-jtWNYwXtdhHdMrTq_lpoJzFpX01aLm3tzYx4VSlAGeEXZHZvSa18Rp0MRaWmK_LGhJ5T85AD1I-Vll1UOpCiq5Iug==)、[arxiv.org](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHPLKqLG4hBM6IN-JuM55WHRJltJBBQBBrcUdplF33_l2jVRMO3bEMWrJDaWi7__phSrRCg5LUfdpQoi7qdYjozoosUWlE8iYU-iFO2E7ZPbYqOUk8G2A_jRQ==)
- Buckmaster–Alpöge 无外力 Navier-Stokes（2026-11-20）：[explainx.ai](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEpxtSzV9H2YjsCJR599x3xSTtUztDbnYe4bKnVqwqYx4UIsvDAtmNUYm558h-j_rzjOdXTTyA5sgLUHwfoH-S91iyvdjnjR9BKU1us5caXPs0P9yLT7Ea8dewdWcJUpu4htWWb_s3QZmn1vBYlSlSXAG3xpR9kCt9fHfTwIl9ioVIXbUhhrXYpu0A9uURYmgaLyjC7sV1MdPyp3EKpxFi-)、[thenextweb.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG42avwj3-ViVJ-XwtWvwpcB8uD9g6kYmKxl-VRDSYGaAV8rQzno8pw4xku_SD9LiViHYFtsFKa-rSTj0vUBSj0l5iTqADAZVq3Hi6v0TGDnjfOI0m0jjgd91ExvfMIY3WSV0tdG9NvA5ERwguwgzJABOMfLu8xKVE_hKIp63WXIA-6K4CB5hw=)
