# 第 15 课 · Scrapy 框架入门——用工程化方式重写 M1（任务卡 15-1）

> 寒假爬虫深化线第 5 门 · 前置：第 14 课

## 学什么

- `pip install scrapy`（装不上走过关卷 0 五源表）
- 框架思维：你之前手写的 requests+bs4 是"手工小作坊"，Scrapy 是**流水线工厂**——调度、去重、并发、重试全内置
- 项目四件套：Spider（爬什么）/ Item（抓什么字段）/ Pipeline（抓到怎么处理）/ settings（礼貌设置）

## 任务 1 件

【15-1】`scrapy startproject schools` 建项目 → 写一个 spider 抓 books.toscrape 前 2 页 → pipeline 存 books_scrapy.csv

## 思路

```bash
scrapy startproject schools
cd schools
scrapy genspider book_spider books.toscrape.com
```

```python
# schools/spiders/book_spider.py
import scrapy

class BookSpider(scrapy.Spider):
    name = 'book_spider'
    start_urls = ['https://books.toscrape.com']

    def parse(self, response):
        for card in response.xpath('//article[@class="product_pod"]'):
            yield {                                   # yield = 交一件货给流水线
                'title': card.xpath('.//h3/a/@title').get(),
                'price': card.xpath('.//p[@class="price_color"]/text()').get(),
            }
        next_page = response.xpath('//li[@class="next"]/a/@href').get()
        if next_page:
            yield response.follow(next_page, self.parse)   # 自动翻页，写死翻 2 页先
```

```python
# settings.py 里加两行礼貌设置
DOWNLOAD_DELAY = 1          # 每个请求间隔 1 秒——第 5 课三件套的 sleep，框架帮你统一管
CONCURRENT_REQUESTS = 4     # 并发 4——第 14 课的线程池，框架内置
```

运行：`scrapy crawl book_spider -O books_scrapy.csv`（-O 直接输出 CSV）

| 概念 | 对应你手写过的 |
|---|---|
| Spider.parse | L0_parse 的抠数据段 |
| yield response.follow | 第 2 课翻页循环 |
| Pipeline | 第 5 课 clean15.py |
| DOWNLOAD_DELAY | 三件套的 sleep |
| 自动重试/去重 | 三件套的 try/except + set 去重 |

**验证**：books_scrapy.csv 40 行 2 列；`scrapy crawl` 日志里看到重试和延迟生效。

## 过关自查

- [ ] 说得清框架和手写的三条对应关系（调度/去重/重试谁管）
- [ ] yield 在 parse 里交的是什么
- [ ] 手写版和 Scrapy 版你更愿意用哪个？说一个理由（没有标准答案，说理即可）

→ 学完开 **过关卷 15**。
