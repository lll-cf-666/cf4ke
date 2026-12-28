# 第 13 课 · Session 与登录态——抓"要登录才能看"的页面（任务卡 13-1）

> 寒假爬虫深化线第 3 门 · 前置：第 12 课

## 学什么

- `requests.Session()`：一个"记住你身份"的会话对象——get/post 都从它发，cookie 自动携带
- `s.post(url, data=表单字典)`：登录就是提交一张表单
- cookie 的本质：服务器发你一张"我是谁"的凭证，之后每次请求带上

## 任务 1 件

【13-1】在 httpbin（或 http://quotes.toscrape.com 的 /login 页）完成：登录 → 带 cookie 访问"登录后页面" → 存下登录后才能看的内容，存 session_test.txt

## 思路

普通 requests 是"一次一单的散客"，Session 是**办了会员卡**：登录一次，之后的请求自动带凭证。

```python
import requests

s = requests.Session()                       # 会员卡
login = s.post('http://quotes.toscrape.com/login',
               data={'username': 'test', 'password': 'test'})   # 交表单
print(login.url)                              # 登录后跳到哪
page = s.get('http://quotes.toscrape.com')    # 带 cookie 请求
print('Goodreads' in page.text)               # 登录后页面多了登录态内容
```

| 代码 | 意思 |
|---|---|
| `requests.Session()` | 建会话对象，取代 requests.get 直接调 |
| `s.post(url, data={...})` | 提交表单。GET 是"要"，POST 是"交" |
| `login.url` | 服务器把你重定向到了哪 |
| cookie 自动带 | Session 的全部意义：登录后 s.get 自动带凭证 |

**F12 里怎么看登录过程**：网络面板 → 勾选"保留日志" → 手动登录一次 → 找到那条 POST 请求 → 看表单字段名。**字段名必须照抄页面的**（username/password 只是这个站的）。

**验证**：session_test.txt 里有登录态内容（本页是 "Goodreads" 字样或页面右上角显示已登录）。

## 过关自查

- [ ] Session 和直接 requests.get 的区别说得清（散客 vs 会员卡）
- [ ] F12 网络面板能找到登录 POST 并读出表单字段
- [ ] 说得出 cookie 是谁发给谁的、放在哪

→ 学完开 **过关卷 13**。
