# Visuals Guide for Domain Brief Generator

How to create diagrams for Domain Brief documentation. All visuals are generated as PNG files and embedded in the final DOCX using `python-docx`.

---

## General Principles

- Every diagram needs a **caption** beneath it (e.g., "Figure 1: Current data flow for the Reporting domain")
- Every diagram must be **referenced in the surrounding text**
- Diagrams should be readable at print size — don't cram too much in
- Use consistent colors across all diagrams in the same document — refer to `assets/color-palette.md`
- Labels should use plain English, not internal code names
- Generate as PNG (150 dpi minimum), embed at 6 inches wide in the DOCX

---

## 1. Current Data Flow Diagram (Required in T1)

**When:** Always include in T1 under SCREENSHOTS / DIAGRAMS.

**Tool:** `matplotlib` with custom drawing.

**Layout:** Show how data and actions flow through the domain today — user actions, system processing, data storage, integrations.

**Python pattern:**
```python
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch, FancyArrowPatch

fig, ax = plt.subplots(1, 1, figsize=(10, 7))
ax.set_xlim(0, 10)
ax.set_ylim(0, 8)
ax.axis('off')
ax.set_title('Current Data Flow — [Domain Name]', fontsize=12, fontweight='bold', pad=12)

def draw_box(ax, x, y, w, h, label, color='#EBF4FF', text_color='#0F172A'):
    box = FancyBboxPatch((x, y), w, h,
                          boxstyle='round,pad=0.1',
                          facecolor=color,
                          edgecolor='#2563EB',
                          linewidth=1.5)
    ax.add_patch(box)
    ax.text(x + w/2, y + h/2, label,
            ha='center', va='center',
            color=text_color, fontsize=9, fontweight='bold')

def draw_arrow(ax, x1, y1, x2, y2, label=''):
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle='->', color='#475569', lw=1.5))
    if label:
        mx, my = (x1+x2)/2, (y1+y2)/2
        ax.text(mx, my, label, ha='center', va='center', fontsize=7, color='#64748B')

# Draw domain-specific boxes and arrows here
# draw_box(ax, 1, 3, 2, 1, 'User Action')
# draw_arrow(ax, 3, 3.5, 5, 3.5, 'triggers')

plt.tight_layout()
plt.savefig('data_flow.png', dpi=150, bbox_inches='tight',
            facecolor='white', transparent=False)
plt.close()
```

---

## 2. System Context Diagram

**When:** In T1 when the domain connects to multiple other systems or domains.

**Layout:** The target domain in the center, connected systems around it. Show direction of data flow.

**Shape conventions:**
- Rectangle: Internal domain or module
- Rounded rectangle: External system or third-party service
- Cylinder: Database / data store
- Arrows: Labeled with interaction type

**Color conventions (from palette):**
- Target domain: `#2563EB` (primary blue)
- Internal systems: `#EBF4FF` (light blue)
- External services: `#FEF3C7` (amber)
- Data stores: `#F3E8FF` (purple)

---

## 3. Migration Mapping Diagram

**When:** In T3 when transformation paths are complex.

**Tool:** `graphviz` or `matplotlib`.

**Layout:** Two columns — "2.0 (Legacy)" on the left, "3.0 (Target)" on the right. Arrows between them labeled with mapping type:
- Solid arrow + "1:1" = maps cleanly
- Dashed arrow + "transform" = needs transformation
- Red X = gap / no equivalent

**Graphviz approach:**
```python
import graphviz

dot = graphviz.Digraph('migration_map', format='png',
                        graph_attr={'rankdir': 'LR', 'bgcolor': 'white'})

dot.attr('node', shape='box', style='filled,rounded',
         fontname='Helvetica', fontsize='10')

# Legacy nodes (left)
with dot.subgraph(name='cluster_legacy') as c:
    c.attr(label='Platform 2.0', style='dashed', color='#94A3B8')
    c.node('legacy_reports', 'Reports Table', fillcolor='#FEE2E2')
    c.node('legacy_exports', 'Export Jobs', fillcolor='#FEE2E2')

# Target nodes (right)
with dot.subgraph(name='cluster_target') as c:
    c.attr(label='Platform 3.0', style='dashed', color='#2563EB')
    c.node('new_analytics', 'Analytics Service', fillcolor='#EBF4FF')
    c.node('new_exports', 'Export Pipeline', fillcolor='#EBF4FF')

# Mappings
dot.edge('legacy_reports', 'new_analytics', label='transform', style='dashed')
dot.edge('legacy_exports', 'new_exports', label='1:1')

dot.render('migration_map', cleanup=True)
```

---

## 4. Change Impact Summary

**When:** In T2 when many changes are in flight.

**Style:** Simple status board — three columns or color-coded list:
- Green: Confirmed (locked)
- Amber: In flight
- Gray: Under discussion

Can be a table in the DOCX rather than a diagram if the change list is straightforward.

---

## Embedding Visuals in DOCX

After generating a diagram as PNG:

```python
from docx import Document
from docx.shared import Inches
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()

# Add image
doc.add_picture('data_flow.png', width=Inches(6))

# Add caption
cap = doc.add_paragraph('Figure 1: Current data flow for the Reporting domain')
cap.alignment = WD_ALIGN_PARAGRAPH.CENTER

doc.save('Reporting Domain Brief.docx')
```

### Image sizing guidelines
| Diagram type | Recommended width |
|---|---|
| Data flow diagram | 6 inches |
| System context diagram | 6 inches |
| Migration mapping | 6.5 inches (wider for two-column layout) |
| Simple flowchart | 5 inches |

### If diagrams cannot be generated
Use structured text lists titled as figures:

```
Figure 1 — Current data flow (text description)

1. User navigates to Reports page
2. System queries portfolio_projects table
3. Results rendered in table view
4. User clicks Export → CSV generated asynchronously
5. Download link emailed when ready
```

This keeps the DOCX readable even without image generation capability.
