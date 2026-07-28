<!--
  @license
  Copyright 2026 Google LLC
  SPDX-License-Identifier: Apache-2.0
-->

# CLAUDE.md — chrome-devtools-mcp

AI assistant guide for working in this repository.

## Project Overview

`chrome-devtools-mcp` is an MCP (Model Context Protocol) server that lets AI coding agents (Claude, Gemini, Copilot, etc.) control and inspect a live Chrome browser. It wraps Puppeteer and Chrome DevTools Protocol (CDP) to expose browser automation, debugging, performance analysis, and accessibility tooling as MCP tools.

- **Version**: 0.20.3  
- **License**: Apache-2.0 (Google LLC)  
- **Node requirement**: `^20.19.0 || ^22.12.0 || >=23`  
- **Module system**: ES Modules (`"type": "module"`)

---

## Repository Structure

```
chrome-devtools-mcp/
├── src/                        # TypeScript source (~66 files)
│   ├── bin/                    # CLI entry points & argument parsing
│   ├── tools/                  # MCP tool implementations (18 files)
│   │   ├── console.ts
│   │   ├── emulation.ts
│   │   ├── extensions.ts
│   │   ├── input.ts
│   │   ├── lighthouse.ts
│   │   ├── memory.ts
│   │   ├── network.ts
│   │   ├── pages.ts
│   │   ├── performance.ts
│   │   ├── screenshot.ts
│   │   ├── script.ts
│   │   ├── snapshot.ts
│   │   ├── screencast.ts
│   │   ├── slim/               # Lightweight 3-tool subset
│   │   ├── categories.ts       # ToolCategory enum
│   │   ├── tools.ts            # Aggregates all tools
│   │   └── ToolDefinition.ts   # Core interfaces and defineTool helpers
│   ├── formatters/             # Output formatters for console, network, snapshots
│   ├── telemetry/              # Usage statistics (Google Clearcut)
│   ├── trace-processing/       # Performance trace analysis & insights
│   ├── utils/                  # Shared utilities
│   ├── daemon/                 # Background process support
│   ├── third_party/            # DevTools frontend bindings (re-exports)
│   ├── McpContext.ts           # Central context: browser, pages, DevTools universes
│   ├── McpPage.ts              # Puppeteer page wrapper with AX/element helpers
│   ├── McpResponse.ts          # Response builder (standard mode)
│   ├── SlimMcpResponse.ts      # Response builder (slim mode)
│   ├── browser.ts              # Browser lifecycle: launch, connect, profile management
│   ├── PageCollector.ts        # Per-page console/network/issue collection
│   ├── DevtoolsUtils.ts        # DevTools "universe" initialization per page
│   ├── DevToolsConnectionAdapter.ts  # Wraps Puppeteer for CDP communication
│   ├── index.ts                # createMcpServer() — server entry point
│   ├── types.ts                # Shared TypeScript types
│   └── version.ts              # VERSION constant
├── tests/                      # Test suite (~38 test files)
│   ├── tools/                  # Per-tool unit tests
│   ├── formatters/
│   ├── e2e/                    # End-to-end integration tests
│   ├── telemetry/
│   └── trace-processing/
├── skills/                     # Claude Code AI debugging skill definitions
│   ├── chrome-devtools/
│   ├── chrome-devtools-cli/
│   ├── a11y-debugging/
│   ├── debug-optimize-lcp/
│   ├── memory-leak-debugging/
│   └── troubleshooting/
├── docs/                       # Handwritten and auto-generated docs
│   ├── tool-reference.md       # AUTO-GENERATED — do not edit manually
│   ├── slim-tool-reference.md  # AUTO-GENERATED
│   ├── cli.md                  # AUTO-GENERATED
│   ├── design-principles.md
│   ├── troubleshooting.md
│   └── debugging-android.md
├── scripts/                    # Build and utility scripts
│   ├── generate-docs.ts        # Generates docs/tool-reference.md
│   ├── generate-cli.ts         # Generates docs/cli.md
│   ├── test.mjs                # Test runner wrapper
│   └── eslint_rules/           # Custom ESLint rules (e.g., license header check)
├── .mcp.json                   # MCP server config for local dev
├── server.json                 # MCP registry metadata
├── tsconfig.json
├── eslint.config.mjs
├── rollup.config.mjs
├── .prettierrc.cjs
├── .nvmrc                      # Node 20
├── README.md
├── CONTRIBUTING.md
└── CHANGELOG.md
```

---

## Development Commands

```bash
npm ci                  # Install dependencies
npm run build           # TypeScript compilation → build/
npm run bundle          # Full production build: clean + tsc + rollup + licenses
npm test                # Build then run all tests
npm run format          # ESLint + Prettier (auto-fix)
npm run docs:generate   # Regenerate docs/tool-reference.md and docs/slim-tool-reference.md
npm run gen             # Full regeneration: build + docs + cli + format
npm start               # Build and run the MCP server
npm run start-debug     # Build and run with debug logging enabled
```

### Running specific tests

Tests use Node's built-in test runner directly. The wrapper at `scripts/test.mjs` handles Chrome installation and concurrency:

```bash
# Run all tests (via npm)
npm test

# Run a specific test file
node --test build/tests/tools/pages.test.js
```

---

## Key Architectural Concepts

### Tool Definition Pattern

Every MCP tool is defined using `defineTool` or `definePageTool` from `src/tools/ToolDefinition.ts`:

```typescript
export const myTool = defineTool({
  name: 'tool_name',
  description: 'What this tool does',
  annotations: {
    title: 'Human-readable title',
    category: ToolCategory.Navigation,
    readOnlyHint: false,   // true if tool doesn't mutate state
    conditions: ['optional conditional availability notes'],
  },
  schema: {
    // Zod schema for input parameters
    url: zod.string().describe('...'),
    pageId: zod.number().optional().describe('...'),
  },
  handler: async (request, response, context) => {
    // implementation
  },
});
```

- `defineTool` — for tools that act on `context` (global operations)
- `definePageTool` — for tools that act on a specific page; receives `request.page`
- Tools that accept CLI arguments use factory form: `defineTool((args) => ({...}))`
- Use `pageIdSchema` and `timeoutSchema` from `ToolDefinition.ts` for common parameters
- **JSON Schema Restrictions**: Do not use `.nullable()` or `.object()` types in schemas; represent complex objects as short formatted strings (per `CONTRIBUTING.md`)

### Tool Categories

Defined in `src/tools/categories.ts`. All tools must declare a category:
- `Navigation`, `Input`, `Performance`, `Network`, `Debugging`, `Emulation`, `Console`, `Memory`, `Extensions`, `Screencast`

### Response Building

Tools write results through the `Response` interface (not returned directly):

```typescript
response.appendResponseLine('Some text');     // Add text content
response.includeSnapshot();                   // Append DOM snapshot
response.setIncludeNetworkRequests(true);     // Append network log
response.setIncludeConsoleData(true);         // Append console messages
response.attachImage({ data, mimeType });     // Attach screenshot
response.attachTraceSummary(trace);           // Attach performance trace
response.attachLighthouseResult(result);      // Attach Lighthouse report
```

The response object is provided by `McpResponse` (standard) or `SlimMcpResponse` (slim mode).

### Context (`McpContext`)

`McpContext` is the central object passed to all tool handlers. Key capabilities:

- `context.getSelectedMcpPage()` — get the currently active page
- `context.getPageById(id)` — get a page by ID
- `context.newPage()` — open a new tab
- `context.emulate(options)` — apply device emulation
- `context.recordedTraces()` — access performance traces
- `context.saveFile(data, name)` / `context.saveTemporaryFile(data, name)` — write files

### Slim Mode

When started with `--slim`, only 3 tools are registered (`navigate`, `evaluate_script`, `take_screenshot`) via `src/tools/slim/`. This lightweight mode has its own response class (`SlimMcpResponse`) and separate tool reference docs.

### Browser Lifecycle

`src/browser.ts` manages Chrome:
- Launch Chrome with a persistent profile (deduplicated per `--profile-directory`)
- Connect to existing instances via `--browser-url`, `--wsEndpoint`, or `--autoConnect`
- Supported channels: `stable`, `beta`, `canary`, `dev`

---

## Code Conventions

### License Headers

Every `.ts` source file **must** begin with the Apache 2.0 license header:

```typescript
/**
 * @license
 * Copyright 2026 Google LLC
 * SPDX-License-Identifier: Apache-2.0
 */
```

A custom ESLint rule (`scripts/eslint_rules/`) enforces this. The `npm run format` command will catch violations.

### TypeScript

- Strict mode enabled (`"strict": true` in tsconfig.json)
- Target: ES2023 / ESNext modules
- Module resolution: `bundler`
- No implicit any; explicit types required
- Prefer `type` imports: `import type {...} from '...'`

### Imports

- All local imports must use `.js` extension (even for `.ts` source files) — this is required for ESM
- Third-party re-exports go through `src/third_party/index.ts` (Puppeteer, MCP SDK, Zod)
- Import order is enforced by ESLint (auto-fixed by `npm run format`)

### Async / Promises

- ESLint `@typescript-eslint/no-floating-promises` is enabled — always `await` or return promises
- Tool handlers are `async` and should `await` all async operations

### Error Handling

- Throw errors with descriptive messages in tool handlers; the MCP framework surfaces them to the AI
- Use `CLOSE_PAGE_ERROR` constant from `ToolDefinition.ts` for the standard page-close error message

### Commit Messages

This project uses [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — new user-facing feature (triggers changelog entry + version bump)
- `fix:` — bug fix
- `chore:` — maintenance, incomplete features not yet visible to users
- `refactor:` — code restructuring without behavior change
- `docs:` — documentation only changes
- `test:` — test additions or fixes

Use `chore:` for in-progress work; switch to `feat:` when the feature is release-ready.

---

## Adding a New Tool

1. Create a file in `src/tools/` (e.g., `src/tools/myfeature.ts`) with the Apache license header
2. Implement using `defineTool` or `definePageTool`
3. Register the tool in `src/tools/tools.ts` in `createTools()`
4. Add tests in `tests/tools/myfeature.test.ts`
5. Run `npm run gen` to regenerate documentation and verify formatting
6. Update `README.md` if adding a major capability

### Feature Release Checklist (from CONTRIBUTING.md)

Before switching a `chore:` feature to `feat:`:
- `docs/tool-reference.md` is up to date (`npm run docs:generate`)
- Feature works with Chrome stable (or version restrictions are documented)
- Corresponding skills in `skills/` are updated or new ones added
- Feature provides end-to-end value (not just partial tooling)

---

## Testing

### Test Framework

Node.js built-in test runner (`node --test`). No external test framework (no Jest, Mocha, etc.).

### Test Runner Script (`scripts/test.mjs`)

- Auto-installs Chrome M146 via Puppeteer before tests run
- Runs tests with `--test-concurrency=1` (sequential)
- 60-second timeout per test
- Supports `--retry N` flag for flaky test retries
- Snapshot testing via `.js.snapshot` files

### Test Organization

- `tests/tools/*.test.ts` — unit tests per tool
- `tests/formatters/*.test.ts` — formatter tests
- `tests/e2e/*.test.ts` — end-to-end tests (require Chrome)
- `tests/trace-processing/` — trace analysis tests
- `tests/telemetry/` — telemetry tests
- `tests/third_party_notices.test.ts` — validates license notices

### Writing Tests

```typescript
import {describe, it, before, after} from 'node:test';
import assert from 'node:assert';
```

Use `sinon` for mocking (already a dev dependency). Test files mirror the `src/` directory structure under `tests/`.

---

## Auto-Generated Files

**Do not edit these files manually** — they are regenerated by `npm run gen` / `npm run docs:generate`:

- `docs/tool-reference.md`
- `docs/slim-tool-reference.md`
- `docs/cli.md`

If you change a tool's name, description, schema, or annotations, run `npm run gen` to sync the docs.

---

## Skills System

The `skills/` directory contains Claude Code skill definitions for AI-assisted debugging workflows:

| Skill | Purpose |
|-------|---------|
| `chrome-devtools/` | General Chrome DevTools debugging |
| `chrome-devtools-cli/` | CLI-based integration workflow |
| `a11y-debugging/` | Accessibility (AX tree) debugging |
| `debug-optimize-lcp/` | Largest Contentful Paint optimization |
| `memory-leak-debugging/` | Heap snapshot & memory leak detection |
| `troubleshooting/` | Common issues and fixes |

Each skill directory contains a `SKILL.md` describing use cases and workflow patterns.

---

## Telemetry

The server collects anonymous usage statistics sent to Google via Clearcut. Users can opt out with `--no-usage-statistics`. Telemetry code lives in `src/telemetry/`. The `ClearcutLogger` is only initialized when `serverArgs.usageStatistics` is true.

---

## MCP Server Configuration

`.mcp.json` configures the server for local development:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

For local development, point to the built binary instead:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "node",
      "args": ["./build/src/bin/chrome-devtools-mcp.js"]
    }
  }
}
```

---

## Common Pitfalls

1. **Missing `.js` extensions in imports** — ESM requires explicit `.js` even for TypeScript source files
2. **Missing license header** — ESLint will fail; add the Apache header to every new `.ts` file
3. **Editing auto-generated docs** — changes will be overwritten by `npm run gen`
4. **Floating promises** — ESLint enforces `no-floating-promises`; always `await` async calls
5. **Using `feat:` for incomplete features** — use `chore:` until the feature is release-ready per the checklist
6. **Not running `npm run gen` after tool changes** — tool descriptions and docs will be out of sync
7. **Using `.nullable()` or `.object()` in tool schemas** — these are restricted; represent complex objects as short formatted strings instead

---

## Release Process

Releases are automated via GitHub Actions. A release PR titled `chore(main): release chrome-devtools-mcp` is automatically opened when there are releasable changes on `main`. Review, test, and land it to publish to npm.
