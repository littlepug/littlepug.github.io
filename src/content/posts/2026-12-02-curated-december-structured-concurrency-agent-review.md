---
title: 2026年12月2日技术精选：结构化并发定稿与 Agent 审阅层
date: 2026-12-02
categories: curated
tags: [curated, ai, java, spring, bigdata, tools]
keywords: 技术精选, JDK 28, JEP 543, 结构化并发, Structured Concurrency, jlink, 安全属性, Spring Boot 4.2, AMQP 1.0, Spring AI, Decision Models, ELK, Kafka, 日志管道, n8n nod, plannotator, Agent 审阅
excerpt: 十二月首周，Java 语言迎来里程碑：结构化并发 JEP 543 结束七轮预览正式定稿，JDK 28 顺手补上一个把安全默认值烘焙进运行时镜像的 jlink 插件。Spring Boot 4.2 的 AMQP 1.0 拆分是「不报错却悄悄改依赖」的暗坑，Spring AI 2.1 用 Decision Models 给 LLM 加护栏。大数据侧无重大发布，一篇 ELK + AI 日志管道实战补上工程细节。AI 生态里，n8n 的 nod 与 plannotator 把「先问再动手」做成了产品。
cover: /images/covers/curated-december-02-2026.svg
---

十二月的第一周，Java 侧憋了个大的：**结构化并发（JEP 543）结束七轮预览，正式定稿**，这是自虚拟线程转正后 Java 并发模型的又一次关键落子。AI 生态则继续往「给 Agent 上约束」的方向走——n8n 的 nod 让个人 Agent 每次动手前先问一句，plannotator 把「人工否决权」做成了浏览器里的审阅层。大数据组件（ES / Kafka）本周相对安静，没有新的官方大版本，我用一篇有真实工程细节的 ELK 日志管道实战来补这个方向。本期精选 **7 条**，每条附「是什么 / 为什么值得看 / 适合谁」。

## 代码小技巧

### 1. JDK 28：结构化并发（JEP 543）定稿，结束七轮预览

- **是什么**：`StructuredTaskScope` 在经历 JDK 21 到 27 共七轮预览后，于本周**正式定稿**纳入 Java 标准，成为并发编程的一等公民。核心 API 稳定为：`scope.fork()` 派生子任务、`scope.join()` 等待、`Subtask.get()` 读取结果，配合 `Joiner` 自定义策略（`onFork` / `onComplete` / `result` / `timeout`）。子任务自动继承 `ScopedValue` 绑定，并在 JSON 线程转储里显示在父线程之下。

```java
try (var scope = StructuredTaskScope.open(cf -> cf
        .withTimeout(Duration.ofSeconds(2)).withName("profile-page"))) {
    Subtask<String> user = scope.fork(() -> findUser());
    Subtask<Order> order = scope.fork(() -> fetchOrder());
    scope.join();
    return new Response(user.get(), order.get());
} catch (ExecutionException e) {
    return switch (e.getCause()) {
        case CancelledByTimeoutException _ -> handleTimeout();
        case IOException ioe -> handleIo(ioe);
        default -> throw e;
    };
}
```

- **为什么值得看**：这是一次「纯新增」的定稿——方法签名与 JDK 27 预览版一致，定稿提交只移除了 `@PreviewFeature` 注解、没改任何签名，所以团队只需删掉 `--enable-preview` 重新编译即可迁移。真正要留意的是两点：一是**早期预览（JDK 21~26）的写法不能直接搬**，`fork` 返回类型、构造函数、`join()` 签名都改过；二是子任务必须响应中断，否则 `close()` 会一直等子任务线程结束。另外官方刻意留白：多个子任务同时失败时，`join()` 并不保证报告哪一个异常（Alan Bateman 在审查期重写了 Javadoc，只承诺「异常必来自某个失败子任务」）。想先尝鲜又不想升 JDK 的，`velo/structured-concurrency` 已把 JEP 543 API 回移到了 JDK 25。

- **适合谁**：需要并发编排多路 IO / RPC、又厌倦 `CompletableFuture` 的线程泄漏与难排查的 Java 后端团队。

- **链接**：[InfoQ：JEP 543 在 JDK 28 中结束七轮预览，正式定稿结构化并发](https://www.infoq.cn/article/dsu2PlHW6JXNquGpJZNe) · [JDK 28 定稿结构化并发（繁体，含 Joiner 详解）](https://sammy.hk/jdk-28-structured-concurrency)

### 2. JDK 28：jlink 新增安全属性插件，把安全默认值烘焙进镜像

- **是什么**：JDK 28 给 `jlink` 加了一个新插件 `--security-properties=filename`。在构建自定义运行时镜像时，它会更新镜像内 `conf/security/java.security` 里的匹配 key，并追加新 key——让安全默认值在**链接期**就写死，而不是部署后再去补 patch。

```bash
# 构建最小镜像时，把 DNS 缓存 TTL 写进镜像的安全属性
jlink --module-path $JAVA_HOME/jmods --add-modules java.base \
      --security-properties=my-security.props --output custom-runtime
```

```properties
# my-security.props
networkaddress.cache.ttl=60
```

- **为什么值得看**：容器化场景下，很多团队靠 Dockerfile 里的 `sed` 或启动脚本去改 `java.security`，既脆弱又难审计。这个插件把「安全基线」前移到了构建产物本身。使用时有几个明确语义要记住：属性文件里的注释会被忽略；同一属性出现多次时**最后一个值生效**；`include` 语句会被原样放到生成配置末尾、且不要求被引用文件在构建期存在。两个失败模式要避开——原始 `java.security` 不能有重复属性或自带 `include`，否则 `jlink` 直接报错（跟踪号 JDK-8381580）。

- **适合谁**：在 CI 里构建加固版、极简运行时镜像（distroless / scratch）的团队。

- **链接**：[JDK 28 Adds a jlink Security Properties Plugin — JavaRubberDuck](https://javarubberduck.com/java/news-2026-11-28-java-jdk)

## 框架实践

### 3. Spring Boot 4.2：AMQP 1.0 拆分，RabbitMQ 老项目必须改依赖

- **是什么**：Spring Boot 4.2（11 月 19 日 GA）引入 OASIS 标准化的 **AMQP 1.0** 支持，代价是**把原来的 RabbitMQ starter 拆开了**。老模块 `spring-boot-amqp` 改名为 `spring-boot-rabbitmq`，包名从 `org.springframework.boot.amqp` 挪到 `org.springframework.boot.rabbitmq`。三个新 starter 分工如下：

```xml
<!-- 经典 RabbitMQ（AMQP 0-9-1），老项目改成这个 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-rabbitmq</artifactId>
</dependency>
<!-- RabbitMQ 的 AMQP 1.0 集成 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-amqp-rabbitmq</artifactId>
</dependency>
<!-- 通用 AMQP 1.0 broker（基于 Qpid ProtonJ2） -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

- **为什么值得看**：这是 4.2 里最容易被忽视的**静默破坏性变更**——不是编译报错，而是你继续用 `spring-boot-starter-amqp` 时，语义悄悄从「RabbitMQ 0-9-1」变成了「通用 AMQP 1.0」。经典 RabbitMQ 的 `spring.rabbitmq.*` 配置保持不变，但 AMQP 1.0 那套走新的 `spring.amqp.rabbitmq.*` 命名空间。两个坑记牢：**用户名密码无默认值**，不配就匿名认证；配了 SSL bundle 时默认端口会从 5672 变成 5671。升级 4.2 前，先把 AMQP starter、转发头（forwarded headers）、Paketo 镜像、RestTemplate/OTLP 这几处过一遍。

- **适合谁**：正在或计划从 4.1 升级到 4.2、且用到 RabbitMQ / AMQP 的团队。

- **链接**：[MM's Boot Notes — Spring Boot 4.2（AMQP 1.0 详解）](https://marconak-matej.github.io/posts/mm-s-boot-notes-spring-boot-4-2)

### 4. Spring AI 2.1：Decision Models，给 LLM 输出加确定性护栏

- **是什么**：Spring 官方博客 11 月 26 日发布 **Decision Models 指南**。它把大模型输出导向**预定义的决策结果**（是/否、分类、评分），配合「防护栏（Guardrails）」与「评估器（Judges）」两个抽象，让 AI 应用在安全校验、工单分类、答案可信度评估等场景拿到可预期的结构化结果。

- **为什么值得看**：裸调 LLM 做分类/审核，最大的痛是输出不稳定、无法拦截越界。Decision Models 的思路是**先定义结果空间，再让模型在空间内选**，而不是让模型自由发挥，从而把「AI 决策」纳入可测试、可审计的工程流程。同周官方还发了配套的「人工介入工具调用」能力：高风险工具调用（如转账）执行前会**暂停并保留会话状态，跨服务重启后仍可恢复**（park/resume），把 Human-in-the-Loop 做进了框架。两篇连起来看，正是「给 Agent 上护栏」的完整拼图。

- **适合谁**：用 Spring 栈接 LLM、需要把 AI 输出接入生产链路（审核、分类、审批）的团队。

- **链接**：[Spring AI 2.1 Decision Models（Guardrails & Judges）](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges) · [Spring AI 工具调用人工确认（park/resume）](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume)

## 大数据组件

### 5. ELK + AI 日志管道实战：从 Filebeat 减量到 ILM 分级归档

- **是什么**：本周大数据方向无重大官方发布（Elastic 9.6 与 Kafka 4.4 此前已报），这条用一篇有真实工程细节的实战文补位。它把传统「透传式」ELK 日志管道升级为「AI 增强解析式」：**源头减量**（Filebeat 三级过滤：路径白名单 + 噪音文件排除 + 多行堆栈合并）→ **削峰缓冲**（Kafka 主题 12 分区 + 7 天保留，分区数按「峰值吞吐量」而非「日志总量」规划）→ **解析自动生成**（LLM 产 Grok 规则 + 人工校验固化）→ **分级归档**（按高/中/低价值打 `aiops.tier` 标签，驱动差异化 ILM 策略）→ **增强旁路化**（主管道禁止同步外呼 AI，防止雪崩）。

- **为什么值得看**：三个踩坑案例的共同结论高度浓缩——**规模上来之后，「隔离」比「功能」更重要**：重正则与轻 JSON 分池、AI 分级旁路化、历史查询与实时写入隔离，全是隔离思想。这也是 ES/Kafka 调优里最容易被「加机器、加分区」绕过去的认知：先明确「允许丢多少、能忍多大延迟、故障时保数据还是保恢复」，再回头调参数，每个选择才有据可依。

- **适合谁**：日志量大、正在把 ELK/Kafka 管道从「能跑」做到「可控成本、可排障」的后端与运维团队。

- **链接**：[ELK + AI 日志管道实战：从采报到 AI 解析的完整工程细节 — 51CTO](https://blog.51cto.com/dickeryang/15124075)

## 工具推荐

### 6. n8n-io/nod：先问过你，才动手的个人 Agent

- **是什么**：工作流自动化厂商 n8n Labs 于 11 月 10 日以**研究预览**形式开源的本地个人 Agent（Apache-2.0）。它自带本机沙箱 Linux 工作区 + Chromium 浏览器，能登录那些没有正式集成接口的网站，去完成**追欠款、整理通话纪要、取消试用订阅**这类「要真的操作网页」的杂务。默认先跑在 macOS 14+ 桌面应用，Windows / Linux 是预览。

- **为什么值得看**：它把「Agent 动手前先确认」做成了产品底线：文件、记忆、已保存登录都留在本机；密码与信用卡由 Vault 在浏览器层注入、**不经过模型**；官方甚至明说「权限检查本身也是个模型，会判断错」，所以当你的指令没覆盖某个动作时，它会停下来问。注意两点：定时任务只在宿主机开机时跑（要常开得放 Mac mini / 服务器）；app 连接默认走 n8n 托管服务、基础使用数据默认分享，需在 Settings → Privacy & data 关掉。官方自报「98% 任务完成、678 次模拟运行零不安全动作」，**属自报数据，待核实**。

- **适合谁**：想用一个本地、可审的 Agent 处理重复办公事务（邮件、账单、表单）的开发者。

- **链接**：[n8n-io/nod — GitHub](https://github.com/n8n-io/nod) · [GitHub 趋势周报 Vol.44 详解](https://cyberq.tw/2026/11/29/github-trends-weekly-report-vol-44-skill)

### 7. backnotprop/plannotator：把「人工否决权」做成 Agent 审阅层

- **是什么**：本周 GitHub 热榜头名（连续第二周官方 #1，总星约 1.5 万）的本地浏览器审阅界面。它通过各 Agent 的 plugins / hooks / commands，直接挂进 **Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、Pi**（Inbox 还支持 Grok Bot、Muse、Hermes、OpenClaw 等个人助理）。Agent 提出计划、生成 HTML 或写完代码后，成果自动在浏览器打开，你标注、留言，再把结构化反馈一键回传；核准后 Agent 才继续。代码审查支持 Git / GitButler / Jujutsu / Perforce 以及 GitHub / GitLab 的 PR / MR。

- **为什么值得看**：当多个 Agent 并行产出时，真正稀缺的不是「再一个 Agent」，而是**一个统一的决策点**。plannotator 的价值在于把「谁批准了什么」落成书面记录——对需要证明「人工审过 AI 产出」的团队，这条记录就是合规的关键。隐私与供应链也做得规整：默认本地、无遥测，大内容分享用 AES-256-GCM 加密后上传、密钥留在 URL 片段；发行文件附 SHA256、SLSA 来源证明与 CycloneDX SBOM，发布前先跑 Grype 扫描（Apache-2.0 + MIT 双授权）。要提醒：它「整理审阅」不等于「验证正确性」，干净的 diff 也可能功能上是错的，**CI 才是最终裁判**。

- **适合谁**：已在用 AI 编码 Agent、想统一「人工把关」入口并留痕的团队。

- **链接**：[backnotprop/plannotator — GitHub](https://github.com/backnotprop/plannotator)

## 来源

- [JEP 543 在 JDK 28 中结束七轮预览，正式定稿结构化并发功能 — InfoQ](https://www.infoq.cn/article/dsu2PlHW6JXNquGpJZNe)
- [JDK 28 定稿结构化并发 — 森路歷程](https://sammy.hk/jdk-28-structured-concurrency)
- [JDK 28 Adds a jlink Security Properties Plugin — JavaRubberDuck](https://javarubberduck.com/java/news-2026-11-28-java-jdk)
- [MM's Boot Notes — Spring Boot 4.2](https://marconak-matej.github.io/posts/mm-s-boot-notes-spring-boot-4-2)
- [Spring AI 2.1 Decision Models（Guardrails & Judges）— Spring Blog](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges)
- [Spring AI 工具调用人工确认（park/resume）— Spring Blog](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume)
- [ELK + AI 日志管道实战 — 51CTO](https://blog.51cto.com/dickeryang/15124075)
- [n8n-io/nod — GitHub](https://github.com/n8n-io/nod)
- [backnotprop/plannotator — GitHub](https://github.com/backnotprop/plannotator)
- [GitHub 趨勢周報 Vol.44 — CyberQ 賽博客](https://cyberq.tw/2026/11/29/github-trends-weekly-report-vol-44-skill)

---

> 附注：本期大数据方向（Elasticsearch / Kafka）无新的官方大版本发布，故以一篇工程实践文承接该主题；`nod` 的基准数据为官方自报，已标注「待核实」。
