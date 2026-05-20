# 视频播放器（ArtVideoPlayer）

基于 `xgplayer`（字节）。位置：`src/components/core/media/art-video-player/index.vue`。

## 用法

```vue
<template>
  <div class="max-w-150">
    <ArtVideoPlayer
      player-id="my-video-1"
      :video-url="videoUrl"
      :poster-url="posterUrl"
      :autoplay="false"
      :volume="1"
      :playback-rates="[0.5, 1, 1.5, 2]"
    />
  </div>
</template>

<script setup lang="ts">
import poster from '@imgs/lock/bg_dark.webp'

const videoUrl = ref('https://example.com/video.mp4')
const posterUrl = ref(poster)
</script>
```

## Props

| Prop | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `playerId` | string | **必填** | 容器 ID，必须唯一 |
| `videoUrl` | string | - | 视频源 |
| `posterUrl` | string | - | 封面 |
| `autoplay` | boolean | `false` | 自动播放 |
| `volume` | number | `1` | 音量 0-1 |
| `playbackRates` | number[] | - | 可选倍速 |
| `loop` | boolean | `false` | 循环播放 |
| `muted` | boolean | `false` | 静音 |
| `commonStyle` | object | - | 自定义样式 |

## 踩坑

- `playerId` 必须唯一，**同一页面多个播放器要用不同 ID**
- 组件卸载时自动销毁播放器实例
- 浏览器自动播放策略：移动端通常需要 `muted` 才能 autoplay
- HLS / DASH 需要额外引入 xgplayer 插件
- 同源策略：跨域视频需服务器开 CORS
