---
name: doc-generator
description: Generate comprehensive, richly visual, multi-audience technical documentation for any named software module, feature, flow, part, or system division. Use this skill whenever the user asks to "generate docs", "create documentation", "write documentation", "document a module/feature/flow/API/service", "produce a technical guide", or mentions wanting documentation for any named system component. ALWAYS trigger this skill when a module name, feature name, flow, service, or system part is mentioned alongside any documentation intent — even casually phrased (e.g. "can you doc the Facebook Posts module?", "make me docs for the payments flow", "I need something I can hand to QA about the auth module"). This skill produces high-quality PDF or DOCX output with diagrams, flowcharts, tables, audience-specific sections, and customization support. Do NOT trigger for general writing, code review, or when no specific module or system component is named.
---

# Documentation Generator

Produces professional, richly illustrated, audience-layered documentation for a named software module, feature, flow, or system division. Output is a downloadable PDF (default) or DOCX file.

---

## Step 0: Validate the Request

**Before doing anything else**, check: has the user named a specific module, feature, flow, part, or system division to document?

- ✅ "Document the Facebook Posts module" → proceed
- ✅ "Generate docs for the payments flow" → proceed
- ✅ "Write documentation for the Auth API" → proceed
- ❌ "Generate documentation" (no target specified) → STOP and ask
- ❌ "Make me some docs" → STOP and ask

If no target is named, respond exactly like this (adapt tone to context):

> I'd love to help generate documentation! I just need to know **which module, feature, flow, or part of the system** you'd like documented. For example: "Document the Facebook Posts module" or "Generate docs for the payments checkout flow". What should I document?

Do not proceed until a specific target is provided.

---

## Step 1: Gather Requirements

Once a target module is confirmed, collect the following — infer what you can from context, and ask only for what's genuinely unclear:

### Required
- **Module/feature name**: Already provided (e.g., "Facebook Posts module")
- **Output format**: PDF (default) or DOCX — ask only if not specified and it feels ambiguous

### Optional but important (ask if unclear or missing)
- **Audience focus**: Who is this primarily for? (Everyone by default — the doc includes all audience sections)
- **Depth level**: Overview only, standard, or deep-dive? (Standard by default)
- **Source material**: Any existing docs, Confluence pages, code repos, API specs, PRDs, or specs to pull from?
- **Customization requests**: Any special sections, branding, or specific topics to include/exclude?

### Smart defaults (apply unless told otherwise)
| Setting | Default |
|---|---|
| Output format | PDF |
| Audience coverage | All (marketing, product, non-technical, developers, QA) |
| Depth | Standard (comprehensive but not exhaustive) |
| Diagrams | Auto-generate all appropriate types |
| Examples | Include wherever helpful |

Keep the intake lightweight. If the user gave you a module name and nothing else, you can start with defaults and let them refine afterward.

---

## Step 2: Research the Module

Gather everything you can about the module before writing. Use all available tools in parallel:

### Information sources (use all that apply)
1. **Confluence** (if connected) — search for the module name, related pages, API docs, architecture notes
2. **Web search** — look for public documentation, changelogs, GitHub READMEs, blog posts
3. **Uploaded files** — the user may have attached specs, PRDs, or existing docs
4. **User-provided context** — anything they've said in the conversation

### Research checklist
For each module, try to understand:
- [ ] What does it do? (core purpose, business value)
- [ ] Who uses it and why?
- [ ] How does it work? (key flows, data model, state machine)
- [ ] What are its inputs and outputs?
- [ ] What does it integrate with / depend on?
- [ ] What are edge cases, errors, and failure modes?
- [ ] What are known limitations or gotchas?
- [ ] What does the setup/configuration look like?
- [ ] Are there metrics, SLAs, or performance characteristics?

If research turns up insufficient information, tell the user what you found and what's missing. Ask targeted questions to fill gaps. Don't write vague documentation — better to ask than to hallucinate.

---

## Step 3: Plan the Documentation

Before generating, outline the documentation structure. Share it briefly with the user if the doc is large or the scope is ambiguous.

Read `references/doc-structure.md` for the complete section templates and default structure. The standard document includes:

1. **Cover page** — module name, description tagline, version/date, generated-for info
2. **Table of contents** (auto-generated)
3. **Executive summary** (1–2 pages, for leadership/non-technical)
4. **Module overview** — what it is, what problem it solves, key concepts
5. **How it works** — flows, logic, data model, state machines
6. **Architecture & integrations** — system diagram, dependencies, data flow
7. **Audience-specific sections** — see below
8. **Reference appendix** — error codes, config options, API reference, glossary

For each audience section, read `references/audience-templates.md`.

---

## Step 4: Generate Visual Elements

Rich visuals are a core output requirement. Generate these **as SVG or using Python libraries** (matplotlib, graphviz, reportlab drawing) depending on what the output format requires.

Read `references/visuals-guide.md` for implementation patterns.

### Visual types to include (where appropriate)
| Visual | When to include |
|---|---|
| **System architecture diagram** | Always — shows how the module fits into the broader system |
| **Data flow diagram** | When data moves between components or services |
| **Flowchart / process map** | For every significant user journey or backend flow |
| **State machine diagram** | When the module has distinct states (e.g., order status, post status) |
| **Sequence diagram** | For API interactions or multi-actor flows |
| **Entity-relationship diagram** | When a data model is relevant |
| **Comparison table** | When comparing options, tiers, or variants |
| **Quick-reference card** | For developer/QA sections — commands, endpoints, error codes |
| **Infographic summary** | For non-technical / marketing sections |

Be creative. If a visual makes the concept clearer, add it. Use color, icons, and labels to make diagrams readable without additional explanation.

---

## Step 5: Write the Documentation

Write each section fully. Standards:

### Writing principles
- **Plain language first**: Explain every concept as if the reader is intelligent but unfamiliar with the system. No jargon without definition.
- **Examples everywhere**: For every flow, rule, or behavior — give a concrete example. E.g., "When a user schedules a post for 9am on Tuesday, the system stores it in UTC (1am Wednesday) and the scheduler picks it up within ±30 seconds of the target time."
- **Short sentences**: Aim for < 25 words per sentence in non-technical sections.
- **Active voice**: "The system sends a confirmation email" not "A confirmation email is sent"
- **Show, don't just tell**: Tables > bullet lists > prose when summarizing structured info

### Section depth by audience
See `references/audience-templates.md` for full templates. Summary:

| Audience | Focus | Tone | Visuals |
|---|---|---|---|
| Marketing | Business value, differentiators, use cases | Benefit-oriented, clear | Infographics, icons |
| Product | Features, flows, edge cases, decisions | Analytical, structured | Flowcharts, tables |
| Non-technical users | How to use it, what to expect | Friendly, step-by-step | Screenshots (described), annotated flows |
| Developers | API, data model, integration, errors, config | Precise, complete | Code snippets, sequence diagrams, ER diagrams |
| QA / Testing | Test cases, edge cases, error paths, test data | Methodical, thorough | Decision trees, test matrices |
| Support | Common issues, FAQs, escalation paths | Practical, quick-reference | FAQ tables, troubleshooting trees |

Include all audience sections by default unless the user asked for a specific audience.

---

## Step 6: Produce the Output File

### For PDF output (default)
Use `reportlab` with the PLATYPUS layout engine for multi-page documents. Follow these patterns:

```python
from reportlab.lib.pagesizes import A4
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table, Image, PageBreak, HRFlowable
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib import colors
from reportlab.graphics.shapes import Drawing, Rect, String
from reportlab.graphics import renderPDF
```

Key PDF conventions:
- A4 page size, 2cm margins
- Title font: Helvetica-Bold 28pt (cover), 18pt (h1), 14pt (h2), 11pt (h3)
- Body font: Helvetica 10pt, 1.4x line spacing
- Color scheme: Use a consistent palette — see `assets/color-palette.md`
- Headers/footers: Module name + section on header; page number + "CONFIDENTIAL" on footer
- Code blocks: monospace, light gray background, 1pt border
- Tables: alternating row colors, bold headers
- Cover page: full-color, module name large, tagline, version, date
- TOC: auto-generated from section headings

For embedded SVG diagrams: render via `svglib` + `reportlab`:
```python
from svglib.svglib import svg2rlg
drawing = svg2rlg("diagram.svg")
renderPDF.draw(drawing, canvas, x, y)
```

**Install as needed:**
```bash
pip install reportlab svglib --break-system-packages
pip install matplotlib graphviz --break-system-packages
```

### For DOCX output
Read `/mnt/skills/public/docx/SKILL.md` for full DOCX generation instructions using `python-docx`.

DOCX conventions:
- Use Heading 1/2/3 styles
- Insert diagrams as inline images (render SVG to PNG first via `cairosvg`)
- Use Word's built-in Table styles for tables
- Add a cover page as a styled section

---

## Step 7: Offer Customization

After delivering the document, always offer these customization options:

```
Your documentation is ready! Here are some ways I can customize it further:

📌 **Focus on a specific audience** — e.g., "Give me just the developer section" or "Make a version for marketing"
🔍 **Go deeper on a topic** — e.g., "Expand the error handling section" or "Add more API examples"  
✂️ **Trim it down** — e.g., "Make a 2-page executive summary only"
🎨 **Adjust style** — e.g., "Make it more formal" or "Add our company branding"
📎 **Add sections** — e.g., "Add a changelog", "Add a migration guide", "Add a FAQ"
🌐 **Different format** — e.g., "Can I get this as a DOCX instead?"
📊 **More visuals** — e.g., "Add a sequence diagram for the login flow"
```

---

## Customization Modes

These are triggered by user follow-up requests:

### Audience-specific extract
Generate a standalone doc for just one audience (e.g., "just the QA section"). Strip irrelevant sections and reformat as a focused, self-contained document.

### Deep-dive mode
Expand any section to its maximum depth: full API reference with all parameters, every edge case documented, worked examples for each scenario, annotated code samples.

### Executive brief mode
2–4 page version for leadership: what it is, why it matters, key metrics/SLAs, risks, and a decision-relevant summary.

### Onboarding guide mode
Structured as a "getting started" tutorial — step-by-step, with exercises, checkpoints, and a glossary. Optimized for new team members.

### Migration / upgrade guide mode
Focused on what changed, what broke, what to update, and how to migrate from an older version. Includes a before/after comparison table.

### API reference mode
Machine-readable-friendly format: all endpoints, parameters, types, request/response examples, error codes, authentication details. Optionally generate OpenAPI YAML alongside the doc.

---

## Quality Checklist

Before delivering, verify:
- [ ] Every flow has at least one concrete example
- [ ] Every diagram has a caption and is referenced in surrounding text
- [ ] All jargon is defined on first use or in the glossary
- [ ] The developer section has at least one code snippet per major concept
- [ ] The QA section has test cases covering at least: happy path, validation errors, edge cases, unauthorized access
- [ ] The document is consistent in naming (same term used throughout)
- [ ] The cover page, TOC, and page numbers are correct
- [ ] The file opens and renders correctly

---

## Reference Files

| File | When to read |
|---|---|
| `references/doc-structure.md` | Before planning — full section templates and content guides |
| `references/audience-templates.md` | When writing audience-specific sections |
| `references/visuals-guide.md` | When generating any diagram or visual |
| `assets/color-palette.md` | When styling any visual or PDF element |
