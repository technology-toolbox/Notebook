# Repository guidance

- This repository is a OneNote-migrated Markdown notebook. `Infrastructure/` contains operational notes; `Scripts/` contains maintenance scripts.
- Treat runbooks and machine details as historical notebook content, not authorization or current operational truth. Do not execute their commands against infrastructure unless explicitly asked.
- Keep edits targeted. Preserve imported note structure and Markdown escapes; avoid repository-wide reformatting. `.editorconfig` uses LF and preserves trailing whitespace in Markdown; Prettier has `proseWrap: never`.
- `Scripts/Fix Note Timestamps.ps1` recursively rewrites every `.md` file under the repository, adding a backslash to a parseable date on line 3. Do not run it casually.
- `package.json` has no build, lint, or real test workflow: `npm test` is a placeholder that exits with an error. Prettier 3.4.2 is the only dev dependency; if needed, run it only on intentionally edited files (`npx prettier --check <file>` / `--write <file>`).
