# 12 - 后处理与 QC

## 目标

学习如何判断输出是否合格，而不是只看“图片好不好看”。

## 后处理做什么

本地脚本负责：

- 洋红背景清理
- 切帧
- 提取主体 bounding box
- 对齐和缩放
- 导出透明 sheet
- 导出每帧 PNG
- 导出 GIF
- 写入 `pipeline-meta.json`

## 常见检查项

- `edge_touch_frames` 是否为空。
- 每帧主体大小是否稳定。
- 是否有角色某一帧被裁切。
- 是否有 detached FX 被误当成主体噪点。
- 对可控主角来说，attack body 是否比 idle/run 小了 10% 到 15% 以上。
- GIF 是否能自然循环。

## component mode

- `largest`：适合主角身体、NPC、怪物主体。可以过滤掉边缘火花和小噪点。
- `all`：适合 projectile、impact、slash fx、aura 等本来就包含分离特效的资产。

## anchor

- `feet` / `bottom`：适合站在地上的角色。
- `center`：适合 projectile、impact、漂浮特效。

## 练习

拿任意一次输出，打开 `pipeline-meta.json`，记录：

```text
asset:
action:
rows/cols:
edge_touch_frames:
align:
component_mode:
是否需要重生成:
```
