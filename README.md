# Scientific Agents 2026 · 科研 Agent 文献索引

面向科研 agent 的精选文献综述，覆盖文献检索、假设生成、实验执行、复现和研究可信度。

**收录 63 篇 · 基础快照 2026-09-17 · 最近定向维护 2027-01-02 · 中文导读**

| 来源 | 条目数 |
|---|---:|
| Nature 主刊 | 6 |
| Nature Computational Science | 2 |
| Nature Biotechnology | 1 |
| npj Complexity（早期接收观点） | 1 |
| Nature Machine Intelligence | 2 |
| npj Computational Materials | 1 |
| Nature Communications | 1 |
| Nature Reviews Methods Primers（Primer） | 1 |
| Science 观点文章 | 1 |
| ICLR 2026 | 8 |
| ICML 2026 | 12 |
| ACL 2026 | 1 |
| IJCAI 2026 | 1 |
| Nature Methods（Ai bytes 导读） | 1 |
| Nature Methods（通信） | 1 |
| NeurIPS 2026 | 1 |
| Nature Medicine | 1 |
| Science 主刊研究 | 1 |
| EMNLP | 6 |
| IJCNLP-AACL | 2 |
| Findings of ACL | 4 |
| Communications AI & Computing | 1 |
| Findings of EMNLP | 4 |
| Scientific Reports | 1 |
| Findings of IJCNLP-AACL | 1 |
| npj Digital Medicine | 1 |
| **合计** | **63** |

- 本页：完整中文综述、论文链接、能力边界与阅读顺序。
- [结构化论文索引](data/papers.json)：63 条论文元数据，支持按 venue、publication_type 和 tags 筛选。
- [维护说明](CONTRIBUTING.md)：收录标准、元数据含义及更新方式。
- [更新记录](CHANGELOG.md)：快照版本与验证范围。

> 本仓库由已有文献综述整理而来。初版沿用原综述的发表信息与论文报告，未重新逐篇联网核验或独立复现实验；它是一份选择性阅读清单，不代表穷尽统计。部分链接指向预印本或作者仓库，其会议归属另见官方目录。

## 范围与总体判断

本综述基于 **截至 2026 年 9 月 17 日的发表／录用信息检索快照**，重点关注能参与“文献检索—提出假设—执行实验—分析结果—写作与验证”的科研 agent。

整体判断是：**2026 年的重点，已经从“能否自动写出论文”，推进到“能否通过真实执行不断改进，并留下可靠、可复现的证据”。**下面是重点清单；属于选择性综述，不是全部论文的穷尽统计。

需要先明确两个范围：

- **Nature 主刊、Nature 子刊和 Science 观点文章分开列。**
- **基础快照未纳入 NeurIPS 2026 投稿；2026-12-16增补已由官方名单确认的主会论文Heuresis。**其他投稿仍须逐篇核对录用与track。

## Nature 主刊

下面五篇覆盖科研流程的不同环节。年份按期刊正式发表计算，其中部分工作此前已有预印本。

| 论文与发表日期 | 做了什么 | 贡献与能力边界 |
|---|---|---|
| **The AI Scientist**：*[Towards end-to-end automation of AI research](https://www.nature.com/articles/s41586-026-10265-5)*，3 月 25 日 | 串联想法生成、编程、实验、作图、论文写作和自动评审；包含模板驱动与无模板的实验搜索。 | 是理解完整科研流水线的基础论文。但生成论文通过的是**录用率约 70% 的 workshop 第一轮评审**，不能解读为达到顶会主会水平。 |
| **Co-Scientist**：*[Accelerating scientific discovery with Co-Scientist](https://www.nature.com/articles/s41586-026-10644-y)*，5 月 19 日 | 多个 agent 分别生成、批评、排序和演化假设，通过锦标赛机制持续改进。 | 核心是**假设搜索与筛选**。在药物再利用、肝纤维化靶点和抗菌药物耐药机制上进行了验证；研究者仍参与目标设定、方向选择及实验验证。 |
| **Robin**：*[A multi-agent system for automating scientific discovery](https://www.nature.com/articles/s41586-026-10652-y)*，5 月 19 日 | 将文献检索、假设生成、实验建议和数据分析连接起来，再根据实验结果提出新假设。 | 在干性年龄相关性黄斑变性研究中提出候选药物并获得体外实验支持。突出的是**实验反馈驱动下一轮发现**；湿实验和详细实验协议仍依赖人类。 |
| **ERA**：*[An AI system to help scientists write expert-level empirical software](https://www.nature.com/articles/s41586-026-10658-6)*，5 月 19 日 | 用 LLM 与树搜索反复生成、运行和改进科研代码，并引入外部文献中的研究思路。 | 在单细胞分析、疾病预测等任务中找到超过比较基线的方法。适用于**有明确可计算评价指标的科研任务**，不能直接外推到所有开放式科学问题。 |
| **Paper2Agent**：*[Reimagining research papers as interactive and reliable AI agents](https://www.nature.com/articles/s41586-026-11044-y)*，9 月 16 日 | 将论文、代码、数据及工作流封装为可调用的 MCP 服务，并自动生成和执行测试。 | 把论文变成可以询问、运行、应用到新数据上的“交互式研究助手”；展示了结果复现及多篇论文 agent 协作分析。重点是**研究成果复用与组合**。 |

这五篇可以对应科研流程中的五个问题：**完整流程怎么组织、假设怎么改进、实验反馈怎么利用、计算方法怎么搜索、已有成果怎么复用。**

### AutoDNA（2026-11-21 定向增补）

[An AI-native experimental laboratory for autonomous biomolecular operations](https://www.nature.com/articles/s41586-026-11228-6)，Nature，2026-11-04。通过模型、实验和仪器的共同设计，把多用户请求、实验调度与核酸操作接成可执行工作流。作者在核酸合成、测序等受测任务中展示跨仪器执行；人员仍负责硬件维护和耗材补给，不能视为任意生物实验的无人自主发现。 本轮仅读摘要及数据/代码声明，[官方声明的代码](https://github.com/IPADS-X/AutoDNA)已确认、未执行；不刷新基础快照或旧条目核验状态。

<a id="science-观点文章"></a>

## Science 主刊

### 观点文章

原检索收录的相关文章是 **James Evans 等人的 [Agentic AI and the next intelligence explosion](https://doi.org/10.1126/science.aeg1895)**，发表于 **3 月 19 日**。它是一篇观点性文章，讨论智能如何从多个 agent 与人类之间的分工、争辩和制度化协作中产生，适合作为科研组织形态的背景阅读。本轮另补入已核实的Science主刊原始研究Biomni，见下。

### Biomni：生物医学任务与实验方案（2026-12-17定向增补）

[Autonomous biomedical research with an artificial intelligence agent](https://www.science.org/doi/10.1126/science.adz4351)，Science，2026-07-09在线、8月20日卷期发表。结合工具检索、规划和代码执行，支持多类生物医学分析及实验方案；人类仍设定目标并执行或监督实验。仅读官方结构化摘要、书目和代码声明，正文需订阅。8月21日更正补回附件蛋白设计Section O，本轮未读补回附件；[代码](https://github.com/snap-stanford/biomni)未运行，未复现。

## Nature 子刊

补充阅读 **[An agentic artificially intelligent X-ray scientist](https://www.nature.com/articles/s42256-026-01261-5)**，发表于 **Nature Machine Intelligence，7 月 1 日**。它让 agent 根据仪器观测规划并调整 X 射线样品对准操作，从模拟环境走到真实同步辐射设施。值得注意的是，真实束线演示中的指令由人类转交执行，以满足设施要求；它证明的是具体实验任务中的自主决策能力。

### 仪器操作与在岗学习（2026-11-15 定向增补）

[Operating advanced scientific instruments with AI agents that learn on the job](https://www.nature.com/articles/s41524-026-02005-0)，npj Computational Materials，2026-03-06，12卷文章160。把LLM agent用于X射线束线与材料设计机器人站，通过人在回路中的输入和迭代学习组织操作流程。适合研究仪器接口、任务适应与人类监督；不是通用无监督自主发现能力的证明。本轮核验官方元数据与摘要，[作者代码分支](https://github.com/AdvancedPhotonSource/CALMS/tree/sdl_agents)仅确认链接、未运行。补接既有缺口，不刷新原20篇状态或基础快照。

### 科研数据准备：AIDE（2026-11-11 定向增补）

[Agentic intelligent data engine for scientific large language models](https://www.nature.com/articles/s41467-026-78887-x)，Nature Communications 17, 12368。首次公开日期2026-11-04，**正式Version of Record于2026-12-11发布**（2026-12-13核验）。多agent把数据收集、筛选和组织串成训练数据准备流程，在生物医学与化学任务中与人工整理数据作比较。它支持科研数据准备，不等于完整自主发现能力；短评仍限于摘要，本轮复核版本与书目，未通读全文或复现实验。

### 方法 Primer（2026-11-10 定向增补）

[Agentic AI systems for scientific discovery](https://www.nature.com/articles/s43586-026-00534-y)，Nature Reviews Methods Primers，2026-10-22。梳理任务拆解、记忆、工具调用和多 agent 协作，连接文献、模拟与自动实验，并讨论可复现报告、幻觉和工具安全。它是**方法综述**，不是新增系统的能力验证；本轮核验官方元数据与摘要，未通读全文或复现实验。原20篇的继承来源与2026-09-17基础快照保持不变，本次并非全量补查9月以来的成果。

### MOFGen（2026-11-21 定向增补）

[System of agentic AI for the discovery of metal–organic frameworks](https://www.nature.com/articles/s43588-026-01058-x)，Nature Computational Science，2026-11-20。连接LLM成分提议、扩散结构生成、量子化学筛选与合成可行性判断，探索可制备的金属有机框架。正式论文报告合成四种候选；实验集中于锌基体系，合成仍依赖人类，不能把计算筛选流水线等同于全自动实验室。 本轮读摘要、Discussion和数据/代码声明；[代码](https://github.com/tjaffrel/mofgen)已确认、未运行。正式版与旧预印本为同一研究，按正式版描述，不混用结果。

### 实验室自主性的设计原则（2026-11-22 定向增补）

[Enabling lab autonomy with reward functions and executable workflows](https://www.nature.com/articles/s42256-026-01339-0)，Nature Machine Intelligence，2026-11-20，**Perspective**。主张从仪器可执行动作、成本与观测约束构建实验室自主性，将假设转为可检验的实验足迹，并把奖励设计与决策相关信息效率作为闭环设计重点。这是设计原则的Perspective，不是新增系统的性能验证或通用自主发现保证。 本轮仅核验官方元数据与摘要，未通读或复现，不把观点文章当作系统研究。

### 复杂系统模拟器与Agent接口（2026-11-30定向增补）

[Computational models of complex systems meet AI agents](https://www.nature.com/articles/s44260-026-00102-1)，npj Complexity，2026-11-04提前公开的同行评审接收稿，**Perspective，非最终VoR**。讨论模拟器如何暴露可操作控制点和可读输出，以支持agent迭代执行科研任务；这是接口设计观点，不是新系统性能验证。仅核验官方元数据、版本声明与摘要，未确认配套代码、未通读或复现；原基础快照不变。

### RhoAgent：功能RNA设计（2026-12-03定向增补）

[Programmable functional RNA design with a virtual scientist](https://www.nature.com/articles/s41587-026-03362-3)，Nature Biotechnology，2026-11-19正式发表。RhoAgent结合RDiff生成工具与实验反馈，迭代设计核酶和适配体候选。证据限于论文所测分子体系，不代表通用自主科学发现或无需人类参与。本轮仅读摘要并核对书目、版本和代码声明；[作者代码](https://github.com/ml4bio/RhoAgent)未运行，未通读或复现实验。

### MutexaGPT：从酶工程直觉到模拟设计（2026-12-04定向增补）

[MutexaGPT: an intuition-to-design translator for physics-based enzyme engineering](https://www.nature.com/articles/s43588-026-01049-y)，Nature Computational Science，2026-09-10，**Resource**。多个LLM agent将人的设计直觉转为物理建模、分子模拟和变体建议，并在两类酶工程任务中展示用途。人类仍提供目标和直觉，不能视为通用无人科研。本轮仅读摘要并核对作者、日期和代码声明；[作者代码](https://github.com/ChemBioHTP/EnzyHTP-GPT/)未执行，未通读方法或复现实验。

### 生物学Agent导读（2026-12-10定向增补）

[AI agents for biology](https://www.nature.com/articles/s41592-026-03418-x)，Nature Methods，2026-12-07最终版，**This Month / Ai bytes栏目导读**。介绍LLM与科研工具如何连接生物学分析、文献阅读和研究探索，以Biomni、CellVoyager说明流程；不是新系统或新增实验验证。本轮仅可读官方导语、图注和书目信息，正文需订阅，未通读或复现。

### OpenScientist：可审计的临床数据研究（2026-12-17定向增补）

[An open agentic AI co-scientist for clinical and biomedical discovery](https://www.nature.com/articles/s41591-026-04808-6)，Nature Medicine，2026-11-16首次公开，12月15日最终版。根据研究者问题组织文献与数据分析，可自托管并检查执行过程。作者同时报告统计、领域解释和溯源问题，仍需专家监督；临床研究案例不等于已证明患者获益。本轮读取摘要、Discussion和数据/代码声明，部分数据需使用协议；[代码](https://github.com/openscientist-io/openscientist)未运行，未复现。

## 计算机会议

重点成果集中在 **ICLR、ICML、NeurIPS，以及 ACL、IJCAI**。下列会议归属依据官方目录或论文元数据核对；部分链接指向作者公开稿或项目仓库。[ICLR 官方目录](https://iclr.cc/virtual/2026/papers.html)、[ICML 官方目录](https://icml.cc/Downloads/2026)、[IJCAI 正式论文集](https://www.ijcai.org/proceedings/2026/)

| 论文 | 会议 | 核心贡献与阅读价值 |
|---|---|---|
| **[DeepScientist: Advancing Frontier-Pushing Scientific Findings Progressively](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4f64494ecc3442f1c9261baa036378bc-Abstract-Conference.html)** | ICLR 2026 主会 | 以人类设定的问题为起点，系统记录累计发现并用贝叶斯优化分配后续实验。作者在三个 AI 任务中报告了超过对照方法的结果，实验投入了大量算力，能否在资源受限时取得相同表现仍待检验。 |
| **[SR-Scientist: Scientific Equation Discovery With Agentic AI](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7a9d48d13056b6b6a7f5bce1c3ba8f2d-Abstract-Conference.html)** | ICLR 2026 主会 | 智能体写代码分析数据，提出方程，再根据工具返回的评价修订方程。作者在多个学科的数据集上报告表现改善，也考察了噪声和分布变化。拟合结果仍需结合领域知识解释。 |
| **[AstaBench: Rigorous Benchmarking of AI Agents with a Scientific Research Suite](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b2ce9568dbb559aefc8c98ca5b5314ce-Abstract-Conference.html)** | ICLR 2026 主会，Oral | AstaBench 提供统一工具和任务接口，让研究者在比较科研智能体时同时考察成本和检索条件。作者发现不同任务的表现差异较大，个别环节的优势难以代表完整科研能力。 |
| **[ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7a9745f251508a053425a256490b0665-Abstract-Conference.html)** | ICLR 2026 主会 | ScienceBoard 让智能体操作专业软件，再由脚本读取虚拟机中的结果，判断任务是否完成。作者发现，部分模型能规划步骤，却难以在界面上执行。分开考察规划与操作有助于定位失败原因，结果仍受软件和任务选择限制。 |
| **[From Reproduction to Replication: Evaluating Research Agents with Progressive Code Masking](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c97be322f9cd2923f8f48620a205f006-Abstract-Conference.html)** | ICLR 2026 主会 | AutoExperiment 逐步隐藏实验代码，让智能体根据论文补写代码并运行。作者报告，缺失部分增加后，复现实验更困难。该设计可区分运行已有代码与独立实现方法的能力。 |
| **[The Ideation-Execution Gap: Execution Outcomes of LLM-Generated versus Human Research Ideas](https://proceedings.iclr.cc/paper_files/paper/2026/hash/78d84ad7c99601a422301e4bdc4274ce-Abstract-Conference.html)** | ICLR 2026 主会 | 专家随机获派人类或语言模型提出的研究想法，完成实验后再由同行盲评。作者发现，部分指标上的想法排名在实际执行后发生逆转。结论限于所选自然语言处理任务和评审条件。 |
| **[Towards Execution-Grounded Automated AI Research](https://proceedings.mlr.press/v306/si26b.html)** | ICML 2026 | 作者让智能体实现研究想法并运行训练实验，用实测结果筛选下一轮方案。在所测试的语言模型训练任务中，演化搜索找到可改进基线的方法。结果依赖可运行的实验环境和计算预算。 |
| **[MARS: Modular Agent with Reflective Search for Automated AI Research](https://proceedings.mlr.press/v306/chen26r.html)** | ICML 2026 | MARS 把机器学习实验拆成模块，结合预算约束下的树搜索和执行后的反思安排试验。作者在 MLE-Bench 上报告了有竞争力的结果，比较时需要对齐执行成本和尝试次数。 |
| **[SciNet: Evaluating AI Agents in Relation-Aware Scientific Literature Retrieval](https://proceedings.mlr.press/v306/shao26h.html)** | ICML 2026 | SciNet 评估检索智能体能否找到相互印证或冲突的论文，并追踪研究方法的来龙去脉。它把文献关系纳入评价，能否正确判断原始证据仍需另查。 |
| **[SciAgentGym: Benchmarking Multi-Step Scientific Tool-Use in LLM Agents](https://proceedings.mlr.press/v306/shen26aa.html)** | ICML 2026 | SciAgentGym 用分层任务检验科研智能体能否连续调用多种工具。作者依据工具之间的依赖关系合成训练轨迹。完成设定任务只能说明特定环境中的工具使用能力。 |
| **[CauSciBench: Can LLMs Automate Causal Inference in Real-World Scientific Research?](https://proceedings.mlr.press/v306/acharya26a.html)** | ICML 2026 | CauSciBench 检验从选择变量和因果方法，到估计效应与解释结果的完整流程。作者发现，真实数据上的表现较弱，选择合适的因果方法尤其困难。代码能运行仍需配合研究设计审查。 |
| **[BadScientist: Can a Research Agent Write Convincing but Unsound Papers that Fool LLM Reviewers?](https://aclanthology.org/2026.acl-long.1134/)** | ACL 2026 主会 | 在受测自动评审设置中，虚构论文可获得很高的接受评分。揭示**自动评审分数不能代替实验真实性和证据核查**；这里的“接受”不是真实会议录用。 |
| **[ResearchEnvBench](https://arxiv.org/abs/2603.06739)** | IJCAI 2026 | 专门测试 agent 能否为研究代码搭建可运行环境，暴露依赖解析和版本耦合问题。补上科研复现中常被忽略的**环境准备能力**。 |

### Heuresis：科研搜索的质量与新颖性（2026-12-16定向增补）

[Heuresis: Search Strategies for Autonomous AI Research Agents Across Quality, Diversity and Novelty](https://openreview.net/forum?id=8JKGunjhLy)，[NeurIPS 2026主会Poster](https://neurips.cc/virtual/2026/poster/155111)。比较六种搜索策略在三类机器学习研究任务中的质量、多样性与新颖性；作者报告各策略优势随任务变化，多样想法不保证同时新颖且高质量。新颖性依赖自动检索评价，算力预算与未调优配置限制结论范围。本轮读取[作者公开稿](https://arxiv.org/html/2606.25198)的评价、分析及限制选段；最终proceedings未核验，正式发表日留空，[作者代码](https://github.com/a-antoniades/Heuresis)未运行，未复现。

### DeployBench 与科研代码部署（2026-12-18 定向增补）

[DeployBench: Benchmarking LLM Agents for Research Artifact Deployment](https://aclanthology.org/2026.findings-emnlp.707/) 收录于 EMNLP 2026 Findings。测试科研 Agent 能否从空白机器开始配置论文代码的依赖，并让指定实验跑出可检查的输出。作者发现，一类常见失败是 Agent 自行宣告完成，实际环境却未通过隐藏测试。通过部署测试也只代表指定实验能运行。本轮核读[论文](https://aclanthology.org/2026.findings-emnlp.707.pdf)摘要、结论和限制。基准仅覆盖材料公开且能设置验收目标的任务，未执行[作者代码](https://github.com/pentium3/DeployBench)或复现实验。

### ReIG 如何筛选值得追踪的异常（2026-12-20 定向增补）

[When Surprise Is Not Enough: Validation-Aware Rewards for LLM-Guided Scientific Discovery](https://aclanthology.org/2026.emnlp-main.245/) 收录于 EMNLP 2026 主会。让科研 Agent 根据重抽样和零假设校准后仍然稳定的证据选择下一步探索方向。作者报告，在相同搜索策略下，这种反馈减少了把偶然现象当作发现的情况。反馈指标仍需更多任务检验。本次核读摘要与[论文限制选段](https://aclanthology.org/2026.emnlp-main.245.pdf#page=9)，未复现。

### StatefulDiscovery 如何管理证据与主张（2026-12-20 定向增补）

[StatefulDiscovery: Evidence-Calibrated Claim Formation in Open-Ended Scientific Discovery](https://aclanthology.org/2026.findings-emnlp.665/) 收录于 Findings of EMNLP 2026。把待查假设、已有证据和当前能支持的结论显式记下来，供 Agent 决定接下来查什么、哪些说法应暂缓。作者报告，在所测数据分析任务中，评估者认可的有价值且有证据支持的结论增多。评估使用已有数据，未覆盖新观测的设计和采集。本次核读摘要与[论文限制选段](https://aclanthology.org/2026.findings-emnlp.665.pdf#page=9)，未复现。

### SciLENS 怎样沿引文网络综合证据（2026-12-21 定向增补）

[SciLENS: RL-Driven Autonomous Agents for Scientific Localized Evidence Navigation and Synthesis](https://aclanthology.org/2026.emnlp-main.589/) 收录于 EMNLP 2026 主会。SciLENS 在本地文献库里沿引文网络查找证据，用结构图组织跨论文线索，并通过强化学习训练检索规划。作者报告其在所测综合任务上的事实准确性优于开源基线。离线索引的覆盖和更新会影响能找到的证据，测试结果不能证明综述查全。本次核读出版摘要，未复现。

### 弱引力透镜推断中，人类指导改变了什么（2026-12-21 定向增补）

[Agent-driven discovery of a competitive weak lensing inference pipeline](https://www.nature.com/articles/s44488-026-00040-w) 收录于 Communications AI & Computing 第 1 卷第 31 号文章。多智能体在限时弱引力透镜挑战中提出方案、编写并运行代码，再根据评估结果修改宇宙学参数推断流程。作者报告，全自动探索未达到专家水平，加入人类指导后才在其中一项榜单领先。评估限于这项挑战，无法据此推断独立科研能力。本次核读出版摘要，未复现。

### YouRA 如何追溯实验依据（2026-12-23 定向增补）

[YouRA: A Persistent-State Architecture for Evidence-Traceable Autonomous Research Agents](https://aclanthology.org/2026.aacl-long.286/) 收录于 IJCNLP-AACL 2026 主会长文。YouRA 持续保存假设、实验记录和失败原因，用独立控制器决定何时修复或重做实验。作者报告，在 MLR-Bench 指定的端到端任务子集上，这一设计提高了综合评分。自动诊断可以帮助追溯证据，仍需人工核对科研主张。本次核读出版摘要，未复现。

### ResearchBench 如何评估假设生成（2026-12-23 定向增补）

[ResearchBench: Benchmarking LLMs in Scientific Discovery via Inspiration-Based Task Decomposition](https://aclanthology.org/2026.findings-acl.644/) 收录于 Findings of ACL 2026。ResearchBench 将提出假设拆成检索启发材料、组合假设和排序三项任务。作者用已有论文构建样本，报告模型较擅长找出相关启发。学科选择受数据可得性影响，找回已发表线索也无法证明智能体能独立验证新假设。本次核读摘要与论文局限选段，未复现。

### HiRAS 怎样组织从论文到代码的复现（2026-12-24 定向增补）

[HiRAS: A Hierarchical Multi-Agent Framework for Paper-to-Code Generation and Execution](https://aclanthology.org/2026.findings-acl.377/) 收录于 Findings of ACL 2026。HiRAS 让管理智能体协调论文理解、代码生成和执行，并借助原始代码仓库的信息改进复现评分。作者报告新流程在所测基准上有改善。层级协调可能增加推理开销，基准得分仍需与实际实验结果核对。本次核读摘要与[局限选段](https://aclanthology.org/2026.findings-acl.377.pdf#page=9)，未复现。

### Ideation Arena 怎样比较研究构思（2026-12-24 定向增补）

[Ideation Arena: Evaluating LLM-driven Research Ideation with Battle-style Human Expert Annotation](https://aclanthology.org/2026.emnlp-main.688/) 收录于 EMNLP 2026 主会。作者给模型与智能体提供相同文献背景，让研究者盲评成对的研究构思。有些智能体能提高基础模型的排名，另一些则没有改善。排名对应当时的模型版本和评审偏好，想法能否经受实验检验仍是另一个问题。本次核读摘要与[局限选段](https://aclanthology.org/2026.emnlp-main.688.pdf#page=9)，未复现。

### 怎样审查科研智能体的执行证据（2026-12-24 定向增补）

[How Far Are AI Scientists from Changing the World? A Survey of Autonomous Scientific Discovery](https://aclanthology.org/2026.emnlp-main.1285/) 收录于 EMNLP 2026 主会。这篇综述沿知识获取、假设生成、实验验证和系统改进四个环节整理科研智能体。作者建议比较系统时检查执行记录、证据来源和人工控制点。部分系统的材料仍是预印本或开源项目，综述中的评价只反映当时的证据。本次核读摘要与[局限选段](https://aclanthology.org/2026.emnlp-main.1285.pdf#page=9)，未复现。

### 科研复现的两种检验（2026-12-25 定向增补）

[Read the Paper, Write the Code: Agentic Reproduction of Social-Science Results](https://aclanthology.org/2026.emnlp-main.433/) 收录于 EMNLP 2026 主会。作者先从论文抽取方法说明，只让执行智能体接触说明和原始数据，再逐格核对重建的表格。作者报告，在人工已验证可复现的社科论文中，结果随模型和执行框架而变。差异既可能来自程序错误，也可能来自原文遗漏的操作细节。样本经过预筛，无法据此估计一般论文的复现率。本次核读摘要与[差异归因选段](https://aclanthology.org/2026.emnlp-main.433.pdf#page=8)，未复现。

[ReproRepo: Scaling Reproducibility Audits with GitHub Repository Issues](https://aclanthology.org/2026.emnlp-main.2423/) 收录于 EMNLP 2026 主会。ReproRepo 把研究者在 GitHub 提出的问题用作参照，检查智能体能否从论文与代码中找出复现障碍。作者报告，智能体常能指出相关环节，但精确定位错误仍有困难。未报告的问题可能遗漏，静态检查命中也无法证明实验能跑通。本次仅核读出版摘要，未复现。

### 从找证据到设计对照实验（2026-12-26 定向增补）

[SciExplore: Evaluating Autonomous Agents from Scientific Navigation to Information Integration](https://aclanthology.org/2026.findings-acl.1117/) 收录于 Findings of ACL 2026。SciExplore 让智能体在科研数据库里找实体，辨认线索含糊的文献，补全引文，再把多个来源整理成结构化证据。作者报告，任务转向跨来源综合时表现明显下降。专家选定的题目只覆盖部分检索流程，单条文献找得准也不能保证综合结论可靠。 参见[跨来源综合](https://aclanthology.org/2026.findings-acl.1117.pdf#page=6)。

[AblationBench: Evaluating Automated Planning of Ablations in Empirical AI Research](https://aclanthology.org/2026.findings-emnlp.1436/) 收录于 Findings of EMNLP 2026。AblationBench 分别让模型根据方法段设计消融实验，以及从完整论文中找出缺少的对照。作者报告，两个任务的表现排序不同，所测智能体方案也未超过逐步推理提示。自动评分和人工判断只部分一致，论文里已有的实验也未必穷尽合理设计。 参见[自动评分的局限](https://aclanthology.org/2026.findings-emnlp.1436.pdf#page=9)。

[AI Agents for the Science of Science: A Survey of Tasks, Architectures, Evaluations, and Challenges](https://aclanthology.org/2026.findings-acl.1804/) 收录于 Findings of ACL 2026。这篇综述把科研智能体的用途分成两类。一类模拟研究者如何引用、合作和形成社群，另一类调用工具协助处理科研数据。作者梳理了各类系统的评价方法和数据偏差。选择系统时，模拟行为应对照实际记录，工具输出则要能回查数据和操作步骤。综述本身不提供统一的性能对照。 参见[综述范围](https://aclanthology.org/2026.findings-acl.1804.pdf#page=9)。

本次核读摘要与所列正文选段，未独立复现。三篇均属于 Findings 分卷。

### 怎样核查自动化科研工作流（2026-12-27 定向增补）

[Agentic AI framework for hypothesis-to-report clinical research via indirect and secure data access](https://www.nature.com/articles/s41598-026-84877-2) 发表于 Scientific Reports（2026-12-21）。CARIS 让研究者用自然语言反复修订研究计划，借助专用工具完成文献检索、数据分析、伦理审查材料和报告草拟。作者在若干临床预测任务上报告，重复运行时模型选择和预测表现较稳定，人工和模型也按清单核对了报告。清单覆盖度无法证明研究设计正确，草稿仍需人工核查，伦理材料也需正式审批。

[How Is Automated Research Evaluated? A Survey of Benchmarks and Evaluation Practices](https://aclanthology.org/2026.findings-aacl.148/) 收录于 Findings of IJCNLP-AACL 2026。这篇综述按文献综合、构思、可执行流程、学术写作、同行评审和端到端研究梳理评价方法。作者指出，成品评分、过程核查和人工研究回答不同问题。比较系统时要同时看资源预算、尝试次数和结果挑选规则。综述侧重能核查评价证据的 AI 与机器学习工作流，其他学科的覆盖有限。

本次核读 CARIS 期刊索引的摘要与评价选段，以及综述摘要和[范围说明](https://aclanthology.org/2026.findings-aacl.148.pdf#page=9)。未独立复现。

### 谁提出假设，谁判断证据（2026-12-28 定向增补）

[HARPA: A Testability-Driven, Literature-Grounded Framework for Research Ideation](https://aclanthology.org/2026.aacl-long.215/)（IJCNLP-AACL 2026 主会长文）。HARPA 从文献中的空白提出可检验的假设，并把已有实验反馈用于提案排序。作者报告，与对照系统相比，专家对文献依据的评价更好，交给指定执行系统后也有更多方案跑通。执行成功只能说明方案在该环境里可实施，假设是否成立仍待检验。

[Puzzles to Paradigms: A Survey of Human–Agent Collaboration in Scientific Innovation](https://aclanthology.org/2026.findings-emnlp.1645/)（Findings of EMNLP 2026）。这篇综述按科学任务的性质梳理人与智能体的分工。在已有共识的任务中，可以检查流程能否重复。在解释尚有争议的任务中，还要追踪证据，记录谁决定放弃哪个解释。作者提出的分类可用于设计检查项，各类失误的发生率仍需独立测量。

[Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing](https://www.nature.com/articles/s41746-026-03749-1)（npj Digital Medicine 同行评审后提前公开的接收稿）。RepurAgent 研究科研人员如何监督药物再利用项目中的假设生成与研究辅助。研究者参与修订并批准计划。作者通过专家判断和回顾性案例评价候选建议，证据限于所测研究任务，不能据此推断临床疗效或无人监督的可靠性。

两篇会议论文核读了正式摘要和正文开篇。RepurAgent 于 2026 年 12 月 23 日提前公开，核读期刊索引中的版本声明、摘要与图注，最终排印版待核。未独立复现。

### 如何在多个机制模型中选择（2026-12-29 定向增补）

[A Probabilistic Framework for LLM-Based Model Discovery](https://proceedings.mlr.press/v306/wahl26a.html)（ICML 2026 主会）。ModelSMC 让语言模型提出和修改多个候选机制模型，再根据它们解释观测数据的能力调整权重。作者报告，在所测科学系统中，候选模型的预测与观测更吻合。不同机制也可能产生相似的观测，仍需独立验证。

本轮按 PMLR 第 306 卷核对全部六条 ICML 书目，核读摘要与论文首页，未独立复现。

### 如何搜索假设和检验发现（2026-12-30 定向增补）

| 论文 | 来源 | 任务与限制 |
| --- | --- | --- |
| **[Principle-Evolvable Scientific Discovery via Uncertainty Minimization](https://proceedings.mlr.press/v306/pu26a.html)** | ICML 2026 主会 | PiEvo 让智能体在已有原理下选择值得验证的假设。遇到现有原理难以解释的观测时，它还会扩充原理集合。作者在基准任务中报告找到了质量更高的解，搜索效率也有所改善，新加入的原理仍需独立检验。 |
| **[FIRE-Bench: Evaluating AI Agents on the Rediscovery of Scientific Insights](https://proceedings.mlr.press/v306/wang26d.html)** | ICML 2026 主会 | FIRE-Bench 只给出已有机器学习研究的问题，让智能体设计并执行实验，再将结论与原研究的发现对照。作者观察到同一任务多次运行的结果差异较大。找回已有发现的能力与提出新发现的能力仍需分别评估。 |
| **[Towards Diverse Scientific Hypothesis Search with Large Language Models](https://proceedings.mlr.press/v306/wang26gx.html)** | ICML 2026 主会 | EvoDiverse 在不同搜索强度下并行生成候选假设，并允许搜索过程交换候选。作者在分子、方程和算法发现任务中报告，同样的验证预算下，候选质量和多样性都有提高。多样性取决于评价方式，候选仍须逐一验证。 |
| **[DecAEvolve: Decompose, Adapt, and Evolve for Effective LLM-based Scientific Equation Discovery](https://proceedings.mlr.press/v306/behzadifar26a.html)** | ICML 2026 主会 | DecAEvolve 把候选方程拆成符号项，让模型根据各项反馈调整下一轮方程生成。作者报告在所测科学基准上，搜索效率和方程拟合精度有所改善。观测范围以外的预测和机制解释仍需检验。 |
| **[ToolUniverse: an open platform for democratizing AI scientists](https://www.nature.com/articles/s41592-026-03412-3)** | Nature Methods 通信 | 这篇通信介绍了一个供科研智能体查找和调用工具的平台。作者用统一的描述记录工具用途、输入和输出，便于比较不同模型在相同工具条件下的表现。工具条目数按目录名称统计，多个条目可能依赖同一服务。文中报告的任务表现还取决于所用模型和工具可用性。 |

ICML 论文按 PMLR 第 306 卷核对书目、摘要和首页。ToolUniverse 按期刊通信归类，核读正文选段与图注。未独立复现实验。

### 如何判断智能体能否设计实验和综合文献（2026-12-31 定向增补）

| 论文 | 来源 | 任务与限制 |
| --- | --- | --- |
| **[CausalGame: Benchmarking Causal Thinking of LLM Agents in Games](https://proceedings.mlr.press/v306/chen26l.html)** | ICML 2026 主会 | 智能体需要自行决定做什么实验，观察结果后再解释原因。作者在带有隐藏混杂、选择偏差和噪声的互动游戏中发现，模型常难以识别真实机制。游戏中允许的操作和反馈范围限制了结论的外推。 |
| **[LitReview Arena: Evaluating Literature Review Agents with Battle-style Peer Review Platform](https://proceedings.mlr.press/v306/zhao26e.html)** | ICML 2026 主会 | 研究者将人工和智能体撰写的综述匿名配对，请领域专家分项比较。作者发现，受测系统在综合多篇论文并提出研究方向时仍有困难，模型评委和专家的判断也有分歧。结果取决于所选领域和评价标准。 |

按 PMLR 第 306 卷核对书目、摘要和首页。两项评测分别考察主动获取证据和综合已有证据的能力，未独立复现实验。

### 科研智能体能否对齐数据、用引文支持论断（2027-01-02 定向增补）

| 论文 | 来源 | 任务与限制 |
| --- | --- | --- |
| **[Towards Multimodal Data-Driven Scientific Discovery Powered by LLM Agents](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c5bf5ddafabe070d214d3f9a6c7e2067-Abstract-Conference.html)** | ICLR 2026 主会 | 作者把已发表研究改成跨模态假设检验任务，让智能体整合数据、建模和作答。错误分析显示，把不同来源的数据对应起来是常见难点。流程提示在所测任务上有帮助，结果取决于数据组合和所用工具。 |
| **[DeepTRACE: Auditing Deep Research AI Systems for Tracking Reliability Across Citations and Evidence](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ad08767706825033b99122332293033d-Abstract-Conference.html)** | ICLR 2026 主会 | 作者逐条对照回答、引文和来源，发现即使检索智能体列出较多引文，部分论断仍缺少所列来源的支持。该审计适合检查文献综合的证据链。样本以网络检索任务为主，外推到学术综述需另行验证。 |

按 ICLR 主会论文集与海报核对书目，核读两篇论文的摘要、评测设计与部分结果。未独立复现实验。

## 研究趋势与阅读顺序

基于这组论文，可以归纳出三个值得关注的变化：

- **评价重心转向执行结果。** Ideation-Execution Gap 与 Execution-Grounded Research 可以连着读：前者说明只评想法的局限，后者尝试把实验反馈纳入改进过程。
- **长期研究需要管理状态和成本。** DeepScientist、MARS、ERA 分别从研究记忆、预算和搜索策略切入，说明“把流程串起来”之后，还要解决如何有效持续探索。
- **可信度正在成为独立研究问题。** AstaBench、AutoExperiment、ResearchEnvBench 和 BadScientist 分别检查系统表现、实验实现、运行环境与评审可靠性。

**面向科研 agent 系统设计，建议优先读：Paper2Agent → AstaBench → Execution-Grounded Research → SciNet → CauSciBench。**它们分别对应成果复用、系统评价、实验反馈、文献证据关系和实证分析；再用 AutoExperiment 与 BadScientist 检查复现和审查设计。这个阅读顺序是编辑建议，以上性能结果均来自论文报告，本轮未独立复现实验。
