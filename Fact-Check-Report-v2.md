# `Multi-Agent-Harness-Orchestration-Report-v2.md` 事实核查报告

> **说明**：本核查报告由多智能体审计组独立完成，未对任何原报告文件（`.md` / `.html`）执行修改。所有核查结论均基于截至基准日的公开一手资料、官方发行说明、arXiv 论文与 GitHub 仓库元数据，严格区分“当前最新事实”“历史设计/已过时”“事实/归属错误”与“无法从公开来源完全核实”。

---

## 一、核查元信息与总体结论

### 1.1 核查元信息

| 项目 | 内容 |
| :--- | :--- |
| **被核查原报告** | `Multi-Agent-Harness-Orchestration-Report-v2.md`（共 **662 行**，**85,325 字节**，文档标注报告日期 `2026年12月`） |
| **核查基准日期** | **`2026-12-29`** |
| **核查范围** | 全量覆盖：标题与元信息、摘要与核心结论、第 1 章（1.1–1.3 含图 1）、第 2 章（2.1–2.9 含图 2–3 与横向对比总表）、第 3 章（3.1–3.6 含图 4–5）、第 4 章（4.1–4.7 含图 6 与速查矩阵）、第 5 章（5.1–5.2）、第 6 章（6.1–6.3 含图 7–8）、附录 A 词汇表（16 条）、附录 B 参考文献（14 组条目） |
| **核查分工与来源汇总** | 综合面板三份专项核查结论（`harness-audit`、`labs-audit`、`papers-audit`）及针对跨审计分歧项的独立 `search_web` 复核 |
| **原文件完整性声明** | `Multi-Agent-Harness-Orchestration-Report.md`、`Multi-Agent-Harness-Orchestration-Report-v2.md`、`Multi-Agent-Harness-Orchestration-Deck.html` 均保持只读未改动 |

### 1.2 核查分级标准

| 标记 | 等级定义 | 修订原则 |
| :---: | :--- | :--- |
| **✅** | **准确且最新** | 核心事实、数字、归属、时间锚点与截至 `2026-12-29` 的公开状态一致（部分条目附“可增强精度”的锦上添花建议） |
| **⚠️** | **历史设计 / 已过时 / 表述需收敛** | 原表述在发布当时成立或部分正确，但截至 `2026-12-29` 已发生重大版本变更、下线/并购、成绩更新、规范升级或口径过度概括；**对于历史架构设计，可保留内容，但须明确标注为“历史设计/早期设计”并补充最新状态** |
| **❌** | **事实错误 / 数字偏差 / 归属混并** | 存在明确的路径错误、时间线倒置、数字夸张/偏差、批次混并或遗漏关键角色名，须直接改正 |
| **❓** | **无法从公开信息完全核实** | 受限于公开检索摘要粒度、未公开源码仓库或内部统计口径，无法独立证实或证伪，需作者对照原文/仓库/内网复核，切勿当作已证实定论 |

### 1.3 总体结论与统计表

总体评价：`Multi-Agent-Harness-Orchestration-Report-v2.md` 的宏观框架、学术定量规律引用（Google/MIT 缩放定律、UC Berkeley MAST 分类学）及绝大多数商业/开源 Harness 核心机制把握准确，未发现虚构论文或伪造链接。但由于 **2026 年 11–12 月生态演进极快**，原报告存在若干**直接影响当前架构定性的重要变更与事实错误**（尤其是 `@deepseek-ai/dsh` `v0.4.0-rc.1` 移除原生 `workflow`/`ralph`、`Cogentic` 混并两个独立发布批次、`openai/math` 首发篇数与撤回时间线倒置、Google Jules 关停、Windsurf 更名/Cascade 下线、Navier-Stokes 漏报 2026-11-20 无外力突破、`ProofCouncil` 成绩未更新至第三批 9/10、A2A/MCP 协议规范未更新等）。

下表统计覆盖**第四章逐章节核查主表中的全部 66 条细项**（按最严主状态归类，注：单条中若同时含“已核实主干 + 局部待复核/局部偏差”，按需修订优先级计入对应非 ✅ 等级，具体细节见各条说明）：

| 核查等级 | 条目数 | 占比 | 代表性问题 |
| :---: | :---: | :---: | :--- |
| **✅ 准确且最新** | 33 | 50.0% | Google/MIT 缩放定律、MAST 1,642 轨迹、OpenAI Harness Eng.、Codex/Symphony、Antigravity 主体、Pi、Gas Town 账本与看门狗、AlphaEvolve、DeepSeekMath-V2、*Stellar Colosseum* 等 |
| **⚠️ 历史设计 / 已过时 / 表述需收敛** | 22 | 33.3% | `@deepseek-ai/dsh` 移除 `ralph`/`workflow`、Google Jules 关停、Windsurf 更名/Cascade 下线、Claude Code Advisor 即将默认关闭、MCP/A2A 协议升级、Navier-Stokes 漏报 11.20 突破、ProofCouncil 成绩过时、Meta-Harness 术语歧义等 |
| **❌ 事实错误 / 数字偏差 / 归属混并** | 8 | 12.1% | `Cogentic` 混并两批次与领域张冠李戴、`openai/math` 722→719 时间线倒置、Claude Code `.claude/teams/` 路径错误、FastRender 提交峰值夸大、4.7 速查矩阵时间锚点等综合偏差、Kimi K2.5 并行工具调用数夸大、Gas Town 漏列第 7 角色 `Crew`、*Agentless* `$0.35`→`$0.34` |
| **❓ 无法从公开信息完全核实** | 3 | 4.5% | `openai/math` 300 篇是否“全部零 `sorry`”、Anthropic 43k 报告中两句细节措辞、Claude Code `TeammateTool` 当前公开 API 精确名称（注：另在部分 ⚠️ 条目中标出子细节 ❓，已在第六章汇总） |
| **合计** | **66** | **99.9%*** | **覆盖全部章节、8 张 Mermaid 图、3 张核心大表及附录 A/B**（\*占比因四舍五入合计 99.9%） |

> [!IMPORTANT]
> 修正优先级建议：先处理第二章 **P0/P1 优先必改清单（12 项）**，再同步完成第五章 **跨章节内部一致性同步修订**（如 `@deepseek-ai/dsh` 的 `ralph`/`workflow` 在 2.4、2.9、6.1、附录 B 四处直接提及处联动修订，并对摘要 L20 语境同步对齐），最后补全附录 B 的 arXiv ID 与官方链接。

---

## 二、优先必改问题清单（Top Priority Issues）

| 优先级 | 影响位置（v2 行号） | 问题概述 | 分级 | 核心事实与必须执行的修订动作 |
| :---: | :--- | :--- | :---: | :--- |
| **P0-1** | L147, L263, L567, L652（另 L20 摘要语境对齐） | **`@deepseek-ai/dsh` 已移除原生 `workflow` 与 `ralph` 工具** | ⚠️ | `v0.4.0-alpha.1`（`2026-12-23`）与 **`v0.4.0-rc.1`（`2026-12-26`）** 已从核心发行版移除原生 `workflow` 与 `ralph` 工具（同时伴随 Cordis 服务键 `.` → `:`、`AgentLoop.create` → `agents.create`/`AgentFactory.start` 等破坏性变更）。**可保留 `workflow`/`ralph` 的架构说明，但必须在直接提及的 4 处（L147、L263、L567、L652）同步标注为“早期设计（v0.3.x 及以前），已于 v0.4.0-rc.1 从核心移除，需改用社区插件（如 `ralph-flow-dsh`）”**（注：摘要 L20 仅写“磁盘产物交接”，未直接提及 `workflow`/`ralph`，仅需按需对齐表述语境）。 |
| **P0-2** | L427, L496, L658（注：图 6 L448–456 数据流本身无批次错误） | **`Cogentic` 混并两个独立发布批次且研究领域归属错误** | ❌ | **`arXiv:2609.40324`**（`2026-09-30`，Google Research & Google DeepMind）解决的 5 个开放问题**全部位于在线学习、拍卖理论与机制设计**，并非数论/整数分解；而**无条件亚指数整数分解 $L_N[1/3, 105]$** 及离散对数、近似纳什均衡、对数秩猜想、Harary 边重构猜想出自 **`2026-11-25` 独立仓库 `github.com/google-research/cogentic_research_papers`**（基于 Gemini 4，发布时仅公开 PDF，Lean 4 源码计划后续批次释放）。必须拆为两条独立叙述与文献条目。 |
| **P0-3** | L392, L648 | **`openai/math` 首发篇数与撤回时间线倒置** | ❌ | `2026-10-06` **首发为 722 篇**（372 个结果族）；次日 `2026-10-07` 因基础论文 *Algebraicity of Weil classes on split abelian eightfolds* 的符号错误（`+1` 误作 `-1`）撤回该文及 2 篇依赖论文（共撤 **3 篇**），**剩余 719 篇**（约 300 篇 / ~42% 附 Lean 4 形式化覆盖；“全部零 `sorry`”无法从公开汇总证实）。 |
| **P0-4** | L102（及 L261） | **Claude Code 团队收件箱路径错误（且同行自相矛盾）** | ❌ | 原文写作项目级 `.claude/teams/`，实际路径为用户主目录 **`~/.claude/teams/{team-name}/`**（含 `config.json` 与 `inboxes/{agent-name}.json`），与同句已写对的 `~/.claude/tasks/{team-name}/` 同级。另须补注 L99/L261 的 **`Advisor`（`advisor_20260301`）计划于 `2027-01-05` 默认关闭**。 |
| **P0-5** | L396–408, L494 | **OpenAI Navier-Stokes 遗漏 `2026-11-20` 重大后续突破及“有外力”限定** | ⚠️ | 9 月 OpenAI 证明的是 Fefferman 官方描述中 **C/D 带光滑外力变体**（专项约 **270 万条**内部消息）。但 **`2026-11-20`**，Tristan Buckmaster 与 Levent Alpöge 发布 79 页预印本 + Lean 4 证明包，声称解决**无外力（unforced）3D Navier-Stokes 有限时间爆破**，越过 OpenAI 9 月限制（**完整证明及数值证书仍处学界独立核验中，尚未获最终定论**）。报告日期为 `2026年12月`，必须补注并保留审慎措辞。 |
| **P0-6** | L182 | **Google Jules 即将关停 & Windsurf 更名淘汰 Cascade** | ⚠️ | ① Google 官方 `2026-10-29` 宣布 **Jules** 下线（`2026-11-11` 只读，**`2026-12-31` 彻底关停**，能力并入 Antigravity）；② **Windsurf** 已于 `2025-07-14` 被 Cognition 收购，`2026-06` 更名为 **Devin Desktop**，原 **Cascade** 已淘汰并由 Devin Local 替代。二者均须改为历史案例/最新归属标注。 |
| **P0-7** | L579 | **MCP 归属/版本未更新 + A2A 发现路径 `agent.json` 已废弃** | ⚠️ | ① **MCP** 已于 `2025-12` 捐赠至 Linux Foundation 旗下 **AAIF**，最新核心规范 **`2026-07-28`** 重构为无状态核心；② **A2A** 于 `2025-08` 并入 IBM ACP、`2026-03-12` 发布 **v1.0**、`2026-08` 加入 AAIF，发现路径已由 0.x 草案 `/.well-known/agent.json` 统一变更为 **`/.well-known/agent-card.json`**。 |
| **P0-8** | L465, L498 | **`ProofCouncil` 成绩过时且与 `Aletheia` 混写** | ⚠️ | Aletheia `6/10` 对应 *First Proof* **第一批（`2026-02`）**；ProofCouncil 在 **第二批（`2026-06-10`）** 拿 `6/10`，而在 **第三批（`2026-10-14`）** 已升至 **`9/10`**（盲审最高分）。不可笼统合写为“均达 6/10”。 |
| **P0-9** | L315, L321, L490, L650 | **Cursor FastRender 提交速率夸大 & 时间区间未核实** | ❌ | ① L315/L321 “每小时**数千次**提交”实为**峰值约 1,000 次提交/小时**（累计近 30,000 commits）；② L490/L650 所标 `2026.01–10` 中，一手博文发布于 **`2026.01`**，未检索到 `2026.10` 续篇；③ 建议补注 SIG 等第三方对代码可维护性的独立批评视角。 |
| **P0-10** | L478（及 L499） | **Kimi K2.5 并行工具调用数字偏夸张** | ❌ | 原文写“数千次并行工具动作”，官方技术报告上限为 **最多 100 个子代理、约 1,500 次并行工具调用，端到端最高 4.5× 加速（耗时降 80%）**。 |
| **P0-11** | L343（及图 5 L360–364） | **Gas Town “七类显式工厂角色”漏列第 7 角色 `Crew`** | ❌ | L343 声明“七类”，但仅列出 `Mayor`、`Polecats / Rig Workers`、`Refinery`、`Witness`、`Deacon`、`Dogs` 共 6 组；实际第 7 类正式角色为 **`Crew`**（项目级/Rig-level 成员组）。 |
| **P0-12** | L524, L662 | ***Agentless* 单题成本数字微差且缺基准限定** | ❌ | 原文写 `$0.35–$0.70/题`，`arXiv:2407.01489` 实报 **`$0.34–$0.70/题`**（初版 `$0.34` / 27.33%，更新版 `$0.70` / 32.00%），评测基准为 **SWE-bench Lite**（非 SWE-bench Verified）。 |

---

## 三、主要来源与权威链接对照（精简索引）

> [!NOTE]
> 以下仅列出本次核查**实际检索确认**的 arXiv 论文、GitHub 官方仓库、官方文档域名与重定向链接，绝不包含任何虚构或未经验证的 URL。

- **学术论文与官方仓库**：`https://arxiv.org/abs/2512.08296`（Google/MIT Scaling Laws）、`https://arxiv.org/abs/2503.13657`（UC Berkeley MAST）、`https://arxiv.org/abs/2407.01489`（Agentless）、`https://arxiv.org/abs/2308.00352`（MetaGPT）、`https://arxiv.org/abs/2307.07924`（ChatDev）、`https://arxiv.org/abs/2410.20285`（SWE-Search）、`https://arxiv.org/abs/2411.04468`（Magentic-One）、`https://arxiv.org/abs/2409.16299`（HyperAgent）、`https://arxiv.org/abs/2609.15983`（Stellar Colosseum）、`https://arxiv.org/abs/2609.40324`（Cogentic 2026.09）、`https://github.com/google-research/cogentic_research_papers`（Cogentic 2026.11.25）、`https://arxiv.org/abs/2607.09474`（ProofCouncil）、`https://arxiv.org/abs/2606.18119`（First Proof 第二批）、`https://github.com/openai/math`、`https://github.com/openai/NavierStokesAndEuler`。
- **关键变更搜索返回来源链接（`harness-audit` 实测跳转）**：
  - `@deepseek-ai/dsh v0.4.0-rc.1`（`orcarouter.ai` / `toolai.io` / `github.com`，`2026-12-26`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH1eh_wRUdwzW7M8VQ2B9f62trSZGUOo4UHDf8vw9xZuSQ0Av2rteSp0JtGNUCcscI1BuI2W54ZbveQBxBl54KioQzj2hhOn_aij1sd6FAhDnRns6VJqZiQTv_hI--Ffho5z7NgjMkGtiuPO3bYfgnHl0vrlfk-AU7Tm8=`；`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQH6Jq9ODsdkb8GcX4twkCzN541VE1ztBJuFxUMrjpwOkaiYpZBIkvn1lpyL1PMnocrDhDHyzZUsaooDR4KM1piGnvKL8HDD7t5V3c0-AZdVcSWxQB6o9p-kMrVdVvi4o2LNs0RQI7lw1MKAE8ApfyLwuMZgF5PpXwWFRlekufyIwOphQh3WmozDmdpUBHK58Ezc3B5D6NjyTa`
  - Google Jules 关停公告（`jules.google`，`2026-10-29`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGD-Yvg-lW-54uAANuG_WfZ_Nkjt9Q-ymuQjyJTLOFYD6v8eaFo9pBppqZqCEL_s7yrdIWsEMKMUJGjY8p-KrxuyUIozil7kLmCTjTo6hXD2t5TCfybj19_CRA=`
  - Windsurf 收购更名 Devin Desktop（`promptquorum.com` / `infoworld.com` / `techcrunch.com`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFYs9RzOy3AQdUt3bLWRIh6_x02W_LcIIIQyNxe0Hgc_ZZnUoZHMy1URCbRclsQv2OanqDnvV66eqg-oQFcB68D2ybw-Ynj1Ong0d3VUS5adTEeAOcs888Z6HmXMUJnXfmPxT2X09XASJF9EsG0HkrcFcg=`
  - Claude Code `~/.claude/teams/` 路径（`aquallc.jp` / `ai-revolution.co.jp` / `claude.com`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEbHOz2jzGRiSgnNsmaePmnMeDeKwbRENvFRmYf9Re8Y7SAU376rkBzsdvZnR851udI1m6vXijlYOuq3P3eQsFNae4XTuT8d8TjMi7EFC7h3GzL2cGqmf7JIbXNoOWoTkLqG3jDOtuL1b-CVNFRJrlfk`
  - Claude Code Advisor `2027-01-05` 默认关闭（`claude.com`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGSrWiG-R8TvuA5l3ReoTeE3CHFCoV_RZFxbMkcWIeLI-4aUHxlZMymDEk7fxrZiLUIVgMPKkoVCXxuJ3MbMFg-uvu2wW0LadNOD_pn-VrbWY6XWudCTIIAcc5C5tJU50qLeMku-mxXxe9Wnzmt-i0Sz9n_TU9Lw1_sarU=`
  - xAI `grok-4.20-multi-agent-0309`（`grok.com` / `openrouter.ai` / `zenn.dev`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHa_a7pZtqQsG3XR-_EK7R8_zCR0mB2H0dHm2qFZeqyySY-vpHfLWis1GKPYPPO26604JEUlW3JaCYlOr22Tge6xQE4Sh7Ihxd4WZQz2be7y7mOxXByneOSGrnEihu9DfCuX8eIbOJ2mVJYxz33IpzeYCWTw7Omuziu0Q==`
  - Cursor FastRender ~1,000 commits/h（`cursor.com` / `aisocratic.org`）：`https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQHV-2qZ2fsESqXUM9jC5cRIk-JWWxU6Y3xVhFWP3ukQuykOgNQK-pv70lfrM3DRM_T7U5TC11yAhQiKsdwBURY2yve1fs9QXCIr24khy0vrJ6J6yhu5dtThyYo1AjJbGXQYqtDq0X3QMyaPr03m7v6Qi4K0K-ms-AhXJU_LwK5Fj0euBjniWwZ2TPTTnI1WtgCY`
- **其他已核实官方域名**：`anthropic.com`、`openai.com`、`antigravity.google`、`cursor.com`、`cognition.com`、`deepmind.google`、`research.google`、`aaif.io`、`a2a-protocol.org`、`modelcontextprotocol.info`、`omnigent.ai`、`github.com`、`1stproof.org`、`ethz.ch`、`kiro.dev`、`ampcode.com`、`factory.com`、`openhands.dev`、`pi.dev`、`npmjs.com`、`softwareimprovementgroup.com`。

---

## 四、逐章节 / 子章节全量事实核查表（66 项）

### 4.0 标题、元信息与摘要与核心结论（L1–21）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-01 | 标题/元信息 L1–7 | `报告日期：2026年12月`；涵盖 L1/L2/L3 范围及“15+ Harness、12 项实战”概览（L15） | ✅ | 报告日期与基准日一致；第 2 章实际覆盖 20+ 工具（含 Gas Town 与 Omnigent），第 4.7 速查矩阵确有 **12 行**。 | 保留；若同步补入 Buckmaster–Alpöge（`2026-11-20`）则可注明“12 组重点专题”。 |
| V2-02 | 摘要结论 1–2 L17–18 | Cursor 千级并发与 Anthropic Red Team；Anthropic 16 代理 C 编译器 + GCC；OpenAI Ryan Lopopolo 与 Devin；GAN / Devin Review / Cogentic | ✅ | 定性综合归纳准确，与第 3–4 章实证对应（各子案例定量修正见对应章节）。 | 保留，可微调 L17“20 个代理规模”为“约 20 代理并发下锁争用退化至 2–3”。 |
| V2-03 | 摘要结论 3 L19 | Google/MIT `17.2×` vs `4.4×`、`~45%`、`β=-0.408`、`+80.9%`、`39%–70%`；MAST `41%–86.7%`；Anthropic 43k 平台 `1/10` 耗时、`1.14×` Token | ✅ | 全部核心数字与 `arXiv:2512.08296`（`2025.12`）、`arXiv:2503.13657`（`NeurIPS 2025`）及 Anthropic `2026-12-15` 报告一致。 | 保留；建议在 Anthropic 43k 结论处附注官方关于“61,435 次许可请求/日”的反例警示，防止片面乐观。 |
| V2-04 | 摘要结论 4 L20 | `Claude Code Fork`、`DeepSeek Harness / Pi 的磁盘产物交接`、Gas Town `Beads`、*Stellar Colosseum*、*Cogentic* `Record + Verified Ledger` | ⚠️ | 大体准确，但须注意 `@deepseek-ai/dsh` `v0.4.0-rc.1`（`2026-12-26`）已移除 `workflow`/`ralph`；且 `dsh` 同时具备 `subagent_fork`（前缀缓存路线）与磁盘/工作区协作。 | 保留核心判断，将 DeepSeek `dsh` 准确表述为“工作区产物与事件日志交接（含 `subagent_fork`）”。 |
| V2-05 | 摘要结论 5 L21 | Grok 4.20 `4–16 角色辩论仅增 1.5×–2.5×`、Gemini Deep Think、Kimi K2.5 PARL、`Meta-Harness`（`Omnigent`）、`MCP × A2A` | ⚠️ | Grok 成本倍数、Deep Think、Kimi PARL、`Omnigent` 均准确；但 **`Meta-Harness`** 在 2026 学界存在同名论文歧义（Stanford/MIT 自动优化 Harness）。 | 补充括号消歧：“指跨厂商统一元编排层，区别于 Stanford/MIT 同名自动优化研究 *Meta-Harness*”。 |

### 4.1 第一章：范式演进（1.1–1.3，L25–89）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-06 | 1.1 L27–36 | “Harness”定义引用 OpenAI `2026 年初 *Harness Engineering*`；四堵硬墙（Context Rot / 3–5 会话认知极限 / 写冲突 / 自我确认偏误） | ✅ | Ryan Lopopolo 博文发布于 **`2026-02-11`**（`openai.com`）；四类工程瓶颈均为行业公认总结，Ralph Loop 表述准确。 | 保留；可将“2026 年初”精确为 `2026 年 2 月`。 |
| V2-07 | 1.2 L38–44 | L1（3–10 级，极少数 ~30）、L2（10–43,000 级）、L3（百至万级）三层光谱及代表清单 | ✅ | 分类清晰合理，代表工具与各章节归属总体一致（注：L42 含 Qwen Code，L43 含 Gas Town）。 | 保留；可补充注记说明 `dsh` 联邦制与 Gas Town 在跨层对比表（2.9）同时出现是为了横向参照。 |
| V2-08 | 1.3 图 1 L46–89 | 五维评测标尺与 Mermaid `flowchart LR` 全景图（L52–89） | ✅ | 五大维度与正文对齐；Mermaid 图节点命名与 1.2/2–4 章一致（注：v2 全文使用 Mermaid 图共 8 张，无 ASCII 图）。 | 保留；可将图 1 L57 `DeepSeek dsh` 与后续更新保持一致。 |

### 4.2 第二章：商业与开源 Agent Harness 编队范式（2.1–2.9，L93–269）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-09 | 2.1 L99 | Claude Code Subagents（`Task`、`Explore`/`Plan`/`general-purpose`、`.claude/agents/`、`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 默认 **3 层**）+ **“挂载独立 Advisor 顾问模型”** | ⚠️ | Subagents 与 3 层深度（v2.1.219 起默认 3）均准确（`claude.com`）；但实验性 **`Advisor`（`advisor_20260301` / `/advisor`）计划于 `2027-01-05` 默认关闭**（需 `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` 方可启用）。 | 保留 3 层 Subagent 描述；在 Advisor 处加注：“实验性特性，官方计划 `2027-01-05` 默认关闭，建议改用强单模型或自定义 Subagent”。 |
| V2-10 | 2.1 L100–101 | `Fork` 复用 Prompt Cache；`--worktree`；`/batch`（5–30 隔离 Worktree）；**Dynamic Workflows**（称含“**会话级预算封顶**”） | ⚠️ | `Fork`、`--worktree`、`/batch` 准确；Dynamic Workflows 于 `2026-05` 发布（JS 后台编排，默认最大并发 16、单次最多 1,000 子代理）。但实际主要依靠 `workflowSizeGuideline`、并发环境变量与手动停止，并非严格 dollar/token 级会话硬预算熔断。 | 保留并补发布时间 `2026-05` 及 16 并发/1,000 子代理上限；将“会话级预算封顶”改为“规模指引（`workflowSizeGuideline`）与并发上限控制”。 |
| V2-11 | 2.1 L102 | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`、**`TeammateTool`**、JSON 收件箱 **（`.claude/teams/`）**、`~/.claude/tasks/`、进程内/`tmux`/`iTerm2` | ❌ | **路径错误**：团队目录实际位于用户主目录 **`~/.claude/teams/{team-name}/`**（含 `config.json` 与 `inboxes/{agent-name}.json`），与同句已写对的 `~/.claude/tasks/{team-name}/` 同级，并非项目级 `.claude/teams/`。 | 将 `.claude/teams/` 修正为 **`~/.claude/teams/{team-name}/`**；同时参见 ❓ 汇总核对 `TeammateTool` 当前公开 API 名。 |
| V2-12 | 2.1 L102 | `TeammateTool` 作为当前公开工具名 | ❓ | 检索显示 `TeammateTool` 多见于早期系统提示词与社区分析，当前官方文档聚焦 Agent Teams 配置目录与行为机制。 | 建议对照最新官方 Claude Code 文档核实其当前 CLI/API 精确工具名，或改为“内部/早期概念名 `TeammateTool`”。 |
| V2-13 | 2.2 L110–114 | Codex CLI/App：`default`/`worker`/`explorer`、`.codex/agents/*.toml`、`agents.max_threads`/`max_depth`（默认 1）、`/subagents`、`spawn_agents_on_csv` + `report_agent_job_result`、`$CODEX_HOME/worktrees` | ✅ | 全部机制核实准确（`github.com` / `morphllm.com` / `zenn.dev`）；补充：`report_agent_job_result` 须每个 Worker 调用一次，否则标记 `status: error`。 | 保留，可补充该调用约定细节。 |
| V2-14 | 2.2 L115–119 | Agents SDK `Handoffs`（`transfer_to_*`）与 `Agent.as_tool()`（默认 Guardrails 仅作用于入口和出口）；Symphony（`SPEC.md` + Elixir/BEAM、PR 提升最高 **500%**） | ✅ | 全部准确（`github.io` / `openai.com` / `github.com`）。SDK 另支持 Tool Guardrails 及可配置 handoff 护栏，原报告已准确限定为“默认”。Symphony 500% 系 OpenAI 内部团队接入前 3 周数据。 | 保留；可将 Symphony 500% 精确限定为“接入前 3 周 landed PR 最高提升 500%”。 |
| V2-15 | 2.3 L123–135 | Antigravity：`Orchestrator`（Gemini 4 **Neon/Carbon ↔ Hydrogen** 动态升级）、五级原语（`invoke_subagent` / `/boost` / `run_workflow` / `/swarm` / `/teamwork`）、`with_budget`/`tokens_used()`/`trajectory()`、Cloud Run 与 **GKE Agent Substrate** | ✅ | 主干机制与命名全部核实准确（`antigravity.google` / `google.com` / `arxiv.org`）；GKE Agent Substrate 已捐赠 CNCF。微注：`with_budget`/`tokens_used`/`trajectory` 部分位于 `google.antigravity.beta.workflows` beta 命名空间。 | 保留；建议在 L132 括号补充 `beta.workflows` 演进属性说明。 |
| V2-16 | 2.4 L139–146 | DeepSeek Harness（`@deepseek-ai/dsh`，MIT）：Cordis 微内核、LIFO 回滚、Bubblewrap/Landlock、去子化联邦独立根智能体、跨厂商混编、`subagent-claude-code`/`subagent-codex` | ⚠️ | MIT、Cordis、LIFO、`dsh-agent-team` 独立根成员、跨生态子代理均成立；但 **`v0.4.0-rc.1`（`2026-12-26`）含破坏性重构**：Cordis 服务键分隔符由 `.` 改为 `:`，`AgentLoop.create` → `agents.create`/`AgentFactory.start`，`ctx.on()`/`ctx.once()` 强制 `EventOptions`，PTC 运行时统一为 `scoped-repl`。 | 保留微内核与联邦制架构叙述，建议增补一行 `v0.4.0` Cordis API 重构脚注。 |
| V2-17 | 2.4 L147 | `dsh` 原生四位一体工具：**`subagent`、`subagent_fork`、`workflow`（JS Worker Thread）、`ralph`（每轮换新洁净代理）**；Append-Only 日志；**`97%–99.6% Prefix Cache 命中率`** | ⚠️ | **重大变更**：`v0.4.0-alpha.1`（`2026-12-23`）与 **`v0.4.0-rc.1`（`2026-12-26`）** 已从核心发行版**移除原生 `workflow` 与 `ralph` 工具**（及 subagent 结构化输出协议、`@deepseek-ai/dsh-agent-tool-presentation`）；`subagent`/`subagent_fork` 仍保留。另 `97%–99.6%` 为社区在 DeepSeek V4 Pro/Flash 下的**实测峰值区间**（典型报道约 80%–99.6%），非官方 SLA。 | **可保留 `workflow` 与 `ralph` 的设计介绍，但须明确标注为“早期设计（v0.3.x 及以前），已于 v0.4.0-rc.1（2026-12-26）从核心移除，需改用社区插件（如 `ralph-flow-dsh`）”**；将缓存命中率改为“典型长会话实测峰值可达 97%–99.6%”。 |
| V2-18 | 2.5 L151–157 | Pi（Mario Zechner，`earendil-works/pi`，OpenClaw 内核）：4 核心工具、无内置 Subagents/MCP/Plan、TS 扩展/RPC/SDK、`pi-agent-harness`（`parallel`/`chain`、`_workspace/`） | ✅ | 全部准确（`github.com` / `npmjs.com` / `pi.dev`）；补充：原仓库为 `badlogic/pi-mono`，后迁至 `earendil-works/pi`（npm `@earendil-works/pi-coding-agent`），`pi-agent-harness` 为社区包 `baryonlabs/pi-agent-harness`。 | 保留，可补注仓库迁移沿革与社区包归属。 |
| V2-19 | 2.6 L165 | Cursor 3.0（Subagents、`/multitask`、Agents Window、Git Worktrees） | ✅ | Cursor 3.0 于 `2026-04` 发布，各项特性均准确（`cursor.com`）。 | 保留，可补注发布月份 `2026-04`。 |
| V2-20 | 2.6 L166–168 | Devin / Cognition：`2025.06 *Don't Build Multi-Agents*`、`2026.04 *Multi-Agents: What's Actually Working*`、多读单写、Devin Review、Smart Friend、只读子代理 | ✅ | 标题、时间、作者（Walden Yan）及三大范式全部准确（`cognition.com`）。 | 保留；建议补注 `2025-07` 收购 Windsurf、`2026-06` 推出 Devin Desktop / Devin Local。 |
| V2-21 | 2.7 L176–181 | OmO（Sisyphus + `cmux`）、Roo Code（Boomerang Tasks）、OpenHands（原 OpenDevin）、GitHub Agent HQ / Mission Control、Sourcegraph Amp（Orbs + Oracle）、Factory Droids & Missions | ✅ | 六项全部核实准确；补充：OpenHands 已升级至 **Software Agent SDK (V1)**（Pydantic EventStream + `TaskToolSet`）；Roo Code 演进为内置 Orchestrator Mode；Amp Oracle 支持模型已从 o3 演进至 GPT-5 等。 | 保留；可按需补注 OpenHands SDK V1 与 Oracle 模型演进。 |
| V2-22 | 2.7 L182 | AWS Kiro；**Windsurf Cascade**；**Google Jules** | ⚠️ | **Kiro**（`requirements/design/tasks.md` + Agent Hooks）✅；但 **Windsurf** 已于 `2025-07-14` 被 Cognition 收购、`2026-06` 更名为 **Devin Desktop**，**Cascade 已下线并由 Devin Local 替代**；**Google Jules** 已于 `2026-10-29` 宣布下线（`2026-11-11` 只读，**`2026-12-31` 彻底关停**，能力并入 Antigravity）。 | **拆行或逐项标注**：保留 Windsurf/Cascade 与 Jules 作为历史代表，明确写明收购更名及关停时间表。 |
| V2-23 | 2.7 L183–185 | ByteDance Trae Agent（TTS 集成搜索）、Alibaba Qwen Code（`/coordinate`、唯一 Designated Writer）、Manus（CodeAct） | ✅ | 三项核心技术描述均准确（Trae 达 SWE-bench Verified 75.20% Pass@1、原生支持 7 大 LLM 提供商）。可补注 **Manus** 公司动态：Meta `2025-12` 收购案于 `2026-04-27` 被中国监管否决剥离，`2026-08` 起恢复独立运营并完成 5 亿美元+ 融资。 | 保留，可选补注 Trae 榜单成绩与 Manus `2026-08` 恢复独立运营动态。 |
| V2-24 | 2.8 图 2–3 L189–253 | 五大 Harness 拓扑图（图 2）与上下文治理双路线图（图 3） | ⚠️ | 整体逻辑清晰；但 **图 3 L241** 写 `97%-99.6% 命中` 未注明“实测峰值区间”。 | 在图 3 L241 补充“实测峰值可达 97%–99.6%”。 |
| V2-25 | 2.9 总表 L257–269 | 主流 Harness 横向全景对比总表（11 行） | ⚠️ | 总体准确（含 L269 Trae “跨 7+ 模型后端”已核实为 7 大原生提供商），但须联动修订 2 个单元格：**① L261 Claude Code** 补注 Advisor `2027-01-05` 默认关闭；**② L263 DeepSeek `dsh`** 将“原生 `ralph`”标为 `v0.3.x` 早期设计（`v0.4.0-rc.1` 已移除）并弱化 `97–99.6%` 为实测峰值。 | 同步更新 L261、L263；另可在 L267 Gas Town 加注“属 L2 重工业集群，列此供横向对照”。 |

### 4.3 第三章：未产品化的前沿工程实践（3.1–3.6，L273–382）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-26 | 3.1 L277–281 | *Evidence from Scaling Agents at Anthropic*（`2026.12`）：43,000 代理 vs 5,300 员工（8:1）、72% 在 10+ 团队、公共频道 >99% 消息、周级任务 ~70% | ✅ | 核心数字全部与 **`2026-12-15`** Anthropic Institute 报告一致（代理间消息占 Slack 占比由 3% 升至 88%）。但原报告未提及 Anthropic 自身的反例警示：**某团队一天请求许可 61,435 次并派生 11 辅助代理处理文书（“迷你官僚主义”）**。 | 保留，强烈建议补充 **61,435 次/日“迷你官僚主义”反例**以平衡叙事。 |
| V2-27 | 3.1 L282–283 | “隔离智能体频道（Isolated Agent Channels）”；“任务初期探索提速不显著，真正释放爆发性收益的是后期深度攻关与收敛阶段” | ❓ | 后续补核确认报告确提及“隔离/分舱环境”及“larger teams pay off heavily **late** in a task”，但原文逐字措辞“Isolated Agent Channels”专名及“初期探索提速不显著”与“后期深度攻关”的准确因果边界仍需作者核对 `2026-12-15` 原文。 | 核对 Anthropic 原文措辞；团队缩放定律 `0.38–0.91`、14 项实验、`1/10` 耗时、`1.14×` Token 均已核实 ✅。 |
| V2-28 | 3.1 L284 | Frontier Red Team（`2026.08`）*Patterns and Problems in Emerging Multiagent Systems*：turf wars、Process-Killing Loops、Learn who lies、单一高智商模型≠安全多代理 | ✅ | **`2026-08-13`** 官方原文已逐项核实存在（含冲突任务触发 turf wars、自动循环 `kill` 竞争进程、`learn who lies` 交叉排除不可信侦察节点，来源：`anthropic.com`）。 | 保留；可补注明具体发布日期 `2026-08-13` 与 45 代理漏洞挖掘蜂群实验背景。 |
| V2-29 | 3.1 L285 | Boris Cherny 第一代 5 本地 Worktree + 5–10 云端会话（单日峰值 ~150 PR），第二代迁向 Claude Projects 云端协调者 + `auto mode`；瓶颈转至审查与技能退化担忧 | ✅ | 全部核实准确（`2026-12` 披露约 **95%** 工作已迁入云端 Claude Projects，默认 `auto mode` + `/verify`）。 | 保留，可补“约 95% 工作迁至云端”及 `/verify` 细节。 |
| V2-30 | 3.2 L289–294 | Nicholas Carlini 16 并发 Claude Opus 4.6（`2026.02`）：两周、~2,000 会话、**近 20 亿 Token**、~$20,000、10 万行 Rust、Linux 6.9 / FFmpeg / SQLite / PostgreSQL / Doom、99% GCC Torture Test | ✅ | 全部属实（另含 Redis）；**精度微调**：消耗实为**约 20 亿输入 Token + 1.4 亿输出 Token**。 | 保留，可将“近 20 亿 Token”精确为“约 20 亿输入 + 1.4 亿输出 Token”。 |
| V2-31 | 3.3 L298–300 | Cursor FastRender（Wilson Lin，`Scaling Long-Running Autonomous Coding`）：约一周、数万亿 Token、100 万+ 行 Rust、1,000+ 文件 | ⚠️ | 运行时长“约一周（~168h）”与 100 万+ 行准确（另底层模型含 GPT-5.2）；但报告未提 Software Improvement Group 等第三方关于代码高耦合与可维护性的公开批评。 | 保留并补注底层模型 **GPT-5.2** 与第三方代码质量争议视角。 |
| V2-32 | 3.3 图 4 L315 及正文 L321 | `支撑每小时数千次提交` / `在每小时数千次提交的密度下` | ❌ | 公开复盘记录的提交速率**峰值为约 1,000 次提交/小时**（累计约 30,000 commits），而非“每小时数千次”。 | 将 L315 与 L321 均改为 **“峰值约 1,000 次提交/小时”**。 |
| V2-33 | 3.4 L325–334 | Anthropic GAN 脚手架（Planner–Generator–Evaluator、Sprint Contract、Playwright MCP、四维 Rubric 含 Anti-Slop、Opus 4.6+ 做减法） | ✅ | 全部准确，对应 Anthropic Labs Prithvi Rajasekaran 于 **`2026-03-24`** 发布的独立文章 *Harness design for long-running application development*（承接 `2025-11` 文章）。 | 保留，补列精确篇名、作者与发布日期 `2026-03-24`。 |
| V2-34 | 3.5 L338–342 | Gas Town / Gas City / Beads（Steve Yegge）：20–30 并发、Git 支撑 Beads / Molecules、非确定性幂等（NDI） | ✅ | 全部核实准确（`github.com` / `gascity.com` / `medium.com`）。 | 保留。 |
| V2-35 | 3.5 L343（及图 5 L360–364） | “**七类**显式工厂角色：`Mayor`、`Polecats` / `Rig Workers`、`Refinery`、`Witness`、`Deacon`、`Dogs`” | ❌ | 仅列出 6 组角色名称，遗漏了 Gas Town 第 7 类正式角色 **`Crew`**（项目级/Rig-level 成员团队）。 | 将 L343 补齐为 7 类正式角色：`Mayor`、`Crew`、`Polecats`、`Refinery`、`Witness`、`Deacon`、`Dogs`（图 5 可同步补充）。 |
| V2-36 | 3.6 L370–382 | OpenAI Ryan Lopopolo *Harness Engineering*（`2026.02` 博文 + `2026.05` 播客）：3→7 人、5 个月、零人工代码、~100 万行、~1,500 PR、PM 10 万行、~100 行索引、Linter+密封 CI；附注 Google Cider/Critique/Passerine/FlowAgent 与 Anthropic Research System | ✅ | 全部核心数字与观点核实准确（`2026-02-11` 博文；`2026-05` 播客；Anthropic Research System 为 `2025-06` Claude Opus 4 Lead + Sonnet 4 Workers，基准 +90.2%）。 | 保留；可为 Research System 标注 `2025.06` Claude 4 时代经典架构。 |

### 4.4 第四章：前沿科研、数学定理证明与模型内生协同（4.1–4.7，L386–499）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-37 | 4.1 L392（前半） | `一次性公开了……719 篇数学手稿（github.com/openai/math）……发布仅隔一天……另外两篇论文被迫一并撤回` | ❌ | **首发数与撤后存量倒置**：`2026-10-06` **首发 722 篇**（372 个结果族）；次日 `2026-10-07` 因 *Algebraicity of Weil classes on split abelian eightfolds* 符号错误（`+1` 误作 `-1`）撤回该文及 2 篇依赖论文（共撤 **3 篇**），**剩余 719 篇**。 | 改为：“`2026-10-06` 首发 **722 篇**，次日因符号错误撤回 3 篇（含依赖文 2 篇）后余 **719 篇**”。 |
| V2-38 | 4.1 L392（后半） | `其中约 42% / 约 300 篇带有零 sorry 占位符的 Lean 4 形式化机检证明` | ❓ | 公开汇总报道确认约 **300/719（~42%）** 顶层结果具 Lean 4 形式化覆盖，但未能独立证实“**全部 300 篇均零 `sorry`**”（须直接检视 `github.com/openai/math` 仓库源码）。 | 审慎改为“据发布统计约 300 篇（~42%）附 Lean 4 形式化覆盖”；或检视仓库后补确切 `sorry`-free 数量。 |
| V2-39 | 4.2 L398 | `2026 年 5 月 20 日` 推翻 Erdős 1946 平面单位距离猜想（无限类域塔） | ✅ | 准确，Noga Alon、Timothy Gowers 等数学家已发综述验证。 | 保留。 |
| V2-40 | 4.2 L396–408 | `2026-09-08` *On the Navier–Stokes Millennium Prize Problem*：~10,000 代理 / 88h / 1300 亿 Token / **数百万条**消息 / Codex 跨群异花授粉 / GPT-6 Astra 17h Lean / Buckmaster & Alpöge 争议 | ⚠️ | 9 月核心数字与架构属实（专项约 **270 万条**消息；跨题总计 3,000 亿 Token / 490 万消息）。**重大遗漏**：① 须明确证得的是 Fefferman 描述中 **C/D 带光滑外力变体**；② **`2026-11-20`** Buckmaster 与 Alpöge 已发布 79 页预印本 + Lean 4 包，声称解决**无外力（unforced）3D Navier-Stokes 有限时间爆破**（**完整证明及数值证书仍处学界独立核验中，尚未获最终定论**）。 | 精确“约 270 万条消息”、明确“光滑外力（C/D）变体”，并**新增段落/注记补充 `2026-11-20` Buckmaster–Alpöge 预印本进展**（须注明尚待学界独立核验定论）。 |
| V2-41 | 4.3 L412–421 | *Stellar Colosseum*（`2026.09`，Google Research/DeepMind/CMU）：**75 页证明草稿**、TCS-Bench **71.0%**、五步回溯、定向证伪、重叠归约树、Knowledge Curator、集成进 Antigravity `/teamwork` | ✅ | 全部核实！`https://arxiv.org/abs/2609.15983`（Honghao Lin, David P. Woodruff, Yuan Deng, Jieming Mao, Song Zuo, Vahab Mirrokni）；原文确载 `a 75-page proof draft for the new one`（另有早期构造 46 页）；TCS-Bench 300 题达 71.0%（Gemini 3.1 Pro + 3.7 Flash）；Codeforces 218/222。 | 保留；建议补 `arXiv:2609.15983` 与 Gemini 3.1 Pro + 3.7 Flash 模型组合。 |
| V2-42 | 4.4 L425–432（注：图 6 L448–456 仅绘数据流，无批次归属错误） | *Cogentic*（`arXiv:2609.40324`）：独立 Summarizer、双审有罪推定、`Record + Verified Ledger`、`Process Advisor`；**称其产出数论（无条件亚指数整数分解界）、博弈论与通信复杂度等 5 项开放问题及 Lean 4 机检证明** | ❌ | **机制描述 ✅，批次归属与领域 ❌**：① **`arXiv:2609.40324`**（`2026-09-30`，Google Research & **Google DeepMind** 联署）确为 $O(100)$–$O(1,000)$ 次调用，但 5 个开放问题**全部位于在线学习、拍卖理论与机制设计**（Online Inverse Linear Optimization 等），非全部 Lean 4 机检；② **无条件亚指数整数分解 $L_N[1/3, 105]$** 等出自 **`2026-11-25` 独立仓库 `github.com/google-research/cogentic_research_papers`**（Gemini 4），发布时仅公开 PDF，Lean 4 源码计划后续批次释放。 | **拆分为两段**：第一段保留 `arXiv:2609.40324` 方法论与 5 个在线学习/机制设计问题；第二段单独介绍 `2026-11-25` `cogentic_research_papers` 仓库及 Lean 4 源码待释放状态。 |
| V2-43 | 4.5 L463–464 | *AlphaEvolve*（`2025.05`，48 次乘法、593 球、Borg/TPU/FlashAttention）；*AI Co-Scientist*（`2025–2026`，Elo 锦标赛） | ✅ | 全部准确（Borg 回收 ~0.7% 算力，FlashAttention 加速 ~23–32.5%；AI Co-Scientist 首发 `2025-02`，基于 Gemini 2.0）。 | 保留；可补充 AI Co-Scientist 首发时间 `2025-02`。 |
| V2-44 | 4.5 L465 | *Aletheia*（首批 6/10）与 *ProofCouncil*（“后续批次同样保持领跑，**10 题拿下 6 题**”） | ⚠️ | Aletheia（`2026-02`，Gemini 3 Deep Think，首批 6/10）准确；但 **ProofCouncil**（`arXiv:2607.09474`，ETH Zurich）在 **第二批（`2026-06-10`）拿 6/10**，在 **第三批（`2026-10-14`）已升至 9/10**（盲审最高分）。 | 更新为“ProofCouncil：第二批（`2026.06`）6/10，第三批（`2026.10`）**9/10**”，与 Aletheia 首批明确区分。 |
| V2-45 | 4.6 L473–476 | xAI Grok 4.20 & Heavy：共享 **~3T 参数 MoE**、`1.5×–2.5×` 成本、1M–2M 上下文、`grok-4.20-multi-agent` API、4 角色（Grok/Harper/Benjamin/Lucas 反对派）与 Heavy 16 角色 | ⚠️ | 共享主干降本、`1.5×–2.5×`、4/16 角色、1M–2M 上下文及 **`grok-4.20-multi-agent` API ID**（快照 `grok-4.20-multi-agent-0309`，`POST /v1/responses`）均 ✅。但 **“~3T 参数 MoE”系业内估算而非官方披露**；**4 个拟人角色名**（尤其 `Lucas` 反对派 vs 部分资料称创意/UX）主要源自**社区日志观察**而非官方正式白皮书。 | 保留架构与 API ID，但给“~3T MoE”加注“据业内估算”，给 4 角色拟人名加注“据公开演示日志/社区解析”。 |
| V2-46 | 4.6 L477–478 | Moonshot Kimi K2.5（`2026.01`）：PARL 强化学习、数十至百级子代理、**“数千次并行工具动作”** | ❌ | PARL 机制准确；但官方技术报告上限为 **最多 100 个子代理、约 1,500 次并行工具调用，端到端最高 4.5× 加速（耗时降 80%）**，“数千次”夸大。 | 改为 **“最多 100 个子代理、约 1,500 次并行工具调用，最高 4.5× 加速”**。 |
| V2-47 | 4.6 L479–480 | DeepSeekMath-V2（`2025 底`）：Generator–Verifier 自验证闭环 | ✅ | 准确（`2025-11` 开源，基于 `DeepSeek-V3.2-Exp-Base`，含 Meta-verification；IMO 2025/CMO 2024 金牌级，Putnam 2024 118/120）。 | 保留，可精确为 `2025.11` 并补成绩亮点。 |
| V2-48 | 4.7 速查矩阵 L486–499 | 12 行前沿集群速查总表 | ❌ | 除与正文同步的 5 项修订外，**L490 FastRender** 时间锚点写作 `2026.01–10`（一手博文发于 `2026.01`，未检索到 `–10` 续篇）；**L494 Navier-Stokes** 缺外力限定与 `11.20` 进展；**L496 Cogentic** 混并两批次；**L498** 笼统写“均达 6/10”；**L499** 缺 Grok 估算标注与 Kimi 精确数字。 | 逐行与 3.1–3.6、4.1–4.6 同步修订；核实并修正 L490 `2026.01–10` 为 `2026.01`。 |

### 4.5 第五章：学术实证边界与四大底层工程律（5.1–5.2，L503–539）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-49 | 5.1 L509–513 | Google Research/DeepMind/MIT *Towards a Science of Scaling Agent Systems*：17.2× vs 4.4×、~45%、`β=-0.408`、`+80.9%`、`−39%` 至 `−70%` | ✅ | 全部核心数字与 `https://arxiv.org/abs/2512.08296`（`2025.12`；初版 180 配置、更新版 260 配置；4 基准：Finance-Agent `+80.9%`、PlanCraft `−39%～−70%` 等）完全一致。 | 保留，补 `arXiv:2512.08296`、年月与基准名。 |
| V2-50 | 5.1 L515–522 | UC Berkeley MAST *Why Do Multi-Agent LLM Systems Fail?*：7 框架、1,600+ 轨迹、41%–86.7%、3 大类（44.2%/32.3%/23.5%）与 14 子项 | ✅ | 与 `https://arxiv.org/abs/2503.13657`（`NeurIPS 2025`；**1,642** 条轨迹、κ=0.88）高度一致。分项加和核验：设计类 44.2%、失调类 **32.35%**（四舍五入 32.3%）、验证类 23.5%（6.2% 对应 Premature termination）。 | 保留，补 `arXiv:2503.13657`、`NeurIPS 2025`、精确轨迹数 `1,642` 与 `32.35%` 四舍五入说明。 |
| V2-51 | 5.1 L524（*Agentless*） | `Agentless` 以 `<$1（约 $0.35–$0.70/题）` 击败众多早期框架 | ❌ | `https://arxiv.org/abs/2407.01489`（Xia et al., `2024.07`）实报 **`$0.34`**（初版 27.33%）至 **`$0.70`**（更新版 32.00%），评测基准为 **SWE-bench Lite**（非 Verified）。 | 将 `$0.35` 改为 **`$0.34`** 并明确标注 **SWE-bench Lite** 与 `arXiv:2407.01489`。 |
| V2-52 | 5.1 L524（其余文献） | *SWE-Search*、*Magentic-One*、*HyperAgent*、*MetaGPT* | ✅ | 全部真实且定性描述准确（arXiv ID 见第三章索引）。 | 保留。 |
| V2-53 | 5.2 L528–539 | 四大底层工程律（拓扑与神谕 / 拆分边界 / 状态治理 / 经济异构与反比演化） | ✅ | 系全篇归纳总结，与核心实证逻辑自洽，无新增未证实硬数字。 | 保留（注：L533“20 代理即显著退化”与 Cursor FastRender 实验对应）。 |

### 4.6 第六章：架构选型决策框架、协议栈与 2027+ 展望（6.1–6.3，L543–617）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-54 | 6.1 图 7 L545–562 | “拆与不拆”四象限战略决策 Mermaid 图 | ✅ | 与 5.1–5.2 实证规律及各案例映射准确一致。 | 保留。 |
| V2-55 | 6.1 选型矩阵 L564–571 | 6 场景推荐矩阵；其中 **L567** 推荐 `DeepSeek ralph` 用于跨小时绿地应用构建 | ⚠️ | 其余 5 行准确；唯 L567 将 `DeepSeek ralph` 仍列为现行原生工具模板，与 `@deepseek-ai/dsh v0.4.0-rc.1`（`2026-12-26`）移除原生 `ralph` 不符。 | 将 L567 `DeepSeek ralph` 改为“DeepSeek `ralph` 早期设计 / 社区插件（如 `ralph-flow-dsh`）”。 |
| V2-56 | 6.2 L579（MCP） | `MCP（Model Context Protocol）统一解决单个代理纵向连接本地工具、数据库与 API`（未提基金会归属与最新规范版本） | ⚠️ | **`2025-12`** Anthropic 联合 Block、OpenAI 成立 Linux Foundation 旗下 **Agentic AI Foundation (AAIF)** 并捐赠 MCP；最新核心规范 **`2026-07-28`** 已重构为**无状态核心**（移除会话级持久状态与 `initialize` 握手，改为每请求 `params._meta` + 强制 `server/discover`，Tasks 迁为扩展，新增 MCP Apps）。 | 补充 `2025.12` 捐赠 AAIF 及 `2026-07-28` 无状态核心规范演进。 |
| V2-57 | 6.2 L579（A2A） | `A2A（Agent2Agent Protocol）……移交 Linux 基金会 AAIF……通过 /.well-known/agent.json Agent Cards` | ⚠️ | **发现路径已废弃**：`/.well-known/agent.json` 属早期 0.x 草案；**A2A v1.0（`2026-03-12`）已统一改为 `/.well-known/agent-card.json`**（引入 JWS 签名名片与 `a2a.proto` 多传输）；完整时间线：`2025-04` Google 发起 → `2025-06` 捐 Linux Foundation → **`2025-08` IBM ACP 正式并入** → `2026-03-12` v1.0 → `2026-08` 加入 AAIF。 | 改为 **`/.well-known/agent-card.json`**（可括注旧版 0.x 为 `agent.json`），补注 ACP 合并与 v1.0 签名名片。 |
| V2-58 | 6.2 L580（Omnigent） | 开源 `Omnigent` 元框架（YAML、统一 Web 控制面、混编多厂商、全局预算/沙盒/合规） | ⚠️ | `Omnigent` 技术描述完全准确（Apache 2.0，由 **Databricks** 发起，含 `agent.yaml`、Polly 编排器、CEL/Python 策略、E2B/Modal/Daytona/K8s）；但未提及学界同名论文 *Meta-Harness*（Stanford/MIT，自动优化 Harness）的术语歧义。 | 补注 **Databricks** 发起与 Apache 2.0；加注区分学界同名研究 *Meta-Harness*。 |
| V2-59 | 6.2 图 8 L582–607 | 2027 企业级 Meta-Harness 四层参考架构 Mermaid 图 | ✅ | 分层结构清晰，与正文一致（待 L579 更新 MCP/A2A 文本后 图 8 仍适用）。 | 保留。 |
| V2-60 | 6.3 L611–617 | 面向 2027+ 的五大演进预测 | ✅ | 属于前瞻性趋势判断，无错误事实锚点；需作者注意不将其表述为已发生事实即可。 | 保留。 |

### 4.7 附录 A 词汇表（L621–640）与附录 B 参考文献（L644–662）

| 编号 | 位置 / 行号 | 原报告表述 / 观点摘录 | 状态 | 核查依据与最新状态（含来源/日期） | 具体修订建议 |
| :---: | :--- | :--- | :---: | :--- | :--- |
| V2-61 | 附录 A L625–639 | 15 条核心术语（Agent Harness / Context Rot / Prompt Cache Fork / Lossy Handoff / Oracle & Delta Debugging / Slack / Sprint Contract / Rubrics / NDI / Verified Ledger / Overlapping Tree Aggregation / Team Scaling Factor / Artifacts-as-Truth / Escalation / PARL） | ✅ | 各定义与原文献一致且表述精准。 | 保留（注：L627 `Prompt Cache Fork` 提及 `dsh subagent_fork`，在 `v0.4.0-rc.1` 仍有效 ✅）。 |
| V2-62 | 附录 A L640 | `Meta-Harness（元框架层）` 定义 | ⚠️ | 未区分 2026 学界同名论文 *Meta-Harness: End-to-End Optimization of Model Harnesses*（Stanford/MIT）。 | 增加一句话消歧注释。 |
| V2-63 | 附录 B 一.1–3 L647–649 | Anthropic / OpenAI / Google 一手工程文献 | ⚠️ | 全部核心篇目真实无虚构；**需修订/补全**：① L647 补列 Anthropic `2026-03-24` 独立篇名 ***Harness design for long-running application development***（Prithvi Rajasekaran et al.）；② L648 修正 `openai/math` 篇数说明（`722→719`）并补 `2026-11-20` Buckmaster–Alpöge 文献及 Harness Eng. 精确日期 `2026-02-11`；③ L649 标注 A2A v1.0 & AAIF，补注 Google Jules `2026-12-31` 关停。 | 按左栏补齐篇名、日期与最新状态，并尽量附官方 URL。 |
| V2-64 | 附录 B 一.4–8 L650–654 | Cursor / Cognition / DeepSeek / xAI & Moonshot / 开源生态文献 | ⚠️ | ① **L650** FastRender 时间 `2026.01–10` 需核实（一手发于 `2026.01`）；② **L651** 可补第二篇作者 Walden Yan 及收购 Windsurf 背景；③ **L652** 须标注 `workflow`/`ralph` 为 `v0.3.x` 早期设计（`v0.4.0-rc.1` 已移除）；④ **L654** `Pi` 可补 `badlogic/pi-mono` 迁移背景，Jules/Windsurf 补状态变更，`Omnigent` 补 Databricks。 | 同步更新各条元数据与状态注记。 |
| V2-65 | 附录 B 二.1–3 L657–659 | *Stellar Colosseum*、*Cogentic*、`ProofCouncil` & `First Proof` | ⚠️ | ① **L657** 补 `arXiv:2609.15983`；② **L658** **拆分 `arXiv:2609.40324`（`2026.09`）与 `github.com/google-research/cogentic_research_papers`（`2026.11.25`）**；③ **L659** 补 `arXiv:2607.09474`、`arXiv:2606.18119` 及第三批 `9/10` 成绩。 | 拆分并补齐全部 arXiv ID / GitHub 链接。 |
| V2-66 | 附录 B 二.4–6 L660–662 | Scaling Laws、MAST、Agentless / SWE-Search / Magentic-One / MetaGPT / HyperAgent | ⚠️ | 全部论文真实无虚构（未见死链/编造链接），但缺少 arXiv ID、年份与会议信息（且 L662 `Agentless` 缺 `$0.34–$0.70` 与 SWE-bench Lite 标注）。 | 补齐 `arXiv:2512.08296`、`2503.13657`、`2407.01489`、`2410.20285`、`2411.04468`、`2308.00352`、`2409.16299` 与年份。 |

---

## 五、跨章节内部一致性与图表同步问题汇总

1. **同一变更四处直接提及（`@deepseek-ai/dsh` `workflow` / `ralph`）+ 摘要语境对齐**：2.4 L147、2.9 总表 L263、6.1 选型表 L567、附录 B L652 共 4 处直接提及 `workflow`/`ralph`，须**同步修改**，否则正文标注“已移除”而选型表仍推荐 `DeepSeek ralph` 会导致自相矛盾（另摘要 L20 仅写“DeepSeek Harness / Pi 的磁盘产物交接”，未提及 `workflow`/`ralph`，可按需对齐表述语境）。
2. **同行路径自相矛盾（Claude Code L102）**：同一句前半写项目级 `.claude/teams/`（错误），后半写用户级 `~/.claude/tasks/`（正确）。统一修正为 `~/.claude/teams/{team-name}/` 与 `~/.claude/tasks/{team-name}/`。
3. **正文、图 3 与表 2.9 的同一绝对化表述（`dsh` `97%–99.6%`）**：L147、图 3 L241、表 2.9 L263 三处均未注明“实测峰值区间”，建议同步弱化。
4. **正文与图 4 的速率夸大（FastRender）**：图 4 L315 与正文 L321 均写“每小时数千次提交”，须同步改为“峰值约 1,000 次提交/小时”；表 4.7 L490 与附录 B L650 的 `2026.01–10` 亦须同步核实修正。
5. **数量声明与列举不符（Gas Town L343 & 图 5）**：正文声明“七类显式工厂角色”但只列 6 组（漏 `Crew`）；图 5 同样未绘出 `Crew`。
6. **两批次混并波及三处（`Cogentic`）**：4.4 L427、4.7 表 L496、附录 B L658（及图 6 标题说明）须同步拆分 `2026.09` `arXiv:2609.40324` 与 `2026.11.25` `cogentic_research_papers`。
7. **跨章成绩不一致风险（`ProofCouncil`）**：4.5 L465 与 4.7 表 L498 均未更新至第三批 `9/10`，且 L498 把 Aletheia 首批与 ProofCouncil 后续批笼统写成“均达 6/10”。
8. **分类定位交叉（Gas Town 与 Trae）**：Gas Town 在 L43 / 图 1 L64 归入 L2 集群，同时出现在 2.9 表 L267（建议加脚注说明）；Trae 在 2.9 表 L269 提及“跨 7+ 模型后端”，2.7 正文 L183 未提（非矛盾，可补一句对齐）。
9. **图表形式核对**：原报告 v2 **未包含 ASCII 架构图**，全部 8 张示意图均为标准 **Mermaid 图**（图 1 L52、图 2 L193、图 3 L237、图 4 L304、图 5 L347、图 6 L436、图 7 L551、图 8 L584）。
10. **与 v1 对比同步提示**：若作者同时维护 v1 与 v2，须确保 FastRender 时长（统一“约一周/168h”）、`openai/math`（统一 `722→719`）、MCP（AAIF + `2026-07-28`）、A2A（`agent-card.json`）、*Agentless*（`$0.34–$0.70` SWE-bench Lite）、Kimi K2.5（~1,500 次工具调用 / 4.5×）及 `dsh` `v0.4.0-rc.1` 全部对齐。

---

## 六、无法从公开信息完全核实、需作者 / 内网复核的条目汇总

| 序号 | 位置 / 行号 | 待复核表述 | 无法完全确认的原因 | 建议复核动作 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | 2.1 L102 | Claude Code **`TeammateTool`** 作为当前公开工具名 | 公开搜索多将其归为早期/系统提示词/社区概念名，官方文档主要描述 `~/.claude/teams/` 与 `~/.claude/tasks/` 文件协议 | 对照最新 Claude Code 官方 CLI/工具清单核实 |
| 2 | 3.1 L282–283 | Anthropic 43k 报告中 **`“隔离智能体频道（Isolated Agent Channels）”`** 专名与 **“初期探索提速不显著”** 的精确口径 | 公开摘要确认了“隔离/分舱环境”及“后期任务阶段收益显著（pay off heavily late in a task）”，但未逐字命中上述中文回译表述 | 核对 `2026-12-15` Anthropic Institute 报告原文措辞 |
| 3 | 4.1 L392 | `openai/math` 中约 300 篇 Lean 4 证明是否 **“全部零 `sorry` 占位符”** | 公开媒体/汇总报道仅确认约 300/719（~42%）附 Lean 4 形式化覆盖，未独立证实零 `sorry` 覆盖率 | 检视 `github.com/openai/math` 仓库实际 `sorry` 扫描统计 |
| 4 | 4.4 L427 / 附 B L658（附注） | `cogentic_research_papers`（`2026-11-25`）宣称的 Mathlib-only Lean 4 形式化是否**已在 `2026-12-29` 前全部放出** | `2026-11-25` 首发 README 称 Lean 4 源码随后续批次发布，公开摘要未能确认截至 `12-29` 是否已补齐全部文件 | 直接访问 `github.com/google-research/cogentic_research_papers` 仓库核验提交记录 |
| 5 | 4.7 L490 / 附 B L650（附注） | FastRender 时间区间 **`2026.01–10`** 中 `–10` 的出处 | 一手博文发于 `2026-01`，检索未找到 `2026-10` 官方架构续篇 | 若系笔误则改为 `2026.01`；若指第三方评审或内部更新请补对应出处 |
| 6 | 4.6 L474（附注） | Grok 4.20 **`~3T 参数 MoE`** 与 **`Harper`/`Benjamin`/`Lucas`** 精确角色定义 | xAI 官方未披露参数量；角色人设名与 `Lucas`（反对派 vs 创意/UX）存在社区解析差异 | 维持“据业内估算/据公开演示日志解析”审慎标注 |
| 7 | 2.4 L147 / 2.9 L263（附注） | DeepSeek Harness **`97%–99.6%`** Prefix Cache 命中率下限来源 | 社区实测峰值可达 `~99.6%`，但未见官方固定下限 `97%`（常见实测报道区间 `80%–99.6%`） | 若源自作者自测数据，注明测试负载与模型版本（如 DeepSeek V4 Pro/Flash） |
