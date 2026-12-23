# Repository Instructions

[日本語](CLAUDE_jp.md)

A personal workspace for learning, experiments, and development. These are the only fixed rules; use your own judgment for everything else. This English file is canonical; `CLAUDE_jp.md` is a reading aid.

## Documentation

- Write authored documents in English with a Japanese translation beside them (`README.md` → `README_jp.md`). Link the two to each other and update both in the same commit.
- Translate prose only; keep code, commands, paths, and identifiers unchanged. In Japanese, put no space between Japanese characters and adjacent half-width text (`Claude Codeの設定`).
- Keep diagrams inside Markdown (Mermaid, ASCII trees). Link each learning note and application README back to the root README in the same language.
- In learning notes, show the whole first (an overall diagram and its explanation), then explain each part with concrete examples.
- In learning notes, cite sources and distinguish facts, interpretation, and anything unverified.

## Applications

- Each application has a `README.md` and `README_jp.md` that explain how to set it up, run it, and test it, linked from the root READMEs. Keep them current with the code.

## Layout

- Put study notes in `learning/<topic>/` and applications in `projects/<name>/`. Use `snake_case` for new files and directories; skill directories use `kebab-case`.

## Validation

- After changing documentation, run `python3 scripts/check_docs.py`. The `Stop` hook and CI run it too. For code, run the project's own tests. Report results as they are.

## Git

- Sync with `origin/main` before editing. Commit each completed change with an English message and push it to the working branch. Open or update a draft pull request when the host allows it.
- Without explicit instruction, do not push to `main`, force-push, merge, release, or deploy.
- Never commit secrets or local-only files (`.claude/settings.local.json`, `CLAUDE.local.md`).
- The `codex` branch is an archive of the earlier Codex and Copilot setup; leave it alone.
