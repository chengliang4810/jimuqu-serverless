# 文字滚动（ArtTextScroll）

位置：`src/components/core/text-effect/art-text-scroll/index.vue`。用于公告条、滚动通知等。

## 用法

```vue
<!-- 基础 -->
<ArtTextScroll text="欢迎使用 Art Design Pro" />

<!-- 主题色 -->
<ArtTextScroll type="success" text="操作成功" />
<ArtTextScroll type="warning" text="注意事项" />
<ArtTextScroll type="danger" text="紧急通知" />

<!-- 自定义速度和方向 -->
<ArtTextScroll text="慢速向右" :speed="30" direction="right" />

<!-- 仅溢出时才滚动 -->
<ArtTextScroll text="短文本" :always-scroll="false" />

<!-- 竖向滚动 -->
<ArtTextScroll direction="up" :speed="30" text="向上滚动" />

<!-- HTML 内容（含链接） -->
<ArtTextScroll text="点击 <a href='https://example.com' target='_blank'>查看详情</a>" />

<!-- 可关闭 -->
<ArtTextScroll text="可关闭通知" show-close @close="onClose" />
```

## Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `text` | `''` | 滚动文本（支持 HTML） |
| `direction` | `'left'` | `left` / `right` / `up` / `down` |
| `speed` | `80` | 像素/秒 |
| `width` | `'100%'` | |
| `height` | `'36px'` | |
| `pauseOnHover` | `true` | 鼠标悬停暂停 |
| `type` | `'theme'` | `theme` / `primary` / `secondary` / `success` / `warning` / `danger` / `info` |
| `showClose` | `false` | 显示关闭按钮 |
| `alwaysScroll` | `true` | 即使未溢出也滚 |

## Emits

- `close()` — 点击关闭

## 踩坑

- 方向改变后会重计算尺寸，可能有一帧抖
- `text` 含 HTML 时注意 XSS
- 短文本 + `alwaysScroll=true`：会形成"循环字"效果，可能不是预期
- 竖向滚动的 `height` 要大一些（默认 36px 看不全多行）
