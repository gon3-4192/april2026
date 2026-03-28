# Tasks: AI分身対話アプリ (AI Clone Persona Conversation App)

**Feature Branch**: `001-ai-clone-persona`  
**Date Generated**: 2026年3月28日  
**Tech Stack**: React 18, TypeScript, Zustand, TanStack Query, Anthropic Claude API  
**Target Platform**: Web (Chrome 120+, Firefox 121+, Safari 17+, Edge 120+)  
**MVP Scope**: Desktop Web - Single fixed persona, conversation persistence via IndexedDB/localStorage

---

## Document Reference

- **Specification**: [spec.md](./spec.md)
- **Implementation Plan**: [plan.md](./plan.md)
- **Data Model**: [data-model.md](./data-model.md)
- **Research & Decisions**: [research.md](./research.md)
- **API Contracts**: [contracts/api-contract.md](./contracts/api-contract.md)
- **Storage Contracts**: [contracts/storage-contract.md](./contracts/storage-contract.md)
- **UI Contracts**: [contracts/ui-contract.md](./contracts/ui-contract.md)

---

## Task Format

```
- [ ] [TaskID] [P?] [Story?] Description (file path)
```

- **[P]**: Task can run in parallel (independent files/no dependencies)
- **[Story]**: US1 (Conversation) or US2 (History) - omitted for Setup/Foundational/Polish phases
- **File path**: Exact location where task applies

---

## Phase 1: Setup & Project Initialization

**Purpose**: Create project structure, initialize dependencies, and establish development environment

**Phase Goal**: Complete basic React + TypeScript project with all required dependencies and folder structure ready

**Independent Test Criteria**:
- [ ] Project runs without errors: `npm run dev` launches dev server
- [ ] All dependencies installed: `npm list` shows all required packages
- [ ] Folder structure matches plan.md structure
- [ ] Environment configuration template created and documented
- [ ] TypeScript compiles without errors: `npm run build`

---

### Phase 1 Tasks

- [ ] T001 [P] Create React + TypeScript project with Vite using `npm create vite@latest ai-persona-app -- --template react-ts` in workspace root
- [ ] T002 [P] Initialize folder structure in `frontend/src/`: create `components/`, `hooks/`, `store/`, `types/`, `services/`, `utils/`, `tests/` directories
- [ ] T003 [P] Install core dependencies in `frontend/package.json`: zustand, @tanstack/react-query, @anthropic-ai/sdk, uuid, dotenv, typescript
- [ ] T004 [P] Install dev dependencies in `frontend/package.json`: @types/uuid, vitest, @testing-library/react, @testing-library/jest-dom, msw (for API mocking)
- [ ] T005 [P] Create `.env.example` template at `frontend/.env.example` with `VITE_ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxx` and detailed comments
- [ ] T006 [P] Create `.env.local` at `frontend/.env.local` (git-ignored) with actual API key for development
- [ ] T007 Create base TypeScript configuration at `frontend/tsconfig.json` with React 18, ES2020 target, jsx: react-jsx, strict mode enabled
- [ ] T008 Configure Vite build at `frontend/vite.config.ts`: define proxy for environment variables, configure React plugin, set build output
- [ ] T009 [P] Create placeholder components directory structure: `frontend/src/components/README.md` with component inventory plan
- [ ] T010 [P] Verify initial build: `cd frontend && npm run build` produces no errors, `dist/` directory created
- [ ] T011 Create `frontend/tests/setup.ts` with Vitest configuration, React Testing Library setup, MSW mock server initialization

**Checkpoint**: Project initialized, all dependencies installed, dev server runs successfully, ready for foundational infrastructure

---

## Phase 2: Foundational Infrastructure

**Purpose**: Build core services and state management that ALL user stories depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is COMPLETELY finished

**Phase Goal**: Establish API client, storage layer abstraction, base types, persona management, and error handling across the app

**Independent Test Criteria**:
- [ ] Claude API client can send requests and receive responses (test with mock API)
- [ ] IndexedDB schema created and accessible with fallback to localStorage
- [ ] Core TypeScript interfaces compile without errors
- [ ] Persona loaded from config on app initialization
- [ ] Error boundaries and logging system in place
- [ ] All foundation services unit tested (>80% coverage)

---

### Foundational Phase Tasks

- [ ] T012 [P] Create core TypeScript types at `frontend/src/types/index.ts` including Persona, Message, ConversationSession, Avatar interfaces from data-model.md
- [ ] T013 [P] Create validation schemas at `frontend/src/utils/validators.ts`: messageLength validation, sessionTitle validation, personaId validation following data-model.md constraints
- [ ] T014 [P] Create Anthropic service client at `frontend/src/services/anthropic.ts`: initialize client with API key, implement `sendMessage()` function using Claude Messages API with retry logic (3 retries with exponential backoff)
- [ ] T015 Create enhanced system prompt builder at `frontend/src/services/systemPromptBuilder.ts`: generate dynamic system prompt from Persona object with guidelines, tone, expertise sections per api-contract.md
- [ ] T016 [P] Create IndexedDB schema at `frontend/src/services/indexeddb-schema.ts`: define database, object stores (personas, sessions, messages), indexes for persona, sessionId, createdAt, isArchived per storage-contract.md
- [ ] T017 Create IndexedDB adapter at `frontend/src/services/indexeddb-adapter.ts`: implement CRUD operations for personas, sessions, messages with transaction support and quota monitoring per storage-contract.md
- [ ] T018 Create localStorage fallback adapter at `frontend/src/services/localStorage-adapter.ts`: implement backup storage for settings and small data (max 5MB per storage-contract.md) with serialization/deserialization
- [ ] T019 Create unified storage service at `frontend/src/services/storage.ts`: implement abstraction layer that tries IndexedDB first, falls back to localStorage on quota exceeded or unavailable, exports: savePerson(), getSessions(), saveMessage(), getMessages()
- [ ] T020 [P] Create Zustand persona store at `frontend/src/store/personaStore.ts`: state for current persona, loadPersona() action to load fixed persona from config, selectors for personaId, name, systemPrompt
- [ ] T021 Create Zustand session store at `frontend/src/store/sessionStore.ts`: state for current session (sessionId, createdAt, messageCount), actions: createSession(), selectSession(), clearSession(), with persistence via storage service
- [ ] T022 Create Zustand chat store at `frontend/src/store/chatStore.ts`: state for messages (array with messageId, role, content, createdAt, metadata), actions: addMessage(), updateMessage(), clearMessages(), selectors for message history, with optimistic updates support per ui-contract.md
- [ ] T023 [P] Create environment configuration handler at `frontend/src/config/env.ts`: validate VITE_ANTHROPIC_API_KEY on app init, throw error with instructions if missing, log warnings for development vs production
- [ ] T024 Create error handling service at `frontend/src/services/errorHandler.ts`: implement ApiError class with status codes, NetworkError class for offline scenarios, ContentFilterError for blocked responses, error logger for telemetry
- [ ] T025 Create logging/monitoring service at `frontend/src/services/logging.ts`: implement logApiCall() (latency, token usage, model), logStorageUsage() (bytes used, items count), logUserEvent() for analytics per success criteria SC-001 to SC-007
- [ ] T026 [P] Create React hooks: `frontend/src/hooks/useStorage.ts` - wrapper for storage service with error handling, caching, invalidation
- [ ] T027 [P] Create ErrorBoundary component at `frontend/src/components/ErrorBoundary.tsx` per React patterns, catches errors during render, event handling, async initialization, displays user-friendly error UI with retry button
- [ ] T028 Create mock persona fixture at `frontend/src/fixtures/mockPersona.ts`: export default fixed persona (name: "太郎", traits: ["親切", "ユーモア好き"], systemPrompt: <full prompt>) for testing and development
- [ ] T029 Create mock Claude API response factory at `frontend/src/fixtures/mockResponses.ts`: generate realistic Claude responses for testing, respects persona personality
- [ ] T030 [P] Create foundational unit tests at `frontend/tests/unit/validators.test.ts`: test message validation (empty, too long, special chars), session validation, persona validation with ≥80% coverage
- [ ] T031 Create unit tests for storage services at `frontend/tests/unit/storage.test.ts`: test IndexedDB CRUD, localStorage fallback, quota exceeded scenario, transaction rollback with ≥80% coverage
- [ ] T032 Create unit tests for Zustand stores at `frontend/tests/unit/stores.test.ts`: test actions (addMessage, createSession), selectors, persistence, reset functionality with ≥80% coverage
- [ ] T033 Create integration test for setup phase at `frontend/tests/integration/foundation-setup.test.ts`: verify app initializes → loads persona → storage available → error handler ready; validates SC-001 timing checkpoint at <2 min for full initialization

**Checkpoint**: Foundation complete - all base services, storage, state management, and error handling ready. User stories can now proceed in parallel. Ready for Phase 3 (US1) implementation.

---

## Phase 3: User Story 1 - Conversation with Fixed Persona (P1) 🎯 MVP

**Goal**: Enable users to send text messages and receive AI-driven responses from the fixed system-defined persona

**Independent Test Criteria**:
- [ ] User can input text and send message (empty validation applied)
- [ ] Message appears in conversation immediately (optimistic update)
- [ ] Claude API receives message with system prompt and returns response <4 seconds (SC-002)
- [ ] AI response displays in chat with proper formatting and attribution
- [ ] Loading state shows during API wait
- [ ] Error scenarios handled gracefully (network error, API error, content filter)
- [ ] Persona personality reflected in responses (SC-003: 85% consistency)
- [ ] All components work independently without US2 history features

---

### Contract Tests for User Story 1 (TDD - write these FIRST, let them FAIL)

- [ ] T034 [P] [US1] Create API contract test at `frontend/tests/contract/claude-api.test.ts`: mocks Claude endpoint, verifies request format (system prompt, messages array, model), validates response schema including roleId, timestamp, usage tokens
- [ ] T035 [P] [US1] Create storage contract test at `frontend/tests/contract/storage-persistence.test.ts`: verifies saveMessage() persists to storage, getMessage() retrieves correctly, transaction atomicity for multiple messages
- [ ] T036 [P] [US1] Create UI contract test at `frontend/tests/contract/chat-panel.test.ts`: mocks ChatPanel props per ui-contract.md, verifies onSendMessage callback invoked, validates message prop schema, renders without crashing

---

### Implementation for User Story 1

- [ ] T037 [P] [US1] Create Message type enhancements at `frontend/src/types/index.ts` (extend from Phase 2): add metadata.tokens, metadata.latencyMs, metadata.modelUsed fields for tracking per ui-contract.md
- [ ] T038 [P] [US1] Create useClaudeChat hook at `frontend/src/hooks/useClaudeChat.ts`: implements sendMessage() → validate → create optimistic message → call API → update store → return response; handles retries (SC-002 compliance: <4s response time), streaming support prep
- [ ] T039 [P] [US1] Create InputForm component at `frontend/src/components/InputForm.tsx`: text input field, send button, character counter (max 5000 chars), clear button, keyboard Enter-to-send, disabled state during API request, accessibility (aria-labels)
- [ ] T040 [P] [US1] Create MessageList component at `frontend/src/components/MessageList.tsx`: renders message array, alternating user/assistant styling, timestamps, message attribution (role badges), auto-scroll to bottom on new messages, virtual scrolling prep (react-window ready structure)
- [ ] T041 [P] [US1] Create Message component at `frontend/src/components/Message.tsx`: renders individual message, role-based styling (user: right-aligned blue, assistant: left-aligned with persona avatar), markdown rendering (nl2br), metadata display (token count, latency), edit/delete action stubs
- [ ] T042 [P] [US1] Create PersonaAvatar component at `frontend/src/components/PersonaAvatar.tsx`: displays persona emoji/avatar from data-model.md, shows name + description, personality traits list, speech style badge
- [ ] T043 [US1] Create LoadingIndicator component at `frontend/src/components/LoadingIndicator.tsx`: shows during API request, animated spinner or dots, displays "AI分身が考え中..." text, can be positioned inline or full-screen
- [ ] T044 [US1] Create ChatContainer component at `frontend/src/components/ChatContainer.tsx` (orchestrator): combines MessageList, InputForm, LoadingIndicator, PersonaAvatar; maintains scroll position during updates; manages isLoading, hasError states
- [ ] T045 [US1] Create session initialization at `frontend/src/App.tsx` (modify): initialize Zustand stores on mount, load persona from fixtures/mockPersona.ts, create new session on app load, pass stores/handlers to ChatContainer
- [ ] T046 [US1] Implement API response processing at `frontend/src/services/anthropic.ts` (enhance): add parseResponse() function to extract text from Claude response, add performance tracking (timestamp latency), add token counting from usage metadata, support for streaming responses (preparation for future)
- [ ] T047 [US1] Create hook for input validation at `frontend/src/hooks/useInputValidation.ts`: validateMessageContent() (not empty, <5000 chars, not only whitespace), formatBeforeSend() (trim, normalize line breaks)
- [ ] T048 [US1] Create message persistence hook at `frontend/src/hooks/useMessagePersistence.ts`: useEffect that saves messages to storage whenever chat store updates, handles quota exceeded gracefully, implements debouncing (500ms) to avoid excessive writes
- [ ] T049 [US1] Create error display component at `frontend/src/components/ErrorBanner.tsx`: shows API errors, network errors, content filter blocks, retry button, dismiss action, toast-style presentation
- [ ] T050 [US1] Create performance monitoring at `frontend/src/services/performanceMonitor.ts`: measure message send latency, API response time, rendering time; log via logging service for SC-002, SC-007 compliance verification
- [ ] T051 [US1] Create USe1 integration test at `frontend/tests/integration/user-story-1.test.ts`: end-to-end conversation flow (user sends message → API call → response displayed → persisted), verifies timing constraints (SC-002: <4s), validates persona consistency (SC-003)
- [ ] T052 [US1] Create edge case handling tests at `frontend/tests/integration/edge-cases-us1.test.ts`: empty input rejection, network timeout recovery, API error scenarios, content filter detection, concurrent message prevention during loading

- [ ] T053 Create manual QA checklist at `frontend/tests/qa-checklist-us1.md`: steps to verify UI/UX, persona consistency, loading states, error messages, browser compatibility (Chrome, Firefox, Safari)

**Checkpoint**: User Story 1 complete and independently testable. Users can have basic conversations with the AI persona. Ready for Phase 4 (US2) or can ship as MVP.

---

## Phase 4: User Story 2 - Conversation History (P2)

**Goal**: Persist conversations to IndexedDB, allow users to load/resume past sessions, view session list

**Independent Test Criteria**:
- [ ] Sessions automatically saved during conversation (SC-004: 100% persistence success)
- [ ] Session list displays all past sessions with titles, last message date, message count
- [ ] Clicking session loads it with full message history intact
- [ ] Resuming conversation includes previous context in API calls (conversation thread continuity)
- [ ] Can create new session from session list
- [ ] Can delete/archive old sessions
- [ ] Works independently - doesn't require US1 features (though builds on foundation)
- [ ] localStorage + IndexedDB quota strategy working per storage-contract.md

---

### Contract Tests for User Story 2 (TDD - write FIRST, let them FAIL)

- [ ] T054 [P] [US2] Create session storage contract test at `frontend/tests/contract/session-storage.test.ts`: verifies saveSession() creates record with sessionId, personaId, title, messageCount, lastMessageAt; verifies getSessions() returns chronologically sorted array; validates schema per data-model.md
- [ ] T055 [P] [US2] Create session UI contract test at `frontend/tests/contract/session-list.test.ts`: validates SessionList component props, onSelectSession callback, renders session items with title/date/count, loading state during fetch

---

### Implementation for User Story 2

- [ ] T056 [P] [US2] Create ConversationSession TypeScript type enhancements at `frontend/src/types/index.ts`: add properties (title, description, messageCount, lastMessageAt, isArchived, tags) per data-model.md
- [ ] T057 [P] [US2] Create session management service at `frontend/src/services/sessionManager.ts`: createSession(), getSessions(), selectSession(), updateSessionMetadata(), archiveSession(), deleteSession() - all with storage adapter integration
- [ ] T058 [US2] Create Zustand sessions store at `frontend/src/store/sessionsStore.ts`: state for sessions list (array of ConversationSession), currentSessionId, actions: loadSessionsList(), selectSession(), createNewSession(), archiveSession(); selectors: currentSession(), sessionList(), unreadCount()
- [ ] T059 [P] [US2] Create SessionItem component at `frontend/src/components/SessionItem.tsx`: displays session title (or "Untitled" + creation date), last message date, message count, select/active state styling, context menu (archive/delete actions)
- [ ] T060 [P] [US2] Create SessionList component at `frontend/src/components/SessionList.tsx`: renders list of SessionItem, sorted by lastMessageAt descending, search/filter by title, lazy load sessions from storage, virtualized scroll for many sessions (>100), "New Session" button
- [ ] T061 [P] [US2] Create SessionHeader component at `frontend/src/components/SessionHeader.tsx`: displays current session title (editable inline), message count, creation date, last activity date, rename action, session settings button
- [ ] T062 [US2] Create session persistence layer at `frontend/src/hooks/useSessionPersistence.ts`: hook that saves session metadata when currentSession changes, auto-saves on message add, implements debouncing
- [ ] T063 [US2] Create session context retrieval at `frontend/src/services/sessionContext.ts`: function getSessionContext() → retrieves last 10-20 messages from current session to prepend to API prompt for conversation continuity; respects max prompt tokens (Claude 200K limit)
- [ ] T064 [US2] Enhance Anthropic service at `frontend/src/services/anthropic.ts`: modify sendMessage() to accept sessionMessages param, inject recent context into Claude request for conversation threading
- [ ] T065 [US2] Create useSessionHistory hook at `frontend/src/hooks/useSessionHistory.ts`: loads messages for selected session from storage, handles large histories with pagination (100 messages at a time), loading state
- [ ] T066 [US2] Create AppLayout component at `frontend/src/components/AppLayout.tsx`: two-column layout with SessionList sidebar (25% width) and ChatContainer/ChatPanel (75% width), responsive collapse on small screens
- [ ] T067 [US2] Update App.tsx to use AppLayout: integrate session management store, load sessions on mount, pass selectedSession to ChatContainer, handle session switching UI/state transitions
- [ ] T068 [US2] Create session-level unit tests at `frontend/tests/unit/session-store.test.ts`: test createSession(), selectSession(), archiveSession() with mock storage, verify state updates; ≥80% coverage
- [ ] T069 [US2] Create session integration test at `frontend/tests/integration/user-story-2.test.ts`: full session lifecycle (create → send messages → switch session → resume → verify context) with >4 sessions, validates persistence (SC-004: 100% success), validates context retrieval
- [ ] T070 [US2] Create session edge cases test at `frontend/tests/integration/edge-cases-us2.test.ts`: session quota limits (50 sessions per storage-contract.md), storage quotas (20MB total), session with 1000 messages (max per plan.md), concurrent session access, delete during active session scenarios

**Checkpoint**: User Story 2 complete. Full conversation history with session management working. MVP scope shipped with both P1 and P2 user stories.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Performance optimization, browser compatibility, error resilience, documentation, and production readiness

**Phase Goal**: MVP ready for deployment with optimal performance, cross-browser support, and polished UX

**Independent Test Criteria**:
- [ ] Initial load <2 seconds on standard broadband (SC-007)
- [ ] App functions on Chrome 120+, Firefox 121+, Safari 17+, Edge 120+ (SC-005)
- [ ] Performance bottlenecks identified and optimized (API latency, rendering, storage)
- [ ] Error scenarios handled gracefully (offline, quota exceeded, API down)
- [ ] Lighthouse score >85 for Performance, Accessibility
- [ ] All documentation complete and tested
- [ ] Quickstart can be followed without issues

---

### Polish Phase Tasks

- [ ] T071 [P] Create performance optimization: implement React.memo() for MessageList, Message, SessionItem components to prevent unnecessary re-renders
- [ ] T072 [P] Create virtual scrolling implementation at `frontend/src/components/MessageList.tsx`: integrate react-window FixedSizeList for conversations >100 messages, improves rendering performance
- [ ] T073 [P] Create Tailwind CSS setup at `frontend/tailwind.config.ts`: configure design tokens (colors, spacing per persona theme), utility class overrides for dark mode support
- [ ] T074 [P] Create responsive design refactor at `frontend/src/components/AppLayout.tsx`: mobile breakpoints (max-width: 640px) collapse sidebar, adjust font sizes, ensure chat is usable on tablets
- [ ] T075 Create network resilience layer at `frontend/src/services/networkHandler.ts`: detect navigator.onLine changes, queue messages during offline, retry when back online, user notification
- [ ] T076 Create IndexedDB quota monitoring at `frontend/src/services/storageQuotaManager.ts`: monitor usage via navigator.storage.estimate(), warn at 80% quota, implement cleanup strategy (archive old sessions, compress old messages)
- [ ] T077 Create localStorage fallback trigger at `frontend/src/services/storage.ts` (enhance): implement automatic fallback when IndexedDB quota exceeded, log warning with user notification
- [ ] T078 Create browser compatibility layer at `frontend/src/utils/compatibility.ts`: detect features (IndexedDB, localStorage, BroadcastChannel), provide fallbacks, warn about unsupported browsers
- [ ] T079 [P] Create cross-browser test suite at `frontend/tests/cross-browser.md`: manual test steps for Chrome, Firefox, Safari, Edge (UI rendering, message sending, session switching, offline mode)
- [ ] T080 Create Lighthouse performance audit at `frontend/tests/performance-audit.md`: steps to run Lighthouse CI, performance thresholds (LCP <2s, FID <100ms, CLS <0.1)
- [ ] T081 Create dark mode component support at `frontend/src/hooks/useTheme.ts`: detect system preference via prefers-color-scheme, toggle between light/dark, persist to localStorage
- [ ] T082 [P] Create CSS module for messaging at `frontend/src/styles/chat.module.css`: message bubble styling (user vs assistant), message animations (fade-in), persona avatar styling
- [ ] T083 Create accessibility audit at `frontend/src/utils/a11y.ts`: verify ARIA labels on buttons, semantic HTML (button vs div), keyboard navigation (Tab through messages, Enter to send)
- [ ] T084 Create documentation updates at `frontend/README.md`: setup instructions from quickstart.md, architecture overview, development guide, deployment steps
- [ ] T085 Create deployment checklist at `frontend/DEPLOY.md`: pre-flight checks (API key set, env vars configured), build verification, testing steps, monitoring setup
- [ ] T086 Create success criteria verification script at `frontend/tests/verify-success-criteria.md`: manual tests for SC-001 through SC-007 (timing, browser compatibility, user testing, persistence, etc.)
- [ ] T087 [P] Run full test suite at `frontend/`: execute `npm test` - all tests pass (unit, integration, contract, cross-browser manual checklist)
- [ ] T088 Validate against quickstart.md at `frontend/quickstart/VERIFY.md`: follow quickstart steps fresh, verify 5-minute setup still works end-to-end, document any issues

- [ ] T089 Create GitHub Actions CI/CD workflow at `frontend/.github/workflows/test.yml`: run tests on push, build verification, performance benchmarks
- [ ] T090 Create production build at `frontend/`: run `npm run build`, verify dist/ outputs optimized bundle, all source maps generated

**Checkpoint**: Polish complete. App optimized for performance, tested across browsers, documented, ready for deployment and user testing (SC-006: 90% user success rate validation).

---

## Phase 6: Success Criteria Validation & Deployment

**Purpose**: Verify all success criteria met, prepare for deployment and user acceptance testing

**Phase Goal**: Confirm MVP meets all SC-001 through SC-007 requirements before release

---

### Success Criteria Tasks

- [ ] T091 [P] Create SC-001 timing test at `frontend/tests/sc-001-timing.md`: measure first response time from app load to first AI response displayed, target <2 min with fresh build on standard network, document baseline
- [ ] T092 [P] Create SC-002 latency monitoring at `frontend/tests/sc-002-latency.md`: measure P95 response latency from send to display, log 10+ test messages, target <4s per sc-002 spec, generate report
- [ ] T093 Create SC-003 consistency validation at `frontend/tests/sc-003-consistency.md`: solicit 5+ test responses from persona, manually evaluate for personality trait consistency (親切, ユーモア好き, 論理的), target 85%+ consistency per spec
- [ ] T094 Create SC-004 persistence test at `frontend/tests/sc-004-persistence.md`: create 50 sessions, 1000+ total messages, verify 100% retrieved after restart, validate no data loss
- [ ] T095 [P] Create SC-005 browser compatibility test at `frontend/tests/sc-005-browsers.md`: manual testing on Chrome 120+, Firefox 121+, Safari 17+, Edge 120+ (or CI with BrowserStack), all core features functional
- [ ] T096 Create SC-006 user testing at `frontend/tests/sc-006-user-testing.md`: recruit 10+ test users, complete defined tasks (send message, create session, resume conversation), target 90%+ success rate, collect feedback
- [ ] T097 [P] Create SC-007 load time test at `frontend/tests/sc-007-load-time.md`: measure time-to-interactive on standard broadband (throttled network), target <2s, document with real browser DevTools timeline
- [ ] T098 Create deployment readiness checklist at `frontend/RELEASE.md`: confirm all 7 success criteria met, code review complete, no console errors, security scan passed, ready for deployment

**Checkpoint**: All success criteria validated. MVP approved for deployment. Ready for production release.

---

## Dependencies & Execution Order

### Strict Phase Dependencies

```
Phase 1 (Setup)
    ↓
Phase 2 (Foundation) ← BLOCKING gate
    ↓
    ├─→ Phase 3 (US1) ─┐
    └─→ Phase 4 (US2) ─┤ Can run in parallel by 2 developers
                        ↓
                 Phase 5 (Polish) ← Depends on US1 & US2 complete
                        ↓
                 Phase 6 (Validation)
```

### User Story Dependencies

- **User Story 1** (Phase 3): Depends ONLY on Phase 2 (Foundational)
  - No dependencies on US2
  - Can be shipped independently as MVP
  - Covers SC-001, SC-002, SC-003, SC-005, SC-007

- **User Story 2** (Phase 4): Depends on Phase 2 + optionally US1 (but independently testable)
  - Can start in parallel with US1
  - Only requires Foundation phase
  - Covers SC-004
  - Extends SC-006 user testing scope

### Within-Phase Task Dependencies

**Phase 3 (US1)** Key dependencies:
- T038 (useClaudeChat) depends on T012 (types), T014 (API client), T015 (system prompt)
- T039-T042 (components) depend on T012 (types)
- T045 (App.tsx) depends on T038-T044 (all hooks and components)

**Phase 4 (US2)** Key dependencies:
- T063 (sessionContext) depends on T057 (sessionManager), T020 (sessionStore)
- T064 (enhance Anthropic) depends on T063 (sessionContext)
- T067 (App.tsx update) depends on T066 (AppLayout), T058 (sessionsStore)

---

## Parallel Execution Examples

### Scenario 1: Single Developer (Sequential)

```
T001-T011 (Setup)
    ↓
T012-T033 (Foundation weeks 1-2)
    ↓
T034-T053 (US1 week 3)
    ↓
T054-T070 (US2 week 4)
    ↓
T071-T090 (Polish week 5)
```

**Estimated timeline**: 4-5 weeks for complete MVP

---

### Scenario 2: Two Developers (Parallel)

```
Developer A: Setup + Foundation (weeks 1-2)
Developer B: [blocked until Foundation complete]

Week 2+ (Foundation complete):
Developer A: US1 (Conversation) - 3-4 days (T034-T053)
Developer B: US2 (History) - 3-4 days in parallel (T054-T070)

Both: Polish + Validation (week 5)
```

**Estimated timeline**: 3-4 weeks for complete MVP (parallel after Foundation)

---

### Scenario 3: Three Developers (Highly Parallel)

```
Developer A: Phase 1 Setup (1 day) + Phase 2 Foundations (3 days) = Days 1-4
Developer B: [blocked]
Developer C: [blocked]

Day 4+ (Foundation complete):
Developer A: US1 Components & Hooks (T037-T055)
Developer B: US2 Session Management (T056-T053)
Developer C: Polish & Testing Setup (T071-T080)

All: Validation & Refinement (week 5)
```

**Estimated timeline**: 2-3 weeks for complete MVP

---

## Task Checklist Summary

### By Phase

| Phase | Task Count | Est. Days (1 dev) | Est. Days (2 devs) |
|-------|-----------|------------------|--------------------|
| Phase 1: Setup | 11 tasks | 1-2 | 1 |
| Phase 2: Foundation | 22 tasks | 5-7 | 3-5 |
| Phase 3: US1 | 20 tasks | 4-5 | 3-4 |
| Phase 4: US2 | 17 tasks | 3-4 | 2-3 |
| Phase 5: Polish | 20 tasks | 3-4 | 2-3 |
| Phase 6: Validation | 8 tasks | 2-3 | 1-2 |
| **TOTAL** | **98 tasks** | **18-25 days** | **12-17 days** |

### By Category

| Category | Count |
|----------|-------|
| Setup & Infrastructure | 33 tasks (T001-T033) |
| US1 Implementation | 20 tasks (T034-T053) |
| US2 Implementation | 17 tasks (T054-T070) |
| Polish & Optimization | 20 tasks (T071-T090) |
| Validation & Deployment | 8 tasks (T091-T098) |

---

## Implementation Strategy

### MVP Scope (Recommended)

Ship with **Phase 3 (US1) only** after Phase 2:
- ✅ Users can converse with fixed AI persona
- ✅ Claude API integration working
- ✅ Basic UI with responsive design
- ✅ Performance meets SC-007, SC-002 targets
- ✅ Browser compatible (SC-005)
- ⏸️ Session history deferred to v1.1

**Estimated MVP delivery**: 2-3 weeks (one developer)

---

### v1.0 Full MVP (Recommended for 2+ devs)

Complete all phases 1-6:
- ✅ Full conversation with persistence
- ✅ Session history and resume capability
- ✅ Polish & optimization
- ✅ All success criteria validated
- ✅ Production-ready deployment

**Estimated v1.0 delivery**: 3-4 weeks (two developers in parallel)

---

## Key Success Metrics

- **Performance**: SC-001 (<2 min), SC-002 (<4s), SC-007 (<2s load)
- **Reliability**: SC-004 (100% persistence), SC-005 (cross-browser)
- **UX**: SC-006 (90% user success), SC-003 (85% consistency)

---

## Next Steps

1. **Review this tasks.md** with team and stakeholders
2. **Select MVP scope**: US1-only or full v1.0
3. **Assign tasks** to developers with dependency awareness
4. **Execute Phase 1** (Setup) as unblocking step
5. **Execute Phase 2** (Foundation) before branching to Phase 3/4
6. **Track progress** with task checkboxes
7. **Validate success criteria** before release
8. **Deploy and gather user feedback** for v1.1 roadmap

---

**Generated**: 2026-03-28  
**For**: AI分身対話アプリ (001-ai-clone-persona)  
**Branch**: `001-ai-clone-persona`  
**Format**: Speckit Task List (checkbox format, sequential IDs, phase organization)
