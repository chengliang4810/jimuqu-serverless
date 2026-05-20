# 水印（Element Plus ElWatermark + 全局开关）

项目直接用 Element Plus 的 `ElWatermark`，并在 `settingStore` 里挂了一个 `watermarkVisible` 控制全局水印。

## 单页面水印

```vue
<ElWatermark content="Art Design Pro" :font="{ color: 'rgba(128,128,128,0.2)' }">
  <div style="height: 200px"></div>
</ElWatermark>

<!-- 多行 -->
<ElWatermark
  :content="['Art Design Pro', '机密文件']"
  :font="{ fontSize: 16, color: 'rgba(128,128,128,0.2)' }"
>
  <div style="height: 200px"></div>
</ElWatermark>

<!-- 图片 -->
<ElWatermark :image="logoUrl" :opacity="0.2" :width="80" :height="20">
  <div style="height: 200px"></div>
</ElWatermark>

<!-- 自定义样式 -->
<ElWatermark
  content="敏感数据"
  :font="{ fontSize: 20, color: 'rgba(255,0,0,0.3)' }"
  :rotate="-22"
  :gap="[100, 100]"
>
  <div style="height: 200px"></div>
</ElWatermark>
```

## 全局水印

布局中已经挂了 `ElWatermark` 包裹全屏。开关用 settingStore：

```typescript
const settingStore = useSettingStore()
settingStore.setWatermarkVisible(true)   // 显示
settingStore.setWatermarkVisible(false)  // 隐藏
```

或在主题配置面板里点。

## 常用 Props

| Prop | 类型 | 说明 |
| --- | --- | --- |
| `content` | string \| string[] | 文字内容（数组多行） |
| `image` | string | 图片 URL |
| `font` | `{ fontSize, color, fontFamily, fontWeight }` | 字体 |
| `rotate` | number | 旋转角度（默认 -22） |
| `gap` | `[number, number]` | XY 间距 |
| `offset` | `[number, number]` | XY 偏移 |
| `zIndex` | number | 层级（默认 3100） |
| `width` / `height` | number | 单个水印块尺寸 |

## 用 ArtWatermark 简化封装（如有）

```vue
<ArtWatermark content="My App" visible :font-size="14" font-color="rgba(128,128,128,0.2)" />
```

## 踩坑

- 水印用 `pointer-events: none` 不会阻挡点击
- 防绕过：浏览器禁用 JS 后水印失效，敏感页面要后端配合
- 全屏水印 `z-index` 默认 3100，要盖在 modal 之上需调高
- 颜色用 rgba 控制透明度，不要用 opacity（会让水印图片虚化）
