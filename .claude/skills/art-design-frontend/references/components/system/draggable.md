# 拖拽（vue-draggable-plus）

项目用 `vue-draggable-plus` 库（非自封装）。

## 列表拖拽排序

```vue
<template>
  <VueDraggable v-model="list" :animation="150">
    <div
      v-for="item in list"
      :key="item.id"
      class="p-2.5 mb-2.5 cursor-move bg-active rounded"
    >
      {{ item.name }}
    </div>
  </VueDraggable>
</template>

<script setup lang="ts">
import { VueDraggable } from 'vue-draggable-plus'

const list = ref([
  { id: 1, name: '孙悟空' },
  { id: 2, name: '猪八戒' },
  { id: 3, name: '沙僧' }
])
</script>
```

## 配合 TransitionGroup 加动画

```vue
<VueDraggable v-model="list" target=".sort-list" :animation="200">
  <TransitionGroup name="fade" tag="ul" class="sort-list">
    <li v-for="item in list" :key="item.id">{{ item.name }}</li>
  </TransitionGroup>
</VueDraggable>
```

## 表格行拖拽

```vue
<VueDraggable target="tbody" v-model="list" :animation="150">
  <ArtTable :data="list" :columns="columns" />
</VueDraggable>
```

⚠️ `target="tbody"` 让 draggable 找到底层 tbody 容器（el-table 内部结构）。

## 指定拖拽手柄

```vue
<VueDraggable target="tbody" handle=".drag-handle" v-model="list" :animation="150">
  <ArtTable :data="list" :columns="columnsWithHandle" />
</VueDraggable>

<!-- columns 里某一列含 class="drag-handle" 的图标 -->
```

## 常用 Props

| Prop | 说明 |
| --- | --- |
| `modelValue` | 数据数组（v-model） |
| `target` | CSS 选择器，指定可拖拽容器 |
| `handle` | CSS 选择器，指定拖拽手柄 |
| `animation` | 动画 ms |
| `scroll` | 自动滚动 |
| `group` | 组名（同名组之间可互拖） |
| `disabled` | 禁用 |

## 跨容器拖拽

```vue
<VueDraggable v-model="listA" group="shared">…</VueDraggable>
<VueDraggable v-model="listB" group="shared">…</VueDraggable>
```

两个 `group` 同名即可互拖。

## 踩坑

- `v-model` 数组顺序直接被修改，要持久化记得调接口
- 与 TransitionGroup 配合需 `tag="ul"` 等
- 表格拖拽必须设 `target="tbody"`
- iOS Safari 部分场景需 `:longPolling` 或 `:fallbackOnBody`
- 大列表（>500 项）卡顿，考虑虚拟滚动 + 仅拖可见区
