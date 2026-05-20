# 二维码（qrcode.vue）

项目直接用 `qrcode.vue` 库（不是项目自封装）。

## 用法

```vue
<template>
  <!-- SVG 渲染 -->
  <QrcodeVue
    :value="url"
    :size="160"
    level="H"
    render-as="svg"
    :margin="0"
    background="#ffffff"
    foreground="#000000"
  />

  <!-- Canvas + 自定义颜色 -->
  <QrcodeVue
    :value="url"
    :size="160"
    level="H"
    render-as="canvas"
    background="#f0f0f0"
    foreground="#4080ff"
  />

  <!-- 带 Logo -->
  <QrcodeVue
    :value="url"
    :size="160"
    level="H"
    render-as="canvas"
    :image-settings="{
      src: logoUrl,
      width: 40,
      height: 40,
      excavate: true
    }"
  />
</template>

<script setup lang="ts">
import QrcodeVue from 'qrcode.vue'
import type { Level, RenderAs, ImageSettings } from 'qrcode.vue'

const url = ref('https://www.artd.pro')
</script>
```

## Props

| Prop | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `value` | string | **必填** | 二维码内容 |
| `size` | number | `100` | 像素 |
| `level` | `'L' \| 'M' \| 'Q' \| 'H'` | `'L'` | 纠错级别（推荐 H） |
| `renderAs` | `'svg' \| 'canvas' \| 'img'` | `'canvas'` | 渲染方式 |
| `margin` | number | `0` | 边距 |
| `background` | string | `'#fff'` | 背景色 |
| `foreground` | string | `'#000'` | 前景色 |
| `imageSettings` | object | - | Logo 配置 |

## ImageSettings

```typescript
{
  src: string         // Logo URL
  width: number       // 像素
  height: number
  excavate?: boolean  // 是否挖空背景
}
```

## 选用

- **`renderAs`**：Canvas 性能更好；SVG 易二次缩放、易导出；img 是 SVG 转图片
- **`level`**：H（30% 纠错）最稳定，加 Logo 必选；L（7%）最小
- **Logo 大小**：建议不超过二维码的 1/5，否则识别率下降

## 踩坑

- 内容超长（>200 字符）扫码慢，建议存短链
- Logo 边缘要留空白圈（用 `excavate: true`）
- 在暗色背景下，前景色用浅色（不是反转 background/foreground）
- 二维码不会自动响应主题色变化，要手动绑定 `var(--art-primary)`
