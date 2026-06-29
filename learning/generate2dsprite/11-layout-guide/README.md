# 11 - Layout Guide

## 目标

理解什么时候需要 layout guide。它不是美术提示词，而是几何参考：行列、格子、间距、中心、安全边距。

## 适合使用

- `3x3` 或 `4x4` prop pack
- tileset-like atlas
- 固定多行网格动画
- 复杂 `4x4` 16 帧施法、召唤、变身、死亡动画
- 之前生成结果出现比例漂移、越界、格子不稳

## 谨慎使用

四方向主角行走表通常先不要用 layout guide。它可能让方向动作过于保守，降低行走感。

## 生成 guide 的命令

在 skill 脚本目录下可以使用：

```powershell
python scripts/make_layout_guide.py `
  --rows 3 `
  --cols 3 `
  --cell-width 384 `
  --cell-height 384 `
  --output .\outputs\3x3-layout-guide.png
```

## 使用 guide 时的 prompt 句子

```text
Use the layout guide image just shown as a layout-only reference.
Use it only to understand the rows, columns, equal invisible frame slots, centering, spacing, and safe padding.
Do not reproduce the guide: no visible boxes, no safe-area rectangles, no center marks, no labels, no borders, no guide background.
```

## 学习练习

先生成一个不用 guide 的 `3x3` Boss idle。若出现越界或比例漂移，再生成 guide 并重试，对比两次结果。
