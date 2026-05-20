# CRUD 页面开发模板

适用场景：列表页 + 搜索表单 + 新增/编辑弹窗 + 删除确认。

## 必备文件结构

以"商品管理"为例：

```
src/views/product/list/
├── index.vue                    # 页面容器，组织 useTable 与子组件
└── modules/
    ├── product-search.vue       # 搜索栏（封装 ArtSearchBar）
    └── product-dialog.vue       # 新增/编辑弹窗
```

## index.vue 模板

```vue
<!-- 商品管理页面 -->
<template>
  <div class="product-page art-full-height">
    <ProductSearch v-model="searchForm" @search="handleSearch" @reset="resetSearchParams" />

    <ElCard class="art-table-card">
      <ArtTableHeader v-model:columns="columnChecks" :loading="loading" @refresh="refreshData">
        <template #left>
          <ElSpace wrap>
            <ElButton @click="showDialog('add')" v-ripple>新增商品</ElButton>
          </ElSpace>
        </template>
      </ArtTableHeader>

      <ArtTable
        :loading="loading"
        :data="data"
        :columns="columns"
        :pagination="pagination"
        @selection-change="handleSelectionChange"
        @pagination:size-change="handleSizeChange"
        @pagination:current-change="handleCurrentChange"
      />

      <ProductDialog
        v-model:visible="dialogVisible"
        :type="dialogType"
        :product-data="currentProductData"
        @submit="handleDialogSubmit"
      />
    </ElCard>
  </div>
</template>

<script setup lang="ts">
  import ArtButtonTable from '@/components/core/forms/art-button-table/index.vue'
  import { useTable } from '@/hooks/core/useTable'
  import { fetchGetProductList } from '@/api/product'
  import ProductSearch from './modules/product-search.vue'
  import ProductDialog from './modules/product-dialog.vue'
  import { DialogType } from '@/types'

  defineOptions({ name: 'Product' })

  type ProductListItem = Api.Product.ProductListItem

  const dialogType = ref<DialogType>('add')
  const dialogVisible = ref(false)
  const currentProductData = ref<Partial<ProductListItem>>({})

  const selectedRows = ref<ProductListItem[]>([])

  const searchForm = ref({
    productName: undefined,
    status: '1'
  })

  const STATUS_CONFIG = {
    '1': { type: 'success' as const, text: '上架' },
    '2': { type: 'info' as const, text: '下架' }
  } as const

  const getStatusConfig = (status: string) =>
    STATUS_CONFIG[status as keyof typeof STATUS_CONFIG] ||
    { type: 'info' as const, text: '未知' }

  const {
    columns,
    columnChecks,
    data,
    loading,
    pagination,
    getData,
    replaceSearchParams,
    resetSearchParams,
    handleSizeChange,
    handleCurrentChange,
    refreshData
  } = useTable({
    core: {
      apiFn: fetchGetProductList,
      apiParams: {
        current: 1,
        size: 20,
        ...searchForm.value
      },
      columnsFactory: () => [
        { type: 'selection' },
        { type: 'index', width: 60, label: '序号' },
        { prop: 'productName', label: '商品名', width: 240 },
        { prop: 'price', label: '价格', sortable: true },
        {
          prop: 'status',
          label: '状态',
          formatter: (row) => {
            const cfg = getStatusConfig(row.status)
            return h(ElTag, { type: cfg.type }, () => cfg.text)
          }
        },
        { prop: 'createTime', label: '创建时间', sortable: true },
        {
          prop: 'operation',
          label: '操作',
          width: 120,
          fixed: 'right',
          formatter: (row) =>
            h('div', [
              h(ArtButtonTable, { type: 'edit', onClick: () => showDialog('edit', row) }),
              h(ArtButtonTable, { type: 'delete', onClick: () => deleteProduct(row) })
            ])
        }
      ]
    }
  })

  const handleSearch = (params: Api.Product.ProductSearchParams) => {
    replaceSearchParams(params)
    getData()
  }

  const showDialog = (type: DialogType, row?: ProductListItem) => {
    dialogType.value = type
    currentProductData.value = row || {}
    nextTick(() => {
      dialogVisible.value = true
    })
  }

  const deleteProduct = (row: ProductListItem) => {
    ElMessageBox.confirm('确定要删除该商品吗？', '删除商品', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'error'
    }).then(() => {
      ElMessage.success('删除成功')
      refreshData()
    })
  }

  const handleDialogSubmit = () => {
    dialogVisible.value = false
    currentProductData.value = {}
    refreshData()
  }

  const handleSelectionChange = (selection: ProductListItem[]) => {
    selectedRows.value = selection
  }
</script>
```

## modules/product-search.vue 模板

```vue
<template>
  <ArtSearchBar
    ref="searchBarRef"
    v-model="formData"
    :items="formItems"
    :rules="rules"
    @reset="handleReset"
    @search="handleSearch"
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
  const formData = computed({
    get: () => props.modelValue,
    set: (val) => emit('update:modelValue', val)
  })

  const rules = {}

  const formItems = computed(() => [
    {
      label: '商品名',
      key: 'productName',
      type: 'input',
      placeholder: '请输入商品名',
      clearable: true
    },
    {
      label: '状态',
      key: 'status',
      type: 'select',
      props: {
        placeholder: '请选择状态',
        options: [
          { label: '上架', value: '1' },
          { label: '下架', value: '2' }
        ]
      }
    }
  ])

  function handleReset() {
    emit('reset')
  }

  async function handleSearch(params: Api.Product.ProductSearchParams) {
    await searchBarRef.value.validate()
    emit('search', params)
  }
</script>
```

## modules/product-dialog.vue 模板

```vue
<template>
  <ElDialog
    v-model="dialogVisible"
    :title="dialogType === 'add' ? '新增商品' : '编辑商品'"
    width="30%"
    align-center
  >
    <ElForm ref="formRef" :model="formData" :rules="rules" label-width="80px">
      <ElFormItem label="商品名" prop="productName">
        <ElInput v-model="formData.productName" placeholder="请输入商品名" />
      </ElFormItem>
      <ElFormItem label="价格" prop="price">
        <ElInputNumber v-model="formData.price" :min="0" :precision="2" />
      </ElFormItem>
      <ElFormItem label="状态" prop="status">
        <ElSelect v-model="formData.status">
          <ElOption label="上架" value="1" />
          <ElOption label="下架" value="2" />
        </ElSelect>
      </ElFormItem>
    </ElForm>
    <template #footer>
      <div class="dialog-footer">
        <ElButton @click="dialogVisible = false">取消</ElButton>
        <ElButton type="primary" @click="handleSubmit">提交</ElButton>
      </div>
    </template>
  </ElDialog>
</template>

<script setup lang="ts">
  import type { FormInstance, FormRules } from 'element-plus'

  interface Props {
    visible: boolean
    type: string
    productData?: Partial<Api.Product.ProductListItem>
  }
  interface Emits {
    (e: 'update:visible', value: boolean): void
    (e: 'submit'): void
  }
  const props = defineProps<Props>()
  const emit = defineEmits<Emits>()

  const dialogVisible = computed({
    get: () => props.visible,
    set: (v) => emit('update:visible', v)
  })
  const dialogType = computed(() => props.type)

  const formRef = ref<FormInstance>()

  const formData = reactive({
    productName: '',
    price: 0,
    status: '1'
  })

  const rules: FormRules = {
    productName: [{ required: true, message: '请输入商品名', trigger: 'blur' }],
    price: [{ required: true, message: '请输入价格', trigger: 'blur' }],
    status: [{ required: true, message: '请选择状态', trigger: 'change' }]
  }

  const initFormData = () => {
    const isEdit = props.type === 'edit' && props.productData
    const row = props.productData
    Object.assign(formData, {
      productName: isEdit && row ? row.productName ?? '' : '',
      price: isEdit && row ? row.price ?? 0 : 0,
      status: isEdit && row ? row.status ?? '1' : '1'
    })
  }

  watch(
    () => [props.visible, props.type, props.productData],
    ([visible]) => {
      if (visible) {
        initFormData()
        nextTick(() => formRef.value?.clearValidate())
      }
    },
    { immediate: true }
  )

  const handleSubmit = async () => {
    if (!formRef.value) return
    await formRef.value.validate((valid) => {
      if (valid) {
        ElMessage.success(dialogType.value === 'add' ? '新增成功' : '更新成功')
        dialogVisible.value = false
        emit('submit')
      }
    })
  }
</script>
```

## 关键点解释

- **`art-full-height` + `art-table-card`**：项目预定义的两个布局 class，前者撑满页面剩余高度，后者使表格区域自适应高度。不要重复造轮子写自己的 height 计算。
- **`useTable` 的 columnsFactory**：使用 `h()` 渲染 cell 而非 slot，避免不必要的模板嵌套。`formatter` 接收当前行 `row`，返回 VNode。
- **`Api.XXX.YYY` 类型直接用**：模板里、`ref<Type>()`、函数参数都可以直接写 `Api.Product.ProductListItem`，无需 import（它是 `src/types/api/api.d.ts` 里的全局 namespace）。
- **`v-model:visible` 配合 computed get/set**：在子组件内将 `props.visible` 转成可写的 `dialogVisible`，是项目里的固定写法。
- **重置/搜索经过 `replaceSearchParams`**：useTable 提供的方法，避免直接改 `pagination` 或重新挂载组件。
- **`refreshData` vs `getData`**：前者保持当前查询条件刷新，后者按当前 `apiParams` 触发。删除/提交后用 `refreshData`，新搜索条件用 `replaceSearchParams + getData`。

## 常见变体

- **批量删除**：使用 `selectedRows` 数组拼接 id 调用批量接口，配合 `ElMessageBox.confirm`。
- **导出**：表格头加按钮，调用 `XLSX` + `file-saver`（项目已自带依赖）。
- **树形/嵌套数据**：`useTable` 配置 `transform.dataTransformer` 重塑数据，或在 `ArtTable` 上传 `row-key`、`tree-props`。
- **不分页列表**：`apiParams` 不传分页字段，`columnsFactory` 不需要分页相关列；但仍推荐用 `useTable` 维护 `data` / `loading` 状态。

## 自检清单

完成后核对：

- [ ] 页面入口名为 `index.vue`，放在 `views/<模块>/<功能>/` 下
- [ ] 子组件放在同级 `modules/`，文件名 kebab-case
- [ ] `defineOptions({ name: 'XxxName' })` 写了
- [ ] 没有 import vue/pinia/router/element-plus 的 runtime API
- [ ] 所有类型走 `Api.<Namespace>.<Type>`，没写 `import type { Api... }`
- [ ] 列表请求走 `useTable`，不要手动调 axios
- [ ] 删除/确认对话框用 `ElMessageBox.confirm`，提示用 `ElMessage.success/error`
- [ ] 容器 class 用 `art-full-height` + `art-table-card`，不要写死高度
