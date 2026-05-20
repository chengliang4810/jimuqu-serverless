# 地图模版

参考文件：`src/views/template/map/index.vue`

地图基于 **ECharts 地理坐标系 + GeoJSON**。项目里没引第三方地图 SDK（如百度/高德），而是用 ECharts 的 `map` 系列做轻量地图可视化。

## 何时使用

- 数据地图（按省/市着色）
- 标记点（散点图叠加在地图上）
- 数据流向（迁徙图）

如果需要真实地理地图（道路、卫星图、POI 等），需要单独引入百度地图 / 高德地图 SDK，不在本模版范围内。

## 基础用法

```vue
<template>
  <div ref="mapRef" class="w-full h-[500px]"></div>
</template>

<script setup lang="ts">
import { useChart } from '@/hooks/core/useChart'
import * as echarts from 'echarts'
import chinaJson from '@/assets/map/china.json'   // 项目自带 GeoJSON

const mapRef = ref<HTMLDivElement>()

// 注册地图
echarts.registerMap('china', chinaJson as any)

const provinceData = [
  { name: '北京', value: 1200 },
  { name: '上海', value: 980 },
  { name: '广东', value: 1500 },
  // ...
]

const option = computed(() => ({
  tooltip: {
    trigger: 'item',
    formatter: (p: any) => `${p.name}: ${p.value ?? 0}`
  },
  visualMap: {
    min: 0,
    max: 2000,
    text: ['高', '低'],
    inRange: { color: ['#e0f3f8', '#4575b4'] }
  },
  series: [{
    type: 'map',
    map: 'china',
    roam: true,             // 允许拖动+缩放
    label: { show: true, fontSize: 10 },
    data: provinceData
  }]
}))

useChart(mapRef, option)
</script>
```

## 散点叠加地图

```typescript
const option = {
  geo: {
    map: 'china',
    roam: true,
    itemStyle: { areaColor: '#f5f7fa', borderColor: '#999' }
  },
  series: [{
    type: 'scatter',
    coordinateSystem: 'geo',
    data: [
      { name: '北京', value: [116.4074, 39.9042, 100] },
      { name: '上海', value: [121.4737, 31.2304, 80] }
    ],
    symbolSize: (val) => Math.sqrt(val[2]) * 2
  }]
}
```

## 迁徙图（线 + 点）

```typescript
const lines = [
  { fromName: '北京', toName: '上海', coords: [[116.4, 39.9], [121.5, 31.2]] }
]

const option = {
  geo: { map: 'china', roam: true },
  series: [
    {
      type: 'lines',
      coordinateSystem: 'geo',
      data: lines,
      effect: { show: true, period: 6, trailLength: 0.7 },
      lineStyle: { color: 'var(--art-primary)', width: 1, curveness: 0.2 }
    }
  ]
}
```

## GeoJSON 来源

- 全国：`@/assets/map/china.json`（项目自带）
- 省级：`https://geojson.cn/` 或 `https://datav.aliyun.com/portal/school/atlas/area_selector`
- 自定义：从国家测绘局导出后转 GeoJSON

## 踩坑

- 地图未注册就用会报错，必须先 `echarts.registerMap`
- GeoJSON 文件大（几 MB），按需懒加载
- 商用项目需注意地图数据合规（边界、国界等）
- 移动端 `roam: true` 可能与页面滚动冲突，需禁用
- 大量散点（>1000）用 `large: true` + `largeThreshold`
