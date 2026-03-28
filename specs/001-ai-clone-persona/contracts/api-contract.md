# API Contract: Claude API Integration

**Version**: 1.0  
**Date**: 2026-03-28  
**Status**: Active  
**Provider**: Anthropic Claude API  
**Reference**: [research.md](../research.md), [data-model.md](../data-model.md)

---

## 1. Interface Definition

### 1.1 Persona-Driven Conversation Request

**Endpoint**: Claude API Messages Endpoint  
**Method**: POST  
**Base URL**: `https://api.anthropic.com/v1/messages`  
**Authentication**: Bearer token via `x-api-key` header

#### Request Format

```typescript
interface PersonaConversationRequest {
  model: string; // "claude-3-5-sonnet-20241022" (or latest stable version)
  max_tokens: number; // 1024-4096, default: 2048
  system: string | SystemPromptConfig[];
  messages: ConversationMessage[];
  temperature?: number; // 0.7-1.0, default: 0.8
  top_p?: number; // 0.9-1.0, default: 1.0
  top_k?: number; // Optional, for sampling
  cache_control?: {
    type: 'ephemeral';
  }; // Optional: prompt caching
}

interface SystemPromptConfig {
  type: 'text' | 'cache_control';
  text?: string;
  cache_control?: { type: 'ephemeral' };
}

interface ConversationMessage {
  role: 'user' | 'assistant';
  content: string | ContentBlock[];
}

interface ContentBlock {
  type: 'text' | 'image';
  text?: string;
  source?: {
    type: 'base64' | 'url';
    media_type?: string;
    data?: string;
    url?: string;
  };
}
```

#### System Prompt Structure

The system prompt must follow this structure for consistency:

```
あなたは{PERSONA_NAME}の分身です。以下の設定に基づいて対話してください:

【パーソナリティ】
- 名前: {NAME}
- 基本特性: {PERSONALITY_TRAITS}
- スピーチスタイル: {SPEECH_STYLE} (敬語/カジュアル/フォーマル)
- 経歴: {BACKGROUND}
- 専門分野: {EXPERTISE}

【対話ガイドライン】
1. 常に設定された性格を保ち、一貫性のある応答を心がける
2. ユーザーの質問には親友のような心温かい態度で応答する
3. 誤情報は絶対に提供しない
4. わからないことは正直に「わかりません」と答える
5. 不適切な質問には丁寧に断わる

セッションルール: {SESSION_RULES}
```

**System Prompt Constraints**:
- **Min Length**: 100 characters
- **Max Length**: 5000 characters
- **Required Sections**: パーソナリティ, 対話ガイドライン
- **Encoding**: UTF-8

### 1.2 Response Format

```typescript
interface PersonaConversationResponse {
  id: string; // Unique message ID
  type: 'message';
  role: 'assistant';
  content: ContentBlock[];
  model: string;
  stop_reason: 'end_turn' | 'max_tokens' | 'stop_sequence';
  stop_sequence?: string;
  usage: {
    input_tokens: number;
    output_tokens: number;
    cache_creation_input_tokens?: number;
    cache_read_input_tokens?: number;
  };
  timestamp: string; // ISO 8601

  // Custom fields for UI integration
  personaId: string;
  sessionId: string;
}

interface ContentBlock {
  type: 'text';
  text: string;
}
```

#### Response Example (Success)

```json
{
  "id": "msg_abc123def456",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "こんにちは！今日もお疲れ様でした。何かお手伝いできることはありますか？"
    }
  ],
  "model": "claude-3-5-sonnet-20241022",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 1542,
    "output_tokens": 48,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  },
  "timestamp": "2026-03-28T14:30:45Z",
  "personaId": "persona-uuid-12345",
  "sessionId": "session-uuid-67890"
}
```

---

## 2. Error Handling

### 2.1 Error Response Format

```typescript
interface APIErrorResponse {
  error: {
    type: string; // 'invalid_request_error', 'authentication_error', 'permission_error', 'not_found_error', 'rate_limit_error', 'api_error', 'timeout_error', 'overloaded_error'
    message: string;
    param?: string; // Parameter that caused the error
  };
}
```

### 2.2 Error Codes & Handling

| HTTP Code | Error Type | Message | Retry | Action | SLA Recovery |
|-----------|-----------|---------|-------|--------|--------------|
| 400 | `invalid_request_error` | Invalid request parameters | No | Log & display user-friendly message | N/A |
| 401 | `authentication_error` | Invalid API key or missing auth | No | Check API key config, alert admin | N/A |
| 403 | `permission_error` | Request not permitted (quota, model access) | No | Check account permissions | N/A |
| 404 | `not_found_error` | Model or resource not found | No | Verify model name/version | N/A |
| 429 | `rate_limit_error` | Rate limit exceeded (tokens/min, requests/min) | **Yes** | Exponential backoff: 1s, 2s, 4s, 8s | <5min |
| 500 | `api_error` | Internal server error | **Yes** | Exponential backoff: 2s, 4s, 8s | <30sec |
| 529 | `overloaded_error` | Service overloaded | **Yes** | Exponential backoff: 5s, 10s, 20s | <2min |
| 504 | `timeout_error` | Request timeout (>60s elapsed) | **Yes** | Exponential backoff: 3s, 6s, 12s | <10sec |

#### Error Response Examples

**Invalid Request (400)**:
```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "max_tokens must be at least 1",
    "param": "max_tokens"
  }
}
```

**Rate Limit (429)**:
```json
{
  "error": {
    "type": "rate_limit_error",
    "message": "Rate limit exceeded: 100 requests per minute"
  }
}
```

**Service Overload (529)**:
```json
{
  "error": {
    "type": "overloaded_error",
    "message": "Service currently overloaded. Please retry after 30 seconds."
  }
}
```

---

## 3. Retry Logic

### 3.1 Retry Policy

```typescript
interface RetryPolicy {
  maxRetries: number; // 3 attempts
  initialDelay: number; // 1000ms
  maxDelay: number; // 32000ms
  backoffFactor: number; // 2 (exponential)
  jitter: boolean; // true - add 0-10% random jitter
  retryableStatusCodes: number[]; // [429, 500, 503, 504]
  retryableErrorTypes: string[]; // ['rate_limit_error', 'api_error', 'timeout_error', 'overloaded_error']
}

// Default Retry Strategy
const defaultRetryPolicy: RetryPolicy = {
  maxRetries: 3,
  initialDelay: 1000,
  maxDelay: 32000,
  backoffFactor: 2,
  jitter: true,
  retryableStatusCodes: [429, 500, 503, 504],
  retryableErrorTypes: [
    'rate_limit_error',
    'api_error',
    'timeout_error',
    'overloaded_error'
  ]
};

// Backoff calculation
function calculateBackoffDelay(attemptNumber: number, policy: RetryPolicy): number {
  const exponentialDelay = policy.initialDelay * Math.pow(policy.backoffFactor, attemptNumber);
  const cappedDelay = Math.min(exponentialDelay, policy.maxDelay);
  const jitterAmount = policy.jitter ? cappedDelay * Math.random() * 0.1 : 0;
  return cappedDelay + jitterAmount;
}
```

### 3.2 Retry Sequence Example

```
Attempt 1: Immediate
Retry 1: Wait 1s + jitter (0-100ms) → 2nd request
Retry 2: Wait 2s + jitter (0-200ms) → 3rd request
Retry 3: Wait 4s + jitter (0-400ms) → 4th request
If all fail: Return error to client
```

### 3.3 Idempotency

All requests must include an idempotency key to prevent duplicate processing:

```typescript
interface RequestWithIdempotency extends PersonaConversationRequest {
  idempotency_key?: string; // UUID v4, unique per user per session
}

// Header
x-idempotency-key: "session-uuid-12345-msg-001"
```

---

## 4. Timeout Specifications

### 4.1 Timeout Configuration

```typescript
interface TimeoutConfig {
  connectionTimeout: number; // 5000ms (establish TCP connection)
  readTimeout: number; // 60000ms (time to first byte)
  maxRequestDuration: number; // 120000ms (total request lifecycle)
  streamingTimeout: number; // 300000ms (5min for long-running streams)
}

const defaultTimeouts: TimeoutConfig = {
  connectionTimeout: 5000,
  readTimeout: 60000,
  maxRequestDuration: 120000,
  streamingTimeout: 300000
};
```

### 4.2 Timeout Handling by Operation

| Operation | Timeout | Behavior on Timeout |
|-----------|---------|-------------------|
| Establish Connection | 5s | Retry or fallback |
| First Token Streaming | 60s | Retry with backoff |
| Full Response | 120s | Client timeout, attempt retry |
| Long Context (200K tokens) | 300s | Extended timeout, keep trying |

---

## 5. Rate Limiting

### 5.1 Rate Limit Constraints

According to Anthropic API documentation:

- **Request Rate**: 50,000 requests/minute (standard tier)
- **Token Rate**: 40,000,000 tokens/minute (standard tier)
- **Concurrency**: Up to 10 concurrent requests

### 5.2 Quota Management

```typescript
interface RateLimitMetrics {
  requestsRemaining: number;
  tokensRemaining: number;
  resetTime: string; // ISO 8601
  retryAfter?: number; // Milliseconds
}

// Tracking structure
interface QuotaTracker {
  userId: string;
  personaId: string;
  perioduart: string; // Minute or Hour
  requestCount: number;
  tokenCount: number;
  lastResetTime: string;
  warningThreshold: number; // 80% of limit
}
```

### 5.3 Client-Side Rate Limiting

- **Batch Messages**: Queue user messages and send in controlled batches
- **Per-User Throttling**: Track token usage per user across all personas
- **Graceful Degradation**: If approaching limits, queue requests or inform user

---

## 6. Request Examples

### 6.1 Complete Request Example: First Message

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 1024,
    "system": "あなたは太郎の分身です。...",
    "messages": [
      {
        "role": "user",
        "content": "今日は何か良いことがありましたか？"
      }
    ],
    "temperature": 0.8,
    "top_p": 1.0,
    "cache_control": {
      "type": "ephemeral"
    }
  }'
```

### 6.2 Streaming Request Example

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-3-5-sonnet-20241022",
    "max_tokens": 2048,
    "system": "あなたは太郎の分身です。...",
    "messages": [
      {
        "role": "user",
        "content": "3つの星の物語を作ってください"
      }
    ],
    "stream": true
  }'
```

### 6.3 Multi-Turn Conversation

```json
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 1024,
  "system": "あなたは太郎の分身です。基本特性: [親切, ユーモア好き, 論理的]...",
  "messages": [
    {
      "role": "user",
      "content": "おはよう！"
    },
    {
      "role": "assistant",
      "content": "おはよう！今日もいい天気だね。何か手伝えることがあれば、いつでも言ってね。"
    },
    {
      "role": "user",
      "content": "最近、どう？"
    }
  ],
  "temperature": 0.8
}
```

---

## 7. Performance SLAs

### 7.1 Latency Targets

| Metric | Target | Threshold | Monitoring |
|--------|--------|-----------|------------|
| **P50 (Median)** | 800ms | <1000ms | ✓ Track per persona |
| **P95 (95th percentile)** | 1500ms | <2000ms | ✓ Alert if exceeded |
| **P99 (99th percentile)** | 2500ms | <3500ms | ✓ Daily report |
| **Time to First Token** | 400ms | <600ms | ✓ Critical for UX |
| **Connection Time** | 100ms | <200ms | ✓ DNS + TCP |

### 7.2 Throughput Targets

- **Responses/sec**: 50 (default tier)
- **Tokens/sec**: 30,000+ (streaming)
- **Concurrent Users**: 10 simultaneous conversations
- **Monthly Volumes**: 1,000 users × 50 msgs/user = 50K msgs = ~7.5M tokens

### 7.3 Availability SLA

- **Availability Target**: 99.5% (monthly)
- **Planned Downtime**: <2 hours/month maintenance
- **Recovery Time Objective (RTO)**: <5 minutes
- **Recovery Point Objective (RPO)**: <1 minute

---

## 8. Versioning Strategy

### 8.1 Contract Versioning

```typescript
interface APIContractVersion {
  version: string; // semver: "1.0.0-beta" → "1.0.0" → "1.1.0" → "2.0.0"
  releaseDate: string; // ISO 8601
  deprecationDate?: string; // When version stops being supported
  supportedUntil: string; // ISO 8601
}

// Current contract
{
  version: "1.0.0",
  releaseDate: "2026-03-28",
  supportedUntil: "2027-03-28" // 1-year support window
}
```

### 8.2 Breaking Changes Policy

**Major Version (X.0.0)**: API structure or behavior change
- Example: Switching LLM provider, changing message format
- Migration Path: 90-day grace period with dual support
- Client Action Required: Yes - update integration code

**Minor Version (1.X.0)**: New optional fields or endpoints
- Example: New system prompt section, additional metadata
- Migration Path: Backward compatible, no action needed
- Client Action Required: No

**Patch Version (1.0.X)**: Bug fixes, improvements, error tuning
- Example: Fixing timeout calculation, improving error messages
- Migration Path: Automatic on next deployment
- Client Action Required: No

### 8.3 Evolution Examples

| Version | Change | Reason | Migration |
|---------|--------|--------|-----------|
| 1.0.0 | Initial release with Claude API | MVP launch | N/A |
| 1.1.0 | Add prompt caching support | Reduce latency, cost | Optional |
| 1.2.0 | Add image support in conversations | Feature request | Optional |
| 2.0.0 | Multi-LLM provider support | Need alternatives | Required |

---

## 9. Monitoring & Observability

### 9.1 Metrics to Track

```typescript
interface APIMetrics {
  request_count: number; // Per time period
  request_latency: Distribution; // ms (p50, p95, p99)
  error_rate: number; // % failed requests
  retry_rate: number; // % retried requests
  token_usage: { input: number; output: number };
  cache_hit_rate: number; // % of cache_read_input_tokens
  cost_per_request: number; // USD
  persona_relevance_score?: number; // TBD measurement
}
```

### 9.2 Logging Format

```json
{
  "timestamp": "2026-03-28T14:30:45.123Z",
  "level": "INFO",
  "request_id": "req-uuid-12345",
  "user_id": "user-uuid-789",
  "persona_id": "persona-uuid-456",
  "session_id": "session-uuid-123",
  "action": "persona_conversation",
  "input_tokens": 1542,
  "output_tokens": 48,
  "latency_ms": 842,
  "status": "success",
  "model": "claude-3-5-sonnet-20241022",
  "cache_hit": false
}
```

---

## 10. Security & Compliance

### 10.1 Data Handling

- **API Keys**: Store in environment variables, never commit to repo
- **Rate Limiting**: Use API key quotas, implement per-user caps
- **Timeout**: All requests must complete within 120 seconds
- **Retry**: Exponential backoff with jitter to prevent thundering herd

### 10.2 Conversation Privacy

- No logs of conversation content by default (Anthropic policy)
- Optional: Request deletion of specific conversations if needed
- User data in system prompt: Anonymize if possible

---

## 11. Debugging & Support

### 11.1 Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| 401 Unauthorized | Invalid/missing API key | Verify `x-api-key` header |
| 429 Rate Limit | Too many requests | Implement retry policy, batch requests |
| 60s timeout | Large context or slow response | Reduce max_tokens, optimize system prompt |
| Inconsistent persona | Poor system prompt | Use the template from section 1.2 |

### 11.2 Debugging Checklist

- [ ] API key is valid and has appropriate permissions
- [ ] System prompt is properly formatted and <5000 chars
- [ ] Request is under rate limits (check headers for remaining)
- [ ] Network connectivity is stable
- [ ] Timeout values are appropriate for payload size
- [ ] Retry logic is implemented for transient errors
- [ ] Idempotency key is unique per request
