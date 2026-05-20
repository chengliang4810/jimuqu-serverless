# 图像裁剪（ArtCutterImg）

基于 `vue-img-cutter` 封装。用于头像/封面上传时的裁剪。

位置：`src/components/core/media/art-cutter-img/index.vue`

## 用法

```vue
<template>
  <ArtCutterImg
    v-model:imgUrl="imageUrl"
    :box-width="530"
    :box-height="300"
    :cut-width="360"
    :cut-height="200"
    :quality="1"
    :tool="true"
    :show-preview="true"
    :watermark-text="'My Watermark'"
    watermark-color="#ff0000"
    @error="handleError"
    @image-load-complete="handleLoadComplete"
  />
</template>

<script setup lang="ts">
import lockImg from '@imgs/lock/bg_dark.webp'

const imageUrl = ref(lockImg)

const handleError = (err: Error) => {
  ElMessage.error('裁剪失败')
}
const handleLoadComplete = (r: { url: string; width: number; height: number }) => {
  console.log('加载完成', r)
}
</script>
```

## 主要 Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `imgUrl` | - | 图片 URL，支持 `v-model:imgUrl` 双向绑定 |
| `boxWidth` / `boxHeight` | 700/458 | 整个工具容器尺寸 |
| `cutWidth` / `cutHeight` | 470/270 | 裁剪框尺寸 |
| `tool` | `true` | 是否显示工具栏（旋转/缩放） |
| `quality` | `0.9` | 输出质量 0-1 |
| `fileType` | `'png'` | 输出格式：png/jpeg/webp |
| `watermarkText` | - | 水印文字 |
| `watermarkColor` | `'#fff'` | 水印颜色 |
| `showPreview` | `true` | 是否显示预览 |
| `moveAble` | `true` | 裁剪框可移动 |
| `scaleAble` | `true` | 可缩放 |

## Emits

- `update:imgUrl(dataUrl)` — 裁剪完成返回 base64 DataURL
- `imageLoadComplete({ url, width, height })`
- `imageLoadError(err)`
- `error(err)`

## 上传 + 裁剪典型流程

```typescript
// 1. ElUpload 拿到 File
// 2. FileReader.readAsDataURL → 得到 base64
// 3. 传给 ArtCutterImg 的 imgUrl
// 4. 裁剪完成监听 update:imgUrl
// 5. base64 转 Blob → 提交到后端

const handleUpload = (file: File) => {
  const reader = new FileReader()
  reader.onload = () => {
    imageUrl.value = reader.result as string
  }
  reader.readAsDataURL(file)
}
```

## 踩坑

- `v-model:imgUrl` 双向绑定的是 base64 DataURL，体积大要警惕
- 跨域图片裁剪需要服务器 CORS 支持
- 水印参数需在初始化时就设，运行时改不生效
- 提交到后端前用 `fetch(dataUrl).then(r => r.blob())` 转 Blob 更高效
