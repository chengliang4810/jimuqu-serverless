# 主题配置

项目主题体系融合 **CSS 变量 + Pinia store + Tailwind tokens**，支持深浅色、主色切换、菜单布局、圆角、阴影、色弱模式。核心文件：

- `src/store/modules/setting.ts` — 设置状态
- `src/assets/styles/core/theme/` — 主题变量
- `src/hooks/core/useTheme.ts` — 主题切换 hook

## 三种模式

```typescript
// 切换深浅色
const settingStore = useSettingStore()
settingStore.setSystemThemeType(SystemThemeEnum.LIGHT)  // 浅色
settingStore.setSystemThemeType(SystemThemeEnum.DARK)   // 深色
settingStore.setSystemThemeType(SystemThemeEnum.AUTO)   // 跟随系统
```

`SystemThemeEnum` 在 `src/enums/appEnum.ts`。

切换实现：在 `<html>` 上 toggle `.dark` 类，所有 CSS 变量自动跟随。

## 主色切换

预设主色（9 种，定义在 `src/store/modules/setting.ts`）：

```typescript
const systemMainColor = [
  '#5D87FF',  // 蓝（默认）
  '#B48DF3',  // 紫
  '#1D84FF',  // 亮蓝
  '#60C041',  // 绿
  '#38C0FC',  // 青
  '#F9901F',  // 橙
  '#FF80C8',  // 粉
  // ...
]

settingStore.setSystemThemeColor('#60C041')
```

每次切换，`useTheme` 自动为该色生成 9 级浅/深变体，写入 CSS 变量：

```
--main-color-100 ~ --main-color-900
--theme-color  (= --main-color)
--art-primary  (OKLCH 等价值)
```

## 菜单布局

```typescript
settingStore.setMenuLayout(MenuLayoutEnum.LEFT)        // 左侧
settingStore.setMenuLayout(MenuLayoutEnum.TOP)         // 顶部
settingStore.setMenuLayout(MenuLayoutEnum.TOP_LEFT)    // 顶部 + 左侧
settingStore.setMenuLayout(MenuLayoutEnum.DUAL_MENU)   // 双层菜单
```

## 圆角

```typescript
settingStore.setCustomRadius('0.5')   // 单位 rem
```

写入 `--custom-radius`，所有用了 `var(--custom-radius)` 的组件自动跟着变。

## 阴影 / 边框模式

```typescript
settingStore.setBoxMode('border-mode')   // 卡片用边框
settingStore.setBoxMode('shadow-mode')   // 卡片用阴影
```

在 `<html>` 上设置 `data-box-mode` 属性，CSS 用 `[data-box-mode='shadow-mode']` 选择器切换样式。

## 菜单主题

```typescript
settingStore.setMenuTheme('design')   // 项目设计师风格
settingStore.setMenuTheme('dark')     // 深色菜单（即便整体浅色）
settingStore.setMenuTheme('light')
```

## 色弱 / 灰度模式

```typescript
settingStore.setColorWeakMode(true)   // 色弱
settingStore.setGreyMode(true)        // 全站灰阶
```

灰度模式给 `<html>` 加 `filter: grayscale(1)`。

## 设置项总览

| 字段 | 类型 | 默认 |
| --- | --- | --- |
| `systemThemeType` | `SystemThemeEnum` | `AUTO` |
| `systemThemeColor` | `string` | `#5D87FF` |
| `menuLayout` | `MenuLayoutEnum` | `LEFT` |
| `menuTheme` | `'design' \| 'dark' \| 'light'` | `'design'` |
| `customRadius` | `string` | `'0.75'` |
| `boxMode` | `'border-mode' \| 'shadow-mode'` | `'shadow-mode'` |
| `colorWeakMode` | `boolean` | `false` |
| `greyMode` | `boolean` | `false` |
| `watermarkVisible` | `boolean` | `false` |

## 持久化

`pinia-plugin-persistedstate` 把设置写入 `localStorage`，key 形如 `sys-v3.0.2-setting`。

清理：开发时 F12 → Application → localStorage 删该 key 即可还原默认。

## CSS 变量速查

```scss
// 主题色
var(--art-primary)
var(--art-secondary)
var(--theme-color)
var(--main-color-100) ~ var(--main-color-900)

// 状态色
var(--art-success)
var(--art-warning)
var(--art-danger)
var(--art-info)
var(--art-error)

// 灰阶
var(--art-gray-100) ~ var(--art-gray-900)

// 边框
var(--default-border)
var(--default-border-dashed)
var(--art-card-border)

// 背景
var(--default-bg-color)
var(--default-box-color)

// 交互
var(--art-hover-color)
var(--art-active-color)

// 圆角
var(--custom-radius)
```

## 在组件里使用主题

**优先级**：Tailwind 工具类 > CSS 变量 > 字面色（禁止）。

```vue
<style scoped lang="scss">
  .my-card {
    background: var(--default-box-color);
    border: 1px solid var(--default-border);
    border-radius: var(--custom-radius);
    color: var(--art-gray-900);
  }
  .my-card:hover {
    background: var(--art-hover-color);
  }
</style>
```

或全 Tailwind：

```vue
<div class="bg-box border border-default rounded-custom text-g-900 hover:bg-hover">
  ...
</div>
```

具体 Tailwind 主题 token 详见 `tailwind.css` 与 `assets/styles/tailwind.css`。

## 编程式订阅主题

```typescript
const settingStore = useSettingStore()
const { systemThemeType, systemThemeColor } = storeToRefs(settingStore)

watch(systemThemeColor, (color) => {
  console.log('主色变化', color)
})
```

## 踩坑清单

| 问题 | 修正 |
| --- | --- |
| 切换主题闪屏 | `useTheme` 已临时禁用过渡，自定义动画请监听 `applyingTheme` 状态 |
| 自定义颜色不跟主题 | 用 CSS 变量，不写字面色 |
| 切完主色组件没变 | 该组件用了硬编码颜色，改成 `var(--art-primary)` 系列 |
| 圆角调整不生效 | 用了写死的 `border-radius: 8px`，改 `var(--custom-radius)` |
| localStorage 旧数据冲突 | key 含版本号，升级版本会自动新建一份 |

## 反模式

❌ 在组件里 hardcode `background: #fff` —— 切深色就废了
❌ 在 Tailwind 写 `bg-white` —— 同样硬色，改 `bg-box`
❌ 自己写 `darkMode = ref(false)` —— 用 store 的 `systemThemeType`
❌ 在 SCSS 里 `@import` 主题文件 —— 项目已全局注入，不要重复
