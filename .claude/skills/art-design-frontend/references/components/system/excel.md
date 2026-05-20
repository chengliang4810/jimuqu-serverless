# Excel 导入导出

项目已封装 `ArtExcelExport` 和 `ArtExcelImport` 两个组件，基于 `xlsx` + `file-saver`。位置：`src/components/core/forms/art-excel-export/` 与 `art-excel-import/`。

## 导出：ArtExcelExport

### 基础用法

```vue
<template>
  <ArtExcelExport
    :data="tableData"
    filename="用户数据"
    sheet-name="用户列表"
    type="success"
    :headers="headers"
    auto-index
    :columns="columnConfig"
    @export-success="handleSuccess"
    @export-error="handleError"
  >
    导出 Excel
  </ArtExcelExport>
</template>

<script setup lang="ts">
const tableData = ref([
  { name: '李四', age: 20, city: '上海' },
  { name: '张三', age: 25, city: '北京' }
])

// 表头映射（简单模式）
const headers = { name: '姓名', age: '年龄', city: '城市' }

// 列配置（详细模式）
const columnConfig = {
  name: { title: '姓名', width: 20 },
  age: {
    title: '年龄',
    width: 10,
    formatter: (value) => `${value} 岁`
  },
  city: { title: '城市', width: 12 }
}

const handleSuccess = (filename: string, count: number) => {
  ElMessage.success(`已导出 ${count} 条到 ${filename}`)
}
</script>
```

### 主要 Props

| Prop | 默认 | 说明 |
| --- | --- | --- |
| `data` | - | **必填**，数据数组 |
| `filename` | `'export_日期'` | 不含扩展名 |
| `sheetName` | `'Sheet1'` | |
| `type` | `'primary'` | 按钮类型 |
| `autoIndex` | `false` | 自动加序号列 |
| `indexColumnTitle` | `'序号'` | |
| `headers` | - | 简单表头映射 `{ field: label }` |
| `columns` | - | 详细列配置 `{ field: { title, width, formatter } }` |
| `maxRows` | `100000` | 最大行数 |
| `showSuccessMessage` | `true` | |
| `workbookOptions` | - | 工作簿元数据 `{ creator, lastModifiedBy, created }` |

### Emits

- `before-export(data)` — 导出前回调
- `export-success(filename, rowCount)`
- `export-error(error)`
- `export-progress(progress)` — 0-100

## 导入：ArtExcelImport

### 基础用法

```vue
<template>
  <ArtExcelImport @import-success="handleImport" @import-error="handleImportError">
    <template #default>上传 Excel</template>
  </ArtExcelImport>
</template>

<script setup lang="ts">
const handleImport = (data: Array<Record<string, unknown>>) => {
  // 列名直接作为 key
  const items = data.map((row) => ({
    name: String(row['姓名'] ?? ''),
    age: Number(row['年龄']) || 0,
    city: String(row['城市'] ?? '')
  }))
  tableData.value = items
  ElMessage.success(`导入 ${items.length} 条`)
}

const handleImportError = (err: Error) => {
  ElMessage.error(`导入失败：${err.message}`)
}
</script>
```

## 踩坑

- 导入时 Excel 列名直接当 key，写代码时要和 Excel 模板列名严格匹配
- 列配置和简单 headers 二选一，详细配置（columns）优先
- formatter 接收 `(value, row, index)`
- 大数据量导出要给 maxRows 留余地，否则会截断
- 文件名会自动加时间戳防重名
- 导入 `.xls` 旧格式支持但速度慢，推荐 `.xlsx`
