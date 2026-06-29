# 06 - Spell Bundle

## 目标

学习法术资产的标准拆分：`cast` + `projectile` + `impact`。

## 推荐请求

```text
用 $generate2dsprite 生成一个 spell_bundle。
主题是冰霜女巫发射旋转冰晶。
需要三个独立资产：
1. 女巫 2x3 cast 动画
2. 旋转冰晶 projectile 循环
3. 命中后的 2x2 冰爆 impact
三者保持同一 clean pixel fantasy 风格。
```

## 为什么要拆

施法者身体、飞行物、命中特效在游戏里通常有不同的位置、速度、碰撞和生命周期。拆开后更容易进引擎。

## 检查清单

- cast 是否像施法过程，而不是只是站立？
- projectile 是否能循环？
- impact 是否有接触、扩张、峰值、消散？
- 三个资产的风格和颜色是否统一？
