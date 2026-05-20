# ArtSearchBar 搜索栏组件

`ArtSearchBar` 是项目中**最常用的表单组件**，几乎所有列表页的搜索栏都基于它。位置：`src/components/core/forms/art-search-bar/index.vue`。

## 何时使用

- 任何"列表上方的搜索区域"
- 任何"动态字段、条件搜索"场景
- 需要折叠/展开、自定义校验、自动空值清洗的查询表单

**不要**自己用 ElForm + ElFormItem + ElInput 一项项手写——重复代码量大且不一致。

## Props 清单

| Prop | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `items` | `SearchFormItem[]` | `[]` | **必填**。表单项配置数组 |
| `span` | `number` | `6` | 每项栅格宽度（24格制） |
| `gutter` | `number` | `12` | 项间距 |
| `isExpand` | `boolean` | `false` | 始终全展开 |
| `defaultExpanded` | `boolean` | `false` | 默认展开（仅 isExpand=false 时有效） |
| `labelPosition` | `'left' \| 'right' \| 'top'` | `'right'` | 标签位置 |
| `labelWidth` | `string \| number` | `'70px'` | 全局标签宽度 |
| `showExpand` | `boolean` | `true` | 显示展开按钮 |
| `buttonLeftLimit` | `number` | `2` | 项数 ≤ 此值时按钮靠左 |
| `showReset` | `boolean` | `true` | 显示重置按钮 |
| `showSearch` | `boolean` | `true` | 显示搜索按钮 |
| `disabledSearch` | `boolean` | `false` | 禁用搜索按钮 |
| `rules` | `FormRules` | `{}` | Element Plus 校验规则 |
| `sanitizeOutput` | `object` | 见下 | 搜索时的空值清洗规则 |

### sanitizeOutput 默认值

```typescript
{
  removeEmptyString: true,     // 移除 '' 
  removeEmptyArray: true,      // 移除 []
  removeEmptyObject: true,     // 移除 {}
  removeEmptyRichText: true,   // 移除空富文本（仅 <p></p>）
  keepZero: true,              // 保留 0
  keepFalse: true              // 保留 false
}
```

## SearchFormItem 结构

```typescript
interface SearchFormItem {
  key: string                        // 字段名（必填）
  label: string | (() => VNode)      // 标签
  labelWidth?: string | number       // 单项标签宽度
  type?: keyof typeof componentMap   // 控件类型
  hidden?: boolean                   // 隐藏该项
  span?: number                      // 单项栅格宽度
  options?: { label, value, disabled? }[]  // 选项（select/radio 等）
  props?: Record<string, any>        // 透传到底层控件的 props
  placeholder?: string
  render?: () => VNode               // 完全自定义渲染（优先级高于 type）
  slots?: Record<string, () => any>  // 动态插槽
}
```

## 支持的 type

| type | 底层组件 | 常用 props |
| --- | --- | --- |
| `input` | `ElInput` | `placeholder` / `clearable` / `maxlength` |
| `inputTag` | `ElInputTag` | - |
| `number` | `ElInputNumber` | `min` / `max` / `step` |
| `select` | `ElSelect` | `multiple` / `clearable` / `options` |
| `switch` | `ElSwitch` | `activeValue` / `inactiveValue` |
| `checkbox` | `ElCheckbox` | - |
| `checkboxgroup` | `ElCheckboxGroup` | `options` |
| `radiogroup` | `ElRadioGroup` | `options` |
| `date` | `ElDatePicker` | `format` |
| `daterange` | `ElDatePicker` | `startPlaceholder` / `endPlaceholder` |
| `datetime` | `ElDatePicker` | - |
| `datetimerange` | `ElDatePicker` | - |
| `timepicker` | `ElTimePicker` | - |
| `timeselect` | `ElTimeSelect` | - |
| `cascader` | `ElCascader` | `options` / `props` |
| `treeselect` | `ElTreeSelect` | `data` / `nodeKey` / `props` |
| `rate` | `ElRate` | `max` / `allowHalf` |
| `slider` | `ElSlider` | `min` / `max` / `step` / `range` |

## Emits

- `update:modelValue(val)` — 双向绑定
- `search(sanitizedParams)` — 点击搜索按钮（参数已自动清洗）
- `reset()` — 点击重置按钮

## ref 暴露的方法

```typescript
searchBarRef.value.validate()    // 校验，返回 Promise<boolean>
searchBarRef.value.reset()       // 手动重置
searchBarRef.value.getOutput()   // 取清洗后的当前值
```

## 标准用法（项目固定写法）

```vue
<template>
  <ArtSearchBar
    ref="searchBarRef"
    v-model="formData"
    :items="formItems"
    :rules="rules"
    @search="handleSearch"
    @reset="handleReset"
  />
</template>

<script setup lang="ts">
interface Props {
  modelValue: Api.Product.ProductSearchParams
}
interface Emits {
  (e: 'update:modelValue', value: Api.Product.ProductSearchParams): void
  (e: 'search', params: Api.Product.ProductSearchParams): void
  (e: 'reset'): void
}
const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const searchBarRef = ref()

// 注意双向绑定的标准写法
const formData = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
})

const rules = {
  // userName: [{ required: true, message: '请输入用户名', trigger: 'blur' }]
}

// 动态 options（接口加载）
const statusOptions = ref<{ label: string; value: string }[]>([])
onMounted(async () => {
  statusOptions.value = await fetchStatusOptions()
})

const formItems = computed(() => [
  {
    label: '商品名',
    key: 'productName',
    type: 'input',
    props: { placeholder: '请输入商品名', clearable: true }
  },
  {
    label: '状态',
    key: 'status',
    type: 'select',
    props: {
      placeholder: '请选择状态',
      options: statusOptions.value
    }
  },
  {
    label: '价格区间',
    key: 'priceRange',
    type: 'slider',
    props: { min: 0, max: 10000, range: true }
  }
])

const handleSearch = async (params: Api.Product.ProductSearchParams) => {
  await searchBarRef.value.validate()
  emit('search', params)
}

function handleReset() {
  emit('reset')
}
</script>
```

## 进阶用法

### 1. 联动选择（一级 → 二级）

```typescript
const selectedCategory = ref()
const subcategoryOptions = computed(() => {
  if (!selectedCategory.value) return []
  return subcategoryMap[selectedCategory.value] || []
})

const formItems = computed(() => [
  {
    key: 'category',
    label: '类别',
    type: 'select',
    props: { options: categoryOptions.value }
  },
  {
    key: 'subcategory',
    label: '子类',
    type: 'select',
    props: { options: subcategoryOptions.value }  // 自动跟随
  }
])
```

### 2. 动态从接口加载 options

```typescript
const departmentOptions = ref([])
onMounted(async () => {
  departmentOptions.value = await fetchDepartments()
})

const formItems = computed(() => [
  {
    key: 'department',
    label: '部门',
    type: 'select',
    props: { options: departmentOptions.value, clearable: true }
  }
])
```

### 3. 自定义渲染（render 函数）

```typescript
const formItems = computed(() => [
  {
    key: 'customField',
    label: '自定义控件',
    render: () => h(MyCustomComponent, {
      modelValue: formData.value.customField,
      'onUpdate:modelValue': (v) => formData.value.customField = v
    })
  }
])
```

⚠️ `render` 函数自定义组件必须自己实现 v-model 双向绑定，否则无法被收集到 formData。

### 4. 条件隐藏字段

```typescript
const showAdvanced = ref(false)

const formItems = computed(() => [
  { key: 'name', label: '名称', type: 'input' },
  {
    key: 'advanced',
    label: '高级条件',
    type: 'input',
    hidden: !showAdvanced.value
  }
])
```

### 5. 校验规则

```typescript
const rules: FormRules = {
  email: [
    { type: 'email', message: '邮箱格式不正确', trigger: 'blur' }
  ],
  phone: [
    { pattern: /^1[3-9]\d{9}$/, message: '请输入11位手机号', trigger: 'blur' }
  ]
}

// 模板中传入 :rules
// 提交前显式校验：
const handleSearch = async (params) => {
  try {
    await searchBarRef.value.validate()
    emit('search', params)
  } catch {
    ElMessage.warning('请检查输入')
  }
}
```

### 6. 保留 0 / false 等"假值"

默认 `keepZero` 和 `keepFalse` 都是 true。如果想让用户传 `0` 仍然算作查询条件，**不需要额外配置**——直接使用即可。

如果想反向，把空字符串也保留（场景：用空字符串查询"未填写"）：

```vue
<ArtSearchBar
  :sanitize-output="{ removeEmptyString: false }"
  ...
/>
```

## 与 useTable 配合的标准链路

```vue
<!-- 父容器 index.vue -->
<template>
  <ProductSearch v-model="searchForm" @search="handleSearch" @reset="resetSearchParams" />
  <ArtTable :data="data" ... />
</template>

<script setup lang="ts">
const searchForm = ref({ productName: undefined, status: '1' })

const { data, replaceSearchParams, resetSearchParams, getData } = useTable({
  core: { apiFn: fetchGetProductList, apiParams: { current: 1, size: 20, ...searchForm.value } }
})

const handleSearch = (params) => {
  replaceSearchParams(params)
  getData()
}
</script>
```

## 项目内案例

- `src/views/system/user/modules/user-search.vue` — 标准范例
- `src/views/system/role/modules/role-search.vue`
- `src/views/system/menu/index.vue`（内嵌使用）
- `src/views/examples/forms/search-bar.vue` — 完整示例（动态增删字段）

## 踩坑清单

| 问题 | 原因 | 修正 |
| --- | --- | --- |
| options 加载完不显示 | 静态对象 + 异步赋值 | `options` 包到 `computed` 或 reactive 数组里 |
| 0 / false 提交后被丢 | 关闭了 keepZero/keepFalse | 保留默认值 |
| 自定义 render 字段拿不到值 | 没实现 v-model | render 内部必须 emit `update:modelValue` |
| daterange 提交格式不对 | 没解构 | `[startTime, endTime] = params.dateRange` 自行处理 |
| 校验失败仍 emit search | 没用 await validate | `await searchBarRef.value.validate()` 后再 emit |
| 重置后字段还在 | 父组件 searchForm 没重置 | `@reset` 里手动重置 ref，或用 useTable 的 `resetFormCallback` |

## 反模式

❌ 直接用 ElForm + 一堆 ElFormItem 自己拼搜索栏
❌ `formItems` 不是 `computed`，导致 options 异步更新看不到
❌ 不写 `defineEmits` 类型签名（emit 不带 payload 类型推断）
❌ 把搜索栏写在 index.vue 里而不是拆到 `modules/xxx-search.vue`
