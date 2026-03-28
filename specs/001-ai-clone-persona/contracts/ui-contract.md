# UI Component Contract: Core Interface Boundaries

**Version**: 1.0  
**Date**: 2026-03-28  
**Status**: Active  
**Framework**: React 18+ with TypeScript  
**Reference**: [data-model.md](../data-model.md), [api-contract.md](./api-contract.md)

---

## 1. Component Architecture Overview

### 1.1 Core Component Hierarchy

```
App
├── ChatContainer
│   ├── ChatPanel (main container)
│   │   ├── MessageList (scrollable conversation)
│   │   ├── InputForm (message input)
│   │   └── LoadingIndicator
│   ├── PersonaAvatar (sidebar)
│   │   ├── AvatarDisplay
│   │   └── PersonaInfo
│   └── ErrorBoundary
└── SettingsPanel (future)
```

---

## 2. Component Contracts

### 2.1 ChatPanel Component

**Purpose**: Main conversation container orchestrating message display and input

#### TypeScript Interface

```typescript
interface ChatPanelProps {
  // Data
  personaId: string; // UUID of active persona
  sessionId: string; // Current session UUID
  messages: Message[]; // Ordered conversation history
  persona: Persona; // Current persona info
  
  // State
  isLoading: boolean; // API request in flight
  hasError: boolean; // Error occurred
  errorMessage?: string; // Error text if present
  
  // Handlers
  onSendMessage: (content: string) => Promise<void>; // User sends message
  onRetry?: (messageId: string) => Promise<void>; // Retry failed message
  onDeleteMessage?: (messageId: string) => void; // Delete message from conversation
  onClearSession?: () => void; // Clear all messages in session
  onPersonaChange?: (personaId: string) => void; // Switch persona
  
  // Configuration
  maxMessageLength?: number; // Default: 5000 characters
  enableAutoScroll?: boolean; // Default: true
  enableMarkdown?: boolean; // Default: true
  theme?: 'light' | 'dark'; // Default: 'light'
}

interface ChatPanelState {
  scrollPosition: number;
  isAtBottom: boolean;
  selectedMessageId?: string;
  inputValue: string;
  conversationSummary?: string; // For long conversations
}

interface Message {
  messageId: string; // UUID
  sessionId: string;
  content: string;
  role: 'user' | 'assistant';
  createdAt: string; // ISO 8601
  editedAt?: string;
  isEdited: boolean;
  metadata?: {
    tokens?: { input: number; output: number };
    latencyMs?: number;
    modelUsed?: string;
  };
}
```

#### Rendered Structure

```tsx
<ChatPanel personaId={...} sessionId={...} messages={...} {...handlers}>
  <div className="chat-panel">
    <MessageList messages={messages} />
    <InputForm onSend={onSendMessage} />
    {isLoading && <LoadingIndicator />}
    {hasError && <ErrorBanner message={errorMessage} />}
  </div>
</ChatPanel>
```

#### Input Props Validation

```typescript
const validateChatPanelProps = (props: ChatPanelProps): ValidationError[] => {
  const errors: ValidationError[] = [];
  
  if (!props.personaId || !/^[0-9a-f-]{36}$/.test(props.personaId)) {
    errors.push({ field: 'personaId', message: 'Invalid UUID format' });
  }
  
  if (!Array.isArray(props.messages)) {
    errors.push({ field: 'messages', message: 'Messages must be an array' });
  }
  
  if (props.messages.length > 0) {
    props.messages.forEach((msg, idx) => {
      if (!msg.messageId || !msg.content || !msg.role) {
        errors.push({
          field: `messages[${idx}]`,
          message: 'Missing required fields: messageId, content, role'
        });
      }
    });
  }
  
  return errors;
};
```

#### Output Events/Callbacks

```typescript
// All callbacks are async to handle API requests
interface ChatPanelCallbacks {
  onSendMessage: async (content: string) => {
    // 1. Validate message length
    // 2. Create optimistic message (local preview)
    // 3. Call API
    // 4. Update message with response
    // 5. On error: show error state, enable retry
  };
  
  onRetry: async (messageId: string) => {
    // 1. Find failed message
    // 2. Set loading state
    // 3. Retry API call
    // 4. Update or replace message
  };
  
  onDeleteMessage: (messageId: string) => {
    // 1. Remove from local state
    // 2. Persist deletion to storage
    // 3. Update message count
  };
  
  onClearSession: () => {
    // 1. Clear all messages
    // 2. Reset scroll position
    // 3. Optional: Preserve persona context
    // 4. Persist to storage
  };
}

// Event emission pattern
type ChatPanelEvent = 
  | { type: 'messageLoaded'; payload: Message }
  | { type: 'messageError'; payload: { messageId: string; error: Error } }
  | { type: 'sessionCleared'; payload: void }
  | { type: 'personaChanged'; payload: string };
```

#### Error States

```typescript
type ChatPanelErrorState = 
  | { type: 'none' }
  | { type: 'networkError'; message: string; retryable: true }
  | { type: 'messageValidationError'; message: string; field: string }
  | { type: 'personaNotFound'; message: string; retryable: false }
  | { type: 'quotaExceeded'; message: string; retryable: false }
  | { type: 'apiTimeout'; message: string; retryable: true }
  | { type: 'unknownError'; message: string; retryable: false };

// Render error boundary
{hasError && (
  <ErrorBanner 
    error={errorState}
    onRetry={errorState.retryable ? () => onRetry() : undefined}
  />
)}
```

#### Accessibility Requirements (ARIA)

```tsx
<div 
  className="chat-panel"
  role="region"
  aria-label="Conversation with AI persona"
  aria-live="polite"
>
  <MessageList
    role="list"
    aria-label="Conversation messages"
  />
  <InputForm
    role="form"
    aria-label="Message input"
    aria-describedby="char-count-help"
  />
  <div id="char-count-help" className="sr-only">
    Maximum 5000 characters per message
  </div>
</div>
```

#### Performance SLA

- **Mount Time**: <100ms without messages
- **Render on New Message**: <50ms
- **Scroll Jank**: <16ms per frame (60fps)
- **Memory (100 messages)**: <5MB

---

### 2.2 MessageList Component

**Purpose**: Render scrollable conversation history with proper ordering and virtualization

#### TypeScript Interface

```typescript
interface MessageListProps {
  // Data
  messages: Message[]; // Pre-sorted by createdAt ascending
  currentUserId: string;
  personaId: string;
  
  // State
  isLoading: boolean;
  selectedMessageId?: string;
  
  // Handlers
  onSelectMessage?: (messageId: string) => void;
  onEditMessage?: (messageId: string, newContent: string) => Promise<void>;
  onDeleteMessage?: (messageId: string) => void;
  onRetryMessage?: (messageId: string) => Promise<void>;
  
  // Configuration
  enableMarkdown?: boolean;
  enableCopy?: boolean; // Copy message to clipboard
  enableEdit?: boolean; // Edit user messages
  virtualizeThreshold?: number; // Default: 50 messages
  itemHeight?: number; // Estimated px height for virtualization
  theme?: 'light' | 'dark';
}

interface MessageListState {
  scrollPosition: number;
  isAtBottom: boolean;
  editingMessageId?: string;
  contextMenuOpen?: string; // messageId with open context menu
}
```

#### Rendered Message Structure

```tsx
// Single message item
<div 
  className={`message message--${message.role}`}
  data-message-id={message.messageId}
  role="listitem"
  aria-label={`${message.role} message at ${message.createdAt}`}
>
  <div className="message__avatar">
    {message.role === 'user' ? <UserAvatar /> : <PersonaAvatar />}
  </div>
  
  <div className="message__content">
    <div className="message__text">
      {enableMarkdown 
        ? <ReactMarkdown>{message.content}</ReactMarkdown>
        : <p>{message.content}</p>
      }
    </div>
    
    <div className="message__meta">
      <time dateTime={message.createdAt}>
        {formatTime(message.createdAt)}
      </time>
      {message.isEdited && <span className="edited-badge">編集済み</span>}
    </div>
    
    <div className="message__actions" role="toolbar" aria-label="Message actions">
      <button onClick={() => copyMessage(message.content)} title="Copy">
        📋
      </button>
      {message.role === 'user' && enableEdit && (
        <button onClick={() => startEdit(message.messageId)} title="Edit">
          ✏️
        </button>
      )}
      <button onClick={() => deleteMessage(message.messageId)} title="Delete">
        🗑️
      </button>
    </div>
  </div>
</div>
```

#### Virtualization (Long Conversations)

```typescript
// When >50 messages, use windowing library (react-window)
interface VirtualizationConfig {
  threshold: number; // 50 messages before enabling
  overscanCount: number; // 5 items above/below viewport
  itemHeight: number; // Estimated 80px per message
  containerHeight: number; // Viewport height in pixels
}

const useVirtualization = (messages: Message[], config: VirtualizationConfig) => {
  // Returns: startIndex, endIndex, listHeight
  // Only render visible + overscan range
};
```

#### Keyboard Navigation

```typescript
const messageListKeyBindings = {
  'ArrowUp': () => selectPreviousMessage(),
  'ArrowDown': () => selectNextMessage(),
  'Enter': () => editSelectedMessage(),
  'Delete': () => deleteSelectedMessage(),
  'Ctrl+C': () => copySelectedMessage(),
  'Escape': () => clearSelection(),
};
```

#### Error States for Messages

```typescript
interface MessageErrorState {
  messageId: string;
  errorType: 'network' | 'timeout' | 'validation' | 'quota' | 'unknown';
  errorMessage: string;
  canRetry: boolean;
  failedAttempts: number;
}

// Render with retry button
{message.error && (
  <div className="message__error" role="alert">
    <span>{message.error.errorMessage}</span>
    {message.error.canRetry && (
      <button onClick={() => onRetryMessage(message.messageId)}>
        再試行
      </button>
    )}
  </div>
)}
```

#### Performance SLA

- **Virtual Scroll Init**: <50ms for 1000 messages
- **Scroll Performance**: 60fps without stuttering
- **Memory (1000 msgs)**: <20MB with virtualization

---

### 2.3 PersonaAvatar Component

**Purpose**: Display and manage persona's visual representation and metadata

#### TypeScript Interface

```typescript
interface PersonaAvatarProps {
  // Data
  persona: Persona;
  size?: 'small' | 'medium' | 'large'; // Default: 'medium'
  
  // State
  isActive: boolean; // Highlight if current persona
  isLoading?: boolean; // Show spinner while loading
  
  // Handlers
  onSelect?: (personaId: string) => void;
  onEdit?: (personaId: string) => void;
  
  // Configuration
  showLabel?: boolean; // Show persona name below avatar
  showTooltip?: boolean; // Show full info on hover
  clickable?: boolean; // Default: true
  editable?: boolean; // Show edit button
  
  theme?: 'light' | 'dark';
}

interface Avatar {
  type: 'emoji' | 'generated' | 'custom-url' | 'avatar-generator';
  value: string; // Emoji char, data URL, or generated identifier
  backgroundColor?: string; // Hex color for generated avatars
}

interface Persona {
  personaId: string;
  name: string;
  avatar: Avatar;
  personalityTraits: string[];
  speechStyle: 'polite' | 'casual' | 'formal';
  isActive: boolean;
  createdAt: string;
}
```

#### Rendered Structure

```tsx
<div 
  className={`persona-avatar persona-avatar--${size}`}
  role={clickable ? 'button' : 'img'}
  aria-label={`${persona.name}${isActive ? ' (active)' : ''}`}
  onClick={clickable ? () => onSelect(persona.personaId) : undefined}
  tabIndex={clickable ? 0 : -1}
  onKeyDown={(e) => clickable && e.key === 'Enter' && onSelect(persona.personaId)}
>
  {/* Avatar Display */}
  <div className="avatar__image" style={getAvatarStyle(persona.avatar)}>
    {isLoading && <Spinner />}
    {!isLoading && renderAvatarContent(persona.avatar)}
  </div>
  
  {/* Active Indicator */}
  {isActive && <div className="avatar__active-badge" aria-label="Active" />}
  
  {/* Label */}
  {showLabel && <p className="avatar__name">{persona.name}</p>}
  
  {/* Edit Button */}
  {editable && !isLoading && (
    <button 
      className="avatar__edit"
      onClick={(e) => {
        e.stopPropagation();
        onEdit(persona.personaId);
      }}
      aria-label={`Edit ${persona.name}`}
      title="Edit persona"
    >
      ✏️
    </button>
  )}
  
  {/* Tooltip */}
  {showTooltip && (
    <PersonaTooltip 
      persona={persona}
      visible={isHovering}
    />
  )}
</div>
```

#### Avatar Rendering Strategies

```typescript
const renderAvatarContent = (avatar: Avatar): React.ReactNode => {
  switch (avatar.type) {
    case 'emoji':
      return <span className="avatar-emoji">{avatar.value}</span>;
    
    case 'generated':
      return (
        <div 
          className="avatar-generated"
          style={{ backgroundColor: avatar.backgroundColor }}
        >
          {generateInitials(avatar.value)}
        </div>
      );
    
    case 'custom-url':
      return <img src={avatar.value} alt="persona avatar" />;
    
    case 'avatar-generator':
      return <GeneratedAvatarComponent identifier={avatar.value} />;
  }
};
```

#### Tooltip Component

```typescript
interface PersonaTooltipProps {
  persona: Persona;
  visible: boolean;
}

const PersonaTooltip: React.FC<PersonaTooltipProps> = ({ persona }) => (
  <div className="tooltip" role="tooltip">
    <p className="tooltip__name">{persona.name}</p>
    <p className="tooltip__style">
      {persona.speechStyle === 'polite' ? '敬語' 
       : persona.speechStyle === 'casual' ? 'カジュアル' 
       : 'フォーマル'}
    </p>
    <p className="tooltip__traits">
      {persona.personalityTraits.join(' • ')}
    </p>
  </div>
);
```

#### Accessibility Requirements

```tsx
<div
  className="persona-avatar"
  role="button"
  tabIndex={0}
  aria-pressed={isActive}
  aria-label={`${persona.name}, speech style: ${persona.speechStyle}`}
  aria-describedby={`traits-${persona.personaId}`}
>
  {/* ... */}
  <div id={`traits-${persona.personaId}`} className="sr-only">
    Traits: {persona.personalityTraits.join(', ')}
  </div>
</div>
```

#### States & Animations

```typescript
type AvatarState = 
  | 'idle'
  | 'loading'
  | 'active'
  | 'hover'
  | 'error';

// CSS animations
.persona-avatar--loading {
  animation: spin 1s linear infinite;
}

.persona-avatar--active {
  box-shadow: 0 0 10px rgba(var(--primary-rgb), 0.5);
  animation: pulse 2s ease-in-out infinite;
}

.persona-avatar--hover {
  transform: scale(1.05);
  transition: transform 200ms ease-out;
}
```

#### Performance SLA

- **Render**: <16ms (60fps)
- **Avatar Load**: <100ms
- **Tooltip Show**: <200ms delay

---

### 2.4 InputForm Component

**Purpose**: Capture user message input with validation, auto-complete, and affordances

#### TypeScript Interface

```typescript
interface InputFormProps {
  // Handlers
  onSubmit: (message: string) => Promise<void>;
  
  // State
  isLoading: boolean; // Disable while API request in flight
  isDisabled?: boolean;
  error?: string; // Validation error message
  
  // Configuration
  maxLength?: number; // Default: 5000
  minLength?: number; // Default: 1
  placeholder?: string;
  enableAutoComplete?: boolean; // Suggest previous messages
  enableMentions?: boolean; // @mention support for future
  enableRichText?: boolean; // Bold, italic, code
  theme?: 'light' | 'dark';
}

interface InputFormState {
  value: string;
  charCount: number;
  isFocused: boolean;
  isSubmitting: boolean;
  autoCompleteOptions?: string[]; // Recent messages
  selectedSuggestion?: number;
}
```

#### Rendered Structure

```tsx
<form 
  className="input-form"
  onSubmit={(e) => {
    e.preventDefault();
    validateAndSubmit();
  }}
  role="region"
  aria-label="Message input"
>
  {/* Text Input */}
  <textarea
    value={value}
    onChange={(e) => setValue(e.target.value)}
    onKeyDown={handleKeyDown}
    placeholder={placeholder}
    maxLength={maxLength}
    disabled={isLoading || isDisabled}
    aria-label="Message content"
    aria-describedby="char-count-help"
    aria-invalid={!!error}
    aria-errormessage={error ? 'input-error' : undefined}
    ref={inputRef}
    className="input-form__textarea"
    rows={Math.min(5, Math.ceil(value.length / 50))} // Auto-grow
  />
  
  {/* Character Count */}
  <div id="char-count-help" className="input-form__counter">
    <span>{charCount}</span> / <span>{maxLength}</span>
  </div>
  
  {/* Error Message */}
  {error && (
    <div 
      id="input-error" 
      className="input-form__error" 
      role="alert"
    >
      {error}
    </div>
  )}
  
  {/* Formatting Toolbar (if enabled) */}
  {enableRichText && (
    <div className="input-form__toolbar" role="toolbar">
      <button type="button" aria-label="Bold" onClick={() => applyFormat('**')}>
        <strong>B</strong>
      </button>
      <button type="button" aria-label="Italic" onClick={() => applyFormat('*')}>
        <em>I</em>
      </button>
      <button type="button" aria-label="Code" onClick={() => applyFormat('`')}>
        {'<>'}
      </button>
    </div>
  )}
  
  {/* Auto-complete Suggestions */}
  {enableAutoComplete && autoCompleteOptions.length > 0 && (
    <div className="input-form__autocomplete" role="listbox">
      {autoCompleteOptions.map((option, idx) => (
        <div
          key={idx}
          className={`autocomplete-item ${selectedSuggestion === idx ? 'selected' : ''}`}
          onClick={() => selectSuggestion(option)}
          role="option"
          aria-selected={selectedSuggestion === idx}
        >
          {option}
        </div>
      ))}
    </div>
  )}
  
  {/* Submit Button */}
  <button
    type="submit"
    disabled={isLoading || isDisabled || !value.trim()}
    className="input-form__submit"
    aria-label="Send message"
  >
    {isLoading ? <Spinner /> : '送信'}
  </button>
</form>
```

#### Validation Logic

```typescript
const validateInput = (value: string, config: InputFormProps): ValidationError | null => {
  if (!value.trim()) {
    return { field: 'value', message: 'Message cannot be empty' };
  }
  
  if (value.length < (config.minLength || 1)) {
    return { 
      field: 'value', 
      message: `Minimum ${config.minLength} characters required` 
    };
  }
  
  if (value.length > (config.maxLength || 5000)) {
    return { 
      field: 'value', 
      message: `Maximum ${config.maxLength} characters allowed` 
    };
  }
  
  // Check for spam patterns
  if (hasSpamPatterns(value)) {
    return { 
      field: 'value', 
      message: 'Message contains invalid patterns' 
    };
  }
  
  return null;
};
```

#### Keyboard Shortcuts

```typescript
const handleKeyDown = (e: React.KeyboardEvent) => {
  // Submit on Ctrl+Enter or Cmd+Enter
  if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
    e.preventDefault();
    onSubmit(value);
  }
  
  // Arrow keys navigate auto-complete
  if (autoCompleteOptions.length > 0) {
    if (e.key === 'ArrowUp') {
      e.preventDefault();
      selectPreviousSuggestion();
    }
    if (e.key === 'ArrowDown') {
      e.preventDefault();
      selectNextSuggestion();
    }
    if (e.key === 'Enter' && selectedSuggestion !== undefined) {
      e.preventDefault();
      selectSuggestion(autoCompleteOptions[selectedSuggestion]);
    }
  }
  
  // Escape clears auto-complete
  if (e.key === 'Escape') {
    setAutoCompleteOptions([]);
  }
};
```

#### Error States

```typescript
type InputValidationError = 
  | { type: 'empty'; message: string }
  | { type: 'tooLong'; message: string; charCount: number }
  | { type: 'tooShort'; message: string }
  | { type: 'invalidFormat'; message: string }
  | { type: 'spam'; message: string };

// Display as aria-invalid
{error && (
  <div className="input-form__error" role="alert" aria-live="polite">
    ⚠️ {error.message}
  </div>
)}
```

#### Performance SLA

- **Input Responsiveness**: <16ms (no lag)
- **Auto-complete Delay**: <100ms
- **Form Submit**: Immediate (1-2ms validation)

---

### 2.5 Loading & Error States (Shared)

#### Loading Indicator Component

```typescript
interface LoadingIndicatorProps {
  message?: string; // e.g., "AI thinking..."
  type?: 'spinner' | 'dots' | 'progress-bar';
  duration?: number; // For progress bar: 30000ms (30 sec timeout)
}

const LoadingIndicator: React.FC<LoadingIndicatorProps> = ({ 
  message = 'Now thinking...',
  type = 'dots'
}) => (
  <div className="loading-indicator" role="status" aria-live="polite">
    {type === 'dots' && (
      <div className="dots">
        <div className="dot dot-1"></div>
        <div className="dot dot-2"></div>
        <div className="dot dot-3"></div>
      </div>
    )}
    <p>{message}</p>
  </div>
);

// CSS animation
@keyframes dot-animation {
  0%, 20%, 50%, 80%, 100% { opacity: 0.3; }
  40% { opacity: 1; }
  60% { opacity: 0.5; }
}
```

#### Error Boundary Component

```typescript
interface ErrorBoundaryProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
  onError?: (error: Error) => void;
}

class ErrorBoundary extends React.Component<ErrorBoundaryProps, { hasError: boolean; error?: Error }> {
  state = { hasError: false };
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error) {
    this.props.onError?.(error);
    logErrorToService(error);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary" role="alert">
          <h2>Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => window.location.reload()}>
            Reload Page
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}
```

#### Error Banner Component

```typescript
interface ErrorBannerProps {
  error: ChatPanelErrorState;
  onRetry?: () => void;
  onDismiss?: () => void;
}

const ErrorBanner: React.FC<ErrorBannerProps> = ({ error, onRetry, onDismiss }) => (
  <div 
    className={`error-banner error-banner--${error.type}`}
    role="alert"
    aria-live="assertive"
  >
    <div className="error-banner__content">
      <span className="error-banner__icon">⚠️</span>
      <div className="error-banner__text">
        <p className="error-banner__title">
          {getErrorTitle(error.type)}
        </p>
        <p className="error-banner__message">
          {error.message}
        </p>
      </div>
    </div>
    
    <div className="error-banner__actions">
      {error.retryable && onRetry && (
        <button onClick={onRetry} className="error-banner__retry">
          再試行
        </button>
      )}
      {onDismiss && (
        <button onClick={onDismiss} className="error-banner__dismiss">
          ✕
        </button>
      )}
    </div>
  </div>
);
```

---

## 3. State Management Interface

### 3.1 State Shape

```typescript
interface AppState {
  // Core entities
  personas: Record<string, Persona>; // personaId -> Persona
  activePeronaId: string;
  sessions: Record<string, Session>; // sessionId -> Session
  activeSessionId: string;
  messages: Record<string, Message[]>; // sessionId -> Message[]
  
  // UI state
  ui: {
    isLoading: boolean;
    errorState: ChatPanelErrorState;
    lastFocusedInputId?: string;
    sidebarCollapsed: boolean;
    theme: 'light' | 'dark';
  };
  
  // Metadata
  lastSyncTime: string;
  unsyncedChanges: string[]; // Entity IDs with pending writes
}

interface Session {
  sessionId: string;
  userId: string;
  personaId: string;
  startTime: string;
  lastActivityTime: string;
  messageCount: number;
  summary?: string;
  isArchived: boolean;
}
```

### 3.2 Actions/Reducers

```typescript
type AppAction = 
  | { type: 'SEND_MESSAGE'; payload: string }
  | { type: 'RECEIVE_MESSAGE'; payload: Message }
  | { type: 'MESSAGE_ERROR'; payload: { messageId: string; error: Error } }
  | { type: 'SET_LOADING'; payload: boolean }
  | { type: 'CHANGE_PERSONA'; payload: string }
  | { type: 'CLEAR_SESSION'; payload: string }
  | { type: 'SET_ERROR'; payload: ChatPanelErrorState }
  | { type: 'DISMISS_ERROR'; payload: void };

const appReducer = (state: AppState, action: AppAction): AppState => {
  switch (action.type) {
    case 'SEND_MESSAGE':
      return { ...state, ui: { ...state.ui, isLoading: true } };
    
    case 'RECEIVE_MESSAGE':
      const sessionId = action.payload.sessionId;
      return {
        ...state,
        messages: {
          ...state.messages,
          [sessionId]: [...(state.messages[sessionId] || []), action.payload]
        },
        ui: { ...state.ui, isLoading: false }
      };
    
    // ... other cases
  }
};
```

---

## 4. Edge Cases & Error States

### 4.1 Empty States

```tsx
// No personas
<div className="empty-state" role="status">
  <p>No personas created yet</p>
  <button onClick={openCreatePersonaModal}>Create New Persona</button>
</div>

// No messages in session
<div className="empty-state" role="status">
  <p>Start a conversation with {persona.name}</p>
  <p className="empty-state__hint">
    Try: "こんにちは" or "何か手伝ってくれませんか？"
  </p>
</div>
```

### 4.2 Long Conversations

- Enable virtualization after 50+ messages
- Show "Load earlier messages" button at top
- Implement lazy-loading of message history
- Maintain scroll position on load

### 4.3 Network Failures

```tsx
{error.type === 'networkError' && (
  <div role="alert">
    <p>Network connection lost. Retrying in 5 seconds...</p>
    <button onClick={() => onRetry()}>Retry Now</button>
  </div>
)}
```

### 4.4 Very Long Messages

- Truncate display to 3 lines + "Read more" button
- Show full message in modal on click
- Preserve word breaks and formatting

---

## 5. Accessibility (WCAG 2.1 AA)

### 5.1 Color Contrast

- All text: ≥4.5:1 contrast ratio
- Interactive elements: ≥3:1 contrast ratio
- Distinguish by more than color (icons + labels)

### 5.2 Keyboard Navigation

```
Tab: Focus next element
Shift+Tab: Focus previous element
Enter: Activate button
Space: Toggle checkbox
Arrow Up/Down: Navigate lists
Escape: Close modals/dropdowns
```

### 5.3 Screen Reader Support

- All images have `alt` text
- Form fields have associated `<label>` elements
- Landmarks: `<nav>`, `<main>`, `<form>`
- Live regions: `aria-live="polite"` for updates
- Status messages: `role="status"` or `role="alert"`
- Skip links: "Skip to main content"

### 5.4 Focus Management

```typescript
// On error: focus error message
errorRef.current?.focus();
// Announce to screen readers
errorRef.current?.setAttribute('aria-live', 'polite');

// On modal close: return focus to trigger button
closeButtonRef.current?.focus();
```

---

## 6. Performance Monitoring

### 6.1 Core Web Vitals

```typescript
interface ComponentMetrics {
  LCP: number; // Largest Contentful Paint (target: <2.5s)
  FID: number; // First Input Delay (target: <100ms)
  CLS: number; // Cumulative Layout Shift (target: <0.1)
  TimeToInteractive: number; // Target: <3.8s
}

// Report metrics
export const reportWebVitals = (metrics: ComponentMetrics) => {
  console.log('LCP:', metrics.LCP);
  // Send to analytics
};
```

### 6.2 Component Profiling

```typescript
const ProfiledChatPanel = React.memo(
  ChatPanel,
  (prevProps, nextProps) => {
    // Custom memo comparison
    return (
      prevProps.messages.length === nextProps.messages.length &&
      prevProps.persona.personaId === nextProps.persona.personaId
    );
  }
);
```

---

## 7. Versioning & Evolution

### 7.1 Component Versioning

```typescript
interface ComponentVersion {
  major: number; // Breaking prop changes
  minor: number; // New optional props
  patch: number; // Bug fixes
}

// v1.0.0: Initial release
// v1.1.0: Add enableAutoComplete, enableRichText props
// v1.2.0: Add virtualization support
// v2.0.0: Change callback signatures (breaking)
```

### 7.2 Deprecation Path

```typescript
// v1.5.0: Deprecate onDeleteMessage in favor of onDeleteMessages (plural)
const ChatPanel = (props: ChatPanelProps) => {
  React.useEffect(() => {
    if (props.onDeleteMessage) {
      console.warn('[ChatPanel] onDeleteMessage is deprecated. Use onDeleteMessages instead.');
    }
  }, [props.onDeleteMessage]);
};

// v2.0.0: Remove onDeleteMessage entirely
```

---

## 8. Integration Examples

### 8.1 Complete Component Usage

```typescript
import { ChatPanel, PersonaAvatar, InputForm, MessageList } from '@app/components';
import { useChatState } from '@app/hooks';

export const App: React.FC = () => {
  const {
    persona,
    messages,
    isLoading,
    error,
    sendMessage,
    retryMessage,
    deleteMessage,
    clearSession,
    changePer sona,
  } = useChatState();
  
  return (
    <div className="app">
      <aside className="sidebar">
        <PersonaAvatar
          persona={persona}
          isActive={true}
          showLabel
          showTooltip
          editable
          onSelect={changePerson}
        />
      </aside>
      
      <main className="main-content">
        <ChatPanel
          personaId={persona.personaId}
          sessionId={activSessionId}
          messages={messages}
          persona={persona}
          isLoading={isLoading}
          hasError={!!error}
          errorMessage={error?.message}
          onSendMessage={sendMessage}
          onRetry={retryMessage}
          onDeleteMessage={deleteMessage}
          onClearSession={clearSession}
          onPersonaChange={changePerson}
          enableAutoScroll
          enableMarkdown
        />
      </main>
    </div>
  );
};
```

### 8.2 Hook-based State Management

```typescript
interface useChatStatereturn {
  persona: Persona;
  messages: Message[];
  isLoading: boolean;
  error: ChatPanelErrorState | null;
  sendMessage: (content: string) => Promise<void>;
  retryMessage: (messageId: string) => Promise<void>;
  deleteMessage: (messageId: string) => void;
  clearSession: () => void;
  changePersona: (personaId: string) => void;
}

const useChatState = (): useChatStateReturn => {
  const [state, dispatch] = useReducer(appReducer, initialState);
  
  const sendMessage = useCallback(async (content: string) => {
    // Validation
    if (!content.trim()) return;
    
    // Optimistic update
    dispatch({
      type: 'SEND_MESSAGE',
      payload: content
    });
    
    // Call API
    try {
      const response = await apiClient.sendMessage(/*...*/);
      dispatch({ type: 'RECEIVE_MESSAGE', payload: response });
    } catch (err) {
      dispatch({ type: 'MESSAGE_ERROR', payload: { messageId: '...', error: err } });
    }
  }, []);
  
  return {
    persona: state.personas[state.activePersonaId],
    messages: state.messages[state.activeSessionId] || [],
    isLoading: state.ui.isLoading,
    error: state.ui.errorState,
    sendMessage,
    // ... other handlers
  };
};
```

