---
name: docx
description: Create, edit, or analyze Word documents (.docx files)
---

Create, read, edit, or manipulate Word documents (.docx).

**Request:** $ARGUMENTS

A .docx file is a ZIP archive containing XML. Use these approaches:
- **Reading**: use pandoc for text extraction
- **Creating**: use docx-js library with explicit page sizing
- **Editing**: unpack XML → modify → repack

**Rules:**
- Always set page size explicitly (US Letter = 12,240 × 15,840 DXA; A4 default)
- Tables need both `columnWidths` array AND individual cell widths in DXA (never percentages — breaks in Google Docs)
- Never manually insert bullet characters — use `LevelFormat.BULLET`
- PageBreak must be inside a Paragraph
- Default font: Arial (universal compatibility)
- For tracked changes, author = "Claude" unless specified
- Use smart quotes via XML entities (&#x201C; &#x201D;)
