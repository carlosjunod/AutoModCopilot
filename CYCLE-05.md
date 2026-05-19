# CYCLE-05 — Dry-Run Engine

**Cycle**: 05 of 06
**Name**: Dry-Run Engine
**Dependencies**: CYCLE-04
**Complexity**: High
**Estimated**: 1 execution day (6–8h YOLO + verification, longest cycle)

---

## Goal

The killer feature. Mod selects a rule (existing or just-generated) and runs it against the last N posts/comments from the subreddit. Result: "This rule would have caught these 12 items." Each match shows the content excerpt, the author, and which predicate triggered the match.

No other tool — Devvit-native or external — does this. It's the differentiator for the hackathon.

---

## Tasks

### Task 5.1 — Recent content fetcher

**File**: `src/server/posts.ts`

**Function signatures:**
```typescript
export interface FetchedItem {
  kind: 'post' | 'comment';
  id: string;
  author: {
    name: string;
    accountAgeDays: number;
    postKarma: number;
    commentKarma: number;
    combinedKarma: number;
    isApproved: boolean;
    hasVerifiedEmail: boolean;
  };
  title?: string;          // posts only
  body: string;
  domain?: string;         // posts with link only
  url?: string;
  isSelf?: boolean;
  isLink?: boolean;
  permalink: string;
  createdAt: number;
}

export async function fetchRecentItems(
  ctx: Devvit.Context,
  subredditName: string,
  limit: number
): Promise<FetchedItem[]>;
```

**Behavior requirements:**
- Fetches both posts and comments, interleaved by `createdAt` desc
- For each, hydrate full author info via `ctx.reddit.getUserById(...)`
- ⚠️ Author hydration is the bottleneck — Reddit rate limits. Batch + cache:
  - Cache author info in Redis at `author:{userId}` with TTL 1 hour
  - Cache hit ratio target: >70% on repeated dry-runs
- Honor `dry-run-sample-size` setting (default 100, cap 500)
- Skip deleted authors (`[deleted]`) — author info unavailable, can't evaluate author predicates

**Acceptance:**
- Returns 100 items from test sub when limit=100
- Includes mix of posts and comments
- Author info populated for non-deleted authors
- Second call within 1 hour: >70% cache hits on author info
- Items sorted by `createdAt` desc

---

### Task 5.2 — Predicate matcher

**File**: `src/shared/automod-matcher.ts`

**Function signatures:**
```typescript
export interface MatchResult {
  item: FetchedItem;
  matched: boolean;
  matchedPredicates: Array<{
    field: string;
    operator: string;
    expectedValue: string | number | string[];
    actualValue: string | number;
    reason: string;     // human-readable: "account age was 3 days, rule requires < 7 days"
  }>;
}

export function matchRule(rule: AutomodRule, item: FetchedItem): MatchResult;
export function matchRuleBatch(rule: AutomodRule, items: FetchedItem[]): MatchResult[];
```

**Predicates to support (MVP):**

| Field | Operators |
|---|---|
| `author.account_age` | `<`, `>`, `<=`, `>=`, `==` (with time units: days, weeks, months, years) |
| `author.post_karma` | `<`, `>`, `<=`, `>=`, `==` |
| `author.comment_karma` | `<`, `>`, `<=`, `>=`, `==` |
| `author.combined_karma` | `<`, `>`, `<=`, `>=`, `==` |
| `author.is_approved` | `==` (true/false) |
| `author.has_verified_email` | `==` (true/false) |
| `body` | `includes`, `includes-word`, `starts-with`, `ends-with`, `full-text`, `full-exact`, `regex` |
| `title` | same as `body` (posts only) |
| `domain` | `includes`, `==`, list match |
| `url` | `includes`, `regex` |
| `is_self` | `==` (true/false) |
| `is_link` | `==` (true/false) |

**Predicates EXPLICITLY NOT supported in MVP (documented in README):**
- `parent_submission.*` (would require additional fetches)
- `reports` count predicates (post-hoc, not historical)
- `set_*` actions (transformations, not matches)
- `comment_count` thresholds

**Behavior requirements:**
- Rule with multiple predicates: ALL must match (AND logic, per AutoMod semantics)
- Rule with negation prefix `~`: invert match
- Regex predicates: respect `(?i)` flag, otherwise case-sensitive
- `includes-word`: word boundary aware (uses `\b` regex internally)
- `full-exact`: case-sensitive string equality
- `full-text`: case-insensitive string equality
- ⚠️ Performance: matcher must process 100 items in <2 seconds
- For unsupported predicate: mark item as `matched: false` AND attach `matchedPredicates: [{ reason: 'UNSUPPORTED_PREDICATE: <name>' }]` so UI can warn

**Acceptance:**
- All 20+ unit test cases pass (see Tests section)
- Performance test: 100 items × rule with 3 predicates → <2000ms
- AND logic verified: 3 predicates, only 2 match → matched: false
- Negation verified: rule with `~body: ["spam"]` matches items WITHOUT "spam" in body

---

### Task 5.3 — Dry-run orchestrator

**File**: `src/server/dryrun.ts`

**Function signature:**
```typescript
export interface DryRunReport {
  ruleId: string;
  itemsScanned: number;
  itemsMatched: number;
  matches: MatchResult[];   // only the matched ones
  unsupportedPredicates: string[];
  durationMs: number;
  fetchCacheHitRate: number;
}

export async function dryRunRule(
  ctx: Devvit.Context,
  rule: AutomodRule
): Promise<DryRunReport>;
```

**Behavior requirements:**
- Fetches items via `fetchRecentItems` honoring `dry-run-sample-size` setting
- Runs `matchRuleBatch` against fetched items
- Filters results to matched-only for return
- Tracks performance metrics and surfaces them in report
- If rule contains unsupported predicates: report includes them as `unsupportedPredicates`, run proceeds with supported predicates only

**Acceptance:**
- Dry-run on rule "account_age < 7 days" against test sub returns all matching items
- Report includes accurate `itemsScanned`, `itemsMatched`, `durationMs`
- Unsupported predicates surfaced to user, not silently dropped
- Test sub with seeded posts (5 from new accounts, 5 from old) → exactly 5 matches

---

### Task 5.4 — Dry-Run Panel UI

**Files**:
- `src/webview/components/DryRunPanel.tsx`
- `src/webview/components/MatchResultRow.tsx`

**`DryRunPanel.tsx` behavior:**
- Top: rule selector — dropdown of current rules (parsed from wiki) OR "paste a draft rule" textarea
- "Run dry-run" button
- Loading state: progress bar showing "Fetching N items..." → "Matching..." → "Done"
- Result header: "Rule would have caught X of Y items in last Z hours"
- Unsupported predicate warning banner (if any)
- List of `MatchResultRow` components

**`MatchResultRow.tsx` behavior:**
- Card layout per match:
  - Item type badge (Post/Comment)
  - Title (posts) or first 100 chars of body (comments)
  - Author name + key stats (account age, karma)
  - Permalink (opens in new tab)
  - "Why matched" section: each predicate's actual vs expected
- Score color: red border (would remove), yellow (would filter), green (would approve)

**Acceptance:**
- Dropdown lists all current rules from wiki
- Paste mode accepts raw YAML and runs against it
- Results render within 2s of "Run" click (assuming sample size 100)
- Each match shows accurate "why matched" detail
- Permalink opens correct Reddit URL
- Empty matches: "No items in last N would have triggered this rule. ✓"
- Performance budget visible in subtle footer: "Scanned 100 items in 1.4s (84% cache hits)"

---

### Task 5.5 — Update App nav

**File**: `src/webview/App.tsx`

Enable "Dry Run" nav item. Connect to `DryRunPanel`.

**Acceptance:**
- Clicking "Dry Run" in sidebar switches main view
- Selecting a rule from "Current Rules" view has "Run dry-run on this rule" button that pre-selects it in Dry Run panel

---

### Task 5.6 — Cross-feature integration: dry-run a just-generated rule

**File**: `src/webview/components/RuleGenerator.tsx` (modify)

After successful generation but BEFORE committing to wiki, offer "Dry-run this rule first" button. Switches to Dry Run panel with the draft rule pre-loaded. After dry-run, user returns to generator with option to commit or refine.

**Acceptance:**
- Generate rule → "Dry-run first" button visible
- Click → switches to Dry Run panel with rule loaded
- Run dry-run → results show → "Back to generator" returns to RuleGenerator with rule still in preview
- "Commit anyway" button on Dry Run panel writes to wiki without returning

---

## Tests for Cycle 05

### Unit tests

**File**: `src/__tests__/automod-matcher.test.ts` (minimum 25 cases)

Required (predicate coverage):
1. `account_age < 7 days` matches 3-day account
2. `account_age < 7 days` does NOT match 10-day account
3. `account_age <= 7 days` matches 7-day account
4. `post_karma < 100` matches 50 karma user
5. `combined_karma > 1000` matches 5000 karma user
6. `is_approved == true` matches approved author
7. `has_verified_email == false` matches unverified author
8. `body includes "spam"` (case-sensitive) matches body containing "spam"
9. `body includes "spam"` does NOT match body containing "SPAM"
10. `body includes-word "test"` matches "this is a test"
11. `body includes-word "test"` does NOT match "testing"
12. `body starts-with "URGENT"` matches "URGENT: read this"
13. `body ends-with "?"` matches "is this a question?"
14. `body regex "(?i)buy now"` matches "BUY NOW limited offer"
15. `title full-exact "Daily Discussion"` matches exactly that title
16. `title full-text "daily discussion"` matches "Daily Discussion" (case insensitive)
17. `domain == "shady.example"` matches that domain
18. `domain` list match `[bit.ly, tinyurl.com]` matches bit.ly
19. `is_self == true` matches self-posts only
20. `is_link == true` matches link posts only
21. Negation `~body: ["safe-word"]` matches items WITHOUT "safe-word"
22. AND logic: rule with 2 predicates, only 1 matches → matched: false
23. AND logic: rule with 2 predicates, both match → matched: true
24. Unsupported predicate marks item with reason 'UNSUPPORTED_PREDICATE'
25. Performance: 100 items × 3-predicate rule completes in <2000ms

**File**: `src/__tests__/dryrun.test.ts`

Required (minimum 8):
1. End-to-end dry-run with seeded items returns correct match count
2. Report includes accurate `itemsScanned`, `itemsMatched`, `durationMs`
3. Unsupported predicate surfaces in `unsupportedPredicates` array
4. Cache hit rate accurately calculated
5. Sample size limit honored (settings=50 → scans 50 items)
6. Empty subreddit: report has zero matches, no errors
7. Rule with only unsupported predicates: returns warning, zero matches
8. Concurrent dry-runs on different rules don't interfere

**File**: `src/__tests__/posts.test.ts`

Required (minimum 5):
1. `fetchRecentItems` returns interleaved posts + comments
2. Items sorted by createdAt desc
3. Deleted authors filtered out
4. Cache hit on author info after first call
5. Honors limit parameter exactly

### E2E tests

**File**: `e2e/dryrun.spec.ts`

Required:
1. Select rule from dropdown → run → see matches with "why" details
2. Paste raw YAML → run → see matches
3. Run dry-run on rule with unsupported predicate → see warning banner
4. End-to-end: generate rule in Generator → "Dry-run first" → see results → "Back to generator" → "Commit" → confirm wiki updated

### Manual verification
1. On test sub with realistic posting activity: dry-run "account_age < 7 days" rule. Manually verify 3-5 matches are accurate (cross-check against user profiles).
2. Dry-run a regex rule. Manually verify regex behavior matches expectations.
3. Stress: set sample size to 500, run dry-run. Verify <10s end-to-end.

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0 with min 25 matcher + 8 dryrun + 5 posts tests passing
- [ ] `npm run test:e2e` exits 0
- [ ] Manual: 3 different rule types dry-run against test sub with verified accuracy
- [ ] Performance: 100 items processed in <2s (verified via test + manual)
- [ ] Performance: 500 items processed in <10s (manual)
- [ ] Unsupported predicates surfaced to user, never silently dropped
- [ ] Cross-feature flow (Generate → Dry-run → Commit) works end-to-end
- [ ] README updated with documented limitations on unsupported predicates
- [ ] All commits prefixed `cycle-05:`
- [ ] `/codex review` returns no `severity: high` findings
- [ ] `BLOCKERS.md` empty
