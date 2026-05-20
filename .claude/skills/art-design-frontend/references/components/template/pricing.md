# 定价模版

参考文件：`src/views/template/pricing/index.vue`

用于：付费套餐展示、订阅页、销售页。

## 三栏定价（最常见）

```vue
<template>
  <ElRow :gutter="20">
    <ElCol :xs="24" :sm="8" v-for="plan in plans" :key="plan.id">
      <ElCard
        class="pricing-card"
        :class="{ 'is-featured': plan.featured }"
        shadow="hover"
      >
        <div class="text-center">
          <h3 class="text-xl font-bold">{{ plan.name }}</h3>
          <p class="text-g-500 mt-2">{{ plan.description }}</p>
          <div class="my-6">
            <span class="text-4xl font-bold">¥{{ plan.price }}</span>
            <span class="text-g-500">/{{ plan.period }}</span>
          </div>
          <ul class="text-left space-y-3">
            <li v-for="feat in plan.features" :key="feat" class="flex-c gap-2">
              <ArtSvgIcon icon="ri:check-line" class="text-success" />
              <span>{{ feat }}</span>
            </li>
          </ul>
          <ElButton
            class="w-full mt-6"
            :type="plan.featured ? 'primary' : 'default'"
            @click="subscribe(plan)"
          >
            {{ plan.featured ? '立即升级' : '选择套餐' }}
          </ElButton>
        </div>
      </ElCard>
    </ElCol>
  </ElRow>
</template>

<script setup lang="ts">
interface Plan {
  id: string
  name: string
  description: string
  price: number
  period: string   // '月' / '年'
  featured?: boolean
  features: string[]
}

const plans = ref<Plan[]>([
  {
    id: 'basic',
    name: '基础版',
    description: '适合个人开发者',
    price: 0,
    period: '永久',
    features: ['基础功能', '社区支持', '单用户']
  },
  {
    id: 'pro',
    name: '专业版',
    description: '适合小团队',
    price: 99,
    period: '月',
    featured: true,
    features: ['全部功能', '优先支持', '5 用户', '定制主题']
  },
  {
    id: 'enterprise',
    name: '企业版',
    description: '适合大型企业',
    price: 999,
    period: '月',
    features: ['全部功能', '7×24 支持', '无限用户', 'SSO', '审计日志']
  }
])

const subscribe = (plan: Plan) => {
  router.push({ name: 'Checkout', query: { planId: plan.id } })
}
</script>

<style scoped lang="scss">
.pricing-card {
  height: 100%;
  border: 2px solid transparent;
  transition: all 0.3s;

  &.is-featured {
    border-color: var(--art-primary);
    transform: scale(1.05);
  }

  &:hover {
    border-color: var(--art-primary);
  }
}
</style>
```

## 切换计费周期（月/年）

```vue
<template>
  <ElRadioGroup v-model="billingCycle" class="mb-6">
    <ElRadioButton label="month">按月</ElRadioButton>
    <ElRadioButton label="year">按年（省 20%）</ElRadioButton>
  </ElRadioGroup>

  <!-- pricing cards 用 computed 切换显示价格 -->
</template>

<script setup lang="ts">
const billingCycle = ref<'month' | 'year'>('month')

const displayPlans = computed(() => plans.value.map(p => ({
  ...p,
  displayPrice: billingCycle.value === 'year'
    ? Math.round(p.price * 12 * 0.8)
    : p.price,
  displayPeriod: billingCycle.value === 'year' ? '年' : '月'
})))
</script>
```

## 踩坑

- "推荐"套餐用 `transform: scale(1.05)` 视觉突出
- 价格用千分位（高价时）
- "/月" "/年" 文案左对齐数字
- 移动端三栏会挤，改成单栏垂直堆叠
- 价格币种、税点（含税/不含税）要明确
