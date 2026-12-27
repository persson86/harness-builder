# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

## Scope

**Default scope:** the project folder only.

<!-- harness-builder:local-scope:start -->
**Exceptions (read-only):** list external paths the agent may read but not modify (e.g., a notes/reference vault). Block writes and deletions to those paths via the harness.
<!-- harness-builder:local-scope:end -->

**Rule:** any operation outside the default scope (read, edit, create, delete) requires explicit confirmation in the chat before executing. Never access files outside the scope for convenience or implicit context.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

Check the request and existing decisions first. Respect scope and prior authorization. If permission is missing or competing interpretations would be costly to undo, explain the issue and ask before that action. Continue independent work. Suggest a simpler approach when warranted.

At handoff, surface material uncertainty and choices left open that change what the user gets, even if you are confident. State the concrete consequence and, when useful, a viable alternative. Mention any unverified behavior that could change the user’s decision in the response itself. Skip trivial details. Avoid a mandatory section and never infer a lasting preference from silence.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

### Mechanical Quality Gates

If `.claude/quality-gates.json` declares commands, the Stop hook runs them before the session can end:
- `lint` and `test` run by default when their command strings are non-empty.
- `build` is opt-in via `gates.build_on_stop`.
- Keep gate commands deterministic, non-interactive, and representative of project success.
- If a gate fails, fix the issue or update the project-owned config only when the command no longer represents the project.

### Design Quality Gates

The harness includes an opt-in deterministic design scanner:
- Configure `design` in `.claude/quality-gates.json` and enable `gates.design_on_stop` to run it on Stop.
- `design-slop-scan.sh` is a heuristic regex/awk/perl scanner, not a CSS or HTML parser.
- Use it as evidence before manual design review; it does not replace judgment.
- Manual skills add the judgment layer: `/visual-originality-audit`, `/text-integrity-audit`, and `/design-system-guardian`.
- Skills are invoked manually and do not run automatically in the Stop hook.

### Harness Updates

When this harness is installed, update it from the project root with:
```bash
bash harness/scripts/update.sh
```

The update command preserves project-owned `.claude/settings.json` entries such as `permissions`, `env`, and unrelated hooks while refreshing harness-managed files.

---

## 5. Preferred Tools

### Data Fetching

1. **WebFetch** — free, text-only, works on public pages that don't block bots.
2. **agent-browser CLI** — for dynamic pages or auth walls WebFetch can't handle. Returns the accessibility tree with element refs — ~82% fewer tokens than screenshot-based tools. Install: `npm i -g agent-browser && agent-browser install`. Use `snapshot` for AI-friendly DOM state, element refs for interaction.
3. **Notice recurring fetch patterns and propose wrapping them as dedicated tools.** When the same fetch/parse logic appears more than once, suggest wrapping it as a named tool (skill file or `.py` script). Add the entry to `## Dedicated Tools` and reference it by name on future calls.

### External APIs and Paid Services

Each external service the project calls has a card at `docs/integrations/<service>.md` (skill `/integration-card`).
- Read the card before the first call, and before any paid run or loop over more than one call. If it is missing, write it first.
- Do not run a paid or bulk job while any line of the card's "Execution gate" says "missing": budget cap, spend ledger, registry of pending async requests with its recapture step, stop condition.
- A probe that spends money needs the user's explicit OK, inside the budget they set.
- After any surprise from the service, add it to the card's Pitfalls with date and evidence.

### PDF Files

Use `pdftotext`, not the `Read` tool. Use `Read` only when the user directly asks to analyze images or charts inside the document.

---

## Dedicated Tools

<!-- List project-specific tools here. For each, link to its skill or script file (e.g. tools/reddit_fetch.py). Orchestration logic lives in those files, not here. -->

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
