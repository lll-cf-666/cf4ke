# 过关卷 9 · 第 9 课 · 独立 API 扩建（17-1 验收 · M3 前哨）

> 规则同前。这份过了，M3 只剩换数据换字段。

## 前置

```
pip install fastapi uvicorn -i https://mirrors.aliyun.com/pypi/simple/
```

多源顺序同过关卷 1。装完验证：`pip show fastapi`。

## 任务

在 17-1 的 main.py 基础上**自己扩建两个接口**（可以看卡里已有代码当骨架，新代码自己写）：

1. `GET /api/authors` —— 返回所有作者名列表（去重排序）
2. `GET /api/quote/{qid}` —— 传编号，返回那条名言的完整 JSON；编号不存在返回 `{"error": "not found"}`

- **Q1** 路径参数 `{qid}` 在函数参数里怎么接？类型标 `int` 有什么好处？
- **Q2** "不存在"的判断在哪层做？（查库层 or 接口层）
- **Q3** 返回 dict 的接口，FastAPI 自动把它变成什么格式？浏览器开的 /docs 里怎么测？
- **Q4** 三个接口（/api/schools 或 /api/quotes、/api/quote/{qid}、/api/stats）共用一个连接还是各开各的？说出你当前的选择和代价。

## 验收（M3 同款标准）

- [ ] `uvicorn main:app --reload` 起服务不报错
- [ ] /docs 里两个新接口 Try it out 全 200
- [ ] qid=999 返回 error JSON 而不是 500
- [ ] 能口头讲：请求从浏览器到数据库的完整旅行（路由→函数→SQL→返回）

## 交卷

`1218-main.py` 截图（/docs 三接口全 200 的画面）打包 `1218-api.zip` 传仓库。**这份过了，M3 提前锁定。**
