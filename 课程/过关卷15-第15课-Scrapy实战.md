# 过关卷 15 · Scrapy 实战（第 15 课验收）

> 规则同过关卷 0：不打开教学卡代码段、只许 F12/文档/问思路。卡 15 分钟再问，贴代码指错。

## 任务

`scrapy startproject demo` → spider 抓 quotes.toscrape 首页 yield `{quote, author}` → `scrapy crawl -O out.json`，settings 里 DOWNLOAD_DELAY=1。

## 思路问题（口头答完再动键盘）

1. 四件套（Spider/Item/Pipeline/settings）各管什么？
2. DOWNLOAD_DELAY 对应你手写过的哪个组件？
3. parse 里 yield 给流水线交的是什么？
4. `-O` 和 `-o` 的区别？
5. 翻页用 `response.follow` 怎么写（写在备注里，本卷只抓一页）？

## 验收

- [ ] out.json 10 条 2 字段
- [ ] 日志里能看到延迟生效
- [ ] 思路问题全部口头答顺

## 交卷

整个 demo 项目目录打包 `1229-第15课scrapy.zip` 上传仓库。
