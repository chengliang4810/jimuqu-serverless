# 日历模版

参考文件：`src/views/template/calendar/index.vue`

基于 Element Plus 的 `ElCalendar` 或第三方日历库（如 FullCalendar）。

## ElCalendar 基础用法

```vue
<template>
  <ElCalendar v-model="date">
    <template #date-cell="{ data }">
      <div class="calendar-cell">
        <p>{{ data.day.split('-').slice(2).join() }}</p>
        <p v-for="event in eventsOf(data.day)" :key="event.id" class="event-dot">
          {{ event.title }}
        </p>
      </div>
    </template>
  </ElCalendar>
</template>

<script setup lang="ts">
const date = ref(new Date())

const events = ref([
  { id: 1, date: '2026-05-20', title: '产品评审会' },
  { id: 2, date: '2026-05-25', title: '团建' }
])

const eventsOf = (day: string) => events.value.filter(e => e.date === day)
</script>

<style scoped lang="scss">
.calendar-cell {
  font-size: 12px;
}
.event-dot {
  color: var(--art-primary);
  padding: 2px 4px;
  background: var(--art-hover-color);
  border-radius: 2px;
  margin-top: 4px;
}
</style>
```

## FullCalendar 升级方案

如果需要更专业的功能（拖拽、周视图、月视图切换、时间轴），用 FullCalendar：

```bash
pnpm i @fullcalendar/vue3 @fullcalendar/core @fullcalendar/daygrid @fullcalendar/interaction
```

```vue
<template>
  <FullCalendar :options="calendarOptions" />
</template>

<script setup lang="ts">
import FullCalendar from '@fullcalendar/vue3'
import dayGridPlugin from '@fullcalendar/daygrid'
import interactionPlugin from '@fullcalendar/interaction'

const calendarOptions = {
  plugins: [dayGridPlugin, interactionPlugin],
  initialView: 'dayGridMonth',
  editable: true,
  events: [
    { title: '产品评审会', date: '2026-05-20' },
    { title: '团建', date: '2026-05-25' }
  ],
  dateClick: (info) => {
    ElMessage.info(`点击：${info.dateStr}`)
  }
}
</script>
```

## 数据加载

```typescript
const loadEvents = async (year: number, month: number) => {
  events.value = await fetchCalendarEvents({ year, month })
}

onMounted(() => loadEvents(2026, 5))
```

## 踩坑

- ElCalendar 自定义 cell 比较粗糙，复杂功能用 FullCalendar
- 跨月/跨年时要重新拉数据，否则只显示当月
- 时区问题：日期存储用 UTC，显示按本地时区
- 事件多时一格放不下，要展开/折叠
- 移动端日历建议改用列表视图（FullCalendar 的 `listMonth`）
