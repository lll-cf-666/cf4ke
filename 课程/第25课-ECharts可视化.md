# 第 25 课 · ECharts 可视化——数据变图表（任务卡 25-1）

> 前端深化线第 3 门 · 前置：第 24 课

## 学什么

- ECharts 是百度开源的**图表库**：给数据，它画图——柱状/折线/饼图/地图
- 引入：`<script src="https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js">`
- 三步套路：`echarts.init(dom)` → `setOption(配置)` → 数据从接口来

## 任务 1 件

【25-1】`charts.html`：两块图——①各城市院校数**柱状图** ②各类型占比**饼图**，数据来自第 20 课的 API（/api/stats 返回聚合数据，或临时用本地 stats.json）

## 思路

```html
<div id="bar" style="width:800px;height:400px"></div>
<div id="pie" style="width:800px;height:400px"></div>
<script src="https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js"></script>
<script>
  const bar = echarts.init(document.getElementById('bar'));
  fetch('stats.json').then(r => r.json()).then(data => {
    bar.setOption({
      title: { text: '各城市院校数' },
      xAxis: { data: data.map(d => d.city) },          // x 轴：城市名
      yAxis: {},
      series: [{ type: 'bar', data: data.map(d => d.count) }]  // y 轴：数量
    });

    echarts.init(document.getElementById('pie')).setOption({
      title: { text: '院校类型占比' },
      series: [{ type: 'pie', data: data.map(d => ({ name: d.city, value: d.count })) }]
    });
  });
</script>
```

| 概念 | 一句话 |
|---|---|
| `echarts.init(dom)` | 在一个 div 里安一块画布 |
| `setOption({...})` | 一份配置对象决定画什么——title/xAxis/series 三大件 |
| `series[].type` | 'bar' 柱 / 'pie' 饼 / 'line' 折线——换一个词换一种图 |
| 数据进图表 | data.map 提取城市名和数量，喂给配置——你的 JS 数组功夫全用上 |

**验证**：两张图渲染、鼠标悬浮有数值提示、改 stats.json 数值刷新后图跟着变。

## 过关自查

- [ ] setOption 三大件（title/xAxis/series）各自的角色
- [ ] 柱状图换饼图改了哪里
- [ ] 图表数据为什么不写死在 JS 里（从接口/JSON 来——改数据不改代码）

→ 学完开 **过关卷 25**。
