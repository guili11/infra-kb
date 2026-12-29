# InnoDB 一致性读与 MVCC：快照什么时候建立

[首页](../../00-学习首页.md) · [知识地图](../../学习工作台/知识地图.md) · [历史笔记](../../08-后端资料/7-02-事务与隔离级别.md)

## 问题：同一个事务为什么能反复读到同一版本

事务执行期间，其他事务可能提交更新。如果每次普通 `SELECT` 都直接读取最新已提交版本，同一事务两次查询可能得到不同结果。InnoDB 通过 MVCC 为一致性非锁定读提供某个时间点的数据视图。

## RR 与 RC 的关键差异

| 隔离级别 | 一致性非锁定读的 Read View 时机 | 同一事务内多次普通 SELECT |
|---|---|---|
| READ COMMITTED | 每次一致性读建立新的视图 | 可能看到期间新提交的数据 |
| REPEATABLE READ | 第一次一致性读建立视图，后续复用 | 维持同一快照视图 |

因此，不应把 InnoDB RR 的 Read View 简化成“执行 `BEGIN` 时立即创建”。更准确的描述是：第一次一致性读为事务建立快照，后续一致性读复用它。

## 一致性读不是所有 SQL 的统一规则

普通非锁定 `SELECT` 通常走一致性读。`SELECT ... FOR UPDATE`、`SELECT ... FOR SHARE` 以及 `UPDATE`、`DELETE` 属于锁定/当前读相关路径，其锁行为还取决于索引和搜索条件。不能把“RR 事务读同一快照”扩大成“这个事务里的所有语句都只看同一快照”。

## 两类幻读处理思路

- 对普通一致性读，快照视图使事务看不到快照时间点之后提交的新版本。
- 对锁定读和写操作，InnoDB 根据索引访问范围使用记录锁、间隙锁或 next-key lock 等机制，具体取决于索引和谓词。

这也是为什么“RR 下所有查询都靠间隙锁解决幻读”不准确：普通一致性读和锁定读不是同一条机制路径。

## 建议自己做的实验

开两个 MySQL 会话，在 RR 与 RC 下分别执行：

1. 会话 A：`START TRANSACTION`，先不执行 SELECT。
2. 会话 B：更新一行并提交。
3. 会话 A：第一次普通 SELECT。
4. 会话 B：再次更新并提交。
5. 会话 A：第二次普通 SELECT。
6. 对比 RR 与 RC 的结果。

再将普通 SELECT 改为 `SELECT ... FOR UPDATE`，单独观察锁等待和可见性。实验需记录 MySQL 版本、隔离级别、索引与 SQL 条件。

## 与已有知识的联系

- [数据链路](../../06-软件技术基础认识/04-数据链路.md)：数据库记录只是数据生命周期的一段。
- [历史事务笔记](../../08-后端资料/7-02-事务与隔离级别.md)：原始笔记仍保留，本文修正 Read View 时机这一关键简化。

## 参考

- [MySQL 8.0 Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)
- [MySQL 8.0 Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
