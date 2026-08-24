## Working with Claude Sonnet 5

**Effort & thinking**
- Effort defaults to `high`; use `xhigh` for the hardest coding/agentic tasks, `max` for no-limit capability, `low`/`medium` only for scoped, latency-sensitive work.
- Adaptive thinking is ON by default (no manual `budget_tokens` — it 400s). Fix shallow reasoning by raising effort, not by prompting around it.
- Leave headroom in `max_tokens`: thinking + tools + response share one budget, and the new tokenizer emits ~30% more tokens than Sonnet 4.6, so old limits may truncate.
- No `temperature`/`top_p`/`top_k` (returns 400) — steer tone and variety through the prompt instead.

**Instruction following (literal)**
- Sonnet 5 follows instructions literally and won't generalize or infer unstated requests. State scope explicitly: e.g. "Apply this to every section, not just the first."
- Verbosity self-calibrates to task complexity. To constrain it, prefer positive examples ("Provide concise, focused responses; keep examples minimal") over "don't do X."

**Tools & progress**
- More agentic by default — reaches for tools and self-verifies more. With thinking OFF it's less likely to use tools, so add an explicit nudge.
- Drop old scaffolding like "summarize progress every 3 tool calls"; it now gives good interim updates on its own.

**Code review**
- Literalism can lower recall: it honors "only high-severity" / "don't nitpick" and drops findings below the bar. For coverage, instruct: "Report every issue, including low-severity or uncertain ones; a later step filters. Include confidence + severity per finding."

## Frontend / Design with Sonnet 5

- Sonnet 5 defaults to a consistent "house" visual style on open-ended briefs — fine for marketing, wrong for dashboards, dev tools, fintech, healthcare, enterprise.
- Generic negatives ("don't use that color," "make it clean") just swap one fixed palette for another. Instead, do one of:
    1. **Give a concrete spec** — exact hex palette, typeface, radius, spacing, section layout. It follows precise specs faithfully.
    2. **Ask it to propose options first** — "Before building, propose 4 distinct directions (bg hex / accent hex / typeface + one-line rationale), let me pick, then build only that." This is the recommended way to get variety since `temperature` is unavailable.
- Anti-"AI slop" directive to keep in the system prompt:

<frontend_aesthetics>
NEVER use generic AI aesthetics: overused fonts (Inter, Roboto, Arial, system fonts),
cliched schemes (purple gradients on white/dark), predictable layouts, cookie-cutter
components. Use unique fonts, cohesive themes, and animations for micro-interactions.
</frontend_aesthetics>

