# 04 - 4方向主角行走表

## 目标

学习 `player_sheet`：俯视 RPG 主角常用的 `4x4` 四方向行走表。

## 网格约定

- 第 1 行：down
- 第 2 行：left
- 第 3 行：right
- 第 4 行：up
- 第 1 列：neutral
- 第 2 列：left foot forward
- 第 3 列：neutral again
- 第 4 列：right foot forward

## 推荐请求

```text
用 $generate2dsprite 生成一个俯视角 4方向行走主角 player_sheet。
角色是战国火剑士，红黑配色，短披风，腰间太刀。
16-bit RPG 像素风，4x4 网格。
每一行分别是 down、left、right、up；每行 4 帧行走循环。
保持角色身份、比例、脚底锚点稳定。
背景纯 #FF00FF，不要文字、标签、边框或 UI。
```

## 注意

四方向行走表可以直接作为原始 `4x4` 生成，因为它是同一个 locomotion 家族，不是把多个无关动作硬塞进一张图。

## 检查清单

- 四个方向是否清楚？
- 每方向是否有 4 帧？
- 上下左右是否是同一个角色？
- 方向 GIF 是否正常？
