# DECISIONS.md — AutoMod Copilot

Architecture decisions, ruled-out alternatives, tradeoffs, and product assumptions. Each entry follows: **Decision → Why → Alternatives ruled out → Tradeoffs accepted**.

---

## D1 — Platform: Devvit Web (not Devvit Blocks)

**Decision**: Build using Devvit Web (standalone React webview + Node backend), not Devvit Blocks (custom Reddit-tag UI).

**Why**: Three-feature scope with side-by-side YAML/explanation views, syntax highlighting, dropdowns, and complex form state needs full React. Blocks' limited primitive set (`<vstack>`, `<button>`, etc.) would force us into a degraded UI. Developer also has strong React/TypeScript fluency — zero learning curve cost.

**Alternatives ruled out:**
- **Devvit Blocks**: too constrained for the dry-run results table and side-by-side explainer view.
- **External web app + Reddit OAuth**: defeats the hackathon's "Devvit ecosystem" criterion. Also adds OAuth complexity we don't need.

**Tradeoffs accepted:**
- Webview iframe is slightly heavier to load than Blocks-native UI (~500kb gzip vs ~50kb).
- Cannot embed in feed; user must explicitly open via menu item. Acceptable since this is a mod tool, not a content widget.

---

## D2 — AI Provider: Anthropic Claude (not OpenAI)

**Decision**: Use Anthropic Claude (default `claude-sonnet-4-5-20250929`, configurable) via the official SDK.

**Why**:
- Developer's hands-on expertise with Anthropic SDK and prompt patterns
- Claude's tool-use and JSON-mode are reliable for structured output (YAML schema adherence)
- Anthropic's content policies less likely to refuse moderation-adjacent prompts (e.g., explaining a rule that catches slurs)

**Alternatives ruled out:**
- **OpenAI GPT-4/5**: comparable capability, but no clear advantage and switching cost.
- **Self-hosted model (Llama, etc.)**: zero infra, BYOK pattern means we don't host inference. Out of scope.

**Tradeoffs accepted:**
- Mods who only have OpenAI credits can't use the app. Future: add OpenAI provider option (post-hackathon).
- Bill goes to the mod's Anthropic account. They control quality/cost via model setting.

---

## D3 — Cost Model: BYOK (Bring Your Own Key)

**Decision**: Each subreddit that installs the app must provide its own Claude API key via Devvit settings (`scope: "installation"`, `isSecret: true`).

**Why**:
- Zero operational cost to the developer — sustainable indefinitely.
- Mods retain control over which model (Haiku vs Sonnet vs Opus) and what they spend.
- Aligns with Devvit's recommended pattern for installation-scoped secrets.

**Alternatives ruled out:**
- **Shared key (scope: "app")**: developer pays for all usage across all installations. Cost-prohibitive past 10 active subs.
- **Server proxy with rate-limited free tier**: requires running a server, undermining the Devvit-native pitch and adding complexity outside scope.

**Tradeoffs accepted:**
- Adoption friction: mods must sign up at console.anthropic.com and paste a key before first use. Onboarding UX must make this clear.
- Smaller mod teams who can't get a key are excluded. Mitigation: clear empty-state copy explaining the free tier.

---

## D4 — Cycle Ordering: Explainer Before Generator

**Decision**: Build the YAML→English Explainer (CYCLE-03) before the English→YAML Generator (CYCLE-04).

**Why**:
- Matches the user journey: install → import existing config → understand it → then add new rules.
- The "I just inherited this monster config" use case is more common than "I'm starting from scratch."
- Explainer is also lower-risk technically (no validation gauntlet on Claude's output, just plain text).
- Demo flow becomes more compelling: show the user what they ALREADY have in natural language, then show how easy adding more is.

**Alternatives ruled out:**
- **Generator first**: was the original plan. Decided against because importing existing rules first matches the slogan ("AutoMod, in natural language") symmetrically.

**Tradeoffs accepted:**
- Demo can't show end-to-end create flow until CYCLE-04. Acceptable; the explainer demos well on its own.

---

## D5 — Storage Pattern: Redis-Backed Wiki Backups, Not Git

**Decision**: Before every wiki write, snapshot the current config to Devvit Redis at `backup:{sub}:{timestamp}` with 30-day TTL. Keep last 3 per sub.

**Why**:
- Reddit wiki has its own revision history (you can revert via Reddit UI), but it's not easily accessible to a Devvit app or mods unfamiliar with wiki UX.
- Redis is included with Devvit free of charge, no extra setup.
- 30-day window is enough for "oops, undo that" without bloating storage.

**Alternatives ruled out:**
- **Git-backed**: requires external storage and OAuth complexity. Out of scope.
- **Devvit KV store only (no Redis)**: KV store has stricter size limits. Wiki YAML can be 50–500kb, fits Redis better.
- **No backups, rely on Reddit wiki history**: too easy for a mod to wreck their config and not know how to recover.

**Tradeoffs accepted:**
- Only 3 backups per sub: if a mod makes 4 edits without verifying each, the earliest is gone. Mitigation: docs encourage checking each diff.
- 30-day TTL: not a long-term archive. Acceptable.

---

## D6 — Dry-Run Predicate Coverage: Subset, Documented

**Decision**: Support a documented subset of AutoMod predicates in the dry-run matcher (account/karma/email/body/title/domain/url/is_self/is_link). Explicitly NOT supporting `parent_submission.*`, `reports`, `set_*` actions, `comment_count`.

**Why**:
- The supported subset covers ~80% of real-world AutoMod rules (estimated from analysis of `sample-config.yml` + public configs).
- Unsupported predicates would require additional API fetches (parent post hydration) or post-hoc data (reports count) that complicate the matcher significantly.
- Better to ship a correct subset than a flaky superset.

**Alternatives ruled out:**
- **Full predicate coverage**: stretch goal, would push CYCLE-05 from ~7h to 20h+ of work. Doesn't fit hackathon budget.
- **No dry-run at all**: would lose the killer differentiator.

**Tradeoffs accepted:**
- Some rules can't be fully dry-run-tested. Mitigation: when a rule contains unsupported predicates, we surface this clearly in the report rather than silently matching only on supported parts.

---

## D7 — Validation Library: Zod (not custom)

**Decision**: Use Zod 3.x for the AutoMod schema validator.

**Why**:
- Industry standard, type-safe by design
- Error messages are good out-of-the-box
- Bundle size acceptable (~12kb gzipped)

**Alternatives ruled out:**
- **Custom validator**: rebuilding 70+ predicate types and operators in a hand-rolled validator wastes time we don't have.
- **Joi**: heavier, less TypeScript-friendly.
- **JSON Schema + Ajv**: more verbose, less ergonomic for this use case.

**Tradeoffs accepted:**
- Adds a dependency. Acceptable for the value.

---

## D8 — UI Library: shadcn/ui Copy-In (not npm dep)

**Decision**: Manually copy required shadcn/ui components (`button.tsx`, `card.tsx`, etc.) into `src/webview/components/ui/`. Do NOT install shadcn as an npm dependency.

**Why**:
- shadcn's recommended usage pattern (it's not designed as an npm package).
- Full control over each component — can edit them for Devvit-specific styling needs.
- No version-lock issues; we own the code.

**Alternatives ruled out:**
- **Radix UI directly**: shadcn already gives us styled Radix primitives. Going to raw Radix means re-doing the styling work.
- **Material UI / Mantine / Chakra**: heavier, opinionated styling that fights with Reddit's native look.

**Tradeoffs accepted:**
- Have to manually update components if upstream shadcn improves. Acceptable; we're shipping once.

---

## D9 — No `.env` File for App Runtime

**Decision**: All runtime configuration lives in `Devvit.addSettings(...)`. No `.env` file is read by the deployed app.

**Why**:
- Devvit doesn't support traditional env vars at runtime — secrets MUST go through `Devvit.addSettings({ isSecret: true })`.
- Forcing `.env` use would mean inventing a fragile workaround.
- `ctx.settings.get(...)` is the correct, secure pattern per Devvit docs.

**Alternatives ruled out:**
- **Embed secrets in the bundle**: catastrophic security failure (any user could decompile the webview).
- **External secret service (Vault, Doppler)**: overkill, and requires running infra we don't have.

**Tradeoffs accepted:**
- Local dev mirrors production: there's no dev-mode override for secrets. To test, you must run `devvit playtest` and set settings on the test sub. Acceptable; matches Devvit's intended workflow.

---

## D10 — Append-Only Wiki Writes (No Mass Rewrite)

**Decision**: When the generator adds a new rule, append it to the wiki as a new `---`-separated block. Never rewrite the entire wiki page from parsed `AutomodRule[]`.

**Why**:
- Preserves whitespace, comments, and formatting choices of the existing config exactly as the mod team wrote them.
- Reduces risk of regression bugs introduced by serializer drift (parser → serializer round-trip is never byte-perfect with YAML).
- Mods can trust that the app only ever ADDS — never silently changes existing rules.

**Alternatives ruled out:**
- **Full rewrite from parsed state**: cleaner code path but high risk of mangled formatting that mods will notice.
- **Allow edits to existing rules**: out of scope for v1. Future feature.

**Tradeoffs accepted:**
- Can't reorder existing rules via the app. Can't edit existing rules via the app. Both are acceptable for v1 — mods can edit manually.

---

## Product Assumptions

These are unverified but reasonable assumptions baked into the product. Document them so the agent doesn't second-guess.

1. **Mods are willing to BYOK.** Anthropic's free tier covers light usage; serious mods have budget. If false, we lose adoption — but free-tier coverage of even 10 generations per day is plenty for most subs.
2. **Natural language input can be in any language Claude supports well** (English, Spanish, Portuguese, French, German, Japanese tier-1; others best-effort). Our few-shot prompts include multilingual examples to anchor the model. The slogan "AutoMod, in natural language" is honest: a Brazilian mod can type "remover posts com links de afiliados" and get valid YAML. UI strings (buttons, labels) remain English-only for v1 — localizing UI is deferred.
3. **Subreddits have <500 active recent posts to scan.** Dry-run sample size capped at 500. Higher-traffic subs would need pagination, out of scope.
4. **Mods won't run the app concurrently with another mod editing the wiki.** Conflict resolution is "last write wins, backups available." Real-time multi-mod coordination is out of scope.
5. **Reddit's Devvit infra is reliable enough for a hackathon demo window.** Devvit is in beta. If Reddit has an outage on submission day, we have no fallback.
6. **The dry-run matcher's predicate subset (~80% coverage) is good enough for first-impression demos.** If a judge happens to test a rule using an unsupported predicate, we surface it clearly. We rely on the bulk-of-cases-work argument.
7. **shadcn/ui dark-mode tokens will look acceptable inside Reddit's webview.** Reddit's webview iframe may have CSS conflicts. Mitigation: aggressive `:where()` and high-specificity overrides in `globals.css`.

---

## D11 — Slogan & Positioning: "Natural Language", Not "Plain English"

**Decision**: Use the slogan "AutoMod, in natural language." (not "in plain English"). Treat multilingual input as a first-class feature, not a side-effect.

**Why**:
- Claude is genuinely multilingual; "plain English" undersells what the product can do.
- The hackathon's Ecosystem Impact criterion rewards reach. Reddit has massive non-English communities (r/Brasil, r/argentina, r/de, r/france, r/japan, etc.) whose mods have the same AutoMod pain plus the additional cognitive load of working in YAML in a second language.
- "Natural language" is the industry-standard term for what we're building. Frames the product as an NL interface, not a translation layer.
- Cost to deliver: near zero. Few-shot prompts include 2–3 non-English examples; the rest is Claude's native capability.

**Alternatives ruled out:**
- **"Plain English"**: tighter and more emotional, but inaccurate. Would have to either localize the slogan per market or admit it's English-only.
- **"AutoMod, sin YAML"**: too negative (defines by absence), too narrow.
- **"AutoMod, that speaks your language"**: too marketing-y, less crisp.

**Tradeoffs accepted:**
- UI strings (buttons, error messages, settings labels) remain English-only for v1. Mods working in non-English subs will read English UI but get explanations and write rules in their language. Acceptable tradeoff for hackathon scope; UI localization is a v2 task.
- Few-shot prompts grow ~25% in tokens (multilingual examples added). Mitigated by Claude's 200k context window — non-issue.
- Quality of explanations/generations may vary by language. Tier-1: English, Spanish, Portuguese, French, German, Japanese. Other languages: best-effort, no quality guarantee.

---

## Open Decisions (deferred to post-hackathon)

These are explicit non-decisions — they're conscious deferrals, not gaps.

- **UI string localization** (buttons, labels, error messages): defer. Input multilingual is in scope; UI strings remain English-only for v1.
- **OpenAI provider support**: defer.
- **Mass rule edit/reorder**: defer.
- **Subreddit analytics dashboard**: defer.
- **Auto-suggested rules based on recent removals**: defer (interesting, possible v2 killer feature).
- **Team accounts / shared rule library across subs a mod manages**: defer.
- **Quality benchmarking across languages**: defer. v1 trusts Claude's multilingual baseline; no per-language evaluation harness.
