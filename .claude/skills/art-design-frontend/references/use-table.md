# useTable Hook 详尽指南

`useTable` 是项目最重要的 hook，所有列表/CRUD 页面都依赖它。位置：`src/hooks/core/useTable.ts`。

## 何时使用

- 任何"表格 + 分页 + 搜索 + 行操作"的页面
- 看到 `Api.Common.PaginatedResponse<T>` 这种返回类型，就该用它
- 即便不分页，也建议用它来管理 `data` / `loading` / `error` 状态

**不要手动**自己写 `axios.get` + `ref([])` + `ref(false)` + 自己管 pagination——会和项目体系脱节。

## 完整配置结构

```typescript
useTable({
  core: { /* 必填 */ },
  transform: { /* 可选：数据/响应转换 */ },
  performance: { /* 可选：缓存/防抖 */ },
  hooks: { /* 可选：生命周期回调 */ }
})
```

### core 配置（必填）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `apiFn` | `(params) => Promise<R>` | **必填** | API 请求函数 |
| `apiParams` | `Partial<TParams>` | `{}` | 初始请求参数 |
| `excludeParams` | `string[]` | `[]` | 不发到后端的字段名 |
| `immediate` | `boolean` | `true` | 挂载时是否立即请求 |
| `columnsFactory` | `() => ColumnOption[]` | `undefined` | 表格列工厂函数 |
| `paginationKey.current` | `string` | `'current'` | 当前页字段名映射 |
| `paginationKey.size` | `string` | `'size'` | 每页条数字段名映射 |

### transform 配置（按需）

```typescript
transform: {
  dataTransformer: (records) => records.map(...)   // 改造原始数据
  responseAdapter: (resp) => ({ records, total })  // 处理非标响应
}
```

### performance 配置（按需）

```typescript
performance: {
  enableCache: false,           // 启用查询缓存
  cacheTime: 5 * 60 * 1000,     // 缓存有效期 5min
  debounceTime: 300,            // 搜索防抖
  maxCacheSize: 50              // 最多缓存多少不同查询
}
```

### hooks 配置（按需）

```typescript
hooks: {
  onSuccess: (data, response) => {},  // 网络请求成功
  onError: (error) => {},
  onCacheHit: (data, response) => {}, // 命中缓存（区别于 onSuccess）
  onLoading: (loading) => {},
  resetFormCallback: () => {}         // 重置搜索表单时回调
}
```

## 返回值清单

### 数据相关

- `data: Ref<TRecord[]>` — 表格数据
- `loading: Readonly<Computed>` — 加载状态
- `error: Readonly<Ref>` — 错误对象
- `isEmpty: Computed<boolean>` — 数据为空
- `hasData: Computed<boolean>` — 有数据

### 分页相关

- `pagination` — `{ current, size, total }` 只读
- `paginationMobile` — 移动端配置（自动 small）
- `handleSizeChange(size)` — 页大小变化
- `handleCurrentChange(page)` — 翻页

### 搜索相关

- `searchParams` — 当前搜索参数（reactive）
- `replaceSearchParams(params)` — **替换**整个参数对象（清掉旧字段）
- `resetSearchParams()` — 重置回 `apiParams` 初值

### 数据操作

- `fetchData(params?)` — 保持当前页拉取
- `getData(params?)` — 重置到第一页拉取（搜索常用）
- `getDataDebounced(params?)` — 带 300ms 防抖
- `clearData()` — 清空表格

### 五种刷新方法（这是重点）

| 方法 | 适用场景 |
| --- | --- |
| `refreshData()` | 全量刷新，清所有缓存 |
| `refreshSoft()` | 仅清当前查询缓存，保持页码 |
| `refreshCreate()` | **新增成功后**：回到第一页 |
| `refreshUpdate()` | **编辑成功后**：保持当前页 |
| `refreshRemove()` | **删除成功后**：智能处理页码（防最后一条删完页空） |

### 列管理（当传了 `columnsFactory`）

- `columns` — 过滤后的可见列
- `columnChecks` — 列显示开关
- `addColumn(col, index?)` / `removeColumn(prop)` / `toggleColumn(prop, visible?)` / `updateColumn` / `reorderColumns(from, to)` / `resetColumns()`

### 缓存控制

- `cacheInfo: { total, size, hitRate }` — 缓存统计
- `clearCache(strategy, context)` — 4 种策略：CLEAR_ALL / CLEAR_CURRENT / CLEAR_PAGINATION / CLEAR_EXPIRED
- `clearExpiredCache()` — 清过期项

## 标准用法（最常见的 CRUD）

```typescript
const searchForm = ref({
  productName: undefined,
  status: '1'
})

const {
  columns, columnChecks,
  data, loading, pagination,
  getData,
  replaceSearchParams,
  resetSearchParams,
  handleSizeChange,
  handleCurrentChange,
  refreshData,
  refreshCreate,
  refreshUpdate,
  refreshRemove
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
      { prop: 'productName', label: '商品名' },
      { prop: 'price', label: '价格', sortable: true },
      {
        prop: 'status',
        label: '状态',
        formatter: (row) => h(ElTag, { type: row.status === '1' ? 'success' : 'info' }, () => row.status === '1' ? '上架' : '下架')
      },
      {
        prop: 'operation',
        label: '操作',
        fixed: 'right',
        formatter: (row) =>
          h('div', [
            h(ArtButtonTable, { type: 'edit', onClick: () => editRow(row) }),
            h(ArtButtonTable, { type: 'delete', onClick: () => deleteRow(row) })
          ])
      }
    ]
  }
})

// 搜索
const handleSearch = (params) => {
  replaceSearchParams(params)
  getData()
}

// 删除
const deleteRow = async (row) => {
  await ElMessageBox.confirm('确定删除？', '提示', { type: 'warning' })
  await fetchDeleteProduct(row.id)
  refreshRemove()   // 注意：删除后用 refreshRemove，自动处理页码
}

// 弹窗提交后
const onSubmit = (mode) => {
  dialogVisible.value = false
  if (mode === 'add') refreshCreate()    // 新增 → 回第一页
  else refreshUpdate()                    // 编辑 → 保持当前页
}
```

## 进阶用法

### 1. 自定义分页字段映射

后端用 `pageNum/pageSize` 而非 `current/size`：

```typescript
useTable({
  core: {
    apiFn: fetchData,
    paginationKey: {
      current: 'pageNum',
      size: 'pageSize'
    }
  }
})
```

或者修改 `src/utils/table/tableConfig.ts` 改全局默认值。

### 2. 不分页的列表

```typescript
useTable({
  core: {
    apiFn: fetchAllItems,
    paginationKey: { current: 'page', size: 'limit' }
  },
  performance: { enableCache: true }   // 建议缓存
})
```

### 3. 响应格式适配（后端返回非标准）

后端如果返回 `{ list: [], totalCount: N }` 而不是 `{ records: [], total: N }`：

```typescript
useTable({
  core: { apiFn: fetchData },
  transform: {
    responseAdapter: (resp) => ({
      records: resp.list,
      total: resp.totalCount,
      current: resp.page,
      size: resp.size
    })
  }
})
```

或编辑 `src/utils/table/tableConfig.ts` 的 `recordFields` / `totalFields` 加上你的字段名。

### 4. 数据二次加工

```typescript
useTable({
  core: { apiFn: fetchUsers },
  transform: {
    dataTransformer: (records) => records.map(r => ({
      ...r,
      fullName: `${r.firstName} ${r.lastName}`
    }))
  }
})
```

### 5. 列控制（用户自选显示哪些列）

```typescript
const { columns, columnChecks, toggleColumn } = useTable({
  core: {
    apiFn: fetchData,
    columnsFactory: () => [
      { prop: 'id', label: 'ID', visible: true },
      { prop: 'name', label: '名称', visible: true },
      { prop: 'email', label: '邮箱', visible: false }   // 默认隐藏
    ]
  }
})

// 配合 ArtTableHeader 实现「列设置」
// <ArtTableHeader v-model:columns="columnChecks" />
```

## 完整搜索/重置/刷新链路

```typescript
// 1. 搜索：替换参数 → 回到第一页
const handleSearch = (params) => {
  replaceSearchParams(params)
  getData()
}

// 2. 重置：自动调 resetFormCallback 重置搜索栏 UI
const handleReset = () => {
  searchForm.value = { ...initialSearchForm }
  resetSearchParams()
}

// 3. 配置回调（保证 store 内的 searchForm 也被清）
useTable({
  core: { /* ... */ },
  hooks: {
    resetFormCallback: () => {
      searchForm.value = { ...initialSearchForm }
    }
  }
})
```

## 项目内高级用法示例

实战参考：

- `src/views/system/user/index.vue` — 标准 CRUD
- `src/views/system/role/index.vue` — 含批量操作
- `src/views/system/menu/index.vue` — 树形数据
- `src/views/examples/tables/basic.vue` — 基础示例

## 踩坑清单

| 问题 | 原因 | 修正 |
| --- | --- | --- |
| 搜索后旧参数残留 | 用了 `Object.assign(searchParams, ...)` | 用 `replaceSearchParams(newParams)` |
| 新增后停在原页 | 用了 `refreshData()` | 改用 `refreshCreate()` |
| 删完最后一条数据页面空 | 用了 `refreshData()` | 改用 `refreshRemove()` |
| 缓存命中导致搜索结果错 | 启用 cache 但未清 | `clearCache(CLEAR_CURRENT)` |
| 分页器显示 0 条 | 响应字段名不匹配 | 检查 `tableConfig.totalFields` 或写 `responseAdapter` |
| 列控制不生效 | columnChecks 没绑定到 header | `<ArtTableHeader v-model:columns="columnChecks">` |
| 切换列后 visible 不同步 | 自己在 columnsFactory 里维护了 visible | 让 useTable 内部管，不要双写 |

## 反模式

❌ 自己写 `axios.get + ref([]) + ref(false)`
❌ 自己监听 `pagination.current` 触发 `fetchData`
❌ `searchParams.value = newParams`（直接赋值不响应式）
❌ 删除后只调 `data.value = data.value.filter(...)`（不刷新总数）
❌ 在 `columnsFactory` 里用 `formatter: (row) => row.foo + ' 元'` 写字符串（应该返回 VNode 或纯字段值）
