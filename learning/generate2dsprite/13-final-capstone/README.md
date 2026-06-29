# 13 - 综合练习

## 目标

用前面学到的功能完成一个完整小角色包。

## 推荐项目

创建一个 side-view 火焰骑士资产包，用于 2D 动作游戏。

## 一次性请求

```text
用 $generate2dsprite 创建一个 side-view 火焰骑士小型资产包。
需要：
1. idle body，2x2
2. run body，2x3
3. attack body，2x2，不带大范围刀光
4. slash fx，2x2，单独资产
5. hit impact spark，2x2，单独资产

所有身体动作保持同一角色身份、同一身高比例、稳定脚底锚点。
身体动画不要包含 detached slash arc、projectile、impact burst 或大范围 dust。
整体风格是 clean pixel fantasy，适合 side-view 动作游戏。
输出透明 PNG、切帧、GIF 预览和元数据。
```

## 交付结构建议

```text
outputs/fire-knight/
  idle/
  run/
  attack-body/
  slash-fx/
  hit-impact/
  notes.md
```

## 最终验收

- idle、run、attack 是否像同一个角色。
- attack body 没有被刀光挤小。
- slash fx 可以单独叠加在攻击前方。
- impact 可以单独在命中点播放。
- 所有 GIF 都能自然循环或完整播放。
- 所有输出都能进游戏引擎使用。
