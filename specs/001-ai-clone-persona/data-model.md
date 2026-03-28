# Data Model: AI分身対話アプリ

**作成日**: 2026年3月28日  
**バージョン**: 1.0  
**ステータス**: ドラフト

---

## 概要

このドキュメントは、AI分身対話アプリケーションのデータモデルを定義します。ユーザーの分身（AI Persona）が会話セッションを通じてメッセージを交わすシステムにおいて、すべてのデータエンティティ、その関係性、保存戦略、およびバリデーションルールを描述します。

---

## 1. Entity: AI分身 (Persona)

### 目的
システムに事前に設定されたAI分身を表現し、その性格特性、話し方、背景情報を保存します。すべてのユーザーが同一の分身を使用します。AI応答の生成時にLLMへプロンプトとして使用されます。

**注記**: 分身はシステム管理時に固定設定され、ユーザーによるカスタマイズはできません。

### フィールド定義

| フィールド | 型 | 必須 | 制約 | 説明 |
|----------|-----|-----|------|------|
| `personaId` | UUID | ✓ | 一意 | 分身の一意識別子（通常は固定値） |
| `name` | String | ✓ | 1-50文字 | 分身の名前（例：「太郎」） |
| `description` | String | ✗ | 0-500文字 | 分身の簡単な説明 |
| `personalityTraits` | String[] | ✓ | 1-10個, 各20文字 | 性格特性（例：["親切", "ユーモア好き", "論理的"]） |
| `speechStyle` | String | ✓ | 敬語/カジュアル選択 | 話し方のスタイル |
| `background` | String | ✗ | 0-1000文字 | 背景情報・経歴 |
| `expertise` | String[] | ✗ | 0-20個 | 専門分野・スキルリスト |
| `systemPrompt` | String | ✓ | 100-5000文字 | LLM用システムプロンプト |
| `avatar` | Avatar | ✓ | - | アバター画像情報 |
| `createdAt` | ISO8601DateTime | ✓ | - | 作成タイムスタンプ |
| `updatedAt` | ISO8601DateTime | ✓ | - | 更新タイムスタンプ |
| `isActive` | Boolean | ✓ | - | アクティブ状態フラグ（MVPでは常にtrue） |
| `version` | Number | ✓ | ≥1 | スキーマバージョン |

### TypeScript インターフェース

```typescript
interface Avatar {
  type: 'emoji' | 'generated' | 'custom-url' | 'avatar-generator';
  value: string;
  backgroundColor?: string;
}

interface Persona {
  personaId: string; // UUID v4 (fixed across all users)
  name: string;
  description?: string;
  personalityTraits: string[];
  speechStyle: 'polite' | 'casual' | 'formal';
  background?: string;
  expertise?: string[];
  systemPrompt: string;
  avatar: Avatar;
  createdAt: string; // ISO8601
  updatedAt: string; // ISO8601
  isActive: boolean;
  version: number;
}
```

### バリデーションルール

```typescript
const PersonaValidation = {
  name: {
    required: true,
    minLength: 1,
    maxLength: 50,
    pattern: /^[ぁ-ん一-龥ァ-ヴー\w\s]+$/,
    message: 'Name must be 1-50 characters and contain valid characters'
  },
  description: {
    required: false,
    maxLength: 500,
    message: 'Description must not exceed 500 characters'
  },
  personalityTraits: {
    required: true,
    minItems: 1,
    maxItems: 10,
    itemMaxLength: 20,
    message: 'Personality traits: 1-10 items, each max 20 characters'
  },
  speechStyle: {
    required: true,
    enum: ['polite', 'casual', 'formal'],
    message: 'Speech style must be one of: polite, casual, formal'
  },
  background: {
    required: false,
    maxLength: 1000,
    message: 'Background must not exceed 1000 characters'
  },
  systemPrompt: {
    required: true,
    minLength: 100,
    maxLength: 5000,
    message: 'System prompt must be 100-5000 characters'
  },
  avatar: {
    required: true,
    enum: ['emoji', 'generated', 'custom-url', 'avatar-generator'],
    message: 'Avatar type must be valid'
  }
};
```

### 関係性

- **1対多**: Persona → ConversationSession (1つの分身が複数のセッションを持つ)
- **1対多**: Persona → Message (1つの分身が複数のメッセージに関連)

### 例 (JSON)

```json
{
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "name": "太郎",
  "description": "フレンドリーでユーモア好きな性格の分身",
  "personalityTraits": ["親切", "ユーモア好き", "論理的", "聞き上手"],
  "speechStyle": "casual",
  "background": "10年間のソフトウェア開発経験を持つ。旅行好き。",
  "expertise": ["JavaScript", "React", "Node.js", "UI/UX設計"],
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

---

## 2. Entity: 会話セッション (Conversation Session)

### 目的
複数のメッセージをグループ化し、会話の論理的なコンテナとして機能します。ユーザーが複数の会話スレッドを管理できるようにします。

### フィールド定義

| フィールド | 型 | 必須 | 制約 | 説明 |
|----------|-----|-----|------|------|
| `sessionId` | UUID | ✓ | 一意 | セッションの一意識別子 |
| `personaId` | UUID | ✓ | 外部キー | 関連する分身のID（固定） |
| `title` | String | ✓ | 1-100文字 | セッションのタイトル |
| `description` | String | ✗ | 0-200文字 | セッションの説明 |
| `createdAt` | ISO8601DateTime | ✓ | - | 作成タイムスタンプ |
| `updatedAt` | ISO8601DateTime | ✓ | - | 最後の更新タイムスタンプ |
| `firstMessageAt` | ISO8601DateTime | ✗ | - | 最初のメッセージのタイムスタンプ |
| `lastMessageAt` | ISO8601DateTime | ✗ | - | 最後のメッセージのタイムスタンプ |
| `messageCount` | Number | ✓ | ≥0 | セッション内のメッセージ数 |
| `isArchived` | Boolean | ✓ | - | アーカイブ状態フラグ |
| `tags` | String[] | ✗ | 0-20個 | セッション分類用タグ |
| `metadata` | Object | ✗ | - | カスタムメタデータ |
| `version` | Number | ✓ | ≥1 | スキーマバージョン |

### TypeScript インターフェース

```typescript
interface ConversationSession {
  sessionId: string; // UUID v4
  personaId: string; // FK to Persona (fixed)
  title: string;
  description?: string;
  createdAt: string; // ISO8601
  updatedAt: string; // ISO8601
  firstMessageAt?: string; // ISO8601
  lastMessageAt?: string; // ISO8601
  messageCount: number;
  isArchived: boolean;
  tags?: string[];
  metadata?: Record<string, any>;
  version: number;
}

interface SessionMetadata {
  context?: string; // 会話コンテキスト
  language?: string;
  rating?: number; // 1-5
  notes?: string;
}
```

### バリデーションルール

```typescript
const SessionValidation = {
  title: {
    required: true,
    minLength: 1,
    maxLength: 100,
    message: 'Title must be 1-100 characters'
  },
  description: {
    required: false,
    maxLength: 200,
    message: 'Description must not exceed 200 characters'
  },
  tags: {
    required: false,
    maxItems: 20,
    itemMaxLength: 50,
    message: 'Max 20 tags, each max 50 characters'
  },
  messageCount: {
    required: true,
    minValue: 0,
    message: 'Message count cannot be negative'
  },
  personaId: {
    required: true,
    format: 'uuid',
    message: 'PersonaId must be valid UUID'
  }
};
```

### 関係性

- **多対1**: ConversationSession → Persona (複数のセッションが1つの分身に属す)
- **1対多**: ConversationSession → Message (1つのセッションが複数のメッセージを含む)

### 例 (JSON)

```json
{
  "sessionId": "550e8400-e29b-41d4-a716-446655440002",
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "title": "プロジェクトX開発相談",
  "description": "新しいWebアプリケーションプロジェクトについて",
  "createdAt": "2026-03-28T10:30:00Z",
  "updatedAt": "2026-03-28T15:45:00Z",
  "firstMessageAt": "2026-03-28T10:32:00Z",
  "lastMessageAt": "2026-03-28T15:44:00Z",
  "messageCount": 12,
  "isArchived": false,
  "tags": ["開発", "相談", "プロジェクト"],
  "metadata": {
    "context": "React & TypeScript project discussion",
    "language": "ja",
    "rating": 5
  },
  "version": 1
}
```

---

## 3. Entity: 会話メッセージ (Message)

### 目的
ユーザーとAI分身の間で交わされるテキストメッセージを保存します。メッセージの内容、送信者、タイムスタンプ、バリデーション状態を管理します。

### フィールド定義

| フィールド | 型 | 必須 | 制約 | 説明 |
|----------|-----|-----|------|------|
| `messageId` | UUID | ✓ | 一意 | メッセージの一意識別子 |
| `sessionId` | UUID | ✓ | 外部キー | セッションID |
| `personaId` | UUID | ✓ | 外部キー | 分身ID（固定） |
| `role` | Enum | ✓ | user\|assistant | メッセージの送信者 |
| `content` | String | ✓ | 1-10000文字 | メッセージ本文 |
| `timestamp` | ISO8601DateTime | ✓ | - | メッセージのタイムスタンプ |
| `isFiltered` | Boolean | ✓ | - | コンテンツフィルタリング適用済みフラグ |
| `filterReason` | String | ✗ | enum | フィルタリング理由 |
| `isEdited` | Boolean | ✓ | - | 編集済みフラグ |
| `editedAt` | ISO8601DateTime | ✗ | - | 編集タイムスタンプ |
| `generationTime` | Number | ✗ | ≥0, ms | AI生成時間（msec、AIメッセージのみ） |
| `modelUsed` | String | ✗ | - | 使用したLLMモデル名 |
| `metadata` | Object | ✗ | - | 追加メタデータ |
| `version` | Number | ✓ | ≥1 | スキーマバージョン |

### TypeScript インターフェース

```typescript
type MessageRole = 'user' | 'assistant';

type FilterReason = 
  | 'EXPLICIT_CONTENT'
  | 'SPAM'
  | 'HARMFUL_INTENT'
  | 'PII_DETECTED'
  | 'OTHER';

interface Message {
  messageId: string; // UUID v4
  sessionId: string; // FK to ConversationSession
  personaId: string; // FK to Persona (fixed)
  role: MessageRole;
  content: string;
  timestamp: string; // ISO8601
  isFiltered: boolean;
  filterReason?: FilterReason;
  isEdited: boolean;
  editedAt?: string; // ISO8601
  generationTime?: number; // milliseconds
  modelUsed?: string;
  metadata?: MessageMetadata;
  version: number;
}

interface MessageMetadata {
  tokens?: number;
  confidence?: number;
  sourceLanguage?: string;
  personaConsistency?: number;
}
```

### バリデーションルール

```typescript
const MessageValidation = {
  content: {
    required: true,
    minLength: 1,
    maxLength: 10000,
    pattern: {
      notEmptyOrWhitespace: true,
      description: 'Message must not be empty or only whitespace'
    },
    message: 'Content must be 1-10000 non-whitespace characters'
  },
  role: {
    required: true,
    enum: ['user', 'assistant'],
    message: 'Role must be either "user" or "assistant"'
  },
  sessionId: {
    required: true,
    format: 'uuid',
    message: 'SessionId must be valid UUID'
  },
  timestamp: {
    required: true,
    format: 'iso8601',
    message: 'Timestamp must be ISO8601 format'
  }
};

// Content filtering rules
const ContentFilteringRules = {
  prohibitedPatterns: [
    /explicit_content_regex/gi,
    /spam_pattern/gi,
    /harmful_intent_regex/gi
  ],
  piiDetection: {
    email: /\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g,
    phoneJapan: /0\d{1,4}-?\d{1,4}-?\d{4}/g,
    ssn: /\d{3}-\d{2}-\d{4}/g
  },
  minCharLength: 1,
  maxCharLength: 10000,
  trimWhitespace: true
};
```

### 関係性

- **多対1**: Message → ConversationSession (複数のメッセージが1つのセッションに属す)
- **多対1**: Message → Persona (複数のメッセージが1つの分身に関連)

### 例 (JSON) - ユーザーメッセージ

```json
{
  "messageId": "550e8400-e29b-41d4-a716-446655440003",
  "sessionId": "550e8400-e29b-41d4-a716-446655440002",
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "role": "user",
  "content": "Reactでコンポーネント設計のベストプラクティスについて教えてもらえますか？",
  "timestamp": "2026-03-28T10:35:00Z",
  "isFiltered": false,
  "isEdited": false,
  "version": 1
}
```

### 例 (JSON) - AIメッセージ

```json
{
  "messageId": "550e8400-e29b-41d4-a716-446655440004",
  "sessionId": "550e8400-e29b-41d4-a716-446655440002",
  "personaId": "550e8400-e29b-41d4-a716-446655440001",
  "role": "assistant",
  "content": "もちろんです。Reactのコンポーネント設計について、以下のベストプラクティスをお勧めします：\n\n1. **単一責任原則（SRP）**: 各コンポーネントは1つの責務のみ\n2. **プロップの型安全性**: TypeScriptで型定義\n3. **カスタムフック**: ロジックの再利用\n4 **遅延ローディング**: Code Splittingの活用\n\nご質問があればお答えします。",
  "timestamp": "2026-03-28T10:35:03Z",
  "isFiltered": false,
  "filterReason": null,
  "isEdited": false,
  "generationTime": 2847,
  "modelUsed": "gpt-4-turbo",
  "metadata": {
    "tokens": 156,
    "confidence": 0.92,
    "personaConsistency": 0.95
  },
  "version": 1
}
```

---

## 4. Storage & Index Strategy

### 4.1 ブラウザストレージアーキテクチャ

Web実装では、**localStorage + IndexedDB** の2層構造を採用します。

```
┌─────────────────────────────────────────────────────────────┐
│ Browser Storage Layer                                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  localStorage (キャッシング層)                              │
│  ├─ activePersonaId                                         │
│  ├─ activeSessionId                                         │
│  ├─ userPreferences                                         │
│  └─ cacheMetadata                                           │
│                                                             │
│  IndexedDB (永続データ層)                                   │
│  ├─ personas (Object Store)                                │
│  │   ├─ Index: personaId (Primary)                        │
│  │   └─ Index: userId                                      │
│  ├─ conversationSessions (Object Store)                    │
│  │   ├─ Index: sessionId (Primary)                         │
│  │   ├─ Index: personaId                                   │
│  │   └─ Index: createdAt (Range queries)                  │
│  ├─ messages (Object Store)                                │
│  │   ├─ Index: messageId (Primary)                         │
│  │   ├─ Compound Index: (sessionId, timestamp)             │
│  │   └─ Index: role                                        │
│  └─ appMetadata (Object Store)                            │
│      ├─ Index: schemaVersion                              │
│      └─ Index: lastSyncTime                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 localStorage キー構造

```typescript
const LocalStorageKeys = {
  // アクティブな状態管理
  ACTIVE_PERSONA_ID: 'app:activePersonaId',
  ACTIVE_SESSION_ID: 'app:activeSessionId',
  
  // ユーザープリファレンス
  USER_PREFERENCES: 'app:userPreferences',
  UI_THEME: 'app:theme', // light|dark
  LANGUAGE: 'app:language', // ja|en
  
  // キャッシュメタデータ
  CACHE_METADATA: 'app:cacheMetadata',
  LAST_SYNC_TIME: 'app:lastSyncTime',
  STORAGE_QUOTA_USED: 'app:storageQuotaUsed',
  
  // スキーマバージョン
  SCHEMA_VERSION: 'app:schemaVersion'
};

// 最大サイズ制限
const LocalStorageLimits = {
  ACTIVE_PERSONA_ID: 50,        // bytes
  ACTIVE_SESSION_ID: 50,        // bytes
  USER_PREFERENCES: 500,        // bytes
  CACHE_METADATA: 1000,         // bytes
  TOTAL_LIMIT: 5_242_880,       // 5MB (típico browser limit)
};
```

### 4.3 IndexedDB スキーマ定義

```typescript
interface AppDatabase {
  version: 2;
  objectStores: {
    personas: ObjectStore;
    conversationSessions: ObjectStore;
    messages: ObjectStore;
    appMetadata: ObjectStore;
  };
}

// Object Store: personas
const PersonasStore = {
  name: 'personas',
  keyPath: 'personaId',
  autoIncrement: false,
  indexes: [
    {
      name: 'userId',
      keyPath: 'userId',
      unique: false
    },
    {
      name: 'createdAt',
      keyPath: 'createdAt',
      unique: false
    },
    {
      name: 'isActive',
      keyPath: 'isActive',
      unique: false
    }
  ]
};

// Object Store: conversationSessions
const ConversationSessionsStore = {
  name: 'conversationSessions',
  keyPath: 'sessionId',
  autoIncrement: false,
  indexes: [
    {
      name: 'personaId',
      keyPath: 'personaId',
      unique: false
    },
    {
      name: 'userId',
      keyPath: 'userId',
      unique: false
    },
    {
      name: 'createdAt',
      keyPath: 'createdAt',
      unique: false
    },
    {
      name: 'lastMessageAt',
      keyPath: 'lastMessageAt',
      unique: false
    },
    {
      name: 'personaIdCreatedAt', // Compound index
      keyPath: ['personaId', 'createdAt'],
      unique: false
    }
  ]
};

// Object Store: messages
const MessagesStore = {
  name: 'messages',
  keyPath: 'messageId',
  autoIncrement: false,
  indexes: [
    {
      name: 'sessionId',
      keyPath: 'sessionId',
      unique: false
    },
    {
      name: 'timestamp',
      keyPath: 'timestamp',
      unique: false
    },
    {
      name: 'role',
      keyPath: 'role',
      unique: false
    },
    {
      name: 'sessionIdTimestamp', // Compound index for sorting
      keyPath: ['sessionId', 'timestamp'],
      unique: false
    }
  ]
};

// Object Store: appMetadata
const AppMetadataStore = {
  name: 'appMetadata',
  keyPath: 'key',
  autoIncrement: false,
  indexes: [
    {
      name: 'timestamp',
      keyPath: 'timestamp',
      unique: false
    }
  ]
};
```

### 4.4 スキーマバージョニング戦略

```typescript
interface SchemaVersion {
  version: number;
  timestamp: string;
  changes: string[];
  migration?: (db: IDBDatabase) => Promise<void>;
}

const SchemaMigrations: Record<number, SchemaVersion> = {
  1: {
    version: 1,
    timestamp: '2026-01-01T00:00:00Z',
    changes: ['Initial schema with personas, sessions, messages'],
    migration: undefined // 初期バージョン
  },
  2: {
    version: 2,
    timestamp: '2026-03-28T00:00:00Z',
    changes: [
      'Added metadata Object Store',
      'Added compound indexes for query optimization',
      'Added filterReason field to messages'
    ],
    migration: async (db: IDBDatabase) => {
      // Migrate from v1 to v2
      // 1. Create new appMetadata store
      if (!db.objectStoreNames.contains('appMetadata')) {
        db.createObjectStore('appMetadata', { keyPath: 'key' });
      }
      // 2. Update existing messages (add filterReason if missing)
      const tx = db.transaction('messages', 'readwrite');
      const store = tx.objectStore('messages');
      const allMessages = await store.getAll();
      allMessages.forEach(msg => {
        if (!msg.filterReason) {
          msg.filterReason = null;
          store.put(msg);
        }
      });
    }
  }
};

// 初期化コード
async function initializeDatabase(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open('AIPersonaDB', 2);
    
    request.onerror = () => reject(request.error);
    
    request.onsuccess = (event) => {
      const db = (event.target as IDBOpenDBRequest).result;
      resolve(db);
    };
    
    request.onupgradeneeded = (event) => {
      const db = (event.target as IDBOpenDBRequest).result;
      const oldVersion = event.oldVersion;
      const newVersion = event.newVersion;
      
      // 旧バージョンから新バージョンへのマイグレーション
      for (let v = oldVersion + 1; v <= newVersion; v++) {
        const migration = SchemaMigrations[v];
        if (migration?.migration) {
          migration.migration(db);
        }
      }
    };
  });
}
```

### 4.5 データマイグレーション戦略

```typescript
interface DataMigration {
  fromVersion: number;
  toVersion: number;
  execute: (db: IDBDatabase) => Promise<void>;
  rollback?: (db: IDBDatabase) => Promise<void>;
}

class DatabaseMigrationManager {
  private db: IDBDatabase;
  
  async migrateIfNeeded(): Promise<void> {
    const currentVersion = await this.getStoredSchemaVersion();
    const targetVersion = 2; // 最新バージョン
    
    if (currentVersion < targetVersion) {
      console.log(`Migrating database from v${currentVersion} to v${targetVersion}`);
      
      for (let v = currentVersion + 1; v <= targetVersion; v++) {
        const migration = SchemaMigrations[v];
        if (migration?.migration) {
          try {
            await migration.migration(this.db);
            await this.storeSchemaVersion(v);
            console.log(`Successfully migrated to v${v}`);
          } catch (error) {
            console.error(`Migration to v${v} failed:`, error);
            // ロールバック処理
            throw error;
          }
        }
      }
    }
  }
  
  private async getStoredSchemaVersion(): Promise<number> {
    const tx = this.db.transaction('appMetadata', 'readonly');
    const store = tx.objectStore('appMetadata');
    const result = await store.get('schemaVersion');
    return result?.value || 1;
  }
  
  private async storeSchemaVersion(version: number): Promise<void> {
    const tx = this.db.transaction('appMetadata', 'readwrite');
    const store = tx.objectStore('appMetadata');
    store.put({ key: 'schemaVersion', value: version, timestamp: new Date().toISOString() });
  }
}
```

### 4.6 クォータ管理アプローチ

```typescript
interface StorageQuota {
  totalQuota: number;
  usageEtimate: number;
  percentageUsed: number;
  remainingCapacity: number;
}

class StorageQuotaManager {
  private readonly WARNING_THRESHOLD = 0.8; // 80%使用時に警告
  private readonly CRITICAL_THRESHOLD = 0.95; // 95%使用時にクリティカル
  
  async checkQuota(): Promise<StorageQuota> {
    // StorageQuota API がサポートされている場合
    if (navigator.storage?.estimate) {
      const estimate = await navigator.storage.estimate();
      return {
        totalQuota: estimate.quota || 50_000_000, // 50MB default
        usageEtimate: estimate.usage || 0,
        percentageUsed: (estimate.usage || 0) / (estimate.quota || 50_000_000),
        remainingCapacity: (estimate.quota || 50_000_000) - (estimate.usage || 0)
      };
    }
    
    // フォールバック: 推定値 (IndexedDBサイズ)
    const estimatedSize = await this.estimateIndexedDBSize();
    return {
      totalQuota: 50_000_000,
      usageEtimate: estimatedSize,
      percentageUsed: estimatedSize / 50_000_000,
      remainingCapacity: 50_000_000 - estimatedSize
    };
  }
  
  async enforceStoragePolicy(): Promise<void> {
    const quota = await this.checkQuota();
    
    if (quota.percentageUsed > this.CRITICAL_THRESHOLD) {
      console.warn('CRITICAL: Storage at', (quota.percentageUsed * 100).toFixed(1) + '%');
      await this.deleteOldestArchivedSessions();
      await this.compressOldMessages();
    } else if (quota.percentageUsed > this.WARNING_THRESHOLD) {
      console.warn('WARNING: Storage at', (quota.percentageUsed * 100).toFixed(1) + '%');
    }
  }
  
  private async deleteOldestArchivedSessions(): Promise<void> {
    const db = await this.getDatabase();
    const tx = db.transaction('conversationSessions', 'readwrite');
    const store = tx.objectStore('conversationSessions');
    const index = store.index('createdAt');
    
    // アーカイブ済みセッションを古い順に削除
    const archivedSessions = (await index.getAll()).filter(s => s.isArchived);
    archivedSessions.sort((a, b) => 
      new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime()
    );
    
    for (const session of archivedSessions.slice(0, 10)) { // 最大10個削除
      store.delete(session.sessionId);
    }
  }
  
  private async compressOldMessages(): Promise<void> {
    // 1ヶ月以上前のメッセージを圧縮
    const db = await this.getDatabase();
    const tx = db.transaction('messages', 'readwrite');
    const store = tx.objectStore('messages');
    const oneMonthAgo = new Date();
    oneMonthAgo.setMonth(oneMonthAgo.getMonth() - 1);
    
    const oldMessages = (await store.getAll()).filter(
      m => new Date(m.timestamp) < oneMonthAgo
    );
    
    for (const msg of oldMessages) {
      msg.content = msg.content.substring(0, 100) + '...'; // サマリー化
      store.put(msg);
    }
  }
  
  private async estimateIndexedDBSize(): Promise<number> {
    // 簡易推定: JSONシリアライズサイズ
    const db = await this.getDatabase();
    let totalSize = 0;
    
    for (const storeName of ['personas', 'conversationSessions', 'messages']) {
      const tx = db.transaction(storeName, 'readonly');
      const store = tx.objectStore(storeName);
      const items = await store.getAll();
      
      for (const item of items) {
        totalSize += new Blob([JSON.stringify(item)]).size;
      }
    }
    
    return totalSize;
  }
}
```

---

## 5. Constraints & Validation

### 5.1 メッセージ長の制約

```typescript
const MessageLengthLimits = {
  MIN_LENGTH: 1,
  MAX_LENGTH: 10_000,
  // Byte限定 (UTF-8)
  MAX_BYTES: 40_000, // 4バイト/文字（最悪ケース）を想定
  
  PERSONA_NAME_MAX: 50,
  PERSONA_DESCRIPTION_MAX: 500,
  SESSION_TITLE_MAX: 100,
  SESSION_TAG_MAX_LENGTH: 50,
  SESSION_MAX_TAGS: 20
};

// バリデーション関数
function validateMessageLength(content: string): { valid: boolean; error?: string } {
  if (content.length < MessageLengthLimits.MIN_LENGTH) {
    return { valid: false, error: 'Message must not be empty' };
  }
  
  if (content.length > MessageLengthLimits.MAX_LENGTH) {
    return { 
      valid: false, 
      error: `Message exceeds max length of ${MessageLengthLimits.MAX_LENGTH} characters`
    };
  }
  
  const byteSize = new TextEncoder().encode(content).length;
  if (byteSize > MessageLengthLimits.MAX_BYTES) {
    return { 
      valid: false, 
      error: `Message exceeds max size of ${MessageLengthLimits.MAX_BYTES} bytes`
    };
  }
  
  // 空白のみチェック
  if (content.trim().length === 0) {
    return { valid: false, error: 'Message must contain non-whitespace characters' };
  }
  
  return { valid: true };
}
```

### 5.2 セッション履歴の制限

```typescript
const SessionHistoryLimits = {
  MAX_SESSIONS_PER_PERSONA: 100,
  MAX_MESSAGES_PER_SESSION: 500,
  MAX_TOTAL_MESSAGES_PER_PERSONA: 10_000,
  
  // 時間ベース削除
  SESSION_RETENTION_DAYS: 365, // 1年
  AUTO_ARCHIVE_INACTIVE_DAYS: 90, // 90日非アクティブでアーカイブ
  
  // 自動削除ポリシー
  DELETE_OLDEST_IF_EXCEEDS_MAX: true
};

class SessionHistoryManager {
  async enforceSessionLimits(personaId: string): Promise<void> {
    const db = await this.getDatabase();
    const tx = db.transaction('conversationSessions', 'readwrite');
    const store = tx.objectStore('conversationSessions');
    const index = store.index('personaId');
    
    // このペルソナのセッション一覧を取得
    const sessions = await index.getAll(personaId);
    
    // 上限を超えている場合、古いセッションを削除
    if (sessions.length > SessionHistoryLimits.MAX_SESSIONS_PER_PERSONA) {
      sessions.sort((a, b) => 
        new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime()
      );
      
      const toDelete = sessions.length - SessionHistoryLimits.MAX_SESSIONS_PER_PERSONA;
      for (let i = 0; i < toDelete; i++) {
        store.delete(sessions[i].sessionId);
      }
    }
  }
  
  async autoArchiveInactiveSessions(): Promise<void> {
    const db = await this.getDatabase();
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - SessionHistoryLimits.AUTO_ARCHIVE_INACTIVE_DAYS);
    
    const tx = db.transaction('conversationSessions', 'readwrite');
    const store = tx.objectStore('conversationSessions');
    const allSessions = await store.getAll();
    
    for (const session of allSessions) {
      if (!session.isArchived && 
          new Date(session.lastMessageAt) < cutoffDate) {
        session.isArchived = true;
        store.put(session);
      }
    }
  }
  
  async enforceMessageLimits(sessionId: string): Promise<void> {
    const db = await this.getDatabase();
    const tx = db.transaction('messages', 'readwrite');
    const store = tx.objectStore('messages');
    const index = store.index('sessionId');
    
    const messages = await index.getAll(sessionId);
    
    if (messages.length > SessionHistoryLimits.MAX_MESSAGES_PER_SESSION) {
      messages.sort((a, b) => 
        new Date(a.timestamp).getTime() - new Date(b.timestamp).getTime()
      );
      
      const toDelete = messages.length - SessionHistoryLimits.MAX_MESSAGES_PER_SESSION;
      for (let i = 0; i < toDelete; i++) {
        store.delete(messages[i].messageId);
      }
    }
  }
}
```

### 5.3 永続性とタイムアウト

```typescript
interface PersistencePolicy {
  saveIntervalMs: number;
  debounceMs: number;
  conflictResolutionStrategy: 'last-write-wins' | 'merge' | 'prompt-user';
  offlineDurationBeforeTruncation: number; // ms
}

const PersistencePolicyDefaults: PersistencePolicy = {
  saveIntervalMs: 5000, // 5秒ごと自動保存
  debounceMs: 1000, // 1秒のデバウンス
  conflictResolutionStrategy: 'last-write-wins',
  offlineDurationBeforeTruncation: 604_800_000 // 7日間
};

class PersistenceManager {
  private saveTimer: NodeJS.Timeout | null = null;
  private pendingChanges: Map<string, any> = new Map();
  
  scheduleAutoSave(sessionId: string, data: any): void {
    this.pendingChanges.set(sessionId, data);
    
    if (this.saveTimer) {
      clearTimeout(this.saveTimer);
    }
    
    this.saveTimer = setTimeout(
      () => this.flushPendingChanges(),
      PersistencePolicyDefaults.saveIntervalMs
    );
  }
  
  private async flushPendingChanges(): Promise<void> {
    const db = await this.getDatabase();
    const tx = db.transaction('messages', 'readwrite');
    const store = tx.objectStore('messages');
    
    for (const [_, data] of this.pendingChanges) {
      store.put(data);
    }
    
    this.pendingChanges.clear();
  }
}
```

### 5.4 マルチタブアクセスからの並行レース条件対策

```typescript
interface MultiTabSyncManager {
  tabId: string;
  lastSyncTime: number;
  watchedResources: Set<string>;
  storageListener: ((event: StorageEvent) => void) | null;
}

class CrossTabSyncManager {
  private tabId: string;
  private lastSyncTime: number = Date.now();
  
  constructor() {
    this.tabId = this.generateTabId();
    this.initializeCrossTabListener();
  }
  
  private generateTabId(): string {
    return `tab-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }
  
  private initializeCrossTabListener(): void {
    // storageイベントで他のタブからの更新を検出
    window.addEventListener('storage', (event: StorageEvent) => {
      if (event.key?.startsWith('app:sync:')) {
        this.handleCrossSyncNotification(event);
      }
    });
  }
  
  async notifyOtherTabs(resourceType: string, resourceId: string, action: 'create' | 'update' | 'delete'): Promise<void> {
    const notification = {
      tabId: this.tabId,
      timestamp: Date.now(),
      resourceType,
      resourceId,
      action
    };
    
    // 他のタブに通知（storageイベント経由）
    localStorage.setItem(
      `app:sync:${resourceType}-${resourceId}`,
      JSON.stringify(notification)
    );
    
    // 一定時間後にクリア
    setTimeout(() => {
      localStorage.removeItem(`app:sync:${resourceType}-${resourceId}`);
    }, 5000);
  }
  
  private handleCrossSyncNotification(event: StorageEvent): void {
    if (!event.newValue) return;
    
    try {
      const notification = JSON.parse(event.newValue);
      console.log(`Cross-tab sync notification: ${notification.action} on ${notification.resourceType}/${notification.resourceId}`);
      
      // UI更新トリガー（ディスパッチなど）
      window.dispatchEvent(new CustomEvent('cross-tab-update', { detail: notification }));
    } catch (error) {
      console.error('Error processing cross-tab sync:', error);
    }
  }
  
  // オプティミスティックロック実装
  async acquireLock(resourceId: string, timeout: number = 5000): Promise<boolean> {
    const lockKey = `lock:${resourceId}`;
    const lockValue = `${this.tabId}-${Date.now()}`;
    
    // ロック取得試行
    const existingLock = localStorage.getItem(lockKey);
    if (existingLock) {
      const lockTime = parseInt(existingLock.split('-')[1]);
      if (Date.now() - lockTime < timeout) {
        return false; // ロック取得失敗
      }
    }
    
    localStorage.setItem(lockKey, lockValue);
    
    // 自分がロック保有者であることを確認
    await new Promise(resolve => setTimeout(resolve, 10));
    return localStorage.getItem(lockKey) === lockValue;
  }
  
  releaseLock(resourceId: string): void {
    localStorage.removeItem(`lock:${resourceId}`);
  }
}
```

---

## 6. State Management Flow

### 6.1 データフロー図

```
┌─────────────────────────────────────────────────────────────────────┐
│ UI Layer                                                            │
│ (React Components, Event Handlers)                                  │
└─────────────────────────────────────────────────────────────────────┘
                              ↓ (User Input)
┌─────────────────────────────────────────────────────────────────────┐
│ Input Validation Layer                                              │
├─────────────────────────────────────────────────────────────────────┤
│ • Content Length Validation                                         │
│ • Message Format Checking                                          │
│ • Empty/Whitespace Detection                                       │
│ • Rate Limiting                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓ (Valid Input)
┌─────────────────────────────────────────────────────────────────────┐
│ Content Filtering Layer                                             │
├─────────────────────────────────────────────────────────────────────┤
│ • Prohibited Pattern Detection                                      │
│ • PII Detection (Email, Phone, SSN)                                │
│ • Toxicity/Harm Detection                                          │
│ • Spam Detection                                                    │
└─────────────────────────────────────────────────────────────────────┘
                              ↓ (Filtered Content)
┌─────────────────────────────────────────────────────────────────────┐
│ State Management Layer (Redux/Context)                              │
├─────────────────────────────────────────────────────────────────────┤
│ • Create User Message Object                                       │
│ • Update Session State                                             │
│ • Trigger LLM API Call                                            │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
                        ┌─────────────┐
                        │ LLM Service │
                        └─────────────┘
                              ↓ (AI Response)
┌─────────────────────────────────────────────────────────────────────┐
│ Storage Layer                                                       │
├─────────────────────────────────────────────────────────────────────┤
│ localStorage                   IndexedDB                            │
│ ├─ activeSessionId            ├─ Message Object                    │
│ ├─ userPreferences            ├─ Session Metadata                  │
│ └─ cacheMetadata              └─ Generation Metadata               │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ UI Render Layer                                                     │
├─────────────────────────────────────────────────────────────────────┤
│ • Display New Message                                              │
│ • Update Session Title/Metadata                                    │
│ • Show Timestamps & Metadata                                       │
│ • Cross-Tab Sync Notification                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.2 TypeScript での State Management 実装例

```typescript
// アクション定義
type Action = 
  | { type: 'SET_ACTIVE_SESSION'; payload: string }
  | { type: 'ADD_MESSAGE'; payload: Message }
  | { type: 'UPDATE_MESSAGE'; payload: Message }
  | { type: 'DELETE_MESSAGE'; payload: string }
  | { type: 'SET_LOADING'; payload: boolean }
  | { type: 'SET_ERROR'; payload: string | null }
  | { type: 'SYNC_CROSS_TAB'; payload: any };

// 状態定義
interface AppState {
  activePersonaId: string | null;
  activeSessionId: string | null;
  messages: Map<string, Message[]>; // sessionId -> messages
  sessions: Map<string, ConversationSession>;
  personas: Map<string, Persona>;
  loading: boolean;
  error: string | null;
  lastSyncTime: number;
}

const initialState: AppState = {
  activePersonaId: null,
  activeSessionId: null,
  messages: new Map(),
  sessions: new Map(),
  personas: new Map(),
  loading: false,
  error: null,
  lastSyncTime: Date.now()
};

// リデューサー
function appReducer(state: AppState, action: Action): AppState {
  switch (action.type) {
    case 'SET_ACTIVE_SESSION':
      return { ...state, activeSessionId: action.payload };
    
    case 'ADD_MESSAGE': {
      const message = action.payload;
      const sessionMessages = state.messages.get(message.sessionId) || [];
      
      // バリデーション
      const validation = validateMessage(message);
      if (!validation.valid) {
        return { ...state, error: validation.error };
      }
      
      sessionMessages.push(message);
      const newMessages = new Map(state.messages);
      newMessages.set(message.sessionId, sessionMessages);
      
      return {
        ...state,
        messages: newMessages,
        error: null
      };
    }
    
    case 'SET_LOADING':
      return { ...state, loading: action.payload };
    
    case 'SET_ERROR':
      return { ...state, error: action.payload };
    
    case 'SYNC_CROSS_TAB': {
      // 他のタブからの更新を適用
      console.log('Applying cross-tab update:', action.payload);
      return state; // 実装は必要に応じてカスタマイズ
    }
    
    default:
      return state;
  }
}

// メッセージ送信フロー
async function handleSendMessage(
  content: string,
  sessionId: string,
  personaId: string,
  dispatch: (action: Action) => void
): Promise<void> {
  try {
    // ステップ1: 入力バリデーション
    const validation = validateMessageLength(content);
    if (!validation.valid) {
      dispatch({ type: 'SET_ERROR', payload: validation.error! });
      return;
    }
    
    // ステップ2: コンテンツフィルタリング
    const filterResult = await filterContent(content);
    if (filterResult.isFiltered) {
      dispatch({ 
        type: 'SET_ERROR', 
        payload: 'Your message contains inappropriate content and cannot be sent.'
      });
      return;
    }
    
    // ステップ3: ユーザーメッセージを状態に追加
    const userMessage: Message = {
      messageId: generateUUID(),
      sessionId,
      personaId,
      userId: 'current-user', // 実装では適切に取得
      role: 'user',
      content: content.trim(),
      timestamp: new Date().toISOString(),
      isFiltered: false,
      isEdited: false,
      version: 1
    };
    
    dispatch({ type: 'ADD_MESSAGE', payload: userMessage });
    
    // ステップ4: ストレージに保存（非同期）
    saveMessageToStorage(userMessage);
    
    // ステップ5: ローディング状態
    dispatch({ type: 'SET_LOADING', payload: true });
    
    // ステップ6: LLM APIコール
    const startTime = performance.now();
    const aiResponse = await generateAIResponse(content, personaId, sessionId);
    const generationTime = performance.now() - startTime;
    
    // ステップ7: AIメッセージを状態に追加
    const assistantMessage: Message = {
      messageId: generateUUID(),
      sessionId,
      personaId,
      userId: 'current-user',
      role: 'assistant',
      content: aiResponse,
      timestamp: new Date().toISOString(),
      isFiltered: false,
      isEdited: false,
      generationTime: Math.round(generationTime),
      modelUsed: 'gpt-4-turbo', // 実装では動的に設定
      version: 1
    };
    
    dispatch({ type: 'ADD_MESSAGE', payload: assistantMessage });
    
    // ステップ8: ストレージに保存
    saveMessageToStorage(assistantMessage);
    
    // ステップ9: セッション更新
    updateSessionMetadata(sessionId, [userMessage, assistantMessage]);
    
    // ステップ10: 他のタブに通知
    await notifyOtherTabsOfUpdate('message', assistantMessage.messageId, 'create');
    
  } catch (error) {
    console.error('Error sending message:', error);
    dispatch({ 
      type: 'SET_ERROR', 
      payload: 'Failed to send message. Please try again.'
    });
  } finally {
    dispatch({ type: 'SET_LOADING', payload: false });
  }
}

// ヘルパー関数
function generateUUID(): string {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}

function validateMessage(message: Message): { valid: boolean; error?: string } {
  // 基本バリデーション
  if (!message.messageId || !message.sessionId || !message.personaId) {
    return { valid: false, error: 'Missing required message fields' };
  }
  
  // コンテンツバリデーション
  const lengthValidation = validateMessageLength(message.content);
  return lengthValidation;
}

async function filterContent(content: string): Promise<{ isFiltered: boolean; reason?: string }> {
  // 簡易フィルタリング実装
  const rules = ContentFilteringRules;
  
  // パターンマッチング
  for (const pattern of rules.prohibitedPatterns) {
    if (pattern.test(content)) {
      return { isFiltered: true, reason: 'EXPLICIT_CONTENT' };
    }
  }
  
  // PII検出
  for (const [type, pattern] of Object.entries(rules.piiDetection)) {
    if (pattern.test(content)) {
      console.warn(`PII detected: ${type}`);
      // 実装に応じて、フィルタリングするか、警告を出すか判断
    }
  }
  
  return { isFiltered: false };
}

async function generateAIResponse(
  userMessage: string,
  personaId: string,
  sessionId: string
): Promise<string> {
  // 実装例（詳細はLLM統合仕様で定義）
  // const response = await llmService.generate({
  //   systemPrompt: getPersonaSystemPrompt(personaId),
  //   userMessage,
  //   conversationHistory: getSessionHistory(sessionId)
  // });
  
  return "AI応答テキスト"; // プレースホルダー
}

async function saveMessageToStorage(message: Message): Promise<void> {
  const db = await getDatabase();
  const tx = db.transaction('messages', 'readwrite');
  const store = tx.objectStore('messages');
  
  return new Promise((resolve, reject) => {
    const request = store.add(message);
    request.onsuccess = () => resolve();
    request.onerror = () => reject(request.error);
  });
}

async function updateSessionMetadata(
  sessionId: string,
  messages: Message[]
): Promise<void> {
  const db = await getDatabase();
  const tx = db.transaction('conversationSessions', 'readwrite');
  const store = tx.objectStore('conversationSessions');
  
  const session = await store.get(sessionId);
  if (session) {
    session.messageCount = messages.length;
    session.lastMessageAt = messages[messages.length - 1].timestamp;
    session.updatedAt = new Date().toISOString();
    store.put(session);
  }
}

async function notifyOtherTabsOfUpdate(
  resourceType: string,
  resourceId: string,
  action: 'create' | 'update' | 'delete'
): Promise<void> {
  // CrossTabSyncManager を使用
  const syncManager = new CrossTabSyncManager();
  await syncManager.notifyOtherTabs(resourceType, resourceId, action);
}
```

---

## まとめ

このデータモデル設計は以下を実現します：

✅ **スケーラビリティ**: 複数のペルソナと数千のメッセージをサポート  
✅ **永続性**: localStorage + IndexedDB で確実なデータ保存  
✅ **パフォーマンス**: インデックスと複合インデックスによるクイッククエリ  
✅ **セキュリティ**: コンテンツフィルタリングとPII検出  
✅ **信頼性**: マルチタブ同期とバージョニング戦略  
✅ **ユーザーエクスペリエンス**: 直感的な会話フロー  

このモデルは、`spec.md` に定義されたすべての要件（FR-001～FR-008、SC-001～SC-007）を満たし、API設計フェーズの基盤となります。
