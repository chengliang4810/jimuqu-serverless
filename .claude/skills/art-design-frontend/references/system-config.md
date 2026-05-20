# 系统配置

项目所有可配置项集中在 `src/config/` 下：

```
src/config/
├── index.ts              # 主配置（systemInfo + systemMainColor + menuLayoutList + 各种主题/菜单选项）
├── setting.ts            # SETTING_DEFAULT_CONFIG（所有设置项的默认值，被 store init 时读取）
├── assets/images.ts      # 配置相关的图片资源
└── modules/
    ├── fastEnter.ts      # 快速入口配置
    ├── headerBar.ts      # 顶部栏配置
    ├── festival.ts       # 节日配置
    └── component.ts      # 组件相关配置
```

## src/config/index.ts（主配置）

```typescript
const appConfig: SystemConfig = {
  // 系统信息
  systemInfo: {
    name: 'Art Design Pro'
  },

  // 系统主题样式映射
  systemThemeStyles: {
    [SystemThemeEnum.LIGHT]: { className: '' },
    [SystemThemeEnum.DARK]: { className: SystemThemeEnum.DARK }
  },

  // 可选的系统主题列表（设置面板用）
  settingThemeList: [/* ... */],

  // 可选的菜单布局列表
  menuLayoutList: [
    { name: 'Left', value: MenuTypeEnum.LEFT, img: ... },
    { name: 'Top', value: MenuTypeEnum.TOP, img: ... },
    { name: 'Mixed', value: MenuTypeEnum.TOP_LEFT, img: ... },
    { name: 'Dual Column', value: MenuTypeEnum.DUAL_MENU, img: ... }
  ],

  // 菜单主题样式列表
  themeList: [/* ... */],

  // 暗黑模式菜单样式
  darkMenuStyles: { /* ... */ },

  // 预设主色（用户可选）
  systemMainColor: [
    '#5D87FF',
    '#B48DF3',
    '#1D84FF',
    '#60C041',
    '#38C0FC',
    '#F9901F',
    '#FF80C8'
  ] as const,

  // 快速入口
  fastEnter: fastEnterConfig,

  // 顶部栏
  headerBar: headerBarConfig
}

export default Object.freeze(appConfig)
```

**`Object.freeze` 表示这是只读冻结对象**，运行时不能改。要改默认值只能改源文件。

## src/config/setting.ts（默认值）

```typescript
import AppConfig from '@/config'

export const SETTING_DEFAULT_CONFIG = {
  // 菜单
  menuType: MenuTypeEnum.LEFT,             // 默认菜单布局
  menuOpenWidth: 230,
  menuOpen: true,
  dualMenuShowText: false,
  menuThemeType: MenuThemeEnum.DESIGN,

  // 主题
  systemThemeType: SystemThemeEnum.AUTO,   // 深浅色模式
  systemThemeMode: SystemThemeEnum.AUTO,
  systemThemeColor: AppConfig.systemMainColor[0],   // 默认主色取色板首项

  // 显示开关
  showMenuButton: true,
  showFastEnter: true,
  showRefreshButton: true,
  showCrumbs: true,
  showWorkTab: true,
  showLanguage: true,
  showNprogress: false,
  showSettingGuide: true,
  showFestivalText: false,

  // 其他
  watermarkVisible: false,
  colorWeak: false,
  boxBorderMode: true,
  pageTransition: 'slide-left'
  // ... 还有很多
}
```

## ⚠️ 新增设置项的"项目隐藏约定"

`setting.ts` 文件头注释里有项目作者明确写的要求：**新增/修改默认值时必须同步改 3 处文件**：

1. `src/config/setting.ts`（默认值）
2. `src/store/modules/setting.ts`（store 的 state + action）
3. `src/components/core/layouts/art-settings-panel/widget/SettingActions.vue`（复制配置 / 重置配置的逻辑）

漏一处都会导致"复制配置"按钮少字段或重置失败。

## 修改默认值清单

| 想改什么 | 改哪里 |
| --- | --- |
| 系统名 | `src/config/index.ts` 的 `systemInfo.name` |
| 默认主色 | `src/config/setting.ts` 的 `systemThemeColor`（推荐写成 `AppConfig.systemMainColor[N]` 保持关联） |
| 可选色板 | `src/config/index.ts` 的 `systemMainColor` 数组 |
| 默认菜单布局 | `src/config/setting.ts` 的 `menuType` |
| 默认深浅色 | `src/config/setting.ts` 的 `systemThemeType` |
| 默认菜单宽度 | `src/config/setting.ts` 的 `menuOpenWidth` |
| 节日烟花配置 | `src/config/modules/festival.ts` |
| 快速入口列表 | `src/config/modules/fastEnter.ts` |
| 顶部栏功能开关 | `src/config/modules/headerBar.ts` |

## 环境变量（.env）

跟构建/部署相关的走环境变量：

```bash
# .env / .env.development / .env.production
VITE_VERSION = 3.0.2
VITE_PORT = 3006
VITE_BASE_URL = /
VITE_ACCESS_MODE = frontend         # frontend | backend
VITE_WITH_CREDENTIALS = false
VITE_API_URL = /
VITE_API_PROXY_URL = https://mock-api-endpoint
VITE_LOCK_ENCRYPT_KEY = s3cur3k3y4adpro
VITE_OPEN_ROUTE_INFO = false
```

使用：

```typescript
const { VITE_API_URL, VITE_VERSION } = import.meta.env
```

## 持久化与"老用户保护"

`pinia-plugin-persistedstate` 把整个 setting store 持久化到 `localStorage`，key 形如 `sys-v{VITE_VERSION}-settingStore`。

- 修改默认值后，**老用户不会自动应用**（他们的 localStorage 已有数据，会覆盖默认值）
- 让老用户应用新默认值的方法：
  1. 升 `VITE_VERSION` → key 自动换新
  2. 提示用户点设置面板的"重置配置"
  3. 手动清 localStorage（开发调试用）

`useSettingsPanel.ts` 里有"主色不在色板内时回退到 `[0]`"的兜底，所以**色板删/改色对老用户是安全的**。

## 新增一项 setting 的完整流程（以 `onboardingOpacity` 为例）

### 1. `src/config/setting.ts` 加默认值

```typescript
export const SETTING_DEFAULT_CONFIG = {
  // ... 已有
  /** 步骤引导透明度 0-1 */
  onboardingOpacity: 0.8
}
```

### 2. `src/store/modules/setting.ts` 加 state + action

```typescript
export const useSettingStore = defineStore(
  'settingStore',
  () => {
    // ... 已有 ref
    const onboardingOpacity = ref(SETTING_DEFAULT_CONFIG.onboardingOpacity)

    const setOnboardingOpacity = (val: number) => {
      // 夹紧到 [0, 1] 避免非法值
      onboardingOpacity.value = Math.max(0, Math.min(1, val))
    }

    return {
      // ... 已有 return
      onboardingOpacity,
      setOnboardingOpacity
    }
  },
  { persist: true }   // 自动 localStorage 持久化
)
```

### 3. `art-settings-panel/widget/SettingActions.vue` 同步「复制配置」字段

```typescript
const CONFIG_ITEMS = [
  // ... 已有
  'onboardingOpacity'
]
```

### 4. 组件里读取

```vue
<script setup lang="ts">
const settingStore = useSettingStore()
const { onboardingOpacity } = storeToRefs(settingStore)

// 改值走 action：
const setLowerOpacity = () => settingStore.setOnboardingOpacity(0.3)
</script>

<template>
  <div :style="{ opacity: onboardingOpacity }">引导层</div>
</template>
```

## 踩坑清单

| 问题 | 修正 |
| --- | --- |
| 改默认值不生效 | 老用户 localStorage 有缓存，升 VITE_VERSION 或重置 |
| 复制配置按钮少字段 | 没改 SettingActions.vue 的 CONFIG_ITEMS |
| 重置按钮不重置某项 | 同上，新增项要进 CONFIG_ITEMS |
| 直接改 store 里的 ref 不持久化 | 没在 defineStore 配置 `persist: true` 或用了 `setup` 语法但漏 return |
| Object.freeze 报错 | AppConfig 是冻结对象，不能修改，要改源文件 |
| 默认主色显示不在色板里 | 改 systemMainColor 数组没同步 setting.ts 的 systemThemeColor 引用 |

## 反模式

❌ 在业务里硬编码 `if (location.host === 'production.com')`：用 `import.meta.env`
❌ 字符串硬编码"Art Design Pro"：用 `AppConfig.systemInfo.name`
❌ 改了 setting.ts 默认值就告诉客户"刷新就行"：必须升 VITE_VERSION
❌ 新增 setting 只改了 store 没改 setting.ts：复制/重置会漏字段
❌ 直接修改 AppConfig 的某个 const：它是 `Object.freeze` 冻结的，运行时无法改
