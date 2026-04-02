---
name: pdf
description: Generate, extract, merge, split, or annotate PDF files
---

Generate, read, merge, split, or extract content from PDF files.

**Request:** $ARGUMENTS

**Python libraries:**
- `pypdf` — merging, splitting, metadata, rotation
- `pdfplumber` — text and table extraction with layout preservation
- `reportlab` — create new PDFs from scratch

**CLI tools available:** `pdftotext`, `qpdf`, `pdftk`

**Key rules:**
- Avoid Unicode subscript/superscript in ReportLab (renders as black boxes) — use `<sub>` and `<super>` XML tags instead
- For OCR on scanned documents, use appropriate OCR tooling
- For form filling, refer to FORMS workflow (unpack → edit fields → repack)
