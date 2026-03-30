# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps + generate Prisma client + run migrations
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
npm run test         # Run Vitest test suite
npm run db:reset     # Wipe and re-migrate SQLite database
```

Run a single test file: `npx vitest run src/path/to/file.test.ts`

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates code that runs instantly in a sandboxed iframe — no files are ever written to disk.

### Request Flow

1. User types in chat → POST to `/api/chat` with messages + serialized virtual file system
2. Claude streams a response using tool calls (`str_replace_editor`, `file_manager`)
3. Tool calls are handled in `FileSystemContext` (`src/lib/contexts/`) to update in-memory state
4. `PreviewFrame` detects file changes → Babel transpiles JSX → iframe `srcdoc` is rebuilt
5. If authenticated, project state (messages + file system JSON) is saved to SQLite via Prisma

### Virtual File System

`src/lib/file-system.ts` — `VirtualFileSystem` is the core abstraction. It's an in-memory tree with no disk I/O. It supports full CRUD plus text-editor operations (`str_replace`, `insert`, `view`) that map directly to Claude's tool interface. The entire FS serializes to JSON for persistence and is passed back in each chat request so Claude always has current file state.

### Preview & Transpilation

`src/lib/transform/jsx-transformer.ts` drives the live preview:
- Babel (`@babel/standalone`) transpiles JSX on the fly in the browser
- Local files become blob URLs; third-party packages resolve via esm.sh import maps
- The output is injected as iframe `srcdoc` with Tailwind CDN included

### AI Integration

`src/lib/provider.ts` — Uses `@ai-sdk/anthropic` (Vercel AI SDK). Model is **claude-haiku-4-5**. If `ANTHROPIC_API_KEY` is absent, a `MockLanguageModel` is used automatically so the app runs without credentials.

`src/app/api/chat/route.ts` — Streaming endpoint. Injects the system prompt from `src/lib/prompts/generation.tsx`, provides two tools to Claude, and saves the project on completion.

**Every generated project must have `/App.jsx` as its entry point.** Generated components use Tailwind CSS and the `@/` alias for local imports.

### Authentication & Persistence

JWT sessions via `jose` (7-day expiry, httpOnly cookies). `src/lib/auth.ts` handles session lifecycle; `src/middleware.ts` guards protected routes.

Prisma + SQLite (`prisma/dev.db`). The database schema is defined in `prisma/schema.prisma` — reference it anytime you need to understand the structure of data stored in the database. Schema has two models:
- `User` — email/password (bcrypt)
- `Project` — stores `messages` and `data` (both JSON strings) plus optional `userId` (null for anonymous projects)

### State Management

Two React contexts in `src/lib/contexts/`:
- `FileSystemContext` — owns the `VirtualFileSystem` instance and exposes `handleToolCall()` which Claude's streaming tool results are routed through
- `ChatProvider` — wraps `@ai-sdk/react` `useChat`, manages message history and streaming state

### Path Alias

`@/` maps to `src/` (configured in `tsconfig.json` and Vitest config).

## Code Style

Use comments sparingly. Only comment complex code.

## Best practices


