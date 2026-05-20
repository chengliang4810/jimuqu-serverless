# 横幅模版

参考文件：`src/views/template/banners/index.vue`

用于：仪表盘顶部欢迎条、活动公告条、信息提示等。

## 可用 Banner 类型

| 组件/写法 | 适用 |
| --- | --- |
| `ArtBanner` 项目封装 | 标题 + 描述 + 操作按钮 + 配图 |
| 自定义 `<div class="banner-xxx">` | 完全自由设计 |

## 标准用法（项目内封装）

```vue
<ArtBanner
  title="欢迎回来，亮哥"
  description="今天有 3 个待办事项需要处理"
  :actions="[
    { label: '查看待办', type: 'primary', onClick: goToTodo },
    { label: '忽略', type: 'default', onClick: dismiss }
  ]"
  image="@imgs/banner/welcome.png"
/>
```

## 自定义渐变 Banner

```vue
<template>
  <div class="banner gradient-banner">
    <div class="banner-content">
      <h2 class="text-2xl font-bold text-white">活动促销</h2>
      <p class="text-white/80 mt-2">限时折扣，立即查看</p>
      <ElButton type="primary" class="mt-4">立即参与</ElButton>
    </div>
    <img src="@imgs/banner/promo.png" alt="" class="banner-image" />
  </div>
</template>

<style scoped lang="scss">
.gradient-banner {
  position: relative;
  height: 200px;
  padding: 24px;
  border-radius: var(--custom-radius);
  background: linear-gradient(135deg, var(--art-primary), var(--art-secondary));
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.banner-image {
  position: absolute;
  right: 0;
  bottom: 0;
  height: 100%;
  opacity: 0.3;
}
</style>
```

## 文字滚动 Banner（公告条）

```vue
<ArtTextScroll
  type="warning"
  text="系统将于明日 0 点进行维护，预计 2 小时"
  show-close
  @close="dismissNotice"
/>
```

详见 `references/components/system/text-scroll.md`。

## 踩坑

- 渐变色用 CSS 变量组合（`var(--art-primary)` 等），保持主题一致
- 图片建议 PNG 透明背景或 webp
- 移动端要响应式调整高度和图片显示
- 文案不要过长，超出后体验差
