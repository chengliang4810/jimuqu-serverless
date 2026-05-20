# 右键菜单（ArtMenuRight）

位置：`src/components/core/others/art-menu-right/index.vue`。原生 Vue 实现，无第三方依赖。

## 用法

```vue
<template>
  <ElButton @contextmenu.prevent="showMenu">右键我</ElButton>

  <ArtMenuRight
    ref="menuRef"
    :menu-items="menuItems"
    :menu-width="180"
    @select="onSelect"
    @show="onShow"
    @hide="onHide"
  />
</template>

<script setup lang="ts">
import type { MenuItemType } from '@/components/core/others/art-menu-right/index.vue'

const menuRef = ref<InstanceType<typeof ArtMenuRight>>()

const menuItems = computed<MenuItemType[]>(() => [
  { key: 'copy', label: '复制', icon: 'ri:file-copy-line' },
  { key: 'paste', label: '粘贴', icon: 'ri:capsule-line' },
  { key: 'cut', label: '剪切', icon: 'ri:clipboard-line', showLine: true },
  {
    key: 'export',
    label: '导出',
    icon: 'ri:export-line',
    children: [
      { key: 'exportExcel', label: '导出 Excel', icon: 'ri:file-excel-2-line' },
      { key: 'exportPdf', label: '导出 PDF', icon: 'ri:file-pdf-2-line' }
    ]
  },
  { key: 'delete', label: '删除', icon: 'ri:delete-bin-line' },
  { key: 'disabled', label: '禁用项', icon: 'ri:close-circle-line', disabled: true }
])

const showMenu = (e: MouseEvent) => {
  e.preventDefault()
  nextTick(() => menuRef.value?.show(e))
}

const onSelect = (item: MenuItemType) => {
  ElMessage.success(`点击：${item.label}`)
}

const onShow = () => console.log('显示')
const onHide = () => console.log('隐藏')
</script>
```

## MenuItemType

```typescript
interface MenuItemType {
  key: string                    // 唯一标识
  label: string                  // 显示文本
  icon?: string                  // Iconify 图标名
  disabled?: boolean             // 禁用
  showLine?: boolean             // 之后显示分割线
  children?: MenuItemType[]      // 子菜单
}
```

## Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `menuItems` | **必填** | 菜单数组 |
| `menuWidth` | `120` | 菜单宽 |
| `submenuWidth` | `150` | 子菜单宽 |
| `itemHeight` | `32` | 每项高 |
| `boundaryDistance` | `10` | 离屏幕边的距离 |
| `borderRadius` | `6` | 圆角 |
| `animationDuration` | `100` | 动画 ms |

## Emits

- `select(item)` — 点击菜单项
- `show()` / `hide()`

## ref 方法

- `show(e: MouseEvent)` — 在鼠标位置显示
- `hide()`
- `visible` — 当前可见状态

## 踩坑

- 必须 `@contextmenu.prevent` 阻止浏览器原生菜单
- 子菜单建议不超过 2 级
- Esc 自动关闭
- 多个区域用同一个 menu 实例，靠 `select` 里的逻辑分支即可
