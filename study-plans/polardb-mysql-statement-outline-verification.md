# PolarDB MySQL Statement Outline 验证记录

在测试实例上，三条查询均验证了 Statement Outline 可以在原始 SQL 无 Hint 的情况下改变执行计划。验证以 `EXPLAIN` 的计划结构和规则 ID 为依据，未测量执行耗时或跨版本稳定性。

| 测试对象 | 基线 | 注册 Outline 后 | 结论 |
|---|---|---|---|
| `mysql.help_topic` | `p → h` | `h → p`，`using_outline=4`，`HIT=1`，`OVERFLOW=0` | 连接顺序改变 |
| `performance_schema.threads` | Hash Join | Nested Loop Join，`using_outline=3`，`HIT=2`，`OVERFLOW=0` | 连接算法改变 |
| `information_schema.TABLES` | 外层 `p → i` | 外层 `i → p`，`using_outline=4` | 外层连接顺序改变 |
| `sys.schema_table_statistics` | 外层 `s → p` | 仍为 `s → p`，`HIT=2`，`OVERFLOW=0` | 规则命中，计划变更尚未证实 |

规则 ID 来自各轮独立测试。Information Schema 用例的 `i` 是读取系统视图的派生表，验证范围为外层连接。

## 环境准备

在测试库创建三行对照表。若复测时同一 SQL 已有 Outline，先确认并删除对应的旧测试规则，再采集基线。

```sql
CREATE DATABASE polardb_feature_poc;
USE polardb_feature_poc;
CREATE TABLE ccl_probe (id INT PRIMARY KEY);
INSERT INTO ccl_probe VALUES (1), (2), (3);
```

## 1. 系统表

```sql
EXPLAIN FORMAT=JSON
SELECT h.help_topic_id, p.id
FROM mysql.help_topic AS h CROSS JOIN ccl_probe AS p;

CALL dbms_outln.add_optimizer_outline(
  'polardb_feature_poc',
  '/*+ JOIN_ORDER(h, p) */',
  'SELECT h.help_topic_id, p.id FROM mysql.help_topic AS h CROSS JOIN ccl_probe AS p'
);

EXPLAIN FORMAT=JSON
SELECT h.help_topic_id, p.id
FROM mysql.help_topic AS h CROSS JOIN ccl_probe AS p;
```

## 2. Performance Schema

```sql
EXPLAIN FORMAT=JSON
SELECT t.THREAD_ID, p.id
FROM performance_schema.threads AS t CROSS JOIN ccl_probe AS p;

EXPLAIN FORMAT=JSON
SELECT /*+ NO_BNL(p) */ t.THREAD_ID, p.id
FROM performance_schema.threads AS t CROSS JOIN ccl_probe AS p;

CALL dbms_outln.add_optimizer_outline(
  'polardb_feature_poc',
  '/*+ NO_BNL(p) */',
  'SELECT t.THREAD_ID, p.id FROM performance_schema.threads AS t CROSS JOIN ccl_probe AS p'
);

EXPLAIN FORMAT=JSON
SELECT t.THREAD_ID, p.id
FROM performance_schema.threads AS t CROSS JOIN ccl_probe AS p;

EXPLAIN FORMAT=TREE
SELECT t.THREAD_ID, p.id
FROM performance_schema.threads AS t CROSS JOIN ccl_probe AS p;
```

早期的 `JOIN_ORDER(t, p)` 试验命中规则，连接顺序和基线一致。改用 `NO_BNL(p)` 后，显式 Hint 和 Outline 均消除了 Hash Join，TREE 输出确认了 Nested Loop Join。

## 3. Information Schema

```sql
EXPLAIN FORMAT=JSON
SELECT i.TABLE_NAME, p.id
FROM (SELECT TABLE_NAME FROM information_schema.TABLES LIMIT 100) AS i
CROSS JOIN ccl_probe AS p;

EXPLAIN FORMAT=JSON
SELECT /*+ JOIN_ORDER(i, p) */ i.TABLE_NAME, p.id
FROM (SELECT TABLE_NAME FROM information_schema.TABLES LIMIT 100) AS i
CROSS JOIN ccl_probe AS p;

CALL dbms_outln.add_optimizer_outline(
  'polardb_feature_poc',
  '/*+ JOIN_ORDER(i, p) */',
  'SELECT i.TABLE_NAME, p.id FROM (SELECT TABLE_NAME FROM information_schema.TABLES LIMIT 100) AS i CROSS JOIN ccl_probe AS p'
);

EXPLAIN FORMAT=JSON
SELECT i.TABLE_NAME, p.id
FROM (SELECT TABLE_NAME FROM information_schema.TABLES LIMIT 100) AS i
CROSS JOIN ccl_probe AS p;
```

## 4. sys 系统视图

以下是规则命中用例。基线和注入 Hint 后均为 `s → p`。

```sql
EXPLAIN FORMAT=JSON
SELECT s.table_name, p.id
FROM sys.schema_table_statistics AS s CROSS JOIN ccl_probe AS p;

CALL dbms_outln.add_optimizer_outline(
  'polardb_feature_poc',
  '/*+ JOIN_ORDER(s, p) */',
  'SELECT s.table_name, p.id FROM sys.schema_table_statistics AS s CROSS JOIN ccl_probe AS p'
);

CALL dbms_outln.preview_outline(
  'polardb_feature_poc',
  'SELECT s.table_name, p.id FROM sys.schema_table_statistics AS s CROSS JOIN ccl_probe AS p'
);

EXPLAIN FORMAT=JSON
SELECT s.table_name, p.id
FROM sys.schema_table_statistics AS s CROSS JOIN ccl_probe AS p;
```

## 查看和清理规则

用 `CALL dbms_outln.show_outline();` 核对规则 ID、`HIT` 和 `OVERFLOW`。测试结束后，使用 `CALL dbms_outln.del_outline(规则ID);` 逐条删除本轮创建的规则。

[阿里云 PolarDB Statement Outline 文档](https://www.alibabacloud.com/help/zh/polardb/polardb-for-mysql/user-guide/statement-outline)
