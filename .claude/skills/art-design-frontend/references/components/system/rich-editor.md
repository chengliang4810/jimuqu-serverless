# 富文本编辑器（ArtWangEditor）

基于 wangEditor 5。位置：`src/components/core/forms/art-wang-editor/index.vue`。

## 用法

```vue
<template>
  <ArtWangEditor
    ref="editorRef"
    v-model="content"
    height="400px"
    placeholder="请输入内容..."
    :exclude-keys="['fontFamily']"
  />

  <div v-html="content"></div>
</template>

<script setup lang="ts">
const editorRef = ref()
const content = ref(`<p>初始内容</p>`)

const setDemo = () => editorRef.value?.setHtml('<h1>设置的内容</h1>')
const clearContent = () => editorRef.value?.clear()
const getContent = () => console.log(editorRef.value?.getHtml())
</script>
```

## Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `modelValue` | - | HTML 字符串（v-model） |
| `height` | `'500px'` | 编辑器高度 |
| `toolbarKeys` | 完整工具栏 | 工具栏按键数组，传值即覆盖默认 |
| `insertKeys` | - | `{ index, keys: [] }` 在指定位置插入新工具 |
| `excludeKeys` | `['fontFamily']` | 排除某些工具 |
| `mode` | `'default'` | `'default'` 或 `'simple'` |
| `placeholder` | `'请输入内容...'` | |
| `uploadConfig` | - | 上传配置 |

## 简化工具栏示例

```typescript
const simpleToolbarKeys = [
  'bold', 'italic', 'underline', '|',
  'bulletedList', 'numberedList', '|',
  'insertLink', 'insertImage', '|',
  'undo', 'redo'
]
```

`'|'` 是分隔符。

## ref 暴露的方法

- `getEditor()` — 拿到 wangEditor 实例
- `setHtml(html)` / `getHtml()` / `clear()` / `focus()`

## 图片上传配置

```typescript
const uploadConfig = {
  server: '/api/upload',
  fieldName: 'file',
  maxFileSize: 5 * 1024 * 1024,
  meta: {
    token: userStore.accessToken
  },
  onSuccess(file, res) {
    return res.data.url
  }
}
```

## 踩坑

- **存储格式是 HTML 字符串**，不是 JSON
- 渲染时用 `v-html`，注意 XSS（后端要做内容清洗）
- 切换主题不会自动改编辑器样式，需要自己用 CSS 变量覆盖
- 编辑器初始化是异步的，setup 里直接调方法会失败，要等 `onMounted` 或 watch ref
- 富文本图片 base64 内嵌会让数据库炸，必须配上传服务器
