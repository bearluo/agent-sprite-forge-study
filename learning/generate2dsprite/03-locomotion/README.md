# 03 - 移动动画

## 目标

学习 `walk`、`run`、`hover` 的区别，以及 side-view 和 topdown 的不同输出策略。

## side-view walk

```text
用 $generate2dsprite 生成一个 side-view 小型骷髅战士 2x2 walk 动画。
骨架比例稳定，脚底锚点保持一致，武器不要越过格子边缘。
像素风，纯 #FF00FF 背景。
```

## side-view run

```text
用 $generate2dsprite 生成一个 side-view 赛博跑者 2x3 run 动画。
动作有速度感，但身体比例稳定，脚底基线稳定，不要拖尾特效。
```

## hover

```text
用 $generate2dsprite 生成一个漂浮雷电精灵 2x2 hover 动画。
主体轻微上下浮动，电光紧贴主体，不要大范围外扩。
```

## 观察重点

- grounded 角色用 `bottom` 或 `feet` 锚点更自然。
- 漂浮、projectile、impact 通常用 `center` 锚点。
- 移动动画的脚底线、身体中心、比例一致性很重要。
