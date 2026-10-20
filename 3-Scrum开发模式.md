# 3-Scrum开发模式

> 本页由第三讲《SCRUM 开发模式》课件轻度扩写而成，忠于原课件主题，仅做连句、补上下文、纠翻译腔、重新归纳。图片统一存放在 `images/` 目录；部分 `.wmf` 图片 GitHub 无法在线预览，点击链接下载后用图片工具打开。

## 目录

- 什么是 Scrum
- Scrum 的起源
- Scrum 的广泛采用
- 价值观基础：敏捷宣言
- 适用场景：项目复杂度
- Scrum 框架总览
- Sprint 冲刺
- 三个角色
- 迭代计划
- 每日站会
- 迭代验收
- 迭代回顾
- Scrum 的产出物
- 产品 Backlog
- 迭代 Backlog 与燃尽图
- 用户故事
- 扩展性
- Scrum 与其他模型对比
- 实践：禅道（ZenTao）

---

## 什么是 Scrum

**Scrum** 一词源自英式橄榄球中的「并列争球」动作，喻指团队紧密协作、合力向目标推进。

![并列争球](images/slide-02-01.png)

Scrum 是一种**敏捷、轻量级**的开发过程框架，用于管理和控制软件（或一般产品）的开发。它的核心特征：

- 采用**迭代与增量**的实践模式，把项目拆成若干短周期，每个周期交付可用的增量；
- 上手简单、易于落地；
- 提升开发效率、缩短交付周期；
- 是一种**自适应、经验式**的过程——不预先固化全部计划，而是根据实际情况边做边调整；
- 不限定项目类型；
- 理念与瀑布模型（Waterfall）相反。

![什么是 Scrum](images/slide-03-02.png)

## Scrum 的起源

Scrum 由 **Jeff Sutherland** 与 **Ken Schwaber** 等人提出并推广：

- **Jeff Sutherland**：1993 年在 Easel Corp 首次实践 Scrum，后推广到 IDX 公司，500 余人规模落地 Scrum；
- **Ken Schwaber**：在 ADM 公司实践 Scrum，1996 年与 Sutherland 在 OOPSLA 会议上共同发表 Scrum；
- **Mike Beedle**：在 PLOPD4 中整理提出 Scrum 模式；
- **Ken Schwaber 与 Mike Cohn**：2002 年共同创立 Scrum Alliance（最初隶属于 Agile Alliance）。

![Scrum 起源](images/slide-04-03.wmf)
![Scrum 起源](images/slide-04-04.wmf)
![Scrum 起源](images/slide-04-05.png)

## Scrum 的广泛采用

Scrum 已被众多知名企业采用：微软、雅虎、谷歌、电艺（EA）、飞利浦、西门子、诺基亚、英国广播公司（BBC）、尼尔森、第一美国不动产经纪公司、第一资本投资国际集团，以及 Intuit、Lockheed Martin、BMC Software、Ipswitch、John Deere、Lexis Nexis、Sabre、Salesforce.com、时代华纳（Time Warner）、特纳广播（Turner Broadcasting）、Oce 等。

## 价值观基础：敏捷宣言

Scrum 遵循**敏捷宣言**（Agile Manifesto，www.agilemanifesto.org）的四条价值观——虽然后面的项也有价值，但更重视前面的项：

| 重视 | 重于 |
|---|---|
| 个体与交互 | 流程和工具 |
| 可工作的软件 | 详尽的文档 |
| 客户合作 | 合同谈判 |
| 响应变化 | 遵循计划 |

![敏捷宣言四价值观](images/agile-manifesto.png)

## 适用场景：项目复杂度

依据 Ralph Stacey 的复杂度模型（Strategic Management and Organizational Dynamics），项目可沿「需求一致性」与「技术难度（相对团队能力）」两个维度划分：

- **简单**：需求接近一致、技术难度远低于团队能力——按既定流程即可；
- **略复杂**：两者略偏离，仍可预测；
- **复杂**：需求远离一致、技术难度接近甚至超出团队能力——**敏捷/Scrum 适用于此区域**；
- **混乱**：需求与技术均高度不确定。

Scrum 的价值正在于：面对「复杂」项目时，通过迭代增量、持续反馈来应对不确定性，而非依赖一次性完整规划。

![Stacey 复杂度矩阵](images/stacey-matrix.png)

## Scrum 框架总览

Scrum 框架的核心流转如下：

**产品 Backlog**（Product Backlog，由产品所有者按优先级排序）→ 经**迭代计划会议** → 形成**迭代 Backlog**（Sprint Backlog，团队承诺完成的待办任务）→ 团队在 **1–4 周的 Sprint** 内开发，期间**每日站会**（Daily Scrum，24 小时为周期）同步进展 → 交付**潜在可发布的增量产品**（Potentially Shippable Product Increment）。

![Scrum 框架](images/slide-09-06.png)

![Scrum 框架](images/slide-09-07.png)

![Scrum 框架](images/slide-09-08.png)

![Scrum 框架](images/slide-09-09.png)

![Scrum 框架](images/slide-09-10.png)

![Scrum Framework In Detail](images/slide-10-11.jpg)

![Scrum 框架流程图](images/scrum-framework.png)

![Scrum 框架（中文版）](images/scrum-framework-cn.png)

更完整的框架（对应上图）包含以下环节：

- **Product Owner（产品所有者）** 收集来自高层、团队、干系人、客户、用户的输入，维护并排序产品 Backlog；
- **Sprint Planning Meeting（迭代计划会议）** 从产品 Backlog 选取条目，形成 Sprint Backlog；
- **Task Breakout（任务分解）** 把条目拆成更小的任务；
- **1–4 Week Sprint（冲刺）** 期间每天开 **Daily Scrum Meeting（每日站会）**，并用 **Burndown/Up Charts（燃尽/燃起图）** 跟踪进度；
- Sprint 结束时开 **Sprint Review（迭代验收）** 展示完成的工作，随后 **Sprint Retrospective（迭代回顾）** 反思改进。

Scrum 由三大支柱构成：

| 类别 | 内容 |
|---|---|
| **职能** | 产品所有者、ScrumMaster、团队 |
| **仪式** | 迭代计划、迭代验收、迭代回顾、每日 Scrum 会议 |
| **产出** | 产品 Backlog、迭代 Backlog、燃尽曲线图 |

![Scrum 三大支柱](images/scrum-pillars.png)

## Sprint 冲刺

Scrum 的项目周期由一组迭代周期 **Sprint（冲刺）** 组成，可与极限编程（XP）的迭代周期类比。典型迭代周期为 **2–4 周**，最长不超过一个自然月。固定的周期为项目带来稳定的节奏感；产品的设计、开发、测试全部在一个迭代内完成。

![Sprints](images/slide-11-12.jpg)

![Sprints](images/slide-11-13.png)

迭代周期的长短，取决于「你能保障多长时间内需求变化不影响到产品开发」——能稳定保障多久，迭代就可以设多长。

![确保迭代周期稳定](images/slide-12-14.wmf)

![确保迭代周期稳定](images/slide-09-07.png)

![确保迭代周期稳定](images/slide-09-09.png)

**顺序 vs. 重叠开发过程**：传统瀑布模型是「一段时间集中完成一个过程」（需求 → 设计 → 代码 → 测试，逐段推进）；而 Scrum 并非如此，它是「将所有过程中必须的每一部分集中在同一段时间内完成」——即重叠开发。

![顺序 vs 重叠开发](images/slide-13-15.wmf)

> 资源来自："The New New Product Development Game" by Takeuchi and Nonaka. Harvard Business Review, January 1986.

![顺序 vs 重叠开发](images/sequential-vs-overlap.png)

## 三个角色

### 产品所有者（Product Owner）

- 定义所有产品功能；
- 决定产品发布的内容与日期；
- 对产品的投入产出负责；
- 根据市场变化，对需要开发的功能排列优先顺序；
- 合理调整产品功能与迭代顺序；
- 认同或拒绝迭代的交付。

![产品所有者](images/slide-15-16.png)

### ScrumMaster

- 对项目直接管理，可视为项目经理或团队领导；
- 领导团队完成 Scrum 的实践并体现其价值；
- 排除团队遇到的困难；
- 确保团队胜任工作、保持高效生产率；
- 促进团队紧密合作，使成员具备多方面职能的工作能力；
- 保护团队免受外来无端影响。

![ScrumMaster](images/slide-16-17.png)

### 团队

![团队](images/slide-17-18.png)
![团队](images/slide-17-19.png)
![团队](images/slide-17-20.png)
![团队](images/slide-17-21.png)
![团队](images/slide-17-22.png)

- 经典团队规模为 **5–9 人**；
- 团队成员都是多面手（程序员、测试员、用户体验设计等）；
- 成员全职投入（特殊职能可例外，如数据库管理员）；
- 团队自我组织、自我管理；
- 团队关系在一个迭代内保持固定，个人职能可在新迭代开始时调整。

### 「猪」与「鸡」

经典寓言区分了两种角色：

- **猪（Pig）**：全身心投入、对项目成功负责的团队成员；
- **鸡（Chicken）**：关心项目但不承诺投入的旁观者。

> 寓言：一天，一头猪和一只鸡在路上散步。鸡对猪说：「嗨，我们合伙开一家餐馆怎么样？」猪回头看了看鸡说：「好主意，那你准备给餐馆起什么名字呢？」鸡想了想说：「叫『火腿和鸡蛋』怎么样？」「那可不行」，猪说：「我把自己全搭进去了，而你只是参与而已。」

![猪与鸡](images/slide-18-23.wmf)
![猪与鸡](images/slide-18-24.wmf)

### 核心参与 vs. 边缘参与

![核心 vs 边缘参与](images/slide-19-25.jpg)

- **核心参与**：团队中的核心成员，即产品负责人、ScrumMaster 和开发团队；
- **边缘参与**：不是 Scrum 的一部分，但必须被考虑到的角色——用户、客户、供应商、经理等。

## 迭代计划

迭代计划会议把产品 Backlog 转化为可执行的迭代计划。其输入是**产品 Backlog、商业机会、技术、团队能力**，输出是**迭代目标、迭代 Backlog、迭代计划管理**。

![迭代计划](images/slide-09-07.png)

具体步骤：

1. **分析和评估**产品 Backlog 各项目，选择一部分作为迭代目标；
2. **决定如何实现**迭代目标——从产品 Backlog 中选择若干条目，创建迭代 Backlog（任务）；
3. **以小时为单位**评估迭代任务的工作量（每个任务约 1–16 小时）。

补充要点：

- 团队自己从产品 Backlog 中选择能够完成的任务，形成迭代 Backlog；
- 迭代 Backlog 的确定是**团队协作**的结果，而非 ScrumMaster 单独决定；
- 概要设计需在此前讨论清楚。

![迭代计划流程](images/sprint-planning-flow.png)

![迭代计划](images/sprint-planning-notes.png)

## 每日站会

![每日站会](images/slide-23-26.wmf)

**每日 Scrum 会议（Daily Scrum / 站会）** 的属性：

- 每天召开；
- 15 分钟结束；
- 站着开会（以保持简短高效）。

它不是解决问题的场合——会上只同步信息，具体问题会后单独处理：

- 所有相关的人都被邀请旁听；
- 只有 ScrumMaster、产品所有者、团队成员能在会上发言；
- 避免无关讨论。

会上每位团队成员依次回答**三个问题**：

![三个问题](images/slide-24-27.png)

1. 昨天我做了什么？
2. 今天我打算做什么？
3. 我遇到了什么障碍、需要什么帮助？

对 ScrumMaster 而言，这三个问答**不是工作进度报告**，而是团队成员彼此之间的**承诺**。

![每日站会三个问题](images/daily-scrum-questions.png)

## 迭代验收

迭代验收（Sprint Review）是团队演示所完成迭代工作的环节：

- 典型做法是用**演示形式**展示新功能或底层架构的实现；
- 非正式：约 2 小时的提前准备，无需正式演示文档；
- 整个团队都需参加；
- 邀请所有关注产品的人参加。

![迭代验收](images/slide-25-28.wmf)
![迭代验收](images/slide-25-29.wmf)

## 迭代回顾

迭代回顾（Sprint Retrospective）用于周期性总结工作中的经验与教训：

- 一般 15–30 分钟；
- 在每个迭代结束时进行；
- 整个团队都需参加（ScrumMaster、产品所有者、团队，可能还包括客户）。

![启动/停止/继续](images/slide-27-30.png)

「启动 / 停止 / 继续」（Start / Stop / Continue）是诸多迭代回顾活动中的一种参考：整个团队聚集一起，讨论「开始做 / 停止做 / 继续做」三类事项。

![启动/停止/继续](images/start-stop-continue.png)

## Scrum 的产出物

Scrum 的产出物较少，主要包括：

- **产品订单**（Product Backlog）
- **冲刺订单**（Sprint Backlog）
- **燃尽图**（Burndown Chart）

这些产出物可用 Excel 等工具管理，也有更复杂、高级的专业工具，如 **Jira**、**禅道（Zentao）**。

## 产品 Backlog

产品 Backlog 是 **Scrum 的核心**，是「项目中待完成的工作列表」：

- 由需求、或故事、或特性组成的列表；
- 理想情况下，每个待完成工作都对客户和用户产生价值；
- 按重要性级别排序；
- 可随开发进程动态变化；
- 用客户的术语描述。

产品所有者负责对这个列表做优先级排序，且每个迭代开始前，排序都需再度修正。

![产品 Backlog](images/slide-30-31.jpg)

![产品 Backlog](images/slide-30-32.png)

![产品 Backlog 示意](images/product-backlog.png)

**产品 Backlog 样例：**

| Backlog 列表 | 估计量 |
|---|---|
| 顾客可以酒店预定 | 3 |
| 顾客可以取消预定 | 5 |
| 顾客可以提前更改预定的日期 | 3 |
| 酒店工作人员可以出具 RevPAR（revenue-per-available-room）报告 | 8 |
| 提高对突发事情的处理能力 | 8 |
| … | 30 |
| … | 50 |

![产品 Backlog 样例](images/slide-31-33.png)

**迭代目标**：简短陈述这个迭代将要完成什么。例如——

- 生命科学领域：构建用于人口遗传学研究的数据库应用，可运行于 Oracle 和 SQL Server 环境；
- 金融服务领域：提供比 ABC 更实时的数据流量，以支持更多技术指标。

![迭代目标示例](images/sprint-goal-example.png)

### Backlog 的 6 要素

| 要素 | 说明 |
|---|---|
| **ID** | 统一标识符，自增数字，防止重命名导致混淆 |
| **Name** | 简短、描述性的故事名（2–10 个字符），见名知意、可区分 |
| **Importance** | 数值，表示该故事的重要程度 |
| **Initial estimate** | 团队对该故事的初始工作量估算（单位：人天） |
| **How to demo** | 大致描述该故事应如何演示，测试规范形如「先这样做 → 然后那样做 → 最后得到」 |
| **Notes** | 相关信息、解释说明及对其他资料的引用，保持简短 |

![Backlog 要素](images/slide-44-35.png)

### Backlog 的额外属性

- **Track**：类别或模块，即当前故事的大致分类；
- **Components**：组件，如数据库、服务器、客户机等；
- **Requestor**：需求提供者、干系人；
- **Bug Tracking ID**：缺陷跟踪 ID，把缺陷和故事关联起来。

## 迭代 Backlog 与燃尽图

### 管理迭代 Backlog

![迭代 Backlog](images/slide-33-34.png)

- 团队的个人**签收**自己将拥有的工作——工作不是单向分配的；
- 剩余工作量的估计**每天更新**；
- 团队中任何人都可以添加、删减或更改迭代中的工作项目；
- 始终围绕迭代目标及将发布的结果而工作；
- 若对将要面对的困难不清楚，最好先定义一个工作量较大的工作项目，以后适时拆分成若干工作量较小的部分；
- 持续更新每个项目的剩余工作量。

**迭代 Backlog 样例**：把迭代任务（如编写用户界面、编写中间层、测试中间层、编写在线帮助、编写 Foo 类、增加错误日志记录等）按天（周一至周五）列出，逐日记录各任务的剩余/消耗小时数。

![迭代 Backlog 样例](images/sprint-backlog-sample.png)

### 燃尽图

**迭代耗散图 / 燃尽图（Burndown Chart）** 以折线展示「剩余工作量」随时间下降的趋势，纵轴为小时数，横轴为时间（周一至周五）。

![迭代耗散图](images/slide-09-07.png)

四种典型情形：

| 情形 | 含义 |
|---|---|
| 例 1 | 没有任何工作在跟进和实施（曲线走平） |
| 例 2 | 工作在跟进和实施，但太慢（曲线高于理想线） |
| 例 3 | 工作在跟进和实施，但太快（曲线低于理想线，可能范围蔓延） |
| 例 4 | 工作在跟进和实施，正常（曲线贴近理想线） |

![燃尽图](images/burndown-chart.png)

## 用户故事

![用户故事](images/slide-46-36.png)

用户故事（User Story）的模板：

> As a \<type of user\>, I want \<some goal\> so that \<some reason\>.

即「作为\<某类用户\>，我想要\<某个目标\>，以便\<某个原因\>」。

- **史诗故事（Epic）**：粒度较大。如 "As a user, I can backup my entire hard drive."
- **小故事**：粒度较小、更具体。如 "As a power user, I can specify files or folders to backup based on file size, date created and date modified."；"As a user, I can indicate folders not to backup so that my backup drive isn't filled up with things I don't need saved."

## 扩展性

- 典型的一支敏捷团队人数为 **7±2 人**；
- 通过「团队中团队」的方法扩展；
- 扩展团队时需考虑的因素：所开发产品的类型、团队大小、团队分布、项目周期；
- Scrum 方法可用于总数超过 500 人的项目。

## Scrum 与其他模型对比

![Scrum vs Other Models](images/slide-52-43.png)

| 对比维度 | 瀑布模型 | 螺旋模型 | 迭代模型 | Scrum |
|---|---|---|---|---|
| 定义过程 | 要求明确的定义过程 | 要求明确的定义过程 | 要求明确的定义过程 | 仅在规划与收尾阶段要求 |
| 最终产品 | 规划阶段确定 | 规划阶段确定 | 项目进行中确定 | 项目进行中确定 |
| 项目成本 | 规划阶段确定 | 部分可变 | 项目进行中设定 | 项目进行中设定 |
| 完成日期 | 规划阶段确定 | 部分可变 | 项目进行中设定 | 项目进行中设定 |
| 对环境的响应性 | 仅在规划阶段 | 每次迭代的规划阶段 | 每次迭代结束时 | 整个过程中 |
| 团队灵活性 | 有限（cookbook 方法） | 有限（cookbook 方法） | 有限（cookbook 方法） | 无限制，可在迭代中调整 |
| 知识转移 | 项目开始前培训 | 项目开始前培训 | 项目开始前培训 | 项目进行中团队协作 |
| 成功可能性 | 低 | 中等 | 中等 | 高 |

## 实践：禅道（ZenTao）

本课程的 Scrum 实践使用禅道（ZenTao PMS）平台：访问地址 **http://zjgsu.5upm.com**。

![禅道流程](images/slide-47-37.jpg)

![禅道 PMS 流程](images/zentao-flow.png)

**创建产品**：

- 管理需求（需求流程：草稿 → 激活 → 变更 → 关闭）；
- 管理模块；
- 计划与发布管理。

**创建项目**：

- 关联需求；
- 任务分解；
- 任务更新；
- 发布版本；
- 申请测试。

**需求的状态流转**：新需求 → 评审 → 草稿 → 激活 → 关闭；需求变更时需重新评审。

![需求状态](images/slide-50-42.jpg)

**需求的研发阶段**：等待 → 已计划 → 已立项 → 开发中 → 开发完毕 → 测试中 → 测试完毕 → 已验收 → 已发布。

状态的改变有两种方式：**编辑操作**，或通过**设置任务类型自动变化**（开发类型、测试类型）。

**实践任务**：

![实践任务](images/slide-49-38.png)
![实践任务](images/slide-49-39.png)
![实践任务](images/slide-49-40.png)
![实践任务](images/slide-49-41.png)

1. 注册禅道账号；
2. 确定产品经理；
3. 在禅道平台中维护产品：
   - 新建产品；
   - 管理需求模块；
   - 录入需求故事、线框图；
   - 管理产品计划。
