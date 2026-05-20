# 可复用组件开发规范

适用场景：需要在多个页面间复用的 UI 组件、Widget、表单控件、图表封装等。

## 该放在哪？

| 类型 | 位置 | 是否加 Art 前缀 |
| --- | --- | --- |
| 通用基础（图标、按钮、动效） | `components/core/base/` | 是 |
| 通用表单控件 | `components/core/forms/` | 是 |
| 通用表格附属（表头、列控制） | `components/core/tables/` | 是 |
| 通用卡片/弹层/Widget | `components/core/cards|widget|layouts/` | 是 |
| 图表封装 | `components/core/charts/` | 是 |
| 业务专用复用组件 | `components/business/<功能>/` | 否（按业务名命名） |

**判定规则**：
- 不依赖某个具体业务接口/数据形状 → core（加 Art 前缀）
- 依赖具体业务 namespace（如 `Api.Comment.*`） → business（不加 Art 前缀）

## 目录与文件结构

每个组件一个目录，主文件命名为 `index.vue`：

```
components/core/widget/art-icon-button/
├── index.vue        # 主组件
├── types.ts         # 可选：复杂的 props/emit 类型
└── style.scss       # 可选：抽出的样式（一般 scoped style 就够）
```

## 组件骨架

```vue
<template>
  <button
    class="art-icon-button"
    :class="[`art-icon-button--${size}`, { 'is-disabled': disabled }]"
    :disabled="disabled"
    @click="handleClick"
  >
    <ArtSvgIcon v-if="icon" :name="icon" :size="iconSize" />
    <span v-if="$slots.default" class="art-icon-button__label">
      <slot />
    </span>
  </button>
</template>

<script setup lang="ts">
  interface Props {
    icon?: string
    size?: 'small' | 'default' | 'large'
    disabled?: boolean
  }
  interface Emits {
    (e: 'click', event: MouseEvent): void
  }

  const props = withDefaults(defineProps<Props>(), {
    icon: '',
    size: 'default',
    disabled: false
  })

  const emit = defineEmits<Emits>()

  defineOptions({ name: 'ArtIconButton' })

  const iconSize = computed(() => {
    const map = { small: 14, default: 16, large: 20 }
    return map[props.size]
  })

  const handleClick = (event: MouseEvent) => {
    if (props.disabled) return
    emit('click', event)
  }
</script>

<style scoped lang="scss">
  .art-icon-button {
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 6px 10px;
    color: var(--art-gray-700);
    background: transparent;
    border: 1px solid var(--default-border);
    border-radius: var(--custom-radius);
    cursor: pointer;
    transition: all 0.2s;

    &:hover:not(.is-disabled) {
      color: var(--art-primary);
      background: var(--art-hover-color);
    }

    &--small {
      padding: 4px 8px;
      font-size: 12px;
    }

    &--large {
      padding: 8px 14px;
      font-size: 16px;
    }

    &.is-disabled {
      cursor: not-allowed;
      opacity: 0.5;
    }
  }
</style>
```

## 必备约定

1. **`defineOptions({ name: 'ArtXxx' })`**：keep-alive 缓存、devtools 显示、自动注册都依赖这个名字。
2. **Props 用 `withDefaults(defineProps<Props>(), {...})`**：保留默认值的同时获得类型推导。基本类型 props 一律给默认值；复杂对象 props 用 `() => ({})` 工厂函数。
3. **Emits 用 `defineEmits<Emits>()` 接口形式**：方便携带 payload 的类型签名。
4. **`<style scoped lang="scss">`**：组件内样式优先 scoped；如果需要穿透子组件用 `:deep(.xxx)`。
5. **颜色/边框走 CSS 变量**：`var(--art-primary)`、`var(--default-border)`、`var(--art-gray-500)`，不写字面量颜色（主题切换会失效）。
6. **不要手动 import 组件**：Art* 组件被 `unplugin-vue-components` 自动注册，模板里直接用即可。
7. **类型抽出**：超过 30 行的 props/emit 类型放到 `types.ts`，主文件 `import type { Props, Emits } from './types'`。

## Props 命名约定

| 含义 | 命名 |
| --- | --- |
| 控件大小 | `size: 'small' \| 'default' \| 'large'` |
| 禁用 | `disabled: boolean` |
| 加载中 | `loading: boolean` |
| 双向绑定值 | `modelValue` + emit `update:modelValue` |
| 数据源数组 | `items` / `options` / `data` |
| 表单项配置 | `formItems` |

布尔值默认 `false`，单数据源默认 `''` 或 `[]` 或 `undefined`（按用途选）。

## 双向绑定标准写法

```typescript
// 父组件：v-model="value"
// 子组件 props:
interface Props {
  modelValue: string
}
interface Emits {
  (e: 'update:modelValue', value: string): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const innerValue = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
})
```

## 暴露方法给父组件

只有外部需要主动调用时才 `defineExpose`：

```typescript
const validate = async () => { /* ... */ }
const reset = () => { /* ... */ }

defineExpose({ validate, reset })
```

父组件用 `ref` 调用：
```vue
<MyForm ref="formRef" />
<script setup>
  const formRef = ref<InstanceType<typeof MyForm>>()
  formRef.value?.validate()
</script>
```

## 业务组件的差异

业务组件（`components/business/<功能>/`）允许：

- 依赖 `Api.<业务>.<类型>` 类型
- 依赖具体 store
- 内部发起 api 请求
- 不加 Art 前缀，名字直接体现业务（`CommentWidget`、`UserCard`）

但仍然要遵守：
- defineOptions 写组件名
- 走自动导入（不要 import Vue/Element）
- 颜色走 CSS 变量

## 自检清单

- [ ] 目录用 kebab-case，主文件 `index.vue`
- [ ] `defineOptions` 名字与目录名匹配（PascalCase）
- [ ] Props 用 `withDefaults` + `defineProps<Props>()`
- [ ] Emits 用接口签名形式
- [ ] 颜色用 CSS 变量，没有字面量
- [ ] 样式 scoped，跨穿透用 `:deep()`
- [ ] core 类组件加 `Art` 前缀，business 不加
- [ ] 复杂类型抽到 `types.ts`
