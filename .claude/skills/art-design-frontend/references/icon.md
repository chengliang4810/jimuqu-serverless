# 图标系统

项目用 **Iconify** 作为图标库，配合 `ArtSvgIcon` 组件统一渲染。

## 用法速查

```vue
<ArtSvgIcon icon="ri:home-line" />                       <!-- 默认 -->
<ArtSvgIcon icon="ri:user-line" class="text-2xl" />      <!-- 调大小 -->
<ArtSvgIcon icon="ri:heart-fill" class="text-red-500" /> <!-- 调颜色 -->
<ArtSvgIcon icon="ri:star-fill" class="text-4xl text-warning" />
```

## 可用图标库（Iconify CDN）

| 前缀 | 库 | 推荐度 | 说明 |
| --- | --- | --- | --- |
| `ri:` | Remix Icon | ⭐⭐⭐⭐⭐ | **项目统一使用**，2200+ 图标 |
| `ep:` | Element Plus Icons | ⭐⭐⭐ | Element 自带，少量场景 |
| `mdi:` | Material Design Icons | ⭐⭐ | Material 风格 |
| `line-md:` | Material Line Animated | ⭐⭐ | 自带动画的线性图标 |
| `svg-spinners:` | SVG Spinners | ⭐⭐⭐ | 加载动画专用 |
| `iconamoon:` / `lucide:` / `tabler:` | 第三方 | ⭐ | 风格化 |

**默认选 `ri:` 系列**，保持视觉一致。在 https://icones.js.org/ 搜索可用图标，前缀即可用。

## 调大小与颜色

`ArtSvgIcon` 继承父元素的字号和颜色，所以：

- **字号** = 大小 → 用 `text-xs` / `text-sm` / `text-lg` / `text-2xl` / `text-[20px]` 等
- **`color`** = 图标色 → 用 `text-primary` / `text-red-500` / `text-[#5D87FF]` 或 CSS 变量

```vue
<ArtSvgIcon icon="ri:settings-line" class="text-2xl text-primary" />
<ArtSvgIcon icon="ri:close-line" :style="{ color: 'var(--art-danger)' }" />
```

## 项目自带 SVG 图标

放在 `src/assets/icons/` 下的 SVG 文件可直接用 `ArtSvgIcon` 引用本地名称（无前缀）：

```vue
<ArtSvgIcon name="custom-logo" />
```

## 离线模式

如果要离线运行（无 Iconify CDN），需在 `src/plugins/icon.ts` 里改用本地 iconify-json 包：

```typescript
import { Icon, addCollection } from '@iconify/vue'
import riIcons from '@iconify-json/ri/icons.json'
addCollection(riIcons)
```

需要先 `pnpm i @iconify-json/ri` 安装本地集合。

## 选用建议

| 场景 | 推荐图标 |
| --- | --- |
| 操作（增删改查） | `ri:add-line` / `ri:edit-line` / `ri:delete-bin-line` / `ri:search-line` |
| 用户相关 | `ri:user-line` / `ri:team-line` / `ri:vip-crown-line` |
| 状态指示 | `ri:check-line` / `ri:close-line` / `ri:alert-line` / `ri:information-line` |
| 加载动画 | `svg-spinners:3-dots-fade` / `svg-spinners:90-ring-with-bg` |
| 移动端入口 | `ri:smartphone-line` / `ri:apps-line` |

## 踩坑清单

| 问题 | 原因 | 修正 |
| --- | --- | --- |
| 图标不显示 | 名称错或网络问题 | 在 https://icones.js.org 搜索确认完整 ID |
| 大小不变 | CSS 优先级被覆盖 | 用 `text-[xxpx]` 强制内联 |
| 颜色不跟主题 | 写死了颜色 | 改用 CSS 变量 `var(--art-primary)` |
| 离线包体积过大 | 全量引入 iconify-json | 按需 import 单个图标 |

## 反模式

❌ 引入第三方图标 npm 包（如 react-icons / fontawesome）—— 项目已统一 Iconify
❌ 把图标硬编码成 SVG inline 写在模板里 —— 用 `ArtSvgIcon` 统一管理
❌ 在 SCSS 里写 `width: 24px; height: 24px;` —— 用 Tailwind `text-2xl` 之类
