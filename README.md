# AI Agent Fullstack

个人学习与实践仓库，记录 Java 后端、数据库、缓存、Spring 以及算法练习的笔记和代码。

> 仓库名沿用最初的「6 个月 AI Agent + 全栈学习计划」。当前已上传内容以 Java 后端基础为主，AI Agent 与全栈实战内容会在后续学习中继续补充。

## 周次导航

| 周次 | 主题 | 主要内容 | 入口 |
| --- | --- | --- | --- |
| Week 01 | JVM 与类加载 | 内存结构、对象分配、GC、类加载、链表与数组练习 | [README](week01_jvm/README.md) |
| Week 02 | Java 并发编程 | 线程、synchronized、volatile、CAS、AQS、并发练习 | [README](week02_concurrency/README.md) |
| Week 03 | 线程池与并发进阶 | 阻塞队列、线程池、拒绝策略、CompletableFuture、ThreadLocal | [README](week03_thread_pool/README.md) |
| Week 04 | 并发综合实战与阶段测验 | 生产者—消费者、BlockingQueue、线程池、优雅停止、JMeter 压测、JVM/并发面试题 | [README](week04_concurrency_practice/README.md) |
| Week 05 | MySQL 索引与优化 | B+ 树、聚簇索引、最左前缀、索引失效、EXPLAIN | [README](week05_mysql_indexes/README.md) |
| Week 06 | SQL 优化实践 | 聚合、关联、分页、批量操作、数据库设计 | [README](week06_sql_optimization/README.md) |
| Week 07 | Redis 基础 | 数据类型、过期与淘汰、持久化、主从与哨兵、Lua | [README](week07_redis_basics/README.md) |
| Week 08 | Redis 进阶 | 缓存问题、分布式锁、缓存一致性、秒杀设计 | [README](week08_redis_advanced/README.md) |
| Week 09 | Spring 核心进阶 | 启动流程、自动配置、条件注解、Bean 生命周期、事件机制 | [README](week09_spring_core/README.md) |
| Week 10 | Spring Security 与 JWT | 认证授权、JWT、GitHub OAuth2、手机号验证码登录 | [README](week10_spring_security_jwt/README.md) |

## 目录约定

从 2026-12 起，周目录统一使用 `weekNN_主题` 命名，不足两位数的周次补零，保证在 GitHub 上按时间顺序排列。

```text
weekNN_topic/
├── README.md       # 本周总结与知识点速查
├── notes/          # 专题笔记
├── code/           # 实验或示例代码（如有）
├── leetcode/       # 算法练习（如有）
├── reports/        # 测验、压测报告与截图（如有）
└── diagrams/       # 思维导图、架构图源文件（如有）
```

历史目录中的 `lettcode`、`leet_code`、`LeetCode`、`Leetcode` 已统一为 `leetcode`。部分早期算法练习保留 `.txt` 或单个汇总文件的原始形式。

## 使用方式

1. 从对应周次的 `README.md` 开始，了解本周知识框架。
2. 进入 `notes/` 阅读专题细节。
3. 结合 `code/` 和 `leetcode/` 中的练习代码动手验证。

> 笔记中的性能数据和压测结论来自当时的学习实验，受数据量、机器和配置影响，仅供参考；实际优化请以自己环境的 `EXPLAIN`、压测和监控结果为准。
