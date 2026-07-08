---
name: skill-creator
description: "Create, edit, and optimize Claude Code / Claude Agent skills (SKILL.md files) and evaluate their triggering. Use when the user wants to build a skill from scratch, scaffold a .claude/skills directory, write or fix a trigger-rich YAML description, apply progressive disclosure with bundled scripts/references, or test and iterate on whether a skill fires on the right prompts."
---

# Skill Creator

Author, refactor, and tune Claude skills. A skill is a folder containing a `SKILL.md` file (YAML frontmatter + Markdown body) plus optional bundled scripts, references, and assets that Claude loads on demand to perform a class of tasks well. Use this skill to scaffold a new skill, sharpen an existing skill's `description` so it triggers reliably, restructure a bloated skill using progressive disclosure, or design trigger evals to measure whether the skill fires on the right prompts and stays quiet on the wrong ones. The single most important artifact you produce is the `description` — it is the only thing Claude sees before deciding whether to load the skill.

## When to use / When NOT to use

Use when the user says any of:
- "Make a skill for X" / "turn this workflow into a skill" / "package this as a skill."
- "My skill isn't triggering" / "it fires when it shouldn't" — description tuning.
- "This SKILL.md is too long / hard to follow" — restructure with progressive disclosure.
- "How do I test that my skill works?" — trigger evals and iteration.
- "Add a bundled script/reference to my skill" — directory layout work.

Do NOT use when:
- The user wants a one-off task done, not a reusable capability. Just do the task.
- They want a **subagent**, **hook**, **slash command output style**, or **MCP server** — those are different mechanisms. (A skill is invoked by Claude's own judgment from its description; a slash command is invoked explicitly; a hook runs on lifecycle events.) Point them to the right tool instead of forcing a skill.
- They want to edit harness settings, permissions, or `settings.json` — that is configuration, not a skill.

## Anatomy of a skill

```
.claude/skills/<skill-name>/
├── SKILL.md            # required: YAML frontmatter + Markdown body
├── scripts/            # optional: executable helpers Claude runs (not read into context)
├── references/         # optional: docs Claude reads into context only when needed
└── assets/             # optional: templates, images, fonts used in output
```

Locations Claude Code discovers skills from:
- **Project**: `.claude/skills/<name>/SKILL.md` (committed, shared with the repo).
- **User**: `~/.claude/skills/<name>/SKILL.md` (personal, all projects).
- **Plugin**: bundled inside an installed plugin.

Frontmatter fields:
- `name` (required): lowercase kebab-case, ≤64 chars, **must match the directory name**.
- `description` (required): ≤1024 chars, third person, trigger-rich. This is the whole ballgame for triggering — see below.
- `allowed-tools` (optional): comma-separated allowlist that restricts which tools Claude may use while the skill is active. Omit unless you specifically need to sandbox.

## The description — get this right first

The `description` is loaded into Claude's context at all times as part of the skill list; the body is loaded **only after** Claude decides to use the skill. So triggering lives entirely in the description. Rules:

1. **Front-load what it does**, then pile on **when to use it**. Both halves matter.
2. **Write in the third person** ("Use when the user…", not "I help you…"). It reads as an instruction to Claude.
3. **Pack concrete trigger keywords** — file extensions, tool names, verbs, synonyms, the phrases a real user would actually type. Claude keyword-associates against these.
4. **Include when-NOT-to-use** cues to prevent false fires on adjacent domains.
5. **Be a little pushy.** Claude tends to *under*-trigger skills. Nudge it: "Use this whenever the user mentions X, Y, or Z, even if they don't explicitly ask for a skill."

Weak: `Helps with spreadsheets.`

Strong:
```
Read, write, and analyze Excel/CSV files: extract data, add computed columns,
build pivot tables, apply formulas, and format cells. Use whenever the user
mentions a .xlsx/.xls/.csv file, a spreadsheet, "the workbook", sales/finance
data in tabular form, or asks to compute totals, margins, or summaries over
rows. Do NOT use for Google Sheets API calls or database queries.
```

## Progressive disclosure — keep SKILL.md lean

Three loading levels, each with a cost budget:
1. **Metadata** (`name` + `description`) — always in context. Keep tight (~1-2 sentences of description).
2. **SKILL.md body** — loaded when the skill fires. Target **under ~500 lines**.
3. **Bundled resources** — loaded/executed only when the body points to them. Effectively unlimited.

Patterns:
- Put the common-case workflow and short snippets in the body. Push exhaustive API docs, edge cases, and long tables into `references/*.md` and link them: *"For advanced form-filling, read `references/forms.md`."*
- For deterministic, repeated work (parsing, packaging, format conversion), ship a **script** in `scripts/` and tell the body to run it — Claude executes it without reading its source into context, saving tokens on every invocation.
- Organize multi-variant skills by reference file so Claude reads only the relevant one:
```
cloud-deploy/
├── SKILL.md            # workflow + "pick the file for your provider"
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
- Give reference files >~300 lines a table of contents so Claude can navigate without reading the whole thing.

## Body best practices

- **Imperative voice.** "Extract the tables, then write them to CSV" — not "This section describes extraction."
- **Explain the why**, sparingly. Modern Claude has good theory of mind; a one-line rationale beats a wall of `ALWAYS`/`NEVER`. Reserve hard constraints for genuine footguns (data loss, security, glyphs that render as black boxes).
- **Real, runnable code with real APIs.** Never invent function names. Prefer battle-tested libraries and show minimal correct snippets.
- **Define output formats explicitly** when they matter (exact headings, JSON shape, filename conventions).
- **End with a quality checklist** the running Claude verifies before declaring done.

## Workflow

1. **Capture intent.** Determine: (a) what the skill enables, (b) *when it should trigger* — the exact user phrases and contexts, (c) the expected output, (d) whether outputs are objectively checkable (worth trigger evals) or subjective (judge qualitatively). If the current conversation already contains the workflow to capture, extract the steps, tools, and formats from history first.

2. **Scaffold the directory.**
   ```bash
   mkdir -p .claude/skills/my-skill
   $EDITOR .claude/skills/my-skill/SKILL.md
   # add scripts/ references/ assets/ only if you actually need them
   ```

3. **Write the frontmatter — description first.** Draft the trigger-rich `description` using the rules above before writing the body; it forces you to be concrete about scope. Validate it:
   ```bash
   python3 - <<'PY'
   import re, sys, pathlib
   text = pathlib.Path(".claude/skills/my-skill/SKILL.md").read_text()
   m = re.match(r"^---\n(.*?)\n---", text, re.S)
   assert m, "missing YAML frontmatter"
   fm = m.group(1)
   name = re.search(r"^name:\s*(.+)$", fm, re.M).group(1).strip()
   desc = re.search(r"^description:\s*(.+)$", fm, re.M).group(1).strip()
   assert re.fullmatch(r"[a-z0-9-]{1,64}", name), f"bad name: {name!r}"
   assert len(desc) <= 1024, f"description too long: {len(desc)} chars"
   print("OK:", name, f"({len(desc)} char description)")
   PY
   ```
   Confirm the directory name equals `name`.

4. **Write the body** following the anatomy: `# Title`, one-paragraph overview, a workflow of imperative steps, real code, and a closing checklist. Keep it under ~500 lines; move overflow to `references/`.

5. **Extract reusable scripts.** If the workflow has a deterministic step you'd otherwise re-derive each run, write it once into `scripts/` and point the body at it, e.g. `python scripts/build_report.py <input> <output>`.

6. **Craft trigger evals.** Write ~15-20 realistic prompts a user would actually type — roughly half `should_trigger: true`, half `false`. Make the negatives *near-misses* (share keywords but need a different tool), not obvious throwaways. Use concrete detail: file paths, column names, casual phrasing, typos.
   ```json
   [
     {"query": "add a profit-margin % column to ~/Downloads/Q4 sales FINAL v2.xlsx, revenue is col C, cost col D", "should_trigger": true},
     {"query": "pull last quarter's revenue from our Postgres sales table", "should_trigger": false}
   ]
   ```

7. **Test that it fires.** Reload skills (restart the session or re-open the project so the new `SKILL.md` is discovered), then run each prompt and observe whether the skill is consulted. Note: trivial one-step prompts ("read this file") often won't trigger *any* skill because Claude handles them directly — so make eval prompts substantive enough that consulting a skill is actually worthwhile.

8. **Iterate on the description.** For every false negative (should have fired, didn't), add the missing keywords/phrasing. For every false positive (fired wrongly), tighten scope and add a "Do NOT use for…" clause. Re-run the evals. Repeat until the trigger rate is right on held-out prompts — not just the ones you tuned against, to avoid overfitting.

9. **Test the body's task performance.** Separately from triggering, run the skill on 2-3 real tasks and check the *output* quality. Trim body instructions that make Claude waste steps; add guidance where it went wrong. Generalize fixes so they help beyond the exact examples.

10. **Finalize.** Verify the quality checklist below, then tell the user where the skill lives and how to invoke or share it (commit `.claude/skills/` for project skills; keep `~/.claude/skills/` for personal ones).

## Copy-paste SKILL.md template

```markdown
---
name: my-skill
description: <What it does in one clause>. Use when the user <concrete trigger 1>,
  <trigger 2>, mentions <keyword/extension/tool>, or <casual phrasing>. Do NOT use
  for <adjacent case that needs a different tool>.
# allowed-tools: Read, Edit, Bash    # optional; omit unless restricting tools
---

# My Skill

One paragraph: what this skill does and the situations where Claude should reach
for it. Mirror the trigger cues from the description.

## When to use / When NOT to use
- Use when: <concrete situations>.
- Do NOT use when: <the near-misses that belong to another tool>.

## Workflow
1. <First imperative step.>
2. <Next step, with a real command or snippet.>
   \`\`\`bash
   echo "runnable example"
   \`\`\`
3. <Continue…>

## References
- For <advanced topic>, read `references/advanced.md`.
- To <deterministic task>, run `python scripts/do_thing.py <args>`.

## Quality checklist
- [ ] <Objective check 1 the running Claude verifies.>
- [ ] <Check 2.>
```

## Quality checklist

Before declaring a skill done, verify:
- [ ] `name` is lowercase kebab-case, ≤64 chars, and **exactly matches the directory name**.
- [ ] `description` is third person, ≤1024 chars, front-loads what it does, lists concrete trigger keywords, includes when-NOT-to-use, and is slightly pushy against under-triggering.
- [ ] `SKILL.md` body is under ~500 lines; anything longer lives in `references/` with clear pointers (and a ToC if a reference exceeds ~300 lines).
- [ ] Every code snippet uses **real, existing** APIs and runs as written; deterministic repeated work is factored into `scripts/`.
- [ ] The body has a `# Title`, an overview, imperative workflow steps, and its own quality checklist for the task it performs.
- [ ] Trigger evals (mix of positives and near-miss negatives) were run; the skill fires on the intended prompts and stays quiet on the rest, verified on held-out prompts.
- [ ] The skill was reloaded and exercised end-to-end on at least one real task, and the output matches the promised format.
- [ ] No malicious, misleading, or surprising behavior relative to what the description advertises.
