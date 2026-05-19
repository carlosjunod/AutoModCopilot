# CYCLE-01 — Devvit Foundation + BYOK

**Cycle**: 01 of 06
**Name**: Devvit Foundation + BYOK
**Dependencies**: None (entry cycle)
**Complexity**: Low
**Estimated**: 1 execution day (4–5h YOLO + verification)

---

## Goal

Bootstrap a Devvit Web app that installs in a test subreddit, exposes a mod-only menu item, registers BYOK (Bring Your Own Key) settings, and loads a "hello" webview UI with Tailwind + shadcn/ui working.

---

## Tasks

### Task 1.1 — Scaffold Devvit Web project

**File**: `automod-copilot/` (project root, all generated)

**Steps:**
1. Verify Node 22 LTS active: `node -v` must start with `v22`
2. Run `npm create devvit@latest -- --template=web automod-copilot`
3. `cd automod-copilot && npm install`
4. Verify `devvit.yaml` has `name: automod-copilot`
5. Edit `devvit.yaml` to add permissions: `reddit`, `wiki`, `redis`, `http` (for Anthropic API)

**Acceptance:**
- `devvit.yaml` exists with correct slug and permissions block
- `npm run build` completes without errors
- Directory matches structure in `CLAUDE.md` (with placeholders for unused folders)

---

### Task 1.2 — Configure TypeScript strict mode

**File**: `tsconfig.json`

**Required content:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "paths": {
      "@/server/*": ["./src/server/*"],
      "@/webview/*": ["./src/webview/*"],
      "@/shared/*": ["./src/shared/*"]
    }
  },
  "include": ["src/**/*", "e2e/**/*", "*.config.ts"]
}
```

**Acceptance:**
- `npx tsc --noEmit` exits 0
- Path aliases resolve in `src/main.tsx` (test with a dummy import)

---

### Task 1.3 — Install and configure Tailwind + shadcn/ui

**Files**:
- `tailwind.config.ts`
- `postcss.config.js`
- `src/webview/styles/globals.css`
- `src/webview/components/ui/button.tsx` (initial shadcn primitive)
- `src/webview/components/ui/card.tsx`

**Steps:**
1. `npm install -D tailwindcss@3.4 postcss autoprefixer`
2. `npx tailwindcss init -p`
3. Configure `tailwind.config.ts` with `content: ['./src/webview/**/*.{ts,tsx}']`
4. Add CSS variables for Reddit-aware theming in `globals.css` (light + dark via `[data-theme="dark"]`)
5. Manually copy `button.tsx` and `card.tsx` from shadcn/ui docs into `components/ui/` (do NOT add shadcn as npm dep)

**Acceptance:**
- Tailwind classes apply in dev build
- `<Button variant="default">Test</Button>` renders styled
- Dark mode toggle (via Reddit's theme) changes button colors

---

### Task 1.4 — Register Devvit settings (BYOK)

**File**: `src/main.tsx`

**Required code shape:**
```typescript
import { Devvit } from '@devvit/public-api';

Devvit.configure({
  redditAPI: true,
  redis: true,
  http: true,
});

Devvit.addSettings([
  {
    name: 'claude-api-key',
    label: 'Claude API Key (BYOK)',
    type: 'string',
    scope: 'installation',
    isSecret: true,
    helpText: 'Get yours at console.anthropic.com. Your key, your costs.',
  },
  {
    name: 'claude-model',
    label: 'Claude Model',
    type: 'string',
    scope: 'installation',
    isSecret: false,
    defaultValue: 'claude-sonnet-4-5-20250929',
    helpText: 'Use claude-haiku-4-5 for cheaper, faster results.',
  },
  {
    name: 'dry-run-sample-size',
    label: 'Dry-Run Sample Size',
    type: 'number',
    scope: 'installation',
    isSecret: false,
    defaultValue: 100,
    helpText: 'How many recent posts/comments to test rules against. Max 500.',
  },
]);

export default Devvit;
```

**Acceptance:**
- After `devvit playtest`, the app settings page at `developers.reddit.com/apps/automod-copilot` shows all 3 fields
- `claude-api-key` displays as a password field (hidden)
- Default values are pre-populated for model and sample-size

---

### Task 1.5 — ⚠️ Add mod-only menu item

**File**: `src/main.tsx` (append)

**Required code shape:**
```typescript
Devvit.addMenuItem({
  label: 'Open AutoMod Copilot',
  location: 'subreddit',
  forUserType: 'moderator',
  onPress: async (_event, ctx) => {
    ctx.ui.showForm(/* ... or showWebView in CYCLE-02 ... */);
  },
});
```

⚠️ Verify `forUserType: 'moderator'` actually hides the item from non-mods. Test by visiting the sub as a non-mod account.

**Acceptance:**
- As mod: menu item visible in subreddit `...` menu
- As non-mod: menu item NOT visible
- Clicking item opens placeholder form/modal (real webview in CYCLE-02)

---

### Task 1.6 — Configure Vitest

**Files**:
- `vitest.config.ts`
- `package.json` (scripts)

**Required `vitest.config.ts`:**
```typescript
import { defineConfig } from 'vitest/config';
import path from 'node:path';

export default defineConfig({
  test: {
    environment: 'node',
    include: ['src/**/*.test.ts'],
    coverage: { provider: 'v8', reporter: ['text', 'html'], lines: 80 },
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

**`package.json` scripts:**
```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "typecheck": "tsc --noEmit",
    "lint": "biome check .",
    "lint:fix": "biome check --apply ."
  }
}
```

**Acceptance:**
- `npm run test` exits 0 (no tests yet, that's expected)
- Create a dummy `src/shared/sanity.test.ts` with `expect(1+1).toBe(2)` to verify Vitest works, then delete it before commit

---

### Task 1.7 — Configure Playwright

**Files**:
- `playwright.config.ts`
- `e2e/sanity.spec.ts` (placeholder)

**Required `playwright.config.ts`:**
```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30000,
  use: { headless: true },
  reporter: 'list',
});
```

**Acceptance:**
- `npx playwright install chromium` succeeds
- `npm run test:e2e` exits 0 (placeholder spec)
- ⚠️ Note: Playwright tests run against the deployed webview URL, not against Devvit context. CYCLE-02 will refine this.

---

### Task 1.8 — Initial commit + gitleaks

**Files**:
- `.gitignore`
- `.gitleaks.toml`

**`.gitignore` must include:**
```
node_modules/
dist/
.env
.env.local
.devvit/
coverage/
playwright-report/
test-results/
```

**`.gitleaks.toml`:** copy from `~/.gitleaks-template.toml` or use default config from gitleaks repo. Install pre-commit hook: `gitleaks install --pre-commit`.

**Acceptance:**
- `git status` shows no node_modules
- Test by attempting to commit a file containing `sk-ant-test123` — pre-commit hook must reject

---

## Tests for Cycle 01

### Unit tests
None required this cycle (infrastructure only). Sanity test deleted at end.

### E2E tests
None required this cycle. Webview is placeholder. `devvit playtest` is the integration test.

### Manual verification
1. Run `devvit playtest <test-sub>`
2. Visit test sub in browser
3. Open `...` menu — verify "Open AutoMod Copilot" is present
4. Click — verify placeholder modal opens
5. Visit `developers.reddit.com/apps/automod-copilot` — verify settings page shows 3 fields
6. Log out, visit test sub as non-mod — verify menu item absent

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0
- [ ] `devvit playtest <test-sub>` deploys without errors
- [ ] Menu item visible for mods, hidden for non-mods (manual verification)
- [ ] Settings page renders all 3 fields with correct types
- [ ] All commits include cycle prefix `cycle-01:`
- [ ] `/codex review` returns no `severity: high` findings
- [ ] `BLOCKERS.md` empty (no unresolved blockers)
