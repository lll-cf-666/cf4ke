# 第 17 课 · SQL 进阶——子查询 / EXPLAIN / 索引初探（任务卡 17-1 / 17-2）

> 数据库后端线第 1 门 · 前置：M2 已交（school 库有数据）

## 学什么

- 子查询：`WHERE city IN (SELECT ...)`——查询里套查询
- 聚合深化：`GROUP BY ... HAVING`（HAVING 是"分组后的 WHERE"）
- `EXPLAIN`：让 MySQL 交代"这条查询你打算怎么跑"
- 索引：给常查的列建目录——`CREATE INDEX idx_city ON school(city);`

## 任务 2 件

1. 【17-1】在 employees 库（test_db，第 4 课装的）跑三条子查询：工资高于全公司平均的员工 / 每个部门平均工资 / 没有下属的管理者
2. 【17-2】给 school 库建 idx_city 索引 → `EXPLAIN SELECT` 对比建索引前后的 rows 值，截图

## 思路

```sql
-- 子查询：先算平均，再用这个数当条件
SELECT emp_no, first_name, salary
FROM salaries
WHERE salary > (SELECT AVG(salary) FROM salaries)
LIMIT 10;

-- HAVING：对分组结果再筛
SELECT dept_no, AVG(salary) AS avg_sal
FROM dept_manager JOIN salaries USING(emp_no)
GROUP BY dept_no
HAVING avg_sal > 60000;

-- EXPLAIN：type 列从 ALL（全表扫）变 ref（按索引定位）就是质变
EXPLAIN SELECT * FROM employees WHERE last_name = 'Smith';
CREATE INDEX idx_last_name ON employees(last_name);
EXPLAIN SELECT * FROM employees WHERE last_name = 'Smith';
```

| 概念 | 一句话 |
|---|---|
| 子查询 | 内层算出一个值/一列值，外层拿去当条件 |
| HAVING | 分组后的过滤器（WHERE 过滤行，HAVING 过滤组） |
| EXPLAIN | 查询的"行车记录仪"，rows 数字=它扫了多少行 |
| 索引 | 书的目录——建在常查列上，查询从翻全书变翻目录 |

**验证**：17-1 三条结果合理；17-2 前后 rows 从 30 万级降到 1~几十。

## 过关自查

- [ ] WHERE 和 HAVING 的区别举例
- [ ] EXPLAIN 的 type 列 ALL→ref 是什么意思
- [ ] 索引建多了有什么坏处（写变慢——目录也要维护）

→ 学完开 **过关卷 17**。
