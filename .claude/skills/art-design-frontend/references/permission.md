# 权限管理（v-roles / v-auth / useAuth）

项目支持 **3 种权限机制**，按粒度从粗到细：

1. **v-roles 指令** — 基于角色（粗粒度，前端 + 后端模式通用）
2. **v-auth 指令** — 基于按钮权限码（后端模式专用）
3. **useAuth() hook** — 函数式判断（两种模式都能用，最灵活）

源码位置：
- `src/directives/core/roles.ts`
- `src/directives/core/auth.ts`
- `src/hooks/core/useAuth.ts`

## 前端模式 vs 后端模式

| 维度 | 前端模式 | 后端模式 |
| --- | --- | --- |
| 权限来源 | `userStore.info.buttons: string[]` | `route.meta.authList: { authMark, title }[]` |
| `v-auth` 可用 | ❌ | ✅ |
| `v-roles` 可用 | ✅ | ✅ |
| `useAuth().hasAuth()` 可用 | ✅（查 buttons） | ✅（查 authList） |
| 切换开关 | `useAppMode().isFrontendMode` | 同 |

## v-roles 指令（角色）

权限值来源：`useUserStore().info.roles: string[]`。

### 用法

```vue
<!-- 单角色 -->
<ElButton v-roles="'R_SUPER'">超级管理员可见</ElButton>

<!-- 多角色（任一满足即可） -->
<ElButton v-roles="['R_SUPER', 'R_ADMIN']">管理员可见</ElButton>

<!-- 普通元素也能用 -->
<div v-roles="['R_USER']">登录用户区</div>
```

### 行为

无权限时**直接从 DOM 移除**（不是 `display: none`）。不要和 `v-show` / `v-if` 混用。

## v-auth 指令（按钮权限码）

仅**后端模式**可用。权限值来源：当前路由的 `meta.authList`。

### 用法

```vue
<ElButton v-auth="'add'">新增</ElButton>
<ElButton v-auth="'edit'">编辑</ElButton>
<ElButton v-auth="'delete'">删除</ElButton>
<ElButton v-auth="'export'">导出</ElButton>
```

### 路由 meta 配置

```typescript
{
  path: 'menu',
  name: 'Menus',
  component: '/system/menu',
  meta: {
    title: 'menus.system.menu',
    roles: ['R_SUPER'],                 // 路由级角色（控制是否能进页面）
    authList: [                          // 按钮级权限码（控制能用哪些按钮）
      { title: '新增', authMark: 'add' },
      { title: '编辑', authMark: 'edit' },
      { title: '删除', authMark: 'delete' }
    ]
  }
}
```

## useAuth() hook（编程式）

需要在 `script` 里根据权限做判断时用：

```typescript
const { hasAuth } = useAuth()

// 直接条件渲染
if (hasAuth('add')) { /* ... */ }

// 在 template 中
<ElButton v-if="hasAuth('view')">查看</ElButton>
<ElButton :disabled="!hasAuth('publish')">发布</ElButton>
```

### 复合权限判断

```typescript
const { hasAuth } = useAuth()

const canBatch = computed(() =>
  hasAuth('edit') || hasAuth('delete') || hasAuth('export')
)
```

### 完整示例（按钮 + 下拉菜单 + 状态指示器）

来自 `src/views/examples/permission/button-auth/index.vue`：

```vue
<template>
  <!-- 条件渲染 -->
  <ElButton v-if="hasAuth('view')" type="primary">查看详情</ElButton>
  <ElButton v-else type="info" disabled>无查看权限</ElButton>

  <!-- 动态按钮状态 -->
  <ElButton
    :disabled="!hasAuth('publish')"
    :type="hasAuth('publish') ? 'success' : 'info'"
    @click="handlePublish"
  >
    {{ hasAuth('publish') ? '发布' : '无发布权限' }}
  </ElButton>

  <!-- 批量操作下拉 -->
  <ElDropdown @command="handleBatchAction" :disabled="!hasBatch">
    <ElButton>批量操作</ElButton>
    <template #dropdown>
      <ElDropdownMenu>
        <ElDropdownItem command="edit" :disabled="!hasAuth('edit')">批量编辑</ElDropdownItem>
        <ElDropdownItem command="delete" :disabled="!hasAuth('delete')">批量删除</ElDropdownItem>
      </ElDropdownMenu>
    </template>
  </ElDropdown>
</template>

<script setup lang="ts">
const { hasAuth } = useAuth()

const hasBatch = computed(() => hasAuth('edit') || hasAuth('delete'))

const handlePublish = () => {
  if (hasAuth('publish')) ElMessage.success('发布成功')
}
</script>
```

## 路由级权限（页面访问控制）

`router/guards/beforeEach.ts` 在每次路由切换时检查：

1. 用户是否登录
2. 当前路由 `meta.roles` 是否包含用户角色
3. 动态路由（后端模式）是否已注册
4. 用户信息是否已拉取

如果当前用户角色不在 `meta.roles` 里 → 跳转到 `/403`。

## 选用建议

| 场景 | 推荐方式 |
| --- | --- |
| 整个页面只能某角色看 | `meta.roles` |
| 页面里某些按钮要按角色控制 | `v-roles` |
| 页面里按"新增/编辑/删除/导出"等动作精确控制 | 后端模式 + `v-auth` 或 `useAuth` |
| 在 JS 逻辑里判断权限做分支 | `useAuth().hasAuth()` |
| 复杂复合权限（A 且 B 或 C） | `useAuth` + `computed` |

## 项目内案例

- `src/views/examples/permission/button-auth/index.vue` — 全方位演示
- `src/views/system/menu/index.vue` — 实战 v-auth
- `src/views/system/user/index.vue` — 综合应用

## 踩坑清单

| 问题 | 原因 | 修正 |
| --- | --- | --- |
| `v-auth` 不生效 | 当前是前端模式 | 改用 `v-roles` 或 `useAuth().hasAuth()` |
| 角色值大小写不对 | `R_SUPER` ≠ `r_super` | 严格按 userStore.info.roles 字面值 |
| 用 `v-show` 隐藏按钮被绕过 | v-show 只是 display:none | 改用指令，无权限会移除 DOM |
| 切换用户权限不变 | 指令在挂载时检查 | 切用户应清空 store + 重新登录 |
| `hasAuth` 返回 undefined | 没 destructure | `const { hasAuth } = useAuth()` |
| `meta.authList` 为空 | 后端没下发 | 在前端模式可改用 buttons 数组 |

## 反模式

❌ 在模板里用 `v-if="userStore.info.roles.includes('R_ADMIN')"` —— 写法冗长，应用 `v-roles`
❌ 用 `v-show` 隐藏无权限按钮 —— 应该移除 DOM，否则有 F12 绕过风险
❌ 把权限判断写在 setup 里赋给 `ref`，不会响应权限变化 —— 改用 `computed`
❌ 不在路由 meta 上配 roles，靠组件内层层判断 —— 应用守卫拦在路由级
