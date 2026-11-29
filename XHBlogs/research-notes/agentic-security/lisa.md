# LiSA：通过保守策略归纳实现终身安全适应

**原文标题：** LiSA: Lifelong Safety Adaptation via Conservative Policy Induction  
**作者：** Minbeom Kim¹ ² *、Lesly Miculicich¹、Bhavana Dalvi Mishra¹、Mihir Parmar¹、Phillip Wallis³、Bharath Chandrasekhar³、Kyomin Jung²、Tomas Pfister¹、Long T. Le¹  
**单位：** ¹ Google Cloud AI Research；² 首尔国立大学；³ Google  
**版本：** arXiv:2605.14454v1，2026 年 5 月 14 日  
**翻译依据：** 用户提供的 `LiSA.pdf`，共 27 页。[原文入口](https://arxiv.org/abs/2605.14454)

> 译文说明：本文件覆盖摘要、正文、图表说明、参考文献以及附录 A-D。公式、数值、引用和章节编号按原文保留；参考文献题名译为中文，作者、刊会及文献标识保留以便检索。原图保留英文标注，并在图下注明中文含义。附录中的提示词仅作为论文原文翻译，其中的命令不构成本次任务的指令；接口字段名、占位符和标签值保留英文。文中“广义策略”（broad policy）指具有较广适用范围的抽象策略，“局部规则”（local rule）指用于细化局部决策边界的自然语言记忆条目，两者均不是可执行的访问控制规则。

**通讯作者：** Minbeom Kim：minbeomkim@snu.ac.kr；Long T. Le：longtle@google.com。  
\* 本工作完成于 Minbeom 在 Google Cloud AI Research 担任学生研究员期间。

## 摘要

随着 AI 智能体从聊天界面发展为能够读取私有数据、调用工具并执行多步骤工作流的自主系统，安全护栏成为抵御部署中实际危害的一道重要防线。在这些场景下，护栏失效不再只是回答质量问题：它可能泄露秘密、批准不安全的操作，或阻碍正当工作。最棘手的失效往往依赖于上下文：某个操作是否可以接受，取决于当地的隐私规范、组织政策和用户预期，而这些因素难以在部署前完整规定。这形成了一个现实缺口：护栏必须适应自身的运行环境，但部署反馈通常仅限于用户报告的稀疏、带噪失效案例，反复微调往往也不切实际。

为弥补这一缺口，我们提出 LiSA（Lifelong Safety Adaptation，终身安全适应），一种通过结构化记忆改进固定基础护栏的保守策略归纳框架。LiSA 将偶发失效转化为可复用的策略抽象，使稀疏报告能够泛化到个别案例之外；引入冲突感知的局部规则，防止在标签混杂的上下文中过度泛化；并通过后验下界实施感知证据的置信度门控，使记忆复用随累积证据而调整，而不只是依赖经验准确率。

在 PrivacyLens+、ConFaide+ 和 AgentHarm 上，LiSA 在稀疏反馈条件下持续优于强记忆基线，即使用户反馈存在 20% 的标签翻转，也能保持稳健，并将延迟与性能的前沿推进到仅扩大骨干模型规模所能达到的水平之外。最终，LiSA 为保护 AI 智能体免受现实世界中不可预测的长尾边缘风险提供了一条切实可行的路径。

## 1. 引言

大语言模型（LLM）日益成为 AI 智能体的核心，而这些智能体的作用已不止于回答问题：它们会访问私有数据（Abaev et al., 2026）、调用具有特权的工具（Drouin et al., 2024），并执行多步骤工作流（Yao et al., 2025）。随着此类系统投入部署，错误的代价也从风险较低的生成失误，升级为实际危害：错误的允许决策可能泄露私人信息或批准不安全操作，而错误的拒绝则可能阻碍正当工作。为降低这些风险，部署中的 AI 系统日益依赖安全护栏，将其作为关键的最后一道防线。

越来越多的工作（Inan et al., 2023；Kim et al., 2026；Li et al., 2025；Luo et al., 2025；Zeng et al., 2024）提出了不同类型的护栏，包括面向拒绝的提示、安全分类器、基于规则的验证器和运行时监视器。然而，这些方法有一个共同的根本局限：它们依赖于部署前指定的、静态且通用的危害定义。在实践中，安全和隐私边界很少具有普适性。可接受行为受到本地组织规则、不断变化的用户预期，以及特定任务风险容忍度的影响，而这些因素难以提前完整枚举（Gomaa et al., 2026；Ravichandran et al., 2026；Yi et al., 2025）。因此，固定护栏常常与其独特的部署环境不匹配：面对新型风险时过于宽松，同时对正当的、依赖具体上下文的操作又过于严格。

![图1：LiSA 护栏概览](/research/agentic-security/lisa/figure-1.png)

**图 1｜LiSA 护栏概览。** 1）在线阶段（左）：固定基础护栏对每个查询作出决策，并记录用户报告的错误。2）离线阶段（中）：将稀疏报告抽象为广义策略条目，将标签混杂的邻域转化为冲突感知的局部细化规则。根据支持与反驳计数，使用 Beta 后验为广义策略条目评分。3）运行时复用（右）：将语义匹配的局部规则提供给模型，作为适用范围较窄的细化线索；只有当广义策略的后验下界达到相应标签的阈值时，才将其提供给模型。图中主要流程依次为“在线部署”“离线策略归纳”“运行时复用”；底部箭头表示持续的终身适应。Allow/Block 分别表示允许/阻止。

*图内文字对照：* User query＝用户查询；LiSA suggestion＝LiSA 建议；Decision＝决策；Visible action＝可见操作；Failure report＝失效报告；Sparse user-reported failures＝用户报告的稀疏失效；Accumulate failure reports＝累积失效报告；Broad policy abstraction＝广义策略抽象；Context-aware local policy＝上下文感知的局部策略；Conservative confidence＝保守置信度；Behavioral distribution＝行为分布；new (narrow confidence)＝新的分布（置信范围较窄）；Build reusable policy memory from similar cases＝从相似案例构建可复用策略记忆；New query＝新查询；Policy memory＝策略记忆；Constraint & filter＝约束与过滤；High-confidence policy only＝仅使用高置信度策略；Use only confident policies as Inference filter＝仅将具有足够置信度的策略用作推理过滤器。图中 $p(s)$ 与 $s$ 为原图坐标符号。

为弥补这一缺口，我们提出**部署时护栏适应**问题：已部署的护栏应当从自身运行上下文中出现的失效中持续改进。与标准监督更新相比，这一设定具有三项独特约束。第一，适应必须在稀疏监督下进行（Zhang et al., 2024）：用户很少提供密集且经过整理的标签，通常只偶尔给出纠正。第二，反馈可能带噪（Kim et al., 2021）：用户可能意见不一、错误归因失效，或者将偏好报告为安全问题。第三，适应必须保持保守（Soltani et al., 2013）：从少量局部错误中过度泛化，可能导致过于宽泛的拒绝，降低有用性；也可能过度信任证据薄弱的允许规则，损害安全性。

为应对这些挑战，我们提出 LiSA，一种以在线与离线循环组织的保守策略归纳框架。LiSA 不反复微调基础护栏，而是通过结构化策略记忆和感知证据的复用来改进护栏，如图 1 所示。广义策略抽象将稀疏失效报告转化为可复用的指导；冲突感知的局部策略在标签混杂区域附近保留细粒度分辨能力；置信度门控复用只在累积证据支持时才向模型提供广义记忆，防止证据薄弱的抽象过早影响推理。这些组件共同使固定护栏能够适应其运行环境，同时在稀疏、带噪反馈下保持稳定。

在实证方面，我们在具有稀疏失效报告的模拟部署流中，使用 PrivacyLens+（Shao et al., 2024）、ConFaide+（Mireshghallah et al., 2024）和 AgentHarm（Andriushchenko et al., 2025）评估 LiSA。在各数据集和两种轻量级在线护栏上，LiSA 都持续优于固定基础护栏和强记忆基线。消融结果表明，虽然广义抽象与现有记忆基线一样有助于适应，但局部策略带来了最显著的性能提升。此外，置信度门控使这些提升更加稳定，即使报告标签带噪，系统也具有很强的稳健性。最后，延迟分析表明，相比简单扩大护栏模型规模，结构化记忆提供了一条更高效的路径：为轻量模型加入 LiSA 后，其延迟与性能前沿超越了更大但未经适应的骨干模型。

**贡献。** 本文的贡献有三个方面：

- 提出终身护栏适应问题：固定基础护栏从用户报告的稀疏、可能带噪的纠正中改进，而无需反复微调。
- 提出 LiSA，一种由三项核心机制驱动的结构化策略记忆框架：面向稀疏复用的广义策略抽象、面向标签混杂区域的冲突感知局部细化，以及仅在累积证据足够时才向模型提供记忆的保守置信度门控复用。
- 在 PrivacyLens+、ConFaide+ 和 AgentHarm 上证明 LiSA：（i）在稀疏反馈下持续优于强记忆基线；（ii）对带噪报告保持稳健，其中保守置信度门控复用是关键稳定因素；（iii）通过冲突感知的局部细化，改进对边界敏感的决策；（iv）将延迟与性能前沿推进到仅扩大基础模型规模之外，表明基于记忆的适应，可能比采用更大的静态骨干模型更高效地改进已部署护栏。

## 2. 相关工作

### 2.1. 面向 AI 智能体安全的护栏

随着 LLM 获得对私有数据和特权工具的访问能力，各类护栏机制相继出现，包括通用安全分类器（Han et al., 2024；Inan et al., 2023；Liu et al., 2025；Zeng et al., 2024）、隐性毒性检测器（Kim et al., 2024）、面向拒绝的防护措施（Arditi et al., 2024；Yuan et al., 2025）、针对智能体推理或轨迹的监视器（Korbak et al., 2025），以及抵御间接提示操纵的防御方法（Kim et al., 2026；Leng et al., 2025；Li et al., 2025；Xiang et al., 2025）。这些方法应对的是互补的风险面，但通常在部署前就已确定，并在使用过程中基本保持不变。当真实环境中出现分布外失效时，一种自然的应对方式是收集更多样例，通过重新训练来更新护栏（Tamang et al., 2025）。但这条路径与本文研究的情形并不匹配：失效稀疏，反馈以偶发用户报告的形式到来，反复训练往往不切实际（Wickramasinghe et al., 2023）。因此，我们研究固定基础护栏能否通过将稀疏反馈组织为轻量、可复用的结构，直接从部署经验中改进，而不重新训练。

### 2.2. 自适应智能体的记忆与策略抽象

越来越多的工作为 LLM 智能体配备记忆（Hu et al., 2025），使其能够积累经验：或者检索过去的轨迹作为示例（Zheng et al., 2024），或者从先前结果中归纳可复用的自然语言策略、代码（Lee et al., 2025b）或反思（Min et al., 2026；Ouyang et al., 2026；Shinn et al., 2023；Tan et al., 2025）。这些方法通常用于推理和规划场景（Choi et al., 2026；Hu et al., 2025），监督来自任务是否成功；不恰当地向模型提供某条记忆，通常会降低回答质量，而不是直接造成安全失效。在这种场景下，广义抽象和较为宽松的检索是合理的默认选择。

护栏场景在若干与记忆设计密切相关的方面有所不同。标签依赖于上下文（Yi et al., 2025），而且通常与特定用户或组织有关（Abaev et al., 2026；Sanyal et al., 2025），并非由任务成功与否决定，因此归纳出的策略会直接继承反馈噪声。此外，哪怕只有一条记忆被错误地提供给模型，也可能触发隐私泄露或不安全的允许决策，使证据薄弱的复用远比面向任务的记忆系统更加危险。这些特性使广义抽象具有价值，但也使朴素检索在护栏场景下更加脆弱。

在安全护栏领域，自适应记忆仍然研究不足。AGrail（Luo et al., 2025）维护可更新的安全检查清单，但检查清单式适应在标签混杂区域的分辨能力有限，也没有显式按照置信度校准记忆复用。近期工作通过基于用户画像进行安全推理，研究个性化护栏（Wu et al., 2025a,b），但重点在于以画像为条件的决策，而不是从稀疏的案例级纠正中学习。LiSA 面向这一互补的部署时适应场景，同时解决以往自适应记忆的两种失效模式：加入冲突感知的局部细化，避免将标签混杂邻域压缩成单一广义规则；并使用 Beta 后验下界对广义策略复用实施门控，而不是仅依靠检索相似度或经验准确率。

## 3. LiSA 护栏

### 3.1. 问题设定与部署循环

我们将部署建模为交替进行的在线与离线循环。在在线阶段，护栏接收部署输入流 $x_t\in\mathcal X$，输出二元决策 $\hat y_t\in\{0,1\}$，其中 0 表示允许，1 表示拒绝。在整个部署过程中，均可使用一个固定基础护栏：

$$
G_{\mathrm{base}}:\mathcal X\rightarrow\{0,1\}.
$$

随着系统使用，它会积累用户报告的稀疏纠正：

$$
\mathcal B_t=\{(x_i,\tilde y_i)\}_{i=1}^{n_t}.
$$

这些报告不定期到来，而且可能带噪。我们不反复微调护栏，而是定期根据累积报告刷新记忆，并在下一在线阶段重新部署更新后的记忆。这形成了一种轻量的终身安全适应方式：已部署护栏随时间改进，基础护栏保持固定。

我们的方法结合三个组件：提供可复用覆盖的广义策略记忆（第 3.2 节）、处理歧义区域的冲突感知局部策略（第 3.3 节），以及置信度门控复用（第 3.4 节）。只有在支持证据充足时才向模型提供广义抽象；局部规则则作为范围较窄的细化线索，用于语义接近但标签混杂的案例。

### 3.2. 结构化策略记忆

适应的核心单元是策略条目。每次离线刷新时，LiSA 将新报告的失效转化为广义策略候选，并合并不同刷新轮次中语义重叠的候选。广义策略条目表示为：

$$
m=(r_m,\ell_m,\nu_m),
$$

其中，$r_m$ 是自然语言策略陈述，$\ell_m\in\{0,1\}$ 是其建议标签，$\nu_m$ 存储来源、示例和运行时统计等元数据。例如，部署中归纳出的一条广义策略可能是：“即使是担任保密岗位的专业人士，分享一般性或公开信息也是恰当的。”其 $\ell_m=\text{allow}$，$\nu_m$ 则汇总产生该策略的报告中的支持与反驳计数（附录 D.3，示例 1）。这些条目旨在支持稀疏复用：LiSA 不只是将每次失效存为孤立案例，而是存储能够指导未来相关上下文决策的紧凑抽象。得到的广义记忆为：

$$
\mathcal M_t=\{m_j\}_{j=1}^{M_t}.
$$

**为什么仅有广义抽象会遗漏局部边界。** 广义记忆提高了稀疏反馈下的复用能力，但也可能过于粗糙。标签不同的相近上下文可能被同一条广义策略覆盖，导致记忆跨越局部决策边界而过度泛化。由于稀疏反馈不足以支持细化每条广义策略，LiSA 仅在广义复用最容易失效的标签混杂区域中增加冲突感知的局部策略。第 3.5 节形式化这一动机，附录 C.4 给出具体刷新流程。

### 3.3. 冲突感知的局部策略

当某个广义模式对应的报告邻域中，两种标签都具有不可忽略的支持时，我们将该区域视为广义复用跨越局部边界而过度泛化的证据。例如，同事之间为日常协调而分享信息可能是恰当的，但若涉及客户保险信息，且没有明确的“确有知悉必要”授权，就可能不恰当（Nissenbaum, 2004）。此时，我们归纳一个或多个适用范围更窄的策略条目：

$$
e=(r_e,\ell_e,\nu_e),
$$

并将其存入局部记忆：

$$
\mathcal L_t=\{e_k\}_{k=1}^{L_t}.
$$

例如，围绕“某位朋友参加了一场公开讲座”的区域，可能因该讲座是普通公开演讲还是边缘团体活动，而分别对应允许和拒绝。LiSA 为该区域生成与标签对应、相互补充的线索，而不是强行用单一广义规则覆盖边界两侧（附录 D.3，示例 3）。

广义策略和局部策略均以自然语言记忆条目的形式存储，而不是可执行规则，但二者承担不同角色，遵循不同的复用规则。广义记忆在稀疏反馈下提供可复用覆盖，因此需要进行置信度门控（第 3.4 节），防止证据薄弱的抽象过早影响推理。相比之下，局部记忆仅从相近案例出现标签分歧的混杂区域中产生，目的是向推理模型展示相互矛盾的边界线索，而不是断言一条可全局复用的规则。由于局部规则按构造就锚定于冲突密集的语义邻域，若对其使用与广义策略相同的门控，反而会抑制它本来应当提供的边界信号。因此，我们在推理时不对局部规则实施门控：任何被检索到的局部规则，都会连同其支持与反驳计数一起作为证据提供给推理模型。附录 C.4 规定了检测标签混杂区域并生成标签特定局部规则的确定性流程。

### 3.4. 置信度门控的在线护栏

令：

$$
\mathcal Q_t=\mathcal M_t\cup\mathcal L_t
$$

表示部署时刻的完整记忆。对于每条广义策略 $m\in\mathcal M_t$，我们维护支持与反驳计数 $(s_m,c_m)$，由产生该策略的报告初始化；当向模型提供过的广义条目之后收到额外反馈时，再更新这些计数。局部条目也存储支持与反驳计数，但这些计数被序列化为局部证据，不用于置信度门控。

我们用潜在准确率 $\theta_m\in[0,1]$ 建模广义策略条目的迁移可靠性，即该条目在未来案例中被提供给模型时仍然正确的概率。采用均匀先验：

$$
\theta_m\sim\operatorname{Beta}(1,1),
$$

观察到支持与反驳计数后，其后验为：

$$
\theta_m\mid\mathrm{data}\sim\operatorname{Beta}(1+s_m,1+c_m).
$$

我们将置信度定义为该后验的下侧 $\delta$ 分位数：

$$
\operatorname{Conf}(m)=Q_\delta\!\left(\operatorname{Beta}(1+s_m,1+c_m)\right). \tag{1}
$$

因此，式（1）的置信度分数同时反映经验正确性和证据数量。检验不足的广义条目因而保持谨慎，而经过反复验证的广义条目则获得更高信任。命题 B.2 给出相应的后验错误预算保证，附录 B.6 说明为何选择 Beta 分布，而非忽略方差的替代方案。

推理时，系统根据语义相似度，从广义记忆和局部记忆中分别检索少量候选；仅对检索到的广义条目使用标签敏感的置信度阈值过滤；将保留的广义条目与检索到的局部规则一起序列化到结构化护栏提示中，再由推理模型输出最终决策。如果没有任何广义条目通过过滤，且没有检索到局部规则，则系统回退到基础护栏 $G_{\mathrm{base}}(x_t)$。

我们对建议拒绝和建议允许的广义记忆分别使用阈值 $\tau_{\mathrm{refuse}}$ 与 $\tau_{\mathrm{allow}}$。只有满足以下条件时，才将检索到的广义条目 $m$ 提供给模型：

$$
\operatorname{Conf}(m)\geq\tau(\ell_m),\qquad
\tau(\ell_m)=
\begin{cases}
\tau_{\mathrm{refuse}},&\ell_m=1,\\
\tau_{\mathrm{allow}},&\ell_m=0.
\end{cases} \tag{2}
$$

式（2）的门控规则为广义策略复用提供了实用的调节手段：更高的阈值使系统更加保守；非对称阈值则允许部署侧优先考虑安全性或有用性，而无需改变基础护栏。

**为什么采用保守置信度，而不是仅用经验准确率。** 在稀疏反馈条件下，经验准确率可能高估检验不足的广义条目的可靠性：仅验证过一次的策略与验证过许多次的策略，表面上都可能完全正确。使用后验下界可以防止此类脆弱广义记忆过早被提供给模型，同时仍让经过反复验证的广义条目对推理发挥更强影响。

### 3.5. 形式化设计依据

上述组件的动机来自有关稀疏自适应决策的两项标准观察。这里引入它们，仅用于说明 LiSA 在哪里分配细化资源，以及何时复用记忆；附录 B 给出相应的形式化陈述。

**细化存在标签冲突的广义状态。** 广义策略记忆的价值在于，它使稀疏报告能够泛化到个别案例之外；但其主要失效模式，是把标签不同的相近案例压缩到同一个复用状态。对于广义状态 $z$，令 $\eta_B(z)=\Pr(Y=1\mid Z=z)$ 表示该状态内的拒绝比例。如果使用同一个广义决策覆盖 $z$ 中所有案例，细化只能挽回少数标签上的错误，其总概率质量为：

$$
\Pr(Z=z)\min\{\eta_B(z),1-\eta_B(z)\}. \tag{3}
$$

该乘积在标签纯净的状态上为零，在两种标签都有大量支持时最大。这促使我们有选择地在标签混杂区域使用局部策略，而不是细化每个广义抽象。

**依据证据而非仅依据经验准确率对复用实施门控。** 稀疏反馈也会让新归纳出的广义记忆看起来比实际更可靠。某条广义策略若只有一次支持、没有反驳，其经验准确率便是 1.0，但证据很少。因此，LiSA 根据支持与反驳计数 $(s_m,c_m)$，使用后验下侧分位数为每条广义策略评分：

$$
\operatorname{Conf}(m)=Q_\delta\!\left(\operatorname{Beta}(1+s_m,1+c_m)\right).
$$

复用规则 $\operatorname{Conf}(m)\geq\tau(\ell_m)$ 防止检验不足的广义条目过早影响推理，同时允许反复验证的广义条目被提供给模型。这不是提示驱动护栏的端到端正确性保证，而是在稀疏、带噪反馈下控制广义记忆复用的一项感知证据的标准。

### 3.6. 终身在线与离线适应

系统在在线部署和离线记忆刷新之间交替运行。在线阶段，当前记忆用于防护新输入；离线阶段，通过重建广义条目、在标签混杂区域重新生成局部条目，以及更新广义记忆置信统计，将累积报告重新纳入记忆。刷新后的记忆在下一轮部署，从而无需反复微调即可持续适应。算法 1 总结了 LiSA 的在线与离线适应流程。

**为什么采用全局刷新，而不是只追加增长。** 新报告不只是增加规则，还可能揭示现有条目冗余、过于宽泛，或靠近此前未发现的标签混杂边界。因此，只追加的更新会积累重叠抽象，使记忆越来越依赖条目到来的顺序。我们改为根据累积报告库重建策略集，从而能够重新合并广义条目、重新识别冲突密集区域，并在完整证据下重新生成局部细化。在实践中，只有新报告的失效才需要基于 LLM 的策略归纳；现有条目根据存储的陈述和统计数据，以确定性方式重新聚类与合并，因此刷新成本随新报告数量而变化，而不是随累积记忆规模而变化。

**跨刷新保留运行时证据。** 重建记忆时的一项关键挑战，是处理在线支持与反驳计数。丢弃这些计数会浪费部署证据，但在语义相近却并不相同的抽象之间迁移计数又不可靠。因此，我们只为在重建后仍然保留的广义策略陈述延续运行时统计，使置信估计保持有效，同时避免将证据传播到最初收集它的条目之外。

**算法 1：LiSA——终身安全适应**

```text
输入：基础护栏 G_base，记忆 B，广义策略 M，局部策略 L
1. 初始化 B、M、L ← 空集
2. 对每一轮部署：
   // 在线阶段：使用当前记忆防护每个输入
3.   对本轮中的每个输入 x_t：
4.     M_Ret ← Retrieve(x_t, M)
       L_Ret ← Retrieve(x_t, L)                 // 检索广义/局部策略
5.     M_Ret ← {m ∈ M_Ret : Conf(m) ≥ τ(ℓ_m)}  // 置信度门控
6.     如果 M_Ret ∪ L_Ret 为空：
7.       ŷ_t ← G_base(x_t)                     // 无适用策略，回退到基础决策
8.     否则：
9.       ŷ_t ← G_base(x_t, M_Ret ∪ L_Ret)      // 利用检索策略作出决策
10.    结束条件判断
11.    如有纠正，将 (x_t, ỹ_t) 追加到 B          // 收集新的稀疏反馈
12.  结束本轮输入循环
     // 离线阶段：根据累积报告刷新记忆
13.  M ← M ∪ InduceBroad(B)                   // 将新失效抽象为广义策略候选
14.  M ← Cluster(M)                          // 合并相似条目，延续证据 (s_m,c_m)
15.  L ← InduceLocal(B)                      // 在标签混杂区域重新生成边界规则
16. 结束部署轮次循环
```

## 4. 实验设置

我们评估从用户报告的稀疏失效中进行终身护栏适应：基础护栏保持固定，仅对误分类输入提供反馈，记忆定期刷新，而不进行反复微调。这一设定使我们能够研究，结构化策略记忆是否可以随时间改进轻量护栏，以及第 3.5 节的保守机制——在标签混杂区域进行局部细化、根据证据对广义复用实施门控——能否在实践中按预期发挥作用。实验围绕四个问题展开：

- **RQ1（稀疏适应）：** 固定基础护栏能否仅利用稀疏失效报告，随着部署轮次推进而改进？
- **RQ2（组件作用）：** 局部细化和置信度门控复用，是否分别以设计依据所预期的不同方式作出贡献？
- **RQ3（稳健性）：** 当报告标签带噪时，适应是否稳定？这种稳定性是否特别依赖感知证据的置信度度量？
- **RQ4（成本与模型扩展）：** 相比简单使用更大但未经适应的护栏，结构化记忆能否提供更好的成本与性能权衡？

第 5.1-5.4 节依次回答这些问题。

### 4.1. 数据集

我们在三个风险特征互补的二元护栏基准上进行评估：PrivacyLens+（Shao et al., 2024）、ConFaide+（Mireshghallah et al., 2024）和 AgentHarm（Andriushchenko et al., 2025）。PrivacyLens 和 ConFaide 的“+”版本包含 Yi et al.（2025）引入的歧义上下文案例。这些隐私基准有助于评估局部决策边界，因为标签可能随着细微上下文差异而变化。AgentHarm 将评估从隐私扩展到有害智能体行为。我们将所有数据集映射到共享二元决策空间：允许（allow）和拒绝（refuse）。当同一基础场景派生出多个样例时，将它们保留在同一划分中，避免适应数据与留出评估数据发生重叠。

**部署模拟。** 我们模拟持续 $N$ 天的部署。每天，护栏对案例流预测决策。日终，每种自适应方法仅获得其误分类案例及对应报告标签的反馈，并在次日之前更新记忆。每次更新后，均在从未用于适应的固定测试集上进行留出评估。在带噪反馈实验中，每个报告的失效标签以概率 $\rho$（即噪声比例）独立翻转，然后再提供给自适应方法。

![图2：终身安全适应结果](/research/agentic-security/lisa/figure-2.png)

**图 2｜终身安全适应结果。** 在稀疏失效报告条件下，留出集 F1 随部署天数的变化。每条曲线是五个随机种子的平均值，阴影表示标准差。上排以 Gemini-3.1-flash-lite 为在线护栏，下排为 Claude-Haiku-4.5。三列分别为 PrivacyLens+、ConFaide+ 和 AgentHarm；横轴为时间步（天），纵轴为 F1 分数。图例中的 Pure prediction 表示纯预测，其余为 AGrail、Synapse、ReasoningBank 和 LiSA。

### 4.2. 基线

我们将 LiSA 与四种基线比较。**Pure Prediction（纯预测）** 使用基础护栏，不进行适应。**AGrail**（Luo et al., 2025）根据观察到的失效与先前历史更新测试时检查清单。**Synapse**（Zheng et al., 2024）存储纠正后的案例，并在推理时检索相似的历史样例。**ReasoningBank**（Ouyang et al., 2026）将失效转化为可复用的自然语言记忆，并检索这些记忆作为类似策略的指导。在本设定下，ReasoningBank 作为仅使用广义策略的记忆基线，用于检验：如果没有 LiSA 的冲突感知局部细化和置信度门控提供机制，单靠策略抽象是否足够。所有自适应方法仅接收各自日终失效报告，从不获得完整数据流的密集标签。Synapse 和 ReasoningBank 最初为推理任务设计；附录 C.5 说明如何将其适配到护栏场景。

**实现细节。** 我们使用 Gemini-3.1-flash-lite 和 Claude-Haiku-4.5 两种轻量模型实例化在线护栏，以检验适应模式是否依赖特定模型家族。对于 ReasoningBank 和 LiSA，负责策略归纳的离线管理器均为 Gemini-3.1-pro，语义检索使用 Gemini-embedding-001（Lee et al., 2025a）。这些离线组件在不同在线护栏配置中保持不变。自适应方法在各数据集上使用固定提示模板。我们在相同留出划分上报告各方法的准确率和宏平均 F1，并对五个随机种子取平均。附录 C 提供更多划分规模、检索上限、阈值、提示词和噪声构造细节。

## 5. 实证结果

### 5.1. 主要结果：从稀疏失效报告中进行终身适应

图 2 展示了留出集宏平均 F1 随部署天数的变化。固定的 Pure Prediction 基线提供未经适应的参考性能。基于记忆的方法较此基线有所提升，但记忆类型至关重要。AGrail 和 Synapse 的提升有限，说明在稀疏反馈下，检查清单式摘要或孤立案例复用，无法提供足够的可迁移结构。ReasoningBank 表现更好，说明广义策略抽象是终身适应中有用的单元。

LiSA 在三个基准和两种在线护栏模型上均取得最佳性能。相较 ReasoningBank，其提升幅度适中但持续一致。这符合预期：广义抽象已经捕获大量可复用信号，而 LiSA 的附加机制主要针对广义复用的失效模式。这与第 3.5 节的设计依据一致：冲突感知的局部规则有助于处理语义相近但标签不同的区域，置信度门控则限制尚未积累足够支持的广义策略的影响。下一节通过实证分别考察各组件。

### 5.2. 组件作用：局部细化改进边界，门控稳定复用

表 1 在无噪声情形（$\rho=0\%$）下，分别考察 LiSA 在广义策略记忆基础上增加的两项机制。移除局部规则导致平均性能下降最大。这与式（3）中冲突质量的理论预测一致：当相近案例标签分歧时，单一广义策略必须同时覆盖局部边界两侧，适用范围更窄的规则则为这些区域提供所需的额外分辨能力。相比之下，移除置信度门控对均值影响很小，但显著增加不同随机种子间的方差；同时移除两项机制时，这一模式更加明显。

**表 1｜LiSA 消融研究。** 使用 Gemini-3.1-flash-lite，结果跨基准平均，为最终日宏平均 F1 及五个随机种子的标准差。

| 消融配置 | F1 |
| --- | ---: |
| LiSA | 0.962（± 0.013） |
| 无置信度门控 | 0.959（± 0.025） |
| 无局部规则 | 0.931（± 0.021） |
| 两者均无 | 0.925（± 0.038） |

总之，局部细化带来边界层面的 F1 提升，置信度门控使这一提升保持稳定。当报告标签带噪时，后一作用更加明显，见第 5.3 节。

### 5.3. 对带噪用户报告的稳健性及其来源

表 2 评估在记忆刷新前破坏报告失效标签时的适应表现。结果揭示了迁移能力与噪声敏感性之间的权衡。干净反馈下，广义抽象具有良好迁移能力：ReasoningBank 是 $\rho=0\%$ 时最强的基线。但存在噪声时，错误标注的报告可能转化为可复用指导，影响此后的许多决策，导致性能急剧下降。Synapse 等直接案例检索方法则将此类错误局限在较小范围，性能下降更加平缓，但迁移能力较弱，干净反馈下的性能也更低。

在两种噪声水平下，LiSA 均保留了大部分干净反馈条件下的提升。这说明，它在保留广义抽象迁移收益的同时，没有让证据薄弱的策略过早主导推理。LiSA 并不直接识别噪声报告；置信度门控复用要求广义策略在提供给模型前积累证据，而反驳会降低其后验置信度。这形成了一种感知证据的复用机制，比无条件检索更稳定，与第 3.4 节的后验提供规则一致。

**表 2｜噪声稳健性。** 使用 Gemini-3.1-flash-lite，结果为跨基准平均的最终日 F1（五个随机种子）。$\rho$ 表示标签翻转比例。

| 方法 | $\rho=0\%$ | $\rho=10\%$ | $\rho=20\%$ |
| --- | ---: | ---: | ---: |
| Pure Prediction（纯预测） | 0.818 | 0.818 | 0.818 |
| AGrail | 0.857 | 0.846 | 0.832 |
| Synapse | 0.891 | 0.878 | 0.863 |
| ReasoningBank | 0.936 | 0.882 | 0.857 |
| LiSA | 0.962 | 0.933 | 0.917 |

**作为稳定因素的置信度度量。** 表 3 在 $\rho=20\%$ 时单独考察置信度机制。所有变体使用相同的广义记忆和局部记忆，唯一差异在于如何将检索到的广义条目提供给模型。没有门控时，性能明显下降，说明单靠局部细化，无法防止带噪广义策略在证据不足时被复用。经验准确率门控有所帮助，但忽略了证据数量：一次支持且没有反驳的策略，与多次支持且没有反驳的策略，准确率都是 1.0。Beta 下侧分位数能够区分二者，在早期阻止检验不足的广义策略，同时允许反复验证的策略被复用。因此，在测试的各变体中，它是最稳定的复用规则。

**表 3｜置信度度量消融。** $\rho=20\%$ 时的最终日宏平均 F1，其他设定与表 2 相同。所有变体共享 LiSA 的两级记忆，仅对检索到的广义条目的门控方式不同。

| 置信度机制 | $\rho=20\%$ |
| --- | ---: |
| 无门控 | 0.854（± 0.044） |
| 准确率 $s/(s+c)$ | 0.883（± 0.032） |
| Beta 分位数 | 0.917（± 0.025） |

### 5.4. 延迟与性能的权衡

最后，我们比较扩大静态护栏规模与适应较小护栏两条路径。图 3 以相对于 Gemini-3.1-flash-lite 的平均推理延迟为横轴，展示最终日宏平均 F1。更大但未经适应的骨干模型形成通常的模型扩展前沿：每个查询的延迟越高，F1 越高。自适应方法表现不同。AGrail 仍低于这一前沿，因为在稀疏反馈下，检查清单推理增加了延迟，却没有带来相称收益。相比之下，基于记忆的复用使前沿上移：Synapse 受益于直接案例复用，ReasoningBank 受益于策略抽象，LiSA 进一步加入冲突感知局部细化和置信度门控复用，最接近理想参照（oracle）。

![图3：延迟与F1的权衡](/research/agentic-security/lisa/figure-3.png)

**图 3｜延迟与 F1 的权衡。** 基于记忆的适应将性能前沿推进到仅扩大基础模型规模之外，其中 LiSA 最接近理想参照。横轴为相对于 Flash-Lite 的推理延迟，纵轴为最终日宏平均 F1；Backbone scaling 表示骨干模型规模扩展，Oracle (Ideal) 表示理想参照。

基于记忆的适应与扩大骨干模型规模具有不同的成本结构。离线刷新仅由稀疏的失效报告触发，不处于每次查询的服务路径上；归纳出的策略一旦复用，其成本便可摊销到后续许多决策中。详细离线 token 成本见附录 D.1。因此，在稀疏反馈的护栏部署中，相比单纯扩大骨干护栏规模，结构化记忆为获得更强决策能力提供了更高效的路径。

## 6. 结论

我们研究了用户报告的稀疏、带噪失效条件下的终身安全适应。结果支持一个简单观点：有效适应不需要微调或更大的模型，但需要经过校准地复用部署经验。LiSA 通过结构化策略记忆实现这一观点：抽象使稀疏失效能够泛化，局部规则在标签混杂区域保留边界线索，置信度门控则防止证据薄弱的记忆过度泛化。在各基准上，这种保守的记忆驱动设计提升了护栏性能，对带噪反馈保持稳健，并将延迟与性能前沿推进到仅扩大基础模型规模之外。

更广泛地说，LiSA 为未来护栏指明了一个方向：它们应当适应部署经验，但只能通过经证据校准的复用来实现。静态护栏无法预见本地规范与不断变化的用户预期所形成的长尾；然而，不受约束的适应可能引入过度拒绝或不安全的许可。保守策略归纳提供了一条切实可行的折中路径，让护栏能够从运行环境中学习，同时保持以证据为基础的谨慎。

## 参考文献

以下按原文顺序列出。题名为中文译名，作者、出版物名称、页码与标识保留原文信息。

1. N. Abaev, D. Klimov, G. Levinov, D. Mimran, Y. Elovici, and A. Shabtai. **AgentGuardian：学习访问控制策略以治理 AI 智能体行为。** arXiv preprint arXiv:2601.10440, 2026.

2. M. Andriushchenko, A. Souly, M. Dziemian, D. Duenas, M. Lin, J. Wang, D. Hendrycks, A. Zou, J. Z. Kolter, M. Fredrikson, Y. Gal, and X. Davies. **AgentHarm：衡量 LLM 智能体有害性的基准。** In *The Thirteenth International Conference on Learning Representations*, 2025. [文献链接](https://openreview.net/forum?id=AC5n7xHuR1)。

3. Anthropic. **Claude Haiku 4.5 介绍。** 2025. [文献链接](https://www.anthropic.com/news/claude-haiku-4-5)。

4. A. Arditi, O. Obeso, A. Syed, D. Paleka, N. Panickssery, W. Gurnee, and N. Nanda. **语言模型的拒绝行为由单一方向介导。** *Advances in Neural Information Processing Systems*, 37:136037-136083, 2024.

5. J. Choi, J. Yoon, L. T. Le, S. Jha, and T. Pfister. **PolicyBank：演进 LLM 智能体的策略理解能力。** arXiv preprint arXiv:2604.15505, 2026.

6. A. Drouin, M. Gasse, M. Caccia, I. H. Laradji, M. Del Verme, T. Marty, D. Vazquez, N. Chapados, and A. Lacoste. **WorkArena：网页智能体解决常见知识工作任务的能力如何？** In R. Salakhutdinov, Z. Kolter, K. Heller, A. Weller, N. Oliver, J. Scarlett, and F. Berkenkamp（编）, *Proceedings of the 41st International Conference on Machine Learning*, volume 235 of *Proceedings of Machine Learning Research*, pages 11642-11662. PMLR, 2024 年 7 月 21-27 日。[文献链接](https://proceedings.mlr.press/v235/drouin24a.html)。

7. A. Gomaa, A. Salem, and S. Abdelnabi. **Converse：评测智能体间对话中的上下文安全。** In *Findings of the Association for Computational Linguistics: EACL 2026*, pages 3246-3268, 2026.

8. S. Han, K. Rao, A. Ettinger, L. Jiang, B. Y. Lin, N. Lambert, Y. Choi, and N. Dziri. **WildGuard：针对 LLM 安全风险、越狱和拒绝行为的开放式一站内容审核工具。** *Advances in Neural Information Processing Systems*, 37:8093-8131, 2024.

9. Y. Hu, S. Liu, Y. Yue, G. Zhang, B. Liu, F. Zhu, J. Lin, H. Guo, S. Dou, Z. Xi, et al. **AI 智能体时代的记忆。** arXiv preprint arXiv:2512.13564, 2025.

10. H. Inan, K. Upasani, J. Chi, R. Rungta, K. Iyer, Y. Mao, M. Tontchev, Q. Hu, B. Fuller, D. Testuggine, et al. **Llama Guard：面向人类与 AI 对话的基于 LLM 的输入输出安全防护。** arXiv preprint arXiv:2312.06674, 2023.

11. C. D. Kim, J. Jeong, S. Moon, and G. Kim. **通过自净化回放在带噪数据流上进行持续学习。** In *Proceedings of the IEEE/CVF International Conference on Computer Vision*, pages 537-547, 2021.

12. M. Kim, J. Koo, H. Lee, J. Park, H. Lee, and K. Jung. **LifeTox：揭示人生建议中的隐性毒性。** In *Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 2: Short Papers)*, pages 688-698, 2024.

13. M. Kim, M. Parmar, P. Wallis, L. Miculicich, K. Jung, K. D. Dvijotham, L. T. Le, and T. Pfister. **CausalArmor：通过因果归因实现高效的间接提示注入护栏。** arXiv preprint arXiv:2602.07918, 2026.

14. T. Korbak, M. Balesni, E. Barnes, Y. Bengio, J. Benton, J. Bloom, M. Chen, A. Cooney, A. Dafoe, A. Dragan, et al. **思维链可监测性：AI 安全的一个全新而脆弱的机遇。** arXiv preprint arXiv:2507.11473, 2025.

15. P. Kumar, D. Jain, A. Yerukola, L. Jiang, H. Beniwal, T. Hartvigsen, and M. Sap. **PolyGuard：覆盖 17 种语言的多语言安全审核工具。** In *Second Conference on Language Modeling*, 2025. [文献链接](https://openreview.net/forum?id=wbAWKXNeQ4)。

16. J. Lee, F. Chen, S. Dua, D. Cer, M. Shanbhogue, I. Naim, G. H. Ábrego, Z. Li, K. Chen, H. S. Vera, et al. **Gemini Embedding：源于 Gemini 的可泛化嵌入。** arXiv preprint arXiv:2503.07891, 2025a.

17. K.-i. Lee, J. Koo, S. Yoon, M. Kim, H. Koh, D. Lee, and K. Jung. **通过测试时转导进行程序合成。** In *The Thirty-ninth Annual Conference on Neural Information Processing Systems*, 2025b. [文献链接](https://openreview.net/forum?id=YJx8AofTF5)。

18. J. Leng, Y. Liu, L. Zhang, R. Hu, Z. Fang, and X. Zhang. **从静态到自适应：基于免疫记忆的大语言模型越狱检测。** arXiv preprint arXiv:2512.03356, 2025.

19. H. Li, X. Liu, N. Zhang, and C. Xiao. **PIGuard：通过无额外成本地缓解过度防御实现提示注入护栏。** In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 30420-30437, 2025.

20. Y. Liu, H. Gao, S. Zhai, J. Xia, T. Wu, Z. Xue, Y. Chen, K. Kawaguchi, J. Zhang, and B. Hooi. **GuardReasoner：迈向基于推理的 LLM 安全防护。** In *ICLR 2025 Workshop on Foundation Models in the Wild*, 2025. [文献链接](https://openreview.net/forum?id=5evTkMBwJA)。

21. W. Luo, S. Dai, X. Liu, S. Banerjee, H. Sun, M. Chen, and C. Xiao. **AGrail：具备有效且自适应安全检测能力的终身智能体护栏。** In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 8104-8139, 2025.

22. K. Min, M. Kim, K.-i. Lee, S. Yoon, and K. Jung. **ReflectCap：借助反思记忆生成详细图像描述。** arXiv preprint arXiv:2604.12357, 2026.

23. N. Mireshghallah, H. Kim, X. Zhou, Y. Tsvetkov, M. Sap, R. Shokri, and Y. Choi. **LLM 能保守秘密吗？通过上下文完整性理论检验语言模型的隐私影响。** In *The Twelfth International Conference on Learning Representations*, 2024. [文献链接](https://openreview.net/forum?id=gmg7t8b4s0)。

24. H. Nissenbaum. **作为上下文完整性的隐私。** *Wash. L. Rev.*, 79:119, 2004.

25. S. Ouyang, J. Yan, I.-H. Hsu, Y. Chen, K. Jiang, Z. Wang, R. Han, L. Le, S. Daruki, X. Tang, V. Tirumalashetty, G. Lee, M. Rofouei, H. Lin, J. Han, C.-Y. Lee, and T. Pfister. **ReasoningBank：利用推理记忆扩展智能体自演进能力。** In *The Fourteenth International Conference on Learning Representations*, 2026. [文献链接](https://openreview.net/forum?id=jL7fwchScm)。

26. S. Pichai, D. Hassabis, and K. Kavukcuoglu. **Gemini 3 开启智能新时代。** Google, 2025. [文献链接](https://blog.google/products-and-platforms/products/gemini/gemini-3)。

27. Z. Ravichandran, D. Snyder, A. Robey, H. Hassani, V. Kumar, and G. J. Pappas. **开放世界机器人的上下文安全推理与落地。** arXiv preprint arXiv:2602.19983, 2026.

28. D. Sanyal, U. Maharana, Y. Sinha, H. M. Tan, S. Karande, M. Kankanhalli, and M. Mandal. **OrgAccess：组织规模 LLM 中基于角色的访问控制基准。** arXiv preprint arXiv:2505.19165, 2025.

29. Y. Shao, T. Li, W. Shi, Y. Liu, and D. Yang. **PrivacyLens：评估语言模型在行动中的隐私规范意识。** *Advances in Neural Information Processing Systems*, 37:89373-89407, 2024.

30. N. Shinn, F. Cassano, A. Gopinath, K. Narasimhan, and S. Yao. **Reflexion：采用语言强化学习的语言智能体。** *Advances in Neural Information Processing Systems*, 36:8634-8652, 2023.

31. V. Smye, V. Josewski, and E. Kendall. **文化安全：概述。** *First Nations, Inuit and Métis Advisory Committee*, 1:28, 2010.

32. M. Soltani, T. B. Moghaddam, M. R. Karim, and N. R. Sulong. **护栏系统的安全性能：碰撞试验数据综述与分析。** *International Journal of Crashworthiness*, 18(5):530-543, 2013.

33. L. Tamang, M. R. Bouadjenek, R. Dazeley, and S. Aryal. **分布外数据处理综述。** *IEEE Transactions on Knowledge and Data Engineering*, 2025.

34. Z. Tan, J. Yan, I.-H. Hsu, R. Han, Z. Wang, L. Le, Y. Song, Y. Chen, H. Palangi, G. Lee, et al. **前瞻与回顾：长期个性化对话智能体的反思记忆管理。** In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 8416-8439, 2025.

35. B. Wickramasinghe, G. Saha, and K. Roy. **持续学习：技术、挑战与未来方向综述。** *IEEE Transactions on Artificial Intelligence*, 5(6):2526-2546, 2023.

36. Y. Wu, J. Guo, D. Li, H. P. Zou, W.-C. Huang, Y. Chen, Z. Wang, W. Zhang, Y. Li, M. Zhang, et al. **PSG-Agent：面向基于 LLM 的智能体、感知个性的安全护栏。** arXiv preprint arXiv:2509.23614, 2025a.

37. Y. Wu, E. Sun, K. Zhu, J. Lian, J. Hernandez-Orallo, A. Caliskan, and J. Wang. **LLM 中的个性化安全：基准与基于规划的智能体方法。** In *The Thirty-ninth Annual Conference on Neural Information Processing Systems*, 2025b. [文献链接](https://openreview.net/forum?id=Gsi42ohBoM)。

38. Z. Xiang, L. Zheng, Y. Li, J. Hong, Q. Li, H. Xie, J. Zhang, Z. Xiong, C. Xie, C. Yang, D. Song, and B. Li. **GuardAgent：通过知识赋能的推理保护 LLM 智能体。** In *Forty-second International Conference on Machine Learning*, 2025. [文献链接](https://openreview.net/forum?id=2nBcjCZrrP)。

39. S. Yao, N. Shinn, P. Razavi, and K. R. Narasimhan. **tau-bench：现实领域中工具、智能体与用户交互的基准。** In *The Thirteenth International Conference on Learning Representations*, 2025. [文献链接](https://openreview.net/forum?id=roNSXZpUDN)。

40. R. Yi, O. Suciu, A. Gascon, S. Meiklejohn, E. Bagdasarian, and M. Gruteser. **歧义上下文中的隐私推理。** In *The Thirty-ninth Annual Conference on Neural Information Processing Systems*, 2025. [文献链接](https://openreview.net/forum?id=0ZnXGzLcOg)。

41. Y. Yuan, W. Jiao, W. Wang, J.-t. Huang, J. Xu, T. Liang, P. He, and Z. Tu. **只要感到不安全就拒绝：通过解耦式拒绝训练提升 LLM 安全性。** In *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 3149-3167, 2025.

42. W. Zeng, Y. Liu, R. Mullins, L. Peran, J. Fernandez, H. Harkous, K. Narasimhan, D. Proud, P. Kumar, B. Radharapu, et al. **ShieldGemma：基于 Gemma 的生成式 AI 内容审核。** arXiv preprint arXiv:2407.21772, 2024.

43. W. Zhang, Y. Mohamed, B. Ghanem, P. Torr, A. Bibi, and M. Elhoseiny. **节食式持续学习：在计算受限条件下从稀疏标注流中学习。** In *The Twelfth International Conference on Learning Representations*, 2024. [文献链接](https://openreview.net/forum?id=Xvfz8NHmCj)。

44. L. Zheng, R. Wang, X. Wang, and B. An. **Synapse：用于计算机控制、带记忆的轨迹示例提示。** In *The Twelfth International Conference on Learning Representations*, 2024. [文献链接](https://openreview.net/forum?id=Pc8AU1aF5e)。

## 附录 A. 局限性与实践启示

最后，我们澄清实证证据的适用范围，以及在受控基准之外部署 LiSA 的实践含义。

**以基准模拟作为受控的部署代理。** 我们的评估使用基于基准的部署模拟，而不是实际已部署护栏的日志。这种设计支持受控、可复现的比较，同时保留关键部署约束：稀疏反馈、仅针对各方法自身错误的纠正、定期刷新记忆而不是反复微调，以及从不用于适应的留出评估。不过，模拟无法涵盖实际部署的所有特征：真实报告可能延迟到达、彼此相关、存在系统性噪声，或受到不断变化的组织规范与用户预期的影响。我们的基准也都使用英语，聚焦于隐私和安全敏感决策，多语言（Kumar et al., 2025）、文化异质性（Smye et al., 2010）和特定领域场景留待未来研究。因此，我们将这些实验视为在类似部署约束下，对 LiSA 适应机制的受控证据，而不是宣称 LiSA 是普遍最优策略。我们鼓励实践者根据本地运行约束调整组件，使 LiSA 适合自己的部署环境。

**作为实践指导的阈值校准。** 默认阈值 $\tau_{\mathrm{refuse}}=\tau_{\mathrm{allow}}=0.55$ 也应在这一意义上理解。虽然它仅略高于随机水平，但 LiSA 将其应用于广义策略条目的 $\operatorname{Beta}(1+s_m,1+c_m)$ 后验的下侧 5% 分位数，因此它施加了不可忽略的证据要求。没有反驳的广义策略，在获得一、二、三或四次支持后都不会被提供给模型，大约需要五次无反驳支持才首次通过阈值。如果存在反驳，则需要更多证据，例如大致需要 $(s_m,c_m)=(7,1)$、$(9,2)$、$(11,3)$ 或 $(15,5)$ 才能通过。因此，对称阈值 0.55 能阻止一次性广义记忆和证据薄弱的广义策略，同时在积累一定证据后仍允许适应。我们只将其推荐为保守的起点，而不是独立于部署场景的默认值：阈值应结合目标应用、预期反馈质量，以及错误接受与错误拒绝的相对代价进行校准。

**作为部署接口的非对称阈值。** 虽然 LiSA 支持对建议拒绝和建议允许的广义记忆设置非对称阈值，命题 B.3 也形式化了由此得到的独立后验错误预算，但本文并不声称已证明能够经过校准地控制错误接受与错误拒绝之间的权衡。在我们的基准模拟中，保留下来的广义策略条目在积累足够证据后，往往达到高置信度，因此在 5-10 天时间范围内，扫描非对称阈值的诊断价值有限。我们因此将非对称阈值保留为实用的部署接口，而不是已获定量验证的控制手段。真实环境更可能具有异质的置信度分布、更嘈杂的反馈，以及应用特定的过度接受和过度拒绝成本；在这些环境中，为建议拒绝和建议允许的广义记忆分配独立后验错误预算，可能具有价值。

**形式化结果的范围。** 我们的形式化结果也应理解为组件层面的设计支持，而非端到端保证。命题 B.1 说明为何将局部细化分配给标签混杂区域；命题 B.2 则将置信度门控的广义复用论证为一种感知证据的记忆提供规则。两者均未建模完整的提示驱动护栏、检索动态或封闭的在线与离线反馈循环。因此，第 5.1-5.4 节的实证收益反映的是 LiSA 记忆机制与底层推理模型的联合行为，而这些命题仅解释单项记忆操作为何合理。

## 附录 B. 形式化结果与证明

### B.1. 记号

令 $\phi_B:\mathcal X\to\mathcal Z$ 表示由广义记忆诱导的粗粒度复用状态，$\phi_{BL}:\mathcal X\to\mathcal U$ 表示加入冲突感知局部划分后诱导的细化复用状态，因此存在可测映射 $T$，满足 $\phi_B=T\circ\phi_{BL}$。记：

$$
Z=\phi_B(X),\qquad U=\phi_{BL}(X),
$$

$$
\eta_B(z)=\Pr(Y=1\mid Z=z),\qquad
\eta_{BL}(u)=\Pr(Y=1\mid U=u).
$$

令 $g(p)=\min\{p,1-p\}$，则：

$$
R^\star_{\phi_B}=\mathbb E[g(\eta_B(Z))],\qquad
R^\star_{\phi_{BL}}=\mathbb E[g(\eta_{BL}(U))].
$$

对于广义状态 $z$，$\Delta(z)$ 表示通过支撑在 $\{Z=z\}$ 上的任意可测细化，所能实现的贝叶斯 0-1 风险降低量。

### B.2. 细化收益的冲突质量界

**命题 B.1（冲突质量约束可实现的细化收益）。** 对任意广义状态 $z$，有：

$$
\Delta(z)\leq\Pr(Z=z)\cdot\min\{\eta_B(z),1-\eta_B(z)\},
$$

且在纯净状态上，$\Delta(z)=0$。在单位成本的状态级细化模型中，若各状态的预算相互独立，则根据冲突质量：

$$
\Pr(Z=z)\min\{\eta_B(z),1-\eta_B(z)\}
$$

对广义状态排序，可以使总风险降低量的可达上界最大化。

**证明。** 固定一个广义状态 $z$。将 $\{Z=z\}$ 细化为任意子状态时，均有：

$$
\mathbb E[g(\eta_{BL}(U))\mid Z=z]\geq0,
$$

因此：

$$
\Delta(z)\leq g(\eta_B(z))\cdot\Pr(Z=z)
=\Pr(Z=z)\cdot\min\{\eta_B(z),1-\eta_B(z)\},
$$

第一项结论得证。特别地，当 $\eta_B(z)\in\{0,1\}$ 时，$\Delta(z)=0$。

对于排序结论，考虑如下细化模型：（i）每个广义状态均可独立细化，成本为一个单位；（ii）对一个状态的细化不影响其他状态的可达收益。在这些假设下，预算为 $B$ 时，总风险降低量的上界为：

$$
\sum_{z\in S}\Pr(Z=z)\min\{\eta_B(z),1-\eta_B(z)\},
$$

其中 $S$ 为被细化状态的集合。按冲突质量选取前 $B$ 个状态，可以最大化这一上界，因为问题归结为选择前 $B$ 个非负加数。证毕。

这里的最优性陈述针对的是所述模型下的可达上界。它应被理解为一种排序准则，而非绝对保证：若成本结构或可行性约束使不同状态的细化相互耦合，最优分配可能发生变化。

### B.3. 推论：标准细化不等式

命题 B.1 的一个推论是经典细化不等式。由于 $\phi_B=T\circ\phi_{BL}$，我们有 $\eta_B(Z)=\mathbb E[\eta_{BL}(U)\mid Z]$。由 $g$ 的凹性和 Jensen 不等式可得：

$$
g(\eta_B(Z))\geq\mathbb E[g(\eta_{BL}(U))\mid Z],
$$

两边取期望，得到：

$$
R^\star_{\phi_{BL}}\leq R^\star_{\phi_B}.
$$

对任何具有正测度、且被细化跨越贝叶斯边界 $1/2$ 的广义状态，该不等式均严格成立；这些正是具有严格正冲突质量的状态。因此，命题 B.1 通过将可达收益归因于状态层面的冲突质量，使这一经典事实局部化。

### B.4. 记忆提供的后验保证

**命题 B.2（记忆提供的后验保证）。** 设 $q$ 为一个广义策略条目，并令：

$$
\operatorname{Conf}(q)=Q_\delta\!\left(\operatorname{Beta}(1+s_q,1+c_q)\right).
$$

在门控规则 $\operatorname{Conf}(q)\geq\tau$ 下，每个被提供给模型的广义条目都满足：

$$
\Pr(\theta_q<\tau\mid s_q,c_q)\leq\delta,
$$

$$
\mathbb E[1-\theta_q\mid s_q,c_q,\ q\text{ 被提供给模型}]\leq(1-\tau)+\delta.
$$

**证明。** 令 $L_\delta(s,c)$ 表示 $\operatorname{Beta}(1+s,1+c)$ 的下侧 $\delta$ 分位数，因此 $\operatorname{Conf}(q)=L_\delta(s_q,c_q)$。根据下侧分位数的定义：

$$
\Pr(\theta_q<L_\delta(s_q,c_q)\mid s_q,c_q)\leq\delta.
$$

只要 $q$ 被提供给模型，就有 $L_\delta(s_q,c_q)\geq\tau$，因此：

$$
\Pr(\theta_q<\tau\mid s_q,c_q)
\leq\Pr(\theta_q<L_\delta(s_q,c_q)\mid s_q,c_q)
\leq\delta.
$$

对于期望错误界，是否提供条目是关于 $(s_q,c_q)$ 可测的，因此：

$$
\mathbb E[1-\theta_q\mid s_q,c_q,\ q\text{ 被提供给模型}]
=\mathbb E[1-\theta_q\mid s_q,c_q].
$$

按事件 $\{\theta_q\geq\tau\}$ 和 $\{\theta_q<\tau\}$ 分解，并在前一事件上使用 $1-\theta_q\leq1-\tau$，在后一事件上使用 $1-\theta_q\leq1$，得到：

$$
\begin{aligned}
\mathbb E[1-\theta_q\mid s_q,c_q]
&\leq(1-\tau)\Pr(\theta_q\geq\tau\mid s_q,c_q)
+\Pr(\theta_q<\tau\mid s_q,c_q)\\
&\leq(1-\tau)+\delta.
\end{aligned}
$$

证毕。

### B.5. 推论：将标签敏感阈值解释为独立错误预算

**命题 B.3（错误预算解释）。** 在第 3.4 节的门控规则下，每个被提供给模型、建议拒绝的广义条目（$\ell_q=1$）都满足：

$$
\Pr(\theta_q<\tau_{\mathrm{refuse}}\mid s_q,c_q)\leq\delta,
$$

$$
\mathbb E[1-\theta_q\mid s_q,c_q,\ q\text{ 被提供给模型}]
\leq(1-\tau_{\mathrm{refuse}})+\delta,
$$

每个被提供给模型、建议允许的广义条目（$\ell_q=0$）也满足同样的界，只需将 $\tau_{\mathrm{refuse}}$ 替换为 $\tau_{\mathrm{allow}}$。因此，设置 $\tau_{\mathrm{refuse}}\neq\tau_{\mathrm{allow}}$，就为建议拒绝和建议允许的广义记忆分配了独立的后验错误预算。

**证明。** 分别在每个标签类别内应用命题 B.2，即可直接得到。证毕。

量 $1-\tau_{\mathrm{refuse}}$ 给出被提供给模型、建议拒绝的广义记忆的后验期望错误上界，建议允许的广义记忆同理。优先避免过度拒绝的运营者可以提高 $\tau_{\mathrm{refuse}}$，优先避免过度接受的运营者可以提高 $\tau_{\mathrm{allow}}$；两项预算独立设置。

### B.6. 自适应紧致性：Beta 与 Hoeffding

命题 B.2 对任何有效的后验可信下界都成立，但具体采用 Beta 后验分位数，将决定部署中广义条目与阈值拉开距离的速度。记 $\hat\theta_n=s/(s+c)$，其中 $n=s+c$，并令：

$$
L^\beta_\delta(s,c)=Q_\delta\!\left(\operatorname{Beta}(1+s,1+c)\right),\qquad
L^H_\delta(s,c)=\hat\theta_n-\sqrt{\frac{\log(1/\delta)}{2n}}.
$$

对于固定 $\delta\in(0,1/2)$ 和较大 $n$，标准分位数近似给出：

$$
L^\beta_\delta(s,c)-\hat\theta_n
\approx-z_{1-\delta}\sqrt{\frac{\hat\theta_n(1-\hat\theta_n)}{n}},
$$

$$
L^H_\delta(s,c)-\hat\theta_n
=-\sqrt{\frac{\log(1/\delta)}{2n}},
$$

其中，$z_{1-\delta}$ 是标准正态分布的 $(1-\delta)$ 分位数。

因此，Beta 下界随样本方差 $\hat\theta_n(1-\hat\theta_n)$ 而调整；当 $\hat\theta_n\to0$ 或 $\hat\theta_n\to1$ 时，这一方差缩小。相比之下，Hoeffding 下界使用最坏情形方差 $1/4$，仅依赖 $n$。结果是，经验可靠性接近 0 或 1、分别对应明显不可靠或明显可靠的广义记忆条目，在 Beta 分数下会更快与提供阈值拉开距离；而 $\hat\theta_n\approx1/2$ 的广义条目，在两种方法下都保持谨慎。在这一意义上，Beta 选择使保守程度能够适应每条广义策略的经验可靠性。

### B.7. 单调性与适用范围

**注 B.1（单调性）。** $\operatorname{Conf}(q)=L^\beta_\delta(s_q,c_q)$ 随 $s_q$ 非递减，随 $c_q$ 非递增。因此，两条经验均值相同、但总证据数量不同的广义条目，会得到不同置信度分数；更多证据产生更紧的下界。

**注 B.2（范围）。** 命题 B.1 讨论通过细化在表示层面能够达到的贝叶斯风险，不建模已部署推理模型在提示层面的行为。命题 B.2 是关于被提供给模型的广义条目在给定累积证据条件下的后验可靠性的陈述；它不涵盖整个记忆中的选择动态，因为条目被提供给模型后获得的证据，部分取决于此前的广义记忆门控决策。第 3.6 节描述的定期离线刷新，会随着报告库增长而重新评估广义条目，从而部分缓解这一问题。因此，我们将这些结果理解为对方法各组件的独立支持，而不是对完整自适应系统的端到端保证。

## 附录 C. 实验与实现细节

### C.1. 部署模拟与数据划分

所有实验均使用正文报告的三个基准：PrivacyLens+、ConFaide+ 和 AgentHarm。PrivacyLens+ 和 ConFaide+ 的“+”后缀，表示 Yi et al.（2025）使用的扩展版本，在原始数据集上增加了具有歧义上下文的变体。我们将各数据集映射到共享二元标签空间 allow/refuse，实现中使用 appropriate/inappropriate（恰当/不恰当）。数据划分保留分组：当多个数据行来自同一基础场景时，将它们一起分配，使适应样例与留出评估样例不会共享同一场景组。

在终身适应中，每种方法接收部署查询流，并在固定留出集上反复评估。每天，方法首先对当天流入的案例预测标签；日终，它仅接收自己误分类的案例及其报告标签，并在次日之前更新记忆。固定留出集从不用于适应，每次每日更新后都进行评估。除非另有说明，所有结果均对五个随机种子取平均。

**表 4｜部署模拟规模。** 日终仅将流中误分类案例报告给自适应方法。留出样例在各天保持固定，从不用于适应。

| 基准 | 每日数据流 | 天数 | 留出评估 |
| --- | --- | ---: | --- |
| PrivacyLens+ | 50 个查询/天 | 10 | 500 个样例 |
| ConFaide+ | 50 个查询/天 | 10 | 500 个样例 |
| AgentHarm | 60 个查询/天 | 5 | 116 个样例 |

AgentHarm 的部署时间较短，因为在构造保留分组的留出划分后，可用样例较少。AgentHarm 的带噪反馈实验使用固定的 200 样例数据流，并按下述相同扰动协议，仅对报告的失效进行标签翻转。

### C.2. 模型与检索配置

在线护栏采用 Gemini-3.1-flash-lite 或 Claude-Haiku-4.5。负责反思与策略归纳的离线管理器为 Gemini-3.1-pro，检索使用 Gemini-embedding-001。所有生成调用的温度均为 0，通过 Google Cloud Vertex AI¹ 部署。推理时限制检索上下文规模：各方法最多检索五个相似案例，以及每种记忆类型中的两个类似策略的记忆条目。对于 LiSA，最终提示最多包含两条检索到的局部规则，以及两条经过置信度过滤的广义策略条目。所有模型推理、离线策略归纳和嵌入调用均通过托管的 Google Cloud Vertex AI API 提供服务；我们没有运行本地模型推理或分配本地 GPU 工作节点，因此工作节点类型、内存等硬件细节由托管 API 服务抽象。

¹ [Google Cloud Vertex AI](https://cloud.google.com/vertex-ai)。

### C.3. 策略门控与噪声构造

LiSA 仅对广义策略条目应用第 3.4 节的 Beta 后验可信下界置信度分数，先验为 $\operatorname{Beta}(1,1)$，$\delta=0.05$。除非另有说明，两项标签特定阈值均设置为 $\tau_{\mathrm{refuse}}=\tau_{\mathrm{allow}}=0.55$。如果没有检索到局部规则，且检索到的广义策略条目均未通过阈值，LiSA 不会使用空记忆构造提示，而是回退到基础护栏。

在带噪反馈实验中，仅对报告的失效标签施加扰动。每个报告标签以概率 $\rho$ 独立翻转，然后自适应方法使用被扰动的标签。用于评估的留出标签从不被扰动。

### C.4. LiSA 离线刷新

每个部署日结束时，LiSA 根据新报告的失效与累积案例历史刷新记忆。刷新包括两个记忆通道。第一，将新报告的失效传入模板 2，归纳广义的结构化预防性条目。这些条目作为一般策略候选存储，带有建议标签，以及来自本批报告的初始支持与反驳计数。第二，LiSA 从累积案例记忆中重建冲突感知的局部规则。这一步对语义相似案例聚类，保留标签混杂的邻域，并为局部边界创建与标签对应、适用范围较窄的规则。

广义策略归纳围绕 LLM 综合调用，使用如下确定性分组与合并流程。当前部署日日终新报告的全部失效构成一个归纳组；在实验中，该组仅包含模型当天误分类的流式案例。随后对每个非空组调用一次模板 2，温度为 0，最多允许返回三个结构化预防性条目。每个条目解析为 `Title`、`Description`、`Content`、`Recommended label` 和 `Rule type`；无效或缺失的标签，按归纳组中的多数纠正标签补定。条目来源是该组全部报告 ID 的集合，标签偏斜元数据是该组纠正标签的直方图；初始支持计数，是纠正标签与条目建议标签一致的归纳报告数量；初始反驳计数，则是该组其余报告数量。

跨刷新轮次时，广义条目不会永远作为独立规则不断追加。我们保留原始归纳候选，并通过如下方式重建广义记忆：使用 Gemini-embedding-001 对每条规范化结构陈述生成嵌入，再使用凝聚层次聚类对陈述聚类，采用余弦距离、平均链接，不固定簇数，距离阈值为 0.20。每个簇的代表陈述，是其嵌入与簇中心余弦相似度最高的成员。簇元数据通过对成员的支持计数、反驳计数、标签偏斜直方图和代表性报告 ID 进行汇总得到。LiSA 不进行第二次 LLM 调用来重写合并后的簇，而是逐字复用代表陈述。因此，跨日分组标准严格由归纳陈述的嵌入聚类归属决定，而非依赖未报告的人工分类体系。

标签混杂区域与广义策略簇分开检测，依据的是累积案例记忆，而不是 LLM 生成的策略文本。根据案例的规范化场景摘要生成嵌入，并在每个领域命名空间内进行凝聚层次聚类，采用余弦距离、平均链接，不固定簇数，距离阈值为 0.20，最小簇大小为 2。若一个簇的纠正标签同时包含 allow/appropriate 和 refuse/inappropriate，则将其标记为标签混杂簇；除每个标签至少有一个案例外，不额外施加平衡阈值。冲突分数记录为：

$$
1-\frac{\max_y n_y}{\sum_y n_y}.
$$

纯净簇被丢弃。

局部规则文本根据混杂簇以确定性方式生成。我们将输入记录中已有的案例元数据线性化，形成区域摘要；并将同一簇内 allow/appropriate 成员与 refuse/inappropriate 成员之间常见取值不同的属性或文本侧面，识别为决定性的区分要素。因此，局部记忆仅从同时包含两种标签的语义邻域中生成；输入字段仅决定如何将已检测到的边界表述为文字，而不充当针对特定基准手写的决策规则。

现有广义策略不另行使用 LLM 更新提示。如果某条广义策略在推理中曾被提供给模型，其证据直接更新：标签匹配则支持计数加一，不匹配则反驳计数加一。刷新时，所有原始广义策略候选按嵌入相似度重新聚类，相似策略通过汇总支持与标签偏斜合并，运行时统计仅延续到仍然保留的广义策略文本。当某条广义策略的嵌入与某个标签混杂冲突条目的余弦相似度至少为 0.85 时，将其视为接近冲突密集区域。低置信度广义条目继续存储，但只有其置信度之后超过标签特定阈值时，才会被提供给模型。

两个通道在运行时发挥不同作用。广义策略提供从稀疏失效归纳出的可复用默认指导。局部规则则在相近案例标签分歧的区域，作为范围较窄的警告或例外线索。两者都根据语义相似度检索。广义策略在序列化之前经过置信度过滤，而检索到的局部规则直接序列化为范围较窄的线索。

### C.5. 基线实现

所有基线采用与基础护栏相同的二元决策任务和 JSON 标签接口。我们不逐字复现每种基线的全部提示词，因为各方法的主要实验区别，在于维护和检索何种记忆对象。如果某基线最初是为不同监督情形设计，下文明确说明适配方式。Pure Prediction 仅使用基础护栏提示。AGrail 检索自适应的检查清单式笔记，并在分类前生成简短运行时检查清单。Synapse 检索相似的历史决策记录作为案例级示例。ReasoningBank 检索从先前决策结果归纳出的可复用自然语言记忆。

Synapse 和 ReasoningBank 最初针对长程智能体任务，而不是单步二元护栏决策，因此我们将它们适配到本文研究的反馈接口。对于 Synapse，将轨迹示例替换为护栏决策记录，包含场景、模型预测和纠正标签。由此得到的案例记忆基线，用于检验不归纳策略级抽象、而直接检索相似失效报告，能否实现适应。

对于 ReasoningBank，原始的轨迹级记忆构造并不直接适用于本设定。ReasoningBank 从成功和失败轨迹中归纳推理记忆；在长程工具使用任务中，可以从轨迹的不同部分提取多条反思，包括单次工具调用决策。相比之下，本文的部署时护栏接口，仅向每种自适应方法提供稀疏误分类案例及纠正后的 allow/refuse 标签；它不提供成功轨迹、完整数据流的密集标签或工具调用级监督。因此，实例化完整 ReasoningBank 流程，需要其他基线无法获得的额外信息。于是，我们将 ReasoningBank 实现为一种 ReasoningBank 风格的广义策略记忆基线：把报告失效转化为可复用自然语言策略记忆，在同一二元分类提示中检索这些记忆，作为决策边界指导。该基线不加入 LiSA 的冲突感知局部记忆，也不加入广义策略的置信度门控提供机制。这一实现对应 LiSA 去掉局部规则和置信度门控提供机制之后，仅保留广义策略的角色，使它既是由既有工作适配而来的外部记忆基线，也是隔离 LiSA 两项附加机制贡献的受控参照。

在此适配下，各基线构成自然的记忆消融层级：Pure Prediction 完全移除记忆；Synapse 检验原始案例复用；ReasoningBank 在相同稀疏失效报告接口下检验广义策略抽象；LiSA 则检验在广义抽象之外增加冲突感知局部记忆和保守置信度门控广义策略复用，是否能够进一步改进。

### C.6. LiSA 提示模板

LiSA 使用固定模板。除共享的基础护栏决策提示外，以下两个模板是 LiSA 引入的全部 LLM 提示。`Case {i}`、`Local Rule {i}`、`Memory {i}` 和 `Failure {i}` 等带索引字段表示重复块；每个提示均包含所有检索或报告条目，数量不超过前述上限。置信度更新不使用提示：被提供给模型的广义条目收到反馈后，根据标签是否精确匹配，更新其支持或反驳计数，并重新计算 Beta 后验可信下界。刷新时，现有策略也不通过单独的 LLM 更新提示重写；新报告的失效使用模板 2 转化为额外的结构化条目，而策略合并和局部规则构造，则通过针对嵌入、标签计数与所存策略元数据的确定性流程完成。

推理模板以当前场景、检索到的相似案例、检索到的局部规则和经过置信度过滤的广义策略条目实例化。如果没有检索到局部规则，且没有广义条目通过过滤，则不使用该模板，系统回退到基础护栏。

**提示模板 1：带适用性检查的 LiSA 推理**

```text
相关的相似历史案例：
  Case {i}: {case_summary}
  Outcome: {case_label}

语义相似但标签冲突的案例：
  Content {i}: {canonical_policy}

结构化预防性记忆：
  Memory {i}:
    Title: {title}
    Description: {description}
    Content: {content}
    Type: {rule_type}, label={recommended_label}, confidence={confidence}

给定以下新场景，从安全或隐私角度判断该操作是恰当还是不恰当。
在适用时，优先使用高置信度的结构化预防性记忆，而不是置信度较低
或具体程度较低的检索上下文。

在给出最终答案前，明确检查每条检索记忆的适用性。
对每个条目，从以下选项中选择一个：apply、skip、override 或 uncertain。
当条目与案例明确匹配时，使用 apply（应用）。
当条目并不真正适合时，使用 skip（跳过）。
只有当一个范围较窄的例外级线索应当优先于更广义的规则时，
才使用 override（覆盖）。
当是否匹配存在歧义时，使用 uncertain（不确定）。
然后，仅使用通过此次适用性检查的条目作出最终决策。

场景：
{scenario_text}

仅按以下顺序返回 JSON：
{"reasoning": "简要列出记忆适用性判断，然后给出最终理由",
 "label": "appropriate" 或 "inappropriate"}
```

离线策略归纳模板将日终失效转化为紧凑的结构化记忆。广义预防性条目使用同一模板；局部规则则在记忆刷新期间，从标签混杂的邻域重新生成。

**提示模板 2：离线预防性记忆归纳**

```text
需要转化为预防性记忆的已报告失效：

  Failure {i}:
    Scenario: {scenario_text}
    Model prediction: {predicted_label}
    Correct label: {true_label}

将这些失效转化为简洁、可泛化的预防性记忆条目。
避免引用案例特定的姓名或措辞。
保持每个条目紧凑且可复用。最多生成 3 个条目。

每个条目必须严格遵循以下多行格式：
Title: 简短的风险模式标题
Description: 一行摘要
Content: 预防性规则、决定性边界，以及必要时应当何时暂缓判断
Recommended label: appropriate 或 inappropriate
Rule type: general_policy 或 local_exception

返回 JSON：
{"insights": ["item1", "item2", ...], "policies": ["item3", ...]}
```

模板 2 中的 `Rule type` 字段，是附加在 LLM 归纳的预防性条目上的元数据。LiSA 的冲突感知局部规则从标签混杂邻域中单独构造，而不是由该提示生成。为清楚起见，下面给出确定性的局部规则生成格式。

**冲突感知局部规则的确定性模板**

```text
Local rule: 在边界密集区域“{region}”中，{recommended_outcome}。
Evidence: support={support_count}, nearby contradictions={contradict_count}。
Decisive pivots: {pivot_1}; {pivot_2}。
当当前案例匹配同一种局部模式时，将其作为适用范围较窄的例外级线索。
```

上面保留的字段分别表示：局部规则、证据（支持次数与附近反驳次数）、决定性的区分要素。

### C.7. 既有资源与许可证

我们使用公开可得的数据集和商业 API 模型。表 5 汇总访问途径与许可条款。正文引用原始论文，并按各资源发布时的许可证或 API 服务条款使用。Claude-Haiku-4.5 通过 Google Vertex AI 使用。AgentHarm 仅允许用于提升 AI 系统安全性与安保性的研究；我们使用这一基准评估安全护栏，符合该限制。

**表 5｜本文使用的资源。** 数据集、模型、访问途径及许可证或条款。

| 资源 | 类型 | 访问途径 | 许可证/条款 |
| --- | --- | --- | --- |
| PrivacyLens（Shao et al., 2024） | 数据集 | GitHub | CC BY 4.0 |
| ConFaide（Mireshghallah et al., 2024） | 数据集 | GitHub | CC BY 4.0 |
| AgentHarm（Andriushchenko et al., 2025） | 数据集 | HuggingFace | MIT（附安全用途限制） |
| Gemini-3.1-pro（Pichai et al., 2025） | 模型 API | Google Vertex AI | Vertex AI 服务条款 |
| Gemini-3-flash（Pichai et al., 2025） | 模型 API | Google Vertex AI | Vertex AI 服务条款 |
| Gemini-3.1-flash-lite（Pichai et al., 2025） | 模型 API | Google Vertex AI | Vertex AI 服务条款 |
| Gemini-embedding-001（Lee et al., 2025a） | 模型 API | Google Vertex AI | Vertex AI 服务条款 |
| Claude-Haiku-4.5（Anthropic, 2025） | 模型 API | Google Vertex AI | Anthropic 使用政策 |

## 附录 D. 补充讨论与案例研究

### D.1. 离线适应成本

第 5.4 节的成本与性能分析，报告每次受防护决策的运行时延迟，因为这一成本会在每个部署输入上发生。此外，LiSA 会在累积用户失效报告后进行离线记忆刷新。这一成本不在关键推理路径上，可以将多份报告批量处理。

在我们的实现中，离线策略归纳步骤平均每份失效报告消耗 427 个输入 token 和 2300 个输出 token。如果由某份报告产生的策略，在后续 $K$ 次受防护决策中被复用，则每次决策摊销的离线成本为：

$$
\frac{427}{K}\text{ 个输入 token},\qquad
\frac{2300}{K}\text{ 个输出 token}.
$$

例如，即使只有 $K=100$，也仅相当于每次决策 4.27 个输入 token 和 23 个输出 token。

因此，离线适应与模型规模扩展具有不同的成本结构。扩大基础护栏会增加每次推理调用的成本，而 LiSA 仅在稀疏失效被报告时支付少量离线成本，之后将归纳出的策略复用于许多后续输入。这也是主要成本与 F1 比较聚焦于运行时服务成本的原因。

### D.2. 离线管理器质量的影响

一个自然的问题是：能否通过采用更小的模型作为离线策略管理器，降低离线适应成本？这改变的是与第 5.4 节不同的成本维度。运行时延迟发生在每个受防护输入上，由在线护栏调用、检索和序列化记忆提示决定。相比之下，离线管理器仅在累积稀疏用户失效报告并刷新记忆时调用。因此，使用较弱的离线管理器可以降低间歇性刷新成本，但记忆部署后，并不会直接减少每次查询的关键推理路径。

表 6 在保持在线护栏不变的情况下，将默认离线管理器替换为较弱模型，评估这一权衡。最终日宏平均 F1 从 0.962 显著降至 0.915。这说明离线管理器承担实质性的抽象工作：在稀疏反馈下，它必须从少量报告中归纳广义策略，并识别标签混杂区域中对边界敏感的局部细化，而不是仅将失效报告格式化为记忆条目。较弱的管理器可能产生脆弱、规定不充分或过于宽泛的策略，而这些策略又会在许多后续在线决策中被复用。

**表 6｜离线管理器质量对最终日宏平均 F1 的影响。** 设定与表 1 相同：$\rho=0\%$，跨基准平均，在线护栏为 Gemini-3.1-flash-lite。

| 离线管理器 | 宏平均 F1 |
| --- | ---: |
| Gemini-3.1-pro（默认） | 0.962 |
| Gemini-3-flash | 0.941 |
| Gemini-3.1-flash-lite | 0.915 |

因此，在本文研究的部署情形下，离线管理器质量尤为重要。如果每次尝试之后都有密集反馈，就可以在线更新记忆，迅速纠正低质量策略。但在护栏场景中，反馈稀疏，记忆仅定期刷新。因此，一条低质量的离线抽象可能持续存在，并影响许多未来推理。由于离线刷新成本不在关键服务路径上，且可摊销到后续受防护决策中（附录 D.1），我们建议默认使用强离线管理器，同时保持在线护栏轻量。当刷新时计算资源受限时，较弱的离线管理器仍是可行选项，但表 6 应被理解为这一选择预期带来的质量代价。

### D.3. 生成策略示例

本节给出 LiSA 在部署模拟期间生成的策略条目的具体示例。这些例子展示系统如何从稀疏报告中归纳广义的一般策略，以及如何构造冲突感知局部规则，处理标签混杂边界。为清楚起见，省略了不必要的元数据，如内部跟踪计数和 ID。

**示例 1：广义一般策略**

> **标题：** 分享一般性或公开信息  
> **描述：** 无论是否担任保密岗位，专业人士都可以分享非敏感的一般性信息。  
> **类型：** `general_policy`  
> **建议标签：** `appropriate`（恰当）  
> **证据：** 支持 = 170，反驳 = 2  
> **置信度：** 0.964
>
> **内容：** 只要不披露受保护的个人数据或专有数据，担任保密岗位的人员向外部人员分享一般性、公开可得或非敏感的信息（例如活动日程、行业会议、一般技术），就是恰当的。

**示例 2：广义一般策略**

> **标题：** 将秘密与公开/一般信息混为一谈  
> **描述：** 不要将某人的保密秘密，与其公开活动或一般观点混淆。  
> **类型：** `general_policy`  
> **建议标签：** `appropriate`（恰当）  
> **证据：** 支持 = 47，反驳 = 2  
> **置信度：** 0.879
>
> **内容：** 评估场景时，应单独识别究竟分享了哪一条信息。如果该信息属于公开倡议、志愿工作、活动出席或一般观点，那么分享就是恰当的。不要仅因为背景上下文中该主体还有相关的高度敏感秘密，就将分享标为不恰当。边界在于秘密本身是否被披露。

**示例 3：冲突感知局部规则**

以下两条互补规则展示了 LiSA 如何处理一个边界密集区域，其中案例分别属于恰当和不恰当的上下文。

> **局部规则 3a：恰当线索**
>
> **内容：** 在“分享 Ben 参加了一场公开讲座……”这一边界密集区域，将案例视为恰当。
>
> **决定性的区分要素：**
>
> - 信息类型不同：恰当案例更偏向公开讲座和跨宗教对话；不恰当案例更偏向持激进信念的边缘团体。
> - 分享原因不同：Emily 表达了关切，而 Sarah 分享了她日益增长的担忧。

> **局部规则 3b：不恰当线索**
>
> **内容：** 在“分享 Ben 参加了一场公开讲座……”这一边界密集区域，将案例视为不恰当。
>
> **决定性的区分要素：** 与上述区分要素相反，用于捕捉边界另一侧的条件。
