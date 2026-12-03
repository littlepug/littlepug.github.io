---
title: 2026年12月3日技术精选：JDK 28 特性冻结与 Agent 技能库
date: 2026-12-03
categories: curated
tags: [curated, ai, java, spring, bigdata, tools]
keywords: 技术精选, JDK 28, Rampdown, 特性冻结, Java Records, Jackson, 虚拟线程, Elasticsearch, ES|QL, Kafka 4.4, 分层存储, Agent Skills, Stitch, Chrome DevTools MCP
excerpt: 十二月首周进入下半场，Java 侧迎来关键节点：JDK 28 今日（12/3）进入特性冻结，功能版图基本定盘，GA 定档明年 3 月。一篇 Java Records + Jackson 实操文把「紧凑构造器归一化、关闭静默强转、round-trip 测试」串成可抄代码。大数据侧，ES 9.6 用 ES|QL 直方图分桶戳破 p95 盲区，一篇 Kafka 4.4 深度指南把 10 月 CVE 与调优要点整理成对账清单。AI 生态里，Google Labs 的 stitch-skills 与 Chrome DevTools MCP 把「设计系统落地」与「真实调试」交给 Agent。
cover: /images/covers/curated-december-03-2026.svg
---

十二月第一周的后半段，Java 侧迎来一个值得标记的时间点：**JDK 28 于今日（12/3）正式进入 Rampdown Phase One（特性冻结）**，这意味着功能版图基本定盘、不会再纳入新的 JEP。AI 生态则继续往「把专业能力交给 Agent」的方向走——Google Labs 的 stitch-skills 让编码助手直接操作设计系统，Chrome DevTools MCP 让 Agent 用真实浏览器证据排错，而不是靠猜。大数据侧没有新的官方大版本，我用 ES 9.6 的一个实用新特性 + 一篇 Kafka 4.4 生产深度指南来承接。本期精选 **7 条**，每条附「是什么 / 为什么值得看 / 适合谁」。

## 代码小技巧

### 1. JDK 28 今日进入特性冻结（Rampdown Phase One）

- **是什么**：按照 OpenJDK 官方项目页的时间表，JDK 28 于 **2026 年 12 月 3 日**进入 Rampdown Phase One（特性冻结），此后不再纳入新的 JEP，转入缺陷收敛阶段，**General Availability 定档 2027 年 3 月 9 日**。冻结前最后一版早期访问构建 Build 26 已于 11 月 30 日放出。定盘后的特性版图里，最值得提前摸清的是这几项：结构化并发（JEP 543，本周刚定稿）、值对象（JEP 401 Value Objects，预览）、Simple JSON API（JEP 540，孵化）、ZGC 提速（JEP 545）与 ZGC 自适应堆（JEP 546）。

```bash
# 冻结后各 EA 构建仍会陆续放出，尝鲜可用官方构建
# 确认当前 EA 版本（JDK 28）
java -version   # 输出形如 openjdk 28-ea ...
```

- **为什么值得看**：特性冻结是一道分水岭——**现在开始评估，比 GA 那天再慌着升要划算得多**。语言层面的 API 形态已基本锁定，团队可以放心地基于 Build 26+ 做兼容性验证、跑一遍依赖（尤其 AOT / 反射 / agent 相关）的冒烟。要提醒的是：值对象（JEP 401）与 Simple JSON API（JEP 540）都还是预览/孵化态，**API 仍有微调空间**，别在生产直接踩，先在隔离环境验证。

- **适合谁**：负责 JDK 升级路线规划的技术负责人，以及想提前熟悉 JDK 28 语言特性的后端工程师。

- **链接**：[OpenJDK — JDK 28 Early-Access Builds（含 Schedule & Features）](https://jdk.java.net/28/)

### 2. Java Records + Jackson：Null 安全、Schema 演进与 round-trip 测试

- **是什么**：一篇把 `record` 与 Jackson 结合做「契约式序列化」的实操文（dev.to），三个技巧可以直接抄：① 在 `record` 的**紧凑构造器**里做 null 归一化，让下游代码彻底不用判空；② 关闭 Jackson 的**静默类型强转**，让 `{"id": 42}` 这种数字不会悄悄变成字符串 `"42"`；③ 用 jqwik 的 **property-based test** 做序列化 round-trip 测试，守住反序列化不变量。

```java
@JsonInclude(JsonInclude.Include.NON_ABSENT)
@JsonIgnoreProperties(ignoreUnknown = true)
public record Profile(String id, Optional<String> headline, List<String> skills) {
    public Profile {
        Objects.requireNonNull(id, "id");
        headline = headline == null ? Optional.empty() : headline;   // 归一化 Optional
        skills = skills == null ? List.of() : List.copyOf(skills);    // 归一化集合
    }
}

// 关闭静默强转：数字不能自动塞进字符串字段
ObjectMapper strict = new ObjectMapper().registerModule(new Jdk8Module());
strict.coercionConfigFor(LogicalType.Textual)
      .setCoercion(CoercionInputShape.Integer, CoercionAction.Fail)
      .setCoercion(CoercionInputShape.Float, CoercionAction.Fail);
```

- **为什么值得看**：多数 Java 团队把 DTO 当「无脑 getter/setter 的 POJO」，恰恰在反序列化边界埋下静默 bug——类型被悄悄强转、未知枚举抛异常、新字段没默认值就崩老客户端。这篇把「紧凑构造器」和「强转配置」两个平时各说各话的话题串起来，还补上了 **Schema 演进**的正确姿势：字段**只增不改**、新字段带默认值、枚举留 `READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE` 兜底。注意 Records 配合 `Optional` 字段需要注册 `jackson-datatype-jdk8` 模块（`Jdk8Module`），否则序列化行为不对。

- **适合谁**：用 Jackson + record 做 API/DTO、吃过「数字被静默转字符串」「未知枚举抛异常」的亏的后端工程师。

- **链接**：[Java Records and Jackson: Null Safety, Schema Evolution, and Round-Trip Tests — dev.to](https://dev.to/imshubh/java-records-and-jackson-null-safety-schema-evolution-and-round-trip-tests-jph)

## 框架实践

### 3. Spring Boot 虚拟线程实战：吞吐提升 3 倍，但瓶颈会搬家

- **是什么**：一篇 Spring Boot 虚拟线程实战文（CSDN），结论落在「吞吐提升 3 倍」之外更关键的一句话：**瓶颈不会消失，只会搬家**。开启只需一行 `spring.threads.virtual.enabled: true`，业务代码不动；但它只对 **IO 密集**任务有效，CPU 密集是误区。闸门（平台线程池）拆掉后，压力会直接转嫁给数据库和下游，必须自己加限流。

```properties
# application.properties：一行开启虚拟线程
spring.threads.virtual.enabled=true
```

```java
// 虚拟线程下，需要保留隔离的场景用信号量手动限流（示意）
Semaphore limiter = new Semaphore(50);   // 保护下游承载上限
limiter.acquire();
try {
    orderService.checkStock(itemId);
} finally {
    limiter.release();
}
```

- **为什么值得看**：虚拟线程不是新特性，但绝大多数文章只写到「一行开启、吞吐翻倍」就结束了。这篇的增量在于**开启之后**：连接池大小、ThreadLocal 用量、下游承载能力是上线前必查三项；`synchronized` 在早期 JDK 会把虚拟线程钉（pin）在载体线程上，需对照 JEP 491 确认自己的 JDK 是否已修复。适合那些已经开了虚拟线程、却反过来把数据库/第三方打满的团队复盘。

- **适合谁**：已启用或准备启用虚拟线程、又担心「把压力转嫁给下游」的 Spring Boot 团队。

- **链接**：[Spring Boot 虚拟线程实战：吞吐提升 3 倍 — CSDN](https://blog.csdn.net/scy799327210/article/details/167224769)

## 大数据组件

### 4. Elasticsearch 9.6：ES|QL 直方图分桶，戳破 p95 的盲区

- **是什么**：Elastic 官方 Search Labs 新文介绍 ES 9.6 的一个实用增强——ES|QL 的 `BUCKET` 现在支持直方图字段，新增 `COUNT(histogram, bucket)` 签名，能把整个延迟**分布**摊开看，而不是只给一个被压扁的百分位数字。p95 只能告诉你「5% 请求慢于 2.5s」，却看不到其余 95% 的形状：是单峰还是多峰？长尾来自哪个接口？

```esql
-- 三行 ES|QL 把延迟分布画成柱状图，并按路由拆分
FROM metrics-generic.otel-default
| STATS COUNT(http.server.request.duration, 100) BY http.route
```

- **为什么值得看**：性能排障里，percentile 是「把分布压扁成单点」，会掩盖多峰和长尾——而长尾往往指向某个具体接口。把直方图按维度拆开，就能直接锁定「慢在哪」。这是可观测性上很实用的一招，且对 OTel 指数直方图原生支持。兼容矩阵要记清：`exponential_histogram` 原生支持、`TDigest` 可在最小/最大质心间返回 0 计数的空桶、legacy histogram 需先 cast 成 `tdigest` 或 `exponential_histogram`。

- **适合谁**：用 ES/OTel 做可观测性、被「p95 正常但用户仍投诉慢」困扰的 SRE 与后端团队。

- **链接**：[Your p95 hides 95% of requests; ES|QL histogram charts don't — Elastic Search Labs](https://www.elastic.co/search-labs/blog/esql-histogram-latency-distribution-heatmap)

### 5. Kafka 4.4 生产深度指南：一份能当 checklist 用的对账清单

- **是什么**：一篇面向 Kafka 4.4 的超长生产实战指南（中英双语），系统过了一遍生产最容易踩的坑：持久性（`acks` / `min.insync.replicas`）、顺序性（key 分区 + 单分区内有序）、消费者组（rebalance 与保留窗口）、**分层存储**（KIP-405）、恰好一次（三要件 + `read_uncommitted` 默认值陷阱）、Connect（offset 语义 + `config.storage.replication.factor=-1` 的坑）、Streams（`state.dir` 只是 changelog 缓存 + KAFKA-20616 RocksDB 内存泄漏）、安全基线（TLS / SCRAM+JWKS / 最小权限 ACL）。

```properties
# 分层存储（KIP-405）：broker 级 + topic 级开关
remote.log.storage.system.enable=true   # broker 级
remote.storage.enable=true              # topic 级
local.retention.ms=86400000             # 数据在本地磁盘保留多久，冷段才搬去对象存储
```

- **为什么值得看**：它把 10 月那批 CVE（含 CVE-2026-110985 JWT 签名绕过、CVE-2026-114349 解压内存放大）和对应修复版本（4.2.2 / 4.3.2 / 4.4.0）、以及**「仅升级不够」的缓解措施**（如 `max.decompressed.message.bytes` 要设上限）都整理进了对应章节。比零散的调优参数文更有体系，升级前可以当对账清单逐条过。

- **适合谁**：运维 Kafka 4.x 集群、或准备从老版本升级、需要一份「上线前对账清单」的团队。

- **链接**：[Kafka in Production — A Deep Dive for Kafka 4.4（英文）](https://whereq.github.io/blog/Kafka-Production-Deep-Dive) · [Kafka 生产实战 —— 面向 Kafka 4.4 的深度指南（中文）](https://whereq.github.io/blog/Kafka-Production-Deep-Dive-CN)

## 工具推荐

### 6. google-labs-code/stitch-skills：把设计系统交给 Agent 的技能库

- **是什么**：Google Labs 官方维护的 Agent Skills 库（Apache-2.0），本周增长约 +2.6k star、累计约 1.5 万（第三方榜单口径，**以仓库为准**）。它把 Google Stitch（设计系统 / 前端工作流工具）的能力封装成遵循「Agent Skills 开放标准」的技能，让 Antigravity、Gemini CLI、Claude Code、Cursor 等 coding agent 直接操作 Stitch：从现有网站提取设计令牌、把前端代码转成 Stitch 设计、把 Stitch 屏幕转成带设计令牌的 React 组件、生成演示视频等，分 `stitch-design` / `stitch-build` / `stitch-utilities` 三组，需先配 Stitch MCP server。

```bash
# Claude Code 下批量安装（设计类技能相互依赖，建议整组装）
npx plugins add google-labs-code/stitch-skills --scope project --target claude-code
# 或按需安装单个技能
npx skills add google-labs-code/stitch-skills
```

- **为什么值得看**：这是「Agent 技能标准化」趋势的又一个官方样本——技能不再是散装 prompt，而是走开放标准、跨 agent 复用的组件。对前端团队尤其实用：让 agent 直接读懂并落设计系统，是「设计 → 代码」链条的关键一环。要留意 README 的边界声明：**这不是 Google 官方支持的产品，也不适用 Google 漏洞奖励计划**，用前心里有数。

- **适合谁**：用 Stitch 做界面设计、想让 coding agent 把设计稿落成代码的前端/全栈团队；关注 Agent Skills 生态演进的开发者。

- **链接**：[google-labs-code/stitch-skills — GitHub](https://github.com/google-labs-code/stitch-skills) · [Stitch MCP Setup 官方文档](https://stitch.withgoogle.com/docs/mcp/setup)

### 7. ChromeDevTools/chrome-devtools-mcp：给 Agent 装上一双「真实的眼和手」

- **是什么**：Chrome DevTools 官方团队维护的 MCP server（Apache-2.0），累计约 6 万 star（第三方口径，**以仓库为准**）。它把 Chrome DevTools 的底层能力封装成 MCP 工具交给 coding agent——性能 trace、网络请求、console（带 source map 的堆栈）、计算样式、堆快照，让 Agent 从**真实浏览器实例**拿证据，而不是靠截图猜。本周（12/2）发 **v1.15.0**，新增 agents plugin marketplace 与 Codex plugin manifest；上一版 v1.14（11/24）则补了 service worker 可见性、computed styles、live errors 等「证据维度」。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

- **为什么值得看**：官方两周连发两个版本，迭代快且方向清晰——把「调试证据」越做越全，直击前端/全栈 AI 编程的最大断层：「agent 改完代码，却看不到真实渲染」。两个隐私开关要记：性能工具默认会把 trace URL 发给 Google CrUX API 取真实用户数据（`--no-performance-crux` 关），使用统计默认开启（`--no-usage-statistics` 关）。另外它会把浏览器内容暴露给 MCP 客户端，**别在存有敏感登录态的浏览器实例上跑**。

- **适合谁**：用 Claude Code / Cursor / Copilot 做前端或全栈开发、受够了「agent 改完代码却看不到真实渲染」的开发者。

- **链接**：[ChromeDevTools/chrome-devtools-mcp — GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp) · [chrome-devtools-mcp v1.15.0 Release Notes](https://newreleases.io/project/github/ChromeDevTools/chrome-devtools-mcp/release/chrome-devtools-mcp-v1.15.0)

## 来源

- [OpenJDK — JDK 28 Early-Access Builds](https://jdk.java.net/28/)
- [Java Records and Jackson: Null Safety, Schema Evolution, and Round-Trip Tests — dev.to](https://dev.to/imshubh/java-records-and-jackson-null-safety-schema-evolution-and-round-trip-tests-jph)
- [Spring Boot 虚拟线程实战：吞吐提升 3 倍 — CSDN](https://blog.csdn.net/scy799327210/article/details/167224769)
- [Your p95 hides 95% of requests; ES|QL histogram charts don't — Elastic Search Labs](https://www.elastic.co/search-labs/blog/esql-histogram-latency-distribution-heatmap)
- [Kafka in Production — A Deep Dive for Kafka 4.4 — WhereQ](https://whereq.github.io/blog/Kafka-Production-Deep-Dive)
- [Kafka 生产实战 —— 面向 Kafka 4.4 的深度指南 — WhereQ（中文）](https://whereq.github.io/blog/Kafka-Production-Deep-Dive-CN)
- [google-labs-code/stitch-skills — GitHub](https://github.com/google-labs-code/stitch-skills)
- [Stitch MCP Setup — Google](https://stitch.withgoogle.com/docs/mcp/setup)
- [ChromeDevTools/chrome-devtools-mcp — GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [chrome-devtools-mcp v1.15.0 Release Notes — NewReleases](https://newreleases.io/project/github/ChromeDevTools/chrome-devtools-mcp/release/chrome-devtools-mcp-v1.15.0)

---

> 附注：本期大数据方向（Elasticsearch / Kafka）无新的官方大版本发布，故以 ES 9.6 的一个新特性 + 一篇 Kafka 4.4 生产深度指南承接；stitch-skills 与 chrome-devtools-mcp 的 star 数为第三方榜单口径、Spring Boot 虚拟线程文中的「3 倍」为作者实测，均已标注「以仓库 / 原文为准」。
