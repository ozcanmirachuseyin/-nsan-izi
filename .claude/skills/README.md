# Skills

This directory holds **project-level Claude Code skills**. Each skill is a folder
containing a `SKILL.md` file (YAML frontmatter + Markdown body). Claude reads the
`description` of every skill and loads the full `SKILL.md` on demand when a task
matches — no manual activation needed. Because they live in the repo, every Claude
Code session on this project (web, CLI, or IDE) carries the whole set.

## Installed skills

| Skill | What it does |
|-------|--------------|
| [`docx`](./docx/SKILL.md) | Create, read, and edit Word `.docx` files (python-docx, docxtpl): headings, tables, images, page numbers, TOC, find-and-replace, tracked changes. |
| [`pptx`](./pptx/SKILL.md) | Build and edit PowerPoint `.pptx` decks (python-pptx): layouts, text, images, native charts, tables, speaker notes. |
| [`xlsx`](./xlsx/SKILL.md) | Create, edit, and analyze Excel `.xlsx` spreadsheets (openpyxl, pandas): formulas, formatting, charts, data validation. |
| [`pdf`](./pdf/SKILL.md) | Extract, create, and manipulate PDFs (pypdf, pdfplumber, reportlab): text/table extraction, merge/split, forms, HTML→PDF, OCR. |
| [`canvas-design`](./canvas-design/SKILL.md) | Design original posters, covers, and one-pagers exported to PNG/PDF via an HTML/CSS → headless-Chromium pipeline. |
| [`algorithmic-art`](./algorithmic-art/SKILL.md) | Generative art with p5.js using seeded randomness: flow fields, particle systems, high-res export. |
| [`brand-guidelines`](./brand-guidelines/SKILL.md) | Apply a consistent brand system (color, type, spacing tokens) to artifacts; injectable as CSS custom properties. |
| [`dataviz`](./dataviz/SKILL.md) | Build clear, accurate, accessible charts in any medium: right-chart selection, colorblind-safe palettes, honest axes. |
| [`skill-creator`](./skill-creator/SKILL.md) | Meta-skill to author, refactor, and tune skills; write trigger-rich descriptions and test that they fire. |

## Already built into Claude Code (no install needed)

These ship with the Claude Code harness and are always available — installing repo
copies would be redundant, so they are intentionally **not** duplicated here:

`deep-research`, `code-review`, `simplify`, `verify`, `run`, `init`, `review`,
`security-review`, `loop`, `update-config`, `keybindings-help`,
`fewer-permission-prompts`, `session-start-hook`, `artifact-design`, `claude-api`.

## Adding a new skill

```
.claude/skills/<skill-name>/
└── SKILL.md          # ---\nname: ...\ndescription: ...\n---  then the Markdown body
```

Use the `skill-creator` skill to scaffold one and to write a `description` that
triggers reliably. Keep `SKILL.md` lean and push long reference material into a
`references/` subfolder (progressive disclosure).
