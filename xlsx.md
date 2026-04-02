---
name: xlsx
description: Create, edit, or analyze Excel spreadsheets (.xlsx files)
---

Create, read, edit, or analyze Excel/CSV/TSV spreadsheet files.

**Request:** $ARGUMENTS

**Libraries:**
- `pandas` — data analysis and transformation
- `openpyxl` — formulas and formatting

**Professional standards:**
- Fonts: Arial or Times New Roman only
- Zero formula errors before delivery

**Financial model color coding:**
- Blue = hardcoded inputs users will modify
- Black = formulas
- Green = internal worksheet links
- Red = external file links
- Yellow background = key assumptions

**Number formatting:**
- Years as text
- Currency: `$#,##0`
- Zeros displayed as `-`
- Percentages: `0.0%`
- Negatives in parentheses

**Critical rules:**
- Always use Excel formulas instead of calculating in Python and hardcoding — keeps spreadsheet dynamic
- Place all assumptions in separate cells, use cell references (never hardcode values in formulas)
- After creating/modifying files with formulas, run `scripts/recalc.py` to compute formula values
- Document sources for all hardcoded data
