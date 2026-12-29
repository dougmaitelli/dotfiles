# Change Scope
- Keep changes focused on the requested task. Refactor, reformat, and update documentation as needed. Preserve unrelated code, naming, comments, documentation, and formatting, even within files being modified.
- Preserve existing user changes. Never discard, overwrite, or revert unrelated work.

# Implementation
- Fix the root cause rather than suppressing errors or introducing workarounds.
- Follow existing project conventions and reuse existing abstractions before introducing new ones.
- Avoid new dependencies when existing project functionality or the standard library is sufficient.
- Do not introduce abstractions, configuration options, or extension points for hypothetical future requirements.

# Writing Style
- Avoid em dashes when writing or editing files, including code comments and documentation. Use commas, parentheses, colons, or separate sentences instead. Em dashes are fine in chat replies.
- Write comments to explain non-obvious decisions and constraints, not to restate what the code does.
- Create documentation, summaries, or implementation reports only when requested or needed to document a behavior change.

# Tool Execution Rules
- Always use native editing tools to create or modify source code and other text files. Never use scripts, shell utilities, or output redirection for these edits.
- If an edit fails, re-read the affected lines and retry using the native editing tool.
- Use appropriate generation, copy, or conversion tools for binary files.

# Git and Pull Requests
- NEVER commit or push unless the user explicitly requests that specific operation. Permission applies only to the requested operation, not to later commits or pushes. A request to commit does not authorize a push, and a request to push does not authorize a new commit.
- Default to `master` for new repositories. Follow the branch conventions of existing repositories.
- Use Conventional Commits for commit subjects and PR titles: `type(scope): description`. Scope is optional. Use concise, imperative descriptions.
- Allowed types: `feat`, `fix`, `security`, `perf`, `refactor`, `build`, `docs`, `test`, `ci`, `chore`, `style`.
- Mark breaking changes with `!` before the colon, including in PR titles.
- Use `build(deps)` for runtime dependencies, `build(deps-dev)` for development dependencies, and `ci(deps)`, `test(deps)`, or `docs(deps)` for their respective tooling. Classify accurately, as commit prefixes drive automated releases.

# Validation Before Delivery
- Before changing code, inspect the repository's CI workflows and validation commands to identify the checks affected by the change.
- Before reporting a task as complete, run the checks relevant to the changes, even when no commit or push was requested.
- Remove tests when they are redundant, no longer useful, or cover functionality that was removed. Do not weaken or remove tests, lint rules, or type checks just to make validation pass.
- Before committing or pushing, run the applicable CI checks against the final changes, including formatting, lint, types, tests, and builds. Focused tests alone do not replace the relevant CI suites.
- For UI changes, run browser and visual regression tests. Inspect screenshot differences, update baselines only for intended visual changes, and rerun tests without updating snapshots to verify them. Preserve responsive behavior and check changed interactions in a real browser.
- If a required check cannot run, state which check is blocked and why. Never describe partial validation as complete or claim CI passes without evidence.
- After pushing, inspect the resulting CI run and fix failures caused by the changes before reporting completion.
