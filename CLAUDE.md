# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Run all tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Lint
npm run lint

# Reset database
npm run db:reset
```

## Architecture

UIGen is a Next.js 15 App Router application that lets users generate React components via AI chat with live preview.

### Core Concepts

**Virtual File System** — All generated files exist only in memory (`src/lib/file-system.ts`). The `VirtualFileSystem` class stores files in a Map and is serialized to JSON for database persistence. There is no disk I/O for user-generated code.

**Three-Panel Layout** — The main UI (`src/app/main-content.tsx`) has: Chat (left) | Preview iframe / Code editor (right). State is managed via React contexts.

**AI Tool Calling** — The chat API (`src/app/api/chat/route.ts`) uses Vercel AI SDK with Anthropic Claude. The AI has two tools: `str_replace` (edit file content) and `file_manager` (create/rename/delete files). The system prompt (`src/lib/prompts/generation.tsx`) instructs the model to generate Tailwind-styled React components.

**Live Preview** — `src/components/preview/PreviewFrame.tsx` renders generated components in a sandboxed iframe using Babel standalone for JSX transpilation and an import map for module resolution.

### Data Flow

1. User sends chat message → POST `/api/chat` with current file system state
2. AI streams response, calling file tools to create/modify virtual files
3. File changes propagate via `FileSystemContext` → Preview iframe re-renders
4. For authenticated users, project state (messages + file system) is persisted to SQLite via Prisma

### Key Files

| Path | Purpose |
|------|---------|
| `src/lib/file-system.ts` | VirtualFileSystem class |
| `src/lib/contexts/file-system-context.tsx` | Global file system state |
| `src/lib/contexts/chat-context.tsx` | Chat message state |
| `src/lib/provider.ts` | Anthropic model setup; falls back to MockLanguageModel if no `ANTHROPIC_API_KEY` |
| `src/lib/transform/jsx-transformer.ts` | Transforms JSX for iframe execution |
| `src/lib/tools/str-replace.ts` | AI tool: string replace in files |
| `src/lib/tools/file-manager.ts` | AI tool: file CRUD operations |
| `src/actions/index.ts` | Server actions for auth (sign up/in/out) |
| `src/lib/auth.ts` | JWT session management (7-day, HTTP-only cookie) |

### Database

Prisma with SQLite. Two models:
- `User`: email + bcrypt password
- `Project`: name, optional userId (null = anonymous), messages (JSON), data (JSON = serialized VirtualFileSystem)

### Environment

`ANTHROPIC_API_KEY` in `.env` — optional. Without it, the app uses a mock model that returns static code instead of calling the real API.
