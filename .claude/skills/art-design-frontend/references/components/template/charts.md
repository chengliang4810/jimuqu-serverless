# 图表模版

参考文件：`src/views/template/charts/*.vue`，配合 `src/components/core/charts/` 和 `src/hooks/core/useChart.ts`。

图表技术栈：**ECharts 6**，封装在 `useChart` hook 里。

## 何时使用

- 仪表盘、数据可视化页
- 任何 KPI / 趋势 / 占比展示

## 基础用法（useChart）

```vue
<template>
  <div ref="chartRef" class="w-full h-80"></div>
</template>

<script setup lang="ts">
import { useChart } from '@/hooks/core/useChart'
import type { EChartsOption } from 'echarts'

const chartRef = ref<HTMLDivElement>()

const option = computed<EChartsOption>(() => ({
  title: { text: '月度销售' },
  tooltip: { trigger: 'axis' },
  xAxis: {
    type: 'category',
    data: ['Jan', 'Feb', 'Mar', 'Apr', 'May']
  },
  yAxis: { type: 'value' },
  series: [
    {
      data: [120, 200, 150, 80, 70],
      type: 'line',
      smooth: true,
      itemStyle: { color: 'var(--art-primary)' }   // 用主题色
    }
  ]
}))

useChart(chartRef, option)
</script>
```

`useChart` 内部处理：

- 自动初始化 ECharts 实例
- 监听容器尺寸 resize
- 监听 `option` 变化更新图表
- 监听主题切换刷新图表
- 卸载时销毁

## 主题适配

ECharts 配色用 CSS 变量字符串（`'var(--art-primary)'`）会被 useChart 解析为实际颜色。或者更直接：

```typescript
import { getCssVar } from '@/utils/ui/colors'

const primary = getCssVar('--art-primary')

const option = {
  series: [{ itemStyle: { color: primary }, ... }]
}
```

## 常见图表

参考 `src/views/template/charts/` 下的：

- 折线图（line）
- 柱状图（bar）
- 饼图（pie）
- 雷达图（radar）
- 仪表盘（gauge）
- 地图（map）
- 散点图（scatter）

每个都有完整 demo，复制改数据即可。

## 大屏/仪表盘组件

`ArtLineChartCard` / `ArtBarChartCard` / `ArtPieChartCard`：把图表 + 卡片样式打包，常用于仪表盘卡片格。

```vue
<ArtLineChartCard
  :isMiniChart="true"
  :value="2545"
  :percentage="1.2"
/>
```

## 数据加载流程

```typescript
const loading = ref(false)
const chartData = ref<{ date: string; value: number }[]>([])

onMounted(async () => {
  loading.value = true
  try {
    chartData.value = await fetchSalesTrend()
  } finally {
    loading.value = false
  }
})

const option = computed<EChartsOption>(() => ({
  xAxis: { type: 'category', data: chartData.value.map(d => d.date) },
  yAxis: { type: 'value' },
  series: [{
    data: chartData.value.map(d => d.value),
    type: 'line'
  }]
}))
```

## 踩坑

- 容器必须有显式高度（`h-80` 或 `:style="{ height: '320px' }"`），否则图表不显示
- option 用 `computed` 包，否则数据变化图表不更新
- 颜色要用 CSS 变量或 `getCssVar`，不要硬编码
- 大数据量（10000+）建议 `sampling: 'lttb'` 降采样
- 动态切深浅色后 ECharts 默认配色不变，需重新 setOption
