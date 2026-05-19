# Visuals Guide for Documentation Generator

How to create each type of visual for documentation output. All visuals should be generated as files, then embedded in the final PDF or DOCX.

---

## General Principles

- Every diagram needs a **caption** beneath it (bold, e.g., **Figure 1: Post Publication Flow**)
- Every diagram must be **referenced in the surrounding text** ("As shown in Figure 1...")
- Diagrams should be readable at A4 print size — don't cram too much in
- Use consistent colors across all diagrams in the same document — refer to `assets/color-palette.md`
- Labels should use plain English, not internal code names

---

## 1. System Architecture Diagram

**When:** Always include. Shows the module in its system context.

**Tool:** `matplotlib` with custom drawing, or SVG generated directly.

**Layout:** The target module in the center, surrounded by dependencies (left/above) and dependents (right/below). External services in a different color/shape.

**Shape conventions:**
- Rectangle: Internal service or module
- Rounded rectangle: External API or third-party service
- Cylinder: Database / data store
- Diamond: Decision point (for flowcharts)
- Cloud shape: External system (can use rounded rect with dashed border)

**Color conventions (adapt from palette):**
- Primary module: Accent color (blue/green)
- Internal dependencies: Light gray
- External services: Orange/amber
- Data stores: Purple
- Arrows: Dark gray, labeled with the interaction type

**Python pattern:**
```python
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.patches import FancyBboxPatch, FancyArrowPatch

fig, ax = plt.subplots(1, 1, figsize=(12, 8))
ax.set_xlim(0, 10)
ax.set_ylim(0, 8)
ax.axis('off')

# Draw boxes
def draw_box(ax, x, y, w, h, label, color, text_color='white', style='round,pad=0.1'):
    box = FancyBboxPatch((x, y), w, h, 
                          boxstyle=style,
                          facecolor=color, 
                          edgecolor='white', 
                          linewidth=2)
    ax.add_patch(box)
    ax.text(x + w/2, y + h/2, label, 
            ha='center', va='center', 
            color=text_color, fontsize=9, fontweight='bold',
            wrap=True)

# Draw arrows
def draw_arrow(ax, x1, y1, x2, y2, label=''):
    ax.annotate('', xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle='->', color='#444', lw=1.5))
    if label:
        mx, my = (x1+x2)/2, (y1+y2)/2
        ax.text(mx, my, label, ha='center', va='center', fontsize=7, color='#555')

plt.tight_layout()
plt.savefig('architecture_diagram.png', dpi=150, bbox_inches='tight', 
            facecolor='white', transparent=False)
plt.close()
```

---

## 2. Flowchart / Process Map

**When:** Every significant flow (user journey, backend process, decision tree).

**Tool:** `matplotlib` with custom patches and arrows, or `graphviz` for complex flows.

**Graphviz approach (recommended for complex flows):**
```python
import graphviz

dot = graphviz.Digraph(comment='Post Publication Flow', 
                        format='png',
                        graph_attr={'rankdir': 'TB', 'bgcolor': 'white', 
                                    'fontname': 'Helvetica', 'splines': 'ortho'})

# Style defaults
dot.attr('node', shape='rectangle', style='filled,rounded', 
         fillcolor='#EBF4FF', fontname='Helvetica', fontsize='10')
dot.attr('edge', fontname='Helvetica', fontsize='9')

# Start/end nodes (use ellipse)
dot.node('start', 'User clicks\n"Schedule Post"', shape='ellipse', fillcolor='#2563EB', fontcolor='white')
dot.node('end', 'Post published ✓', shape='ellipse', fillcolor='#16A34A', fontcolor='white')

# Decision nodes (use diamond)
dot.node('check_time', 'Is scheduled\ntime valid?', shape='diamond', fillcolor='#FEF3C7')

# Process nodes
dot.node('validate', 'Validate post\ncontent')
dot.node('queue', 'Add to\nscheduler queue')
dot.node('publish', 'Publish to\nplatform API')

# Error nodes
dot.node('error_time', 'Show error:\n"Time is in the past"', fillcolor='#FEE2E2')

# Edges
dot.edge('start', 'validate')
dot.edge('validate', 'check_time')
dot.edge('check_time', 'queue', label='Yes')
dot.edge('check_time', 'error_time', label='No')
dot.edge('queue', 'publish')
dot.edge('publish', 'end')

dot.render('post_flow', cleanup=True)  # Creates post_flow.png
```

---

## 3. Sequence Diagram

**When:** API interactions, multi-actor flows, webhook delivery, auth flows.

**Tool:** Generate SVG directly or use `plantuml` if available.

**Manual SVG approach (always available):**
Generate SVG text programmatically, with:
- Actors as vertical columns with labeled rectangles at top
- Time flowing downward (dotted lifeline)
- Messages as horizontal arrows between lifelines
- Activation boxes (thin rectangles) on the lifeline when an actor is active
- Return messages as dashed arrows

**Template for SVG sequence diagram:**
```python
def generate_sequence_svg(actors, messages, title="Sequence Diagram"):
    """
    actors: list of actor names
    messages: list of dicts: {from, to, label, is_return: bool, note: str}
    """
    # Each actor column: 150px wide, starting at x=75
    # Time increments: 60px per message
    # SVG width: len(actors) * 150 + 50
    # SVG height: len(messages) * 60 + 200
    
    width = max(len(actors) * 150 + 100, 600)
    height = len(messages) * 60 + 200
    col_width = width / (len(actors) + 1)
    
    svg_lines = [f'<svg viewBox="0 0 {width} {height}" xmlns="http://www.w3.org/2000/svg">']
    # ... (draw actors, lifelines, messages)
    svg_lines.append('</svg>')
    
    with open('sequence_diagram.svg', 'w') as f:
        f.write('\n'.join(svg_lines))
```

---

## 4. State Machine Diagram

**When:** Modules that manage objects with distinct lifecycle states.

**Tool:** `graphviz` with digraph, states as nodes, transitions as edges.

```python
import graphviz

sm = graphviz.Digraph('state_machine', format='png',
                       graph_attr={'rankdir': 'LR', 'bgcolor': 'white'})

# States
sm.attr('node', shape='circle', style='filled', fillcolor='#EBF4FF', 
        fontname='Helvetica', fontsize='10')

# Start state (filled circle)
sm.node('start', '', shape='point', fillcolor='black', width='0.2')

# Normal states
sm.node('draft', 'Draft')
sm.node('scheduled', 'Scheduled')
sm.node('published', 'Published')

# Terminal/error states
sm.node('failed', 'Failed', fillcolor='#FEE2E2')
sm.node('deleted', 'Deleted', fillcolor='#F3F4F6', shape='doublecircle')

# Transitions
sm.edge('start', 'draft')
sm.edge('draft', 'scheduled', label='user schedules')
sm.edge('draft', 'deleted', label='user deletes')
sm.edge('scheduled', 'published', label='publish time reached')
sm.edge('scheduled', 'failed', label='API error')
sm.edge('scheduled', 'draft', label='user unschedules')
sm.edge('failed', 'scheduled', label='user retries')

sm.render('state_machine', cleanup=True)
```

---

## 5. Data Flow Diagram

**When:** Data moves across system boundaries, through transformations, or into storage.

**Tool:** `matplotlib` with custom shapes, or graphviz.

Layout conventions:
- External entities: Rectangles at the edges
- Processes: Rounded rectangles in the middle
- Data stores: Open-ended rectangles (two horizontal lines)
- Data flows: Labeled arrows

---

## 6. Comparison / Feature Table

**When:** Comparing options, tiers, plans, or module variants.

**Tool:** `reportlab` Table object (for PDF), or `python-docx` table (for DOCX).

```python
from reportlab.platypus import Table, TableStyle
from reportlab.lib import colors

data = [
    ['Feature', 'Free Plan', 'Pro Plan', 'Enterprise'],
    ['Scheduled posts', '✓', '✓', '✓'],
    ['Posts per month', '30', '500', 'Unlimited'],
    ['Platforms', '1', '3', 'All'],
    ['Bulk upload', '✗', '✓', '✓'],
    ['Analytics', '✗', 'Basic', 'Advanced'],
]

style = TableStyle([
    ('BACKGROUND', (0, 0), (-1, 0), colors.HexColor('#2563EB')),
    ('TEXTCOLOR', (0, 0), (-1, 0), colors.white),
    ('FONTNAME', (0, 0), (-1, 0), 'Helvetica-Bold'),
    ('FONTSIZE', (0, 0), (-1, 0), 10),
    ('ROWBACKGROUNDS', (0, 1), (-1, -1), [colors.HexColor('#F8FAFC'), colors.white]),
    ('GRID', (0, 0), (-1, -1), 0.5, colors.HexColor('#E2E8F0')),
    ('ALIGN', (1, 1), (-1, -1), 'CENTER'),
    ('FONTNAME', (0, 1), (0, -1), 'Helvetica-Bold'),
    ('TOPPADDING', (0, 0), (-1, -1), 8),
    ('BOTTOMPADDING', (0, 0), (-1, -1), 8),
])

table = Table(data, colWidths=[120, 80, 80, 80])
table.setStyle(style)
```

---

## 7. Quick Reference Card

**When:** Developer or QA sections — commands, endpoints, error codes, keyboard shortcuts.

**Style:** Compact, high information density, monospace where appropriate. Good for sidebars or call-out boxes.

```python
from reportlab.platypus import Table, TableStyle
from reportlab.lib import colors

# Quick ref for API endpoints
data = [
    ['Method', 'Endpoint', 'Description'],
    ['POST', '/posts', 'Create a post'],
    ['GET', '/posts/{id}', 'Get post details'],
    ['PATCH', '/posts/{id}', 'Update a post'],
    ['DELETE', '/posts/{id}', 'Delete a post'],
    ['GET', '/posts', 'List all posts'],
]
```

---

## 8. Infographic / Summary Visual

**When:** Executive summary, marketing section, non-technical overview.

**Style:** Large icons (unicode emoji or simple SVG shapes), minimal text, strong color use.

**Pattern:** Generate as SVG, 3–4 "tiles" each with an icon, a metric or label, and a brief description.

```python
# Generate an SVG infographic with 4 tiles
tiles = [
    {"icon": "📅", "metric": "60 days", "label": "Max scheduling window"},
    {"icon": "🌐", "metric": "5 platforms", "label": "Supported networks"},
    {"icon": "⚡", "metric": "< 60 sec", "label": "Publish accuracy"},
    {"icon": "🔒", "metric": "OAuth 2.0", "label": "Authentication"},
]

# Render as SVG row of cards
svg = generate_infographic_svg(tiles, title="Facebook Posts Module at a Glance")
```

---

## Embedding Visuals in PDF

After generating a diagram as PNG or SVG:

```python
from reportlab.platypus import Image
from svglib.svglib import svg2rlg
from reportlab.graphics import renderPDF

# For PNG
img = Image('diagram.png', width=400, height=300)
story.append(img)

# For SVG
drawing = svg2rlg('diagram.svg')
story.append(drawing)

# Always add a caption after the image
caption_style = ParagraphStyle('Caption', parent=styles['Normal'], 
                                fontSize=9, textColor=colors.HexColor('#64748B'),
                                alignment=TA_CENTER, spaceAfter=12)
story.append(Paragraph("<b>Figure N:</b> Description of the diagram", caption_style))
```

## Embedding Visuals in DOCX

```python
from docx.shared import Inches
import subprocess

# Convert SVG to PNG first
subprocess.run(['cairosvg', 'diagram.svg', '-o', 'diagram.png'])

# Add to document
doc.add_picture('diagram.png', width=Inches(6))
doc.add_paragraph('Figure N: Description', style='Caption')
```
