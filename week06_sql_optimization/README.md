# Week 06：MySQL 性能优化实践

## 学习时间

2026-04-28 ~ 2026-05-02

## 学习内容

- 聚合查询优化：汇总表、临时表、覆盖索引
- 关联查询优化：Join 算法、索引优化
- 分页查询优化：LIMIT 分页、游标分页、软删除
- 批量操作优化：批量插入、批量 API、LOAD DATA
- 数据库设计规范：三范式、订单主表与明细表

## 专题笔记

| 文档 | 说明 |
| --- | --- |
| [聚合查询优化](notes/聚合查询优化.md) | 汇总表、临时表、覆盖索引 |
| [关联查询优化](notes/关联查询优化.md) | Join 算法、索引优化、优化清单 |
| [分页查询优化总结](notes/分页查询优化总结.md) | LIMIT 分页、游标分页、软删除 |
| [批量操作优化总结](notes/批量操作优化总结.md) | 逐条插入与批量插入、LOAD DATA |
| [数据库设计规范](notes/数据库设计规范.md) | 三范式、订单表设计、字段规范 |

## 一、聚合查询优化

大表执行 `SUM`、`COUNT`、`GROUP BY` 时可能扫描大量数据。可根据场景使用汇总表、临时表或覆盖索引。

| 方案 | 原理 | 适用场景 |
| --- | --- | --- |
| **汇总表** | 提前计算并保存结果 | 固定维度的统计报表 |
| **临时表** | 分批处理，降低单次查询压力 | 一次性复杂查询 |
| **覆盖索引** | 索引包含查询所需字段 | 较简单的聚合查询 |

学习实验中的直接聚合耗时为 68.8 ms，汇总表查询小于 1 ms。该数据只代表当时的测试环境，不作为通用性能结论。

### 汇总表示例

```sql
CREATE TABLE order_stats (
    stat_date DATE PRIMARY KEY,
    order_count INT NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    update_time DATETIME NOT NULL
);

INSERT INTO order_stats (stat_date, order_count, total_amount, update_time)
SELECT
    DATE(create_time),
    COUNT(*),
    SUM(amount),
    NOW()
FROM `order`
WHERE create_time >= CURDATE() - INTERVAL 1 DAY
  AND create_time < CURDATE()
GROUP BY DATE(create_time)
ON DUPLICATE KEY UPDATE
    order_count = VALUES(order_count),
    total_amount = VALUES(total_amount),
    update_time = VALUES(update_time);
```

统计条件尽量写成时间范围，避免在索引列 `create_time` 上直接使用函数。

## 二、关联查询优化

### 常见 Join 算法

| 算法 | 原理 | 适用版本或场景 |
| --- | --- | --- |
| NLJ（嵌套循环连接） | 驱动表逐行到被驱动表查找匹配 | 有可用索引时常见 |
| BNL（块嵌套循环连接） | 将驱动表数据放入 join buffer 批量匹配 | 被驱动表缺少索引时 |
| Hash Join | 构建哈希表后探测匹配 | MySQL 8.0.18+，适用于等值连接等场景 |

### 优化清单

- 为被驱动表的关联字段建立合适索引。
- 让数据量较小、过滤后结果较少的表作为驱动表。
- 只查询需要的列，减少数据传输和回表。
- 使用 `EXPLAIN` 查看关联顺序、访问类型、扫描行数和 Extra。
- 关注关联字段的数据类型、字符集是否一致，避免隐式转换。

## 三、分页查询优化

| 对比项 | LIMIT 偏移分页 | 游标分页 |
| --- | --- | --- |
| 跳到指定页 | 支持 | 通常不支持 |
| 上一页 / 下一页 | 支持 | 支持 |
| 深度分页性能 | 偏移量越大，扫描和丢弃的数据越多 | 通常较稳定 |
| 基本原理 | `LIMIT offset, size` | `WHERE id > last_id LIMIT size` |

游标分页适合信息流等连续翻页场景，不适合直接跳转到任意页码。

```sql
-- 软删除标记
UPDATE user SET is_deleted = 1 WHERE id = 500;

-- 下一页：last_id 为上一页最后一条记录的 id
SELECT *
FROM user
WHERE is_deleted = 0
  AND id > ?
ORDER BY id
LIMIT 10;
```

| 场景 | 推荐方案 |
| --- | --- |
| 后台管理、数据量较小 | LIMIT 分页 |
| App 信息流 | 游标分页 |
| 订单、用户等需要保留历史数据的表 | 软删除 + 合适的查询条件 |
| 日志等超大数据集 | 限制最大页码或改用时间、游标查询 |

## 四、批量操作优化

学习实验中，逐条插入 1 万条数据耗时 18.04 秒，批量插入约 0.28 秒。差异主要来自网络往返、SQL 解析和事务提交次数；实际提升幅度取决于环境与批大小。

```sql
INSERT INTO user (name, age) VALUES
('user1', 1),
('user2', 2),
-- ...
('user10000', 10000);
```

| 优化策略 | 说明 | 优先级 |
| --- | --- | --- |
| 批量插入 | 一条 SQL 插入多行 | 高 |
| 控制批大小 | 可从每批 500～2000 行开始测试 | 高 |
| 合理控制事务 | 避免每条记录都提交一次，也避免事务过大 | 中 |
| 使用批量 API | 如 JdbcTemplate、MyBatis 批量执行 | 中 |
| LOAD DATA | 适合大规模数据导入 | 按场景使用 |

## 五、数据库设计规范

### 三范式

| 范式 | 要求 | 说明 |
| --- | --- | --- |
| 第一范式（1NF） | 列具有原子性 | 字段尽量不可再分 |
| 第二范式（2NF） | 非主键字段完全依赖主键 | 消除部分依赖 |
| 第三范式（3NF） | 非主键字段不传递依赖主键 | 消除传递依赖 |

实际业务中可以为查询性能适度反范式冗余，但需要明确数据一致性维护方案。

### 订单主表

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_no VARCHAR(32) NOT NULL,
    user_id BIGINT NOT NULL,
    pay_amount DECIMAL(10,2) NOT NULL,
    status TINYINT NOT NULL DEFAULT 0,
    create_time DATETIME NOT NULL,
    UNIQUE INDEX idx_order_no (order_no),
    INDEX idx_user_id (user_id)
);
```

### 订单明细表

```sql
CREATE TABLE order_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    product_price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    INDEX idx_order_id (order_id)
);
```

### 字段设计清单

| 规范 | 说明 |
| --- | --- |
| 主键 | 常用 BIGINT，并根据业务选择自增或分布式 ID |
| 金额 | 使用 DECIMAL，避免 DOUBLE 精度问题 |
| 状态 | 使用 TINYINT 或明确的枚举，并添加注释 |
| 时间 | 使用 DATETIME 或 TIMESTAMP，统一时区口径 |
| 手机号 | 使用 VARCHAR，避免整数前导零和长度问题 |
| 命名 | 小写加下划线，保持表名和字段名风格一致 |

## 六、面试速答

| 问题 | 答案 |
| --- | --- |
| 大表 COUNT 慢怎么办？ | 根据实时性要求选择汇总表、缓存或近似统计，并结合索引优化 |
| JOIN 慢怎么办？ | 检查被驱动表关联字段索引、驱动表选择、数据分布和执行计划 |
| LIMIT 深度分页为什么慢？ | 需要扫描并丢弃偏移量之前的大量记录 |
| 批量插入为什么快？ | 减少网络往返、SQL 解析和事务提交等开销 |
| 订单表怎么设计？ | 通常拆为订单主表和订单明细表，并为用户、订单号等建立合适索引 |
| 三范式是什么？ | 1NF 列不可分；2NF 消除部分依赖；3NF 消除传递依赖 |

## 算法练习

算法练习位于 [`leetcode/`](leetcode/)：全排列、子集、括号生成、组合、组合总和。
