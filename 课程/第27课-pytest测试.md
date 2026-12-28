# 第 27 课 · pytest 测试——给爬虫和接口配"自动质检员"（任务卡 27-1）

> 综合实战线第 1 门 · 前置：三线毕业

## 学什么

- `pip install pytest`：Python 测试标准库框架
- 测试文件规矩：`test_*.py`，测试函数 `test_*`，断言用**裸 assert**
- 测什么：自己写的函数（清洗逻辑）、接口（FastAPI TestClient）——**改代码后跑一遍测试，秒知有没有改坏**

## 任务 1 件

【27-1】`test_clean.py`：给第 5 课的清洗函数写 5 个测试用例（正常行/空行/重复行/缺列/价格带壳）+ `test_api.py` 用 TestClient 测第 20 课三个接口（200/404/422）

## 思路

```python
# clean.py 里把你第 5 课的去重逻辑提成函数
def clean_rows(rows):
    seen, out = set(), []
    for r in rows:
        if len(r) >= 2 and r[0] and tuple(r) not in seen:
            seen.add(tuple(r))
            out.append(r)
    return out
```

```python
# test_clean.py
from clean import clean_rows

def test_normal():
    assert clean_rows([['厦大', '厦门']]) == [['厦大', '厦门']]

def test_empty_row():
    assert clean_rows([[], ['厦大', '厦门']]) == [['厦大', '厦门']]

def test_duplicate():
    assert clean_rows([['厦大', '厦门'], ['厦大', '厦门']]) == [['厦大', '厦门']]

def test_missing_col():
    assert clean_rows([['只有一列']]) == []
```

```python
# test_api.py —— 接口测试：不发网络请求也能测
from fastapi.testclient import TestClient
from api_db import app

client = TestClient(app)

def test_create_and_read():
    r = client.post('/api/quotes', json={'quote': '测试名言', 'author': '测试者'})
    assert r.status_code == 201
    qid = r.json()['id']
    assert client.get(f'/api/quotes/{qid}').status_code == 200

def test_404():
    assert client.get('/api/quotes/999999').status_code == 404

def test_422_empty():
    r = client.post('/api/quotes', json={'quote': '', 'author': 'x'})
    assert r.status_code == 422
```

| 概念 | 一句话 |
|---|---|
| `assert 条件` | 断言：条件不成立测试红——**没有 assert 的测试是假测试** |
| 命名规矩 | pytest 只自动收集 `test_*.py` 里的 `test_*` 函数 |
| `TestClient(app)` | 不起服务器直接测接口——把 app 喂给它就能 get/post |
| 测试的价值 | 改代码 → `pytest` 一跑 → 3 秒知道哪改坏了（手测要 10 分钟） |

**验证**：`pytest -v` 全绿；故意把 clean_rows 改坏一行 → 对应测试变红 → 改回来恢复绿。

## 过关自查

- [ ] 测试函数命名两条规矩
- [ ] TestClient 为什么不用起服务器
- [ ] 你项目里最值得先测的三个函数是哪些（说理由）

→ 学完开 **过关卷 27**。
