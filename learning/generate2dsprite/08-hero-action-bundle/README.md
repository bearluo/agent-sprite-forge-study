# 08 - Hero Action Bundle

## 目标

学习可控主角多动作资产包。这里是 `$generate2dsprite` 最重要也最容易踩坑的功能之一。

## 推荐请求

```text
用 $generate2dsprite 生成一个 side-view 赛博忍者 hero_action_bundle。
需要 idle、run、attack body、jump 四组身体动作。
attack body 不要包含大范围刀光、飞行剑气、命中特效或 detached dust。
另外单独生成 slash fx 和 hit impact。
所有身体动作保持同一角色身份、相同身高比例、稳定脚底锚点。
```

## 正确拆分

- `idle`：通常 `2x2`
- `run`：`2x2` 或 `2x3`
- `attack body`：通常 `2x2`，身体和武器为主
- `jump`：通常 `2x2`
- `slash fx`：单独 `fx`
- `hit impact`：单独 `impact`

## 禁忌

不要请求：

```text
生成一张 4x4 图，第一行 idle，第二行 run，第三行 attack，第四行 jump。
```

这种混合动作 atlas 应该由通过 QC 的独立动作表后续组装，而不是由 `image_gen` 一次性生出来。

## 检查清单

- 所有动作是否像同一个角色？
- attack 是否没有把身体缩小？
- run 和 idle 的身高是否接近？
- FX 是否可独立叠加？
