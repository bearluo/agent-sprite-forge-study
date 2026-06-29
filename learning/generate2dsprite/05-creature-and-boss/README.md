# 05 - 怪物、召唤兽与 Boss

## 目标

学习 `creature` 的常见输出：普通怪物、Boss idle、combat、进化线。

## 普通怪物 idle

```text
用 $generate2dsprite 生成一个 2x2 岩石小兽 idle 动画。
3/4 战斗视角，像素风，身体轻微起伏，眼睛发光。
```

## 大型 Boss 3x3 idle

```text
用 $generate2dsprite 生成一个 3x3 青铜机关龙 Boss idle 动画。
3/4 战斗视角，古代遗迹风格，蓝色能量纹路。
正好 9 个等格，主体只占每格 55% 到 65%，不要碰边。
```

## combat

```text
用 $generate2dsprite 生成一个小型毒蘑菇怪 2x2 combat 动画。
左上是攻击蓄势，右上是攻击释放，左下是受击，右下是恢复。
```

## 学习点

- 大型生物更适合 `3x3 idle`，动作会更有展示空间。
- `combat` 是低成本组合表，适合敌人，不适合高价值可控主角。
- Boss 有光环、翅膀、尾巴时，要特别强调不要碰边。
