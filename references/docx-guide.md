# DOCX Generation Guide

How to build Domain Brief documents programmatically using `python-docx`. All output is DOCX — there is no PDF path.

---

## Setup

```bash
pip install python-docx matplotlib graphviz --break-system-packages
```

---

## Document Skeleton

```python
from docx import Document
from docx.shared import Inches, Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH

def create_domain_brief(domain_name: str) -> Document:
    doc = Document()
    
    # --- Transition banner ---
    doc.add_heading('TRANSITION SECTIONS (T1–T5)', level=1)
    p = doc.add_paragraph()
    run = p.add_run('⚠  IMPORTANT')
    run.bold = True
    doc.add_paragraph(
        '⚠  These sections are temporary. They document the legacy state, '
        'the delta from 2.0 → 3.0, and migration considerations. '
        'Archive once the domain is live and stable.'
    )
    doc.add_paragraph()  # spacer
    
    # --- T1 ---
    add_t1_section(doc, domain_name)
    
    # --- T2 ---
    add_t2_section(doc)
    
    # --- T3 ---
    add_t3_section(doc)
    
    # --- T4 ---
    add_t4_section(doc)
    
    # --- T5 ---
    add_t5_section(doc)
    
    return doc
```

---

## Section Helpers

### ALL CAPS label
```python
def add_label(doc: Document, text: str) -> None:
    """Add an ALL CAPS subsection label."""
    p = doc.add_paragraph()
    run = p.add_run(text)
    run.bold = True
```

### Bullet list
```python
def add_bullets(doc: Document, items: list[str]) -> None:
    """Add bullet items using • character."""
    for item in items:
        doc.add_paragraph(f'•  {item}')
```

### T1 section
```python
def add_t1_section(doc: Document, domain_name: str) -> None:
    doc.add_heading('T1. Legacy Platform Summary', level=1)
    doc.add_paragraph(
        'Summary of current platform experience — UX, data flow, pain points, schema.'
    )
    doc.add_paragraph()
    
    add_label(doc, 'CURRENT DATA FLOW')
    doc.add_paragraph('... researched content ...')
    doc.add_paragraph()
    
    add_label(doc, 'CURRENT PAIN POINTS')
    add_bullets(doc, [
        'Pain point one',
        'Pain point two',
    ])
    doc.add_paragraph()
    
    add_label(doc, 'KEY TABLES / OBJECTS IN CURRENT SCHEMA')
    doc.add_paragraph('... schema inventory ...')
    doc.add_paragraph()
    
    add_label(doc, 'SCREENSHOTS / DIAGRAMS')
    doc.add_picture('data_flow.png', width=Inches(6))
    cap = doc.add_paragraph('Figure 1: Current data flow for the Reporting domain')
    cap.alignment = WD_ALIGN_PARAGRAPH.CENTER
    doc.add_paragraph()
    
    # T1D subsection
    doc.add_heading('T1D. Data Engineering — Legacy', level=2)
    doc.add_paragraph(
        'Context on what existed in the legacy data infrastructure for this domain '
        '— for reference during the 3.0 build.'
    )
    doc.add_paragraph()
    
    add_label(doc, 'CURRENT DATA OBJECTS & TABLES')
    add_bullets(doc, ['table_name: description'])
    doc.add_paragraph()
    
    add_label(doc, 'KEY JOINS & EXCLUSIONS')
    doc.add_paragraph('... join paths and exclusions ...')
    doc.add_paragraph()
    
    add_label(doc, 'LEGACY CAVEATS')
    doc.add_paragraph('... caveats ...')
    doc.add_paragraph()
    
    add_label(doc, 'OPTIMIZATION WISHLIST (LEGACY)')
    add_bullets(doc, ['Improvement that was wanted but never built'])
```

### T2–T5 sections follow the same pattern
Each uses `add_heading` (level 1), intro paragraph, then ALL CAPS labels with content.

---

## Embedding Images

```python
from docx.shared import Inches

# Standard width for diagrams
doc.add_picture('diagram.png', width=Inches(6))

# With caption
cap = doc.add_paragraph('Figure 1: Current data flow')
cap.alignment = WD_ALIGN_PARAGRAPH.CENTER
```

Generate PNG diagrams with matplotlib or graphviz before embedding. See `references/visuals-guide.md`.

---

## Saving

```python
filename = f'{domain_name} Domain Brief.docx'
doc.save(filename)
```

**Filename pattern:** `[Domain Name] Domain Brief.docx`

Examples:
- `Reporting Domain Brief.docx`
- `Payments Domain Brief.docx`
- `Auth Domain Brief.docx`

---

## Style Reference

| Element | Word Style | Notes |
|---|---|---|
| Major sections (T1–T5) | Heading 1 | Built-in Word style |
| Subsections (T1D) | Heading 2 | Built-in Word style |
| ALL CAPS labels | normal + bold | `CURRENT DATA FLOW`, etc. |
| Body text | normal | Standard paragraphs |
| Bullets | normal with `•` | Two spaces after bullet |
| Figure captions | normal, centered | Below images |
| Warning banner | normal + bold | ⚠ IMPORTANT line |

Do not create custom styles unless necessary. The reference template uses only built-in Heading 1, Heading 2, and normal styles.

---

## Tables (when needed)

Use Word tables for structured data within sections (e.g., schema inventory):

```python
table = doc.add_table(rows=1, cols=3)
table.style = 'Table Grid'
hdr = table.rows[0].cells
hdr[0].text = 'Object'
hdr[1].text = 'Description'
hdr[2].text = 'Relationships'

for obj in schema_objects:
    row = table.add_row().cells
    row[0].text = obj['name']
    row[1].text = obj['description']
    row[2].text = obj['relationships']

doc.add_paragraph()  # spacer after table
```

Use tables sparingly — the template primarily uses bullet lists.

---

## Complete Build Script Pattern

```python
#!/usr/bin/env python3
"""Build [Domain] Domain Brief.docx"""

from pathlib import Path
from docx import Document
from docx.shared import Inches

OUT_DIR = Path('.')
DOMAIN = 'Reporting'
FIG_DIR = OUT_DIR / 'figures'

def main():
    doc = Document()
    
    # Build all sections (see skeleton above)
    # ...
    
    # Generate and embed figures
    # generate_data_flow_diagram(FIG_DIR / 'data_flow.png')
    # doc.add_picture(str(FIG_DIR / 'data_flow.png'), width=Inches(6))
    
    output = OUT_DIR / f'{DOMAIN} Domain Brief.docx'
    doc.save(str(output))
    print(f'Saved: {output}')

if __name__ == '__main__':
    main()
```

Run the script, then deliver the file path to the user.
