# 相关研究与路线图：谁在做类似的事情

## 本文件的一页结论

| 路线 | 已有强项 | 本项目关注的未闭环部分 |
|---|---|---|
| 认知科学与认知启发 AI | 机制假设、行为实验、可解释模型 | 如何转译为可组合、可审计的工程状态 |
| 大模型、推理与 Agent | 通用接口、工具使用、快速迭代 | 长期校准、目标稳定、权限与现实反馈 |
| 世界模型与具身智能 | 预测、控制、环境交互 | 跨环境迁移、社会后果与持续记忆 |
| 能力评测 | 可比较任务和失败暴露 | 从单次分数走向过程、长程和恢复测试 |
| 对齐、安全与治理 | 约束、监督、制度工具 | 把授权、事实、规范和关系分开表示 |

本项目最有辨识度的位置不是发明第七条孤立路线，而是建立一条可检验的翻译链：**人类认知问题 → 隐式计算操作 → AI 代理实现 → 失效边界 → 工程选择 → 验证任务。**

### 证据边界与更新规则

这是一张带日期的研究地图，不是完整名录或机构排名。纳入一条路线至少要有可访问的一手论文、系统报告、代码或评测；“已展示”“已复现”“已规模化部署”和“解决了问题”必须分级记录。技术状态变化时更新证据和判断，不用新发布覆盖旧失败记录。

## 本文件的目的

本项目不应该把自己描述成“没有任何人讨论过人类智能与 AI 的关系”。认知科学、具身智能、世界模型、AI Agent、AGI 评测、AI 安全和人本 AI 领域已经有大量重要工作。

我们需要做的是把这些工作放进一张清楚的地图中：

1. 谁在研究人类智能的哪些方面；
2. 谁在用什么技术路径实现 AI；
3. 谁在检测 AI 的能力边界；
4. 这些路线之间缺少什么连接；
5. 我们的项目可以在哪些位置形成自己的贡献。

本文是第一版路线图，不追求一次列完所有团队，而是优先收录与本课程五条主线最相关、且有公开资料可追踪的研究方向。后续应持续更新，并记录日期、原始论文、项目页面和我们的判断。

初版整理日期：2026-07-22。

## 一、目前主要有六条相关路线

```mermaid
flowchart LR
    A[人类认知科学] --> B[认知启发式 AI]
    C[大模型与推理] --> D[Agent 与工具使用]
    E[世界模型与具身智能] --> D
    F[AGI 能力评测] --> G[能力边界]
    H[对齐、安全与治理] --> G
    B --> I[下一代 AI]
    D --> I
    G --> I
```

### 路线一：直接研究人类智能的结构

关注感知、学习、记忆、因果、社会智能、发展和行为实验，试图建立可解释的计算模型，再把这些模型用于 AI。代表性工作通常不追求立即做出一个“全能 Agent”，而是先问：人类到底如何形成概念、进行反事实模拟、学习新任务、理解他人并维持目标。

### 路线二：认知科学启发的 AI

把心理学、发展认知科学、概率模型、程序归纳、符号结构和神经网络结合起来，目标是提高少样本学习、组合泛化、因果理解和可解释性。它与本项目最接近的地方，是把“智能是什么”当作模型设计问题，而不是只看规模和榜单。

### 路线三：大模型、推理与 Agent

通过预训练、后训练、推理时计算、搜索、浏览、代码执行、记忆和工具调用，让模型从回答文本发展到完成多步骤任务。这条路线目前工程进展最快，但也最容易把工作流能力误认为完整认知能力。

### 路线四：世界模型与具身智能

让 AI 从视频、传感器和行动轨迹中学习环境状态、时间变化、物体运动和行动后果，再用于预测、规划和机器人控制。它对应本项目中的感知、表征、扩展、具身认知和控制。

### 路线五：AGI 能力与边界评测

通过抽象推理、陌生任务、交互环境、长程任务和学习效率来检测 AI 是否真正获得了可迁移的智能，而不是只在训练分布和固定题型上取得高分。

### 路线六：安全、对齐与人本 AI

研究如何让 AI 遵守规则、理解人类意图、处理价值冲突、降低误用风险、接受监督并服务于人类目标。这条路线与本项目的评价、控制、社会智能、主体性和责任问题相连。

## 二、代表性机构和项目

### 1. OpenAI：从模型能力走向研究 Agent

OpenAI 当前较典型的路线是“基础模型 + 推理时计算 + 工具 + Agent 工作流”。Deep Research 把浏览、资料筛选、代码执行和多步综合结合起来；ChatGPT Agent 进一步把网页操作、研究和任务执行放到统一系统中。OpenAI 还发布了 BrowseComp，用来检测 Agent 是否能找到难检索、多跳、需要长期搜索的信息，而不是只回答孤立事实。

这条路线对应本项目的：

- 扩展：生成搜索路径和候选假设；
- 变换：把问题转成检索、代码和分析任务；
- 控制：决定搜索、工具和步骤；
- 评价：根据证据和任务目标筛选结果。

它与本项目的差别在于：重点是把模型变成有效的研究和行动工具，而本项目还要追问这些工具背后是否形成了人的概念、主动感知、价值形成和主体性。

相关资料：[Deep research](https://openai.com/index/introducing-deep-research/)、[Deep research System Card](https://openai.com/index/deep-research-system-card/)、[ChatGPT agent](https://openai.com/index/introducing-chatgpt-agent/)、[BrowseComp](https://openai.com/index/browsecomp/)。

### 2. Google DeepMind：通用 Agent、主动提问和世界交互

Google DeepMind 的相关工作分布在几条线上。SIMA/SIMA 2 研究在多个虚拟环境中遵循语言指令、行动和学习；QuestBench 研究模型是否能够主动提出获取信息所需要的正确问题；这些工作直接触及本项目的控制、扩展、主动感知和信息价值判断。

DeepMind 还长期推进世界模型、机器人和多模态 Agent。它们关注 AI 能否在环境中感知、预测、规划和行动，而不是只在静态文本中回答问题。

相关资料：[SIMA 2](https://deepmind.google/blog/sima-2-an-agent-that-plays-reasons-and-learns-with-you-in-virtual-3d-worlds/)、[QuestBench](https://deepmind.google/research/publications/questbench-can-llms-ask-the-right-question-to-acquire-information-in-reasoning-tasks/)。

### 3. Meta AI 与 JEPA/V-JEPA：世界模型和物理预测

Meta 的 JEPA 路线试图在表示空间中预测世界状态，而不是逐像素生成所有细节。V-JEPA 2 主要从视频中学习运动、状态和行动相关结构，并进一步探索机器人规划。它对应本项目的感知扩展、表征压缩、具身认知和行动控制。

这条路线对我们的启发是：人的感知并不是被动识别，而是在内部形成可预测、可行动的世界模型。不过，物理世界模型仍然不自动等于人的社会世界模型、价值模型或自我模型。

相关资料：[V-JEPA 2 论文与项目](https://ai.meta.com/research/publications/v-jepa-2-self-supervised-video-models-enable-understanding-prediction-and-planning/)、[V-JEPA 2 世界模型介绍](https://ai.meta.com/blog/v-jepa-2-world-model-benchmarks/)。

### 4. Anthropic：价值约束、宪法式 AI 与安全控制

Anthropic 的 Constitutional AI 通过原则、模型自我批评、修订和 AI 反馈来训练行为约束；Constitutional Classifiers 则关注如何降低越狱和危险输出风险。这条路线主要不回答“人的智能如何产生”，而回答“强大的模型如何受到价值和安全约束”。

它与本项目的评价、伦理和控制高度相关。我们可以进一步追问：原则是如何进入注意、记忆、搜索、行动和长期目标的？规则约束与人类价值形成、社会协商和责任承担之间有什么差别？

相关资料：[Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback)、[Constitutional Classifiers](https://www.anthropic.com/news/constitutional-classifiers)。

### 5. ARC Prize 与 François Chollet：抽象、泛化和学习效率

ARC Prize 的核心贡献不是再做一个知识考试，而是把少样本抽象、规则发现、陌生任务泛化和学习效率放到中心位置。ARC-AGI 系列试图减少记忆和题型匹配带来的优势，观察系统是否能从少量示例中发现任务规则；更新后的交互式方向还进一步关注 Agent 在陌生环境中通过行动学习。

这与本项目的表征、概念、学习、变换和控制直接相连。我们的补充是：抽象推理不仅是解谜能力，还要和感知增广、身体行动、情感评价、社会关系和长期记忆联系起来。

相关资料：[ARC Prize 2025](https://arcprize.org/competitions/2025)、[ARC-AGI-3 文档](https://docs.arcprize.org/)、[ARC-AGI-3 技术报告](https://arcprize.org/media/ARC_AGI_3_Technical_Report.pdf)。

### 6. Stanford HAI、MIT CBMM 与认知科学—AI 交叉研究

Stanford HAI 明确提出以人类智能为启发，研究机器对语言、情绪、意图、行为和互动的理解；其 Science of Intelligence 和 Human-Centered AI 方向强调把心理学、认知科学、计算机科学和工程结合起来。Stanford 的 Causality in Cognition Lab 则以因果心理模型、反事实模拟和责任判断为核心，研究人如何理解世界和他人，并用行为实验检验计算模型。

MIT CBMM 以“智能的科学与工程”为目标，研究发展中的智能、视觉与语言、社会智能、理论框架和执行功能等问题。它们与本项目最接近的地方，是不把智能只理解为单一任务准确率，而是试图寻找认知能力背后的结构。

相关资料：[Stanford HAI](https://hai.stanford.edu/about)、[Stanford Causality in Cognition Lab](https://cicl.stanford.edu/)、[MIT CBMM](https://cbmm.mit.edu/research)。

### 7. 北京智源、上海人工智能实验室与中国的具身智能路线

国内相关工作目前大量集中在多模态模型、空间智能、世界模型、VLA、机器人控制和具身基础设施。北京智源的公开项目涉及具身多模态模型和机器人脑；上海人工智能实验室的 Intern Robotics 路线把仿真、数据工厂、通用模型、训练评测和硬件接口组织成“感知—想象—执行”的闭环，并推进 4D 世界模型、导航和人形运动智能。

这条路线与本项目中的感知、表征、扩展、具身认知和控制直接对应。需要进一步补足的是：具身系统如何形成概念、记忆、价值、社会智能和主体性，而不只是完成动作。

相关资料：[北京智源 BAAI](https://www.baai.ac.cn/en/about-us)、[Intern Robotics](https://internrobotics.shlab.org.cn/)、[空间智能与世界模型研讨会](https://internrobotics.shlab.org.cn/activity_detail1.html)。

### 8. Qwen 等多模态与开源 Agent 路线

Qwen2.5-Omni 等工作探索统一处理文字、图像、音频和视频，并通过 Thinker—Talker 等架构实现实时多模态交互；Qwen-Agent 则提供多模态消息、函数调用和推理链等 Agent 基础设施。这条路线扩大了 AI 的感知和工具使用范围，也为公开复现实验提供了更好的条件。

它对应本项目的多模态变换、感知扩展和控制委托，但仍需要用案例测试：系统是否真正把不同模态合成为可行动的对象和事件模型，而不是只把它们放进同一个生成流程。

相关资料：[Qwen2.5-Omni](https://qwenlm.github.io/blog/qwen2.5-omni/)、[Qwen-Agent 文档](https://qwenlm.github.io/Qwen-Agent/en/guide/core_moduls/schema/)。

## 三、这些工作与我们项目的关系

| 研究路线 | 已经做得很强的部分 | 与本项目的重合 | 我们仍可补上的部分 |
|---|---|---|---|
| 大模型与 Agent | 语言、工具、搜索、短程任务执行 | 扩展、变换、控制 | 从人的认知操作解释何时搜索、为何停止、如何形成主体边界 |
| 世界模型与具身智能 | 感知、预测、规划、机器人动作 | 感知、表征、具身认知 | 把物理模型与概念、情感、社会智能、价值和自我模型连接起来 |
| AGI 评测 | 抽象推理、陌生任务、学习效率 | 表征、学习、变换、控制 | 设计覆盖五种隐式操作的连续案例和长期闭环测试 |
| 安全与对齐 | 规则、偏好、拒答、越狱防御 | 评价、伦理、控制 | 研究价值如何进入记忆、注意、探索、行动和责任，而不只是输出过滤 |
| 认知科学与智能科学 | 人类行为、因果、发展、社会智能模型 | 第一部分全部内容 | 把认知科学发现整理成面向 AI 的统一机制矩阵和工程问题 |
| 人本 AI | 人机协作、影响、组织、责任 | 社会智能、主体性 | 从“如何使用 AI”进一步推进到“AI 应该具备哪些认知结构” |

## 四、我们不应宣称什么

为了保持项目可信度，应该明确：

- 我们不是第一个讨论人类智能与 AI 关系的人；
- 我们不是要取代认知科学、心理学、机器人学或机器学习研究；
- 我们不能仅凭概念矩阵声称已经提出了新的 AI 架构；
- 我们的原创性应体现在问题组织、机制连接、案例化表达和可检测性上；
- 任何“人脑远优于现有 AI”的判断，都需要限定任务、环境、时间尺度和评价指标。

## 五、我们可以做的方向

### 方向一：建立“人类认知能力—隐式操作—AI 功能—检测任务”四层映射

目前很多工作只讨论能力或模型架构。我们可以把每个认知能力都写成四层结构：

```text
人的能力：例如感知、概念、推理、社会智能
        ↓
隐式操作：扩展、压缩、变换、评价、控制
        ↓
AI 功能：世界模型、检索、搜索、价值模型、元控制
        ↓
检测任务：反事实、迁移、恢复、长期反馈、现实行动
```

这会使课程不止是综述，而成为一套持续可执行的研究框架。

### 方向二：把“隐式操作”变成可复现实验

围绕每个操作建立成对任务：

- 扩展：给出部分输入，要求补全、反事实、主动提问和主动观察；
- 压缩：要求摘要、分层表示、异常恢复和选择性遗忘；
- 变换：要求换视角、跨域类比、问题重构和跨模态保持结构；
- 评价：设置效率、安全、公平、隐私和长期后果冲突；
- 控制：测试推理深度、工具选择、停止、求助和恢复分支。

重点不是给模型增加一道题，而是观察它在输入变化和反馈循环中的策略变化。

### 方向三：建立“能力边界档案”而不是单一榜单

每个 AI 系统都记录：

- 任务版本和输入条件；
- 是否允许搜索、代码、视觉、记忆和外部工具；
- 成功率、信心、错误类型和恢复能力；
- 是否主动提问、主动观察和主动求助；
- 长期任务中的目标漂移和错误累积；
- 哪些信息被压缩、剪枝或误判。

这会比“某模型综合分数更高”更接近真正的能力边界研究。

### 方向四：从生活案例建立认知任务库

当前已有案例包括杯子、过马路、公平、社会冲突和未来教室。下一步可以继续加入：

- 学骑自行车：具身反馈、技能压缩和行动控制；
- 听懂一句话：语境补全、意图推断和交流修复；
- 解决陌生问题：表征变换、类比迁移和计算深度控制；
- 照顾生病的家人：情感、伦理、长期记忆和责任；
- 长期 Agent 任务：目标保护、权限、委托、停止和复盘。

每个案例都可以同时做成人类行为实验、AI 基准任务和人机协作研究。

### 方向五：研究“非理性”作为计算优势

情感、直觉、习惯、伦理和社会规范不应该只被放进“AI 还没有的人性模块”。我们可以研究它们承担的计算功能：

- 情感如何改变优先级和注意；
- 直觉如何把经验编译成快速判断；
- 伦理如何提前剪掉不可接受的搜索分支；
- 依恋、承诺和声誉如何维持长期合作；
- 审美和品味如何筛选创造空间。

这能把所谓“非理性”转译成可观察、可检验的隐式计算。

### 方向六：设计面向下一代 AI 的认知控制层

现有系统常常把控制实现为工作流、Agent 编排和安全规则。我们可以进一步提出一个认知控制层，负责：

- 判断是否需要扩展；
- 选择压缩粒度；
- 发现问题需要变换；
- 识别价值冲突；
- 分配推理深度和工具；
- 记录剪枝原因；
- 在异常时恢复被剪掉的信息；
- 决定继续、停止、求助还是交还给人。

### 方向七：把人类认知科学作为 AI 设计的上游，而不是事后解释

我们的核心立场可以明确为：先研究人类智能解决了什么计算问题，再判断 AI 是否需要复制这个功能、以什么方式复制，以及是否需要超越人的实现方式。这样既避免把 AI 当作简单对照物，也避免把人类认知仅仅当作模型输出的事后比喻。

## 六、第四部分文件结构

```text
part-4-next-generation-ai/
├── README.md
├── 00-ai-capability-boundaries.md
├── 01-current-ai-approaches-and-gaps.md
├── 02-research-landscape.md
└── 03-next-generation-ai.md
```

其中：

- `00`：现有 AI 已经能做什么，能力边界在哪里；
- `01`：五种隐式操作在现有 AI 中采取了什么技术实现，差距是什么；
- `02`：谁在做相关研究，各自做了什么，我们如何定位；
- `03`：在前三部分的能力、机制和工程选择基础上，推导新一代 AI 的整体方向。

## 七、我们的暂定定位

我们不和某个具体模型竞争，也不把项目写成模型评测榜单。更准确的定位是：

> 一个以人类认知科学和心理学为主体、以隐式计算为中间机制、以 AI 能力边界为现实诊断、以案例和检测任务为验证手段的 AI 发展思想与研究框架。

它的价值不在于声称已经给出终极答案，而在于把几个通常分散的问题放到同一条链上：人如何智能地选择计算，AI 目前如何替代这些操作，替代方案在哪里失效，以及下一代 AI 可以从哪里继续发展。

## 参考资料

- [OpenAI：Deep research](https://openai.com/index/introducing-deep-research/)
- [OpenAI：BrowseComp](https://openai.com/index/browsecomp/)
- [Google DeepMind：SIMA 2](https://deepmind.google/blog/sima-2-an-agent-that-plays-reasons-and-learns-with-you-in-virtual-3d-worlds/)
- [Google DeepMind：QuestBench](https://deepmind.google/research/publications/questbench-can-llms-ask-the-right-question-to-acquire-information-in-reasoning-tasks/)
- [Meta：V-JEPA 2](https://ai.meta.com/research/publications/v-jepa-2-self-supervised-video-models-enable-understanding-prediction-and-planning/)
- [Anthropic：Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback)
- [ARC Prize](https://arcprize.org/competitions/2025)
- [Stanford HAI](https://hai.stanford.edu/about)
- [Stanford Causality in Cognition Lab](https://cicl.stanford.edu/)
- [MIT CBMM](https://cbmm.mit.edu/research)
- [Intern Robotics / 上海人工智能实验室](https://internrobotics.shlab.org.cn/)
- [Qwen2.5-Omni](https://qwenlm.github.io/blog/qwen2.5-omni/)
