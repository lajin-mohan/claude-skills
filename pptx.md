---
name: pptx
description: Create, read, or edit PowerPoint presentations (.pptx files)
---

Create, read, edit, or combine PowerPoint presentation files.

**Request:** $ARGUMENTS

**Workflows:**
- **Reading**: `python -m markitdown presentation.pptx` for text extraction
- **Creating from scratch**: use PptxGenJS
- **Editing existing**: analyze template → unpack → manipulate XML → repack

**Design principles:**
- Choose a bold, content-informed color palette — never default to generic blues/greys
- One color dominates (60–70% visual weight), others accent
- Every slide must have a visual element: image, chart, icon, or shape
- Use interesting font pairings — avoid Arial/Calibri defaults
- One idea per slide — don't overload

**Quality check (mandatory before declaring done):**
- Convert slides to images and inspect for: overlapping elements, text overflow, contrast issues, alignment problems
- Complete at least one fix-and-verify cycle

**Dependencies:** markitdown, Pillow, pptxgenjs, LibreOffice, Poppler
