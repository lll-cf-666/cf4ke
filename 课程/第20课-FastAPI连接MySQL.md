# 第 20 课 · FastAPI + MySQL——接口直接读写库（任务卡 20-1 · M3 升级版）

> 数据库后端线第 4 门 · 前置：第 19 课

## 学什么

- 连接池：`pymysql` 每请求建连接太浪费——用 `DBUtils` 或简单全局连接 + `pool_recycle`
- 接口三层：**路由层**（收请求/回响应）→ **逻辑层**（校验/处理）→ **数据层**（SQL）——之前全糊在一行里，现在分层
- 参数化查询进接口（第 18 课的规矩带进来）

## 任务 1 件

【20-1】`api_db.py`：把第 19 课的 quotes 挪进 MySQL——`POST /api/quotes` 写库、`GET /api/quotes/{id}` 读库、`GET /api/quotes` 列表分页（`?page=1&size=10`）

## 思路

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
import pymysql, threading

app = FastAPI()
pool_lock = threading.Lock()

def get_conn():                              # 简化版连接管理（生产用连接池库）
    return pymysql.connect(host='localhost', user='root', password='你的密码',
                           database='cf4ke', charset='utf8mb4',
                           autocommit=True)

class QuoteIn(BaseModel):
    quote: str = Field(min_length=1)
    author: str = Field(max_length=100)

@app.post("/api/quotes", status_code=201)
def create_quote(q: QuoteIn):
    conn = get_conn()
    with conn.cursor() as cur:
        cur.execute("INSERT INTO quotes (quote, author) VALUES (%s, %s)",
                    (q.quote, q.author))          # 参数化：第 18 课的纪律
        new_id = cur.lastrowid                    # 刚插入那行的自增 id
    conn.close()
    return {"id": new_id, "status": "created"}

@app.get("/api/quotes")
def list_quotes(page: int = 1, size: int = 10):
    offset = (page - 1) * size
    conn = get_conn()
    with conn.cursor() as cur:
        cur.execute("SELECT id, quote, author FROM quotes LIMIT %s OFFSET %s",
                    (size, offset))
        rows = cur.fetchall()
    conn.close()
    return {"page": page, "data": rows}

@app.get("/api/quotes/{qid}")
def read_quote(qid: int):
    conn = get_conn()
    with conn.cursor() as cur:
        cur.execute("SELECT id, quote, author FROM quotes WHERE id=%s", (qid,))
        row = cur.fetchone()                      # 单条用 fetchone
    conn.close()
    if not row:
        raise HTTPException(status_code=404, detail="查无此名言")
    return {"id": row[0], "quote": row[1], "author": row[2]}
```

| 概念 | 一句话 |
|---|---|
| `autocommit=True` | 每条写库立即生效（单条写场景够用；多步转账才用事务） |
| `cur.lastrowid` | 刚 INSERT 的自增 id——回给客户端当"取货单号" |
| `LIMIT %s OFFSET %s` | 分页：LIMIT 取几条，OFFSET 跳过几条 |
| `fetchall` / `fetchone` | 查列表 / 查单条 |
| 分层意义 | 三个接口各管一摊，SQL 全参数化，出问题定位到层 |

**验证**：/docs 里 POST 两条 → GET 列表分页两页 → GET 单条 id=999 返回 404；`SHOW TABLES` 确认数据真进了库。

## 过关自查

- [ ] 三层各干什么，一句一行
- [ ] lastrowid 和 fetchone 的用途
- [ ] 为什么接口里的 SQL 必须 %s 占位（把 18 课答案复述一遍）

→ 学完开 **过关卷 20**。
