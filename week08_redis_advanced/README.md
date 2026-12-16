# Week 08：Redis 进阶与秒杀系统

## 学习时间

2026-05-13 ~ 2026-05-19

## 本周概览

| 日期 | 学习内容 | 产出 |
| --- | --- | --- |
| 周一 | 缓存穿透、击穿、雪崩 | 三种场景的解决方案 |
| 周二 | Redis 分布式锁（Redisson） | 分布式锁示例 |
| 周三 | 缓存与数据库一致性 | 方案对比笔记 |
| 周四 | 秒杀系统实战 | 预热、限流、异步下单设计 |
| 周五 | 阶段复习 | 知识体系与复习笔记 |
| 周六至周日 | 模拟面试 | MySQL + Redis 面试题整理 |

## 专题笔记

- [缓存穿透、击穿、雪崩](notes/缓存穿透、击穿、雪崩.md)
- [Redis 分布式锁（Redisson）](<notes/Redis分布式锁（Redisson）.md>)
- [缓存 + 数据库一致性](<notes/缓存+数据库一致性.md>)
- [秒杀系统实战](notes/秒杀系统实战.md)
- [周五：阶段复习笔记](<notes/周五：阶段复习笔记.md>)
- [模拟面试题](notes/模拟面试题.md)

## 一、缓存三大问题

| 问题 | 原因 | 常见解决方案 |
| --- | --- | --- |
| **缓存穿透** | 查询数据库中也不存在的数据 | 布隆过滤器、缓存空值、参数校验 |
| **缓存击穿** | 某个热点 key 过期，大量请求同时回源 | 互斥重建、逻辑过期、热点数据预热 |
| **缓存雪崩** | 大量 key 同时过期或 Redis 故障 | 随机过期时间、多级缓存、限流降级、高可用 |

## 二、Redisson 分布式锁

| 特性 | 说明 |
| --- | --- |
| 可重入锁 | 同一线程可重复获取，通常使用 Hash 记录重入次数 |
| 看门狗 | 业务未执行完时自动续期，具体时间与配置有关 |
| 公平锁 | 按请求顺序获取锁 |
| 读写锁 | 读锁共享、写锁独占 |

使用分布式锁时仍需考虑锁超时、业务幂等、主从切换和锁释放边界，不能把它当作所有并发问题的唯一解决方案。

## 三、缓存一致性方案

| 方案 | 核心流程 | 适用场景 |
| --- | --- | --- |
| **Cache-Aside** | 先更新数据库，再删除缓存 | 常见业务缓存方案 |
| **延迟双删** | 删除缓存 → 更新数据库 → 延迟后再次删除 | 对一致性要求稍高、能接受额外复杂度的场景 |
| **双写 + MQ** | 更新数据库后通过消息异步更新或删除缓存 | 异步解耦、需要重试机制的场景 |
| **Canal** | 监听 binlog，异步更新缓存 | 低业务侵入、异构数据同步 |

任何方案都需要处理并发、失败重试和消息重复消费，无法只靠“删除缓存”保证强一致。

## 四、秒杀系统优化思路

| 优化点 | 实现思路 | 目标 |
| --- | --- | --- |
| 分段锁 | 按用户或商品维度拆成多把锁 | 降低锁竞争 |
| 锁外预检库存 | 先读取 Redis 库存 | 减少无效请求进入临界区 |
| 锁内只做必要操作 | 原子扣减库存、判断结果 | 缩短锁持有时间 |
| 防重复提交 | `SET NX EX` 等方式记录请求 | 减少重复下单 |
| 异步下单 | RocketMQ 等消息队列削峰 | 降低数据库瞬时压力 |
| 限流与降级 | 网关、接口和热点参数限流 | 保护核心服务 |

## 五、学习实验结果

原学习记录中的实验结果为：500 并发、300 件库存全部售出，未出现超卖；优化后平均响应时间和错误率明显下降。

这些数字依赖当时的机器、数据量、压测工具和实现方式，只用于记录实验过程，不代表通用生产性能。

## 六、代码示例

### 6.1 分段锁初始化

```java
private static final int SEGMENT_COUNT = 16;
private RLock[] segmentLocks;

@PostConstruct
public void init() {
    segmentLocks = new RLock[SEGMENT_COUNT];
    for (int i = 0; i < SEGMENT_COUNT; i++) {
        segmentLocks[i] = redissonClient.getLock("lock:product:segment:" + i);
    }
}

int segmentId = (int) (userId % SEGMENT_COUNT);
RLock lock = segmentLocks[segmentId];
```

### 6.2 防重复提交

```java
private boolean checkUserToken(Long userId, Long productId) {
    String tokenKey = "seckill:token:" + userId + ":" + productId;
    Boolean success = redisTemplate.opsForValue()
        .setIfAbsent(tokenKey, "1", 10, TimeUnit.SECONDS);
    return Boolean.TRUE.equals(success);
}
```

### 6.3 原子扣减 Redis 库存

```java
Long newStock = redisTemplate.opsForValue()
    .decrement("product:stock:" + productId);
if (newStock < 0) {
    redisTemplate.opsForValue().increment("product:stock:" + productId);
    return "已售罄";
}
```

上述示例只演示核心片段。完整实现还需要处理库存预热、数据库最终扣减、订单幂等、消息重复消费和失败补偿。

## 七、面试速答

| 问题 | 答案 |
| --- | --- |
| 缓存穿透怎么解决？ | 布隆过滤器、缓存空值、合法参数校验 |
| 缓存击穿怎么解决？ | 互斥重建、逻辑过期、热点预热 |
| 缓存雪崩怎么解决？ | 随机过期时间、多级缓存、限流降级和高可用 |
| Redisson 锁有哪些特点？ | 可重入、看门狗续期，并支持公平锁、读写锁等 |
| 如何防止超卖？ | Redis 原子预扣与数据库条件更新 / 乐观锁结合，并保证幂等 |
| 分段锁的作用？ | 将热点锁拆成多把，降低竞争并提高并发度 |
| Cache-Aside 是什么？ | 读时回填缓存，写时更新数据库并删除缓存 |
| Canal 是什么？ | 解析数据库 binlog，用于异步数据同步 |

## 八、完成确认

| 模块 | 状态 |
| --- | --- |
| 缓存穿透、击穿、雪崩 | ✅ |
| Redis 分布式锁（Redisson） | ✅ |
| 缓存与数据库一致性 | ✅ |
| 秒杀系统实战 | ✅ |
| 阶段复习笔记 | ✅ |
| 模拟面试题 | ✅ |
