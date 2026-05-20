# 数字滚动（ArtCountTo）

用于 KPI、统计数字的动画呈现。位置：`src/components/core/text-effect/art-count-to/index.vue`。

## 用法

```vue
<template>
  <!-- 基础 -->
  <ArtCountTo :target="1000" :duration="2000" />

  <!-- 货币 -->
  <ArtCountTo :target="20000" prefix="¥" suffix="元" :decimals="2" />

  <!-- 千分位 -->
  <ArtCountTo :target="2023.45" :decimals="2" separator="," />

  <!-- 控制式 -->
  <ArtCountTo
    ref="countRef"
    :target="target"
    @started="onStart"
    @finished="onFinish"
  />
  <ElButton @click="countRef?.start(5000)">开始</ElButton>
  <ElButton @click="countRef?.pause()">暂停</ElButton>
  <ElButton @click="countRef?.reset()">重置</ElButton>
</template>
```

## Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `target` | **必填** | 目标值 |
| `duration` | `2000` | 动画时长 ms |
| `autoStart` | `true` | 自动开始 |
| `decimals` | `0` | 小数位（最多 10） |
| `decimal` | `'.'` | 小数点符号 |
| `separator` | `''` | 千分位分隔 |
| `prefix` | `''` | 前缀 |
| `suffix` | `''` | 后缀 |
| `easing` | `'easeOutExpo'` | 缓动函数 |
| `disabled` | `false` | 禁用动画 |

## Emits

- `started(value)` / `finished(value)` / `paused(value)` / `reset`

## ref 方法

- `start(target?)` / `pause()` / `reset(newTarget?)` / `stop()` / `setTarget(target)`

## 缓动函数选项

`linear` / `easeOutCubic` / `easeOutExpo`（默认）/ `easeOutSine` / `easeInOutCubic` ……（来自 `@vueuse/core` 的 `TransitionPresets`）

## 踩坑

- `target` 变化自动重新跑（如果 `autoStart`）
- 浮点数精度限制：`decimals` 太大会失真
- 暂停后从断点继续，不是从 0 重来
- 多个 CountTo 同屏时性能要求：用 `Intersection Observer` 进入视区再触发
