---
title: 2026年12月15日技术精选：后量子TLS与Spring Agent
date: 2026-12-15
categories: curated
tags: [curated, ai, java, spring, bigdata, tools]
keywords: 技术精选, Elasticsearch 9.6, 后量子TLS, X25519MLKEM768, ML-KEM, JDK 28, Spring AI Agent, stream-source, 虚拟线程, Datadog, Java 21, OpenUI, 生成式UI, Kafka 4.4
excerpt: 十二月中旬，一条暗线悄然贯通：后量子 TLS 从「可选」走向「默认」。Elasticsearch 9.6 于 12/7 正式 GA，默认启用 X25519MLKEM768 混合后量子密钥交换；JDK 28 则新增非混合 ML-KEM 组。Spring 侧，Spring AI Agent 与 stream-source 两个实验项目落地，为 2027 年 Spring AI 3.0 定下「类型安全 Agent + 虚拟线程流式」基调。Datadog 报告显示 Java 21 已反超 17、尾延迟降至约 1/4。
cover: /images/covers/curated-december-15-2026.svg
---

十二月中旬，一条看似独立的新闻串起了一个共同主题：**「后量子 TLS」正式从实验室走进默认配置**。Elasticsearch 9.6 于 12/7 正式 GA，默认对 REST 与节点间流量启用混合后量子密钥交换；JDK 28 则在最新 EA 构建里新增了非混合的 ML-KEM 组。Spring 侧本周有两件大事：Spring AI Agent 与 stream-source 两个实验项目落地，等于提前剧透了 2027 年 Spring AI 3.0 的编程模型——「类型安全的 Agent + 虚拟线程友好的流式」。此外 Datadog 的《State of Java 2026》给了后端团队一份硬核的升级理由。本期精选 **7 条**，每条附「是什么 / 为什么值得看 / 适合谁」。

## 大数据与安全

### 1. Elasticsearch 9.6 正式 GA：后量子 TLS 默认开启

- **是什么**：Elasticsearch 9.6.0 于 **2026 年 12 月 7 日**发布正式版（自托管版现已可下载）。最值得后端关注的一个变化是：9.6 在 **REST 与节点间（node-to-node mTLS）的 TLS 1.3 连接上，默认启用混合后量子密钥交换 `X25519MLKEM768`**，且**无需任何配置**。其内置的 OpenJDK 27 把经典 X25519 与 NIST 标准化的后量子算法 ML-KEM-768 组合成混合密钥，只要至少一方不被破解就仍然安全，专门对抗「现在截获、将来解密」（Harvest Now, Decrypt Later）的攻击。8.19.22 / 9.4.8 / 9.5.5 补丁也已捆绑 JDK 27 并默认启用混合交换。

```bash
# 无需配置：9.6 默认协商 X25519MLKEM768（对端支持时），老客户端静默回退 x25519
# 混合 ClientHello 超过 1500 字节 MTU，会拆成两个 TCP 段一起发出，握手不增加往返
```

- **为什么值得看**：量子计算机一旦实用化，今天记录的密文就可能在未来被批量解密。这套机制把「密钥交换」换成混合式，而证书与签名仍走经典算法，属于**低风险的默认增强**——升级本身不增加握手往返，老客户端也能静默回退。对存有敏感数据的搜索/日志集群，「默认抗 HNDL」是实打实的合规加分项。要留意的边界：这只是密钥交换的升级，不改变 TLS 证书体系，也**不替代**对传输数据的端到端加密策略。

- **适合谁**：运维 Elasticsearch 集群、关注合规与数据长期机密性的后端 / SRE 团队。

- **链接**：[Harvest now, decrypt never: Post-quantum TLS is on by default in Elasticsearch — Elastic Search Labs](https://www.elastic.co/search-labs/blog/post-quantum-tls-key-exchange-elasticsearch) · [中文解读 — 稀土掘金](https://juejin.cn/post/7717945752312692763) · [Elasticsearch 下载页（9.6.0，2026-12-07）](https://elastic.co/downloads/elasticsearch)

### 2. Kafka 4.4：streams 静态成员的性能回归修复

- **是什么**：Kafka 4.4 分支本周（12/3、12/11）合入了两个消费者组稳定性修复，会随后续 4.4.x 补丁落地。其一 **KAFKA-21707**（Confluent Matthias J. Sax）：4.4.0 不再派发 warm-up 任务，但在默认 `group.streams.num.warmup.replicas=2` 下，**每个 streams 心跳仍会跑一遍 O(members) 的 refiner 脚手架**（即使是无操作的 no-op refiner，也会检查中间分配的 active task 数并缓存副本），造成稳定心跳下的性能回归；修复后 no-op refiner 场景直接把中间分配等同于目标分配，不再 refine/check/cache。其二 **KAFKA-21220 / KAFKA-20516**：动态消费者以 `REMAIN_IN_GROUP` 关闭时，若 poll 超时过期，会触发非法的 `LEAVING → PREPARE_LEAVING` 状态迁移，导致 close future 永远不完成。

- **为什么值得看**：这是「升级到 4.4 之后才发现」的典型隐蔽回归——**静态成员 + Kafka Streams** 的组合在 4.4 里心跳存在 O(members) 的隐性开销，成员越多越明显；`REMAIN_IN_GROUP` 关闭挂起则会让消费线程卡死。如果你已经上 4.4 且大量用 Streams，这两条值得在下一个补丁发布时优先核对。需要留意：修复仍在 4.4 分支、尚未进入已发布版本，**当前没有可直接下载的修复版**，属于「待落地」状态。

- **适合谁**：跑 Kafka 4.4 + Kafka Streams / 静态成员、关注消费者组稳定性的团队。

- **链接**：[KAFKA-21707 修复提交 — Apache mail-archive](https://lists.apache.org/thread.html/9vh7olbgh638x127564m1dt9mx3zxh88) · [KAFKA-21220/KAFKA-20516 修复提交 — Apache mail-archive](https://lists.apache.org/thread.html/mng5mcjbpjwkwbz3qmznzl9w31wdxz02)

## 代码小技巧

### 3. JDK 28 EA Build 27：新增后量子 ML-KEM 组 + 线程转储改进

- **是什么**：JDK 28 早期访问版 Release Notes 于 **2026-12-11** 更新到 Build 27，有两个值得记住的点。① 新增三个 TLS 1.3 组 **MLKEM512 / MLKEM768 / MLKEM1024**——这是**非混合**的后量子组，**默认不启用**，需要显式开启；② 线程转储改进（Build 26 起）：`jcmd Thread.dump_to_file` 与 `HotSpotDiagnosticMXBean.dumpThreads` 现在会为每个线程条目带上 `java.lang.Thread` 对象的 identity 字符串（更容易把一次 `Thread.join` 对应到目标线程），并且被 `StructuredTaskScope.join` 挂起的线程会把 `parkBlocker` 设为该 scope（定位并发任务树更容易）。

```bash
# 显式启用 JDK 28 的非混合后量子 TLS 组（默认关闭，会整体替换默认组列表）
java -Djdk.tls.namedGroups=MLKEM768 -jar app.jar

# 或程序内设置
# sslParameters.setNamedGroups(List.of("MLKEM768"));

# 线程转储增强：jcmd Thread.dump_to_file 已带 Thread 对象 identity + StructuredTaskScope parkBlocker
jcmd <pid> Thread.dump_to_file -format=json dump.json
```

- **为什么值得看**：JDK 28 的特性已在 12/3 冻结，但 EA 构建仍在持续迭代，这些是**冻结后新增的运行时细节**，会直接影响后续升级评估。注意区分：JDK 27 的 `X25519MLKEM768` 是**混合且默认开启**，JDK 28 新增的 `MLKEM768` 是**非混合且默认关闭**——两者不能混为一谈；用 `jdk.tls.namedGroups` 时它会**完整替换**默认组列表，需要按优先级把想提供的组全部列出来，否则可能意外丢组。线程转储那两条是排查结构化并发卡死时的实用改进。

- **适合谁**：提前做 JDK 28 兼容性验证、或深挖结构化并发排障的后端工程师。

- **链接**：[JDK 28 Early-Access Release Notes — OpenJDK](https://jdk.java.net/28/release-notes)

### 4. stream-source：用阻塞式代码写流式，虚拟线程友好

- **是什么**：Spring 团队（Rossen Stoyanchev）本周在 This Week in Spring 里正式介绍了 **stream-source**——一个小型流式库，让流式数据**读起来像普通阻塞代码**，天然适配虚拟线程。核心类型是 `Source`，消费者在一个循环里用 `receiveNext` / `next` 拉取数据，生产者通常继承 `AbstractSource`；`Exchange` / `SourceTask` 让生产者与消费者跑在不同线程上。它以 **Java 17 为基线、在 Java 21+ 默认用虚拟线程**，提供与 Reactive Streams 的双向适配器，并带实验性的 RestClient SSE 支持。当前 **0.8.0**，1.0 GA 计划 2027 年 5 月。

```java
// 拉取式 Source 循环（示意）：阻塞语义 + 虚拟线程，避免响应式算子链
try (Source<String> source = service.stream(request)) {
    while (true) {
        String next = source.receiveNext();   // 阻塞等待下一条，虚拟线程下不占用平台线程
        if (next == null) break;              // 流结束
        onToken(next);
    }
}
```

- **为什么值得看**：这是 Spring 对「Java 流式编程到底该不该绑死 Project Reactor」给出的答案——**用命令式 + 虚拟线程替代响应式回调**，对不熟悉 Reactor 的后端团队更友好，背压通过 `Exchange`/`SourceTask` 模型处理。它把 JEP 444（虚拟线程）、JEP 491（无 pinning 同步）、JEP 543（结构化并发）三件套当作支撑，直接服务 SSE、LLM token 流式与 MCP 响应。Spring AI 3.0 与 MCP Java SDK 都计划在它之上构建，Spring Framework 7.2（2027/11）跟进——**这是 Spring 流式技术路线的风向标**。当前仍是实验版，别上生产，但值得先摸 API。

- **适合谁**：在做 LLM token 流式、SSE、MCP 响应，或想摆脱 Reactor 心智负担的 Spring 后端团队。

- **链接**：[This Week in Spring — December 8th, 2026（含官方 release 链接）](https://spring.io/blog/2026/12/08/this-week-in-spring-december-8th-2026) · [Spring Office Hours S5E32 — stream-source 讨论](https://springofficehours.io/episodes/s5e32-discover-spring-ai-agent-with-sebastien-deleuze)

## 框架与 Agent 生态

### 5. Spring AI Agent：类型安全的 JVM Agent 框架

- **是什么**：Spring 与 JetBrains 联手推出实验项目 **Spring AI Agent**（孵化于 `spring-projects-experimental/spring-ai-agent`，0.8.0，Apache-2.0）。核心是类型化的 `Agent<I, O>` 接口，输入输出用 Java `record` 或 Kotlin data class 表达，而不是把流程全交给字符串 prompt。内置实现包括：`ChatClientAgent`（基于 Spring AI ChatClient）、`ModelGraphAgent` / `GraphAgent`（图编排，每个节点可单独测试）、`A2ARemoteAgent`（经 A2A 协议调用远端 Agent）、`SessionFeature` / `CheckpointFeature`（会话状态与崩溃/人工审批后可从检查点恢复）。计划 **2027 年 5 月随 Spring AI 3.0 合并进主干**；JetBrains 的 Koog 则停止新增功能，其核心设计被吸收进来。

```java
// 类型化 Agent：输入输出是 record，而非散装 prompt（示意）
public record RefundRequest(String orderId, String reason) {}
public record RefundDecision(boolean approved, String note) {}

Agent<RefundRequest, RefundDecision> agent = GraphAgent.<RefundRequest, RefundDecision>builder()
        .addNode("validate", step -> /* 校验订单 */)
        .addNode("decide",  step -> /* 产出决策 */)
        .build();

RefundDecision decision = agent.call(new RefundRequest("ORD-42", "重复下单"));
```

- **为什么值得看**：对 JVM 后端来说，这是「多步工具调用 + 人工审批 + 崩溃恢复」第一次有了**类型安全、可单元测试**的标准形状——每个图节点能隔离测试，状态能持久化、能从中间恢复。相比自己搓 Agent 循环，这大大降低了可预测性与可测试性成本。要注意：目前是**实验项目、API 可能再变**，官方建议先反馈 GitHub issue、别在生产依赖，等 3.0 合并再看。对 Spring 团队，这也是「Agents 成为 Spring 一等组件」的第一张图景。

- **适合谁**：想在 Spring 生态里做可靠、可测试 AI Agent 的 Java/Kotlin 后端团队。

- **链接**：[Spring AI Agent for Java and Kotlin — JetBrains 官方博客（中文）](https://blog.jetbrains.com/zh-hans/kotlin/2026/12/spring-ai-agent-for-java-and-kotlin-the-next-step-in-the-jetbrains-spring-partnership) · [This Week in Spring — December 8th, 2026](https://spring.io/blog/2026/12/08/this-week-in-spring-december-8th-2026)

### 6. OpenUI：生成式 UI 的开放标准

- **是什么**：`thesysdev/openui`（TypeScript，MIT）自我定位为「生成式 UI 的开放标准」，本周登上 GitHub Trending 周榜，一周涨约 **6,157** 星、累计约 **2.3 万**（第三方口径，**以仓库为准**）。核心是自创的流式优先语言 **OpenUI Lang**：模型不再吐笨重 JSON，而是输出紧凑的 UI 描述，渲染器**边收 token 边画**；官方称比 JSON 省最多 67% token（**项目方自述，暂无第三方基准，待核实**）。链路是「定义组件库 → 依库自动生成系统提示 → 模型输出 OpenUI Lang → 渐进渲染」，模型能产出什么界面被组件库严格框定。为 React / Vue / Svelte / Angular / SwiftUI / Jetpack Compose 提供第一方运行时，另有 channels 包把同样输出编译成 Slack / Teams / Discord / Telegram / WhatsApp 的原生交互卡片；12/9 发 `@openuidev/server` 0.8.0。

- **为什么值得看**：它要解决的是 AI 助手开发者最烦的一件事——「问上季度销量，希望模型直接给图表，结果回你一段文字」。把「文字回复 → 可交互界面」这一步抽象成流式优先、组件约束的标准，既省 token 又提升可控性。对做 AI 客服、内部数据助手、Slack 机器人等场景的前后端团队尤其有吸引力。可控性的来源是**组件库决定可生成范围**，比「祈祷模型别乱来」强得多。token 节省比例与跨端一致性仍建议自行实测。

- **适合谁**：做 AI 助手 / 聊天产品，想把模型输出变成可点击图表、表单、卡片的前端与全栈团队。

- **链接**：[thesysdev/openui — GitHub](https://github.com/thesysdev/openui) · [OpenUI 是什么：生成式 UI 开放标准 — AI 邮报](https://www.aiposthub.com/openui-generative-ui-open-standard-guide-20261210)

## 数据洞察

### 7. Datadog《State of Java 2026》：Java 21 反超 17，尾延迟降至约 1/4

- **是什么**：Datadog 基于其可观测平台**数十万生产 Java 服务的真实遥测**（Continuous Profiler + JFR 采 JVM 版本 / GC / 容器限制，APM 采 p99，SCA 扫 Maven 依赖）发布《State of Java 2026》，数据快照取 2026 年 6 月 15 日。关键结论：版本分布 **Java 8 占 7%、11 占 9%、17 占 31%、21 占 40%、25 占 9%**——Java 21 首次反超 17 成为生产主流，80% 服务已在 17+；超 80% 服务跑在容器里。最硬的一条是**尾延迟**：p99 从 Java 8 的 230ms → 11 的 145ms → 17 的 83ms → 21 的 64ms，8 到 21 降到约 1/4，主因是 GC（Parallel 整堆停顿 → G1 分代迭代）。报告还显示约 28% 的服务 GC 选型不当（**第三方解读口径，以原文为准**），以及 Spring 使用占比超 75%。

```text
p99 平均尾延迟（Datadog 观测，越新越低）
Java 8   230 ms
Java 11  145 ms
Java 17   83 ms
Java 21   64 ms
```

- **为什么值得看**：这可能是近期最「能直接拿来当升级论据」的一份报告——它不是问卷自报，而是**真实生产负载**，规避了各家调查口径打架的问题。给团队三个可落地动作：① 用 p99 尾延迟作为「要不要升 LTS」的量化依据（8→21 约 1/4）；② 自查 GC 是否选型不当（很多服务仍用默认收集器、且为极低流量做容量配置）；③ 借「新版补丁更及时」推动规范化补丁节奏。注意边界：样本只代表「买了 Datadog」的组织，存在选择偏差，不能外推成整个 Java 世界。

- **适合谁**：要做 JDK 升级决策的技术负责人、架构师，以及想用数据说服团队「升级值得」的 SRE。

- **链接**：[Datadog Java 生态现状报告 — InfoQ 中文](https://www.infoq.cn/article/y5zV9xbHKlKOfXdvNqOa) · [Java 21 已占 40%，AI 依赖暴涨 — 稀土掘金](https://juejin.cn/post/7717186317902020643)

## 来源

- [Post-quantum TLS is on by default in Elasticsearch — Elastic Search Labs](https://www.elastic.co/search-labs/blog/post-quantum-tls-key-exchange-elasticsearch)
- [现在截获，永远无法解密：Elasticsearch 默认启用后量子 TLS — 稀土掘金](https://juejin.cn/post/7717945752312692763)
- [Elasticsearch 9.6.0 下载页 — Elastic](https://elastic.co/downloads/elasticsearch)
- [KAFKA-21707：修复 streams 组静态成员 bug 与性能回归 — Apache mail-archive](https://lists.apache.org/thread.html/9vh7olbgh638x127564m1dt9mx3zxh88)
- [KAFKA-21220 / KAFKA-20516：修复动态成员 REMAIN_IN_GROUP 关闭行为 — Apache mail-archive](https://lists.apache.org/thread.html/mng5mcjbpjwkwbz3qmznzl9w31wdxz02)
- [JDK 28 Early-Access Release Notes — OpenJDK](https://jdk.java.net/28/release-notes)
- [This Week in Spring — December 8th, 2026 — Spring](https://spring.io/blog/2026/12/08/this-week-in-spring-december-8th-2026)
- [Spring AI Agent for Java and Kotlin — JetBrains 官方博客](https://blog.jetbrains.com/zh-hans/kotlin/2026/12/spring-ai-agent-for-java-and-kotlin-the-next-step-in-the-jetbrains-spring-partnership)
- [Discover Spring AI Agent with Sébastien Deleuze — Spring Office Hours](https://springofficehours.io/episodes/s5e32-discover-spring-ai-agent-with-sebastien-deleuze)
- [thesysdev/openui — GitHub](https://github.com/thesysdev/openui)
- [OpenUI 是什么：生成式 UI 开放标准 — AI 邮报](https://www.aiposthub.com/openui-generative-ui-open-standard-guide-20261210)
- [Datadog Java 生态现状报告 — InfoQ 中文](https://www.infoq.cn/article/y5zV9xbHKlKOfXdvNqOa)
- [Java 21 已占 40%，AI 依赖暴涨 3 倍 — 稀土掘金](https://juejin.cn/post/7717186317902020643)

---

> 附注：本期「后量子 TLS」在 Elasticsearch 9.6 与 JDK 28 中同时出现，但机制不同——ES 用的是 JDK 27 的混合组 `X25519MLKEM768`（默认开启），JDK 28 新增的是非混合 `MLKEM512/768/1024`（默认关闭），正文已区分。OpenUI 的「67% token 节省」为项目方自述、Datadog「28% 服务 GC 选型不当」为第三方解读口径，均标注「以原文/仓库为准」。Spring AI Agent 与 stream-source 均为实验项目，API 可能再变，不建议生产依赖。Kafka 两项修复尚未进入已发布补丁版本，属「待落地」。
