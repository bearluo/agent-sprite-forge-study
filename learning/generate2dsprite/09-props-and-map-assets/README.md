# 09 - 道具与地图资产

## 目标

学习 `prop`，以及什么时候用 square prop pack，什么时候应该单独生成或用 strip/custom grid。

## compact prop pack

适合放进 `2x2`、`3x3`、`4x4` 的对象：

- 石头
- 灌木
- 木桶
- 箱子
- 小灯
- 小招牌
- 罐子
- 小碎片

## 推荐请求

```text
用 $generate2dsprite 生成一个 clean_hd 3x3 RPG 森林神社 compact prop pack。
包含石灯、小木牌、苔藓石块、陶罐、小供桌、落叶堆、矮灌木、断木、纸符。
不要像素风，适合俯视 clean HD 地图。
每个道具完整留在各自格子内，背景纯 #FF00FF。
```

## 不适合 square pack 的对象

- 平台、地板、桥、道路
- 长墙、栏杆、管道、轨道
- 梯子、门、关卡出口
- 大树、建筑、塔
- 需要精确碰撞的大型对象

这些应该单独生成，或用 `1x3` / `1x4` strip，或 custom wide cells。

## 单独道具请求

```text
用 $generate2dsprite 生成一个 clean_hd 俯视 RPG 大型鸟居门 prop。
单独资产，不要放进 square prop pack。
输出透明 PNG，背景纯 #FF00FF。
```
