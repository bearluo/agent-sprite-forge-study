# 01 - 单个静态资产

## 目标

学习最小输出：一个静态角色、NPC、怪物或道具。这个阶段先不追求动画，重点是理解风格、视角和透明导出。

## 推荐请求

```text
用 $generate2dsprite 生成一个单帧 16-bit RPG 治疗师 NPC。
俯视 3/4 视角，全身可见，白色长袍，绿色药包，温和表情。
输出透明 PNG。
```

## 变化练习

```text
用 $generate2dsprite 生成一个 clean_hd RPG 地图道具：苔藓石灯。
不要像素风，适合俯视 RPG 森林神社地图，输出透明 PNG。
```

## 观察重点

- 是否有纯 `#FF00FF` 原始背景。
- 去背景后边缘是否干净。
- 静态资产是否完整，没有被裁切。
- 对道具来说，风格是否符合 `pixel_art` 或 `clean_hd`。

## 建议保存

把输出放在本目录的 `outputs/` 下，例如：

```text
learning/generate2dsprite/01-single-asset/outputs/healer-npc/
learning/generate2dsprite/01-single-asset/outputs/moss-stone-lantern/
```
