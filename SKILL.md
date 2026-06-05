---
name: docdoc
description: Generate Domain Brief documentation for any named software domain, module, feature, or system division during the OneWELL Platform 2.0 → 3.0 transition. Use this skill whenever the user asks to "generate docs", "create documentation", "write a domain brief", "document a module/feature/flow/domain", or mentions wanting documentation for any named system component. ALWAYS trigger when a domain, module, feature, flow, or system part is named alongside any documentation intent — even casually phrased (e.g. "can you doc the Reporting domain?", "make me a domain brief for payments"). Output is always a single DOCX file following the Domain Brief template. Do NOT trigger for general writing, code review, or when no specific domain or system component is named.
---

# Domain Brief Generator

Produces professional Domain Brief documentation for a named software domain, module, or system division. Output is always a downloadable **DOCX** file following the OneWELL Domain Brief format (Transition Sections T1–T5).

---

## Step 0: Validate the Request

**Before doing anything else**, check: has the user named a specific domain, module, feature, flow, or system division to document?

- ✅ "Document the Reporting domain" → proceed
- ✅ "Generate a domain brief for the payments flow" → proceed
- ✅ "Write documentation for the Auth module" → proceed
- ❌ "Generate documentation" (no target specified) → STOP and ask
- ❌ "Make me some docs" → STOP and ask

If no target is named, respond exactly like this (adapt tone to context):

> I'd love to help generate documentation! I just need to know **which domain, module, feature, flow, or part of the system** you'd like documented. For example: "Document the Reporting domain" or "Generate a domain brief for the payments checkout flow". What should I document?

Do not proceed until a specific target is provided.

---

## Step 1: Gather Requirements

Once a target domain is confirmed, collect the following — infer what you can from context, and ask only for what's genuinely unclear:

### Required
- **Domain/module name**: Already provided (e.g., "Reporting domain")

### Optional but important (ask if unclear or missing)
- **Depth level**: Overview only, standard, or deep-dive? (Standard by default)
- **Source material**: Any existing docs, Confluence pages, code repos, API specs, PRDs, or specs to pull from?
- **Customization requests**: Any special sections or topics to emphasize?

### Smart defaults (apply unless told otherwise)
| Setting | Default |
|---|---|
| Output format | DOCX (always) |
| Depth | Standard (comprehensive but not exhaustive) |
| Diagrams | Include where the template calls for them |
| Transition sections | Include all T1–T5 sections |

Keep the intake lightweight. If the user gave you a domain name and nothing else, start with defaults and let them refine afterward.

**Never ask about output format.** All documents are delivered as DOCX.

---

## Step 2: Research the Domain

Gather everything you can about the domain before writing. Use all available tools in parallel:

### Information sources (use all that apply)
1. **Confluence** (if connected) — search for the domain name, related pages, architecture notes, legacy documentation
2. **Web search** — look for public documentation, changelogs, GitHub READMEs
3. **Uploaded files** — the user may have attached specs, PRDs, or existing docs
4. **User-provided context** — anything they've said in the conversation
5. **Code repository** — infer current behavior, data model, integrations, pain points

### Research checklist
For each domain, try to understand:
- [ ] How does it work today? (UX, data flow, current experience)
- [ ] What are the current pain points?
- [ ] What tables/objects exist in the current schema?
- [ ] What legacy data engineering infrastructure exists?
- [ ] What is changing from Platform 2.0 → 3.0?
- [ ] What maps cleanly to 3.0 vs. needs transformation?
- [ ] What transition policies apply at cutover?
- [ ] What future ideas are worth preserving?

If research turns up insufficient information, tell the user what you found and what's missing. Ask targeted questions to fill gaps. Mark unknown areas explicitly in the document rather than hallucinating.

---

## Step 3: Plan the Documentation

Before generating, outline the documentation structure. Share it briefly with the user if the doc is large or the scope is ambiguous.

Read `references/doc-structure.md` for the complete section templates. The Domain Brief follows this structure:

1. **Transition sections banner** — IMPORTANT notice about temporary nature
2. **T1. Legacy Platform Summary** — current state, pain points, schema, diagrams
3. **T1D. Data Engineering — Legacy** — legacy data objects, joins, caveats, wishlist
4. **T2. OneWELL Change Impact** — confirmed, in-flight, and under-discussion changes
5. **T3. Migration Considerations** — clean maps, transformations, gaps
6. **T4. Transition Policy Notes** — one-time cutover rules
7. **T5. Brainstorming & Possible Futures** — out-of-scope ideas worth preserving

Read `references/section-guides.md` for content guidance on each section.

---

## Step 4: Generate Visual Elements

Include diagrams where the template calls for them (especially in T1 under SCREENSHOTS / DIAGRAMS). Generate as PNG via `matplotlib` or `graphviz`, then embed in the DOCX.

Read `references/visuals-guide.md` for implementation patterns.

### Visual types to include (where appropriate)
| Visual | When to include |
|---|---|
| **Current data flow diagram** | Always in T1 — how the domain works today |
| **System context diagram** | When showing how the domain connects to other systems |
| **Migration mapping diagram** | In T3 when transformation paths are complex |
| **Change impact summary** | In T2 when many changes are in flight |

Every diagram needs a caption beneath it and must be referenced in surrounding text.

---

## Step 5: Write the Documentation

Write each section fully, replacing all bracket placeholders with researched content. Standards:

### Writing principles
- **Plain language first**: Explain every concept clearly. Define jargon on first use.
- **Concrete examples**: For every flow, rule, or behavior — give a real example.
- **Honest gaps**: If information is unknown, say so explicitly (e.g., "To be confirmed with Engineering").
- **Active voice**: "The system stores the report" not "The report is stored"
- **Lists over prose**: Use bullet lists for pain points, changes, mappings, and gaps.

### Formatting conventions (match the Domain Brief template exactly)
- **Heading 1** (`Heading 1` style): Major sections — `T1. Legacy Platform Summary`, `T2. OneWELL Change Impact`, etc.
- **Heading 2** (`Heading 2` style): Subsections — `T1D. Data Engineering — Legacy`
- **ALL CAPS labels** (`normal` style, bold optional): Subsection labels like `CURRENT DATA FLOW`, `CONFIRMED CHANGES (LOCKED)`
- **Body text** (`normal` style): Narrative content, bullet lists
- **Bullet lists**: Use `•` character with two spaces after it
- **Warning banner**: Include the ⚠ IMPORTANT notice at the top of transition sections

---

## Step 6: Produce the DOCX File

**Output is always DOCX.** Never offer or generate PDF or other formats.

Use `python-docx` to build the document programmatically. Read `references/docx-guide.md` for full generation patterns.

### DOCX conventions
- Page size: US Letter or A4 (match reference template)
- Use Word's built-in `Heading 1`, `Heading 2`, `normal` styles
- Insert diagrams as inline images via `doc.add_picture()`
- Use `docx.shared.Inches` for image sizing (typically 6 inches wide)
- Filename pattern: `[Domain Name] Domain Brief.docx` (e.g., `Reporting Domain Brief.docx`)

### Minimal generation pattern
```python
from docx import Document
from docx.shared import Inches, Pt
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()

# Transition banner
doc.add_heading('TRANSITION SECTIONS (T1–T5)', level=1)
p = doc.add_paragraph()
p.add_run('⚠  IMPORTANT').bold = True
doc.add_paragraph(
    '⚠  These sections are temporary. They document the legacy state, '
    'the delta from 2.0 → 3.0, and migration considerations. '
    'Archive once the domain is live and stable.'
)

# T1 section
doc.add_heading('T1. Legacy Platform Summary', level=1)
doc.add_paragraph(
    'Summary of current platform experience — UX, data flow, pain points, schema.'
)
doc.add_paragraph('CURRENT DATA FLOW')
# ... fill with researched content ...
doc.add_picture('data_flow.png', width=Inches(6))

# Continue through T1D, T2, T3, T4, T5 ...

doc.save('Reporting Domain Brief.docx')
```

**Install as needed:**
```bash
pip install python-docx matplotlib graphviz --break-system-packages
```

Deliver the file path to the user when complete.

---

## Step 7: Offer Customization

After delivering the document, offer these customization options:

```
Your Domain Brief is ready! Here are some ways I can customize it further:

🔍 **Go deeper on a section** — e.g., "Expand T1 pain points" or "Add more detail to migration mappings"
✂️ **Trim it down** — e.g., "T2 and T3 only"
📎 **Add detail** — e.g., "Flesh out T1D data engineering section"
🎨 **Adjust tone** — e.g., "Make it more formal" or "Simplify for leadership"
📊 **More visuals** — e.g., "Add a data flow diagram for the legacy system"
🔄 **Refresh a section** — e.g., "Update T2 with the latest confirmed changes"
```

---

## Customization Modes

These are triggered by user follow-up requests:

### Section-specific extract
Generate content for just one section (e.g., "just T3"). Strip other sections and deliver a focused document.

### Deep-dive mode
Expand any section to maximum depth: every pain point documented, full schema inventory, detailed migration mappings with examples.

### Leadership brief mode
Condensed 2–4 page version: T1 summary, T2 confirmed changes, T3 gaps — optimized for decision-makers.

### Engineering handoff mode
Emphasize T1 (schema, data flow), T1D (data engineering), and T3 (migration mappings). Include all technical detail.

---

## Quality Checklist

Before delivering, verify:
- [ ] All T1–T5 sections are present and populated (no leftover `[ placeholder ]` text)
- [ ] The ⚠ IMPORTANT transition banner is at the top
- [ ] ALL CAPS subsection labels match the template (`CURRENT DATA FLOW`, `MAPS CLEANLY`, etc.)
- [ ] Heading styles are correct (Heading 1 for T1–T5, Heading 2 for T1D)
- [ ] T1 includes a data flow diagram (image or described)
- [ ] T2 distinguishes confirmed vs. in-flight vs. under-discussion changes
- [ ] T3 clearly separates clean maps, transformations, and gaps
- [ ] Unknown items are marked honestly, not fabricated
- [ ] The file opens correctly in Microsoft Word
- [ ] Filename follows `[Domain Name] Domain Brief.docx` pattern

---

## Reference Files

| File | When to read |
|---|---|
| `references/doc-structure.md` | Before planning — full T1–T5 section templates |
| `references/section-guides.md` | When writing each transition section |
| `references/visuals-guide.md` | When generating any diagram or visual |
| `references/docx-guide.md` | When building the DOCX output file |
| `assets/color-palette.md` | When styling any diagram element |
