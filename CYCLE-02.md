# CYCLE-02 — Import Current Config + Wiki I/O

**Cycle**: 02 of 06
**Name**: Import Current Config + Wiki I/O
**Dependencies**: CYCLE-01
**Complexity**: Medium
**Estimated**: 1 execution day (5–6h YOLO + verification)

---

## Goal

Import the subreddit's current AutoModerator wiki page on first open. Parse the YAML into structured `AutomodRule[]`. Display all existing rules as a scrollable list (raw YAML view this cycle; natural-language view lands in CYCLE-03). Implement safe write-back with Redis-backed revision history.

This cycle is the foundation for "AutoMod, in natural language" — every other feature reads from or writes to the data layer built here.

---

## Tasks

### Task 2.1 — Define core types

**File**: `src/shared/types.ts`

**Required content (shape, not literal):**
```typescript
export type ActionType = 'remove' | 'filter' | 'approve' | 'report' | 'spam';

export interface Predicate {
  field: string;              // e.g., "author.account_age", "body", "title"
  operator: string;           // e.g., "includes-word", "regex", "<", "=="
  value: string | number | string[];
  caseSensitive?: boolean;
}

export interface AutomodRule {
  id: string;                 // sha256 of normalized YAML (stable across reads)
  rawYaml: string;            // original YAML block
  type: 'submission' | 'comment' | 'any';
  predicates: Predicate[];
  action: ActionType;
  actionReason?: string;
  comment?: string;           // mod-author comment, if present in source
  lineNumber: number;         // position in original wiki page
}

export interface ParseResult {
  rules: AutomodRule[];
  errors: ParseError[];       // non-fatal: malformed rules don't block reading
  totalLines: number;
}

export interface ParseError {
  lineNumber: number;
  message: string;
  rawSnippet: string;
}
```

**Acceptance:**
- `types.ts` exports all interfaces above
- No `any` types
- `npx tsc --noEmit` passes

---

### Task 2.2 — Implement AutoMod YAML parser

**File**: `src/shared/automod-parser.ts`

**Function signatures:**
```typescript
export function parseAutoModConfig(yaml: string): ParseResult;
export function serializeAutoModConfig(rules: AutomodRule[]): string;
export function ruleId(rawYaml: string): string;  // sha256, normalized
```

**Behavior requirements:**
- AutoMod uses `---` as document separator (multi-doc YAML). Use `js-yaml.loadAll`.
- Comments (`# ...`) above each rule must be preserved as `rule.comment`.
- Malformed rules → push to `errors[]`, do NOT throw. Continue parsing remaining rules.
- `serialize(parse(input)).rules` must produce semantically equivalent YAML (whitespace differences acceptable).
- Predicate parsing must handle compound keys: `author: {account_age: "< 7 days", post_karma: "< 100"}` becomes 2 predicates.

**Acceptance:**
- Parser handles all 10+ rule shapes in `src/__tests__/fixtures/sample-config.yml` (real-world AutoMod configs sourced from public subs in CYCLE-01.5 prep)
- Round-trip test: `parse → serialize → parse` produces identical `AutomodRule[]` (compared by structural equality on `predicates`, `action`, `type`)
- Malformed rule mid-config doesn't abort parsing of subsequent rules

---

### Task 2.3 — Build sample fixtures

**Files**:
- `src/__tests__/fixtures/sample-config.yml`
- `src/__tests__/fixtures/sample-posts.json` (placeholder, fully populated in CYCLE-05)

**Source:** AutoModerator full documentation example rules + 5 real-world snippets from public AutoMod configs (e.g., r/AskReddit's published config). Anonymize subreddit-specific values.

**Required coverage in `sample-config.yml`:**
- Submission rule with `domain` blocklist
- Comment rule with `body` `includes-word`
- Rule with `author.account_age` numeric comparison
- Rule with `author.combined_karma` comparison
- Rule with regex predicate (`(?i)` flag)
- Rule with multiple actions (remove + reply)
- Rule with `is_self: true` + `title` predicate
- Rule with mod-author comment above (`# Block crypto spam`)
- Intentionally malformed rule (for error path testing)
- Rule using `~body` (negation prefix)

**Acceptance:**
- Fixture file is valid (loads via `js-yaml.loadAll` without throwing on well-formed sections)
- Committed to repo with comment header explaining provenance

---

### Task 2.4 — ⚠️ Wiki read/write server module

**File**: `src/server/wiki.ts`

**Function signatures:**
```typescript
export async function readAutoModConfig(
  ctx: Devvit.Context,
  subredditName: string
): Promise<{ yaml: string; revision: string }>;

export async function writeAutoModConfig(
  ctx: Devvit.Context,
  subredditName: string,
  yaml: string,
  reason: string
): Promise<{ newRevision: string }>;

export async function listBackups(
  ctx: Devvit.Context
): Promise<Array<{ revision: string; timestamp: number; reason: string }>>;

export async function restoreBackup(
  ctx: Devvit.Context,
  subredditName: string,
  revisionId: string
): Promise<void>;
```

**Behavior requirements:**
- `readAutoModConfig` fetches the wiki page at `r/<sub>/wiki/config/automoderator`. Returns YAML string and current revision ID.
- ⚠️ `writeAutoModConfig` MUST:
  1. Read current config first
  2. Store current config in Redis at key `backup:{subreddit}:{timestamp}` with TTL 30 days
  3. Keep only last 3 backups per sub (delete older)
  4. Write new YAML to wiki with revision reason: `"[AutoMod Copilot] {reason}"`
  5. Return new revision ID
- `restoreBackup` reads from Redis and writes back (still creates a new revision, doesn't rewind history)
- All wiki operations wrapped in try/catch with typed errors:
  - `WIKI_NOT_FOUND` — no automoderator wiki page exists yet
  - `WIKI_PERMISSION_DENIED` — bot lacks wiki edit permission
  - `WIKI_RATE_LIMITED` — Reddit returned 429

**Acceptance:**
- Read against test sub returns current AutoMod YAML (or `WIKI_NOT_FOUND` if none exists)
- Write creates Redis backup BEFORE wiki write (verify with Redis inspect)
- Backup pruning: after 4 writes, only 3 most recent backups remain
- All errors throw typed errors, never silently fail

---

### Task 2.5 — Initial config bootstrap flow

**File**: `src/server/wiki.ts` (append) + `src/main.tsx` (handler update)

**Behavior:** When a mod opens the app for the first time in a sub with NO existing AutoMod wiki page, offer to create one. When opening with an existing page, read it and pass to webview.

**Function:**
```typescript
export async function ensureAutoModWikiExists(
  ctx: Devvit.Context,
  subredditName: string
): Promise<'exists' | 'created' | 'permission_denied'>;
```

**Acceptance:**
- On sub with no automoderator wiki → function creates empty wiki page with default header comment, returns `'created'`
- On sub with existing page → returns `'exists'`, no-op
- On permission denied → returns `'permission_denied'`, app shows actionable error message in UI

---

### Task 2.6 — Webview shell with "Current Rules" view

**Files**:
- `src/webview/App.tsx`
- `src/webview/components/CurrentRulesView.tsx`
- `src/webview/hooks/useDevvit.ts`

**`useDevvit.ts` responsibilities:**
- `postMessage` bridge to Devvit blocks layer
- Exposes: `fetchRules()`, `writeRules(yaml, reason)`, `getCurrentSub()`
- All messages typed via discriminated unions

**`App.tsx` shape:**
- Top bar: subreddit name, "AutoMod, in natural language." tagline, settings link
- Sidebar: nav for "Current Rules" (active in this cycle), "Generate" (disabled, CYCLE-04), "Explain" (disabled, CYCLE-03), "Dry Run" (disabled, CYCLE-05)
- Main: renders active view

**`CurrentRulesView.tsx` responsibilities:**
- On mount: call `fetchRules()`
- Render list of `AutomodRule` cards (one per rule)
- Each card shows:
  - Rule type badge (Submission/Comment/Any)
  - Action badge with color (remove=red, filter=yellow, approve=green, report=blue)
  - Raw YAML inside `<pre>` block with `<code>` syntax (plain text this cycle; highlighting in CYCLE-06)
  - Mod-author comment if present
- Empty state: "No AutoMod rules yet. Click 'Generate' to create your first."
- Error state per error code (PERMISSION_DENIED, NOT_FOUND, RATE_LIMITED)

**Acceptance:**
- Opens against test sub with existing config → renders all rules as cards
- Opens against fresh sub → shows "create wiki" CTA, clicking creates wiki, then renders empty state
- Permission denied → shows "Grant wiki permission to AutoMod Copilot in mod tools → Manage Mod Permissions"
- Screen reader: each card has accessible label including action type

---

## Tests for Cycle 02

### Unit tests

**File**: `src/__tests__/automod-parser.test.ts` (minimum 15 cases)

Required test cases:
1. Parses single submission rule
2. Parses single comment rule
3. Parses multi-document config with `---` separators
4. Preserves `# comment` above rule as `rule.comment`
5. Handles `author.account_age: "< 7 days"` as predicate
6. Handles `body (includes-word)` operator
7. Handles regex predicate with `(?i)` flag
8. Handles negation prefix `~body`
9. Handles compound author predicate (account_age + karma)
10. Handles multiple actions in single rule
11. Malformed rule mid-config → adds to errors, doesn't crash
12. Empty config string → returns `{ rules: [], errors: [], totalLines: 0 }`
13. `ruleId` is stable across whitespace differences
14. Round-trip: serialize(parse(input)) preserves semantics
15. Serialize preserves rule order

**File**: `src/__tests__/wiki.test.ts` (mocked `ctx.reddit` and `ctx.redis`)

Required cases:
1. `writeAutoModConfig` creates Redis backup before wiki write
2. After 4 writes, only 3 backups remain in Redis
3. `WIKI_NOT_FOUND` thrown when wiki page doesn't exist
4. `WIKI_PERMISSION_DENIED` thrown on 403 from Reddit
5. `restoreBackup` reads Redis key and writes back

### E2E tests

**File**: `e2e/current-rules.spec.ts`

⚠️ Devvit E2E is via `devvit playtest`. Playwright tests run against the deployed webview iframe URL. Document the workflow in `TESTING.md`.

Required cases:
1. Open app in test sub with seeded config → "Current Rules" view shows N rule cards (N matches fixture count)
2. Open in sub without wiki → "Create wiki page" button visible → clicking creates page

### Manual verification
1. `devvit playtest <test-sub-with-config>` → open app → all current rules visible as cards
2. `devvit playtest <test-sub-no-config>` → "create wiki" flow works
3. Write a rule, then check Redis backup exists via Devvit debug log

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0 with min 15 parser tests + 5 wiki tests passing
- [ ] `npm run test:e2e` exits 0 with both specs passing
- [ ] Manual verification on test sub with seeded config: all rules render correctly
- [ ] Manual verification on fresh sub: create-wiki flow works
- [ ] Backup mechanism verified: 4 writes leave 3 backups in Redis
- [ ] All commits prefixed `cycle-02:`
- [ ] `/codex review` returns no `severity: high` findings
- [ ] `BLOCKERS.md` empty
