# Skills Full Runtime Bundle

This directory contains a local export of several built-in ChatGPT skills and their bundled resources.
It is intended for learning and reference use.

Source note:
- Exported from the ChatGPT official website
- Shared here for study and inspection of skill structure, prompts, helper scripts, and bundled assets

Included skills:
- `docx`
- `pdfs`
- `skill-creator`
- `slides`
- `spreadsheets`

## What Each Skill Does

- `docx`
  Work with Word documents. Includes guidance and helper scripts for creating, editing, reviewing, rendering, redlining, comments, references, accessibility checks, and related OOXML operations.

- `pdfs`
  Work with PDF files. Includes tools and task guides for reading, rendering, extracting, editing, OCR, redaction, form handling, conversion, and visual comparison.

- `skill-creator`
  A meta-skill for building or updating other ChatGPT skills. Includes guidance on skill structure, packaging, validation, and reusable resource design.

- `slides`
  Work with presentation decks. Includes PptxGenJS helper code, slide tooling, and built-in slide templates under `slides/slide_templates/`.

- `spreadsheets`
  Work with spreadsheet files. Includes spreadsheet-specific instructions plus reference docs and examples for creation, editing, analysis, rendering, and formula workflows.

## Included Contents

Each skill directory may contain:
- `SKILL.md`
- helper scripts and supporting code
- references, examples, task guides, and troubleshooting notes
- templates or assets when needed

## Notes

- Some runtime dependencies referenced by the skill instructions are external tools or Python/Node packages and are not bundled in this directory.
- A summary of the bundled skill inventory is available in `MANIFEST.json`.
