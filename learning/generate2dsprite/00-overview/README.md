# 00 - 总览

## 目标

理解 `$generate2dsprite` 能生成什么，以及它如何把自然语言请求变成可用的 2D 游戏资产。

## 能力范围

- `player`：可控制主角、四方向行走、side-view 多动作。
- `npc`：治疗师、商人、导师、村民、守卫等角色。
- `creature`：怪物、Boss、召唤兽、进化线。
- `character`：非主角 humanoid 单位。
- `spell`：施法相关资产。
- `projectile`：火球、箭、子弹、能量球、飞行物。
- `impact` / `explode`：命中、爆炸、接触反馈。
- `prop`：道具、地图装饰、拾取物。
- `summon`：召唤入口、召唤单位。
- `fx`：刀光、烟尘、光效、冲击波。

## 常见动作

`single`、`idle`、`cast`、`attack`、`shoot`、`jump`、`hurt`、`combat`、`walk`、`run`、`hover`、`charge`、`projectile`、`impact`、`explode`、`death`。

## 常见输出

- 原始图：`raw-sheet.png`
- 去背景图：`raw-sheet-clean.png`
- 透明图：`sheet-transparent.png`
- 每帧 PNG
- GIF 预览：`animation.gif`
- 提示词：`prompt-used.txt`
- 元数据：`pipeline-meta.json`

## 练习

向 Codex 提问：

```text
帮我说明 $generate2dsprite 对这次请求会如何拆解：我想生成一个火焰史莱姆 idle 动画。
先不要生成图片，只解释 asset_type、action、view、sheet、frames、bundle 会怎么选。
```

你应该能看到 Codex 解释类似：`creature`、`idle`、`3/4` 或 `side`、`2x2`、4 帧、`single_asset`。
