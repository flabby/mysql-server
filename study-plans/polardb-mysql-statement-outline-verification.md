# PolarDB MySQL Statement Outline 验证记录

在测试实例上，三条查询均验证了 Statement Outline 可以在原始 SQL 无 Hint 的情况下改变执行计划。验证以 `EXPLAIN` 的计划结构和规则 ID 为依据，未测量执行耗时或跨版本稳定性。

| 测试对象 | 基线 | 注册 Outline 后 | 结论 |
|---|---|---|---|
| `mysql.help_topic` | `p → h` | `h → p`，`using_outline=4`，`HIT=1`，`OVERFLOW=0` | 连接顺序改变 |
| `performance_schema.threads` | Hash Join | Nested Loop Join，`using_outline=3`，`HIT=2`，`OVERFLOW=0` | 连接算法改变 |
| `information_schema.TABLES` | 外层 `p → i` | 外层 `i → p`，`using_outline=4` | 外层连接顺序改变 |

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

### 原始输出

<details>
<summary>基线 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "279.59"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 3,
          "filtered": "100.00",
          "using_index": true,
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.30",
            "prefix_cost": "0.55",
            "data_read_per_join": "24"
          },
          "used_columns": [
            "id"
          ]
        }
      },
      {
        "table": {
          "table_name": "h",
          "access_type": "index",
          "key": "name",
          "used_key_parts": [
            "name"
          ],
          "key_length": "192",
          "rows_examined_per_scan": 633,
          "rows_produced_per_join": 1899,
          "filtered": "100.00",
          "using_index": true,
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "89.14",
            "eval_cost": "189.90",
            "prefix_cost": "279.59",
            "data_read_per_join": "430K"
          },
          "used_columns": [
            "help_topic_id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>Outline 生效后 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "342.59"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "h",
          "access_type": "index",
          "key": "name",
          "used_key_parts": [
            "name"
          ],
          "key_length": "192",
          "rows_examined_per_scan": 633,
          "rows_produced_per_join": 633,
          "filtered": "100.00",
          "using_outline": "4",
          "using_index": true,
          "cost_info": {
            "read_cost": "89.14",
            "eval_cost": "63.30",
            "prefix_cost": "152.44",
            "data_read_per_join": "143K"
          },
          "used_columns": [
            "help_topic_id"
          ]
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 1899,
          "filtered": "100.00",
          "using_index": true,
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "189.90",
            "prefix_cost": "342.59",
            "data_read_per_join": "14K"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>SHOW_OUTLINE 规则统计</summary>

```text
| ID   | SCHEMA              | DIGEST                                                           | TYPE      | SCOPE | POS  | HINT                    | HIT  | OVERFLOW | DIGEST_TEXT                                                                                                |
+------+---------------------+------------------------------------------------------------------+-----------+-------+------+-------------------------+------+----------+------------------------------------------------------------------------------------------------------------+
|    4 | polardb_feature_poc | 06405ab87a6000ab44780988533dd1bb45669d1870640b3b40b387b90a5ea175 | OPTIMIZER |       |    1 | /*+ JOIN_ORDER(h, p) */ |    1 |        0 | SELECT `h` . `help_topic_id` , `p` . `id` FROM `mysql` . `help_topic` AS `h` CROSS JOIN `ccl_probe` AS `p` |
```

</details>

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

### 原始输出

<details>
<summary>基线 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "0.50"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "t",
          "access_type": "ALL",
          "rows_examined_per_scan": 0,
          "rows_produced_per_join": 0,
          "filtered": "0.00",
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.00",
            "prefix_cost": "0.25",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "THREAD_ID"
          ]
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 0,
          "filtered": "100.00",
          "using_index": true,
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.00",
            "prefix_cost": "0.50",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>显式 Hint EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "0.25"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "t",
          "access_type": "ALL",
          "rows_examined_per_scan": 0,
          "rows_produced_per_join": 0,
          "filtered": "0.00",
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.00",
            "prefix_cost": "0.25",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "THREAD_ID"
          ]
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 0,
          "filtered": "100.00",
          "using_index": true,
          "cost_info": {
            "read_cost": "0.00",
            "eval_cost": "0.00",
            "prefix_cost": "0.25",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>Outline 生效后 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "0.25"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "t",
          "access_type": "ALL",
          "rows_examined_per_scan": 0,
          "rows_produced_per_join": 0,
          "filtered": "0.00",
          "using_outline": "3",
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.00",
            "prefix_cost": "0.25",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "THREAD_ID"
          ]
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 0,
          "filtered": "100.00",
          "using_index": true,
          "cost_info": {
            "read_cost": "0.00",
            "eval_cost": "0.00",
            "prefix_cost": "0.25",
            "data_read_per_join": "0"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>Outline 生效后 EXPLAIN FORMAT=TREE</summary>

```text
-> Nested loop inner join  (cost=0.25 rows=0)
    -> Table scan on t  (cost=0.25 rows=0)
    -> Index scan on p using PRIMARY  (cost=0.30 rows=3)
```

</details>

<details>
<summary>SHOW_OUTLINE 规则统计</summary>

```text
| ID   | SCHEMA              | DIGEST                                                           | TYPE      | SCOPE | POS  | HINT             | HIT  | OVERFLOW | DIGEST_TEXT                                                                                                      |
+------+---------------------+------------------------------------------------------------------+-----------+-------+------+------------------+------+----------+------------------------------------------------------------------------------------------------------------------+
|    3 | polardb_feature_poc | 982a25f6ffc158941dffab4fe18c6fd9b4f72dc4cbfeb5dd0b232794b5660008 | OPTIMIZER |       |    1 | /*+ NO_BNL(p) */ |    2 |        0 | SELECT `t` . `THREAD_ID` , `p` . `id` FROM `performance_schema` . `threads` AS `t` CROSS JOIN `ccl_probe` AS `p` |
```

</details>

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

### 原始输出

<details>
<summary>基线 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "34.30"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 3,
          "filtered": "100.00",
          "using_index": true,
          "cost_info": {
            "read_cost": "0.25",
            "eval_cost": "0.30",
            "prefix_cost": "0.55",
            "data_read_per_join": "24"
          },
          "used_columns": [
            "id"
          ]
        }
      },
      {
        "table": {
          "table_name": "i",
          "access_type": "ALL",
          "rows_examined_per_scan": 100,
          "rows_produced_per_join": 300,
          "filtered": "100.00",
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "3.75",
            "eval_cost": "30.00",
            "prefix_cost": "34.30",
            "data_read_per_join": "58K"
          },
          "used_columns": [
            "TABLE_NAME"
          ],
          "materialized_from_subquery": {
            "using_temporary_table": true,
            "dependent": false,
            "cacheable": true,
            "query_block": {
              "select_id": 2,
              "cost_info": {
                "query_cost": "366.64"
              },
              "nested_loop": [
                {
                  "table": {
                    "table_name": "cat",
                    "access_type": "index",
                    "possible_keys": [
                      "PRIMARY"
                    ],
                    "key": "name",
                    "used_key_parts": [
                      "name"
                    ],
                    "key_length": "194",
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 1,
                    "filtered": "100.00",
                    "using_index": true,
                    "cost_info": {
                      "read_cost": "0.25",
                      "eval_cost": "0.10",
                      "prefix_cost": "0.35",
                      "data_read_per_join": "224"
                    },
                    "used_columns": [
                      "id"
                    ]
                  }
                },
                {
                  "table": {
                    "table_name": "tbl",
                    "access_type": "ALL",
                    "possible_keys": [
                      "schema_id"
                    ],
                    "rows_examined_per_scan": 716,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "using_join_buffer": "hash join",
                    "cost_info": {
                      "read_cost": "44.09",
                      "eval_cost": "71.60",
                      "prefix_cost": "116.04",
                      "data_read_per_join": "21M"
                    },
                    "used_columns": [
                      "schema_id",
                      "name",
                      "hidden"
                    ],
                    "attached_condition": "(0 <> is_visible_dd_object(`mysql`.`tbl`.`hidden`))"
                  }
                },
                {
                  "table": {
                    "table_name": "sch",
                    "access_type": "eq_ref",
                    "possible_keys": [
                      "PRIMARY",
                      "catalog_id"
                    ],
                    "key": "PRIMARY",
                    "used_key_parts": [
                      "id"
                    ],
                    "key_length": "8",
                    "ref": [
                      "mysql.tbl.schema_id"
                    ],
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "cost_info": {
                      "read_cost": "179.00",
                      "eval_cost": "71.60",
                      "prefix_cost": "366.64",
                      "data_read_per_join": "179K"
                    },
                    "used_columns": [
                      "id",
                      "catalog_id",
                      "name"
                    ],
                    "attached_condition": "((`mysql`.`sch`.`catalog_id` = `mysql`.`cat`.`id`) and (0 <> can_access_table(`mysql`.`sch`.`name`,`mysql`.`tbl`.`name`)))"
                  }
                }
              ]
            }
          }
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>显式 Hint EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "44.02"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "i",
          "access_type": "ALL",
          "rows_examined_per_scan": 100,
          "rows_produced_per_join": 100,
          "filtered": "100.00",
          "cost_info": {
            "read_cost": "3.75",
            "eval_cost": "10.00",
            "prefix_cost": "13.75",
            "data_read_per_join": "19K"
          },
          "used_columns": [
            "TABLE_NAME"
          ],
          "materialized_from_subquery": {
            "using_temporary_table": true,
            "dependent": false,
            "cacheable": true,
            "query_block": {
              "select_id": 2,
              "cost_info": {
                "query_cost": "366.64"
              },
              "nested_loop": [
                {
                  "table": {
                    "table_name": "cat",
                    "access_type": "index",
                    "possible_keys": [
                      "PRIMARY"
                    ],
                    "key": "name",
                    "used_key_parts": [
                      "name"
                    ],
                    "key_length": "194",
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 1,
                    "filtered": "100.00",
                    "using_index": true,
                    "cost_info": {
                      "read_cost": "0.25",
                      "eval_cost": "0.10",
                      "prefix_cost": "0.35",
                      "data_read_per_join": "224"
                    },
                    "used_columns": [
                      "id"
                    ]
                  }
                },
                {
                  "table": {
                    "table_name": "tbl",
                    "access_type": "ALL",
                    "possible_keys": [
                      "schema_id"
                    ],
                    "rows_examined_per_scan": 716,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "using_join_buffer": "hash join",
                    "cost_info": {
                      "read_cost": "44.09",
                      "eval_cost": "71.60",
                      "prefix_cost": "116.04",
                      "data_read_per_join": "21M"
                    },
                    "used_columns": [
                      "schema_id",
                      "name",
                      "hidden"
                    ],
                    "attached_condition": "(0 <> is_visible_dd_object(`mysql`.`tbl`.`hidden`))"
                  }
                },
                {
                  "table": {
                    "table_name": "sch",
                    "access_type": "eq_ref",
                    "possible_keys": [
                      "PRIMARY",
                      "catalog_id"
                    ],
                    "key": "PRIMARY",
                    "used_key_parts": [
                      "id"
                    ],
                    "key_length": "8",
                    "ref": [
                      "mysql.tbl.schema_id"
                    ],
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "cost_info": {
                      "read_cost": "179.00",
                      "eval_cost": "71.60",
                      "prefix_cost": "366.64",
                      "data_read_per_join": "179K"
                    },
                    "used_columns": [
                      "id",
                      "catalog_id",
                      "name"
                    ],
                    "attached_condition": "((`mysql`.`sch`.`catalog_id` = `mysql`.`cat`.`id`) and (0 <> can_access_table(`mysql`.`sch`.`name`,`mysql`.`tbl`.`name`)))"
                  }
                }
              ]
            }
          }
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 300,
          "filtered": "100.00",
          "using_index": true,
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "0.27",
            "eval_cost": "30.00",
            "prefix_cost": "44.02",
            "data_read_per_join": "2K"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>Outline 生效后 EXPLAIN FORMAT=JSON</summary>

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": {
      "query_cost": "44.02"
    },
    "nested_loop": [
      {
        "table": {
          "table_name": "i",
          "access_type": "ALL",
          "rows_examined_per_scan": 100,
          "rows_produced_per_join": 100,
          "filtered": "100.00",
          "using_outline": "4",
          "cost_info": {
            "read_cost": "3.75",
            "eval_cost": "10.00",
            "prefix_cost": "13.75",
            "data_read_per_join": "19K"
          },
          "used_columns": [
            "TABLE_NAME"
          ],
          "materialized_from_subquery": {
            "using_temporary_table": true,
            "dependent": false,
            "cacheable": true,
            "query_block": {
              "select_id": 2,
              "cost_info": {
                "query_cost": "366.64"
              },
              "nested_loop": [
                {
                  "table": {
                    "table_name": "cat",
                    "access_type": "index",
                    "possible_keys": [
                      "PRIMARY"
                    ],
                    "key": "name",
                    "used_key_parts": [
                      "name"
                    ],
                    "key_length": "194",
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 1,
                    "filtered": "100.00",
                    "using_index": true,
                    "cost_info": {
                      "read_cost": "0.25",
                      "eval_cost": "0.10",
                      "prefix_cost": "0.35",
                      "data_read_per_join": "224"
                    },
                    "used_columns": [
                      "id"
                    ]
                  }
                },
                {
                  "table": {
                    "table_name": "tbl",
                    "access_type": "ALL",
                    "possible_keys": [
                      "schema_id"
                    ],
                    "rows_examined_per_scan": 716,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "using_join_buffer": "hash join",
                    "cost_info": {
                      "read_cost": "44.09",
                      "eval_cost": "71.60",
                      "prefix_cost": "116.04",
                      "data_read_per_join": "21M"
                    },
                    "used_columns": [
                      "schema_id",
                      "name",
                      "hidden"
                    ],
                    "attached_condition": "(0 <> is_visible_dd_object(`mysql`.`tbl`.`hidden`))"
                  }
                },
                {
                  "table": {
                    "table_name": "sch",
                    "access_type": "eq_ref",
                    "possible_keys": [
                      "PRIMARY",
                      "catalog_id"
                    ],
                    "key": "PRIMARY",
                    "used_key_parts": [
                      "id"
                    ],
                    "key_length": "8",
                    "ref": [
                      "mysql.tbl.schema_id"
                    ],
                    "rows_examined_per_scan": 1,
                    "rows_produced_per_join": 716,
                    "filtered": "100.00",
                    "cost_info": {
                      "read_cost": "179.00",
                      "eval_cost": "71.60",
                      "prefix_cost": "366.64",
                      "data_read_per_join": "179K"
                    },
                    "used_columns": [
                      "id",
                      "catalog_id",
                      "name"
                    ],
                    "attached_condition": "((`mysql`.`sch`.`catalog_id` = `mysql`.`cat`.`id`) and (0 <> can_access_table(`mysql`.`sch`.`name`,`mysql`.`tbl`.`name`)))"
                  }
                }
              ]
            }
          }
        }
      },
      {
        "table": {
          "table_name": "p",
          "access_type": "index",
          "key": "PRIMARY",
          "used_key_parts": [
            "id"
          ],
          "key_length": "4",
          "rows_examined_per_scan": 3,
          "rows_produced_per_join": 300,
          "filtered": "100.00",
          "using_index": true,
          "using_join_buffer": "hash join",
          "cost_info": {
            "read_cost": "0.27",
            "eval_cost": "30.00",
            "prefix_cost": "44.02",
            "data_read_per_join": "2K"
          },
          "used_columns": [
            "id"
          ]
        }
      }
    ]
  }
}
```

</details>

## 查看和清理规则

用 `CALL dbms_outln.show_outline();` 核对规则 ID、`HIT` 和 `OVERFLOW`。测试结束后，使用 `CALL dbms_outln.del_outline(规则ID);` 逐条删除本轮创建的规则。

[阿里云 PolarDB Statement Outline 文档](https://www.alibabacloud.com/help/zh/polardb/polardb-for-mysql/user-guide/statement-outline)
