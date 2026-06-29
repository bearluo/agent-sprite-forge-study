# 07 - 特效拆分

## 目标

理解为什么可控主角的身体动画要和大范围 FX 分开。

## 错误倾向

不要让主角 attack sheet 同时包含巨大刀光、命中特效、飞行波、爆炸。这样会让固定格子里的身体被缩小，进引擎后手感很差。

## 正确请求：身体动画

```text
用 $generate2dsprite 生成一个 side-view 火焰剑士 2x2 attack body 动画。
只包含身体和近身武器动作，不要 detached slash arc，不要火焰波，不要 impact burst。
身体高度和脚底锚点要适合与 idle/run 共用。
```

## 正确请求：刀光 FX

```text
用 $generate2dsprite 生成一个 side-view 火焰弧形 slash fx。
2x2 动画，橙红火焰刀光，适合叠加在剑士攻击前方。
透明导出，主体居中，背景纯 #FF00FF。
```

## 正确请求：命中 impact

```text
用 $generate2dsprite 生成一个 2x2 hit impact spark。
火花从接触点扩张到峰值再消散，适合近战命中反馈。
```

## 学习点

- body sheet 保持角色身体比例。
- FX sheet 负责视觉冲击。
- 引擎里把它们按时间和位置叠加。
