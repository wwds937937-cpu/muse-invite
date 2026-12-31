# AntV L7 中国城市点位地图（最小案例）

一个零构建、单文件的 [AntV L7](https://l7.antv.antgroup.com/) 使用案例：用 CDN 引入 L7，在地图上绘制中国主要城市点位，点大小表示示例热度值，点击圆点弹出城市信息。

## 应用场景

- 门店 / 网点 / 客户分布图：把城市或经纬度数据换成自己的业务数据即可
- 活动热度、订单量、用户分布等按城市聚合的指标可视化
- 作为 L7 入门模板：Scene 初始化、PointLayer、文字标注、Popup 交互都在一个文件里

## 实现思路

1. CDN 引入 `@antv/l7`，通过 `L7` 命名空间使用 `Scene`、`Map`、`PointLayer`、`Popup`，无需打包工具。
2. 底图用 `new L7.Map({ style: 'blank' })`（MapLibre），**不需要任何地图 token**，克隆下来就能跑；想换高德底图，把它替换为 `new L7.GaodeMap({ style: 'light', token: '你的高德 Key' })` 即可，其余代码不变。
3. 数据是内嵌的 JSON 数组（`name/lng/lat/value`），用 `parser: { type: 'json', x: 'lng', y: 'lat' }` 告诉 L7 经纬度字段。
4. 圆点图层用 `.size('value', [8, 26])` 把数值映射为点半径；再叠一层 `shape('name', 'text')` 做城市名标注；点击事件里用 `L7.Popup` 展示详情。

## 运行方式

直接用浏览器打开 `index.html` 即可（需要联网加载 CDN）；或起一个静态服务：

```bash
npx serve .
# 打开终端输出的地址
```

## 说明

本案例由 AI 辅助完成，用于参加 AntV L7 3.0 新春开源共建活动（使用案例类）。数据为示例值，非真实统计。
