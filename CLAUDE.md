# CLAUDE.md — AutoMod Copilot

> **Slogan**: AutoMod, in natural language.
>
> AI-assisted AutoModerator import, explanation, generation, and dry-run testing. Devvit-native, BYOK (Bring Your Own Key) for Claude API.

---

## Project Identity

- **Name**: AutoMod Copilot
- **Slug**: `automod-copilot` (Devvit app slug; install URL: `developers.reddit.com/apps/automod-copilot`)
- **Target submission**: Reddit Mod Tools and Migrated Apps Hackathon — "Best New Mod Tool" category
- **Hard deadline**: 2026-05-27 18:00 PDT
- **Internal target**: 2026-05-24 (3-day buffer before hard deadline)
- **Execution model**: YOLO-mode Claude Code (this CLAUDE.md is the agent contract). 6 cycles × ~4–5h each + verification = ~28–35h total wall-clock. Human gate at the end of each cycle: review diff, run `/codex review`, verify exit criteria.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Platform | **Devvit Web** (`@devvit/public-api` latest) | Full React freedom + Reddit hosting + Data API access |
| Runtime | Node 22 LTS | Required by `npm create devvit@latest` |
| UI framework | React 18 + TypeScript 5.x | Devvit Web standard; matches dev's stack |
| Styling | Tailwind CSS 3.4 + shadcn/ui | Modern UI, dark mode parity, no SourceForge look |
| AI provider | **Anthropic Claude** via `@anthropic-ai/sdk` (BYOK) | User's expertise; high-quality YAML generation |
| YAML parsing | `js-yaml` 4.x | Battle-tested AutoMod YAML uses standard YAML 1.2 |
| State management | React `useState` + `useReducer` only | No Redux/Zustand — scope is small enough |
| Unit testing | Vitest 1.x | Fast, native TS, ESM-friendly |
| E2E testing | Playwright 1.x (webview only) + manual `devvit playtest` | Devvit has no official E2E framework |
| Linting | Biome 1.x | Faster than ESLint+Prettier, single config |
| Package manager | npm (Devvit CLI default) | Avoid yarn/pnpm friction with `devvit` CLI |

### Devvit-specific dependencies

- `@devvit/public-api` — core Devvit SDK (Reddit API, settings, triggers, custom posts)
- `@devvit/protos` — auto-installed by SDK
- Devvit CLI globally: `npm install -g devvit`

### Explicitly NOT using

- Next.js (Devvit hosts the app; no Next runtime available)
- Server-side env vars / dotenv (Devvit secrets system replaces this — see "Secrets" below)
- React Router (single-screen webview; conditional rendering is enough)
- Zustand / Redux / Jotai (overkill for this scope)

---

## Folder Structure

```
automod-copilot/
├── CLAUDE.md
├── ROADMAP.md
├── TESTING.md
├── DECISIONS.md
├── BLOCKERS.md
├── cycles/
│   ├── CYCLE-01.md
│   ├── CYCLE-02.md
│   ├── CYCLE-03.md
│   ├── CYCLE-04.md
│   ├── CYCLE-05.md
│   └── CYCLE-06.md
├── devvit.yaml                       # Devvit app manifest (slug, permissions)
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── tailwind.config.ts
├── biome.json
├── .gitignore
├── .gitleaks.toml                    # Pre-commit secret scanning
├── README.md                         # Public-facing readme for App Directory
├── src/
│   ├── main.tsx                      # Devvit entry: addSettings, addMenuItem, addCustomPostType
│   ├── server/
│   │   ├── wiki.ts                   # Reddit wiki read/write (uses ctx.reddit)
│   │   ├── claude.ts                 # Anthropic SDK wrapper (uses BYOK from settings)
│   │   ├── prompts.ts                # System prompts for generator + explainer
│   │   └── posts.ts                  # Fetch recent posts/comments for dry-run
│   ├── webview/
│   │   ├── App.tsx                   # Root component, tab router
│   │   ├── components/
│   │   │   ├── RuleGenerator.tsx     # Feature 1: NL → YAML
│   │   │   ├── RuleExplainer.tsx     # Feature 2: YAML → English
│   │   │   ├── DryRunPanel.tsx       # Feature 3: matcher
│   │   │   ├── YAMLPreview.tsx       # Syntax-highlighted YAML viewer
│   │   │   └── ui/                   # shadcn/ui primitives (button, card, etc.)
│   │   ├── hooks/
│   │   │   └── useDevvit.ts          # postMessage bridge to Devvit blocks layer
│   │   └── styles/
│   │       └── globals.css           # Tailwind directives
│   ├── shared/
│   │   ├── automod-parser.ts         # YAML → AutomodRule[]
│   │   ├── automod-validator.ts      # AutomodRule schema validator (Zod)
│   │   ├── automod-matcher.ts        # Predicate matching for dry-run
│   │   └── types.ts                  # AutomodRule, Predicate, MatchResult types
│   └── __tests__/
│       ├── automod-parser.test.ts
│       ├── automod-validator.test.ts
│       ├── automod-matcher.test.ts
│       └── fixtures/
│           ├── sample-config.yml     # Real-world AutoMod config sample
│           └── sample-posts.json     # Mock Reddit posts for matcher tests
└── e2e/
    └── webview.spec.ts               # Playwright tests for webview UI only
```

---

## Secrets & Settings (NOT `.env`)

Devvit does NOT use `.env`. Secrets are managed via `Devvit.addSettings()` with `isSecret: true`. All secrets are stored encrypted on Reddit's infrastructure.

### Required settings (declared in `src/main.tsx`)

| Setting key | Type | Scope | `isSecret` | Description |
|---|---|---|---|---|
| `claude-api-key` | string | `installation` | true | Subreddit mod's own Anthropic API key. BYOK pattern — no shared cost. |
| `claude-model` | string | `installation` | false | Model name. Default: `claude-sonnet-4-5-20250929`. Allows mods to choose Haiku for cost or Opus for quality. |
| `dry-run-sample-size` | number | `installation` | false | How many recent posts to fetch for dry-run. Default: 100. Max: 500. |
| `output-language` | select | `installation` | false | Language for explanations and UI hints. Options: `auto` (default), `en`, `es`, `pt`, `fr`, `de`, `ja`. Auto-detect uses the language of mod-author comments in the wiki. Added in CYCLE-03. |

### Accessing settings in code

```typescript
const apiKey = await ctx.settings.get<string>('claude-api-key');
if (!apiKey) {
  throw new Error('SETTINGS_NOT_CONFIGURED');
}
```

### Local-only env vars (for dev tooling, NOT app runtime)

`.env.local` (gitignored, used only by dev scripts):
- `DEVVIT_SUBREDDIT` — test subreddit slug for `devvit playtest` (e.g., `cj_devtest`)
- `ANTHROPIC_API_KEY` — used by Vitest tests that need to hit Claude in CI (optional)

---

## Local Run Commands

```bash
# Initial setup (one-time)
npm install -g devvit
devvit login                                    # OAuth with Reddit account
npm install                                     # Install local deps

# Development
devvit playtest <test-subreddit>                # Live-reload on a real test sub
                                                # Test sub must have <200 members
npm run dev:webview                             # Vite dev server for webview UI only (no Devvit context)

# Build & deploy
devvit upload                                   # Upload new version to Reddit
devvit publish                                  # Submit to Devvit App Directory (review required)

# Tests
npm run test                                    # All unit tests (Vitest)
npm run test:watch                              # Vitest watch mode
npm run test:e2e                                # Playwright webview tests
npm run test:all                                # Unit + E2E (used in CI and exit criteria)

# Quality gates
npm run typecheck                               # tsc --noEmit
npm run lint                                    # biome check
npm run lint:fix                                # biome check --apply
```

---

## Coding Conventions

### Naming
- Components: `PascalCase.tsx` (e.g., `RuleGenerator.tsx`)
- Hooks: `useXxx.ts` (e.g., `useDevvit.ts`)
- Utilities/parsers: `kebab-case.ts` (e.g., `automod-parser.ts`)
- Types files: `types.ts` or co-located with module
- Test files: `<filename>.test.ts` adjacent or in `__tests__/`

### Imports
- Order: external → internal aliases → relative
- Use path aliases: `@/server`, `@/webview`, `@/shared`
- No default exports for utilities — named exports only
- Components may use default export

### Component patterns
- Functional components only
- Props typed inline for simple components, extracted `interface` for >3 props
- Tailwind classes; no inline styles
- shadcn/ui for primitives — copy components into `src/webview/components/ui/`, do NOT add as npm dep

### Error handling
- Throw typed errors with a `code` field: `throw new Error('YAML_PARSE_FAILED')`
- UI catches and shows specific message per code
- Never silently swallow errors

### YAML / AutoMod specifics
- Always validate Claude-generated YAML against `automod-validator.ts` before writing to wiki
- Wiki writes go through `src/server/wiki.ts` exclusively — no direct `ctx.reddit.updateWikiPage` calls elsewhere
- Always create a wiki revision comment describing the change

---

## Agent Behavior Rules

These rules govern Claude Code's autonomous execution. Treat them as constraints, not suggestions.

1. **No-confirm execution.** Do not ask the user for permission to proceed within a cycle. Execute all tasks in order. Only stop if a BLOCKER condition is hit (see rule 4).

2. **One cycle at a time.** Complete the current `CYCLE-XX.md` fully — including all tests passing and exit criteria checked — before moving to the next. Never start CYCLE-N+1 until CYCLE-N's exit criteria are satisfied.

3. **Commit pattern.** After every completed task with passing tests, commit with:
   ```
   git commit -m "cycle-XX: <task-name>
   
   - <what changed>
   - tests: <pass/fail summary>"
   ```
   No squashing during cycles. Final cleanup is human-driven.

4. **Blocker handling.** If a task cannot proceed (env mismatch, ambiguity, API unavailable, dependency missing), STOP and append a new entry to `BLOCKERS.md` using the template. Then halt execution and surface the blocker. Do not invent workarounds silently.

5. **No scope creep.** Only build what the current cycle file specifies. New ideas, optimizations, or "while we're here" improvements go to a `BACKLOG.md` (create if needed) — never inline.

6. **Exit-criteria gate.** Cycle is complete only when ALL exit criteria checkboxes are verified. If a checkbox can't be checked, that's a BLOCKER.

7. **Cycle-end verification with `/codex`.** Before declaring a cycle complete, run `/codex review` on the diff. Treat any `severity: high` finding as a BLOCKER. Document `/codex` output in the cycle's commit message under a `### /codex review` section.

8. **Honest tests.** Never write tests designed only to pass. If a test is hard to write, the code is hard to use — refactor the code, not the test.

9. **No comments unless asked.** Code should be self-documenting. Comments only for non-obvious business logic, never for explaining `what` (only `why`).

10. **TypeScript strict.** No `any`. No `@ts-ignore` without an issue link in `BACKLOG.md`. Use `unknown` + type guards instead.

11. **Devvit-specific:** Always `await ctx.settings.get(...)` for secrets. Never hardcode. Always check for `undefined` and throw a typed error if missing.

---

## Reference Links

- Devvit docs: https://developers.reddit.com/docs
- AutoModerator full schema: https://www.reddit.com/wiki/automoderator/full-documentation
- Hackathon page: https://mod-tools-migration.devpost.com/
- Anthropic SDK: https://docs.claude.com/en/api/client-sdks
