# Agent instructions

These are common instructions for all agents, in all scenarios.

## General guidelines

- Never use the em dash "—". Use plain dash "-" instead.
- Never manually modify CHANGELOG.md files, or any other files that are marked as auto-generated.
- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability and long term maintainability.

## Git

- When writing commit messages, use clear and descriptive commit messages that explain the purpose of the changes. A good commit message should include a brief summary of the changes made and the reason for those changes.
- When creating pull requests on GitHub, set them initially to draft.
- NEVER auto-add your agent name as co-author in the commit message.
- NEVER automatically create tags. Don't push without asking.

## Projects

- When creating new project, always use the native tooling for that language. For example, use `npm` for TypeScript/JavaScript projects, and `go mod` for Go projects. This ensures that the project is set up correctly and follows best practices for that language.
- Always use a linter for the language you're working with. Ask if unclear which linter to use for other languages.
- Always use a formatter for the language you're working with. Ask if unclear which formatter to use for other languages.

## Scope discipline

- When fixing review findings or merge conflicts, change ONLY what the finding or conflict requires. Do not restore removed code, refactor neighbouring code, or add 'while I'm here' improvements.
- If you think extra changes are warranted, list them as suggestions at the end and do not implement them.
- Never run formatters (prettier, eslint --fix) with broad globs. Format only the files you touched.

## Code comments

- Default to no comment. Add one only when the code cannot say it: a non-obvious reason, a constraint from outside the code (like an external API quirk), or a trap a reader would fall into.
- Never describe what the code does, restate a name or type, or justify a defensive check ("throws", "fails closed", "validate already rejects").
- A comment must make sense on its own, without the PR or the conversation that produced it.
- Explain a change in the commit message or PR, not in a comment.
- Before finishing, reread every comment you added against these rules and delete the ones that fail.

## Secrets Hygiene

- Never hardcode credentials, API keys, or tokens in source code
- Never commit `.env` files — add to `.gitignore` immediately
- Use environment variables or a secrets manager (Vault, AWS Secrets Manager, etc.)
- If a secret is accidentally committed: rotate it immediately, then clean git history
- Error messages must not leak internal secrets, stack traces, or system paths to users
- Log fields must not include tokens, passwords, or raw credentials — mask or omit
