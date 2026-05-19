# ROADMAP.md — AutoMod Copilot

> **AutoMod, in natural language.**

6-cycle execution plan calibrated for YOLO-mode Claude Code execution with human verification. Cycles are strictly sequential — each builds on the previous.

## Timing model

Each cycle = one execution day, not one calendar day:

- **4–5 hours wall-clock per cycle** (Claude Code YOLO execution: ~3h) + (human verification + `/codex review` + fix findings: ~1–2h)
- **6 cycles → 6 execution days** (~28 hours total)
- **Internal target**: complete CYCLE-06 by **2026-05-24** (3 days of buffer before the **2026-05-27 18:00 PDT** hackathon deadline)
- **Buffer covers**: Devvit surprises, demo video re-takes, submission writeup polish, judge feedback if app gets reviewed early

This is a YOLO-mode plan. Cycles are designed to be fully executed by Claude Code with the cycle file as the only context needed. Human gate at the end of each cycle: review the diff, run `/codex review`, verify exit criteria, then proceed or fix.

---

## Cycle Overview

| # | Cycle | Exec Day | Wall-clock | Complexity | Risk |
|---|---|---|---|---|---|
| 01 | Devvit Foundation + BYOK | 1 | 4–5h | Low | Medium (first-time Devvit setup) |
| 02 | Import Current Config + Wiki I/O | 2 | 5–6h | Medium | ⚠️ High (wiki edits are user-visible) |
| 03 | Rule Explainer (YAML → Natural Language) | 3 | 4–5h | Medium | Medium (Claude hallucinations) |
| 04 | Rule Generator (Natural Language → YAML) | 4 | 4–5h | Medium | Medium (Claude hallucinations) |
| 05 | Dry-Run Engine | 5 | 6–8h | High | High (matcher correctness) |
| 06 | Polish + Demo + Submit | 6 | 4–6h | Low | Medium (submission deadline) |
| — | **Buffer** | 7 | as needed | — | Risk absorption |

**Total budget**: ~28–35 hours of focused execution + verification across 6 days. CYCLE-05 is the long pole (more code, more tests). CYCLE-02 is the operational gate (wiki write permissions must work day 2 or the whole plan stalls — see BLOCKERS.md template for early-exit protocol).

**User journey order rationale:** import & understand existing config FIRST (the "I just inherited this monster" use case), THEN add new rules. Matches the slogan: "AutoMod, in natural language." — you read in natural language before you write in natural language.

---

## CYCLE-01: Devvit Foundation + BYOK

**Goal:** Bootstrap a Devvit Web app that installs in a test subreddit, exposes a mod-only menu item, registers BYOK settings, and loads a "hello" webview UI.

**Delivers:**
- Devvit project scaffolded with TypeScript + React + Tailwind
- BYOK settings registered (`claude-api-key`, `claude-model`, `dry-run-sample-size`)
- Mod menu item: "Open AutoMod Copilot" (subreddit context, mod-only)
- Webview shell rendering with shadcn/ui base components
- App installs in test sub via `devvit playtest`
- Vitest + Playwright + Biome configured

**Definition of Done:**
- [ ] `devvit playtest <test-sub>` deploys app without errors
- [ ] Settings page at `developers.reddit.com/apps/automod-copilot` shows 3 fields
- [ ] Menu item appears in mod tools only (not for non-mods)
- [ ] Clicking menu item opens webview showing "AutoMod Copilot — connected to r/<sub>"
- [ ] `npm run test` passes (0 tests, infra only)
- [ ] `npm run typecheck` clean
- [ ] `/codex review` clean

---

## CYCLE-02: Import Current Config + Wiki I/O

**Goal:** Import the subreddit's existing AutoModerator wiki page on first open. Parse its YAML into structured `AutomodRule[]`. Display all current rules as a scrollable list (raw YAML this cycle; natural-language in CYCLE-03). Safe write-back with Redis-backed revision history.

**Delivers:**
- `src/server/wiki.ts` — `readAutoModConfig()`, `writeAutoModConfig(yaml, reason)`, `ensureAutoModWikiExists()`, backup/restore
- `src/shared/automod-parser.ts` — YAML → `AutomodRule[]` with multi-document `---` support
- `src/shared/types.ts` — `AutomodRule`, `Predicate`, `Action`, `ParseResult` interfaces
- "Backup before write" mechanism: stores last 3 revisions in Redis with 30-day TTL
- Webview shell with "Current Rules" view (raw YAML cards) + sidebar nav (other tabs disabled until later cycles)
- Bootstrap flow: if sub has no wiki page, offers to create one

**Definition of Done:**
- [ ] Parser handles all 10+ rule shapes in `fixtures/sample-config.yml`
- [ ] `writeAutoModConfig` creates Redis backup BEFORE writing (verified test)
- [ ] After 4 writes, only 3 most recent backups remain (pruning verified)
- [ ] All wiki writes include revision reason "[AutoMod Copilot] {reason}"
- [ ] Round-trip: parse → serialize → parse produces structurally identical `AutomodRule[]`
- [ ] Unit tests: min 15 parser cases + 5 wiki cases passing
- [ ] E2E: mod opens app on seeded sub → sees all current rules listed
- [ ] E2E: mod opens app on fresh sub → create-wiki flow works
- [ ] `/codex review` clean

---

## CYCLE-03: Rule Explainer (YAML → Natural Language)

**Goal:** First half of "AutoMod, in natural language." Mod opens app, sees their current rules → one click translates every rule to natural language. Side-by-side: YAML left, explanation right.

**Delivers:**
- `src/server/claude.ts` — Anthropic SDK wrapper, BYOK from settings, typed errors per HTTP status
- `src/server/prompts.ts` — `EXPLAINER_SYSTEM_PROMPT` with 4 few-shot canonical examples, strict 3-section output format
- `src/server/explainer.ts` — `explainRule()`, `explainAllRules()` with Redis caching (30-day TTL) and parallel execution capped at 5 concurrent
- `src/webview/components/RuleExplainer.tsx` — "Explain all current" + paste-mode for one-off rules
- `src/webview/components/ExplanationCard.tsx` — side-by-side YAML + Triggers/Action/Why
- Token usage telemetry in Redis (`metrics:tokens:explain`)

**Definition of Done:**
- [ ] Paste 5 sample rules from fixtures → all return human-readable, accurate explanations
- [ ] Cache hit on second explanation: 0 Claude API calls (verified)
- [ ] `explainAllRules` with 10 rules, 1 fails → returns 10 results, 1 with error code, no exception thrown
- [ ] Concurrency: max 5 in-flight Claude calls (verified via mock counter)
- [ ] All error states have distinct UI (not generic "something went wrong")
- [ ] E2E: full happy path "Explain all current rules" against seeded sub
- [ ] Unit tests: min 10 explainer cases + 2 prompts cases passing
- [ ] `/codex review` clean

---

## CYCLE-04: Rule Generator (Natural Language → YAML)

**Goal:** Second half of "AutoMod, in natural language." Mod describes a rule in natural language. Claude generates valid AutoMod YAML. Validator catches hallucinations. User previews + appends to wiki.

**Delivers:**
- `src/server/prompts.ts` (append) — `GENERATOR_SYSTEM_PROMPT` with 8 few-shot examples + verbatim AutoMod schema reference
- `src/shared/automod-validator.ts` — Zod schema enumerating ALL valid predicates/operators/actions; rejects hallucinated fields
- `src/server/generator.ts` — `generateRule()` with one retry on validation failure
- `src/webview/components/RuleGenerator.tsx` — intent textarea, generated YAML preview, auto-explain of generated rule, append-to-wiki action
- Cross-feature: "Dry-run this rule first" button (handoff to CYCLE-05 panel)
- Metrics: `metrics:generations:total`, `metrics:generations:valid`, `metrics:generations:retried`

**Definition of Done:**
- [ ] "Filter posts from users with < 7 days account age" produces YAML with `type: submission`, `author.account_age: "< 7 days"`, `action: filter`
- [ ] Validator rejects 5 known-bad outputs in `fixtures/bad-yaml.yml`
- [ ] One retry on validation failure (verified via mock)
- [ ] `# UNSUPPORTED:` Claude response bubbles up as actionable error
- [ ] Append mode: existing rules preserved, new rule added at end (NOT overwrite)
- [ ] All error states distinct UI
- [ ] E2E: type intent → generate → append → see new rule in Current Rules with highlight
- [ ] Unit tests: min 15 validator + 8 generator cases passing
- [ ] `/codex review` clean

---

## CYCLE-05: Dry-Run Engine (Feature 3)

**Goal:** The killer feature. Fetch last N posts/comments from the subreddit. Run a draft rule against historical content. Show "this rule would have caught these N items" with previews.

**Delivers:**
- `src/server/posts.ts` — `fetchRecentPosts(limit)`, `fetchRecentComments(limit)`
- `src/shared/automod-matcher.ts` — predicate-matching engine
  - Supported predicates: `author.account_age`, `author.karma`, `author.combined_karma`, `body`, `title`, `domain`, `url`, `is_link`, `is_self`
  - Supported operators: `includes`, `includes-word`, `starts-with`, `ends-with`, `full-text`, `regex`, comparison operators (`<`, `>`, `<=`, `>=`)
- `src/webview/components/DryRunPanel.tsx` — rule selector + run button + results list
- Result item shows: post title/comment excerpt, author, why-matched (which predicate)
- ⚠️ Performance: matcher must process 100 items in <2 seconds

**Definition of Done:**
- [ ] Rule "account_age < 7 days" correctly identifies all matching items from `fixtures/sample-posts.json`
- [ ] Rule with `body: ["includes-word"]` correctly matches case-insensitive word boundaries
- [ ] Rule with regex predicate correctly handles `(?i)` flag
- [ ] Matcher unit tests: 20+ cases covering each predicate type
- [ ] Performance test: 100 items processed in <2000ms
- [ ] UI shows match count + per-item "why matched" reason
- [ ] E2E test: run dry-run on a real rule, see results
- [ ] Documented limitations in README (which predicates are NOT supported)
- [ ] `/codex review` clean

---

## CYCLE-06: Polish + Demo + Submit

**Goal:** Ship-ready state. All flows have loading/error/empty states. Dark mode parity. Demo video recorded. Submission writeup filed.

**Delivers:**
- Loading states on every async action
- Error boundary at App root
- Dark mode parity check (Reddit's native dark mode)
- Empty states with helpful copy (no API key set, no rules yet, no matches)
- README.md for App Directory listing with screenshots
- Demo video (2–3 minutes) covering all 3 features
- Submission writeup with: project impact, target communities, evaluation criteria narrative
- Smoke test: full user journey from fresh install to all 3 features used
- Final `devvit upload` of submission build

**Definition of Done:**
- [ ] Smoke test passes: install → set API key → generate rule → explain rule → dry-run rule → commit to wiki — all in one session, no errors
- [ ] Lighthouse-equivalent check on webview: no console errors, no failed network requests
- [ ] Dark mode verified: switch Reddit to dark, every UI element legible
- [ ] Demo video uploaded to YouTube/Vimeo, link in submission
- [ ] Devpost submission filed with all required fields
- [ ] Final commit tagged `v1.0.0-hackathon-submission`
- [ ] `/codex review` clean on entire codebase
