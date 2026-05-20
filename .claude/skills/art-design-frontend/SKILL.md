---
name: art-design-frontend
description: 当在 jimuqu-serverless/frontend 目录（或任何基于 Art Design Pro 模板的 Vue3 项目）下开发前端代码时使用。涵盖新增 CRUD 页面、编写可复用组件、定义 API 与 TypeScript 类型、使用 useTable / ArtSearchBar 等核心 hook 与组件、配置权限（v-roles / v-auth / useAuth）、调用项目内置组件库（图标、二维码、富文本、Excel、视频播放器、数字滚动、水印、右键菜单、拖拽、文字滚动、礼花、图像裁剪）、套用系统模版（卡片、横幅、图表、地图、聊天、日历、定价）、修改主题/系统/路由/菜单配置，以及对已有 Vue/TS 代码做规范审查。只要用户提到"加个页面"、"做个管理页"、"封装一个组件"、"新增接口"、"代码规范"、"权限按钮"、"主题色"、"用 useTable / ArtSearchBar"、"加图表/地图/日历"、"导入导出 Excel"，或者修改 frontend/src/ 下的 .vue / .ts 文件，都应当使用这个技能。它会精确指引你到对应的 reference 文档，避免凭通用 Vue 知识写出风格不一致的代码。
---

# Art Design Pro 前端开发规范

本技能服务于 `jimuqu-serverless/frontend` 项目（Art Design Pro 后台模板，Vue 3 + TS + Vite + Element Plus + Tailwind CSS + Pinia）。

## 触发判定

只要满足以下任一条件就启用本技能：

1. 工作目录或目标文件位于 `frontend/` 下
2. 用户提到 Art Design Pro、Art* 组件、useTable、ArtTable、ArtSearchBar、v-roles、v-auth 等本项目专有名词
3. 用户请求新增页面、组件、接口，或对 Vue/TS 文件做审查/重构

## 工作流（每次必看）

收到任何任务，按这个流程走：

1. **读 SKILL.md 这页**（你正在做的事）
2. **查表选 reference**（见下"按场景跳转"）—— 通常 1~2 份即可
3. **Read 一份最相近的现有页面/组件**作风格基线（如做 CRUD 页就读 `views/system/user/index.vue`）
4. 按 reference 模板和项目规范动手
5. 完成后用 `references/code-review.md` 自检

## 项目技术栈速查

| 类别 | 选型 | 关键点 |
| --- | --- | --- |
| 框架 | Vue 3.5（Composition API） | 强制 `<script setup lang="ts">` |
| 构建 | Vite 7 + TypeScript 5（strict） | 路径别名 `@/`、`@views`、`@imgs`、`@utils`、`@stores` |
| UI | Element Plus 2.11 + Tailwind 4 | Element 组件按需自动导入，无需 import |
| 状态 | Pinia 3 + persistedstate | localStorage key 形如 `sys-v{version}-{store}` |
| 路由 | Vue Router 4（hash 模式） | `meta.title` 走 i18n key |
| HTTP | 自研 `@/utils/http` 包装 axios | 返回值已自动解包 `data` |
| 图标 | Iconify | `ri:` 前缀为主 |
| i18n | vue-i18n 9 | `$t('key')`，多语言文件在 `src/locales/langs/` |

## 自动导入规则（最容易踩坑的地方）

**不需要 import** 的东西：

- 所有 Vue Composition API：`ref` / `reactive` / `computed` / `watch` / `onMounted` / `nextTick` / `h` ……
- Pinia：`defineStore` / `storeToRefs`
- Router：`useRouter` / `useRoute` / `RouterLink` / `RouterView`
- VueUse 常用 hook
- **Element Plus 组件 + ElMessage / ElMessageBox**：`ElButton` / `ElForm` / `ElDialog` / `ElTag` ……
- **项目自有 Art\* 组件**：`ArtTable` / `ArtSearchBar` / `ArtTableHeader` / `ArtButtonTable` / `ArtSvgIcon` 等

**需要显式 import** 的东西：
- 业务自定义组件（`UserDialog`、`ProductSearch`）
- hook：`import { useTable } from '@/hooks/core/useTable'`
- api 请求：`import { fetchGetUserList } from '@/api/system-manage'`
- type 类型（除 `Api.*` 命名空间外）：`import type { FormInstance, FormRules } from 'element-plus'`
- enum、工具函数、store

判断办法：**Vue/Pinia/Router 的 runtime API，或以 `El` / `Art` 开头的组件，就不要写 import**。

## 核心铁律

1. **命名一致性优先于个人偏好**。先扫一眼相邻文件，跟随项目既有风格。
2. **类型走 `Api.XXX` 命名空间**。所有后端相关类型都声明在 `src/types/api/api.d.ts` 的全局 `declare namespace Api { ... }` 下，模板里直接写 `Api.SystemManage.UserListItem` 即可，不要写成 import。
3. **CRUD 页面统一用 `useTable`**。除非有明确理由，列表 + 分页 + 搜索 + 刷新这套模式禁止手撸 axios。
4. **搜索栏统一用 `ArtSearchBar`**。不要拼 ElForm + 一堆 ElFormItem。
5. **颜色走 CSS 变量**。`var(--art-primary)` / `--art-gray-500` / `--default-border` 等；主题切换才会跟。
6. **不要混用 Options API**。全部 `<script setup>`。

## 命名约定速查

| 对象 | 规则 | 示例 |
| --- | --- | --- |
| Vue 组件名（defineOptions） | PascalCase | `User`、`UserDialog`、`ArtTable` |
| Vue 文件名 | kebab-case + `.vue` | `user-search.vue`、`user-dialog.vue` |
| 页面入口 | 目录下 `index.vue` | `views/system/user/index.vue` |
| 子组件目录 | 页面同级 `modules/` | `views/system/user/modules/*.vue` |
| 通用组件 | `Art` 前缀 | `ArtIconButton`、`ArtSearchBar` |
| TS 文件 | camelCase | `useTable.ts`、`auth.ts` |
| hook 函数 | `useXxx` | `useTable`、`useTheme` |
| api 函数 | `fetch + 动作 + 资源` | `fetchGetUserList`、`fetchLogin` |
| 常量 | UPPER_SNAKE_CASE | `REQUEST_TIMEOUT`、`USER_STATUS_CONFIG` |
| Enum | PascalCase + `Enum` 后缀 | `MenuTypeEnum`、`SystemThemeEnum` |
| CSS class | kebab-case | `.user-page`、`.art-table-card` |

## 文件落位决策树

```
是某个页面的独有内容？
├── 是 → views/<模块>/<功能>/
│        ├── index.vue        # 页面入口（容器 + useTable）
│        └── modules/         # 该页面拆分出来的子组件
│            ├── xxx-search.vue
│            └── xxx-dialog.vue
└── 否 ↓

跨页面复用的通用 UI？
├── 是 → components/core/<类别>/   (按 base/forms/tables/cards/widget 分类，加 Art 前缀)
└── 否 ↓

跨页面复用但和某业务强耦合？
└── → components/business/<功能>/

请求接口？
└── → api/<模块>.ts，类型加到 src/types/api/api.d.ts 的对应 namespace

可复用的纯逻辑？
└── → hooks/core/useXxx.ts
```

## 按场景跳转（核心导航表）

**按需读取**对应 reference，不要全部加载。

### A. 核心场景（每次写代码先看）

| 任务 | 必读 reference |
| --- | --- |
| 新增 CRUD 页面（列表 + 搜索 + 弹窗） | `references/page-crud.md` |
| 写表格 + 分页 + 搜索 + 多种刷新策略 | `references/use-table.md` |
| 写搜索栏（input/select/date/cascader 等） | `references/art-search-bar.md` |
| 新增 API 与类型定义 | `references/api-types.md` |
| 新增可复用组件（Art\* 前缀） | `references/component.md` |
| 审查/修正已有代码 | `references/code-review.md` |

### B. 权限相关

| 任务 | 必读 reference |
| --- | --- |
| 按角色/按钮权限码控制 UI | `references/permission.md` |

### C. 主题与系统配置

| 任务 | 必读 reference |
| --- | --- |
| 修改主题色、深浅色、菜单布局、圆角 | `references/theme-config.md` |
| 修改系统名/版本/默认配置/环境变量 | `references/system-config.md` |
| 使用图标 / 选用 Iconify 前缀 | `references/icon.md` |
| 新增路由/菜单/页面访问控制 | `references/router-menu.md` |

### D. 系统组件库（按需使用）

| 任务 | 必读 reference |
| --- | --- |
| 选择/展示图标 | `references/icon.md` |
| 让用户挑图标（菜单/标签场景） | `references/components/system/icon-picker.md` |
| 头像/封面上传 + 裁剪 | `references/components/system/image-cropper.md` |
| Excel 导入/导出 | `references/components/system/excel.md` |
| 视频播放 | `references/components/system/video-player.md` |
| 数字滚动动画（KPI） | `references/components/system/count-to.md` |
| 富文本编辑器 | `references/components/system/rich-editor.md` |
| 全屏/局部水印 | `references/components/system/watermark.md` |
| 右键菜单 | `references/components/system/context-menu.md` |
| 二维码生成 | `references/components/system/qrcode.md` |
| 列表/表格拖拽排序 | `references/components/system/draggable.md` |
| 公告条/文字滚动 | `references/components/system/text-scroll.md` |
| 庆祝动画/礼花 | `references/components/system/fireworks.md` |

### E. 系统模版（开始新页面时考虑复用）

| 任务 | 必读 reference |
| --- | --- |
| 仪表盘卡片（数据/进度/图表/列表） | `references/components/template/cards.md` |
| 顶部横幅/欢迎条/活动条 | `references/components/template/banner.md` |
| 数据可视化图表页 | `references/components/template/charts.md` |
| 地图可视化 | `references/components/template/map.md` |
| IM 聊天页 | `references/components/template/chat.md` |
| 日历/排期 | `references/components/template/calendar.md` |
| 套餐定价页 | `references/components/template/pricing.md` |

## 何时反问而不是猜

- 后端接口返回字段、URL、HTTP 方法不明确
- 新增页面要不要进侧边栏菜单（涉及 router/menu store 改动）
- 主色调要不要新增预设主题色
- 表格列哪些默认隐藏、哪些固定

## 反模式速记

- `import { ref } from 'vue'`：冗余
- `import { ElButton } from 'element-plus'`：冗余
- `import type { Api... }`：Api 是全局，不需要 import
- 列表页用 `axios.get` 直接请求：必须走 `@/utils/http`
- 列表页自己写 ref + axios：必须用 `useTable`
- 搜索栏用 ElForm 自拼：必须用 `ArtSearchBar`
- 文件名 PascalCase：本项目用 kebab-case
- `color: #5D87FF`：用 `var(--art-primary)`
- `setup() { return { ... } }`：必须 `<script setup>`
- 不写 `defineOptions({ name })`：keep-alive 失效
