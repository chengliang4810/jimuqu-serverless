# 聊天模版

参考文件：`src/views/template/chat/index.vue`

项目内置一个 IM 风格的聊天页面：左侧联系人列表 + 中部消息流 + 输入框 + 表情/附件。

## 整体布局

```
┌─────────────────────────────────────────────┐
│ 联系人列表       │ 当前会话标题             │
│ ┌─────────┐    ├─────────────────────────┤
│ │ 头像+昵 │    │                          │
│ │ 最后消息│    │   消息流（自己/对方）    │
│ │ 时间+未 │    │                          │
│ └─────────┘    ├─────────────────────────┤
│ ...            │ 表情/附件/输入框          │
└─────────────────────────────────────────────┘
```

## 复用流程

1. 复制 `src/views/template/chat/index.vue` 为起点
2. 改造数据来源：
   - 联系人列表 → 改用真实 `Api.Chat.ContactItem`
   - 消息列表 → 改用真实 `Api.Chat.MessageItem`
3. 接入 WebSocket / SSE / 长轮询拉新消息
4. 适配真实头像、文件上传等

## 数据结构示例

```typescript
declare namespace Api {
  namespace Chat {
    interface ContactItem {
      id: number
      avatar: string
      nickName: string
      lastMessage: string
      lastMessageTime: string
      unreadCount: number
      online: boolean
    }

    interface MessageItem {
      id: number
      senderId: number
      receiverId: number
      content: string
      messageType: 'text' | 'image' | 'file' | 'voice'
      sendTime: string
      status: 'sending' | 'sent' | 'read' | 'failed'
    }
  }
}
```

## 关键交互

- **滚动到底部**：新消息到达时 `nextTick(() => scrollContainer.scrollTop = scrollContainer.scrollHeight)`
- **未读计数**：从联系人列表 `unreadCount` 累计，进入会话时清零
- **打字状态**：发送方监听 input，节流发送 typing 事件给后端转发
- **历史消息分页**：上滚到顶时加载更早的历史消息
- **表情**：用 emoji 库（如 `@vivocha/emoji-picker`）或字符表情

## 实时通信

```typescript
import { useWebSocket } from '@vueuse/core'

const { status, data, send } = useWebSocket('wss://api.example.com/ws')

watch(data, (raw) => {
  const msg = JSON.parse(raw)
  if (msg.type === 'new_message') {
    messageList.value.push(msg.payload)
  }
})

const sendMessage = (text: string) => {
  send(JSON.stringify({ type: 'send_message', content: text }))
}
```

## 踩坑

- 移动端键盘弹出会顶起消息流，要监听 `resize` 重新滚到底
- 消息记录太长用虚拟滚动（vue-virtual-scroller）
- 图片消息要 lazy load
- WebSocket 断线要重连 + 增量同步
- 已读/未读状态要服务端持久化，不能仅靠前端
- 私密内容要端到端加密
