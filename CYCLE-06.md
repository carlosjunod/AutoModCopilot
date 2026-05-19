# CYCLE-06 — Polish, Demo, Submit

**Cycle**: 06 of 06
**Name**: Polish, Demo, Submit
**Dependencies**: CYCLE-05
**Complexity**: Low
**Estimated**: 1 execution day (4–5h YOLO + verification)

---

## Goal

Ship-ready state. All flows have polished loading/error/empty states. Dark mode parity. Demo video recorded. Devpost submission filed. Final smoke test covers full user journey.

Hackathon deadline: **2026-05-27 18:00 PDT**. Internal target: complete this cycle by **2026-05-24** to leave 3 days of buffer for judge feedback, demo retakes, or last-minute fixes. No new features. Polish only.

---

## Tasks

### Task 6.1 — Loading state audit

**Files**: all files in `src/webview/components/`

**Requirements:**
- Every async action has a visible loading state within 200ms
- Loading states are not generic spinners — they describe the action: "Reading current rules...", "Asking Claude...", "Scanning last 100 items..."
- Buttons that trigger async actions become disabled during loading
- No layout shift when loading state appears/disappears

**Acceptance:**
- Click any button that triggers async work → loading state appears within 200ms (measured via Playwright `waitForSelector`)
- No "dead click" possible — buttons disable during their action
- E2E test: `e2e/loading-states.spec.ts` verifies loading visible for each major flow

---

### Task 6.2 — Error state audit

**Files**: all components + `src/webview/components/ErrorBoundary.tsx`

**Requirements:**
- Top-level `<ErrorBoundary>` wraps `<App>`, catches render errors
- Every typed error code from server has a corresponding UI treatment:
  | Code | UI treatment |
  |---|---|
  | `SETTINGS_NOT_CONFIGURED` | Banner: "Set your Claude API key in app settings" + link |
  | `CLAUDE_AUTH_FAILED` | Banner: "Claude API key invalid. Update in settings." |
  | `CLAUDE_RATE_LIMITED` | Toast: "Rate limited by Claude. Try in a minute." + retry button |
  | `CLAUDE_API_ERROR` | Toast: "Claude unavailable. Try again." + retry |
  | `WIKI_NOT_FOUND` | Empty state: "Create your AutoMod wiki" CTA |
  | `WIKI_PERMISSION_DENIED` | Banner: "Grant wiki permission to AutoMod Copilot" + instructions |
  | `WIKI_RATE_LIMITED` | Toast: "Reddit rate limited. Try in a minute." |
  | `YAML_PARSE_FAILED` | Inline: "Invalid YAML at line N: <message>" |
- Generic catch: "Something went wrong" with "Copy error details" button for bug reports

**Acceptance:**
- Manually trigger each error code → UI shows correct treatment
- ErrorBoundary catches a deliberate `throw` in a component → fallback UI shown, not white screen
- "Copy error details" copies a JSON object with timestamp, error code, and stack

---

### Task 6.3 — Empty state polish

**Components:**
- `CurrentRulesView`: "No AutoMod rules yet. Click Generate to create your first." + Generate button
- `RuleGenerator`: empty textarea has illustrative placeholder
- `RuleExplainer`: "Select a rule from Current Rules, or paste YAML below."
- `DryRunPanel`: "Select a rule to test against recent posts."
- Each empty state has helpful copy AND a primary CTA

**Acceptance:**
- Fresh install (no rules, no API key) → every view has a helpful empty state, never blank screen
- E2E test verifies empty states render

---

### Task 6.4 — Dark mode parity

**File**: `src/webview/styles/globals.css`

**Requirements:**
- Reddit's dark mode triggers via CSS or `prefers-color-scheme`
- Every UI element legible in both modes
- No hardcoded colors (use Tailwind tokens or CSS variables)
- Cards have visible borders in both modes (don't disappear into background)

**Acceptance:**
- Manual: switch Reddit to dark mode, open app, navigate every view. Every text element is readable. Every card has visible border. No "white blob on white" or vice versa.
- Playwright screenshot diff: capture each view in light + dark, store baselines

---

### Task 6.5 — YAML syntax highlighting

**File**: `src/webview/components/YAMLPreview.tsx`

**Requirements:**
- Add lightweight highlighter (prismjs or shiki-lite). NOT a full Monaco editor.
- Highlights: keys, strings, numbers, comments, document separators
- Both light and dark themes
- Bundle size impact: <50kb gzipped (verify with build output)

**Acceptance:**
- Generated YAML in `RuleGenerator` shows highlighted
- Current rules in `CurrentRulesView` show highlighted
- Build size check: webview bundle <500kb total

---

### Task 6.6 — Telemetry dashboard (mod-only debug view)

**File**: `src/webview/components/TelemetryView.tsx`

**Behavior:** Hidden debug view (accessible via Ctrl+Shift+D or settings) showing:
- Total generations, explanations, dry-runs
- Token usage (input + output)
- Cache hit rates
- Average latencies
- Backup count

**Acceptance:**
- Ctrl+Shift+D toggles view
- All metrics pulled from Redis counters set in earlier cycles
- Refresh button updates in-place

---

### Task 6.7 — README for App Directory

**File**: `README.md`

**Required sections:**
- Title + slogan: "AutoMod Copilot — AutoMod, in natural language."
- One-paragraph description
- 3 screenshots (Explainer, Generator, Dry Run)
- Features list
- How it works (BYOK, no-server architecture)
- Installation instructions
- Supported AutoMod predicates (and explicitly unsupported)
- Privacy: "Your Claude API key is stored encrypted on Reddit's infrastructure. AutoMod Copilot never sees your key in plaintext."
- License (MIT)
- Repo link, hackathon submission link

**Acceptance:**
- Renders correctly on the Devvit App Directory page
- All screenshots load
- Privacy section is accurate (verify against actual Devvit secrets behavior)

---

### Task 6.8 — Demo video

**Deliverable:** 2–3 minute video uploaded to YouTube (unlisted) + link in submission

**Required shots:**
1. Open mod tools, click "AutoMod Copilot" (5s)
2. Set Claude API key in settings (10s)
3. View Current Rules — show raw YAML rules (10s)
4. Click "Explain all" — show natural-language explanations appear (25s)
5. Click "Generate" — type intent in English, generate YAML, show side-by-side validation (25s)
6. **Multilingual hero moment**: switch `output-language` setting to Spanish → "Explain all" again → SAME rules now in Spanish; then generate a new rule by typing intent in Portuguese, show valid YAML output (30s) — this is the demo's anchor
7. Click "Dry-run this rule" — show results with "would have caught these 12 items" with per-item "why matched" detail (25s)
8. Click "Commit to wiki" — show success, switch to Current Rules, new rule highlighted (10s)
9. Closing: slogan card "AutoMod, in natural language." (5s)

**Acceptance:**
- Video <3 minutes
- All 9 shots present, including the multilingual hero moment (shot 6)
- Audio: clear narration OR captions
- Uploaded as unlisted YouTube link

---

### Task 6.9 — Devpost submission

**Deliverable:** Submission filed at https://mod-tools-migration.devpost.com/

**Required fields:**
- App link: `developers.reddit.com/apps/automod-copilot`
- Reddit username(s)
- Category: "Best New Mod Tool"
- Project description (long form, see template below)
- Project Impact: 1–3 target communities + how they benefit
- Video link

**Project description template:**
```
## What it does
AutoMod Copilot brings AutoModerator into natural language — in any language.
Read your current rules. Generate new rules by typing what you want, in English,
Spanish, Portuguese, French, German, or Japanese. Test rules against the last
100 posts before committing — see exactly what would have been caught.

## The problem
74.5% of mods report friction in their moderation workflows (CHI 2026). AutoMod's
YAML syntax gatekeeps non-technical mods, who either avoid configuring it or copy
configs they don't fully understand. Inherited configs go un-audited for years.
The problem compounds for non-English communities, where mods work in YAML in a
second language while moderating content in their first.

## Three features, one slogan
1. **Read** your config in natural language (Explainer — auto-detects language)
2. **Write** new rules from natural-language intent in any supported language
3. **Test** rules against real recent content before committing (Dry-Run Engine)

## Architecture
- Devvit Web app, fully native to Reddit
- BYOK: each subreddit uses its own Claude API key — zero operational cost to us
- Validator catches Claude hallucinations before YAML reaches the wiki
- Redis-backed revision history: every wiki edit creates a 30-day rollback point
- Multilingual by design: few-shot prompts include English + Spanish + Portuguese
  + French examples; Claude's native multilingual handling does the rest

## Target communities
- r/ModSupport (5K mods) — onboarding tool for new mods inheriting complex configs
- Small subs (<10K members) — where the moderator-to-content ratio makes automation
  critical but technical bandwidth is limited
- Non-English communities (r/Brasil, r/argentina, r/de, r/france, r/japan, and
  thousands more) — where mods can now author and audit AutoMod rules in their
  native language for the first time

## Ecosystem impact
First Devvit-native tool that combines natural-language authoring with
predicate-level dry-run testing. First moderation tool on Reddit — Devvit or
otherwise — that operates natively in non-English languages. No existing tool
provides either capability, let alone both.
```

**Acceptance:**
- All fields completed in Devpost
- Submission status: "Submitted" before 2026-05-27 18:00 PDT
- Screenshot the confirmation page and save to repo as `submission-confirmation.png`

---

### Task 6.10 — Final smoke test

**File**: `e2e/smoke.spec.ts`

**Test:** Complete user journey from fresh install to all features used, in one session.

**Steps (each MUST pass):**
1. App installed in fresh test sub (no AutoMod wiki, no Claude key set)
2. Open app → "Set API key" banner visible
3. Set Claude API key in settings → return to app → banner gone
4. "Create wiki" CTA visible → click → wiki created → empty state shown
5. Click "Generate" → type "filter posts from accounts under 7 days" → Generate → YAML appears, valid badge
6. Click "Dry-run first" → switch to Dry Run panel with rule loaded
7. Run dry-run → results appear (may be empty on fresh sub, that's OK — verify "0 matches" empty state)
8. Click "Commit anyway" → switch to Current Rules → 1 rule visible
9. Click "Explain all" → explanation appears for the rule
10. Open settings → verify backup count is 1 (the create-wiki action)
11. Generate a second rule → commit → 2 rules visible
12. Open Telemetry (Ctrl+Shift+D) → verify counters show 2 generations, 1+ explanation, 1 dry-run

**Acceptance:**
- All 12 steps pass in single Playwright run
- Run takes <5 minutes total (sets a CI budget)
- Failed step produces clear error pointing to which task's deliverable is broken

---

## Tests for Cycle 06

### Unit tests
None new — this cycle is polish, not new logic. All previous tests must continue to pass.

### E2E tests

- `e2e/smoke.spec.ts` — full journey (task 6.10)
- `e2e/loading-states.spec.ts` — verifies loading visible for every async action
- `e2e/error-states.spec.ts` — triggers each error code, verifies UI treatment
- `e2e/empty-states.spec.ts` — verifies every view's empty state

### Manual verification
- Light mode: complete smoke test journey manually
- Dark mode: complete smoke test journey manually
- Both desktop and mobile (Reddit's responsive webview)

---

## Cycle Exit Criteria

- [ ] `npm run typecheck` exits 0
- [ ] `npm run lint` exits 0
- [ ] `npm run test` exits 0 — ALL previous tests still passing
- [ ] `npm run test:e2e` exits 0 — including smoke, loading, error, empty state specs
- [ ] Manual smoke test in light mode: all 12 steps pass
- [ ] Manual smoke test in dark mode: all 12 steps pass
- [ ] Demo video uploaded, link captured
- [ ] Devpost submission filed with confirmation screenshot saved
- [ ] README.md complete and validated on App Directory page
- [ ] Final build uploaded via `devvit upload`
- [ ] Git tag created: `git tag v1.0.0-hackathon-submission && git push --tags`
- [ ] `/codex review` returns no `severity: high` findings on entire codebase (not just diff)
- [ ] `BLOCKERS.md` empty

---

## Post-Submission (not part of cycle, but documented)

After submission, the app may need updates if a hackathon judge requests a fix. Keep the test sub deployed. Monitor r/Devvit and the hackathon Discord for judge feedback. Do NOT add new features post-submission deadline — only respond to bugs.
