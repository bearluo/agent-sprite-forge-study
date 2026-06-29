# $generate2dsprite 学习路线

这个目录用于系统学习 `$generate2dsprite` 的全部功能。建议按编号顺序练习，每一步都实际生成一次素材，并把输出文件放到对应章节目录下。

## 你要先建立的心智模型

`$generate2dsprite` 不是单纯的脚本命令，而是一套 Codex 工作流：

1. 你用自然语言描述想要的 2D 游戏资产。
2. Codex 推断资产类型、动作、视角、网格、帧数、bundle 拆分方式。
3. Codex 用内置 `image_gen` 生成洋红背景原图。
4. 本地 Python 脚本只负责后处理：去洋红、切帧、对齐、导出透明 PNG/GIF、生成 QC 元数据。
5. 你检查输出，必要时让 Codex 重生成或调整后处理参数。

## 学习目录

如果你想按一次学习会话走前半程，直接看：

- [sessions/first-half-walkthrough.md](./sessions/first-half-walkthrough.md)

| 阶段 | 目录 | 重点 |
| --- | --- | --- |
| 0 | [00-overview](./00-overview/README.md) | 参数、输出、常见术语 |
| 1 | [01-single-asset](./01-single-asset/README.md) | 静态角色、NPC、道具 |
| 2 | [02-basic-animation-grid](./02-basic-animation-grid/README.md) | `2x2` / `2x3` 基础动画 |
| 3 | [03-locomotion](./03-locomotion/README.md) | `walk` / `run` / `hover` |
| 4 | [04-player-sheet](./04-player-sheet/README.md) | `4x4` 四方向主角行走表 |
| 5 | [05-creature-and-boss](./05-creature-and-boss/README.md) | 怪物、召唤兽、Boss |
| 6 | [06-spell-bundle](./06-spell-bundle/README.md) | `cast` + `projectile` + `impact` |
| 7 | [07-fx-splitting](./07-fx-splitting/README.md) | 刀光、子弹、命中特效拆分 |
| 8 | [08-hero-action-bundle](./08-hero-action-bundle/README.md) | 可控主角多动作资产包 |
| 9 | [09-props-and-map-assets](./09-props-and-map-assets/README.md) | 地图道具、clean HD、prop pack 判断 |
| 10 | [10-reference-workflow](./10-reference-workflow/README.md) | 参考图、角色一致性、进化变体 |
| 11 | [11-layout-guide](./11-layout-guide/README.md) | layout guide 的使用场景 |
| 12 | [12-postprocess-and-qc](./12-postprocess-and-qc/README.md) | 后处理、透明导出、质量检查 |
| 13 | [13-final-capstone](./13-final-capstone/README.md) | 综合练习：完整小角色包 |
| 14 | [14-anti-patterns](./14-anti-patterns/README.md) | 错误用法、后果、替代写法 |

## 最常用请求模板

```text
用 $generate2dsprite 生成一个 [资产类型] 的 [动作] 动画。
视角是 [topdown/side/3/4]，风格是 [pixel_art/clean_hd/pixel_inspired/retro_pixel]。
主题：[角色或物体描述]。
要求输出透明 PNG、切帧和 GIF 预览。
```

更专业一点可以补充：

```text
保持每一帧同一角色身份、相同比例、同一包围盒。
背景使用纯 #FF00FF，不要文字、标签、边框、UI。
主体完整留在每个格子内，不要碰到格子边缘。
```

## 关键规则

- 角色、怪物、NPC、主角身体动画默认不要用原始 `1x4` 横条，优先 `2x2`、`2x3`、`3x3` 等多行网格。
- 可控主角的多个动作不要塞进一张原始大图。应先分别生成 idle、run、attack、jump 等动作，再按需组 atlas。
- 主角攻击身体动画默认不带大刀光、子弹、爆炸、命中特效。这些应拆成 `fx`、`projectile`、`impact`。
- 参考图必须先让 Codex 看见图片，再让 `$generate2dsprite` 保持身份、配色、轮廓和材质语言。
- `layout guide` 只控制格子、间距和安全边距，不负责创意设计。

## 错误用法速查

| 错误用法 | 直接后果 | 正确替代 |
| --- | --- | --- |
| 让角色、怪物、NPC 原始生成 `1x4` 横条 | 主体横向漂移，裁切不稳，GIF 抖动明显 | 先生成 `2x2` 或 `2x3`，通过 QC 后再组横条 |
| 一张原图塞 idle、run、attack、jump | 每行像不同角色，比例不统一，进引擎难对齐 | 使用 `hero_action_bundle`，每个动作单独生成 |
| 主角攻击 body 带巨大刀光或爆炸 | 身体被特效包围盒挤小，攻击手感和碰撞点都不稳 | body、slash fx、impact 分开生成 |
| 用代码或脚本画最终 sprite | 违反 skill 规则，画面会像占位图，无法得到 image_gen 的美术质量 | 原始美术必须来自内置 `image_gen` |
| 参考图只写路径，不让 Codex 看图 | 模型无法真正保留身份，结果会随机重设计 | 先显示参考图，再声明要保留哪些身份特征 |
| clean HD 地图道具写成 16-bit 像素风 | 道具和地图风格冲突，放进地图会突兀 | 明确 `clean_hd`，并写“不要像素风” |
| 把桥、平台、大树、门塞进 `3x3` 小道具包 | 大物体被裁切或缩得很小，碰撞无法使用 | 大型或碰撞关键物体单独生成或用 strip/custom grid |
| layout guide 当成美术参考 | 输出复制格线、框、标记，素材不可用 | 只把 guide 当布局参考，明确不要复制可见线条 |
| 只看好不好看，不看 `pipeline-meta.json` | 边缘触碰、比例漂移、对齐问题会进到游戏里 | 每次检查透明图、帧、GIF、元数据 |

## 每次练习后的检查清单

- 是否生成了 `sheet-transparent.png` 或等价透明图？
- 是否有每帧 PNG？
- 是否有 `animation.gif` 或方向 GIF？
- 是否保留了 `prompt-used.txt`？
- 是否有 `pipeline-meta.json`？
- 是否有帧碰到边缘？
- 主体比例是否在各帧中漂移？
- 对主角身体动画来说，攻击帧身体是否被宽特效挤小？

## 建议节奏

先跑完 1、2、4、6 四个阶段，你就会理解 80% 的使用方式。然后再学 8、10、11、12 和 14，这些是做生产级素材时最有价值的部分。
