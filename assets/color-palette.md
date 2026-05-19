# Color Palette for Documentation Generator

Use these values consistently across all documents for a professional, cohesive look.

## Primary Palette

| Role | Hex | Usage |
|---|---|---|
| Primary | `#2563EB` | Section headers, cover page accent, diagram primary nodes, table headers |
| Primary Light | `#EBF4FF` | Table alternate rows, diagram node backgrounds, callout backgrounds |
| Primary Dark | `#1E40AF` | Subheadings, strong emphasis |
| Accent | `#16A34A` | Success states, positive indicators, "happy path" diagram nodes |
| Warning | `#D97706` | Warning callouts, edge case nodes, caution boxes |
| Error | `#DC2626` | Error states, failure diagram nodes, critical callouts |
| Error Light | `#FEE2E2` | Error node backgrounds |

## Neutral Palette

| Role | Hex | Usage |
|---|---|---|
| Text Primary | `#0F172A` | Body text |
| Text Secondary | `#475569` | Captions, footnotes, secondary labels |
| Text Muted | `#94A3B8` | Placeholders, de-emphasized content |
| Border | `#E2E8F0` | Table borders, dividers, diagram edges |
| Background Light | `#F8FAFC` | Alternating table rows, code block backgrounds |
| Background Medium | `#F1F5F9` | Callout box backgrounds |
| White | `#FFFFFF` | Page background, card backgrounds |

## Cover Page

| Element | Color |
|---|---|
| Background gradient start | `#1E3A5F` |
| Background gradient end | `#2563EB` |
| Title text | `#FFFFFF` |
| Subtitle text | `#BFDBFE` |
| Accent line | `#F59E0B` |

## Code Blocks

| Element | Color |
|---|---|
| Background | `#1E293B` |
| Text | `#E2E8F0` |
| Comment | `#64748B` |
| Keyword | `#7DD3FC` |
| String | `#86EFAC` |
| Number | `#FCA5A5` |
| Border | `#334155` |

## Callout Boxes

| Type | Background | Left border | Icon |
|---|---|---|---|
| Info | `#EBF4FF` | `#2563EB` | ℹ️ |
| Warning | `#FFFBEB` | `#D97706` | ⚠️ |
| Error / Caution | `#FEF2F2` | `#DC2626` | 🚫 |
| Success / Tip | `#F0FDF4` | `#16A34A` | ✅ |
| Note | `#F8FAFC` | `#94A3B8` | 📝 |

## Typography

| Style | Font | Size | Weight | Color |
|---|---|---|---|---|
| Cover title | Helvetica-Bold | 32pt | Bold | White |
| Cover subtitle | Helvetica | 16pt | Normal | `#BFDBFE` |
| H1 Section | Helvetica-Bold | 20pt | Bold | `#1E3A5F` |
| H2 Subsection | Helvetica-Bold | 14pt | Bold | `#2563EB` |
| H3 | Helvetica-Bold | 11pt | Bold | `#475569` |
| Body | Helvetica | 10pt | Normal | `#0F172A` |
| Caption | Helvetica | 9pt | Normal | `#64748B` |
| Code | Courier | 9pt | Normal | `#E2E8F0` on dark bg |
| Table header | Helvetica-Bold | 9pt | Bold | White on `#2563EB` |
| Table body | Helvetica | 9pt | Normal | `#0F172A` |
| Footer | Helvetica | 8pt | Normal | `#94A3B8` |

## reportlab Color Definitions

```python
from reportlab.lib import colors

# Primary
COLOR_PRIMARY = colors.HexColor('#2563EB')
COLOR_PRIMARY_LIGHT = colors.HexColor('#EBF4FF')
COLOR_PRIMARY_DARK = colors.HexColor('#1E40AF')
COLOR_ACCENT_GREEN = colors.HexColor('#16A34A')
COLOR_ACCENT_AMBER = colors.HexColor('#D97706')
COLOR_ERROR = colors.HexColor('#DC2626')
COLOR_ERROR_LIGHT = colors.HexColor('#FEE2E2')

# Neutral
COLOR_TEXT = colors.HexColor('#0F172A')
COLOR_TEXT_SECONDARY = colors.HexColor('#475569')
COLOR_TEXT_MUTED = colors.HexColor('#94A3B8')
COLOR_BORDER = colors.HexColor('#E2E8F0')
COLOR_BG_LIGHT = colors.HexColor('#F8FAFC')
COLOR_BG_MEDIUM = colors.HexColor('#F1F5F9')
COLOR_WHITE = colors.white

# Cover
COLOR_COVER_BG_START = colors.HexColor('#1E3A5F')
COLOR_COVER_BG_END = colors.HexColor('#2563EB')
COLOR_COVER_ACCENT = colors.HexColor('#F59E0B')

# Code
COLOR_CODE_BG = colors.HexColor('#1E293B')
COLOR_CODE_TEXT = colors.HexColor('#E2E8F0')
```
