# 第 24 章：Next.js UI

## 24.1 概述

CAIPE UI 是基于 Next.js 16 和 React 19 构建的现代化 Web 界面。

## 24.2 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Next.js | 16 | React 框架 |
| React | 19 | UI 库 |
| TypeScript | 5.x | 类型系统 |
| Zustand | 5.x | 状态管理 |
| Tailwind CSS | 3.x | 样式 |
| App Router | - | 路由 |

## 24.3 项目结构

```
ui/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (app)/             # 主应用页面
│   │   │   ├── page.tsx       # 首页
│   │   │   └── chat/
│   │   ├── api/               # API 路由
│   │   └── login/             # 登录页面
│   ├── components/            # React 组件
│   │   ├── chat/              # 聊天组件
│   │   ├── ui/                # 基础 UI 组件
│   │   └── layout/            # 布局组件
│   ├── store/                 # Zustand stores
│   │   ├── chat-store.ts      # 聊天状态
│   │   └── workflow-store.ts  # 工作流状态
│   ├── hooks/                 # 自定义 Hooks
│   │   ├── use-a2a-streaming.ts
│   │   └── use-rag-permissions.ts
│   └── types/                 # TypeScript 类型
│       └── index.ts
├── public/                    # 静态资源
└── package.json
```

## 24.4 A2A 集成

### 24.4.1 SSE 流式连接

```typescript
// hooks/use-a2a-streaming.ts

export function useA2AStreaming() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [isStreaming, setIsStreaming] = useState(false);

  const sendMessage = async (prompt: string) => {
    setIsStreaming(true);
    setMessages(prev => [...prev, { role: 'user', content: prompt }]);

    const response = await fetch('/api/chat/stream', {
      method: 'POST',
      body: JSON.stringify({ prompt }),
      headers: { 'Content-Type': 'application/json' }
    });

    const reader = response.body?.getReader();
    const decoder = new TextDecoder();

    while (reader) {
      const { done, value } = await reader.read();
      if (done) break;

      const chunk = decoder.decode(value);
      const events = parseSSSEvents(chunk);

      for (const event of events) {
        handleEvent(event);
      }
    }

    setIsStreaming(false);
  };

  return { messages, isStreaming, sendMessage };
}
```

### 24.4.2 SSE 事件解析

```typescript
function parseSSSEvents(data: string): A2AEvent[] {
  const lines = data.split('\n');
  const events: A2AEvent[] = [];

  for (const line of lines) {
    if (line.startsWith('data: ')) {
      const eventData = JSON.parse(line.slice(6));
      events.push(eventData);
    }
  }

  return events;
}

function handleEvent(event: A2AEvent) {
  switch (event.type) {
    case 'task_status_update':
      updateTaskStatus(event.status);
      break;
    case 'task_artifact_update':
      appendMessage(event.artifact);
      break;
  }
}
```

## 24.5 Zustand Store

### 24.5.1 Chat Store

```typescript
// store/chat-store.ts

interface ChatState {
  messages: Message[];
  isStreaming: boolean;
  currentSessionId: string | null;

  addMessage: (message: Message) => void;
  setStreaming: (streaming: boolean) => void;
  clearMessages: () => void;
}

export const useChatStore = create<ChatState>((set) => ({
  messages: [],
  isStreaming: false,
  currentSessionId: null,

  addMessage: (message) =>
    set((state) => ({
      messages: [...state.messages, message]
    })),

  setStreaming: (streaming) =>
    set({ isStreaming: streaming }),

  clearMessages: () =>
    set({ messages: [] })
}));
```

## 24.6 组件结构

### 24.6.1 聊天页面

```typescript
// app/(app)/chat/page.tsx

export default function ChatPage() {
  const { messages, isStreaming, sendMessage } = useA2AStreaming();

  return (
    <div className="flex flex-col h-screen">
      <Header />

      <div className="flex-1 overflow-y-auto p-4">
        <MessageList messages={messages} />
      </div>

      <div className="border-t p-4">
        <ChatInput
          onSend={sendMessage}
          disabled={isStreaming}
        />
      </div>
    </div>
  );
}
```

## 24.7 API 路由

### 24.7.1 流式代理

```typescript
// app/api/chat/stream/route.ts

export async function POST(req: Request) {
  const { prompt } = await req.json();

  // 转发到 A2A 服务器
  const response = await fetch(`${process.env.A2A_URL}/tasks/send-streaming`, {
    method: 'POST',
    body: JSON.stringify({
      prompt,
      sessionId: getSessionId()
    })
  });

  // 返回流式响应
  return new Response(response.body, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache'
    }
  });
}
```

## 24.8 配置

### 24.8.1 环境变量

```bash
# UI 配置
NEXT_PUBLIC_A2A_URL=http://localhost:8000
NEXT_PUBLIC_APP_NAME=CAIPE

# API 配置
A2A_URL=http://caipe-supervisor:8000
```

## 24.9 源码锚点

| 文件 | 用途 |
|------|------|
| `ui/src/app/` | Next.js App Router 页面 |
| `ui/src/store/` | Zustand stores |
| `ui/src/hooks/` | 自定义 Hooks |
| `ui/src/components/` | React 组件 |

## 24.10 本章小结

- Next.js 16 + React 19 构建现代化 UI
- SSE 实现流式 A2A 通信
- Zustand 管理聊天状态
- API 路由代理 A2A 请求
- Tailwind CSS 提供样式
