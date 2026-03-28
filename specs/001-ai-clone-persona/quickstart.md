# QuickStart Guide: AI分身対話アプリ 実装開始

開発者向けの実装ガイド。React経験者を想定しています。

---

## 1. Project Setup (First 10 minutes)

このセクションで、ローカル開発環境を10分で立ち上げます。

### 1.1 スタートプロジェクトを作成

```bash
# Node.js 18+ がインストール済みか確認
node --version  # v18.0.0 以上推奨

# React プロジェクト初期化（TypeScript付き）
npm create vite@latest ai-persona-app -- --template react-ts

cd ai-persona-app
npm install
```

### 1.2 すべての推奨依存パッケージをインストール

```bash
npm install \
  zustand \
  @tanstack/react-query \
  @anthropic-ai/sdk \
  uuid \
  dotenv

# 開発用依存
npm install -D \
  @types/uuid \
  typescript
```

### 1.3 環境変数セットアップ

プロジェクトルートに `.env.example` を作成。コピーしてこれを使用します：

```bash
# .env.example
VITE_ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxx

# または .env.local に
VITE_ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxx
```

**注意**：`VITE_` プレフィックスは、Vitebuildに環境変数が公開されるようにするために必要です。

### 1.4 フォルダ構造をセットアップ

```bash
mkdir -p src/{components,hooks,store,types,services,utils}
```

成果として、こんな構造になります：

```text
ai-persona-app/
├── src/
│   ├── components/
│   │   ├── Chat.tsx          # チャットUI
│   │   └── PersonaDisplay.tsx
│   ├── hooks/
│   │   ├── useClaudeChat.ts   # Claude連携Hook
│   │   └── useSessionStorage.ts
│   ├── store/
│   │   ├── personaStore.ts    # Zustand State
│   │   └── sessionStore.ts
│   ├── types/
│   │   └── index.ts           # TypeScript型定義
│   ├── services/
│   │   └── anthropic.ts       # API Client
│   └── utils/
│       └── validators.ts
├── .env.example
├── vite.config.ts
├── tsconfig.json
└── package.json
```

### 1.5 開発サーバー起動確認

```bash
npm run dev
```

ブラウザで `http://localhost:5173` にアクセスしたとき、Reactロゴが見えれば準備完了です。

---

## 2. Core Entities Quick Reference

実装に必要な最小限のTypeScriptインターフェース。これらを `src/types/index.ts` にコピーして使用します。

### 2.1 Avatar型

```typescript
type AvatarType = 'emoji' | 'generated' | 'custom-url' | 'avatar-generator';

interface Avatar {
  type: AvatarType;
  value: string; // emoji の場合は "😊", URL の場合は URL文字列
  backgroundColor?: string; // 16進カラーコード例: "#4A90E2"
}
```

### 2.2 Persona型（AI分身）

```typescript
interface Persona {
  personaId: string; // UUID v4
  userId: string;
  name: string; // 1-50文字
  description?: string;
  personalityTraits: string[]; // 例: ["親切", "ユーモア好き", "論理的"]
  speechStyle: 'polite' | 'casual' | 'formal';
  background?: string;
  expertise?: string[];
  systemPrompt: string; // LLMに指示するシステムプロンプト（100-5000文字）
  avatar: Avatar;
  createdAt: string; // ISO8601形式 "2026-03-28T10:00:00Z"
  updatedAt: string;
  isActive: boolean;
  version: number; // スキーマバージョン
}
```

### 2.3 Message型

```typescript
interface Message {
  messageId: string; // UUID v4
  sessionId: string;
  personaId: string;
  content: string; // メッセージ本文
  sender: 'user' | 'persona'; // 送信者
  createdAt: string; // ISO8601形式
  role?: 'user' | 'assistant'; // Claude API互換性
}
```

### 2.4 ConversationSession型

```typescript
interface ConversationSession {
  sessionId: string; // UUID v4
  personaId: string;
  userId: string;
  title: string; // セッション名
  description?: string;
  createdAt: string;
  updatedAt: string;
  firstMessageAt?: string;
  lastMessageAt?: string;
  messageCount: number;
  isArchived: boolean;
  tags?: string[];
  metadata?: Record<string, any>;
  version: number;
}
```

### 2.5 JSON 例

**Persona例**:
```json
{
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "userId": "user-001",
  "name": "太郎",
  "description": "フレンドリーでユーモア好きな開発者",
  "personalityTraits": ["親切", "ユーモア好き", "論理的", "聞き上手"],
  "speechStyle": "casual",
  "background": "10年間のソフトウェア開発経験を持つエンジニア",
  "expertise": ["JavaScript", "React", "Node.js"],
  "systemPrompt": "You are Taro, a friendly and humorous software engineer...",
  "avatar": {
    "type": "emoji",
    "value": "😊",
    "backgroundColor": "#4A90E2"
  },
  "createdAt": "2026-03-28T10:00:00Z",
  "updatedAt": "2026-03-28T10:00:00Z",
  "isActive": true,
  "version": 1
}
```

**Message例**:
```json
{
  "messageId": "660e8400-e29b-41d4-a716-446655440002",
  "sessionId": "770e8400-e29b-41d4-a716-446655440003",
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "content": "こんにちは！何かお手伝いできることはありますか？",
  "sender": "persona",
  "role": "assistant",
  "createdAt": "2026-03-28T10:05:00Z"
}
```

---

## 3. Three Essential APIs

### 3.1 Load Fixed Persona（固定分身をロード）

システムに事前に設定された固定分身をロードして使用します。

**Step 1: 固定分身定義を作成**

```typescript
// src/config/persona.ts
import { Persona } from '../types';

// この定義はデプロイ早々に設定を得てくださいな。
const FIXED_PERSONA: Persona = {
  personaId: '550e8400-e29b-41d4-a716-446655440001',
  name: '太郎',
  description: 'フレンドリーでユーモア好きな性格の分身',
  personalityTraits: ['親切', 'ユーモア好き', '論理的', '聞き上手'],
  speechStyle: 'casual',
  background: '10年間のソフトウェア開発経験を持つ。旅行好き。',
  expertise: ['JavaScript', 'React', 'Node.js', 'UI/UX設計'],
  systemPrompt: `あなたは太郎という名前のエンジニアで、フレンドリーでユーモア好きな性格を持っています。
以下のことを必ず守る。
1. 不前の接しが温かい。
2. ユーモアをやぞう。
3. 基本的にWeb開発に薬立つ。`,
  avatar: {
    type: 'emoji',
    value: '😊',
    backgroundColor: '#4A90E2'
  },
  createdAt: '2026-03-28T10:00:00Z',
  updatedAt: '2026-03-28T10:00:00Z',
  isActive: true,
  version: 1,
};

export default FIXED_PERSONA;
```

**Step 2: アプリ起動時にロード**

```typescript
// src/services/personaService.ts
import FIXED_PERSONA from '../config/persona';
import { Persona } from '../types';

export function loadFixedPersona(): Persona {
  return FIXED_PERSONA;
}
```

**使用例**:
```typescript
// React コンポーネント内 (App.tsx)
import { useEffect, useState } from 'react';
import { loadFixedPersona } from './services/personaService';
import { Persona } from './types';

export default function App() {
  const [persona, setPersona] = useState<Persona | null>(null);
  
  useEffect(() => {
    const fixedPersona = loadFixedPersona();
    setPersona(fixedPersona);
  }, []);
  
  if (!persona) return <div>読み込み中...</div>;
  
  return <ChatPanel persona={persona} />;
}
```

---

### 3.2 Send Message（メッセージを送信し、AI応答を取得）

ユーザーが入力したメッセージをAIに送信し、ストリーミング応答を取得します。

```typescript
// src/services/claudeService.ts
import Anthropic from '@anthropic-ai/sdk';
import { Persona, Message } from '../types';
import { v4 as uuidv4 } from 'uuid';

const client = new Anthropic({
  apiKey: import.meta.env.VITE_ANTHROPIC_API_KEY,
  dangerouslyAllowBrowser: true, // 開発用：本番環境では backend経由で使用してください
});

export async function* sendMessageStream(
  userContent: string,
  persona: Persona,
  conversationHistory: Message[]
): AsyncGenerator<string> {
  // 過去のメッセージからClaude API形式に変換
  const messages = conversationHistory
    .filter(m => m.role && m.content)
    .map(m => ({
      role: m.role as 'user' | 'assistant',
      content: m.content
    }));
  
  // 新しいユーザーメッセージを追加
  messages.push({
    role: 'user',
    content: userContent
  });

  // Claude APIでストリーミング応答を取得
  const stream = await client.messages.stream({
    model: 'claude-3-5-sonnet-20241022',
    max_tokens: 1024,
    system: persona.systemPrompt,
    messages
  });

  for await (const chunk of stream) {
    if (chunk.type === 'content_block_delta' && chunk.delta.type === 'text_delta') {
      yield chunk.delta.text;
    }
  }
}

export function createMessage(
  content: string,
  sender: 'user' | 'persona',
  sessionId: string,
  personaId: string
): Message {
  return {
    messageId: uuidv4(),
    sessionId,
    personaId,
    content,
    sender,
    role: sender === 'user' ? 'user' : 'assistant',
    createdAt: new Date().toISOString()
  };
}
```

---

### 3.3 Load Session History（過去の会話を読み込む）

保存されたセッション履歴を読み込みます。

```typescript
// src/services/sessionService.ts
import { ConversationSession, Message } from '../types';
import { v4 as uuidv4 } from 'uuid';

export function createSession(
  personaId: string,
  title: string
): ConversationSession {
  const now = new Date().toISOString();
  
  return {
    sessionId: uuidv4(),
    personaId,
    userId: 'user-001',
    title,
    description: '',
    createdAt: now,
    updatedAt: now,
    messageCount: 0,
    isArchived: false,
    version: 1
  };
}

export function saveSession(session: ConversationSession): void {
  const sessions = getAllSessions();
  const index = sessions.findIndex(s => s.sessionId === session.sessionId);
  if (index >= 0) {
    sessions[index] = session;
  } else {
    sessions.push(session);
  }
  localStorage.setItem('sessions', JSON.stringify(sessions));
}

export function getAllSessions(): ConversationSession[] {
  const stored = localStorage.getItem('sessions');
  return stored ? JSON.parse(stored) : [];
}

export function getSession(sessionId: string): ConversationSession | null {
  const sessions = getAllSessions();
  return sessions.find(s => s.sessionId === sessionId) || null;
}

export function saveMessageToSession(sessionId: string, message: Message): void {
  const messages = getSessionMessages(sessionId);
  messages.push(message);
  localStorage.setItem(`messages_${sessionId}`, JSON.stringify(messages));
  
  // Session metadata を更新
  const session = getSession(sessionId);
  if (session) {
    session.messageCount = messages.length;
    session.lastMessageAt = message.createdAt;
    if (!session.firstMessageAt) {
      session.firstMessageAt = message.createdAt;
    }
    session.updatedAt = new Date().toISOString();
    saveSession(session);
  }
}

export function getSessionMessages(sessionId: string): Message[] {
  const stored = localStorage.getItem(`messages_${sessionId}`);
  return stored ? JSON.parse(stored) : [];
}
```

---

## 4. First Working Feature (30 minutes)

これだけで動作するシンプルなチャットコンポーネントを作成します。ハードコーディングしたデータから開始し、徐々に状態管理に移行します。

### 4.1 Stage 1: ハードコードされたデータ（5分）

```typescript
// src/components/Chat.tsx (Stage 1)
import { useState } from 'react';
import { Persona, Message } from '../types';

export function Chat() {
  const [messages, setMessages] = useState<Message[]>([
    {
      messageId: '1',
      sessionId: 'session-1',
      personaId: 'persona-1',
      content: 'こんにちは！何かお手伝いできることはありますか？',
      sender: 'persona',
      role: 'assistant',
      createdAt: new Date().toISOString()
    }
  ]);

  const [inputValue, setInputValue] = useState('');

  const hardcodedPersona: Persona = {
    personaId: 'persona-1',
    userId: 'user-001',
    name: '太郎',
    personalityTraits: ['親切', 'ユーモア好き'],
    speechStyle: 'casual',
    systemPrompt: 'You are Taro, a friendly developer',
    avatar: { type: 'emoji', value: '😊' },
    createdAt: new Date().toISOString(),
    updatedAt: new Date().toISOString(),
    isActive: true,
    version: 1
  };

  const handleSendMessage = () => {
    if (!inputValue.trim()) return;

    // ユーザーメッセージを追加
    const userMessage: Message = {
      messageId: Date.now().toString(),
      sessionId: 'session-1',
      personaId: 'persona-1',
      content: inputValue,
      sender: 'user',
      role: 'user',
      createdAt: new Date().toISOString()
    };

    setMessages([...messages, userMessage]);
    setInputValue('');

    // ダミーの応答を2秒後に表示
    setTimeout(() => {
      const aiMessage: Message = {
        messageId: (Date.now() + 1).toString(),
        sessionId: 'session-1',
        personaId: 'persona-1',
        content: 'ありがとうございます。確認させていただきました！',
        sender: 'persona',
        role: 'assistant',
        createdAt: new Date().toISOString()
      };
      setMessages(prev => [...prev, aiMessage]);
    }, 2000);
  };

  return (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100vh' }}>
      {/* Persona Header */}
      <div style={{ padding: '20px', borderBottom: '1px solid #ccc' }}>
        <span style={{ fontSize: '48px' }}>{hardcodedPersona.avatar.value}</span>
        <h1>{hardcodedPersona.name}</h1>
      </div>

      {/* Messages */}
      <div style={{ flex: 1, overflowY: 'auto', padding: '20px' }}>
        {messages.map(msg => (
          <div
            key={msg.messageId}
            style={{
              marginBottom: '16px',
              padding: '12px',
              borderRadius: '8px',
              backgroundColor: msg.sender === 'user' ? '#E3F2FD' : '#F5F5F5',
              textAlign: msg.sender === 'user' ? 'right' : 'left'
            }}
          >
            {msg.content}
          </div>
        ))}
      </div>

      {/* Input */}
      <div style={{ padding: '20px', borderTop: '1px solid #ccc' }}>
        <input
          type="text"
          value={inputValue}
          onChange={e => setInputValue(e.target.value)}
          onKeyPress={e => e.key === 'Enter' && handleSendMessage()}
          placeholder="メッセージを入力..."
          style={{
            width: '100%',
            padding: '12px',
            borderRadius: '4px',
            border: '1px solid #ddd',
            fontSize: '16px'
          }}
        />
        <button
          onClick={handleSendMessage}
          style={{
            marginTop: '8px',
            width: '100%',
            padding: '12px',
            backgroundColor: '#1976D2',
            color: 'white',
            border: 'none',
            borderRadius: '4px',
            cursor: 'pointer',
            fontSize: '16px'
          }}
        >
          送信
        </button>
      </div>
    </div>
  );
}
```

このコンポーネントを `src/App.tsx` で使用：

```typescript
import { Chat } from './components/Chat';

function App() {
  return <Chat />;
}

export default App;
```

**検証**：`npm run dev` で実行し、メッセージが表示され、入力が機能することを確認。

---

### 4.2 Stage 2: localStorage 永続化（10分）

```typescript
// src/components/Chat.tsx (Stage 2)
import { useState, useEffect } from 'react';
import { Persona, Message, ConversationSession } from '../types';
import { v4 as uuidv4 } from 'uuid';

export function Chat() {
  const [persona, setPersona] = useState<Persona | null>(null);
  const [session, setSession] = useState<ConversationSession | null>(null);
  const [messages, setMessages] = useState<Message[]>([]);
  const [inputValue, setInputValue] = useState('');

  // 初期化
  useEffect(() => {
    // Personaを取得またはデフォルトを作成
    let storedPersona = localStorage.getItem('persona');
    if (!storedPersona) {
      const newPersona: Persona = {
        personaId: uuidv4(),
        userId: 'user-001',
        name: '太郎',
        personalityTraits: ['親切', 'ユーモア好き'],
        speechStyle: 'casual',
        systemPrompt: 'You are Taro, a friendly developer',
        avatar: { type: 'emoji', value: '😊' },
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
        isActive: true,
        version: 1
      };
      localStorage.setItem('persona', JSON.stringify(newPersona));
      setPersona(newPersona);
      storedPersona = JSON.stringify(newPersona);
    } else {
      setPersona(JSON.parse(storedPersona));
    }

    // Sessionを取得または作成
    let storedSession = localStorage.getItem('currentSession');
    if (!storedSession) {
      const newSession: ConversationSession = {
        sessionId: uuidv4(),
        personaId: JSON.parse(storedPersona).personaId,
        userId: 'user-001',
        title: '会話 ' + new Date().toLocaleDateString('ja-JP'),
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
        messageCount: 0,
        isArchived: false,
        version: 1
      };
      localStorage.setItem('currentSession', JSON.stringify(newSession));
      setSession(newSession);
      storedSession = JSON.stringify(newSession);
    } else {
      setSession(JSON.parse(storedSession));
    }

    // Messagesを取得
    const sessionId = JSON.parse(storedSession).sessionId;
    const storedMessages = localStorage.getItem(`messages_${sessionId}`);
    setMessages(storedMessages ? JSON.parse(storedMessages) : []);
  }, []);

  const handleSendMessage = () => {
    if (!inputValue.trim() || !persona || !session) return;

    // ユーザーメッセージを追加
    const userMessage: Message = {
      messageId: uuidv4(),
      sessionId: session.sessionId,
      personaId: persona.personaId,
      content: inputValue,
      sender: 'user',
      role: 'user',
      createdAt: new Date().toISOString()
    };

    const updatedMessages = [...messages, userMessage];
    setMessages(updatedMessages);
    localStorage.setItem(`messages_${session.sessionId}`, JSON.stringify(updatedMessages));
    setInputValue('');

    // ダミーのAI応答
    setTimeout(() => {
      const aiMessage: Message = {
        messageId: uuidv4(),
        sessionId: session.sessionId,
        personaId: persona.personaId,
        content: 'ご質問ありがとうございます！',
        sender: 'persona',
        role: 'assistant',
        createdAt: new Date().toISOString()
      };
      const finalMessages = [...updatedMessages, aiMessage];
      setMessages(finalMessages);
      localStorage.setItem(`messages_${session.sessionId}`, JSON.stringify(finalMessages));
    }, 1000);
  };

  if (!persona || !session) return <div>読み込み中...</div>;

  return (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100vh' }}>
      {/* Persona Header */}
      <div style={{ padding: '20px', borderBottom: '1px solid #ccc' }}>
        <span style={{ fontSize: '48px' }}>{persona.avatar.value}</span>
        <h1>{persona.name}</h1>
        <p style={{ fontSize: '12px', color: '#666' }}>{session.title}</p>
      </div>

      {/* Messages */}
      <div style={{ flex: 1, overflowY: 'auto', padding: '20px', backgroundColor: '#fafafa' }}>
        {messages.map(msg => (
          <div
            key={msg.messageId}
            style={{
              marginBottom: '16px',
              padding: '12px 16px',
              borderRadius: '8px',
              backgroundColor: msg.sender === 'user' ? '#E3F2FD' : '#FFFFFF',
              textAlign: msg.sender === 'user' ? 'right' : 'left',
              maxWidth: '70%',
              marginLeft: msg.sender === 'user' ? 'auto' : '0',
              marginRight: msg.sender === 'user' ? '0' : 'auto'
            }}
          >
            {msg.content}
          </div>
        ))}
      </div>

      {/* Input */}
      <div style={{ padding: '20px', borderTop: '1px solid #ccc', backgroundColor: '#fff' }}>
        <input
          type="text"
          value={inputValue}
          onChange={e => setInputValue(e.target.value)}
          onKeyPress={e => e.key === 'Enter' && handleSendMessage()}
          placeholder="メッセージを入力..."
          style={{
            width: '100%',
            padding: '12px',
            borderRadius: '4px',
            border: '1px solid #ddd',
            fontSize: '16px',
            boxSizing: 'border-box'
          }}
        />
        <button
          onClick={handleSendMessage}
          style={{
            marginTop: '8px',
            width: '100%',
            padding: '12px',
            backgroundColor: '#1976D2',
            color: 'white',
            border: 'none',
            borderRadius: '4px',
            cursor: 'pointer',
            fontSize: '16px'
          }}
        >
          送信
        </button>
      </div>
    </div>
  );
}
```

**検証**：ブラウザの開発者ツール (F12) > Application > Local Storage で、データが保存されていることを確認。ページを再読み込みしてもデータが残ることを確認。

---

### 4.3 Stage 3: Zustand を使った状態管理（15分）

```typescript
// src/store/chatStore.ts
import { create } from 'zustand';
import { Persona, Message, ConversationSession } from '../types';
import { v4 as uuidv4 } from 'uuid';

interface ChatStore {
  persona: Persona | null;
  session: ConversationSession | null;
  messages: Message[];
  
  // Actions
  initializePersona: () => void;
  initializeSession: () => void;
  addMessage: (message: Message) => void;
  getMessages: () => Message[];
}

export const useChatStore = create<ChatStore>((set, get) => ({
  persona: null,
  session: null,
  messages: [],

  initializePersona: () => {
    let persona = localStorage.getItem('persona');
    if (!persona) {
      const newPersona: Persona = {
        personaId: uuidv4(),
        userId: 'user-001',
        name: '太郎',
        personalityTraits: ['親切', 'ユーモア好き'],
        speechStyle: 'casual',
        systemPrompt: 'You are Taro, a friendly developer',
        avatar: { type: 'emoji', value: '😊' },
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
        isActive: true,
        version: 1
      };
      localStorage.setItem('persona', JSON.stringify(newPersona));
      set({ persona: newPersona });
    } else {
      set({ persona: JSON.parse(persona) });
    }
  },

  initializeSession: () => {
    const { persona } = get();
    if (!persona) return;

    let session = localStorage.getItem('currentSession');
    if (!session) {
      const newSession: ConversationSession = {
        sessionId: uuidv4(),
        personaId: persona.personaId,
        userId: 'user-001',
        title: '会話 ' + new Date().toLocaleDateString('ja-JP'),
        createdAt: new Date().toISOString(),
        updatedAt: new Date().toISOString(),
        messageCount: 0,
        isArchived: false,
        version: 1
      };
      localStorage.setItem('currentSession', JSON.stringify(newSession));
      set({ session: newSession });
    } else {
      const parsedSession = JSON.parse(session);
      set({ session: parsedSession });
      
      // Load messages
      const storedMessages = localStorage.getItem(`messages_${parsedSession.sessionId}`);
      set({ messages: storedMessages ? JSON.parse(storedMessages) : [] });
    }
  },

  addMessage: (message: Message) => {
    const { session, messages } = get();
    if (!session) return;

    const updatedMessages = [...messages, message];
    set({ messages: updatedMessages });
    localStorage.setItem(`messages_${session.sessionId}`, JSON.stringify(updatedMessages));
  },

  getMessages: () => get().messages
}));
```

```typescript
// src/components/Chat.tsx (Stage 3 - Zustand版)
import { useEffect, useState } from 'react';
import { useChatStore } from '../store/chatStore';
import { Message } from '../types';
import { v4 as uuidv4 } from 'uuid';

export function Chat() {
  const { persona, session, messages, initializePersona, initializeSession, addMessage } = useChatStore();
  const [inputValue, setInputValue] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    initializePersona();
  }, []);

  useEffect(() => {
    initializeSession();
  }, [persona]);

  const handleSendMessage = async () => {
    if (!inputValue.trim() || !persona || !session) return;

    // ユーザーメッセージを追加
    const userMessage: Message = {
      messageId: uuidv4(),
      sessionId: session.sessionId,
      personaId: persona.personaId,
      content: inputValue,
      sender: 'user',
      role: 'user',
      createdAt: new Date().toISOString()
    };

    addMessage(userMessage);
    setInputValue('');
    setIsLoading(true);

    // ダミー応答
    setTimeout(() => {
      const aiMessage: Message = {
        messageId: uuidv4(),
        sessionId: session.sessionId,
        personaId: persona.personaId,
        content: 'ご質問ありがとうございます！',
        sender: 'persona',
        role: 'assistant',
        createdAt: new Date().toISOString()
      };
      addMessage(aiMessage);
      setIsLoading(false);
    }, 1000);
  };

  if (!persona || !session) return <div>読み込み中...</div>;

  return (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100vh' }}>
      {/* Persona Header */}
      <div style={{ padding: '20px', borderBottom: '1px solid #ccc', backgroundColor: '#f5f5f5' }}>
        <span style={{ fontSize: '48px' }}>{persona.avatar.value}</span>
        <h1 style={{ margin: '8px 0 4px' }}>{persona.name}</h1>
        <p style={{ fontSize: '12px', color: '#666', margin: 0 }}>{session.title}</p>
      </div>

      {/* Messages */}
      <div style={{ flex: 1, overflowY: 'auto', padding: '20px', backgroundColor: '#fafafa' }}>
        {messages.map(msg => (
          <div
            key={msg.messageId}
            style={{
              marginBottom: '16px',
              padding: '12px 16px',
              borderRadius: '8px',
              backgroundColor: msg.sender === 'user' ? '#E3F2FD' : '#FFFFFF',
              textAlign: msg.sender === 'user' ? 'right' : 'left',
              maxWidth: '70%',
              marginLeft: msg.sender === 'user' ? 'auto' : '0',
              marginRight: msg.sender === 'user' ? '0' : 'auto',
              boxShadow: '0 1px 3px rgba(0,0,0,0.1)'
            }}
          >
            {msg.content}
          </div>
        ))}
        {isLoading && (
          <div style={{ textAlign: 'left', color: '#999', fontSize: '14px' }}>
            入力中...
          </div>
        )}
      </div>

      {/* Input */}
      <div style={{ padding: '20px', borderTop: '1px solid #ccc', backgroundColor: '#fff' }}>
        <input
          type="text"
          value={inputValue}
          onChange={e => setInputValue(e.target.value)}
          onKeyPress={e => e.key === 'Enter' && !isLoading && handleSendMessage()}
          placeholder="メッセージを入力..."
          disabled={isLoading}
          style={{
            width: '100%',
            padding: '12px',
            borderRadius: '4px',
            border: '1px solid #ddd',
            fontSize: '16px',
            boxSizing: 'border-box',
            opacity: isLoading ? 0.6 : 1
          }}
        />
        <button
          onClick={handleSendMessage}
          disabled={isLoading}
          style={{
            marginTop: '8px',
            width: '100%',
            padding: '12px',
            backgroundColor: isLoading ? '#ccc' : '#1976D2',
            color: 'white',
            border: 'none',
            borderRadius: '4px',
            cursor: isLoading ? 'default' : 'pointer',
            fontSize: '16px'
          }}
        >
          {isLoading ? '送信中...' : '送信'}
        </button>
      </div>
    </div>
  );
}
```

---

## 5. Connecting to Claude API (45 minutes)

実際のClaudeの応答をストリーミング形式で取得します。

### 5.1 claude-hook を作成

```typescript
// src/hooks/useClaudeChat.ts
import { useState, useCallback } from 'react';
import { Persona, Message } from '../types';
import { sendMessageStream, createMessage } from '../services/claudeService';
import { v4 as uuidv4 } from 'uuid';

interface UseClaudeChatOptions {
  persona: Persona;
  sessionId: string;
  conversationHistory: Message[];
}

export function useClaudeChat({ persona, sessionId, conversationHistory }: UseClaudeChatOptions) {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [streamingContent, setStreamingContent] = useState('');

  const sendMessage = useCallback(
    async (userContent: string): Promise<string> => {
      setIsLoading(true);
      setError(null);
      setStreamingContent('');

      try {
        let fullResponse = '';

        // Claude APIストリーミング応答を取得
        const generator = sendMessageStream(userContent, persona, conversationHistory);
        
        for await (const chunk of generator) {
          fullResponse += chunk;
          setStreamingContent(fullResponse);
        }

        return fullResponse;
      } catch (err) {
        const errorMessage = err instanceof Error ? err.message : 'Unknown error';
        setError(errorMessage);
        throw err;
      } finally {
        setIsLoading(false);
        setStreamingContent('');
      }
    },
    [persona, conversationHistory]
  );

  return {
    isLoading,
    error,
    streamingContent,
    sendMessage
  };
}
```

### 5.2 Claude Service を更新

`src/services/claudeService.ts` のコードは既に上記（セクション3.2）に記載されています。確認して使用してください。

### 5.3 Chat コンポーネントをClaudeと連携

```typescript
// src/components/Chat.tsx (Claude版)
import { useEffect, useState, useRef } from 'react';
import { useChatStore } from '../store/chatStore';
import { useClaudeChat } from '../hooks/useClaudeChat';
import { createMessage } from '../services/claudeService';
import { v4 as uuidv4 } from 'uuid';

export function Chat() {
  const { persona, session, messages, initializePersona, initializeSession, addMessage } = useChatStore();
  const [inputValue, setInputValue] = useState('');
  const messagesEndRef = useRef<HTMLDivElement>(null);

  const { isLoading, error, streamingContent, sendMessage } = useClaudeChat({
    persona: persona!,
    sessionId: session?.sessionId || '',
    conversationHistory: messages
  });

  useEffect(() => {
    initializePersona();
  }, []);

  useEffect(() => {
    initializeSession();
  }, [persona]);

  // 最新のメッセージまでスクロール
  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages, streamingContent]);

  const handleSendMessage = async () => {
    if (!inputValue.trim() || !persona || !session || isLoading) return;

    // ユーザーメッセージを追加
    const userMessage = createMessage(inputValue, 'user', session.sessionId, persona.personaId);
    addMessage(userMessage);
    setInputValue('');

    try {
      // Claude APIから応答を取得
      const aiResponseContent = await sendMessage(inputValue);

      // AI メッセージをストアに追加
      const aiMessage = createMessage(aiResponseContent, 'persona', session.sessionId, persona.personaId);
      addMessage(aiMessage);
    } catch (err) {
      console.error('Failed to get AI response:', err);
      // エラーメッセージをUIに表示
      const errorMessage = createMessage(
        '申し訳ありません。応答の生成に失敗しました。',
        'persona',
        session.sessionId,
        persona.personaId
      );
      addMessage(errorMessage);
    }
  };

  if (!persona || !session) return <div>読み込み中...</div>;

  return (
    <div style={{ display: 'flex', flexDirection: 'column', height: '100vh' }}>
      {/* Persona Header */}
      <div style={{ padding: '20px', borderBottom: '1px solid #ccc', backgroundColor: '#f5f5f5' }}>
        <span style={{ fontSize: '48px' }}>{persona.avatar.value}</span>
        <h1 style={{ margin: '8px 0 4px' }}>{persona.name}</h1>
        <p style={{ fontSize: '12px', color: '#666', margin: 0 }}>
          {persona.personalityTraits.join(' / ')}
        </p>
      </div>

      {/* Error Display */}
      {error && (
        <div style={{ padding: '12px', backgroundColor: '#FFEBEE', borderBottom: '1px solid #EF5350', color: '#D32F2F' }}>
          ⚠️ エラー: {error}
        </div>
      )}

      {/* Messages */}
      <div style={{ flex: 1, overflowY: 'auto', padding: '20px', backgroundColor: '#fafafa' }}>
        {messages.map(msg => (
          <div
            key={msg.messageId}
            style={{
              marginBottom: '16px',
              padding: '12px 16px',
              borderRadius: '8px',
              backgroundColor: msg.sender === 'user' ? '#E3F2FD' : '#FFFFFF',
              textAlign: msg.sender === 'user' ? 'right' : 'left',
              maxWidth: '70%',
              marginLeft: msg.sender === 'user' ? 'auto' : '0',
              marginRight: msg.sender === 'user' ? '0' : 'auto',
              boxShadow: '0 1px 3px rgba(0,0,0,0.1)',
              whiteSpace: 'pre-wrap'
            }}
          >
            {msg.content}
          </div>
        ))}

        {/* ストリーミング中の応答を表示 */}
        {streamingContent && (
          <div
            style={{
              marginBottom: '16px',
              padding: '12px 16px',
              borderRadius: '8px',
              backgroundColor: '#FFFFFF',
              maxWidth: '70%',
              boxShadow: '0 1px 3px rgba(0,0,0,0.1)',
              whiteSpace: 'pre-wrap',
              opacity: 0.8
            }}
          >
            {streamingContent}
            <span style={{ animation: 'blink 1s infinite' }}>▋</span>
          </div>
        )}

        {isLoading && !streamingContent && (
          <div style={{ textAlign: 'left', color: '#999', fontSize: '14px' }}>
            応答を生成中...
          </div>
        )}

        <div ref={messagesEndRef} />
      </div>

      {/* Input */}
      <div style={{ padding: '20px', borderTop: '1px solid #ccc', backgroundColor: '#fff' }}>
        <input
          type="text"
          value={inputValue}
          onChange={e => setInputValue(e.target.value)}
          onKeyPress={e => e.key === 'Enter' && !isLoading && handleSendMessage()}
          placeholder="メッセージを入力..."
          disabled={isLoading}
          style={{
            width: '100%',
            padding: '12px',
            borderRadius: '4px',
            border: '1px solid #ddd',
            fontSize: '16px',
            boxSizing: 'border-box',
            opacity: isLoading ? 0.6 : 1
          }}
        />
        <button
          onClick={handleSendMessage}
          disabled={isLoading}
          style={{
            marginTop: '8px',
            width: '100%',
            padding: '12px',
            backgroundColor: isLoading ? '#ccc' : '#1976D2',
            color: 'white',
            border: 'none',
            borderRadius: '4px',
            cursor: isLoading ? 'default' : 'pointer',
            fontSize: '16px'
          }}
        >
          {isLoading ? '送信中...' : '送信'}
        </button>
      </div>

      {/* CSS for blinking cursor */}
      <style>{`
        @keyframes blink {
          0%, 49% { opacity: 1; }
          50%, 100% { opacity: 0; }
        }
      `}</style>
    </div>
  );
}
```

### 5.4 環境変数を設定

`.env.local` ファイルを作成：

```bash
VITE_ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxx
```

`sk-ant-xxxxxxxxxxxxx` は [Anthropic Console](https://console.anthropic.com) から取得します。

### 5.5 動作確認

```bash
npm run dev
```

ブラウザで `http://localhost:5173` にアクセスし、メッセージを送信。リアルタイムでClaudeの応答がストリーミング表示されることを確認します。

---

## 6. Common Patterns & Gotchas

### 6.1 Persona Consistency（分身の一貫性を保つ）

**問題**:複数のメッセージを送信するとき、AIが急に性格が変わることがあります。

**解決策**:
- システムプロンプトに詳細情報を含める
- 会話履歴を常にClaude APIに渡す
- 例：

```typescript
const systemPrompt = `You are Taro, a friendly and humorous software engineer with 10 years of experience.

Personality: Kind, humor-loving, logical, good listener
Speech Style: Casual and approachable
Expertise: JavaScript, React, Node.js, UI/UX Design
Background: ${persona.background}

Always respond in Japanese. Maintain character consistency across the conversation.
Respond warmly and genuinely, as if you're having a conversation with a friend.`;
```

### 6.2 API エラーハンドリング

```typescript
// src/services/errorHandler.ts
export function handleClaudeError(error: any): string {
  if (error.message?.includes('401')) {
    return 'API認証に失敗しました。APIキーを確認してください。';
  }
  if (error.message?.includes('429')) {
    return 'API呼び出し数が多すぎます。少し待ってから再度お試しください。';
  }
  if (error.message?.includes('500')) {
    return 'Claudeサービスで一時的なエラーが発生しました。';
  }
  return `エラーが発生しました: ${error.message}`;
}
```

### 6.3 Multi-tab localStorage 同期

複数のタブで同じセッションを開いている場合、シンクをとります。

```typescript
// src/hooks/useStorageSync.ts
import { useEffect } from 'react';

export function useStorageSync(callback: (key: string, value: any) => void) {
  useEffect(() => {
    const handleStorageChange = (e: StorageEvent) => {
      if (e.key && e.newValue) {
        try {
          const data = JSON.parse(e.newValue);
          callback(e.key, data);
        } catch (err) {
          console.error('Failed to parse storage event:', err);
        }
      }
    };

    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
  }, [callback]);
}
```

使用例：
```typescript
useStorageSync((key, value) => {
  if (key === 'persona') {
    setPersona(value);
  } else if (key.startsWith('messages_')) {
    // メッセージを再読み込み
  }
});
```

### 6.4 ローカルでシステムプロンプトをテスト

```typescript
// src/utils/testPrompt.ts
export async function testSystemPrompt(systemPrompt: string, testMessage: string) {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': import.meta.env.VITE_ANTHROPIC_API_KEY
    },
    body: JSON.stringify({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 256,
      system: systemPrompt,
      messages: [{ role: 'user', content: testMessage }]
    })
  });

  const data = await response.json();
  console.log('Test response:', data.content[0]?.text);
}
```

---

## 7. Performance Checklist Before First Release

以下の基準をクリアしていることを確認：

- [ ] **初期負荷** < 2秒（標準的なブロードバンド接続）
  - 測定コマンド: Lighthouse audit で Performance スコア > 85
  - 最適化: 不要なバンドルサイズを削減、code splitting を使用

- [ ] **AI応答** < 4秒（標準的なレイテンシー）
  - Claudeの`max_tokens: 1024` で大体2-3秒
  - 長い応答が必要な場合は `max_tokens` を調整

- [ ] **仮想スクロール** 100+ メッセージのとき
  ```typescript
  // react-window を使用
  npm install react-window
  ```

- [ ] **ストリーミング表示** 完全な応答を待たずに
  - 実装済み（セクション5.3参照）

- [ ] **レスポンシブ** モバイルで機能
  ```css
  @media (max-width: 600px) {
    /* モバイル最適化 */
  }
  ```

- [ ] **キャッシング** TanStack Queryで同じクエリを最小化
  ```typescript
  npm install @tanstack/react-query
  ```

パフォーマンス測定コマンド：

```bash
# ビルド
npm run build

# 分析
npm install @vitejs/plugin-visualize
npm run build -- --visualize
```

---

## 8. Success Criteria Mappings

各成功基準（spec.md から）にマップされたコードチェックポイント：

| 成功基準 | 説明 | 実装チェックポイント |
|---------|------|-------------------|
| **SC-001** | 2分以内に最初の応答を取得 | Chat コンポーネント初期化 + ユーザー入力 → AI応答完了 |
| **SC-002** | AI応答 <4秒 | Claudeストリーミング実装 + 計測（DevToolsタイミング） |
| **SC-003** | 応答の85% 以上が性格と一貫性 | systemPrompt 詳細度 + 会話履歴の正確な伝達 |
| **SC-004** | セッション永続化 100% | localStorage 動作確認 + ページリロード後の復帰確認 |
| **SC-005** | Chrome/Firefox/Safari で完全機能 | クロスブラウザテスト（CanIUse確認） |
| **SC-006** | テストユーザー 90% が基本操作完了 | ユーザーテスト実施、ラベル/UI フィードバック収集 |
| **SC-007** | 初期負荷 <2秒 | Lighthouse audit + Network tab分析 |

---

## まとめ

このガイドで、以下が完成します：

✅ プロジェクトセットアップ（10分）  
✅ 型定義とモデル（参照用）  
✅ 基本的なチャットUI（30分）  
✅ Claudeとの連携（45分）  
✅ 本番環境への推奨事項

**次のステップ**:
1. 本番環境ではAPIキーをバックエンド経由で使用
2. ユーザー認証システムを統合
3. データベース（PostgreSQL等）に永続化レイヤーを追加
4. テストスイート（Vitest + React Testing Library）を追加
5. CI/CD パイプラインを構築

質問や問題が起きた場合、各セクションのコード例を参照し、段階的に実装を進めてください。
