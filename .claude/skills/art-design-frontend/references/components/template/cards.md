# 卡片模版

参考文件：`src/views/template/cards/index.vue`

项目内置一套数据/进度/图表/列表/图片卡片组件，**做仪表盘/统计页直接复用，不要从零写**。

## 可用卡片

| 组件 | 用途 |
| --- | --- |
| `ArtStatsCard` | 统计卡片（数字 + 标题 + 图标 + 趋势） |
| `ArtProgressCard` | 进度卡片（百分比 + 颜色） |
| `ArtLineChartCard` | 迷你折线图卡片（指标 + 趋势百分比） |
| `ArtDataListCard` | 数据列表（待办、消息） |
| `ArtTimelineListCard` | 时间线卡片（最近交易、操作日志） |
| `ArtImageCard` | 图片卡片（博客封面、新闻） |

## 标准 Stats 卡片

```vue
<ArtStatsCard
  :icon="card.icon"
  :iconStyle="card.iconStyle"
  :title="card.title"
  :description="card.description"
  :showArrow="card.showArrow"
/>

<!-- 数字滚动版 -->
<ArtStatsCard
  :icon="card.icon"
  :count="card.count"
  :description="card.description"
  :decimals="0"
  separator=","
/>
```

## 进度卡片

```vue
<ArtProgressCard
  :percentage="card.percentage"
  :title="card.title"
  :color="card.color"
  :icon="card.icon"
/>
```

## 折线图卡片

```vue
<ArtLineChartCard
  :isMiniChart="true"
  :value="2545"
  :percentage="1.2"
  :height="9.5"
/>
```

## 数据列表卡片

```vue
<ArtDataListCard
  :list="todoList"
  title="待办事项"
  :maxCount="4"
  :showMoreButton="true"
/>
```

## 时间线卡片

```vue
<ArtTimelineListCard :list="recentTxList" title="最近交易" />
```

## 图片卡片

```vue
<ArtImageCard
  :imageUrl="card.imageUrl"
  :title="card.title"
  :category="card.category"
  :readTime="card.readTime"
  :views="card.views"
  :comments="card.comments"
/>
```

## 栅格布局

```vue
<ElRow :gutter="12">
  <ElCol :xs="24" :sm="12" :md="6" v-for="card in statsCards" :key="card.id">
    <ArtStatsCard v-bind="card" />
  </ElCol>
</ElRow>
```

## 复用流程（做新仪表盘）

1. 直接复制 `src/views/template/cards/index.vue` 当起点
2. 改 `statsCards` / `progressCards` 等数据数组（图标走 `ri:` 前缀，颜色走 `var(--theme-color)` 等变量）
3. 调整 `ElCol` 响应式断点
4. 接入真实接口（用 `useTable` 或 `onMounted` + `fetchXxx`）

## 踩坑

- 图标走 Iconify 前缀（`ri:bar-chart-box-line`），不要写本地图片路径
- 颜色用 CSS 变量，方便深浅色和主题切换
- 卡片间距用 `gutter` + `mb-5`（margin-bottom）
- 图片走 `@imgs/cover/img1.webp` 别名 import
