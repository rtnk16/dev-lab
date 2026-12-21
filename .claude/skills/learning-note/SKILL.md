---
name: learning-note
description: Create or update bilingual learning notes in dev-lab with sourced explanations, practical examples, and honest validation results. Use when asked to document a learning topic, not for every documentation edit.
---

# Learning Note

[日本語](SKILL_jp.md)

Writes or updates a learning note as `learning/<topic>/<subject>.md` with a Japanese twin `<subject>_jp.md`. Choose the scope, depth, and structure that best serve the topic.

## What a good note has

- **Whole before parts.** A short purpose, then an overall diagram with its explanation, then the components. For each component, say what it does, what it concretely is (file, library, process…), where it runs, its inputs and outputs, and who loads or invokes it, where those apply.
- **Concrete examples** next to the component they explain. Runnable examples give prerequisites, commands, and expected results; run them when you can and keep observed results apart from expected ones.
- **Sources.** Prefer official documentation and primary sources. Keep facts, interpretation, and assumptions distinct. Never invent a source; say so when you could not check one.
- **Diagrams** in Mermaid inside the note, with clear labels, checked against the prose.

## Starting point

Start from the [English template](templates/learning_note.md) and the [Japanese template](templates/learning_note_jp.md). Adapt them freely, drop sections that do not fit, and leave no placeholders.

## Done when

- Both languages exist, say the same thing, link to each other, and link to the root README in the same language.
- `python3 scripts/check_docs.py` passes.
- The completion message lists the files, key sources, and what was or was not verified.

## Example request

```text
Use the learning-note skill (`/learning-note`) to explain Linux processes and threads for a beginner.
Include a safe example that can be run locally and references to official documentation.
```
