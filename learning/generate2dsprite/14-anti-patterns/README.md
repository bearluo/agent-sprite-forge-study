# 14 - 错误用法与后果

## 目标

这一章专门整理 `$generate2dsprite` 的常见错误用法。学习时不只要知道“怎么写”，还要知道“为什么不能那样写”，这样你遇到坏结果时能快速判断是提示词问题、资产拆分问题，还是后处理/QC 问题。

## 总原则

错误用法通常不是语法错，而是资产生产策略错。它们看起来会生成图片，但后果会在切帧、透明导出、动画循环、进引擎对齐时暴露出来。

## 反模式 1：角色动画原始生成 `1x4` 横条

错误请求：

```text
用 $generate2dsprite 生成一个 1x4 主角 idle 动画。
```

后果：

- 角色容易在 4 个横向格子里左右漂移。
- 每帧裁切框不稳定，GIF 会抖。
- 身体中心和脚底线难以对齐。
- 后续组 atlas 时会出现跳帧感。

正确替代：

```text
用 $generate2dsprite 生成一个 2x2 主角 idle 动画。
保持身体中心、脚底锚点、角色比例一致。
如果最终引擎需要 1x4 strip，请在 QC 通过后再由处理后的帧组装。
```

## 反模式 2：一张原图塞多个无关动作

错误请求：

```text
用 $generate2dsprite 生成一张 4x4 主角动作表。
第一行 idle，第二行 run，第三行 attack，第四行 jump。
```

后果：

- 每行动作很可能像不同角色。
- 身高、脚底、武器位置不一致。
- attack 的大动作会压缩其他行的视觉比例。
- 引擎里很难统一碰撞盒、原点和动画速度。

正确替代：

```text
用 $generate2dsprite 生成 hero_action_bundle。
分别生成 idle、run、attack body、jump。
每个动作单独 QC，通过后再按引擎需要组装 atlas。
```

## 反模式 3：主角攻击 body 里带大范围特效

错误请求：

```text
用 $generate2dsprite 生成主角 2x2 attack，带巨大火焰刀光和命中爆炸。
```

后果：

- 处理器会把刀光、爆炸也算进包围盒。
- 主角身体被迫缩小，和 idle/run 身高不匹配。
- 攻击帧碰撞点、脚底锚点、武器位置都会变飘。
- 固定格子游戏里会出现“攻击时角色突然变小”的问题。

正确替代：

```text
用 $generate2dsprite 生成主角 2x2 attack body。
只包含身体和近身武器动作，不要 detached slash arc、impact burst 或 projectile。
另外单独生成 slash fx 和 hit impact。
```

## 反模式 4：把 projectile、impact、cast 塞成一个图

错误请求：

```text
用 $generate2dsprite 生成一个 3x3 法术表，里面包含法师施法、火球飞行和爆炸。
```

后果：

- 三类资产生命周期不同，进引擎后难以拆。
- projectile 需要移动，impact 需要在命中点播放，cast 需要跟随角色身体。
- 强行放一起会导致透明裁切和动画节奏都不自然。

正确替代：

```text
用 $generate2dsprite 生成 spell_bundle。
拆成 caster cast、projectile loop、impact burst 三个独立资产。
```

## 反模式 5：参考图只给路径

错误请求：

```text
用 $generate2dsprite 按 C:\art\hero.png 生成 idle 动画。
```

后果：

- Codex/图像生成没有真正看到参考图。
- 角色身份、配色、轮廓、服装标记会丢失。
- 输出经常像“同主题新角色”，不是同一个角色。

正确替代：

```text
先让 Codex 打开并显示本地参考图。
再请求：用刚才显示的图片作为视觉参考，保持轮廓、配色、脸部/眼睛、服装标记和材质风格，只改变 idle 动作。
```

## 反模式 6：地图道具风格写错

错误请求：

```text
用 $generate2dsprite 生成 16-bit 像素风石灯，用在 clean HD 森林地图里。
```

后果：

- 道具会和地图清晰度、材质、光照冲突。
- 放进地图时像来自另一个游戏。
- 后续 `$generate2dmap` 组合时风格会断裂。

正确替代：

```text
用 $generate2dsprite 生成 clean_hd 石灯 prop。
干净手绘 HD 2D 游戏资产风格，清晰轮廓，平滑表面，低噪声，不要像素风。
```

## 反模式 7：把大型或碰撞关键物体放进 square prop pack

错误请求：

```text
用 $generate2dsprite 生成 3x3 prop pack：桥、长平台、大树、城门、道路、梯子、房子、石墙、出口门。
```

后果：

- 大物体会被压缩到小格子里。
- 长条物体容易裁切或比例错误。
- 碰撞边界无法和美术对齐。
- 游戏地图里需要重复拼接的对象会很难用。

正确替代：

```text
compact 小物件可以用 3x3 prop pack。
桥、平台、道路、城门、大树、房子等对象应单独生成，或用 1x3/1x4 strip、custom wide cells、tileset-like atlas。
```

## 反模式 8：layout guide 被当成可见美术

错误请求：

```text
用这张 layout guide 生成 sprite，照着里面的框画。
```

后果：

- 输出可能带可见边框、中心线、标签、安全框。
- 后处理很难清理这些线。
- 生成图看似规整，但不是可用资产。

正确替代：

```text
Use the layout guide image just shown as a layout-only reference.
Use it only to understand rows, columns, invisible frame slots, centering, spacing, and safe padding.
Do not reproduce visible boxes, safe-area rectangles, center marks, labels, borders, or guide background.
```

## 反模式 9：用脚本或代码画最终 sprite

错误做法：

```text
用 PIL/Canvas/SVG 直接画一个角色 sprite，作为最终美术。
```

后果：

- 违反 `$generate2dsprite` 的核心规则。
- 结果通常是占位图或程序图形，不是 image_gen 生成的美术资产。
- 学不到该 skill 的真正工作流，也无法验证后处理流程。

正确替代：

```text
原始 sprite 美术必须由内置 image_gen 生成。
脚本只用于 layout guide、去背景、切帧、对齐、透明导出和 QC。
```

## 反模式 10：跳过 QC，只收最终图

错误做法：

```text
只看 sheet-transparent.png，觉得好看就直接进引擎。
```

后果：

- `edge_touch_frames`、比例漂移、脚底线不稳可能被漏掉。
- GIF 里才暴露的抖动会进入游戏。
- 碰撞盒、角色原点、动画状态机会变得难调。

正确替代：

```text
每次检查 transparent sheet、frame PNG、animation.gif 和 pipeline-meta.json。
发现碰边、比例漂移、主体缩小，就重生成或调整后处理参数。
```

## 反模式 11：把“看起来像素风”写得过头

错误请求：

```text
用 $generate2dsprite 生成 chunky 16-bit retro JRPG 像素风现代 UI 图标和 clean HD 道具。
```

后果：

- 所有资产都会被拉向复古块状风格。
- 地图道具、现代项目、clean HD 场景会显得粗糙。
- 资产风格失去项目一致性。

正确替代：

```text
只有用户或项目明确要复古像素时才写 16-bit、retro JRPG、chunky pixel-art。
clean HD 道具应明确写 clean_hd，不要像素风。
```

## 反模式 12：提示词太宽泛

错误请求：

```text
用 $generate2dsprite 做一个很酷的角色。
```

后果：

- Codex 很难判断资产类型、动作、视角和输出格式。
- 生成结果可能好看，但不一定能用。
- 后续返工会集中在最基本的规格上。

正确替代：

```text
用 $generate2dsprite 生成一个 side-view 火焰骑士 2x2 idle 动画。
clean pixel fantasy 风格，全身可见，红黑盔甲，火焰肩甲。
保持每帧同一身份、相同比例、稳定脚底锚点，背景纯 #FF00FF。
```

## 快速诊断表

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| GIF 抖动 | 原始横条漂移、脚底线不稳 | 改用多行网格，强调脚底锚点 |
| 攻击时角色变小 | body 和大范围 FX 放在同一格 | 拆出 slash fx / impact |
| 每行动作像不同角色 | 混合动作 atlas 一次生成 | 每个动作单独生成 |
| 道具放进地图很突兀 | art_style 选错 | 改成 `clean_hd` / `map_style` |
| 参考角色不像原图 | 参考图没有被显示或身份约束太少 | 先显示图，再列出要保留的特征 |
| 透明图边缘脏 | 洋红背景不纯或有渐变 | prompt 写纯 `#FF00FF`、无渐变 |
| 帧被裁切 | 主体或特效碰边 | 增加安全边距，必要时重生成 |

## 学习任务

拿你前面任意一个正确请求，故意写一个错误版本，然后预测后果。再把它改回正确版本。这个练习比单纯记规则更有效，因为你会开始看懂“坏图到底坏在哪里”。
