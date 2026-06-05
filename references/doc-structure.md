# Domain Brief Structure Reference

This file defines the complete section-by-section template for generated Domain Brief documentation. Read this before planning any document. The structure matches the OneWELL Domain Brief format used during the Platform 2.0 → 3.0 transition.

---

## Document Overview

A Domain Brief documents a single domain's legacy state, planned changes, migration path, and transition policies. All sections are **temporary** — they exist to support the 2.0 → 3.0 transition and should be archived once the domain is live and stable.

**Filename pattern:** `[Domain Name] Domain Brief.docx`

---

## Transition Sections Banner

**Always include at the top of the document.**

```
Heading 1: TRANSITION SECTIONS (T1–T5)

[normal, bold]: ⚠  IMPORTANT
[normal]: ⚠  These sections are temporary. They document the legacy state, the delta from 2.0 → 3.0, and migration considerations. Archive once the domain is live and stable.
```

---

## T1. Legacy Platform Summary

**Heading 1:** `T1. Legacy Platform Summary`

**Intro paragraph (normal):**
Summary of current platform experience — UX, data flow, pain points, schema.

### Subsections (ALL CAPS labels as normal paragraphs)

#### CURRENT DATA FLOW
Describe how this domain works today. Include:
- User-facing experience and workflows
- Backend processing and data movement
- Key triggers and outcomes
- Integration touchpoints with other domains

**Visual:** Embed a current-state data flow diagram here.

#### CURRENT PAIN POINTS
Bullet list of observed pain points. For each:
- What the problem is
- Who is affected
- Business or technical impact
- Severity or frequency (if known)

Format:
```
•  [Pain point description]
•  [Pain point description]
```

#### KEY TABLES / OBJECTS IN CURRENT SCHEMA
Inventory of the domain's data model in the legacy system. For each table/object:
- Name
- What it contains
- Key relationships to other objects
- Approximate volume or importance

Populate with Engineering input where possible. Mark unknowns as "To be confirmed with Engineering."

#### SCREENSHOTS / DIAGRAMS
Embed visual representations of the current system:
- Data flow diagram (required)
- UX screenshots or wireframe descriptions (if available)
- Architecture context diagram (if helpful)

Caption each figure: `Figure N: [Description]`

---

## T1D. Data Engineering — Legacy

**Heading 2:** `T1D. Data Engineering — Legacy`

**Intro paragraph (normal):**
Context on what existed in the legacy data infrastructure for this domain — for reference during the 3.0 build.

### Subsections (ALL CAPS labels)

#### CURRENT DATA OBJECTS & TABLES
Bullet list of data objects and tables:
```
•  [Table or object name: what it contains]
•  [Table or object name: what it contains]
```

#### KEY JOINS & EXCLUSIONS
How this domain's data connected to others in the legacy system:
- Primary join paths between tables/objects
- Cross-domain dependencies
- Known exclusions or quirks in data relationships
- ETL or reporting dependencies

#### LEGACY CAVEATS
Known data quality issues, historical decisions, or quirks:
- Data quality problems and their impact
- Historical decisions that affect interpretation
- Known inconsistencies or workarounds
- Technical debt in the data layer

#### OPTIMIZATION WISHLIST (LEGACY)
Improvements that were wanted but never built in the old system:
```
•  [Improvement item — why it was wanted, what it would have solved]
•  [Improvement item]
```

Useful context for informing the 3.0 design.

---

## T2. OneWELL Change Impact

**Heading 1:** `T2. OneWELL Change Impact`

**Intro paragraph (normal):**
What is changing from Platform 2.0 → 3.0.

### Subsections (ALL CAPS labels)

#### CONFIRMED CHANGES (LOCKED)
Changes that are decided and locked. For each:
- What is changing
- Why (rationale)
- Impact on users, data, or integrations

```
•  [Confirmed change]
•  [Confirmed change]
```

#### CHANGES IN FLIGHT
Changes currently being designed or built but not yet locked:
- What is being worked on
- Current status
- Expected decision timeline
- Dependencies or blockers

```
•  [Change in flight — status]
•  [Change in flight — status]
```

#### CHANGES UNDER DISCUSSION
Changes proposed but not yet committed:
- What is being considered
- Who is involved in the decision
- Open questions
- Potential impact if adopted

```
•  [Discussion item — open question]
•  [Discussion item — open question]
```

---

## T3. Migration Considerations

**Heading 1:** `T3. Migration Considerations`

**Intro paragraph (normal):**
What maps cleanly, needs transformation, or has no equivalent.

### Subsections (ALL CAPS labels)

#### MAPS CLEANLY
Legacy elements that transfer directly to 3.0 with minimal or no changes:
- Data objects that map 1:1
- Workflows that remain the same
- Integrations that carry over

```
•  [Element]: maps to [3.0 equivalent] — [notes]
•  [Element]: maps to [3.0 equivalent] — [notes]
```

#### NEEDS TRANSFORMATION
Legacy elements that require modification during migration:
- What exists today
- What it becomes in 3.0
- Transformation required (data mapping, logic change, UX redesign)
- Complexity estimate (low / medium / high)

```
•  [Legacy element] → [3.0 target]: [transformation needed]
•  [Legacy element] → [3.0 target]: [transformation needed]
```

#### GAPS / DECISIONS NEEDED
Items with no clear 3.0 equivalent or unresolved decisions:
- What exists in 2.0 with no 3.0 plan
- Decisions that must be made before migration
- Who owns the decision
- Risk if left unresolved

```
•  [Gap or decision]: [context] — Owner: [team/person]
•  [Gap or decision]: [context] — Owner: [team/person]
```

---

## T4. Transition Policy Notes

**Heading 1:** `T4. Transition Policy Notes`

**Intro paragraph (normal):**
One-time-only rules that apply at cutover.

List transition policies as they are decided. For each policy:
- What the rule is
- When it applies (cutover window, first N days, etc.)
- Who it affects
- Rationale

```
•  [Policy description]
•  [Policy description]
```

Examples of transition policies:
- Dual-write periods during cutover
- Read-only windows for legacy data
- Grace periods for deprecated features
- Data reconciliation procedures
- Rollback triggers and procedures

If no policies are decided yet, state: "No transition policies decided yet. To be updated as cutover planning progresses."

---

## T5. Brainstorming & Possible Futures

**Heading 1:** `T5. Brainstorming & Possible Futures`

**Intro paragraph (normal):**
Out-of-scope ideas worth preserving. Rough notes welcome.

Capture ideas that are not in the current 3.0 scope but may be valuable later:
- Feature ideas from stakeholders
- Technical improvements considered but descoped
- Links to Miro boards, workshop notes, or design explorations
- Half-formed concepts worth revisiting post-launch

```
•  [Idea or note]
•  [Idea or note — link to Miro/workshop if applicable]
```

This section is intentionally informal. Preserve ideas without over-polishing.

---

## Customization: Adjusting the Structure

### "Overview only"
Include: Banner, T1 (summary + pain points only), T2 (confirmed changes only), T3 (gaps only). Target: 3–5 pages.

### "Engineering handoff"
Emphasize: T1 (full schema + diagrams), T1D (complete data engineering detail), T3 (all migration mappings). Include all technical detail.

### "Leadership brief"
Emphasize: T1 (pain points), T2 (confirmed changes), T3 (gaps/decisions). Omit T1D, T4, T5. Target: 2–4 pages.

### "Migration planning"
Emphasize: T3 (full migration detail), T4 (transition policies), T1D (legacy data context). Include transformation complexity estimates.
