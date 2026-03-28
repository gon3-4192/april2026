# Storage Contract: LocalStorage/IndexedDB Access Interface

**Version**: 1.0  
**Date**: 2026-03-28  
**Status**: Active  
**Primary Technology**: IndexedDB (with LocalStorage fallback)  
**Reference**: [data-model.md](../data-model.md), [api-contract.md](./api-contract.md)

---

## 1. Storage Architecture

### 1.1 Storage Strategy Selection

| Data Type | Primary | Fallback | Rationale |
|-----------|---------|----------|-----------|
| **Persona** (config, static) | IndexedDB | LocalStorage | Small, structured, indexed access |
| **Session** (metadata) | IndexedDB | LocalStorage | Temporal queries needed |
| **Message** (conversation history) | IndexedDB | SessionStorage | Large volume, requires querying |
| **Cache** (computed data) | SessionStorage | Memory | Ephemeral, within-session only |
| **Settings** (user preferences) | LocalStorage | Memory | Small, simple key-value |

### 1.2 Quota & Limits

```typescript
interface StorageQuota {
  // Browser quotas (typical)
  localStorage: 5 * 1024 * 1024; // 5MB (same origin)
  indexedDB: 50 * 1024 * 1024; // 50MB+ (per origin, browser dependent)
  sessionStorage: 5 * 1024 * 1024; // 5MB (per tab)
  
  // Application-level limits
  maxMessagesPerSession: 1000; // Cache only recent history
  maxMessageSize: 10 * 1024; // 10KB per message
  maxSessionsPerUser: 50; // Keep recent sessions
  totalStorageAllocation: 20 * 1024 * 1024; // 20MB application limit
}

// Storage monitoring
interface StorageMetrics {
  usedBytes: number;
  availableBytes: number;
  usagePercent: number; // 0-100
  lastCleanupTime?: string;
  itemCounts: {
    personas: number;
    sessions: number;
    messages: number;
  };
}
```

---

## 2. IndexedDB Schema

### 2.1 Database Structure

```typescript
interface IndexedDBSchema {
  name: 'AIClonePersona';
  version: 1; // Increment on schema changes
  
  objectStores: {
    personas: ObjectStore;
    sessions: ObjectStore;
    messages: ObjectStore;
    cache: ObjectStore;
    metadata: ObjectStore;
  };
}

interface ObjectStore {
  name: string;
  keyPath: string; // Primary key
  autoIncrement: boolean;
  indexes: Index[];
  options?: IDBObjectStoreParameters;
}

interface Index {
  name: string;
  keyPath: string | string[];
  unique: boolean;
  multiEntry?: boolean; // For array values
}
```

### 2.2 Object Store Definitions

#### Store 1: `personas`

```typescript
// Schema
{
  name: 'personas',
  keyPath: 'personaId',
  autoIncrement: false,
  indexes: [
    { name: 'userId', keyPath: 'userId', unique: false },
    { name: 'isActive', keyPath: 'isActive', unique: false },
    { name: 'createdAt', keyPath: 'createdAt', unique: false },
  ]
}

// Data Example
{
  personaId: 'uuid-12345',
  userId: 'user-uuid-789',
  name: '太郎',
  description: 'My friendly AI persona',
  personalityTraits: ['親切', 'ユーモア好き', '論理的'],
  speechStyle: 'casual',
  background: '...',
  expertise: ['プログラミング', '日本語'],
  systemPrompt: '...',
  avatar: {
    type: 'emoji',
    value: '👨',
    backgroundColor: '#FF6B6B'
  },
  createdAt: '2026-03-28T10:00:00Z',
  updatedAt: '2026-03-28T14:30:00Z',
  isActive: true,
  version: 1,
  
  // Sync metadata
  _synced: true,
  _lastSyncTime: '2026-03-28T14:30:00Z',
  _localOnly: false
}
```

#### Store 2: `sessions`

```typescript
// Schema
{
  name: 'sessions',
  keyPath: 'sessionId',
  autoIncrement: false,
  indexes: [
    { name: 'userId', keyPath: 'userId', unique: false },
    { name: 'personaId', keyPath: 'personaId', unique: false },
    { name: 'startTime', keyPath: 'startTime', unique: false },
    { name: 'lastActivityTime', keyPath: 'lastActivityTime', unique: false },
    { name: 'isArchived', keyPath: 'isArchived', unique: false },
  ]
}

// Data Example
{
  sessionId: 'session-uuid-456',
  userId: 'user-uuid-789',
  personaId: 'persona-uuid-12345',
  startTime: '2026-03-28T14:00:00Z',
  lastActivityTime: '2026-03-28T14:45:00Z',
  messageCount: 12,
  summary: 'Casual chat about programming and anime', // Auto-generated or manual
  isArchived: false,
  
  // Metadata
  templateId?: 'template-uuid', // If created from template
  tags: ['work', 'casual'],
  
  // Sync metadata
  _synced: true,
  _lastSyncTime: '2026-03-28T14:45:00Z',
  _pendingOperations: [] // ['CREATE', 'UPDATE'] if not synced
}
```

#### Store 3: `messages`

```typescript
// Schema
{
  name: 'messages',
  keyPath: 'messageId',
  autoIncrement: false,
  indexes: [
    { name: 'sessionId', keyPath: 'sessionId', unique: false }, // Query by session
    { name: 'createdAt', keyPath: 'createdAt', unique: false }, // Range queries
    { name: 'role', keyPath: 'role', unique: false },
    { name: 'role-sessionId', keyPath: ['role', 'sessionId'], unique: false }, // Compound
  ]
}

// Data Example
{
  messageId: 'msg-uuid-001',
  sessionId: 'session-uuid-456',
  personaId: 'persona-uuid-12345',
  userId: 'user-uuid-789',
  content: 'こんにちは！今日も良い天気ですね。',
  role: 'assistant', // 'user' or 'assistant'
  createdAt: '2026-03-28T14:01:30Z',
  editedAt?: '2026-03-28T14:02:00Z',
  isEdited: false,
  
  // Metadata
  metadata: {
    tokens: { input: 1542, output: 48 },
    latencyMs: 842,
    modelUsed: 'claude-3-5-sonnet-20241022',
    apiRequestId: 'msg_abc123def456'
  },
  
  // Sync metadata
  _synced: true,
  _lastSyncTime: '2026-03-28T14:01:30Z',
  _state: 'delivered', // 'pending' | 'delivering' | 'delivered' | 'failed'
  _error?: null
}
```

#### Store 4: `cache`

```typescript
// Ephemeral computed data (cleared on session end)
{
  name: 'cache',
  keyPath: 'cacheKey', // 'sessionId#computedField'
  autoIncrement: false,
  indexes: [
    { name: 'sessionId', keyPath: 'sessionId', unique: false },
    { name: 'expiresAt', keyPath: 'expiresAt', unique: false }, // TTL index
  ]
}

// Data Examples
// Message count for session
{
  cacheKey: 'session-uuid-456#messageCount',
  sessionId: 'session-uuid-456',
  value: 12,
  expiresAt: '2026-03-28T15:00:00Z', // Auto-delete after 1 hour
}

// Recent messages summary
{
  cacheKey: 'session-uuid-456#recentSummary',
  sessionId: 'session-uuid-456',
  value: ['Message 1...', 'Message 2...'],
  expiresAt: '2026-03-28T16:00:00Z'
}
```

#### Store 5: `metadata`

```typescript
// Application-level metadata
{
  name: 'metadata',
  keyPath: 'key',
  autoIncrement: false
}

// Data Examples
{
  key: 'dbVersion',
  value: '1.0.0'
}

{
  key: 'lastSyncTime',
  value: '2026-03-28T14:50:00Z'
}

{
  key: 'storageQuotaUsage',
  value: {
    usedBytes: 4521980,
    totalQuota: 20971520,
    usagePercent: 21.5
  }
}
```

---

## 3. CRUD Operations Interface

### 3.1 Persona Operations

```typescript
interface PersonaCRUD {
  // Create
  create(persona: Persona): Promise<PersonaId>;
  
  // Read
  get(personaId: PersonaId): Promise<Persona | undefined>;
  getByUserId(userId: UserId): Promise<Persona[]>;
  getActive(userId: UserId): Promise<Persona | undefined>;
  getAll(): Promise<Persona[]>;
  
  // Update
  update(personaId: PersonaId, updates: Partial<Persona>): Promise<Persona>;
  setActive(personaId: PersonaId): Promise<void>;
  
  // Delete
  delete(personaId: PersonaId): Promise<void>;
  deleteByUserId(userId: UserId): Promise<number>; // Returns count deleted
}

// Implementation example
class PersonaStore implements PersonaCRUD {
  private db: IDBDatabase;
  
  async create(persona: Persona): Promise<string> {
    const tx = this.db.transaction(['personas'], 'readwrite');
    const store = tx.objectStore('personas');
    const request = store.add({
      ...persona,
      _synced: false,
      _lastSyncTime: new Date().toISOString(),
    });
    
    return new Promise((resolve, reject) => {
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result as string);
    });
  }
  
  async getByUserId(userId: string): Promise<Persona[]> {
    const tx = this.db.transaction(['personas'], 'readonly');
    const store = tx.objectStore('personas');
    const index = store.index('userId');
    const range = IDBKeyRange.only(userId);
    
    return new Promise((resolve, reject) => {
      const request = index.getAll(range);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result as Persona[]);
    });
  }
  
  async update(personaId: string, updates: Partial<Persona>): Promise<Persona> {
    const tx = this.db.transaction(['personas'], 'readwrite');
    const store = tx.objectStore('personas');
    
    // Get current
    const getCurrent = store.get(personaId);
    
    return new Promise((resolve, reject) => {
      getCurrent.onsuccess = () => {
        const current = getCurrent.result as Persona;
        const updated = {
          ...current,
          ...updates,
          updatedAt: new Date().toISOString(),
          _lastSyncTime: new Date().toISOString(),
        };
        
        const putRequest = store.put(updated);
        putRequest.onerror = () => reject(putRequest.error);
        putRequest.onsuccess = () => resolve(updated);
      };
    });
  }
}
```

### 3.2 Session Operations

```typescript
interface SessionCRUD {
  // Create
  create(session: Session): Promise<SessionId>;
  
  // Read
  get(sessionId: SessionId): Promise<Session | undefined>;
  getByPersonaId(personaId: PersonaId): Promise<Session[]>;
  getByUserId(userId: UserId): Promise<Session[]>;
  getRecent(userId: UserId, limit: number): Promise<Session[]>;
  
  // Update
  update(sessionId: SessionId, updates: Partial<Session>): Promise<Session>;
  updateLastActivityTime(sessionId: SessionId): Promise<void>;
  incrementMessageCount(sessionId: SessionId, count: number): Promise<void>;
  
  // Archive
  archive(sessionId: SessionId): Promise<void>;
  unarchive(sessionId: SessionId): Promise<void>;
  
  // Delete
  delete(sessionId: SessionId): Promise<void>;
  deleteOlderThan(date: Date): Promise<number>; // Returns count deleted
}

// Implementation pattern
class SessionStore implements SessionCRUD {
  async getRecent(userId: string, limit: number = 10): Promise<Session[]> {
    const tx = this.db.transaction(['sessions'], 'readonly');
    const store = tx.objectStore('sessions');
    const index = store.index('userId'); // Filter by userId
    const userSessions = await this.getByUserId(userId);
    
    // Sort by lastActivityTime descending, take limit
    return userSessions
      .sort((a, b) => 
        new Date(b.lastActivityTime).getTime() - 
        new Date(a.lastActivityTime).getTime()
      )
      .slice(0, limit);
  }
}
```

### 3.3 Message Operations

```typescript
interface MessageCRUD {
  // Create
  create(message: Message): Promise<MessageId>;
  createBatch(messages: Message[]): Promise<MessageId[]>;
  
  // Read
  get(messageId: MessageId): Promise<Message | undefined>;
  getBySessionId(sessionId: SessionId, limit?: number): Promise<Message[]>;
  getBySessionIdRange(
    sessionId: SessionId,
    startDate: Date,
    endDate: Date
  ): Promise<Message[]>;
  getByRole(sessionId: SessionId, role: 'user' | 'assistant'): Promise<Message[]>;
  
  // Update
  update(messageId: MessageId, updates: Partial<Message>): Promise<Message>;
  updateState(
    messageId: MessageId,
    state: 'pending' | 'delivering' | 'delivered' | 'failed'
  ): Promise<void>;
  
  // Delete
  delete(messageId: MessageId): Promise<void>;
  deleteBySessionId(sessionId: SessionId): Promise<number>;
  
  // Aggregate
  getMessageCount(sessionId: SessionId): Promise<number>;
}

// Implementation example
class MessageStore implements MessageCRUD {
  async getBySessionId(sessionId: string, limit: number = 100): Promise<Message[]> {
    const tx = this.db.transaction(['messages'], 'readonly');
    const store = tx.objectStore('messages');
    const index = store.index('sessionId');
    const range = IDBKeyRange.only(sessionId);
    
    return new Promise((resolve, reject) => {
      const request = index.getAll(range);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => {
        let results = request.result as Message[];
        // Return most recent `limit` messages
        resolve(results.slice(-limit));
      };
    });
  }
  
  async getBySessionIdRange(
    sessionId: string,
    startDate: Date,
    endDate: Date
  ): Promise<Message[]> {
    const tx = this.db.transaction(['messages'], 'readonly');
    const store = tx.objectStore('messages');
    const index = store.index('role-sessionId');
    
    // Query with compound index
    const range = IDBKeyRange.bound(
      ['user', sessionId, startDate.toISOString()],
      ['assistant', sessionId, endDate.toISOString()]
    );
    
    return new Promise((resolve, reject) => {
      const request = index.getAll(range);
      request.onerror = () => reject(request.error);
      request.onsuccess = () => resolve(request.result as Message[]);
    });
  }
}
```

---

## 4. Transaction Semantics

### 4.1 ACID Properties

```typescript
type TransactionIsolationLevel = 'readonly' | 'readwrite' | 'versionchange';

interface Transaction {
  // All operations within transaction succeed or all fail
  consistency: true; // Atomicity
  
  // No dirty reads or phantom reads (IndexedDB handles this)
  isolation: 'serializable'; // Highest level
  
  // Changes visible to other tabs after transaction commits
  durability: 'persisted-to-disk'; // After transaction completes
  
  // ACID guarantee
  acid: true;
}
```

### 4.2 Multi-Tab Consistency

#### Scenario: User sends message in Tab A

```
Tab A: User types message → clicks Send
├─ Write to 'messages' store (_state: 'pending')
├─ Update session.messageCount
├─ Broadcast: SessionStorageEvent 'message:created'
└─ Post to API

Tab B: Listening to events
├─ Receive SessionStorageEvent 'message:created'
├─ Read from IndexedDB 'messages' store
└─ Update UI with new message

💡 Lock mechanism: Use IndexedDB as lock mechanism
- Before write: Check if another tab has active lock
- Exponential backoff if locked: 10ms, 20ms, 40ms (max 3 retries)
```

#### Implementation Pattern

```typescript
interface StorageLock {
  lockId: string; // UUID
  sessionId: string;
  acquiredAt: number; // timestamp
  expiresAt: number; // timestamp + 5 seconds
  tabInfo?: string; // Identify tab
}

class StorageSynchronizer {
  private lockStore = 'locks'; // Virtual lock store
  
  async acquireLock(sessionId: string, maxRetries = 3): Promise<StorageLock> {
    for (let attempt = 0; attempt < maxRetries; attempt++) {
      // Try to write lock
      const lock = {
        lockId: UUID.v4(),
        sessionId,
        acquiredAt: Date.now(),
        expiresAt: Date.now() + 5000,
      };
      
      // Check if lock already exists
      const existing = await this.getLock(sessionId);
      if (existing && existing.expiresAt > Date.now()) {
        // Lock held, backoff
        const backoffMs = 10 * Math.pow(2, attempt);
        await sleep(backoffMs);
        continue;
      }
      
      // Acquire lock
      await this.writeLock(lock);
      return lock;
    }
    
    throw new Error('Failed to acquire lock after retries');
  }
  
  async releaseLock(lockId: string): Promise<void> {
    // Delete lock entry
    await this.deleteLock(lockId);
    // Broadcast to other tabs
    this.broadcastEvent('lock:released', { lockId });
  }
}
```

#### Cross-Tab Broadcast

```typescript
class CrossTabMessenger {
  // Use SharedWorker or BroadcastChannel API for better performance
  
  private channel = new BroadcastChannel('ai-persona-app');
  
  subscribe(eventType: string, handler: (payload: any) => void) {
    this.channel.onmessage = (event) => {
      if (event.data.type === eventType) {
        handler(event.data.payload);
      }
    };
  }
  
  broadcast(eventType: string, payload: any) {
    this.channel.postMessage({ type: eventType, payload });
  }
}

// Usage
const messenger = new CrossTabMessenger();

// Tab A: Broadcast new message
messenger.broadcast('message:created', { sessionId, messageId });

// Tab B: Listen for new message
messenger.subscribe('message:created', async (payload) => {
  const message = await messageStore.get(payload.messageId);
  updateUI(message);
});
```

---

## 5. Conflict Resolution

### 5.1 Sync Conflicts

**Scenario**: User edits message in Tab A while Tab B also edits same message

```typescript
interface ConflictResolution {
  strategy: 'last-write-wins' | 'user-choice' | 'server-source-of-truth';
  timestamp: string;
  localVersion: number;
  remoteVersion: number;
  decision: 'keepLocal' | 'acceptRemote' | 'merge';
}

// Default strategy: Last-write-wins (LWW)
const resolveConflict = (
  localMessage: Message,
  remoteMessage: Message
): Message => {
  // Compare updatedAt timestamps
  const localTime = new Date(localMessage.updatedAt).getTime();
  const remoteTime = new Date(remoteMessage.updatedAt).getTime();
  
  return localTime > remoteTime ? localMessage : remoteMessage;
};

// For critical operations: User chooses
const showConflictDialog = async (
  localVersion: Message,
  remoteVersion: Message
): Promise<'local' | 'remote'> => {
  return new Promise((resolve) => {
    showDialog({
      title: 'Conflict detected',
      message: 'This message was edited in another tab',
      options: [
        { label: 'Keep my changes', value: 'local' },
        { label: 'Accept remote changes', value: 'remote' },
      ],
      onSelect: resolve
    });
  });
};
```

### 5.2 Version Vector Tracking

```typescript
interface VersionVector {
  sessionId: string;
  localVersion: number; // Incremented per write
  remoteVersion?: number; // Synced server version
  lastSyncVersion?: number; // Known good version
}

const getVersionVector = async (sessionId: string): Promise<VersionVector> => {
  const session = await sessionStore.get(sessionId);
  return {
    sessionId,
    localVersion: session._localVersion || 0,
    remoteVersion: session._remoteVersion || 0,
    lastSyncVersion: session._lastSyncVersion || 0,
  };
};
```

---

## 6. Version Migration Protocols

### 6.1 Schema Migration on Version Change

```typescript
interface SchemaMigration {
  fromVersion: number;
  toVersion: number;
  changes: MigrationStep[];
}

type MigrationStep = 
  | { type: 'createStore'; storeName: string; options: IDBObjectStoreParameters }
  | { type: 'createIndex'; storeName: string; indexName: string; keyPath: string }
  | { type: 'deleteStore'; storeName: string }
  | { type: 'migrateData'; fromStore: string; toStore: string; transform: (data: any) => any }
  | { type: 'deleteIndex'; storeName: string; indexName: string };

// Migration runner
const migrations: SchemaMigration[] = [
  {
    fromVersion: 0,
    toVersion: 1,
    changes: [
      { 
        type: 'createStore', 
        storeName: 'personas',
        options: { keyPath: 'personaId' }
      },
      { 
        type: 'createIndex',
        storeName: 'personas',
        indexName: 'userId',
        keyPath: 'userId'
      },
    ]
  }
];

const runMigrations = async (db: IDBDatabase, currentVersion: number, targetVersion: number) => {
  for (const migration of migrations) {
    if (migration.fromVersion >= currentVersion && migration.fromVersion < targetVersion) {
      for (const step of migration.changes) {
        if (step.type === 'createStore') {
          db.createObjectStore(step.storeName, step.options);
        } else if (step.type === 'createIndex') {
          const store = db.transaction([step.storeName], 'readwrite')
            .objectStore(step.storeName);
          store.createIndex(step.indexName, step.keyPath);
        }
        // ... handle other step types
      }
    }
  }
};
```

### 6.2 Data Migration Example

```typescript
// Migration: Add systemPrompt field to personas (v1 → v2)
const migration_v1_to_v2: SchemaMigration = {
  fromVersion: 1,
  toVersion: 2,
  changes: [
    {
      type: 'migrateData',
      fromStore: 'personas',
      toStore: 'personas',
      transform: (persona: any) => ({
        ...persona,
        systemPrompt: generateSystemPrompt(persona), // Default if missing
        version: 2
      })
    }
  ]
};

const generateSystemPrompt = (persona: any): string => {
  return `あなたは${persona.name}の分身です。以下の設定に基づいて対話してください:

【パーソナリティ】
- 名前: ${persona.name}
- 基本特性: ${persona.personalityTraits.join(', ')}
- スピーチスタイル: ${persona.speechStyle}
`;
};
```

---

## 7. Quota Handling & Cleanup

### 7.1 Storage Quota Monitoring

```typescript
interface QuotaManager {
  getTotalUsed(): Promise<number>;
  getRemaining(): Promise<number>;
  getUsagePercent(): Promise<number>;
  isNearLimit(threshold?: number): Promise<boolean>;
  cleanup(): Promise<void>;
}

class StorageQuotaManager implements QuotaManager {
  private warningThreshold = 0.8; // 80%
  private criticalThreshold = 0.95; // 95%
  private totalQuota = 20 * 1024 * 1024; // 20MB
  
  async getTotalUsed(): Promise<number> {
    let total = 0;
    
    // Estimate IndexedDB usage
    const personas = await personaStore.getAll();
    personas.forEach(p => total += JSON.stringify(p).length);
    
    const sessions = await sessionStore.getAll();
    sessions.forEach(s => total += JSON.stringify(s).length);
    
    const messages = await messageStore.getAll();
    messages.forEach(m => total += JSON.stringify(m).length);
    
    // LinearSearch for LocalStorage
    for (let key in localStorage) {
      total += localStorage.getItem(key)?.length || 0;
    }
    
    return total;
  }
  
  async getUsagePercent(): Promise<number> {
    const used = await this.getTotalUsed();
    return Math.round((used / this.totalQuota) * 100);
  }
  
  async isNearLimit(threshold: number = this.warningThreshold): Promise<boolean> {
    const percent = await this.getUsagePercent();
    return percent >= threshold * 100;
  }
}
```

### 7.2 Automatic Cleanup Strategy

```typescript
interface CleanupStrategy {
  trigger: 'manual' | 'on-interval' | 'on-quota-warning';
  rules: CleanupRule[];
}

interface CleanupRule {
  entity: 'messages' | 'sessions' | 'cache';
  condition: (item: any) => boolean;
  priority: number; // Higher number = delete first
}

class AutoCleanup {
  private cleanupRules: CleanupRule[] = [
    // Priority 1: Delete expired cache entries
    {
      entity: 'cache',
      condition: (item) => new Date(item.expiresAt) < new Date(),
      priority: 100
    },
    // Priority 2: Delete archived sessions older than 30 days
    {
      entity: 'sessions',
      condition: (item) => 
        item.isArchived && 
        (Date.now() - new Date(item.lastActivityTime).getTime() > 30 * 24 * 60 * 60 * 1000),
      priority: 50
    },
    // Priority 3: Delete messages older than 90 days
    {
      entity: 'messages',
      condition: (item) => 
        Date.now() - new Date(item.createdAt).getTime() > 90 * 24 * 60 * 60 * 1000,
      priority: 25
    },
  ];
  
  async cleanup(): Promise<void> {
    const usage = await quotaManager.getUsagePercent();
    
    if (usage < 80) return; // No cleanup needed
    
    // Sort rules by priority (highest first)
    const sorted = this.cleanupRules.sort((a, b) => b.priority - a.priority);
    
    for (const rule of sorted) {
      if (await quotaManager.getUsagePercent() < 70) break; // Target 70% usage
      
      await this.applyCleanupRule(rule);
    }
  }
  
  private async applyCleanupRule(rule: CleanupRule): Promise<void> {
    let items: any[] = [];
    
    switch (rule.entity) {
      case 'cache':
        items = await cacheStore.getAll();
        break;
      case 'sessions':
        items = await sessionStore.getAll();
        break;
      case 'messages':
        items = await messageStore.getAll();
        break;
    }
    
    const toDelete = items.filter(rule.condition);
    
    for (const item of toDelete) {
      const key = item.messageId || item.sessionId || item.cacheKey;
      
      switch (rule.entity) {
        case 'cache':
          await cacheStore.delete(key);
          break;
        case 'sessions':
          await sessionStore.delete(key);
          break;
        case 'messages':
          await messageStore.delete(key);
          break;
      }
    }
  }
}
```

---

## 8. Cache Invalidation Strategy

### 8.1 Cache Types

```typescript
type CacheLevel = 
  | 'session-level' // Cleared on new session
  | 'time-based' // Expires after TTL
  | 'event-based' // Invalidated on specific event
  | 'manual'; // Manually cleared

interface CacheEntry {
  key: string;
  value: any;
  ttl: number; // milliseconds
  level: CacheLevel;
  tags?: string[]; // For group invalidation
  expiresAt: number; // timestamp
}
```

### 8.2 Invalidation Patterns

```typescript
class CacheController {
  private cache = new Map<string, CacheEntry>();
  
  // Time-based invalidation
  set(key: string, value: any, ttl: number = 5 * 60 * 1000) {
    this.cache.set(key, {
      key,
      value,
      ttl,
      level: 'time-based',
      expiresAt: Date.now() + ttl
    });
    
    // Auto-clear after TTL
    setTimeout(() => this.delete(key), ttl);
  }
  
  get(key: string): any | undefined {
    const entry = this.cache.get(key);
    
    if (!entry) return undefined;
    if (Date.now() > entry.expiresAt) {
      this.delete(key);
      return undefined;
    }
    
    return entry.value;
  }
  
  // Tag-based invalidation
  invalidateByTag(tag: string) {
    for (const entry of this.cache.values()) {
      if (entry.tags?.includes(tag)) {
        this.cache.delete(entry.key);
      }
    }
  }
  
  // Event-based invalidation
  onEvent(eventType: string) {
    switch (eventType) {
      case 'message:sent':
        this.invalidateByTag('messageCount');
        this.invalidateByTag('recentMessages');
        break;
      case 'session:cleared':
        this.cache.clear();
        break;
    }
  }
}
```

---

## 9. Performance SLAs

### 9.1 Operation Latency Targets

| Operation | Latency Target | Threshold | Example |
|-----------|----------------|-----------|---------|
| **Read (single)** | <5ms | <10ms | Get persona by ID |
| **Read (range)** | <20ms | <50ms | Get last 100 messages |
| **Write (single)** | <10ms | <20ms | Create new message |
| **Write (batch)** | <100ms | <200ms | Batch insert 10 messages |
| **Delete (cascading)** | <50ms | <100ms | Delete session + messages |
| **Transaction (multi-store)** | <50ms | <100ms | Create session + first message |
| **Index query** | <15ms | <30ms | Query by userId |

### 9.2 Memory Footprint

```typescript
// Per entity (estimated)
const memoryFootprint = {
  persona: 2_500, // bytes
  session: 1_000,
  message: 2_000,
  cache: 4_000, // Higher due to computed data
};

// Total with 1000 messages
const totalMemory = (
  50 * memoryFootprint.persona + // 50 personas
  15 * memoryFootprint.session + // 15 sessions
  1000 * memoryFootprint.message + // 1000 messages
  20 * memoryFootprint.cache // 20 cache entries
);
// ≈ 2.3 MB in memory, ≈ 20MB in IndexedDB
```

---

## 10. Monitoring & Observability

### 10.1 Storage Metrics

```typescript
interface StorageMetrics {
  indexedDBSize: number; // bytes
  localStorageSize: number;
  messageCount: number;
  sessionCount: number;
  personaCount: number;
  cacheHitRate: number; // 0-1
  lastCleanupTime: string;
  quotaUsagePercent: number;
}

const logStorageMetrics = async () => {
  const metrics: StorageMetrics = {
    indexedDBSize: await quotaManager.getTotalUsed(),
    localStorageSize: getLocalStorageSize(),
    messageCount: await messageStore.count(),
    sessionCount: await sessionStore.count(),
    personaCount: await personaStore.count(),
    cacheHitRate: calculateCacheHitRate(),
    lastCleanupTime: new Date().toISOString(),
    quotaUsagePercent: await quotaManager.getUsagePercent(),
  };
  
  console.log('Storage Metrics:', metrics);
  // Send to analytics
};
```

### 10.2 Error Handling

```typescript
type StorageError = 
  | { type: 'quota-exceeded'; message: string }
  | { type: 'transaction-failed'; message: string }
  | { type: 'key-not-found'; message: string }
  | { type: 'corrupted-data'; message: string }
  | { type: 'version-mismatch'; message: string };

const handleStorageError = (error: StorageError) => {
  switch (error.type) {
    case 'quota-exceeded':
      // Trigger cleanup
      autoCleanup.cleanup();
      break;
    case 'transaction-failed':
      // Retry with backoff
      retryWithBackoff(failedOperation, 3);
      break;
    case 'corrupted-data':
      // Alert user, offer recovery
      showRecoveryDialog();
      break;
  }
};
```

---

## 11. Testing & Verification

### 11.1 Unit Tests

```typescript
describe('PersonaStore', () => {
  let db: IDBDatabase;
  let store: PersonaStore;
  
  beforeEach(async () => {
    db = await openDatabase();
    store = new PersonaStore(db);
  });
  
  it('should create and retrieve persona', async () => {
    const persona = { personaId: 'id1', userId: 'user1', ... };
    const created = await store.create(persona);
    const retrieved = await store.get(created);
    expect(retrieved).toEqual(expect.objectContaining(persona));
  });
  
  it('should handle concurrent writes', async () => {
    const promises = Array(10).fill(null).map((_, i) =>
      store.create({ personaId: `id${i}`, ... })
    );
    const results = await Promise.all(promises);
    expect(results).toHaveLength(10);
  });
});
```

---

## 12. Versioning & Evolution

### 12.1 Contract Evolution

| Version | Date | Changes | Migration |
|---------|------|---------|-----------|
| 1.0.0 | 2026-03-28 | Initial release | N/A |
| 1.1.0 | TBD | Add cache store | Backward compatible |
| 2.0.0 | TBD | Switch to SQLite | Major migration required |

