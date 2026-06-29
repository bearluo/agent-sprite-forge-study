# $generate2dsprite Prompt Template

```text
用 $generate2dsprite 生成 [资产类型] 的 [动作/资产包]。

主题：
[描述角色、怪物、道具、法术或特效]

视角：
[topdown / side / 3/4]

风格：
[pixel_art / clean_hd / pixel_inspired / retro_pixel / map_style / project-native]

输出：
[single_asset / 2x2 / 2x3 / 3x3 / 4x4 / spell_bundle / hero_action_bundle]

约束：
- 背景纯 #FF00FF。
- 不要文字、标签、边框、UI。
- 每帧保持同一身份、相同比例、同一包围盒。
- 主体完整留在每个格子内，不要碰边。
- 输出透明 PNG、切帧、GIF 预览和元数据。

如果是可控主角攻击：
- body 动画不要包含大范围刀光、projectile、impact burst、muzzle flash 或 detached dust。
- 宽特效请拆成单独 fx/projectile/impact。
```

## Wrong Prompt Checklist

写请求前，先检查自己有没有不小心写出这些反模式：

```text
不要这样写：
- 生成一个 1x4 主角 idle 原始横条。
- 生成一张 4x4，第一行 idle，第二行 run，第三行 attack，第四行 jump。
- 主角 attack body 里同时包含巨大刀光、projectile 和 impact burst。
- 按 C:\path\reference.png 生成同款角色，但没有先让 Codex 显示图片。
- clean HD 地图道具却写成 16-bit retro pixel。
- 把桥、平台、大树、房子、城门塞进 3x3 小道具包。
- 用 layout guide 的可见格线当作最终美术参考。
- 只要 sheet-transparent.png，不检查 frames、GIF 和 pipeline-meta.json。
```

后果通常是：角色漂移、比例不一致、身体被特效挤小、参考身份丢失、地图风格冲突、碰撞无法对齐、透明导出带脏边、进引擎后返工。
