# Chapter 24: Next.js UI

## 24.1 Overview

CAIPE UI is a modern web interface built with Next.js 16 and React 19.

## 24.2 Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 16 | React framework |
| React | 19 | UI library |
| TypeScript | 5.x | Type system |
| Zustand | 5.x | State management |
| Tailwind CSS | 3.x | Styling |
| App Router | - | Routing |

## 24.3 Project Structure

```
ui/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (app)/             # Main application pages
│   │   │   ├── page.tsx       # Home page
│   │   │   └── chat/
│   │   ├── api/               # API routes
│   │   └── login/             # Login page
│   ├── components/            # React components
│   │   ├── chat/              # Chat components
│   │   ├── ui/                # Basic UI components
│   │   └── layout/            # Layout components
│   ├── store/                 # Zustand stores
│   │   ├── chat-store.ts      # Chat state
│   │   └── workflow-store.ts  # Workflow state
│   ├── hooks/                 # Custom Hooks
│   │   ├── use-a2a-streaming.ts
│   │   └── use-rag-permissions.ts
│   └── types/                 # TypeScript types
│       └── index.ts
├── public/                    # Static assets
└── package.json
```

## 24.4 A2A Integration

### 24.4.1 SSE Streaming Connection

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

### 24.4.2 SSE Event Parsing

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

## 24.6 Component Structure

### 24.6.1 Chat Page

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

## 24.7 API Routes

### 24.7.1 Streaming Proxy

```typescript
// app/api/chat/stream/route.ts

export async function POST(req: Request) {
  const { prompt } = await req.json();

  # Forward to A2A server
  const response = await fetch(`${process.env.A2A_URL}/tasks/send-streaming`, {
    method: 'POST',
    body: JSON.stringify({
      prompt,
      sessionId: getSessionId()
    })
  });

  # Return streaming response
  return new Response(response.body, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache'
    }
  });
}
```

## 24.8 Configuration

### 24.8.1 Environment Variables

```bash
# UI configuration
NEXT_PUBLIC_A2A_URL=http://localhost:8000
NEXT_PUBLIC_APP_NAME=CAIPE

# API configuration
A2A_URL=http://caipe-supervisor:8000
```

## 24.9 Source Code Anchors

| File | Purpose |
|------|---------|
| `ui/src/app/` | Next.js App Router pages |
| `ui/src/store/` | Zustand stores |
| `ui/src/hooks/` | Custom Hooks |
| `ui/src/components/` | React components |

## 24.10 Chapter Summary

- Next.js 16 + React 19 build modern UI
- SSE implements streaming A2A communication
- Zustand manages chat state
- API routes proxy A2A requests
- Tailwind CSS provides styling
