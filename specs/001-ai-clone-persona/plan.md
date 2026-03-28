# Implementation Plan: AI分身対話アプリ

**Branch**: `001-ai-clone-persona` | **Date**: 2026年3月28日 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-ai-clone-persona/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Webベースの個人用AI分身対話アプリケーション。ユーザーが自身の分身を作成し、設定した性格に基づいてAIが会話に応じるシステム。Anthropic Claude APIを使用して日本語の自然な応答を生成し、React + Zustand + TanStack Queryで状態管理を実装。localStorage + IndexedDBのハイブリッド戦略で会話履歴を永続化。初期読み込み2秒以内、AI応答4秒以内の性能要件を満たす。

## Technical Context

**Language/Version**: JavaScript/TypeScript (ES2020+), React 18+, Node.js 18+  
**Primary Dependencies**: React 18, Zustand (state), TanStack Query (async), Anthropic SDK (@anthropic-ai/sdk), TypeScript, Vitest  
**Storage**: localStorage (fast tier) + IndexedDB (persistence tier)  
**Testing**: Vitest, React Testing Library, MSW (API mocking)  
**Target Platform**: Web (Chrome 120+, Firefox 121+, Safari 17+, Edge 120+)
**Project Type**: Single Page Application (SPA) - Web Frontend (no backend for MVP)  
**Performance Goals**: Initial load <2s, AI response time <4s (P95: 1500ms), time-to-first-token <400ms  
**Constraints**: P95 latency 1500ms, inappropriate content filtering enforced, multi-tab sync using BroadcastChannel, localStorage quota <5MB per session  
**Scale/Scope**: MVP scope - single persona per deployment, up to 1000 messages per session, conversation history persistence across browser sessions

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Status**: N/A - Project constitution not yet formalized. This feature serves as foundation for establishing project constitution.
**Assumptions**: 
- No breaking architectural decisions required
- Technology choices align with Web+React best practices
- Data persistence via browser-native APIs (localStorage/IndexedDB) is acceptable
- Single-page application pattern supported without backend framework requirement

## Project Structure

### Documentation (this feature)

```text
specs/001-ai-clone-persona/
├── spec.md              # Feature specification & requirements
├── plan.md              # This file (implementation plan)
├── research.md          # Phase 0: Technology research & decisions
├── data-model.md        # Phase 1: Entity definitions & storage strategy
├── quickstart.md        # Phase 1: Developer quickstart guide
├── contracts/           # Phase 1: Interface contracts
│   ├── api-contract.md         # Claude API integration contract
│   ├── ui-contract.md          # React component contracts
│   └── storage-contract.md     # localStorage/IndexedDB contracts
├── checklists/
│   └── requirements.md   # Acceptance criteria checklist
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
frontend/                       # React SPA frontend
├── src/
│   ├── components/             # React components
│   │   ├── ChatPanel.tsx       # Main chat interface
│   │   ├── MessageList.tsx     # Scrollable message history
│   │   ├── PersonaAvatar.tsx   # Persona visual representation
│   │   ├── InputForm.tsx       # User message input
│   │   └── LoadingState.tsx    # Loading/error indicators
│   ├── hooks/                  # Custom React hooks
│   │   ├── useClaudeChat.ts    # Claude API integration
│   │   ├── useStorage.ts       # Storage abstraction
│   │   └── usePersona.ts       # Persona state management
│   ├── store/                  # State management (Zustand)
│   │   ├── personaStore.ts     # Persona state
│   │   └── chatStore.ts        # Chat/session state
│   ├── services/               # Business logic
│   │   ├── anthropic.ts        # Claude API client
│   │   ├── storage.ts          # localStorage + IndexedDB adapter
│   │   └── content-filter.ts   # Content validation
│   ├── types/                  # TypeScript types (from data-model.md)
│   │   └── index.ts
│   ├── utils/                  # Utilities
│   │   ├── format.ts           # Text formatting
│   │   └── validation.ts       # Input validation
│   ├── App.tsx                 # Root component
│   └── main.tsx                # Entry point
├── public/                     # Static assets
├── tests/
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── contract/               # Contract tests (API, Storage)
├── vite.config.ts              # Vite build config
├── tsconfig.json               # TypeScript config
├── vitest.config.ts            # Test runner config
├── .env.example                # Environment template
└── package.json                # Dependencies

env/
├── .env.development            # Dev environment
├── .env.production             # Production environment
└── .env.test                   # Test environment
```

**Structure Decision**: Single-project web frontend (Vite + React + TypeScript) located in `frontend/` subdirectory. No backend required for MVP - all API integration calls to Claude go directly from browser. Storage layer abstracts localStorage + IndexedDB implementation. Tests organized by type (unit/integration/contract) following testing contract definitions.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

**No complexity justifications required**: Architecture aligns with standard web SPA patterns. No violations identified in initial design phase.

---

## Next Steps

### Phase 2: Task Generation
Generate actionable implementation tasks using `/speckit.tasks`:
- Breaks down Feature Specification → User Stories → Technical Tasks
- Creates dependency-ordered task list with effort estimates
- Maps tasks to design artifacts (research.md, data-model.md, contracts/)

### Implementation Context
- **Research**: See [research.md](./research.md) for technology rationale
- **Data Model**: See [data-model.md](./data-model.md) for entity schemas
- **Getting Started**: See [quickstart.md](./quickstart.md) for 5-minute setup guide
- **API Contracts**: See [contracts/](./contracts/) for integration specifications
