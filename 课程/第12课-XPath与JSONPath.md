# 第 12 课 · XPath / JSONPath——换一套定位语法（任务卡 12-1）

> 寒假爬虫深化线第 2 门 · 前置：第 11 课

## 学什么

- `lxml` 的 etree：`pip install lxml`（已装则跳过）
- XPath 十三个表达式里的六件套：`//` 全页找、`/` 直系子、`[@class='x']` 按属性筛、`text()` 取文字、`@属性` 取属性值、`[1]` 第一个（XPath 从 1 数起，和 Python 切片不同！）
- `html.xpath('...')` 返回**永远是列表**——和 find_all 一个脾气

## 任务 1 件

【12-1】用 XPath 重写第 1 课的 14-1：抓 books.toscrape 20 书书名+价格，存 xpath_books.csv——**和 D14_1.py 结果逐行一致才算过**（同一数据两套语法交叉验证）

## 思路

find 家族是 bs4 的方言，XPath 是**全行业通用的国际话**——浏览器 F12 里右键元素 → Copy → Copy XPath 直接给你现成表达式，复杂页面上比 find 好用得多。

```python
from lxml import etree
import requests

res = requests.get('https://books.toscrape.com', timeout=10)
tree = etree.HTML(res.text)
for card in tree.xpath('//article[@class="product_pod"]'):
    title = card.xpath('.//h3/a/@title')[0]          # .// 表示"在卡片范围内"
    price = card.xpath('.//p[@class="price_color"]/text()')[0]
    print(title, price)
```

| 代码 | 意思 |
|---|---|
| `etree.HTML(文本)` | 字符串 → 可查询的树（对应 BeautifulSoup 那步） |
| `//article[@class="product_pod"]` | 全页找 class 为 product_pod 的 article |
| `.//h3/a/@title` | **当前卡片里**：h3 下的 a 的 title 属性值 |
| `/text()` | 取标签中间的字（对应 get_text） |
| `[0]` | xpath 给列表，取第一个——忘取会报 list 错 |

**验证**：xpath_books.csv 和 books.csv 并排打开，20 行逐行相同。

## 过关自查

- [ ] `//` 和 `/` 的区别说得清
- [ ] xpath 返回忘取 [0] 会发生什么，踩过一次
- [ ] 两套语法的同一页对比表能默写 5 行

→ 学完开 **过关卷 12**。
