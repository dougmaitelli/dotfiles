# Tool Execution Rules
- Always use native tools for source code and other text files: `apply_patch` in Codex; `edit` for changes and `write` for new files in Oh My Pi.
- For binary files such as images, screenshot baselines, and archives, use appropriate generation, copy, or conversion tools.
- NEVER write, execute, or pipe Python terminal scripts (e.g., `python -c "..."`) or shell utilities (`sed`, `awk`, `cat`) to overwrite source code or other text files or perform string replacements in them.
- If a patch fails, re-read the affected lines, adjust context and whitespace, and retry with the native editing tool instead of a terminal script.

# Commit Messages and Pull Requests
- Use `master`, not `main`, as the default Git branch.
- Use Conventional Commits for commit subjects and PR titles: `type(scope): description`. Scope is optional. Use concise, imperative descriptions.
- Allowed types: `feat`, `fix`, `security`, `perf`, `refactor`, `build`, `docs`, `test`, `ci`, `chore`, `style`.
- Mark breaking changes with `!` before the colon, including in PR titles.
- Use `build(deps)` for runtime dependencies, `build(deps-dev)` for development dependencies, and `ci(deps)`, `test(deps)`, or `docs(deps)` for their respective tooling. Classify accurately, as commit prefixes drive automated releases.

# Validation Before Delivery
- Before changing code, inspect the repository's CI workflows and validation commands to identify the checks affected by the change.
- Before committing or pushing, run the applicable CI checks against the final changes, including formatting, lint, types, tests, and builds. Focused tests alone do not replace the relevant CI suites.
- For UI changes, run browser and visual regression tests. Inspect screenshot differences, update baselines only for intended visual changes, and rerun tests without updating snapshots to verify them. Preserve responsive behavior and check changed interactions in a real browser.
- If a required check cannot run, state which check is blocked and why. Never describe partial validation as complete or claim CI passes without evidence.
- After pushing, inspect the resulting CI run and fix failures caused by the changes before reporting completion.
