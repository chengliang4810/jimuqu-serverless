# 礼花效果（mittBus.emit triggerFireworks）

位置：`src/components/core/layouts/art-fireworks-effect/index.vue`。Canvas 原生实现，通过 mitt 事件触发。

## 触发方式

```typescript
import { mittBus } from '@/utils/sys'

// 几何图形礼花（默认）
mittBus.emit('triggerFireworks')

// 带图片的礼花
import hbImg from '@imgs/ceremony/hb.png'  // 红包图
mittBus.emit('triggerFireworks', hbImg)
```

## 适用场景

- 登录成功欢迎动画
- 订单/支付成功
- 节日/纪念日触发（项目 `src/config/festival.ts` 可配预设）
- 完成大任务的庆祝反馈
- 大屏数据展示的氛围烘托

## 用例：连续礼花秀

```typescript
const fireMultiple = (count: number, imgSrc = '') => {
  let fired = 0
  const timer = setInterval(() => {
    mittBus.emit('triggerFireworks', imgSrc)
    fired++
    if (fired >= count) clearInterval(timer)
  }, 1000)
}

fireMultiple(10, '')           // 10 次几何礼花
fireMultiple(20, snowImg)      // 20 次雪花
```

## 配置（来自源码常量）

- 粒子池容量：600（同时存活上限）
- 每次爆炸：200 粒子
- 形状：矩形/圆/三角/椭圆/图片
- 物理：重力、旋转衰减、透明度淡出
- 配色：红、粉、蓝、绿、紫、青预设

## 节日预设

`src/config/festival.ts` 可定义节日触发条件（日期范围、用户首次访问等），主布局会在条件满足时自动触发。

## 踩坑

- 全屏需要把 `ArtFireworksEffect` 组件挂在最外层布局（已默认挂载）
- 同一时间触发太多会卡，配合粒子池上限
- 移动端弱机会掉帧，建议在 mobile 模式下禁用
- 图片建议 PNG 透明背景，否则有方形包围
- 别在用户登录时连发太多，过度营销反感
