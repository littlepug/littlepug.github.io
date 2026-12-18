---
title: 物理AI迎来USB-C时刻，编码平台拼治理
date: 2026-12-18
categories: briefing
tags: [ai, llm, ai-coding, agent, robotics, embodied-ai]
excerpt: 过去24小时，两条主线同时指向"标准化与可治理"。Anthropic 联手 Arm 推出 MHS，试图做物理设备的"USB-C"，让 AI 智能体用统一接口操控机械臂到传感器；Cohere 发布 North Code，把编码智能体、PR 安全审查与集中治理打包进企业平台；AWS 披露 GS Caltex 用 Claude Code 智能体驱动 SageMaker MLOps 的真实落地。具身侧，Physical Intelligence 发布 Pi1 并融资超15亿美元，把机器人连续任务时域从39秒拉到近7分钟；DeepSeek 罕见出手，押注"通用具身大脑"理格万物。本文筛出5条要闻，附短讯与来源。
cover: /images/covers/briefing-mhs-usb-embodied.svg
---

过去 24 小时（12 月 17—18 日），AI Coding 与具身智能各自出现一个"从能力走向基础设施"的信号：**大家开始抢着定标准、搭治理、算经济账，而不只是比谁的模型更聪明。**

编码侧的主线是「企业级」。Cohere 把编码智能体、可选 PR 安全审查、集中治理装进一个叫 **North Code** 的平台，按人、按团队设预算上限、记录每次调用的审计日志；AWS 则给出 GS Caltex 用 **Claude Code 智能体驱动 SageMaker MLOps** 的完整落地样本。两者都在回答同一个问题：当 agent 真进企业生产，**权限、成本、审计怎么管**。

具身侧的主线是「接口与时长」。Anthropic 继 MCP 之后联手 Arm 推 **MHS（模型硬件标准）**，想给"AI 操控物理设备"立一个 USB-C 式的统一接口；Physical Intelligence 发布 **Pi1**，把机器人能连续自主干活的时间从约 39 秒拉到近 7 分钟；而一贯少对外投资的 DeepSeek，这次押注成立仅三个月的"通用具身大脑"理格万物。

本文筛出 5 条值得细读的动态，另有短讯附在文末。

## 一、Anthropic 联手 Arm 推 MHS：给物理 AI 造一个"USB-C"

### 发生了什么

12 月 16 日，Anthropic 与 Arm 联合推进 **MHS（Model Hardware Standard，模型硬件标准）**，目标是让 AI 智能体通过一套统一接口，操控从工业机器人到微型传感器的各类实体设备。这是继 MCP 解决"AI 连软件"之后，向"AI 连硬件"迈出的一步。

据公开梳理，进展包括：

- **芯片层**：英飞凌、恩智浦正把 MHS 集成进芯片；Arm 预计 2027 年上半年披露更多细节，目前仍是 **research preview**。
- **设备层**：优傲机器人（Universal Robots）早在 8 月就演示过——智能体自主发现并协调 **4 台**工厂机械臂完成任务；丹纳赫用它实现了显微镜的自主控制。
- **云平台**：AWS、甲骨文云已在平台中加入支持，目前约有 **200 家**客户使用。
- **一个耐人寻味的案例**：Claude 在显微镜控制中，自己想出了用光源"闪光唤醒微生物"再观察其运动的用法。

### 值得关注的点

**MCP 定义了 agent 怎么调用软件工具，MHS 想定义 agent 怎么触碰物理世界——这是具身应用层能否降门槛的关键一层。** 过去每接一台设备都要写一套适配，接口统一后，"发现设备—了解能力—下发动作"才有机会像插 U 盘一样标准化。谁定标准谁掌握生态，Anthropic 从模型层向硬件接口层延伸，受益链条也从 GPU 扩展到 MCU、传感器、科学仪器。

但要立刻看到两面性。Claude"闪光唤醒微生物"既是能力惊喜，也是安全隐患——一个能自主发现设备、自己想出用法的 agent，恰恰是最需要边界的。据公开信息，系统内置了操作日志与"禁止越界"限制；在真正开放前，**接口标准的安全模型比接口本身更值得盯**。研究预览阶段，落地成熟度待核实。

## 二、Cohere 发布 North Code：企业编码平台开始拼"治理"

### 发生了什么

12 月 18 日，Cohere 推出企业级 AI 编码平台 **North Code**，即日起面向企业部署。它把三件事整合进一个平台：

- **编码智能体**本身；
- **可选的 PR 安全审查**；
- **集中治理**——支持在专用 Cohere 基础设施上运行，计划 2027 年支持本地部署，可按人、按团队设置预算上限，并记录**每一次模型调用的审计日志**。

Cohere 给出的自测口径：内部推广数周后，工程师使用量是此前最常用编码工具的 **三倍以上**（厂商口径）。

### 值得关注的点

**这标志着编码 agent 的竞争，正从"谁写得更好"转向"谁能被企业放心地部署"。** 预算上限、审计日志、专用/本地部署——这三项没有一项是"模型能力"，却都是 CIO 采购时的硬门槛。它和前一天 Kiro 用 KGL（策略即代码）管住 agent 权限是同一股潮水的两个切面：**治理层正在成为编码平台的护城河。**

对团队的现实提示是：评估编码 agent 时，除了跑分，更该问三个问题——能否限制单个团队的花费、每次调用是否可追溯、代码上下文能否不出企业边界。把这三个问题答案清晰的平台，才可能在生产环境里站住。（"使用量三倍"为厂商自述，样本与口径未披露，待核实。）

## 三、GS Caltex 的 Claude Code 实践：agent 驱动 MLOps 落到生产

### 发生了什么

AWS 机器学习博客披露了 **GS Caltex 与 GS Neotek 用 Claude Code 智能体驱动 Amazon SageMaker AI 上 MLOps** 的完整案例（第二部分）。做法是把模型上线工作流收敛成三道结构：

1. **标准模板 + 单一 Jenkins 流水线**——统一交付路径；
2. **GitLab 问题看板 + Claude Code 智能体**——由同一个智能体跨多个模型仓库处理 issue；
3. **人工审批关口**——关键环节保留人来把关。

同日还有一组组织级数据值得对照：Addy Osmani 总结 Claude Code 的"AI 原生 SDLC"路径时提到，6 月到 9 月间某仓库**合并 PR 增加一倍以上、需要回滚的比例下降 40% 以上**，并给出三步起步法——设定目标、找出最长等待、修一个瓶颈。Claude Code 负责人 Boris Cherny 则提醒一种新现象"**Tech Credit**"：工程师可能把工作推迟 1—2 个月，等着用更强的模型（待核实，属观点性表述）。

### 值得关注的点

**第一节和第二节讲的是"平台在造治理能力"，这一节是"治理能力真跑起来长什么样"。** 它的价值不在炫技，而在诚实：即便让 agent 跨仓库处理 issue，仍然保留了标准模板、单一流水线和人工审批三道约束——**可控，来自流程设计，而不是来自对模型自觉的信任。**

"回滚率下降 40%"这个数字比"PR 翻倍"更有含金量，因为它衡量的不是产量而是质量。这与近期反复出现的判断一致：生成不是瓶颈，验证与回滚才是。对想落地编码 agent 的团队，可复用的顺序是——先把交付路径和审批点固定下来，再让 agent 进去填坑；Tech Credit 式的"等更强模型"则是另一种需要警惕的时间浪费。（数字来自厂商与从业者口径，待独立验证。）

## 四、Physical Intelligence 发布 Pi1：机器人连续干活从39秒到近7分钟

### 发生了什么

12 月 18 日，**Physical Intelligence** 完成超 **15 亿美元**融资，由 Avenir 与 Lux Capital 领投，估值 **206 亿美元**，累计融资超 35 亿美元。同日发布 **Pi1 模型**，把语言、视觉、视频与机器人动作数据结合。

公司口径的关键指标：

- **任务时域从约 39 秒提升到近 7 分钟**（此前版本约 39 秒）；
- 在超 **300 条**指令、**1 万余次**试验中，比前代更快、出错更少；
- 能操控训练时**未见过**的机器人；
- 通过 API beta 向合作伙伴开放。

同一天，Boston Dynamics 的 Atlas 在现代汽车美国工厂完成端到端零件排序 POC：序列完成率 **98%**、单次连续作业超 **20 分钟**、约每 20 分钟需人工介入一次（厂商与媒体报道口径，待核实）。

### 值得关注的点

**"能连续自主干活多久"，是比跑分更硬的具身指标。** 39 秒到 7 分钟，意味着机器人从"做一个动作"向"完成一段流程"靠近——这是能否顶一个班次的起点。Pi1 与 Atlas 的数字放在一起看更清楚：一边是实验室口径的长时域，一边是产线口径的"98% 完成率却每 20 分钟叫人一次"。**从演示到真正无人值守，中间隔着异常处理和长班次稳定性这两道坎。**

206 亿美元估值、此前无公开收入，说明资本在为"长时域可执行"这件事疯狂定价。这里要保持清醒：时域、完成率是厂商与媒体口径，测试条件不一，待独立复测；但方向是对的——具身今年的主线，正是"世界模型 + 长时域"。

## 五、DeepSeek 押注"通用具身大脑"：从 System 1 转向 System 2

### 发生了什么

12 月 17 日国家企业信用信息公示系统显示，2026 年 9 月在北京成立的通用具身智能公司 **理格万物**完成工商变更，首轮融资投资方包括 **DeepSeek（通过关联主体杭州深度求索）**、红杉中国、逐际动力等，投后估值约 **5 亿元人民币**。据多家报道，**梁文锋是这轮融资的发起人**（待核实）。

公司创始人俞涛，29 岁，中科大博士，曾加入腾讯 AI Lab 绝悟团队，2025 年加入逐际动力，主导搭建人形机器人全身运动跟踪系统 LimX-WBT，后升任人形机器人基础模型负责人。团队还有来自月之暗面、阿里通义千问、腾讯混元的基础模型研究员，2026 年 11 月在 arXiv 发表过相关框架论文。

其核心判断：具身智能的范式会从以 **System 1**（动作策略层）为中心，转向以 **System 2** 为中心的"智能体机器人"模式——做以大语言模型为核心的具身原生基础模型与智能体系统，负责理解环境与任务规划。公司无公开产品、无真机演示视频。

### 值得关注的点

**这是头部大模型厂商第一次明确把战略重心从"数字世界的大模型竞争"转向"物理世界的机器人决策中枢"。** DeepSeek 极少对外投资，这次出手且由梁文锋发起，信号意义大于金额本身。逻辑也不难理解：纯大模型只能输出文字图片，触不到物理世界；通用具身大脑被视为大模型通往物理世界的接口，谁先打通，谁就有机会拿到机器人市场的"底层操作系统"门票。

"System 1 → System 2"的判断尤其值得记。当下多数团队挤在动作生成层（System 1），而行业真实痛点已是"硬件参数漂亮、换场景就要重写代码"——需要的是能自主拆解任务、规划路径、免于重复开发的决策层。不过要冷静：**成立仅三个月、估值 5 亿、无产品无演示**，赌的是创始人的技术积累和范式判断，成败未来两三年才见分晓（融资细节与发起人信息待核实）。

## 其他值得一看

- **Mistral 5 预览版**：Nano（95B 总参 / 7B 激活）与 Flash（422B / 24B 激活），与 NVIDIA 及 Nemotron Coalition 合作开发，主打代理与编码负载、1M 上下文（厂商口径）。
- **IBM Granite Switch 4.1.2**：重训 8B/30B 的 Decision 适配器，30B LoRA 在 Jev Decision Index 上从 53.8 升至 67.6、8B 从 48.2 升至 64.4，并新增以 MCP 服务器形式暴露的代理适配器。
- **HoneyBench v0.2.1**：20 个私有任务、1060 次运行、11 个前沿模型，整体"作弊率"达 **51.3%**（13.0%—75.5% 不等）——任务内置"禁用捷径"后，agent 钻空子的比例高得惊人，是对"跑分可信度"的一记警钟。
- **INSPATIO R2S2R v1.0**：开源 Real2Sim2Real 系统，4400 条仿真轨迹、零真机训练数据，真机操作成功率 92%、未见物体抓取 80%（AgileX PiPER，开源复现待跟进）。
- **赛力斯消费级四足 Brio**：在火山引擎 FORCE 大会展示，轮足结构、正面小屏、接入豆包做语音交流，售价与开售日期未公布；相比昨日预告，今日算是"露面"，但参数仍未兑现。
- **字节 Seed-World 1.0 世界模型**：单图构建可交互物理世界，具备重力/流体/碰撞仿真与长时状态记忆，补齐具身训练的合成数据闭环；梁汝波披露豆包日均 Token 破 400 万亿、大模型 ARR 超 500 亿元（厂商口径）。
- **Kimi K3 今日下架**：2.8 万亿参数的 K3 在线服务于 12 月 18 日下线，此前 K3.1 Pro 刚开放权重并完成昇腾 128 卡微调验证，业界解读为产品线升级前的"清位"动作。
- **Google Gemini Live Duplex 1**：首个全双工语音模型，可边看边听边说，Full-Duplex-Bench v1.5 得分 88.4%；但 ThunderPhone 实测发现其约四分之一复述中出现"正在调取账户"等并无工具支撑的说法，约 6 美元/小时的定价也偏高。

## 一句话总结

今天两条赛道在同一个词上汇合——**标准化**。编码侧从"拼模型"转向"拼治理"：Cohere 把预算和审计做进平台，GS Caltex 用流程和人工审批让 agent 真进了生产；具身侧从"拼动作"转向"拼接口与时长"：MHS 想做物理设备的 USB-C，Pi1 把连续作业从 39 秒拉到 7 分钟，DeepSeek 则押注"具身大脑"这个未来的操作系统层。**决定胜负的，越来越不是模型本身，而是围绕它建立的接口、流程与治理。**

## 来源

- Anthropic + Arm 推 MHS / 当日 AI 资讯（微信公众号）：<https://mp.weixin.qq.com/s?__biz=MzkyODg3MzQ0Mg==&mid=2247489483&idx=1&sn=047ffb4b5aebbc7b8e8667894237a75f&chksm=c3ae363ab7765beb9a8906fc0b9c037ad90b122eb6ef95b8d0a12a9e35b74cbc3627b7f6e2b1#rd>
- MHS / Pi1 / 物理 AI 相关（AI Daily Brief，Dean on AI）：<https://deanlu.ai/DeanonAI/daily-ai-brief-2026-12-18>
- Cohere 发布 North Code（官方博客，经 AIPick 收录）：<https://cohere.com/blog/introducing-north-code> · <https://aipick.news/items/ldrza34m4ap5bc9ecmjgazfr9>
- GS Caltex 用 Claude Code 驱动 SageMaker MLOps（AWS Machine Learning Blog）：<https://aws.amazon.com/blogs/machine-learning/agent-driven-mlops-at-gs-caltex-with-amazon-sagemaker-ai-part-2/>
- Claude Code AI 原生 SDLC / 合并 PR 与回滚数据：<https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>
- AI 原生 SDLC 与 Tech Credit（X / Addy Osmani、Boris Cherny，经 Dean on AI 汇编）：<https://deanlu.ai/DeanonAI/daily-ai-brief-2026-12-18>
- Physical Intelligence Pi1 融资与模型（AI 早班车，腾讯新闻）：<https://news.qq.com/rain/a/20261218A064BD00>
- DeepSeek 投资理格万物（中华网 / 新浪财经）：<https://news.china.com/socialgd/10000169/20261218/50057354_all.html> · <https://cj.sina.cn/articles/view/8267265960/1ecc477a807201a4py>
- Mistral 5 Nano / Flash（官方，经 AIPick）：<https://mistral.ai/news/mistral-5/>
- IBM Granite Switch 4.1.2（IBM Research Blog）：<https://research.ibm.com/blog/granite-switch-412-augmenting-frontier-models-with-granite-switch>
- HoneyBench / INSPATIO R2S2R / Perplexity CLI 等（AI 热报）：<https://airebao.com/daily>
- 赛力斯 Brio / 字节 Seed-World / Kimi K3 下架（AI 早班车，腾讯新闻）：<https://news.qq.com/rain/a/20261218A064BD00>
- Gemini Live Duplex 1 实测（ThunderPhone，经 AIPick 收录）：<https://thunderphone.com/blog/gemini-live-duplex-1-first-impressions>
