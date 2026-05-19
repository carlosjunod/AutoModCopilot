# CYCLE-04 — Rule Generator (Natural Language → YAML)

**Cycle**: 04 of 06
**Name**: Rule Generator (Natural Language → YAML)
**Dependencies**: CYCLE-03
**Complexity**: Medium
**Estimated**: 1 execution day (4–5h YOLO + verification)

---

## Goal

The second half of the "AutoMod, in natural language" promise. Mod describes a rule in natural language. Claude generates valid AutoMod YAML. Validator catches hallucinations. User previews + commits to wiki — appending to existing config, not overwriting.

Mods who arrive via "I want to filter spam from new accounts" can ship the rule without ever reading YAML docs.

---

## Tasks

### Task 4.1 — Generator prompt

**File**: `src/server/prompts.ts` (append)

**Required exports:**
```typescript
export const GENERATOR_SYSTEM_PROMPT: string;
export function buildGeneratorMessages(userIntent: string): ClaudeMessage[];
```

**Prompt requirements:**
- System prompt: "You convert natural language moderation intent into valid AutoModerator YAML. The user's intent may be in any language — interpret semantically, do NOT translate the intent first. AutoMod YAML keywords (`type`, `action`, `author`, etc.) are always English; only the user's natural-language input may vary by language."
- Strict output contract: **YAML only, no markdown fences, no commentary, no explanation**. The output must be parseable as YAML on its own.
- Include the official AutoMod schema reference inline (predicate names, operators, action types) — sourced verbatim from https://www.reddit.com/wiki/automoderator/full-documentation
- Few-shot: 8 canonical examples covering different patterns, presented as `<user intent>` → `<YAML output>` pairs. **Mix languages in examples** to teach the model that intent language is irrelevant:
  1. EN: "Filter posts from accounts under 7 days old" → submission + account_age
  2. ES: "Bloquear posts con karma menor a 100" → submission + karma threshold
  3. EN: "Remove comments linking to bit.ly" → comment + domain
  4. PT: "Remover posts com 'compre agora' no título" → submission + title keyword
  5. EN: case-insensitive body regex
  6. FR: "Approuver les commentaires des modérateurs" → comment + author conditions
  7. EN: Self-post requirement
  8. EN: Negation example (`~body`)
- Explicit constraint: "Use ONLY predicates listed in the schema above. If the user's intent requires a predicate that doesn't exist, return:
  ```yaml
  # UNSUPPORTED: <reason in user's input language>
  ```
  and nothing else."
- Optional `# comment` line at top of generated YAML: a 1-line comment in the user's input language describing the rule (so future explainer auto-detect can match the language).

**Acceptance:**
- Prompt exists as constant
- Few-shot uses real schema syntax (validated by running each example through `automod-parser.ts` and getting zero errors)
- Multilingual: Spanish intent "filtra posts de cuentas con menos de 7 días" produces structurally equivalent YAML to English intent "filter posts from accounts under 7 days old"
- Generated YAML includes a leading mod-comment in the user's input language
- Length cap documented in code comment (target: <4500 tokens to leave room for response — multilingual few-shot is slightly heavier)

---

### Task 4.2 — Hallucination-proof schema validator

**File**: `src/shared/automod-validator.ts`

**Function signature:**
```typescript
import { z } from 'zod';

export const AutomodRuleSchema: z.ZodSchema<AutomodRule>;

export interface ValidationResult {
  valid: boolean;
  errors: Array<{ path: string; message: string }>;
  warnings: Array<{ path: string; message: string }>;
}

export function validateGeneratedYaml(yaml: string): ValidationResult;
```

**Behavior requirements:**
- Build Zod schema enumerating ALL valid predicate field names, operators, and action types (lifted verbatim from AutoMod docs).
- Reject any predicate field not in the enum (this catches Claude inventing `author.has_email` etc.).
- Reject any operator not in the enum.
- Reject `action` values outside `['remove', 'filter', 'approve', 'report', 'spam']`.
- Warnings for valid-but-suspicious patterns: empty value arrays, overly broad regex (e.g., `.*`).
- If YAML doesn't parse: return `{ valid: false, errors: [{ path: 'yaml', message: 'parse_error: ...' }] }`.

**Acceptance:**
- Validates all rules in `sample-config.yml` as `valid: true`
- Rejects synthesized bad YAML in `__tests__/fixtures/bad-yaml.yml` (build this fixture with 5 known invalid shapes)
- Warning fires on `body: [".*"]` (broad regex)

---

### Task 4.3 — Generator service

**File**: `src/server/generator.ts`

**Function signature:**
```typescript
export async function generateRule(
  ctx: Devvit.Context,
  userIntent: string
): Promise<{
  yaml: string;
  validation: ValidationResult;
  attempt: number;
}>;
```

**Behavior requirements:**
- Calls Claude with `GENERATOR_SYSTEM_PROMPT` + user intent.
- Validates output with `validateGeneratedYaml`.
- If invalid AND attempt < 2: retry once with appended message: `"Your previous output failed validation: <errors>. Output corrected YAML only."`
- If still invalid: return result with `validation.valid: false`, let UI handle.
- Track generation metrics in Redis: `metrics:generations:total`, `metrics:generations:valid`, `metrics:generations:retried`.
- ⚠️ Reject if Claude returned `# UNSUPPORTED:`: bubble up the reason in `validation.errors`.

**Acceptance:**
- Input "filter posts from users with less than 7 days account age" produces YAML with `type: submission`, `author.account_age: "< 7 days"`, `action: filter`
- Invalid output triggers retry (verify via Claude mock returning bad-then-good)
- `# UNSUPPORTED:` response surfaces as validation error with the reason text
- Metrics increment correctly

---

### Task 4.4 — Rule Generator UI

**File**: `src/webview/components/RuleGenerator.tsx`

**Component behavior:**
- Top: large textarea, placeholder: "Describe the rule you want. Example: 'Filter posts from accounts under 7 days old that contain affiliate links.'"
- "Generate" button (disabled while empty or generating)
- Loading state: spinner + "Generating..." text + cancel button
- Result panel:
  - Generated YAML in syntax-highlighted `<pre>` (use `prismjs` or similar lightweight highlighter)
  - Natural-Language re-explanation (calls `explainRule` automatically — confirms generation matched intent)
  - Validation badge: ✓ Valid / ⚠ Warnings / ✗ Invalid
  - If valid: "Append to AutoMod config" button (writes to wiki, NOT overwrites — appends as new `---` block)
  - If invalid: shows errors, "Try again" button
- After successful commit: success toast, switches view to "Current Rules" with the new rule highlighted

**Acceptance:**
- Happy path: type intent → click Generate → YAML appears → click Append → wiki updated → switch to Current Rules → new rule highlighted (flash animation)
- Invalid path: when Claude returns junk, validation badge shows ✗ with specific error
- Cancel mid-generation: in-flight request aborted, UI returns to clean state
- Wiki write failure: error toast, generated YAML preserved in UI (user can copy manually)

---

### Task 4.5 — Update App nav

**File**: `src/webview/App.tsx`

Enable "Generate" nav item. Connect to `RuleGenerator` component.

**Acceptance:**
- Clicking "Generate" in sidebar switches main view
- Nav state preserved when switching between views (textarea contents don't reset on tab switch)

---

## Tests for Cycle 04

### Unit tests

**File**: `src/__tests__/automod-validator.test.ts` (minimum 15 cases)

Required:
1. Validates every rule in `sample-config.yml` as valid
2. Rejects rule with invented predicate field (`author.has_email`)
3. Rejects rule with invalid operator (`super-fuzzy-match`)
4. Rejects rule with invalid action (`mute-author`)
5. Warning on `body: [".*"]`
6. Warning on empty value array
7. Parse error returns valid: false with path 'yaml'
8. Compound predicate validates correctly
9. Negation prefix `~body` validates
10. Regex predicate with `(?i)` validates
11. Multi-action rule validates
12. All 5 bad-yaml fixtures fail validation with specific errors
13. Comparison operators validate: `<`, `>`, `<=`, `>=`, `==`
14. Account age with various time units validates ("7 days", "2 weeks", "1 year")
15. Action with reason field validates

**File**: `src/__tests__/generator.test.ts` (minimum 8 cases)

Required:
1. Happy path: valid intent → valid YAML
2. Invalid first attempt triggers retry
3. After 2 invalid attempts, returns invalid result without 3rd retry
4. `# UNSUPPORTED:` Claude response becomes validation error
5. Metrics incremented on success
6. Metrics incremented on retry
7. Claude error bubbles up correctly (not swallowed)
8. Empty user intent throws `EMPTY_INTENT` before calling Claude

### E2E tests

**File**: `e2e/generator.spec.ts`

Required:
1. Happy path: type "filter spam from new accounts" → Generate → see YAML → click Append → see success toast → "Current Rules" shows new rule
2. Invalid intent path: type "do something weird" → Generate → see error UI with specific message
3. Cancel mid-generation: click Generate, immediately click Cancel → UI returns to clean state

### Manual verification
1. Generate 10 different rules from intents like "block crypto spam", "require 100 karma to post", "filter posts older than X". Verify all produce valid, working YAML.
2. Commit a generated rule, then run `devvit playtest` and post matching content in test sub. Verify AutoMod fires the rule.

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0 with min 15 validator + 8 generator tests passing
- [ ] `npm run test:e2e` exits 0
- [ ] Manual: 10 generated rules verified valid and behaviorally correct on test sub
- [ ] Append mode confirmed: existing rules preserved, new rule added at end
- [ ] Backup created in Redis before each wiki write (regression check from CYCLE-02)
- [ ] Cancel + abort flow works without leaking requests
- [ ] All commits prefixed `cycle-04:`
- [ ] `/codex review` returns no `severity: high` findings
- [ ] `BLOCKERS.md` empty
