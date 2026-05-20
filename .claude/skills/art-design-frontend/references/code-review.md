# 代码审查检查清单

适用场景：审查已有 Vue/TS 代码，找出与项目规范不一致的地方并修正。

## 使用方式

收到审查请求时：

1. 先 Read 待审查文件
2. 按下面"分级清单"从严重到轻微逐项扫描
3. 对每条违规给出：**问题 + 当前位置 + 推荐改法**
4. 修正时优先动结构性问题（命名、类型、自动导入），样式与命名收尾再做

## A 级 - 结构性问题（必须修）

### A1. 错误使用 import

❌ 这些写法是冗余/错误的：

```typescript
import { ref, computed, watch, onMounted } from 'vue'        // 冗余
import { defineStore, storeToRefs } from 'pinia'             // 冗余
import { useRouter, useRoute } from 'vue-router'             // 冗余
import { ElButton, ElDialog, ElMessage } from 'element-plus' // 冗余
import { ArtTable } from '@/components/...'                   // 冗余
import type { Api } from '@/types/api/api.d.ts'              // 错误，Api 是全局
```

✅ 正确：直接使用，不写 import。

需要 import 的是：
- 自定义业务组件（`UserDialog`、`ProductSearch`）
- hook（`useTable`、`useTheme`）
- api 函数（`fetchGetUserList`）
- Element 类型而非组件本身（`import type { FormInstance } from 'element-plus'`）
- enum、工具函数、store

### A2. 类型放在 Api 命名空间外

❌ 单独的 interface 定义在 `src/types/api/api.d.ts` 之外，或没有放进 `Api.<业务>.<类型>` 结构。

✅ 所有后端相关类型必须在 `declare namespace Api { namespace <业务> { ... } }` 里。

### A3. 列表页未使用 useTable

❌ 列表页直接 `axios.get` 或自己维护 `data` / `loading` / `pagination` 状态。

✅ 必须用 `useTable({ core: { apiFn, apiParams, columnsFactory } })`。

### A4. Options API / 非 setup 写法

❌ `export default { data() { ... }, methods: { ... } }`

✅ `<script setup lang="ts">` 形式。

### A5. 缺少 defineOptions

❌ 组件没写 `defineOptions({ name: '...' })`。会导致 keep-alive 缓存失败、devtools 显示不正常。

✅ 每个组件主文件都要写，名字 PascalCase。

## B 级 - 规范一致性（强烈建议修）

### B1. 命名违规

| 错误 | 正确 |
| --- | --- |
| 文件名 `UserDialog.vue` | `user-dialog.vue` |
| 通用组件 `Table.vue` | `art-table` 系列 |
| api 函数 `getUserList` | `fetchGetUserList` |
| hook 函数 `tableData` | `useTable` |
| 常量 `userStatus` | `USER_STATUS_CONFIG` |
| Enum `userRole` | `UserRoleEnum` |

### B2. 硬编码颜色

❌ `color: #5D87FF` / `background: rgba(0,0,0,0.05)` / `border-color: #e2e8ee`

✅ 走 CSS 变量：

```scss
color: var(--art-primary);
background: var(--art-hover-color);
border-color: var(--default-border);
```

常用变量速查：
- 主色：`--art-primary`、`--art-secondary`
- 状态色：`--art-success`、`--art-warning`、`--art-danger`、`--art-info`
- 灰阶：`--art-gray-100` 到 `--art-gray-900`
- 边框：`--default-border`、`--default-border-dashed`
- 背景：`--default-bg-color`、`--default-box-color`
- 交互：`--art-hover-color`、`--art-active-color`
- 圆角：`var(--custom-radius)`

### B3. 样式没 scoped

❌ `<style lang="scss">` 没有 scoped，污染全局。

✅ 组件样式 `<style scoped lang="scss">`，全局样式放 `src/assets/styles/`。

### B4. 跨穿透写法不规范

❌ `/deep/`、`::v-deep` 老写法

✅ `:deep(.xxx)` Vue 3 写法

### B5. 没有遵循文件落位

| 错误位置 | 正确位置 |
| --- | --- |
| 页面专用组件放在 `components/` | 页面同级 `modules/` 里 |
| 跨页面通用组件放在某个页面下 | `components/core/` |
| API 函数散落在页面里 | 统一到 `src/api/<模块>.ts` |
| 请求类型散落 | 统一到 `src/types/api/api.d.ts` |

## C 级 - 可读性/可维护性（建议修）

### C1. Props/Emits 写法不规范

❌

```typescript
const props = defineProps({
  modelValue: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue'])
```

✅

```typescript
interface Props {
  modelValue: string
}
interface Emits {
  (e: 'update:modelValue', value: string): void
}
const props = withDefaults(defineProps<Props>(), { modelValue: '' })
const emit = defineEmits<Emits>()
```

### C2. 双向绑定不规范

❌ 在子组件里直接修改 props

✅ computed 封装：

```typescript
const dialogVisible = computed({
  get: () => props.visible,
  set: (v) => emit('update:visible', v)
})
```

### C3. 表格列用 slot 写复杂逻辑

❌ 在模板里写大量 `<template #default="{ row }">`，导致 useTable 无法控制列。

✅ 用 columnsFactory 里的 `formatter: (row) => h(...)` 渲染。

### C4. 注释/中文写法不一致

项目里普遍中文注释、中文文案。新增代码保持一致，不要混入英文 console 或 placeholder。

### C5. 写了不该写的"修复"

不要修改：
- `src/utils/http/`：请求封装
- `src/router/`：除非显式新增路由
- `src/store/modules/setting.ts`：除非显式调整主题
- `vite.config.ts` / `tsconfig.json` / `eslint.config.mjs`

## 输出审查报告的模板

```markdown
## 审查结果：<文件路径>

### A 级问题
1. **冗余 import（行 8）**：`ref` / `computed` 已自动导入，删除该行。
2. **类型未放入 Api 命名空间（行 23）**：`interface ProductListItem` 应迁移到 `src/types/api/api.d.ts` 的 `namespace Api { namespace Product { ... } }`。

### B 级问题
1. **硬编码颜色（行 65）**：`color: #4d5875` → `var(--art-gray-700)`
2. **文件名规范（文件名）**：`UserList.vue` → `index.vue`（放到 `views/system/user/`）

### C 级问题
1. **Props 写法（行 32）**：建议改用 `withDefaults(defineProps<Props>(), { ... })`

### 建议下一步
按 A → B → C 顺序修改。
```

## 常见误判（不要标记为问题）

- `import type { FormInstance, FormRules } from 'element-plus'`：类型 import 是必要的
- `import ArtButtonTable from '@/components/...'`：当组件出现在 `h()` 函数中（非模板）需要显式 import
- 自定义业务组件的 import（`UserSearch`、`UserDialog`）：项目惯例显式 import
- 中文注释/字符串：项目主语言就是中文
