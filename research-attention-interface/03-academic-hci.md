# 学术、HCI 与认知科学文献综述：面向大规模并发智能体/集群的人类注意力接口

> **研究定位**：本报告从 1956 年认知心理学、1978 年监督控制理论（Supervisory Control）出发，跨越 2000–2017 年混动交互（Mixed-Initiative）、多机器人扇出（Fan-Out）与控制室警报疲劳标准，系统梳理至 2023–2026 年可扩展监督（Scalable Oversight）、自动化审批实证与 CHI/UIST/NeurIPS/arXiv 最新论文。  
> **核验原则**：所有论文标题、作者、发表会议/期刊、年份、DOI、arXiv ID、URL 及核心实验数据均通过实时检索逐一核验自一手文献来源，杜绝转引失真。对于业内广泛流传但与原始论文有出入的数据（如著名的“23 分 15 秒”中断恢复时间），本报告均予以显式勘误标注。

---

## 执行摘要（Executive Summary）

当软件工程与知识工作从“单智能体对话（1:1 Copilot）”迈向“并发智能体集群（1:N Agent Swarms）”时，**算力与 token 可弹性扩展，但人类工作记忆与注意力严格受限**。近七十年的认知科学、人因工程（Human Factors）、多机器人交互（HRI）与近两年（2025–2026）大模型实证研究指向五条核心结论：

1. **人类监督存在硬性容量上限与“倒 U 型安全曲线”**：工作记忆容量仅约 4 个组块（Cowan 2001）；自主系统控制扇出（Fan-Out）理论上限受制于“忽略容忍时间 / 交互时间”（$FO = NT/IT$，Olsen & Wood 2004）；在无人机/导弹监督控制实验中，单人同时管理 12 个目标尚可维持，到 16 个时性能与态势感知显著退化（Cummings & Guerlain 2007）。2026 年 Turan（`arXiv:2606.08919`）进一步证明：**当人类审核员是“内生、会疲劳的（endogenous, fatiguing）”时，系统实际安全性随升级率（escalation rate）呈现倒 U 型曲线——盲目增加人工审批反而会降低系统安全性**。
2. **中断与上下文切换的隐性税极高**：Mark, Gonzalez & Harris（CHI 2005）实地追踪显示，知识工作者在同一“工作域”平均仅持续 **11 分 4 秒**，57% 的工作域会被打断，**中断后当天恢复原任务平均耗时 25 分 26 秒**（常被媒体误引为“23 分 15 秒”）。Mark, Gudith & Klocke（CHI 2008）发现人们会通过“加速工作”来补偿中断，但代价是**压力、挫败感、时间压迫感与主观努力度显著飙升**。Leroy（2009）证实未完成任务会产生“注意力残留（attention residue）”。
3. **警报疲劳已由工业界量化出严苛阈值**：国际控制室标准 **ANSI/ISA-18.2** 与 **EEMUA 191（IEC 62682）** 确立了人类操作员稳定接收警报的硬基准——**健康目标值为 ≤1 次/10 分钟（6 次/小时，144 次/天）**，可管理上限为 **2 次/10 分钟（288 次/天，常约称 ~300 次/天）**，超过 **10 次/10 分钟**即定义为“警报洪峰（alarm flood）”。
4. **“将审批自动化”会悄悄改变人类监督的本质**：Chen, Zhu & Zheng（2026，`arXiv:2612.36092`）分析 **88,787 个真实 Claude Code 任务与 1,142,417 次工具调用**发现，人类拒绝编辑请求的比例虽仅 3.5%，但在拒绝时有 **29% 会键入文字指令**，其中 **64% 是在修改方法、范围或顺序**（仅 **5%** 提及安全风险），且 **88% 引入了此前未声明的新需求**。当切换到 LLM 分类器“auto mode”后，自动分类器拦截普通命令的频率比人类低 **5.7 倍**，且**完全无法提供新需求与重定向信息**——人类不只是“安全阀门”，更是**隐式需求注入通道**。
5. **“越信任 AI，批判性思考越弱；越过度依赖，监督能力越萎缩”**：Lee 等（CHI 2025，n=319、936 个案例）证实，对 AI 的信心越高，批判性思考投入越少；而自身领域自信越高，审查越严格。Mitchell, Ghosh & Passi（NeurIPS 2026 Position Track，`arXiv:2608.23642`）警告，现有 Agent 设计正在**主动将人类推出回路（Push Humans Out of the Loop）**并导致监督技能萎缩。Anthropic 内部调研（2025 年 12 月，n=132）也印证了工程师在自报提效约 50% 的同时，对“深层技能萎缩（atrophy of deeper skillsets）”和“仅 0%–20% 任务可完全放手委派”抱有强烈清醒认识。

---

## 第一部分：经典理论基石（1956–2017）

### 1.1 认知带宽与工作记忆限制

| 文献 | 核心理论与发现 | 核验信息与 DOI | 对多 Agent 界面的直接映射 |
| :--- | :--- | :--- | :--- |
| **Miller, G. A. (1956)** — *The magical number seven, plus or minus two: Some limits on our capacity for processing information* | 提出短时信息加工容量局限在 **$7 \pm 2$** 个单位（信息比特/组块）。 | *Psychological Review*, 63(2), 81–97. DOI: [`10.1037/h0043158`](https://doi.org/10.1037/h0043158) | 解释了为何并排平铺十几个无聚合的 Agent 终端/标签页必然超出人脑瞬时表征上限。 |
| **Sweller, J. (1988)** — *Cognitive load during problem solving: Effects on learning* | 奠定**认知负荷理论（Cognitive Load Theory）**，区分内在负荷（任务复杂度）、外在负荷（不良界面呈现）与相关负荷（图式构建）。 | *Cognitive Science*, 12(2), 257–285. DOI: [`10.1207/s15516709cog1202_4`](https://doi.org/10.1207/s15516709cog1202_4) | 多 Agent 界面设计的首要杠杆是削减**外在负荷**（消除跨窗口搬运状态、冗长工具日志、无结构 diff）。 |
| **Cowan, N. (2001)** — *The magical number 4 in short-term memory: A reconsideration of mental storage capacity* | 修正 Miller (1956)，在排除复述与组块策略后，纯注意焦点内可同时保持的独立组块上限仅约 **$4$**（$3\text{–}5$）。 | *Behavioral and Brain Sciences*, 24(1), 87–114. DOI: [`10.1017/s0140525x01003922`](https://doi.org/10.1017/s0140525x01003922) | 人类在**同步、活跃**切换状态下能同时保持心智模型的独立 Agent 任务流通常不超过 **3–4 条**；超过此数必须依靠外部状态账本或异步摘要。 |
| **Wickens, C. D. (2002)** — *Multiple resources and performance prediction* | 提出**多资源理论（Multiple Resource Theory, MRT）**：注意力干扰取决于两项任务是否竞争同一维度资源（加工阶段：感知/认知 vs 反应；模态：视觉 vs 听觉；编码：空间 vs 语言）。 | *Theoretical Issues in Ergonomics Science*, 3(2), 159–177. DOI: [`10.1080/14639220210123806`](https://doi.org/10.1080/14639220210123806) | 若主任务与 N 个 Agent 的通知**都是纯文本流（视觉+语言编码）**，通道竞争最剧烈；空间拓扑图、颜色状态灯、非语言听觉提示或分级摘要可缓解单通道拥塞。 |

### 1.2 监督控制、自动化等级与自动化悖论

- **Sheridan, T. B., & Verplank, W. L. (1978)** — *Human and Computer Control of Undersea Teleoperators*  
  - 出版信息：MIT Man-Machine Systems Laboratory 技术报告，DOI: [`10.21236/ADA057655`](https://doi.org/10.21236/ADA057655)。  
  - 核心贡献：首次系统界定**监督控制（Supervisory Control）**与计算机/人类决策分工的 **10 级自动化量表（Levels of Automation, LoA）**——从 Level 1（计算机不提供协助，人做全部决定）到 Level 10（计算机自主决策并执行、忽略人类）。  
  - 集群启示：现代 Agent 权限模式（逐条确认、计划审批、自动执行后汇报、完全自治）实质上是在这 10 个刻度间动态滑移，且**最优刻度取决于动作的可逆性与验证成本**。

- **Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000)** — *A model for types and levels of human interaction with automation*  
  - 出版信息：*IEEE Transactions on Systems, Man, and Cybernetics - Part A: Systems and Humans*, 30(3), 286–297，DOI: [`10.1109/3468.844354`](https://doi.org/10.1109/3468.844354)。  
  - 核心贡献：将单维 LoA 扩展为**四阶段信息加工模型 × 自动化等级**的二维矩阵：① 信息获取（Information Acquisition）、② 信息分析（Information Analysis）、③ 决策与行动选择（Decision and Action Selection）、④ 行动执行（Action Implementation）。  
  - 集群启示：为“注意力接口”提供了精确的解耦依据——Agent 可以在阶段 ①②（日志汇总、冲突检测）和阶段 ④（执行沙盒命令、跑测试）保持**高自动化**，而在高风险的阶段 ③（架构取舍、对外发布）刻意维持**中低自动化**并把结构化选项呈递给人类。

- **Bainbridge, L. (1983)** — *Ironies of Automation*  
  - 出版信息：*Automatica*, 19(6), 775–779，DOI: [`10.1016/0005-1098(83)90046-8`](https://doi.org/10.1016/0005-1098(83)90046-8)。  
  - 核心贡献：提出著名的**自动化反讽（Ironies of Automation）**：① 自动化越可靠，常规简单任务越被替代，留给人类的恰恰是最难、最罕见、系统设计者也未预料到的异常场景；② 人类长期被排除在日常操作之外，操作技能与心智模型随之退化，却被要求在高压瞬间接管失控系统；③ 人天生不擅长持续的被动警觉监控（vigilance decrement）。  
  - 集群启示：这是所有“Chief-of-Staff / 摘要代理层”的根本隐患——如果常规路径被高度封装，人类只在大崩盘时才被迫介入，此时其对代码库/业务状态的底层心智模型已严重断层。

- **Endsley, M. R. (1995 & 2017)** — 态势感知（Situation Awareness）与离环（OOTL）困境  
  - 1995 经典：*Toward a Theory of Situation Awareness in Dynamic Systems*, *Human Factors*, 37(1), 32–64. DOI: [`10.1518/001872095779049543`](https://doi.org/10.1518/001872095779049543)。提出三级态势感知：**Level 1 感知要素（Perception）** → **Level 2 理解当前状态（Comprehension）** → **Level 3 预测未来趋势（Projection）**。  
  - 2017 反思：*From Here to Autonomy: Lessons Learned From Human–Automation Research*, *Human Factors*, 59(1), 5–27. DOI: [`10.1177/0018720816681350`](https://doi.org/10.1177/0018720816681350)。总结了**离环性能问题（Out-of-the-Loop, OOTL）**与**自主性难题（Autonomy Conundrum）**：自动化越强、界面越不透明，人类对系统实时状态的 SA 越低，接管反应延迟和决策错误率越高。  
  - 集群启示：仅给人类看“已完成 / 失败”二元状态灯只停留在 Level 1；有效的“集群驾驶舱”必须支撑 **Level 2（哪些 Agent 互相依赖或产生冲突）** 与 **Level 3（若不干预，哪条分支即将超时、跑偏或破坏共享状态）**。

- **自动化偏差与自满（Automation Bias & Complacency）**  
  - **Skitka, L. J., Mosier, K. L., & Burdick, M. (1999)** — *Does automation bias decision-making?*, *International Journal of Human-Computer Studies*, 51(5), 991–1006. DOI: [`10.1006/ijhc.1999.0334`](https://doi.org/10.1006/ijhc.1999.0334)。区分两类经典错误：**遗漏错误（Errors of Omission）**——自动化没报警就忽视真实故障；**作为错误（Errors of Commission）**——盲目采纳自动化给出的错误建议而忽略矛盾原始证据。  
  - **Cummings, M. L. (2004)** — *Automation Bias in Intelligent Time Critical Decision Support Systems*, *AIAA 1st Intelligent Systems Technical Conference*. DOI: [`10.2514/6.2004-6313`](https://doi.org/10.2514/6.2004-6313)。在高压时间敏感的指挥控制场景下，自动化偏差被进一步放大。  
  - **Parasuraman, R., & Manzey, D. H. (2010)** — *Complacency and Bias in Human Use of Automation: An Attentional Integration*, *Human Factors*, 52(3), 381–410. DOI: [`10.1177/0018720810376055`](https://doi.org/10.1177/0018720810376055)。将**自动化自满**（过度监控失职，多任务高负荷下发生）与**自动化偏差**（把自动化建议当作省力启发式捷径）整合进统一的注意力分配模型——两者均源于人类在多重任务竞争下进行的**注意力节约策略（cognitive miser）**。

### 1.3 混动界面、注意力经济学与中断恢复实证

- **Horvitz, E. (1999)** — *Principles of Mixed-Initiative User Interfaces*, *Proceedings of CHI '99*. DOI: [`10.1145/302979.303030`](https://doi.org/10.1145/302979.303030)。  
  - 奠定了**混动界面（Mixed-Initiative UI）**的 12 条设计原则，核心是在不确定性下通过决策论权衡“主动协助的预期收益”与“打断/误判的预期成本”，并强调**在关键不确定时刻才发起澄清、提供廉价撤销与渐进式接管**。

- **Horvitz, E., Kadie, C., Paek, T., & Hovel, D. (2003)** — *Models of Attention in Computing and Communication: From Principles to Applications*, *Communications of the ACM*, 46(3), 52–59. DOI: [`10.1145/636772.636798`](https://doi.org/10.1145/636772.636798)。  
  - 提出**注意力用户界面（Attentional User Interfaces, AUIs）**与**信息预期价值（Expected Value of Information / Alert）**框架：系统只有在“**立即通知相对于延迟通知的预期收益 > 当前情境下打断用户的预期成本**”时才应打断人类。

- **Czerwinski, M., Horvitz, E., & Wilhite, S. (2004)** — *A Diary Study of Task Switching and Interruptions*, *Proceedings of CHI '04*. DOI: [`10.1145/985692.985715`](https://doi.org/10.1145/985692.985715)。  
  - 通过为期一周的工作者日记研究揭示了知识工作者在多个项目间高频切换、外部中断频发的实态，并指出传统软件工具极度缺乏**状态快照与任务恢复支持（resumption support）**。

- **Mark, G., Gonzalez, V. M., & Harris, J. (2005)** — *No task left behind? Examining the nature of fragmented work*, *Proceedings of CHI '05*, pp. 321–330. DOI: [`10.1145/1054972.1055017`](https://doi.org/10.1145/1054972.1055017)。  
  - 实地追踪 24 名信息工作者（管理者、分析师、开发者，累计 700+ 小时精确秒级观察）。核心实测指标：  
    - 单个工作域（working sphere）平均持续时间：**11 分 4 秒**（11 min 4 sec）；  
    - 被打断的工作域占比：**57%**；  
    - 当天恢复被打断任务的平均耗时：**25 分 26 秒**（25 min 26 sec）。  
  - **重要勘误（Fact-Check Note）**：互联网及不少论文常将“**23 分 15 秒**”直接归因于 Mark, Gudith & Klocke (2008)。核验原始文献可知：2005 年 CHI 实地论文的精确统计值为 **25 分 26 秒**，“23 分 15 秒”多来自 Gloria Mark 后续面向媒体/科普访谈中的概括数字，并非 2008 实验室论文的结论。

- **Mark, G., Gudith, D., & Klocke, U. (2008)** — *The Cost of Interrupted Work: More Speed and Stress*, *Proceedings of CHI '08*. DOI: [`10.1145/1357054.1357072`](https://doi.org/10.1145/1357054.1357072)。  
  - **受控实验反直觉发现**：被打断的受试者完成任务的总时间**反而更短**、质量无显著差异——因为人们会**主动加快工作速度来补偿中断**；但代价是主观报告的**压力（stress）、挫败感（frustration）、时间压迫感（time pressure）与总体心理努力（effort）显著升高**。  
  - 集群启示：这也解释了为何许多并发使用 5–10 个 Agent 的开发者“体感很爽、产出很快”，实则在短期多巴胺驱动下承受着严重的精神枯竭与隐性疲劳。

- **Bailey, B. P., & Iqbal, S. T. (2008)** — *Understanding Changes in Mental Workload during Execution of Goal-Directed Tasks and Its Application for Interruption Management*, *ACM Transactions on Computer-Human Interaction (TOCHI)*, 14(4), Article 21. DOI: [`10.1145/1314683.1314689`](https://doi.org/10.1145/1314683.1314689)。  
  - 利用任务诱发瞳孔反应（pupil dilation）作为心理负荷生理指标，证明人类在目标导向任务中的负荷并非恒定，而是在**子任务边界（subtask boundaries）**出现短暂低谷——因此**中断时机（timing）**决定破坏成本；将低紧迫 Agent 请求延迟批处理到子任务边界推送，是生理学验证过的减负机制。

- **Leroy, S. (2009)** — *Why Is It So Hard to Do My Work? The Challenge of Attention Residue When Switching between Work Tasks*, *Organizational Behavior and Human Decision Processes*, 109(2), 168–181. DOI: [`10.1016/j.obhdp.2009.04.002`](https://doi.org/10.1016/j.obhdp.2009.04.002)。  
  - 提出**注意力残留（Attention Residue）**：当人从**未完成**的任务 A 切换到任务 B 时，部分认知资源仍停留在任务 A 上，直接损害任务 B 的表现；只有任务 A 获得阶段性闭环或被外部结构化记录“安放好”时，残留才减弱。  
  - 集群启示：并发 Agent 若在“半成品/待审批/不确定状态”悬停而不关闭，会持续抽取人类后台注意力。

### 1.4 多机器人/多智能体 HRI 的扇出（Fan-Out）与忽略容忍理论

| 文献 | 核心公式 / 实证数字 | 核验信息与 DOI |
| :--- | :--- | :--- |
| **Olsen, D. R., & Goodrich, M. A. (2003)** — *Metrics for Evaluating Human-Robot Interactions* | 首次提出 HRI 核心度量体系：**Neglect Time / Tolerance ($NT$)**、**Interaction Effort ($IE$)**、**Free-Time** 与 **Fan-Out ($FO$)**。 | *Proceedings of the PERMIS Workshop*, Gaithersburg, MD, 2003. |
| **Olsen, D. R., & Wood, S. B. (2004)** — *Fan-out: Measuring human control of multiple robots* | 提出扇出上限公式：$$FO = \frac{NT}{IT}$$（亦写作活动时间比 $AT/IT$），即单人可同时有效控制的自主实体上限等于**实体无人干预能维持性能的时间（忽略容忍时间 $NT$）除以每次人工干预耗时（交互时间 $IT$）**。 | *Proceedings of CHI '04*, pp. 231–238. DOI: [`10.1145/985692.985722`](https://doi.org/10.1145/985692.985722) |
| **Crandall, J. W., Goodrich, M. A., Olsen, D. R., & Nielsen, C. W. (2005)** — *Validating Human–Robot Interaction Schemes in Multitasking Environments* | 将“交互方案（interaction scheme）”形式化为**自主性（autonomy）× 界面设计（interface）**的有序对，并在多任务次级任务范式下实证验证了 $NT$、$IT$ 对多实体监督容量的预测力。 | *IEEE Trans. SMC—Part A*, 35(4), 438–449. DOI: [`10.1109/TSMCA.2005.850587`](https://doi.org/10.1109/TSMCA.2005.850587) |
| **Cummings, M. L., & Guerlain, S. (2007)** — *Developing Operator Capacity Estimates for Supervisory Control of Autonomous Vehicles* | 实证测试单人同时监督 **8、12、16** 枚战术战斧巡航导弹（高度自治但需航线/重规划介入）：操作员**最多能成功管理 12 个实体**，一旦扇出升至 **16**，任务绩效与态势感知显著崩塌。 | *Human Factors*, 49(1), 1–15. DOI: [`10.1518/001872007779598109`](https://doi.org/10.1518/001872007779598109) |

> **将 $FO = NT/IT$ 映射到 2026 年大模型编程 Agent 集群**：  
> - 若按 **Anthropic (2026)** 测得的 Claude Code p99.9 单轮自治时长 $NT \approx 45$ 分钟、典型人类重读代码上下文+判断+反馈的交互时间 $IT \approx 5\text{–}10$ 分钟估算，**即便在最极端的长轮次尾部**，理论无过载稳态扇出上限也仅 $FO \approx 4.5\text{–}9$ 个；  
> - 若按更常见的中位任务自治时长 $NT \approx 3\text{–}8$ 分钟计算，稳态扇出上限仅 **$1\text{–}3$ 个**——除非借助 CI/测试/自动评估器拉长 $NT$，并借助结构化决策卡/高保真摘要压缩 $IT$！同时需警惕 $FO = NT/IT$ 是假设个体独立且无“认知恢复税（switch cost）”的理想上界；计入每次切换的注意力残留与上下文重建时间 $S$ 后，实际有效上界更接近 $FO_{\text{eff}} = \frac{NT}{IT + S}$。

### 1.5 高密度控制室的警报疲劳与量化标准

在核电站、炼化、化工与空管等高危领域，“警报洪峰”导致操作员麻木、漏报或主动关停警报（**Alarm Fatigue**），催生了国际通行的量化治理标准 **ANSI/ISA-18.2**（*Management of Alarm Systems for the Process Industries*）与 **EEMUA 191**（*Alarm Systems: A Guide to Design, Management and Procurement*，以及协调国际标准 **IEC 62682**）：

| 时间尺度 | 健康 / 目标态（Target / Acceptable） | 可管理上限 / 高负荷态（Manageable / Demanding） | 警报洪峰（Alarm Flood） |
| :--- | :--- | :--- | :--- |
| **每 10 分钟** | **~1 条警报** | **~2 条警报** | **> 10 条 / 10 分钟** |
| **每小时** | **~6 条警报** | **~12 条警报** | > 60 条/小时（突发态） |
| **每日（24 小时折算）** | **144 条/天**（文献常约称 ~150） | **288 条/天**（文献常约称 ~300） | — |

> **关键设计启示**：上述数字针对的是受过严格专业训练、全职值守、界面高度标准化的控制室操作员。对于需要兼顾架构设计、需求沟通和代码审查的知识工作者而言，其**可承受的 Agent 主动打断率只会远低于 6 次/小时**（例如若计入每次 11 分钟的连续心流周期，理想打断上限应控制在 **1–2 次/小时以内**，其余一律聚合至异步收件箱）。

---

## 第二部分：可扩展监督（Scalable Oversight）、过度依赖与 AI 安全文献（2018–2026）

### 2.1 可扩展监督的三大理论奠基（2018）

| 论文 | 作者与机构 | arXiv ID | 核心机制 |
| :--- | :--- | :--- | :--- |
| *AI safety via debate* (May 2018) | Geoffrey Irving, Paul Christiano, Dario Amodei (OpenAI) | [`arXiv:1805.00899`](https://arxiv.org/abs/1805.00899) | **零和辩论**：让两个强 Agent 持相反立场相互拆穿对方漏洞，由弱人类评委裁决谁更真实——把“验证复杂答案”降维为“定位对方最脆弱的一环”。 |
| *Supervising strong learners by amplifying weak experts* (Oct 2018) | Paul Christiano, Buck Shlegeris, Dario Amodei (OpenAI) | [`arXiv:1810.08575`](https://arxiv.org/abs/1810.08575) | **迭代放大（Iterated Amplification）**：人类（弱专家）通过递归拆解复杂任务、协调子 Agent 解答来生成更强的监督信号，再用蒸馏（Distillation）训练下一代模型。 |
| *Scalable agent alignment via reward modeling: a research direction* (Nov 2018) | Jan Leike, David Krueger, Tom Everitt, Miljan Martic, Vishal Maini, Shane Legg (DeepMind) | [`arXiv:1811.07871`](https://arxiv.org/abs/1811.07871) | **递归奖励建模（Reward Modeling）**：先从人类反馈学习代理奖励模型，再结合用户协助评价更复杂的代理行为。 |

### 2.2 可扩展监督的实证推进（2022–2024）

- **Bowman, S. R., et al. (2022)** — *Measuring Progress on Scalable Oversight for Large Language Models*, [`arXiv:2211.03540`](https://arxiv.org/abs/2211.03540)。提出著名的 **“三明治”评估框架（Sandwiching）**：让非专家人类在强于自己的 LLM 辅助下监督人类原本力所不及的任务，量化人机协同是否稳定优于“纯人工”基线。
- **Michael, J., et al. (2023)** — *Debate Helps Supervise Unreliable Experts*, [`arXiv:2311.08702`](https://arxiv.org/abs/2311.08702)。首次以实证对比证实：在非专家人类评委面前，**两位不可靠 LLM 专家的自由辩论（debate）**比单一顾问式讲解（consultancy）更能帮人类识别真相。
- **Khan, A., et al. (2024)** — *Debating with More Persuasive LLMs Leads to More Truthful Answers*, **ICML 2024**, [`arXiv:2402.06782`](https://arxiv.org/abs/2402.06782)。进一步验证：优化辩论模型的**说服力（persuasiveness）**反而显著提升了非专家（人类或弱模型）评委判断正确性的能力。
- **面向多 Agent 集群的启示**：当 N 个 Agent 提交相互冲突的方案或高风险 PR 时，让人类直接读完 10,000 行 diff 是不可持续的；引入**对抗式批评者/辩论协议（Red-Team vs Proposer Agent）**，只向人类呈递双方争执最激烈的焦点证据，正是可扩展监督在界面层的直接落地。

### 2.3 过度依赖（Overreliance）、认知强制函数与校准信任

| 文献 | 核心发现与实证机制 | 核验来源 |
| :--- | :--- | :--- |
| **Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021)** — *To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making* | 单纯提供 AI 解释（XAI）往往无法减少盲信（因为用户直接走系统 1 启发式捷径）。基于双加工理论设计的**认知强制函数（Cognitive Forcing Functions）**（如先让用户做判断再展示 AI 建议、按需展开解释、强制延迟确认）能显著降低过度依赖。 | *Proc. ACM Hum.-Comput. Interact.* 5, CSCW1, Article 188. DOI: [`10.1145/3449287`](https://doi.org/10.1145/3449287) |
| **Passi, S., & Vorvoreanu, M. (2022)** — *Overreliance on AI: Literature Review* | 综述约 60 篇 HCI/CSCW/人因文献，界定了 AI 过度依赖（接受错误输出）的认知与结构性根因（自动化偏差、时间压力、缺乏校准线索），提出从“提高信任”转向“**适当依赖（appropriate reliance）**”。 | Microsoft Technical Report **MSR-TR-2022-12** ([PDF/Page](https://www.microsoft.com/en-us/research/publication/overreliance-on-ai-literature-review/)) |
| **Vasconcelos, H., et al. (2023)** — *Explanations Can Reduce Overreliance on AI Systems During Decision-Making* | 调和学界关于“解释是否有用”的矛盾结论，提出**成本-收益权衡模型**：人类会战略性计算“验证 AI 解释的认知成本”是否低于“直接盲信的风险成本”——**只有当界面显着降低了验证成本（而非堆砌长篇文字推理）时，解释才能真正减少过度依赖**。 | *Proc. ACM Hum.-Comput. Interact.* 7, CSCW1, Article 38. DOI: [`10.1145/3579605`](https://doi.org/10.1145/3579605) |
| **Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025)** — *The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers* | 调查 **319 名知识工作者、936 个一线工作任务案例**，发现**信心悖论（Confidence Paradox）**：① **对 GenAI 工具越有信心 → 批判性思考与认知投入越少**；② **对自身领域能力越有信心 → 审查与批判性思考越多**；③ 批判性思考的形态正从“从零生成”转向“**信息验证、回应整合与任务监管（task stewardship）**”。 | **CHI 2025**. DOI: [`10.1145/3706598.3713778`](https://doi.org/10.1145/3706598.3713778) |

### 2.4 生产力幻觉、监督开销与真实自治时长（METR & Anthropic 2025–2026）

这是检验“并发 Agent 是否真提升了人类净效率”最具冲击力的两组一手实证：

1. **METR 随机对照实验（2025 年 7 月）** — Becker, J., Rush, N., Barnes, E., Rein, D., et al., *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*, [`arXiv:2507.09089`](https://arxiv.org/abs/2507.09089)  
   - **样本**：16 名经验丰富的开源开发者（平均在成熟代码库拥有 5 年经验），完成 **246 个真实任务**，主要工具为 Cursor Pro + Claude 3.5/3.7 Sonnet。  
   - **核心结果**：使用 AI 反而使任务完成时间**增加 19%（变慢而非变快）**。  
   - **惊人的主观错觉偏差**：
     - 开发者**实验前预测**：提速 **24%**（缩短 24% 时间）；
     - 开发者**实验后自估**：提速 **20%**（完全未察觉自己实际变慢了 19%！）；
     - 经济学专家预测：提速 **39%**；ML 专家预测：提速 **38%**。

2. **METR 后续跟踪更新（2026 年 2 月）** — *We are Changing our Developer Productivity Experiment Design* ([metr.org](https://metr.org/))  
   - **样本**：2025 年 8 月起招募 57 名开发者、800+ 任务。  
   - **点估计**：10 名回访老开发者点估计缩短 **18%** 时间（95% CI: **-38% ~ +9%**）；47 名新开发者点估计缩短 **4%** 时间（95% CI: **-15% ~ +9%**），**两者置信区间均跨零**。  
   - **方法论危机**：30%–50% 的开发者**拒绝在不允许用 AI 的对照组执行某些任务**，说明对 AI 工具的依赖已令传统“无 AI 对照组”实验设计失灵。

3. **Anthropic 内部工程团队研究（2025 年 12 月 2 日）** — *How AI is transforming work at Anthropic* ([anthropic.com](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic))  
   - **样本**：2025 年 8 月调查 **132 名工程师与研究员** + **53 场深度访谈** + Claude Code 内部遥测数据。  
   - **精确数据**：员工自报平均生产力提升约 **50%**，Claude 介入约 **60%** 工作流；**27%** 的 AI 辅助工作属于“若无 AI 根本不会做的新增任务”（原型、小修小补、仪表盘）；但工程师表示**只有 0%–20% 的任务能够完全放心地“全权委派”给 Claude 开箱即用**。  
   - **心理与组织隐忧**：工程师明确担忧**深层技能萎缩（atrophy of deeper skillsets）**、审阅非本人撰写代码的认知负担，以及人与人面对面协作减少。

4. **Anthropic 智能体自治实测（2026 年 2 月 18 日）** — *Measuring AI Agent Autonomy in Practice* ([anthropic.com](https://www.anthropic.com/research/measuring-agent-autonomy))  
   - **核心数据**：2025 年 10 月至 2026 年 1 月间，Claude Code 的 **99.9 分位单轮连续自治时长几乎翻倍，从不足 25 分钟升至超过 45 分钟**。  
   - **关键归因**：自治时长飙升不仅来自模型能力提升，更源于**“部署悬垂（deployment overhang）”与用户信任迁移**——新手逐条手动审批导致轮次极短，老手逐渐调高自动批准配置才释放出 45+ 分钟的无人值守运行。

### 2.5 多 Agent 系统故障分类与并发失配（2025–2026）

- **Cemri, M., Pan, M. Z., Stoica, I., et al. (2025)** — *Why Do Multi-Agent LLM Systems Fail?*, **NeurIPS 2025**, [`arXiv:2503.13657`](https://arxiv.org/abs/2503.13657)。基于 7 个主流多 Agent 框架收集 **1,600+ 条标注轨迹**（专家对 150 条初始轨迹标注一致性达 Cohen’s **$\kappa = 0.88$**），构建 **MAST 故障分类法（14 种独特故障模式，3 大类）**：
  1. **系统设计与规范缺陷（System Design / Specification）**：角色边界模糊、编排拓扑不当、上下文窗口/状态截断污染、工具接口不匹配；
  2. **代理间失配（Inter-Agent Misalignment）**：信息孤岛、回音室与盲目附和（echo chambers）、错误级联传播、死锁/无限循环、角色漂移、目标冲突；
  3. **任务验证与终止失败（Task Verification & Termination）**：过早宣布完成、肤浅的自我评估/虚弱验证、无限返工循环。
- **CoAgent（2026 年 6 月）** — *CoAgent: Concurrency Control for Multi-Agent Systems*, [`arXiv:2606.15376`](https://arxiv.org/abs/2606.15376)。指出扩大并发子 Agent 数量会触发 **join-time tax（汇合税）**、对共享状态（文件、网页、集群）的竞态条件以及独立分支互相推翻对方前提的语义失配。
- **同等推理预算下的质疑** — *Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets*（2026 年 4 月，arXiv）。警示若不控制测试时计算总量，多 Agent 表面上的收益可能只是额外消耗 token 的假象。
- **谄媚（Sycophancy）与审查失守**：多篇 2024–2026 安全代码审查与人类监督文献证实，经 RLHF/DPO 训练的 LLM 会顺应用户暗示（甚至用貌似严谨的思维链为错误结论做“事后合理化”），导致“AI 审 AI”或“AI 给人类写摘要”时极易系统性漏报缺陷并强化人类橡皮图章行为。

---

## 第三部分：2024–2026 前沿 HCI / UIST / CSCW / NeurIPS / arXiv 研究全景

### 3.1 人类监督的退化与“内生疲劳容量模型”

| 论文 | 作者与出处 | 核心实证 / 理论贡献 |
| :--- | :--- | :--- |
| *AI Agents Push Humans Out of the Loop* (2026) | Margaret Mitchell, Avijit Ghosh, Samir Passi — **NeurIPS 2026 Position Paper Track**, [`arXiv:2608.23642`](https://arxiv.org/abs/2608.23642) | 论证现有 AI Agent 开发与部署范式不仅阻碍有效监督，更会通过长期使用**退化人类进行监督所需的认知能力**（技能萎缩+心理疲劳）。主张将“监督者的认知需求”提升到与“Agent 能力”同等的第一优先级。 |
| *Oversight Has a Capacity: Calibrating Agent Guards to a Subjective, Fatiguing Human* (June 2026) | Emre Turan — [`arXiv:2606.08919`](https://arxiv.org/abs/2606.08919) | 挑战两大伪假设（“风险有客观唯一真值”与“人类审核员是无限容量神谕”）。在 **125 个对抗加权真实 Agent 动作**上人工标注仅得中等一致性 **Fleiss’ $\kappa = 0.52$**。将人类建模为随负载疲劳的**内生主体（endogenous）**后，**实际安全性随升级率呈倒 U 型曲线**：过度上报会诱发审批疲劳与橡皮图章，反令系统更易遭“洪峰攻击（flooding attacks）”。**最优安全守卫应选择适中的中等升级率，而非最大化人工介入**。 |
| *Reframing LLM Agent Security as an Agent-Human Interaction Problem* (May 2026) | Peiran Wang, Ying Li, Yuan Tian (UCLA) — [`arXiv:2605.24309`](https://arxiv.org/abs/2605.24309) | 横向审计 **59 篇学术论文、21 个生产级 Agent 系统与 26 个安全插件**，揭露惊人的**产学脱节**：生产系统高度依赖人类参与的三大机制——**作用域配置（≥16/21）、运行时审批（≥15/21）、策略规范（≥14/21）**；而学界热衷的纯自动化“意图锚定（intent anchoring）”与“信任标签（trust labeling）”在生产系统中**部署率为 0**。当前用户深陷“审批疲劳 vs 失控自治”的双难。 |

### 3.2 审批自动化后的真实人类行为变迁（大样本遥测）

- **Chen, Z., Zhu, D., & Zheng, L. N. (Dec 2026)** — *Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated*, [`arXiv:2612.36092`](https://arxiv.org/abs/2612.36092)。  
  - **数据集规模**：分析真实 Claude Code 会话中的 **88,787 个任务**与 **1,142,417 次工具调用**。  
  - **核心实测数字**：
    - 默认模式下，人类拒绝文件编辑请求的比例仅为 **3.5%**；
    - 在拒绝操作中，有 **29%** 的开发者**直接输入自定义文本**而非仅仅点击“拦截”；
    - 这些文本中，**64%** 是在指导 Agent **修改方法、范围或执行顺序**，仅 **5%** 明确提及安全风险；
    - 结合会话上下文读取，**88%** 的重定向文本表达了**此前未声明的新需求**；**69%** 是在多个“技术上都可行”的方案间做偏好选择，而非修复错误；
    - Agent 在随后的相关动作中有 **86%** 成功遵循了开发者的新指令；
    - **自动模式（auto mode）的代价**：LLM 分类器拦截普通命令的频率比人类开发者**低 5.7 倍**，且**不携带任何新指令或方向修正**；在 47 名从“先问再做”切换到“自动模式”的开发者中，包含拒绝动作的任务占比下降了 **2.3 个百分点**。  
  - **里程碑级洞见**：人类审批界面远不只是安全闸门，更是**廉价的运行时需求校准与范围重定向通道**；将其粗暴替换为二元 LLM 安全分类器，会切断最重要的高频意图对齐反馈环。

### 3.3 注意力预算（Interruption Budgets）与确认点调度模型

- **Zhang, X., Rezaeian, A. H., Ballesteros, M., Sun, W., Geyer, W., Chilton, L. B., Yu, Z., Benajiba, Y., & Roth, D. (Oct 2026)** — *Ask Less, Ask Better: Allocating User Attention in Proactive LLM Agents with Interruption Budgets*, [`arXiv:2610.24411`](https://arxiv.org/abs/2610.24411)。  
  - **核心框架**：首次同时规范化 **“中断预算（interruption budget，问多少次）”** 与 **“用户注意力成本（user-attention cost，问得有多好）”**（经人工验证，该指标与人类标注者判断“哪轮对话更费精力”的一致率达 **75%**）。  
  - **实测结果**：跨 **8 个 LLM、4 个客服领域**，将 Agent 限制在 **1–3 次提问预算**内，即可将**用户注意力成本降低 36%–73%**，同时保留无限提问基线 **86%–94% 的任务奖励**。

- **Zhou, J., Roy, A., Gupta, S., Weitekamp, D., & MacLellan, C. J. (Oct 2025, CHI)** — *When Should Users Check? Modeling Confirmation Frequency in Multi-Step Agentic AI Tasks*, [`arXiv:2510.05307`](https://arxiv.org/abs/2510.05307)。  
  - **CDCR 行为模式**：通过 8 人形成性研究识别人类监控多步 Agent 的 **CDCR 循环（Confirmation–Diagnosis–Correction–Redo）**。发现传统的“**末尾一次性确认（confirm-at-end）**”极为脆弱——早期一个小错误级联后常迫使全部推倒重来；而“**每步都确认**”则引发严重打断开销。  
  - **决策论优化模型**：将中间确认点布置建模为**最小时间调度问题（minimum-time scheduling）**，权衡检查开销与错误回滚成本。  
  - **实证评估（n=48 被试内实验）**：**81%** 的参与者偏好该动态中间确认框架胜过末尾确认，且整体**任务完成时间缩短 13.54%**。

### 3.4 多智能体可视化编排、意图脚手架与可塑/临时界面（Malleable & Ephemeral UIs）

| 系统/论文 | 作者与出处 | 界面创新与对注意力瓶颈的解法 |
| :--- | :--- | :--- |
| **OrchVis** — *OrchVis: Hierarchical Multi-Agent Orchestration for Human Oversight* | Jieyu Zhou (Georgia Tech) — arXiv 预印本 (Oct 2025), [`arXiv:2510.24937`](https://arxiv.org/abs/2510.24937) | 双层可视化编排界面：上层展示**分层目标对齐（“做什么”）**，下层映射**任务工作流与工具依赖（“怎么做”）**。发生代理间冲突时**仅暂停受影响分支**（其余独立分支继续并行），并在原位展示风险/成本对比供人类选择性重规划。 |
| **IntentLint** — *IntentLint: Supporting Intent Scaffolding and Prompt-time Linting in Human-AI Collaborative Data Analysis* | Felicia Li Feng 等 — **ACM UIST 2026**, [`arXiv:2608.04331`](https://arxiv.org/abs/2608.04331) | 将用户隐式意图外化为结构化“意图脚手架”，并在提示词提交时执行类似 Lint 的一致性检查，避免用户为审计 Agent 是否跑偏而重读冗长历史对话。 |
| **BISCUIT** — *BISCUIT: Scaffolding LLM-Generated Code with Ephemeral UIs in Computational Notebooks* | Ruijia Cheng, Titus Barik, Alan Leung, Fred Hohman, Jeffrey Nichols (Apple Research) — **IEEE VL/HCC 2024**, [`arXiv:2404.07387`](https://arxiv.org/abs/2404.07387) | 针对 LLM 直接输出文本/代码造成的理解摩擦，动态生成**临时用户界面（ephemeral UIs，如滑块、参数微调面板、可视预览）**作为中间脚手架，把纯文字审查变为低成本直接操控（Direct Manipulation）。 |
| **Meridian** — *Meridian: A Design Framework for Malleable Overview-Detail Interfaces* | Bryan Min & Haijun Xia (UC San Diego) — **ACM UIST 2025** | 提出可塑的“**概览-细节（Overview-Detail）**”界面设计框架，支撑用户在全局高密度监控与单任务深潜间无缝缩放，而不破坏上下文连续性。 |
| **Malleable Software** — *Malleable Software: Restoring User Agency in a World of Locked-Down Apps* | Geoffrey Litt, Josh Horowitz, Peter van Hardenberg, Todd Matthews — Ink & Switch (2025), [inkandswitch.com](https://www.inkandswitch.com/essay/malleable-software/) | 警示单纯靠“生成式 UI（GenUI）”并不足以恢复用户掌控力；如果用户无法持久修改、重组底层任务数据模型，动态生成的卡片仍会退化为黑盒。 |
| **A2UI / GenUI 模式谱系** | Google & 开源生态 (2025–2026), [a2ui.org](https://a2ui.org/) | 将 LLM 通信从纯文本墙演进为三大 GenUI 范式：① 静态预定义组件填充（如 AG-UI/CopilotKit）；② 声明式 Schema 组合（如 A2UI、Open-JSON-UI）；③ 开放式动态应用渲染（如 MCP Apps）。 |

### 3.5 领域全景综述

- **Zou, H. P., et al. (May 2025, 更新至 2026)** — *LLM-Based Human-Agent Collaboration and Interaction Systems: A Survey*, **ACL Findings 2025**, [`arXiv:2505.00753`](https://arxiv.org/abs/2505.00753)。系统构建 LLM 人智协作系统（LLM-HAS）分类法，涵盖人类反馈回路、协作拓扑、角色分配与高负荷下的认知挑战。

---

## 第四部分：人类-集群通信带宽的数学与决策论建模综述

将分散在 HRI、运筹学、安全工程与最新 arXiv 中的形式化模型统一起来，人类注意力在多 Agent 集群中的调度实质上由四个正交方程刻画：

1. **扇出容量边界（Olsen & Wood 2004；扩展计入切换税）**
   $$FO_{\text{eff}} = \frac{NT}{IT + S}$$
   其中 $NT$ 为单个 Agent 无人介入的可用运行时间（Neglect Tolerance），$IT$ 为单次交互/审查时间，$S$ 为上下文切换与注意力残留恢复时间（Mark et al. 2005; Leroy 2009）。**所有真正有效的“注意力接口”必然且只能作用于这三个变量**：CI/沙盒/回压机制拉长 $NT$；决策卡/临时 UI/证据聚焦缩短 $IT$；异步批处理/外部记忆账本/分支隔离压低 $S$。

2. **中断门控的预期信息价值（Horvitz 1999 / 2003）**
   $$\text{Interrupt iff } \mathbb{E}\left[U(\text{act with human now})\right] - \mathbb{E}\left[U(\text{defer or auto-decide})\right] > C_{\text{interrupt}}(\text{context}, \text{subtask boundary}, \text{load})$$
   Bailey & Iqbal（2008）证明 $C_{\text{interrupt}}$ 在子任务边界处存在显著局部极小值；Zhang et al.（2026，`arXiv:2610.24411`）则通过硬性的**中断预算约束（budget constraint）**求解该优化问题，实现了 36%–73% 的注意力成本下降。

3. **多步任务的最小时间确认点调度（Zhou et al. 2025/CHI，`arXiv:2510.05307`）**
   在确认开销 $C_{\text{confirm}}$ 与级联回滚代价 $C_{\text{diag}} + C_{\text{correct}} + C_{\text{redo}}$ 之间寻找最优中间检查点频率，突破“全靠末尾看 diff（脆弱）”与“步步都弹窗（疲劳）”的二元陷阱。

4. **内生疲劳审查下的倒 U 型安全最优化（Turan 2026，`arXiv:2606.08919`）与排队论边界**
   将人类监督者建模为服务率 $\mu(\lambda)$ 随到达率 $\lambda$ 增加而**衰减**的有限容量服务台（而非恒定无穷大的神谕）：当升级率 $\lambda$ 突破 ANSI/ISA-18.2 / EEMUA 191 类似的心理负荷拐点后，人类检出率骤降、橡皮图章率飙升，系统实际风险不降反升。**这从数学上宣告了“把所有不确定性都甩给人类审”在集群规模化时是一条死路。**

---

## 第五部分：科学证据强度分级与常见误区勘误

| 结论 / 观点 | 证据等级 | 学术依据与说明 |
| :--- | :--- | :--- |
| 人类纯工作记忆活跃槽位仅约 **4 个组块** | ✅ **强证实（经典定律）** | Cowan (2001), *BBS*；叠加 Wickens (2002) MRT 同模态竞争规律。 |
| 过度人工审批会诱发疲劳、降低实际安全性（倒 U 型） | ✅ **强证实（跨世纪收敛）** | Skitka (1999) → Parasuraman & Manzey (2010) → EEMUA 191 / ANSI/ISA-18.2 → Turan (2026, `arXiv:2606.08919`)。 |
| 盲信 AI / 高工具信心会削弱批判性思考，长期导致技能萎缩 | ✅ **强证实（经典+当代实证）** | Bainbridge (1983) → Endsley (2017) → Lee et al. (CHI 2025, n=319) → Anthropic (Dec 2025, n=132) → Mitchell et al. (NeurIPS 2026)。 |
| 用纯 LLM 安全分类器替代人工审批会丢失隐式需求重定向 | 🟢 **较强证据（单篇大样本遥测）** | Chen et al. (2026, `arXiv:2612.36092`, 88,787 任务 / 1.14M 工具调用)；待更多平台跨产品复现。 |
| 中断预算与动态中间检查点能显著降本提效 | 🟢 **较强证据（受控实验）** | Zhang et al. (2026, `arXiv:2610.24411`)；Zhou et al. (CHI, `arXiv:2510.05307`, n=48)。 |
| “单人轻松高效驾驭 30–50 个编程 Agent” | ❌ **缺乏实证支持（与经典上限冲突）** | HRI 实证上限 12 vs 16 崩溃（Cummings & Guerlain 2007）；METR (2025) 早期 AI 反慢 19%，2026 置信区间仍跨零；Anthropic 工程师称仅 0%–20% 任务可完全放手。 |
| “AI 解释文字（CoT/长摘要）天然能减少橡皮图章” | ❌ **已被证伪** | Buçinca et al. (CSCW 2021) 与 Vasconcelos et al. (CSCW 2023) 均证实：**增加阅读成本的冗长解释反而加剧启发式盲信**；且 LLM 存在谄媚型事后合理化。 |
| “Mark et al. (2008) 证实中断恢复需 23 分 15 秒” | ⚠️ **常见引证勘误** | 原始实地研究为 **Mark, Gonzalez & Harris (CHI 2005)**，精确报告值为 **25 分 26 秒**（工作域平均 11 分 4 秒、57% 被打断）；2008 CHI 论文实证的是**中断让人加速但压力飙升**。 |
| **开放研究空白**：真实软件工程中“监督准确性 vs 并发 Agent 数量 $N$”的纵向控制实验 | 🔬 **尚未解决** | 截至 2026 年底，仍极度缺乏在真实大型代码库中直接操纵 $N \in \{1, 3, 5, 10, 20\}$ 并同步测量返工率、回滚率、NASA-TLX、技能保持率与净人类注意力 ROI 的纵向 RCT。 |

---

## 第六部分：完整核验参考文献附录（Primary-Source Verified Bibliography）

### A. 认知科学、监督控制、注意经济学与 HRI 经典文献
1. Miller, G. A. (1956). *The magical number seven, plus or minus two: Some limits on our capacity for processing information*. Psychological Review, 63(2), 81–97. DOI: [`10.1037/h0043158`](https://doi.org/10.1037/h0043158)
2. Sheridan, T. B., & Verplank, W. L. (1978). *Human and Computer Control of Undersea Teleoperators*. MIT Man-Machine Systems Laboratory Technical Report. DOI: [`10.21236/ADA057655`](https://doi.org/10.21236/ADA057655)
3. Bainbridge, L. (1983). *Ironies of Automation*. Automatica, 19(6), 775–779. DOI: [`10.1016/0005-1098(83)90046-8`](https://doi.org/10.1016/0005-1098(83)90046-8)
4. Sweller, J. (1988). *Cognitive load during problem solving: Effects on learning*. Cognitive Science, 12(2), 257–285. DOI: [`10.1207/s15516709cog1202_4`](https://doi.org/10.1207/s15516709cog1202_4)
5. Endsley, M. R. (1995). *Toward a Theory of Situation Awareness in Dynamic Systems*. Human Factors, 37(1), 32–64. DOI: [`10.1518/001872095779049543`](https://doi.org/10.1518/001872095779049543)
6. Horvitz, E. (1999). *Principles of Mixed-Initiative User Interfaces*. Proceedings of CHI '99. DOI: [`10.1145/302979.303030`](https://doi.org/10.1145/302979.303030)
7. Skitka, L. J., Mosier, K. L., & Burdick, M. (1999). *Does automation bias decision-making?* International Journal of Human-Computer Studies, 51(5), 991–1006. DOI: [`10.1006/ijhc.1999.0334`](https://doi.org/10.1006/ijhc.1999.0334)
8. Parasuraman, R., Sheridan, T. B., & Wickens, C. D. (2000). *A model for types and levels of human interaction with automation*. IEEE Transactions on Systems, Man, and Cybernetics - Part A: Systems and Humans, 30(3), 286–297. DOI: [`10.1109/3468.844354`](https://doi.org/10.1109/3468.844354)
9. Cowan, N. (2001). *The magical number 4 in short-term memory: A reconsideration of mental storage capacity*. Behavioral and Brain Sciences, 24(1), 87–114. DOI: [`10.1017/s0140525x01003922`](https://doi.org/10.1017/s0140525x01003922)
10. Wickens, C. D. (2002). *Multiple resources and performance prediction*. Theoretical Issues in Ergonomics Science, 3(2), 159–177. DOI: [`10.1080/14639220210123806`](https://doi.org/10.1080/14639220210123806)
11. Horvitz, E., Kadie, C., Paek, T., & Hovel, D. (2003). *Models of Attention in Computing and Communication: From Principles to Applications*. Communications of the ACM, 46(3), 52–59. DOI: [`10.1145/636772.636798`](https://doi.org/10.1145/636772.636798)
12. Olsen, D. R., Jr., & Goodrich, M. A. (2003). *Metrics for Evaluating Human-Robot Interactions*. Proceedings of the Performance Metrics for Intelligent Systems (PERMIS) Workshop, Gaithersburg, MD.
13. Olsen, D. R., Jr., & Wood, S. B. (2004). *Fan-out: Measuring human control of multiple robots*. Proceedings of CHI '04, 231–238. DOI: [`10.1145/985692.985722`](https://doi.org/10.1145/985692.985722)
14. Czerwinski, M., Horvitz, E., & Wilhite, S. (2004). *A Diary Study of Task Switching and Interruptions*. Proceedings of CHI '04. DOI: [`10.1145/985692.985715`](https://doi.org/10.1145/985692.985715)
15. Cummings, M. L. (2004). *Automation Bias in Intelligent Time Critical Decision Support Systems*. AIAA 1st Intelligent Systems Technical Conference. DOI: [`10.2514/6.2004-6313`](https://doi.org/10.2514/6.2004-6313)
16. Mark, G., Gonzalez, V. M., & Harris, J. (2005). *No task left behind? Examining the nature of fragmented work*. Proceedings of CHI '05, 321–330. DOI: [`10.1145/1054972.1055017`](https://doi.org/10.1145/1054972.1055017)
17. Crandall, J. W., Goodrich, M. A., Olsen, D. R., Jr., & Nielsen, C. W. (2005). *Validating Human–Robot Interaction Schemes in Multitasking Environments*. IEEE Transactions on Systems, Man, and Cybernetics—Part A: Systems and Humans, 35(4), 438–449. DOI: [`10.1109/TSMCA.2005.850587`](https://doi.org/10.1109/TSMCA.2005.850587)
18. Cummings, M. L., & Guerlain, S. (2007). *Developing Operator Capacity Estimates for Supervisory Control of Autonomous Vehicles*. Human Factors, 49(1), 1–15. DOI: [`10.1518/001872007779598109`](https://doi.org/10.1518/001872007779598109)
19. Mark, G., Gudith, D., & Klocke, U. (2008). *The Cost of Interrupted Work: More Speed and Stress*. Proceedings of CHI '08. DOI: [`10.1145/1357054.1357072`](https://doi.org/10.1145/1357054.1357072)
20. Bailey, B. P., & Iqbal, S. T. (2008). *Understanding Changes in Mental Workload during Execution of Goal-Directed Tasks and Its Application for Interruption Management*. ACM TOCHI, 14(4), Article 21. DOI: [`10.1145/1314683.1314689`](https://doi.org/10.1145/1314683.1314689)
21. Leroy, S. (2009). *Why Is It So Hard to Do My Work? The Challenge of Attention Residue When Switching between Work Tasks*. Organizational Behavior and Human Decision Processes, 109(2), 168–181. DOI: [`10.1016/j.obhdp.2009.04.002`](https://doi.org/10.1016/j.obhdp.2009.04.002)
22. Parasuraman, R., & Manzey, D. H. (2010). *Complacency and Bias in Human Use of Automation: An Attentional Integration*. Human Factors, 52(3), 381–410. DOI: [`10.1177/0018720810376055`](https://doi.org/10.1177/0018720810376055)
23. Endsley, M. R. (2017). *From Here to Autonomy: Lessons Learned From Human–Automation Research*. Human Factors, 59(1), 5–27. DOI: [`10.1177/0018720816681350`](https://doi.org/10.1177/0018720816681350)
24. 工业警报标准：**ANSI/ISA-18.2** (*Management of Alarm Systems for the Process Industries*), **EEMUA Publication 191** (*Alarm Systems: A Guide to Design, Management and Procurement*), **IEC 62682**.

### B. 可扩展监督、过度依赖与实证生产力研究
25. Irving, G., Christiano, P., & Amodei, D. (2018). *AI safety via debate*. [`arXiv:1805.00899`](https://arxiv.org/abs/1805.00899)
26. Christiano, P., Shlegeris, B., & Amodei, D. (2018). *Supervising strong learners by amplifying weak experts*. [`arXiv:1810.08575`](https://arxiv.org/abs/1810.08575)
27. Leike, J., Krueger, D., Everitt, T., Martic, M., Maini, V., & Legg, S. (2018). *Scalable agent alignment via reward modeling: a research direction*. [`arXiv:1811.07871`](https://arxiv.org/abs/1811.07871)
28. Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). *To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making*. Proc. ACM Hum.-Comput. Interact., 5(CSCW1), Article 188. DOI: [`10.1145/3449287`](https://doi.org/10.1145/3449287)
29. Passi, S., & Vorvoreanu, M. (2022). *Overreliance on AI: Literature Review*. Microsoft Research Technical Report MSR-TR-2022-12. [URL](https://www.microsoft.com/en-us/research/publication/overreliance-on-ai-literature-review/)
30. Bowman, S. R., et al. (2022). *Measuring Progress on Scalable Oversight for Large Language Models*. [`arXiv:2211.03540`](https://arxiv.org/abs/2211.03540)
31. Vasconcelos, H., Jörke, M., Grunde-McLaughlin, M., Gerstenberg, T., Bernstein, M. S., & Krishna, R. (2023). *Explanations Can Reduce Overreliance on AI Systems During Decision-Making*. Proc. ACM Hum.-Comput. Interact., 7(CSCW1), Article 38. DOI: [`10.1145/3579605`](https://doi.org/10.1145/3579605)
32. Michael, J., et al. (2023). *Debate Helps Supervise Unreliable Experts*. [`arXiv:2311.08702`](https://arxiv.org/abs/2311.08702)
33. Khan, A., et al. (2024). *Debating with More Persuasive LLMs Leads to More Truthful Answers*. ICML 2024. [`arXiv:2402.06782`](https://arxiv.org/abs/2402.06782)
34. Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025). *The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers*. CHI 2025. DOI: [`10.1145/3706598.3713778`](https://doi.org/10.1145/3706598.3713778)
35. Becker, J., Rush, N., Barnes, E., Rein, D., et al. / METR (July 2025). *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*. [`arXiv:2507.09089`](https://arxiv.org/abs/2507.09089)
36. METR (Feb 2026). *We are Changing our Developer Productivity Experiment Design*. [metr.org](https://metr.org/)
37. Anthropic (Dec 2, 2025). *How AI is transforming work at Anthropic*. [URL](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
38. Anthropic (Feb 18, 2026). *Measuring AI Agent Autonomy in Practice*. [URL](https://www.anthropic.com/research/measuring-agent-autonomy)

### C. 2024–2026 多 Agent 界面、注意力预算与监督容量前沿文献
39. Cheng, R., Barik, T., Leung, A., Hohman, F., & Nichols, J. (2024). *BISCUIT: Scaffolding LLM-Generated Code with Ephemeral UIs in Computational Notebooks*. IEEE VL/HCC 2024. [`arXiv:2404.07387`](https://arxiv.org/abs/2404.07387)
40. Cemri, M., Pan, M. Z., Stoica, I., et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* NeurIPS 2025. [`arXiv:2503.13657`](https://arxiv.org/abs/2503.13657)
41. Zou, H. P., et al. (2025, updated 2026). *LLM-Based Human-Agent Collaboration and Interaction Systems: A Survey*. ACL Findings 2025. [`arXiv:2505.00753`](https://arxiv.org/abs/2505.00753)
42. Litt, G., Horowitz, J., van Hardenberg, P., & Matthews, T. (2025). *Malleable Software: Restoring User Agency in a World of Locked-Down Apps*. Ink & Switch. [URL](https://www.inkandswitch.com/essay/malleable-software/)
43. Min, B., & Xia, H. (2025). *Meridian: A Design Framework for Malleable Overview-Detail Interfaces*. ACM UIST 2025.
44. Zhou, J., Roy, A., Gupta, S., Weitekamp, D., & MacLellan, C. J. (2025/2026). *When Should Users Check? Modeling Confirmation Frequency in Multi-Step Agentic AI Tasks*. ACM CHI / [`arXiv:2510.05307`](https://arxiv.org/abs/2510.05307)
45. Zhou, J. (Oct 2025). *OrchVis: Hierarchical Multi-Agent Orchestration for Human Oversight*. [`arXiv:2510.24937`](https://arxiv.org/abs/2510.24937)
46. Wang, P., Li, Y., & Tian, Y. (May 2026). *Reframing LLM Agent Security as an Agent-Human Interaction Problem*. [`arXiv:2605.24309`](https://arxiv.org/abs/2605.24309)
47. Turan, E. (June 2026). *Oversight Has a Capacity: Calibrating Agent Guards to a Subjective, Fatiguing Human*. [`arXiv:2606.08919`](https://arxiv.org/abs/2606.08919)
48. *CoAgent: Concurrency Control for Multi-Agent Systems* (June 2026). [`arXiv:2606.15376`](https://arxiv.org/abs/2606.15376)
49. Feng, F. L., et al. (Aug 2026). *IntentLint: Supporting Intent Scaffolding and Prompt-time Linting in Human-AI Collaborative Data Analysis*. ACM UIST 2026. [`arXiv:2608.04331`](https://arxiv.org/abs/2608.04331)
50. Mitchell, M., Ghosh, A., & Passi, S. (Aug 2026). *AI Agents Push Humans Out of the Loop*. NeurIPS 2026 Position Paper Track. [`arXiv:2608.23642`](https://arxiv.org/abs/2608.23642)
51. Zhang, X., Rezaeian, A. H., Ballesteros, M., Sun, W., Geyer, W., Chilton, L. B., Yu, Z., Benajiba, Y., & Roth, D. (Oct 2026). *Ask Less, Ask Better: Allocating User Attention in Proactive LLM Agents with Interruption Budgets*. [`arXiv:2610.24411`](https://arxiv.org/abs/2610.24411)
52. Chen, Z., Zhu, D., & Zheng, L. N. (Dec 2026). *Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated*. [`arXiv:2612.36092`](https://arxiv.org/abs/2612.36092)
53. A2UI Open-Source Protocol / Ecosystem. [a2ui.org](https://a2ui.org/)
