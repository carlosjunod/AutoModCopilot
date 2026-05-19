# CYCLE-03 — Rule Explainer (YAML → Natural Language)

**Cycle**: 03 of 06
**Name**: Rule Explainer (YAML → Natural Language)
**Dependencies**: CYCLE-02
**Complexity**: Medium
**Estimated**: 1 execution day (4–5h YOLO + verification)

---

## Goal

The first half of the "AutoMod, in natural language" promise. Mod opens the app, sees their current rules — and with one click, every rule is translated to natural language. Side-by-side view: YAML on the left, human-readable explanation on the right.

This cycle delivers the **import + understand** flow. Generator comes in CYCLE-04.

---

## Tasks

### Task 3.1 — Claude API wrapper with BYOK

**File**: `src/server/claude.ts`

**Function signatures:**
```typescript
export interface ClaudeMessage {
  role: 'user' | 'assistant';
  content: string;
}

export async function callClaude(
  ctx: Devvit.Context,
  systemPrompt: string,
  messages: ClaudeMessage[],
  options?: { maxTokens?: number; temperature?: number }
): Promise<string>;
```

**Behavior requirements:**
- Reads API key from `ctx.settings.get('claude-api-key')`. If missing, throw `SETTINGS_NOT_CONFIGURED` with helpful message.
- Reads model name from `ctx.settings.get('claude-model')`, defaults to `claude-sonnet-4-5-20250929` if unset.
- Uses `@anthropic-ai/sdk` v0.30+ via standard fetch (Devvit allows HTTP if configured in `Devvit.configure({ http: true })`).
- Default `maxTokens: 2048`, `temperature: 0.2` (low temp for deterministic YAML/explanations).
- On API error: throw typed error with code:
  - `CLAUDE_AUTH_FAILED` (401)
  - `CLAUDE_RATE_LIMITED` (429)
  - `CLAUDE_API_ERROR` (5xx)
  - `CLAUDE_INVALID_REQUEST` (400)
- Log token usage (input/output) to Redis counter `metrics:tokens:explain` and `metrics:tokens:generate`.

**Acceptance:**
- Function returns string response on happy path
- Missing API key throws `SETTINGS_NOT_CONFIGURED` (NOT `CLAUDE_AUTH_FAILED`)
- Invalid API key throws `CLAUDE_AUTH_FAILED`
- Token counter increments after each call (verify via Redis inspect)

---

### Task 3.2 — Explainer prompt

**File**: `src/server/prompts.ts`

**Required exports:**
```typescript
export const EXPLAINER_SYSTEM_PROMPT: string;
export function buildExplainerMessages(yaml: string): ClaudeMessage[];
```

**Prompt requirements:**
- System prompt establishes: "You explain AutoModerator rules in natural language for non-technical moderators."
- **Language handling**: Add explicit instruction: "Respond in the language specified by the `output_language` setting. If `output_language` is `auto`, detect language from the rule's mod-author comment (if present) and match it; otherwise default to English. Supported languages: English, Spanish, Portuguese, French, German, Japanese."
- Output format strictly defined (section labels also translated; examples below in English, but the model translates labels when responding in another language):
  ```
  **Triggers:** <when this rule fires>
  **Action:** <what AutoMod does>
  **Why it might exist:** <one-sentence hypothesis>
  ```
- Few-shot: include 4 canonical examples (one per action type: remove, filter, approve, report) — provide each example in 2 languages (English + Spanish) so the model learns the label-translation pattern
- Explicit constraint: "Never invent functionality. If a predicate is unfamiliar, say 'this rule uses an advanced predicate that triggers on X' rather than guessing."
- Explicit length cap: "Keep each section to one sentence."

**New setting required (add to `src/main.tsx`):**
```typescript
{
  name: 'output-language',
  label: 'Explanation Language',
  type: 'select',
  scope: 'installation',
  isSecret: false,
  defaultValue: 'auto',
  options: [
    { label: 'Auto-detect', value: 'auto' },
    { label: 'English', value: 'en' },
    { label: 'Español', value: 'es' },
    { label: 'Português', value: 'pt' },
    { label: 'Français', value: 'fr' },
    { label: 'Deutsch', value: 'de' },
    { label: '日本語', value: 'ja' },
  ],
  helpText: 'Language for rule explanations. Auto-detect uses the language of mod-author comments in the wiki.',
}
```

**Acceptance:**
- Prompt is exported as constant (not built dynamically) with language parameter substitution
- Few-shot examples include English and Spanish variants
- Calling on a sample rule with `output-language: es` produces Spanish output matching the 3-section format with translated labels (`**Activa:** **Acción:** **Por qué podría existir:**`)
- Auto-detect: rule with Spanish comment `# Bloquear spam de cripto` produces Spanish explanation
- Calling with `output-language: en` on rule with Spanish comment still produces English (explicit override)

---

### Task 3.3 — Explainer service with Redis caching

**File**: `src/server/explainer.ts`

**Function signature:**
```typescript
export async function explainRule(
  ctx: Devvit.Context,
  rule: AutomodRule
): Promise<{ explanation: string; cached: boolean }>;

export async function explainAllRules(
  ctx: Devvit.Context,
  rules: AutomodRule[]
): Promise<Array<{ ruleId: string; explanation: string; cached: boolean; error?: string }>>;
```

**Behavior requirements:**
- Cache key: `explain:{sha256(rule.rawYaml)}`. TTL 30 days.
- On cache hit: return cached value, `cached: true`. Don't call Claude.
- On cache miss: call Claude, store result, return `cached: false`.
- `explainAllRules` runs in parallel via `Promise.allSettled` (NOT `Promise.all` — partial failures must not abort the whole batch).
- Per-rule failures return `{ error: 'CLAUDE_RATE_LIMITED' }` etc., rest succeed.
- Concurrency limit: max 5 in-flight Claude calls at once (use a simple semaphore).

**Acceptance:**
- First call for a rule: `cached: false`, Redis has new key
- Second call for same rule: `cached: true`, no Claude call (verify via mock)
- `explainAllRules` with 10 rules, 1 fails → returns 10 results, 1 with error
- Concurrency: 20 rules submitted, max 5 concurrent Claude calls (verify via mocked counter)

---

### Task 3.4 — Rule Explainer UI

**Files**:
- `src/webview/components/RuleExplainer.tsx`
- `src/webview/components/ExplanationCard.tsx`

**`RuleExplainer.tsx` behavior:**
- Mode 1 — **Explain current config**: button "Explain all current rules" → calls `explainAllRules` → renders results inline next to each rule card
- Mode 2 — **Explain pasted YAML**: textarea + "Explain" button for one-off snippets (useful for evaluating rules from another sub)
- Loading state: spinner per rule, with "X of Y explained" counter
- Error state: rule card shows red border + error code + retry button

**`ExplanationCard.tsx` behavior:**
- Side-by-side layout (responsive: stacks on narrow viewport)
- Left: YAML in `<pre>` with monospace font
- Right: parsed 3-section explanation (Triggers / Action / Why it might exist), each with icon
- Footer: "Cached" badge if hit, "Generated just now" if fresh

**Acceptance:**
- "Explain all" with 10 rules → all explanations render within 30 seconds (Claude latency dependent)
- Pasted YAML mode: paste a rule from `sample-config.yml` → explanation appears
- Cache hit on second "Explain all" → all cards show "Cached" badge, no Claude calls made
- Error state visible when API key missing

---

### Task 3.5 — Update App nav

**File**: `src/webview/App.tsx`

Enable "Explain" nav item. Connect to `RuleExplainer` component. Update the active state highlighting.

**Acceptance:**
- Clicking "Explain" in sidebar switches main view
- Back to "Current Rules" works
- Active nav item has visible indicator (border, background, or both)

---

## Tests for Cycle 03

### Unit tests

**File**: `src/__tests__/explainer.test.ts`

Required cases (minimum 10):
1. `explainRule` cache miss → calls Claude (mocked), stores result
2. `explainRule` cache hit → returns cached, no Claude call
3. `explainRule` cache key is `sha256(rule.rawYaml)` (verify exact key format)
4. `explainAllRules` with 5 rules, all succeed → returns 5 results, all `cached: false` on first run
5. `explainAllRules` second call → all `cached: true`
6. `explainAllRules` with 1 rule failing → returns 5 results, 1 has `error`, no exception thrown
7. `explainAllRules` concurrency capped at 5 (verify via in-flight counter mock)
8. `SETTINGS_NOT_CONFIGURED` thrown when API key missing
9. `CLAUDE_AUTH_FAILED` thrown on 401 from mock fetch
10. Token usage incremented in Redis after each Claude call

**File**: `src/__tests__/prompts.test.ts`

Required cases:
1. `EXPLAINER_SYSTEM_PROMPT` contains the 3-section format spec
2. `buildExplainerMessages` returns array with user role containing the YAML

### E2E tests

**File**: `e2e/explainer.spec.ts`

Required cases:
1. Open app → click "Explain" → click "Explain all current rules" → 10 explanations render (uses seeded test sub with 10 rules)
2. Paste mode: type a known rule, click Explain, explanation appears within 10s
3. Cache hit visible: run "Explain all" twice, second run all cards show "Cached" badge

### Manual verification
1. With Claude API key set: explain a config with 5 real rules from `sample-config.yml`. Verify outputs read like a human wrote them.
2. With Claude API key wrong: verify clear error message, not silent failure
3. With Claude API key empty: verify settings reminder, not generic error

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0 with min 10 explainer tests + 2 prompts tests passing
- [ ] `npm run test:e2e` exits 0
- [ ] Manual: explain config with 5 real rules → outputs are accurate, not hallucinated
- [ ] Cache verified: second "Explain all" run makes zero Claude API calls
- [ ] Token usage counter increments in Redis on each call
- [ ] All error states have actionable UI messages
- [ ] All commits prefixed `cycle-03:`
- [ ] `/codex review` returns no `severity: high` findings
- [ ] `BLOCKERS.md` empty
