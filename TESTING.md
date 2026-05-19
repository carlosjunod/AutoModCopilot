# TESTING.md — AutoMod Copilot

Testing strategy, frameworks, commands, and CI pipeline.

---

## Unit Testing

**Framework**: Vitest 1.x
**Why**: Fast (native ESM), zero-config TS support, Vite-compatible for webview tests
**Config file**: `vitest.config.ts`

### Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import path from 'node:path';

export default defineConfig({
  test: {
    environment: 'node',
    include: ['src/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      lines: 80,
      functions: 80,
      branches: 75,
      include: ['src/shared/**', 'src/server/**'],
      exclude: ['src/**/*.test.ts', 'src/**/__tests__/**'],
    },
  },
  resolve: {
    alias: {
      '@/server': path.resolve(__dirname, 'src/server'),
      '@/webview': path.resolve(__dirname, 'src/webview'),
      '@/shared': path.resolve(__dirname, 'src/shared'),
    },
  },
});
```

### Mocking strategy

- **Devvit context (`ctx`)**: handcrafted mock factory in `src/__tests__/helpers/mockContext.ts`. Exposes `reddit`, `redis`, `settings`, `ui` namespaces with `vi.fn()` stubs.
- **Anthropic SDK**: mocked via `vi.mock('@anthropic-ai/sdk', ...)`. Fixture responses in `src/__tests__/fixtures/claude-responses/`.
- **Reddit API**: same approach — fixtures in `src/__tests__/fixtures/reddit-responses/`.

---

## E2E Testing

**Framework**: Playwright 1.x (Chromium only for cost)
**Why**: Devvit has no official E2E framework. Playwright works against the deployed webview iframe URL.
**Config file**: `playwright.config.ts`

### Approach

⚠️ Devvit Web apps are iframes hosted at a Devvit-generated URL after `devvit upload`. Playwright tests run against that URL directly, bypassing the Reddit wrapper. This means:
- We can test webview UI behavior, network calls, error states
- We CANNOT test the Reddit-side menu item, settings page, or AutoMod wiki write (those require manual verification via `devvit playtest`)

### Configuration

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30000,
  retries: process.env.CI ? 2 : 0,
  use: {
    headless: true,
    baseURL: process.env.WEBVIEW_URL || 'http://localhost:5173',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  reporter: process.env.CI ? 'github' : 'list',
  projects: [{ name: 'chromium', use: { browserName: 'chromium' } }],
});
```

### Manual verification (cannot be automated)

These flows must be manually checked at end of each cycle:
1. Menu item visible to mods, hidden to non-mods
2. Settings page renders all 3 fields
3. Wiki write actually updates the AutoMod config on the test sub
4. AutoMod rule generated through the app actually fires when matching content is posted

---

## Test Folder Structure

```
src/__tests__/
├── helpers/
│   ├── mockContext.ts            # Devvit ctx mock factory
│   ├── mockClaude.ts             # Anthropic SDK mock
│   └── mockReddit.ts             # Reddit API mock
├── fixtures/
│   ├── sample-config.yml         # Real-world AutoMod configs
│   ├── bad-yaml.yml              # Intentionally invalid for validator tests
│   ├── sample-posts.json         # Mock Reddit posts for matcher tests
│   ├── claude-responses/         # Captured Claude responses for replay
│   └── reddit-responses/         # Captured Reddit API responses for replay
├── automod-parser.test.ts        # CYCLE-02
├── automod-validator.test.ts     # CYCLE-04
├── automod-matcher.test.ts       # CYCLE-05
├── wiki.test.ts                  # CYCLE-02
├── claude.test.ts                # CYCLE-03
├── prompts.test.ts               # CYCLE-03/04
├── explainer.test.ts             # CYCLE-03
├── generator.test.ts             # CYCLE-04
├── posts.test.ts                 # CYCLE-05
└── dryrun.test.ts                # CYCLE-05

e2e/
├── current-rules.spec.ts         # CYCLE-02
├── explainer.spec.ts             # CYCLE-03
├── generator.spec.ts             # CYCLE-04
├── dryrun.spec.ts                # CYCLE-05
├── smoke.spec.ts                 # CYCLE-06 — full user journey
├── loading-states.spec.ts        # CYCLE-06
├── error-states.spec.ts          # CYCLE-06
└── empty-states.spec.ts          # CYCLE-06
```

---

## Coverage Targets

| Module | Target | Critical? |
|---|---|---|
| `src/shared/automod-parser.ts` | 90% lines | Yes — wrong parse = wrong everything |
| `src/shared/automod-validator.ts` | 95% lines | Yes — catches hallucinations |
| `src/shared/automod-matcher.ts` | 90% lines | Yes — wrong match = false claims to users |
| `src/server/wiki.ts` | 85% lines | Yes — writes user-visible content |
| `src/server/claude.ts` | 80% lines | Medium |
| `src/server/explainer.ts` | 80% lines | Medium |
| `src/server/generator.ts` | 80% lines | Medium |
| `src/server/posts.ts` | 75% lines | Medium |
| `src/server/dryrun.ts` | 80% lines | Medium |
| `src/webview/**` | 70% lines | Lower (covered by E2E) |

**Overall minimum**: 80% lines on `src/shared/**` and `src/server/**` combined.

---

## Single Command to Run All Tests

```bash
npm run test:all
```

Defined in `package.json` as:
```json
{
  "scripts": {
    "test:all": "npm run typecheck && npm run lint && npm run test && npm run test:e2e"
  }
}
```

This is the command run at every cycle's exit criteria. It MUST exit 0 before declaring a cycle complete.

---

## CI Pipeline

**Platform**: GitHub Actions
**File**: `.github/workflows/test.yml`

### Trigger
- On every push to `main` and feature branches
- On every pull request

### Steps
```yaml
name: test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm run lint
      - run: npm run test -- --coverage
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-results
          path: |
            playwright-report/
            test-results/
```

### Required secrets
- `ANTHROPIC_API_KEY` — used only by tests that hit real Claude API (most tests use mocks; a smoke test in `e2e/smoke-real-claude.spec.ts` hits real API). Optional in CI.

### Branch protection
- `main` requires all checks passing before merge
- No direct pushes to `main` after CYCLE-01 completes — feature branches per cycle: `cycle-02-wiki`, `cycle-03-explainer`, etc.

---

## What's NOT Tested

Documented gaps, accepted in scope of hackathon timeline (~28h execution budget):

1. **Actual AutoMod execution behavior**: we don't test that a generated rule actually fires in production AutoMod. Manual verification in each cycle's exit criteria covers this.
2. **Cross-browser compat beyond Chromium**: Reddit's webview is Chromium-based in mobile apps; desktop uses native browser. We test Chromium only.
3. **Performance under high load**: matcher is benchmarked at 100/500 items, not 10k+. Out of scope.
4. **Real-time concurrent edits**: two mods editing AutoMod wiki simultaneously. Reddit's last-write-wins; our 30-day backups mitigate.
5. **Internationalization of Claude prompts**: prompts are English-only. Non-English subreddit content is still handled by Claude (model supports multilingual), but UI strings and prompt instructions are English.
