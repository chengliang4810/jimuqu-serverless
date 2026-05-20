# 图标选择器（IconPicker）

让用户从大量 Iconify 图标中可视化挑一个。常见于菜单管理、Tag 配置等场景。

## 何时使用

- 让管理员配置菜单图标
- 让用户给标签、分类选图标
- 任何需要"图标输入"的场景

## 用法

> 项目里通常封装为 `ArtIconPicker` 或直接组合 ElPopover + ArtSvgIcon 网格实现。先看 `src/components/core/forms/` 下是否已有。

```vue
<template>
  <ArtIconPicker v-model="form.icon" />
</template>

<script setup lang="ts">
const form = ref({ icon: 'ri:home-line' })
</script>
```

## 常见配置

| Prop | 说明 |
| --- | --- |
| `modelValue` | 当前选中的图标名（如 `ri:user-line`） |
| `prefix` | 限制只显示某个库（如 `'ri'`） |
| `placeholder` | 触发器占位符 |
| `size` | 触发按钮大小 |
| `disabled` | 是否禁用 |

## 用法示例（系统菜单管理）

`src/views/system/menu/modules/menu-dialog.vue` 里通常这么用：

```vue
<ElFormItem label="图标" prop="icon">
  <ArtIconPicker v-model="formData.icon" />
</ElFormItem>
```

## 替代方案（如果项目没现成组件）

直接让用户输入 Iconify 名字 + 实时预览：

```vue
<template>
  <ElInput v-model="iconName" placeholder="如 ri:home-line">
    <template #prepend>
      <ArtSvgIcon :icon="iconName" />
    </template>
  </ElInput>
</template>
```

## 踩坑

- Iconify 全量图标 5w+，必须分页/虚拟滚动或限定前缀
- 选完一定要存完整名（含前缀），渲染时不要再加前缀
- 推荐固定前缀 `ri:`，保持视觉一致
