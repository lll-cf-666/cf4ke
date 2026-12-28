# 第 19 课 · FastAPI 深化——POST / Pydantic 校验 / 错误处理（任务卡 19-1）

> 数据库后端线第 3 门 · 前置：M3 已交（三接口跑通）

## 学什么

- POST 接口：让客户端**交数据**进来（GET 是要，POST 是给）
- Pydantic：声明一个"数据长什么样"的模型，FastAPI **自动校验+自动生成文档**
- 错误处理：`HTTPException(404, "查无此人")`——出错也要出错得专业

## 任务 1 件

【19-1】给校园项目加 `POST /api/quotes` 接口：客户端提交 JSON（quote + author）→ Pydantic 校验（author 最长 100 字、quote 非空）→ 存进列表/数据库 → 顺带补 404 处理：`GET /api/quotes/{id}` 查不到时返回专业错误

## 思路

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI()

class QuoteIn(BaseModel):                    # 声明：一张合格的申请单长这样
    quote: str = Field(min_length=1)
    author: str = Field(max_length=100)

quotes_db = {}                                # 暂用字典，第 20 课换 MySQL
next_id = 1

@app.post("/api/quotes")
def create_quote(q: QuoteIn):                # 参数声明为模型 → 自动校验
    global next_id
    quotes_db[next_id] = q.dict()
    next_id += 1
    return {"id": next_id - 1, "status": "created"}

@app.get("/api/quotes/{qid}")
def read_quote(qid: int):
    if qid not in quotes_db:
        raise HTTPException(status_code=404, detail="查无此名言")
    return quotes_db[qid]
```

| 概念 | 一句话 |
|---|---|
| `class QuoteIn(BaseModel)` | 数据的"申请单模板"——类型和长度写死 |
| 自动校验 | 字段缺失/超长/类型错，FastAPI **自动**回 422 错误和原因，一行代码不用你写 |
| `Field(min_length=1)` | 细粒度规则 |
| `HTTPException(404, detail)` | 出错返回专业格式（`{"detail": "..."}`），而不是 500 大红页 |
| `.dict()` | 模型转普通字典方便存储 |

**验证**：`http://127.0.0.1:8000/docs` 里多出 POST 接口可视化——在 /docs 里**直接试**：正常提交 200；author 空/超长提交 422；GET 不存在的 id 返回 404 和 `{"detail": "查无此名言"}`。

## 过关自查

- [ ] GET 和 POST 的分工（要 vs 给）
- [ ] Pydantic 帮你干了什么活（校验+文档），手写的话要补多少 if
- [ ] 404 接口在 /docs 里的返回长什么样（截图）

→ 学完开 **过关卷 19**。
