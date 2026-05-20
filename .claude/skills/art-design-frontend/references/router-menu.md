# 路由与菜单

## 文件结构

```
src/router/
├── index.ts                # 创建 router 实例
├── routes/
│   └── staticRoutes.ts     # 静态路由（登录、错误页）
├── modules/                # 业务路由（按模块拆）
│   ├── dashboard.ts
│   ├── system.ts
│   ├── article.ts
│   └── ...
└── guards/
    ├── beforeEach.ts       # 前置守卫
    └── afterEach.ts        # 后置守卫
```

## 路由组织

- **静态路由**（无需登录就能访问）：登录、注册、404、500 等。写在 `routes/staticRoutes.ts`。
- **动态路由**（需登录 + 鉴权）：业务页面。前端模式直接挂在 `modules/`，后端模式从接口拉。

## 路由 meta 支持字段

```typescript
{
  path: 'user',
  name: 'User',
  component: () => import('@views/system/user/index.vue'),
  meta: {
    title: 'menus.system.user',          // i18n key（菜单显示用）
    icon: 'ri:user-line',                // 菜单图标（Iconify 名）
    keepAlive: true,                     // 是否缓存
    isHide: false,                       // 是否隐藏菜单项
    isHideTab: false,                    // 是否在 worktab 隐藏
    isIframe: false,                     // 是否 iframe 嵌入
    link: '',                            // 外链地址（iframe 时用）
    fixedTab: false,                     // 是否固定 tab（不可关闭）
    roles: ['R_SUPER', 'R_ADMIN'],       // 路由级角色控制
    authList: [                          // 按钮权限（后端模式）
      { title: '新增', authMark: 'add' },
      { title: '编辑', authMark: 'edit' }
    ]
  }
}
```

## 新增一个路由的完整流程

### 第一步：定义路由

在 `src/router/modules/<模块>.ts` 里加一段：

```typescript
// router/modules/product.ts
import { RouteRecordRaw } from 'vue-router'

const productRoutes: RouteRecordRaw = {
  path: '/product',
  name: 'Product',
  component: () => import('@views/index/index.vue'),   // 主布局
  redirect: '/product/list',
  meta: {
    title: 'menus.product.title',
    icon: 'ri:shopping-bag-line',
    keepAlive: true
  },
  children: [
    {
      path: 'list',
      name: 'ProductList',
      component: () => import('@views/product/list/index.vue'),
      meta: {
        title: 'menus.product.list',
        icon: 'ri:list-check',
        keepAlive: true,
        authList: [
          { title: '新增', authMark: 'add' },
          { title: '编辑', authMark: 'edit' },
          { title: '删除', authMark: 'delete' }
        ]
      }
    }
  ]
}

export default productRoutes
```

### 第二步：注册到聚合文件

`src/router/index.ts` 或 `src/router/modules/index.ts` 里 import 并加到数组中。

### 第三步：加 i18n 文案

```json
// src/locales/langs/zh.json
{
  "menus": {
    "product": {
      "title": "商品管理",
      "list": "商品列表"
    }
  }
}
```

```json
// src/locales/langs/en.json
{
  "menus": {
    "product": {
      "title": "Product",
      "list": "Product List"
    }
  }
}
```

### 第四步（前端模式）：菜单 store 会自动从路由生成菜单。无需额外操作。

### 第四步（后端模式）：通知后端把这条 menu 录入数据库，并赋权给相关角色。

## 前端 vs 后端模式

| 维度 | 前端模式 | 后端模式 |
| --- | --- | --- |
| 路由来源 | 写死在 `router/modules/` | 通过 `/api/v3/system/menus` 接口拉 |
| 菜单生成 | 路由 → 菜单（过滤 `isHide`） | 接口数据直接渲染 |
| 按钮权限来源 | `user.info.buttons` | `route.meta.authList` |
| 切换方式 | `.env` 的 `VITE_ACCESS_MODE` | 同 |
| 适合场景 | 内部小型项目 | 多租户、需后端动态管理权限 |

## 菜单显示规则

菜单从路由列表过滤生成：

1. `meta.isHide === true` → 不在菜单
2. 用户角色不在 `meta.roles` 里 → 不在菜单
3. `path` 含动态参数 `:id` → 不在菜单
4. 单一 child 的父路由 → 自动「打平」展示（只显示 child）

## 程序化跳转

```typescript
const router = useRouter()
const route = useRoute()

router.push('/product/list')
router.push({ name: 'ProductList' })
router.push({ name: 'ProductDetail', params: { id: 123 } })
router.push({ path: '/login', query: { redirect: route.fullPath } })
router.back()
router.replace({ name: 'Home' })

// 当前路由信息
console.log(route.name, route.path, route.params, route.query, route.meta)
```

## 路由守卫做了什么

`beforeEach`（`router/guards/beforeEach.ts`）：

1. 启动 NProgress
2. 没 token → 跳登录
3. 第一次进入 → 拉用户信息 + 注册动态路由 + 拉菜单
4. 检查 `meta.roles` → 无权 → 跳 403
5. 设置页面 title

`afterEach`：

1. 停 NProgress
2. 记录访问的 worktab

## iframe 嵌入

```typescript
{
  path: '/outside/iframe/:path',
  name: 'IframePage',
  meta: {
    isIframe: true,
    title: '外部页面',
    link: 'https://www.iconfont.cn'
  }
}
```

`isIframe + link` 联用即可。

## 踩坑清单

| 问题 | 修正 |
| --- | --- |
| 新增页面不出现在菜单 | 检查 `meta.isHide` / 用户角色 / 路由是否注册 |
| 切换页面动画跳变 | 路由 component 必须懒加载 `() => import(...)` |
| keepAlive 不生效 | 组件没写 `defineOptions({ name: 'XxxName' })` |
| i18n key 显示原始 key | locales 文件没加对应字段 |
| 后端模式动态路由加载慢 | 看接口耗时，可加 splashscreen |
| 路由切换闪一下白屏 | 全局加 `<RouterView v-slot="{ Component }">` 包 `<Transition>` |
| 直接 `router.push({ path, query: { id: undefined }})` 报错 | 用 `params` 必须配合 `name`，用 `path` 必须配合 `query` |

## 反模式

❌ 把所有路由都堆 `staticRoutes.ts` —— 业务路由按模块拆 `modules/*.ts`
❌ 在组件里直接 `useRouter().options.routes` 操作路由表 —— 用 menu store
❌ `meta.title` 写中文字面值 —— 用 i18n key
❌ 不写 `defineOptions({ name })` —— keep-alive 缓存键就废了
❌ 业务里手写 401 重定向 —— 已在 axios 拦截器里统一处理
