# 第 23 课 · CSS 布局——Flex 与表格美化（任务卡 23-1）

> 前端深化线第 1 门 · 前置：M4 静态版已交

## 学什么

- Flex 布局四件套：`display: flex`（开布局）+ `justify-content`（水平排）+ `align-items`（垂直排）+ `gap`（间距）
- 卡片式表格美化：斑马纹、圆角、悬浮变色
- 外链字体图标：Google Fonts 中文字体接入

## 任务 1 件

【23-1】`beauty.html`：给第 8 课的 data.json 表格页升级——顶部导航条用 Flex、表格加斑马纹+悬浮高亮、卡片圆角阴影，全程不改 JS 逻辑

## 思路

```html
<style>
  /* 导航条：三个元素水平排开、等间距 */
  nav { display: flex; justify-content: space-between; align-items: center;
        padding: 12px 24px; background: #1f2328; color: #fff; }

  /* 表格美化 */
  table { border-collapse: collapse; width: 100%; }
  th { background: #ddf4ff; }
  tr:nth-child(even) { background: #f6f8fa; }        /* 斑马纹：偶数行浅灰 */
  tr:hover { background: #fff8c5; }                   /* 悬浮整行变色 */
  td, th { padding: 10px 14px; border-bottom: 1px solid #d0d7de; }

  /* 卡片容器 */
  .card { border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,.1);
          padding: 20px; background: #fff; }
</style>
```

| 语法 | 意思 |
|---|---|
| `display: flex` | 容器开启弹性布局，子元素自动排一行 |
| `justify-content: space-between` | 水平方向两端对齐（导航左 logo 右菜单） |
| `:nth-child(even)` | 第偶数个孩子（斑马纹的来源） |
| `:hover` | 鼠标悬停状态 |
| `box-shadow` | 阴影：四值 = x偏移 y偏移 模糊度 颜色 |
| `border-radius` | 圆角 |

**验证**：眼睛验收——导航条水平居中排列、表格隔行变色、鼠标划过行变色、卡片有阴影圆角。F12 里可以实时改 CSS 看效果（改不坏，刷新即回）。

## 过关自查

- [ ] Flex 三件套各管哪个方向
- [ ] 斑马纹和悬浮变色的选择器分别是什么
- [ ] F12 实时改样式练过三次

→ 学完开 **过关卷 23**。
