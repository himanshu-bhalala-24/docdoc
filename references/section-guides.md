# Section Content Guides

Content guidance for each Domain Brief section. Read the relevant guide when writing each transition section.

---

## T1: Legacy Platform Summary

**Goal:** Give anyone reading the brief a clear picture of how this domain works today and what's broken.

**Tone:** Descriptive, factual. Document the current state without judgment, then let pain points speak for themselves.

**Length:** 2–4 pages.

### CURRENT DATA FLOW — what to cover
- Start from the user's perspective: what do they do, what do they see?
- Walk through the backend: what happens after the user acts?
- Name the key systems and domains this touches (in business terms)
- Note timing: real-time vs. batch vs. scheduled
- Include a diagram — this is the most important visual in the document

### CURRENT PAIN POINTS — what to cover
Prioritize pain points by impact. Good pain points are specific:

✅ "Report generation takes 45+ seconds for portfolios with >50 projects, causing users to abandon the page"
❌ "Reports are slow"

Categories to check:
- Performance and reliability
- UX confusion or friction
- Data quality or accuracy issues
- Integration failures or manual workarounds
- Scalability limits
- Compliance or audit gaps

### KEY TABLES / OBJECTS — what to cover
Focus on business-meaningful objects, not just database table names:
- What business concept does each object represent?
- What are the key fields/facts stored?
- How do objects relate to each other?
- Which are highest volume or most critical?

If you don't have schema access, describe objects in business terms and mark for Engineering review.

---

## T1D: Data Engineering — Legacy

**Goal:** Preserve institutional knowledge about the legacy data layer so the 3.0 data engineering team doesn't rediscover problems.

**Tone:** Technical but accessible. Assume the reader is a data engineer who wasn't on the original team.

**Length:** 1–3 pages.

### CURRENT DATA OBJECTS & TABLES — what to cover
Go deeper than T1's schema summary:
- ETL pipelines that feed this domain
- Reporting tables and materialized views
- Data warehouse objects (if applicable)
- Export/import formats used

### KEY JOINS & EXCLUSIONS — what to cover
Document the non-obvious connections:
- "Project data joins through portfolio_id, NOT project_id — historical quirk from 2019 migration"
- "Reporting domain excludes archived portfolios by default — filter is in the view, not the API"
- Cross-domain dependencies that aren't obvious from the schema

### LEGACY CAVEATS — what to cover
These save future teams from painful discoveries:
- "deleted_at is NULL for 3% of records due to a 2021 bug — never fixed"
- "Currency values stored as integers (cents) in table X but decimals in table Y"
- "Historical data before 2020 uses a different ID format"

### OPTIMIZATION WISHLIST — what to cover
Capture institutional memory about what people wanted but couldn't get:
- Performance improvements that were scoped out
- Data model changes that were debated but deferred
- Reporting enhancements that stakeholders requested repeatedly

---

## T2: OneWELL Change Impact

**Goal:** Create a single source of truth for what's changing in this domain during the 2.0 → 3.0 transition.

**Tone:** Structured, status-aware. Clearly distinguish what's decided from what's still open.

**Length:** 2–4 pages.

### CONFIRMED CHANGES (LOCKED) — what to cover
Only include changes that are truly locked — signed off by product and engineering leadership.

For each change:
- **What:** Clear description of the change
- **Why:** Business or technical rationale
- **Impact:** Who/what is affected
- **Source:** Link to decision record, PRD, or ticket if available

### CHANGES IN FLIGHT — what to cover
Work that is actively happening but not yet finalized:
- Current design status
- Expected decision date
- Key stakeholders involved
- What's blocking a final decision

### CHANGES UNDER DISCUSSION — what to cover
Ideas on the table but not yet committed:
- Who proposed it
- What problem it solves
- Estimated effort/complexity
- Why it hasn't been decided yet

**Important:** Keep these three categories strictly separated. Mixing confirmed and speculative changes creates confusion during migration planning.

---

## T3: Migration Considerations

**Goal:** Give migration engineers and product owners a clear map of what moves, what transforms, and what's unresolved.

**Tone:** Analytical, precise. This section directly informs migration planning and sprint prioritization.

**Length:** 2–5 pages.

### MAPS CLEANLY — what to cover
Celebrate the easy wins:
- 1:1 data mappings
- Unchanged workflows
- Integrations that carry over without modification

Be specific: "[Legacy table] → [3.0 table], direct field mapping, no transformation."

### NEEDS TRANSFORMATION — what to cover
The hard work. For each item:
- Current state (what exists in 2.0)
- Target state (what it becomes in 3.0)
- Transformation type: data mapping / logic rewrite / UX redesign / API change
- Complexity: Low (scripted) / Medium (engineering effort) / High (redesign required)
- Dependencies: what must be done first

### GAPS / DECISIONS NEEDED — what to cover
The blockers. For each:
- What's missing or unresolved
- Business impact of not deciding
- Suggested owner (team or role)
- Deadline or dependency (e.g., "Must decide before Sprint 14")

A healthy T3 section has mostly "Maps Cleanly" items, some "Needs Transformation," and a short, actionable "Gaps" list.

---

## T4: Transition Policy Notes

**Goal:** Document one-time rules that only apply during the cutover window.

**Tone:** Authoritative, time-bound. These are policies, not suggestions.

**Length:** 0.5–1 page.

### What to cover
- **Dual-write periods:** When both systems accept writes
- **Read-only windows:** When legacy becomes read-only
- **Data freeze dates:** When legacy data stops changing
- **Reconciliation procedures:** How to verify data integrity post-migration
- **Rollback triggers:** Conditions that would trigger a rollback
- **Communication plan:** Who gets notified and when
- **Support escalation:** How to handle issues during cutover

If no policies exist yet, don't fabricate them. State clearly that policies are pending and list what decisions are needed.

---

## T5: Brainstorming & Possible Futures

**Goal:** Preserve institutional knowledge and creative ideas that aren't in scope for 3.0 but shouldn't be lost.

**Tone:** Informal, expansive. This is the one section where rough notes are welcome.

**Length:** 0.5–2 pages.

### What to cover
- Feature ideas from user research or stakeholder workshops
- Technical improvements that were descoped
- Integration opportunities identified but deferred
- "Wouldn't it be cool if..." ideas from the team
- Links to Miro boards, workshop outputs, or design explorations
- Competitive features or industry trends worth watching

### What NOT to cover
- In-scope 3.0 features (those belong in T2)
- Current pain points (those belong in T1)
- Migration items (those belong in T3)

This section is a parking lot for the future. Keep it lightweight and honest.
