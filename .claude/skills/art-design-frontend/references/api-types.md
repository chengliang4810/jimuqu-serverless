# API 与类型定义规范

适用场景：新增后端接口调用，或新增/修改 TypeScript 类型。

## 文件分工

| 文件 | 作用 |
| --- | --- |
| `src/api/<模块>.ts` | 请求函数 `fetchXxx`，按业务模块组织 |
| `src/types/api/api.d.ts` | 全局 `declare namespace Api { ... }`，按业务命名空间组织 |
| `src/utils/http/index.ts` | request 封装，**不要改** |

## 类型定义：`src/types/api/api.d.ts`

整个文件被一个顶层 `declare namespace Api` 包住，下面按业务领域分子 namespace。

### 命名 namespace 的规则

- `Common`：通用类型（分页、状态枚举、基础响应）
- `Auth`：登录、注册、token 相关
- 按业务领域命名：`SystemManage`、`Product`、`Order`、`Article`...

### 通用基础类型（已存在，复用就行）

```typescript
declare namespace Api {
  namespace Common {
    interface PaginationParams {
      current: number
      size: number
      total: number
    }

    type CommonSearchParams = Pick<PaginationParams, 'current' | 'size'>

    interface PaginatedResponse<T = any> {
      records: T[]
      current: number
      size: number
      total: number
    }

    type EnableStatus = '1' | '2'
  }
}
```

### 新增业务 namespace 模板

以"商品"为例，加到 `api.d.ts` 里：

```typescript
declare namespace Api {
  /** 商品管理 */
  namespace Product {
    /** 商品列表项 */
    interface ProductListItem {
      id: number
      productName: string
      price: number
      status: string
      coverUrl: string
      categoryId: number
      createBy: string
      createTime: string
      updateBy: string
      updateTime: string
    }

    /** 商品列表（分页） */
    type ProductList = Api.Common.PaginatedResponse<ProductListItem>

    /** 商品搜索参数 */
    type ProductSearchParams = Partial<
      Pick<ProductListItem, 'id' | 'productName' | 'status' | 'categoryId'> &
        Api.Common.CommonSearchParams
    >

    /** 新增商品参数 */
    type ProductCreateParams = Omit<ProductListItem, 'id' | 'createBy' | 'createTime' | 'updateBy' | 'updateTime'>

    /** 编辑商品参数 */
    type ProductUpdateParams = ProductCreateParams & { id: number }
  }
}
```

### 类型组织套路

| 场景 | 推荐写法 |
| --- | --- |
| 列表项 | `interface XxxListItem { ... }` |
| 列表分页响应 | `type XxxList = Api.Common.PaginatedResponse<XxxListItem>` |
| 搜索参数 | `type XxxSearchParams = Partial<Pick<XxxListItem, '字段'> & Api.Common.CommonSearchParams>` |
| 新增参数 | `Omit<XxxListItem, 'id' \| 'createBy' \| 'createTime' \| ...>` |
| 编辑参数 | `XxxCreateParams & { id: number }` |
| 详情响应 | 通常复用 `XxxListItem` 或单独 `interface XxxDetail` |

## API 请求：`src/api/<模块>.ts`

每个模块一个文件，集中存放该模块所有请求函数。

### 完整模板

```typescript
import request from '@/utils/http'

/** 获取商品列表 */
export function fetchGetProductList(params: Api.Product.ProductSearchParams) {
  return request.get<Api.Product.ProductList>({
    url: '/api/product/list',
    params
  })
}

/** 获取商品详情 */
export function fetchGetProductDetail(id: number) {
  return request.get<Api.Product.ProductListItem>({
    url: `/api/product/${id}`
  })
}

/** 新增商品 */
export function fetchCreateProduct(params: Api.Product.ProductCreateParams) {
  return request.post<null>({
    url: '/api/product',
    params,
    showSuccessMessage: true
  })
}

/** 编辑商品 */
export function fetchUpdateProduct(params: Api.Product.ProductUpdateParams) {
  return request.put<null>({
    url: '/api/product',
    params,
    showSuccessMessage: true
  })
}

/** 删除商品 */
export function fetchDeleteProduct(id: number) {
  return request.delete<null>({
    url: `/api/product/${id}`,
    showSuccessMessage: true
  })
}

/** 批量删除商品 */
export function fetchBatchDeleteProducts(ids: number[]) {
  return request.delete<null>({
    url: '/api/product/batch',
    params: { ids },
    showSuccessMessage: true
  })
}

/** 上传商品图片 */
export function fetchUploadProductImage(file: File) {
  const formData = new FormData()
  formData.append('file', file)
  return request.post<{ url: string }>({
    url: '/api/product/upload',
    params: formData
  })
}
```

## 命名规则细节

| 动作 | 函数名 |
| --- | --- |
| 列表 | `fetchGetXxxList` |
| 详情 | `fetchGetXxxDetail` 或 `fetchGetXxx` |
| 新增 | `fetchCreateXxx` 或 `fetchAddXxx`（参考相邻模块） |
| 编辑 | `fetchUpdateXxx` |
| 删除 | `fetchDeleteXxx` |
| 上传 | `fetchUploadXxx` |
| 导出 | `fetchExportXxx` |
| 操作类（启用/禁用等） | `fetchEnableXxx`、`fetchDisableXxx` |

**全部以 `fetch` 开头**，方便和 store/util 函数区分。

## request 用法要点

- `request.get<T>` / `request.post<T>` / `request.put<T>` / `request.delete<T>`：泛型 `T` 是**已解包**的响应数据，不需要写 `BaseResponse<T>`
- `params`：GET 时作为 query string，POST/PUT 时作为 body（自动 JSON 序列化）
- `showSuccessMessage: true`：成功后弹 Element Plus 的 success toast，**写/删/改类接口推荐开启**
- `showErrorMessage: false`：禁用错误自动弹窗（默认开），**仅在你需要自定义错误展示时关闭**
- 上传文件传 `FormData`，request 会跳过 JSON 序列化

## 调用方使用类型

页面中：

```typescript
import { fetchGetProductList, fetchDeleteProduct } from '@/api/product'

// 列表（usually via useTable）
const { data } = useTable({
  core: { apiFn: fetchGetProductList, apiParams: { current: 1, size: 20 } }
})

// 单个调用
const detail = await fetchGetProductDetail(id)  // detail: Api.Product.ProductListItem
detail.productName  // 类型推导出来了
```

## 错误处理

`request` 已经处理了 401（自动登出）、显示错误 toast。业务层只需关心成功路径；如果要捕获特定错误：

```typescript
import { HttpError } from '@/utils/http/error'

try {
  await fetchCreateProduct(params)
} catch (err) {
  if (err instanceof HttpError && err.code === 409) {
    // 冲突，做特殊处理
  }
  // 其它错误已经被 toast 自动提示
}
```

## 自检清单

- [ ] 类型加在 `src/types/api/api.d.ts` 的对应 namespace 下
- [ ] 列表用 `Api.Common.PaginatedResponse<T>`
- [ ] 搜索参数用 `Partial<Pick<...> & Api.Common.CommonSearchParams>`
- [ ] api 函数命名 `fetch + 动作 + 资源`
- [ ] 写/删/改接口加 `showSuccessMessage: true`
- [ ] 没有直接 import axios，全部经过 `@/utils/http`
- [ ] 在模板/script 里使用 `Api.<Namespace>.<Type>`，没有 import
