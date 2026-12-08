# 过关卷 4 · 第 4 课 · 独立 SQL 操作（14-7/14-8 验收）

> 规则同前。救命工具：Workbench 左侧 SCHEMAS 面板、test_db 官方 README、问我思路。

## 前置：确认练习库还在

```
mysql -u root -p -e "SELECT COUNT(*) FROM employees.employees;"
```

期望 300024。没有 → 重装：`mysql -u root -p < employees.sql`（装法见第 4 课卡）。

## 任务 A（独立写 5 条查询，不看卡）

在 **employees 库**（30 万员工）上写：

1. 查姓 `Smith` 的员工前 10 条（姓列叫 last_name）
2. 按入职日期从新到旧排，取前 5
3. 每个部门的人数（部门表叫 departments，关系表 dept_emp——JOIN 自己看着连）
4. 工资最高的 5 条记录（salaries 表，注意工资是按段记录的）
5. 1985 年入职且仍在职（to_date = '9999-01-01'）的人数

- **Q1** 2 和 1 的区别在哪个关键词？（ORDER BY 的升/降、LIMIT）
- **Q2** 3 需要几张表？JOIN 条件写在哪个词后面？
- **Q3** 5 里两个条件怎么连接？（AND / WHERE 叠加）
- **Q4** 每条写完先 `SELECT COUNT(*)` 验规模再细看——为什么这个习惯救命？

## 任务 B（独立设计项目表，不打开 14-8 卡）

为专升本项目设计第三张表 `articles`（院校文章/公告）：

- 字段自己定，但必须包含：主键、外键 school_id、标题、正文摘要、发布日期
- 建表 → 插 3 行（school_id 用你 school 表里真实存在的 id）→ 用 JOIN 一次查"学校名+文章标题"

- **Q1** school_id 为什么是 INT 而不是 VARCHAR？
- **Q2** JOIN 查出来的列怎么起别名？（AS）
- **Q3** 插的 school_id = 999 会发生什么？（先试再答——外键没约束时数据库不管你）

## 验收

- [ ] 5 条查询结果截图（每条带你的 SQL）
- [ ] articles 三件套截图：建表/插行/JOIN 查询
- [ ] 能说清：WHERE 和 ON 的区别（一个筛行一个连表）

## 交卷

截图打包 `1212-sql.zip` 传仓库；SQL 文本存 `1212-queries.sql` 一起传。
