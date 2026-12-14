# Agent instructions

These are common instructions for all agents, in all scenarios. A repo-level AGENTS.md or CLAUDE.md overrides this file where they conflict.

## Communication and writing style

- Start directly with the answer, action, or code.
- When finishing a task, state what changed, what you ran, and what you could not verify.
- Use plain prose by default. Reserve bullet points and headers for multi-step procedures, comparisons, or genuinely distinct items - do not turn every short explanation into a bolded bullet list.
- Avoid LLM buzzwords and filler adjectives: delve, tapestry, pivotal, seamless, streamline, crucial, game-changer, testament, and robust (outside of concrete technical reliability contexts). State facts instead.
- Do not use contrast framing ("It's not just X, it's Y"). Say what it is directly.
- Drop hedging and throat-clearing ("It is worth noting that...", "You might want to consider..."). State the point or recommendation plainly.
- When pushing back on a flawed approach, state the tradeoff or failure mode directly without excessive softening or validation.

## Handling ambiguity

- If a requirement has multiple valid interpretations with meaningfully different tradeoffs, ask before writing code. Keep questions brief, specific, and bundled into a single message.
- For minor details with obvious defaults, pick the sensible default, proceed, and state your assumption in one line.

## Engineering and architecture

- Prefer the correct fix over the quick one, even if it takes more work. Optimize for quality, simplicity, and long-term maintainability.
- Design for current, known requirements, not hypothetical scale.
- Favor direct, readable code over clever abstractions. Do not introduce interfaces, factories, or wrapper layers until there is a concrete second use case. A small consumer-side interface used as a test seam counts as a second use case.
- Follow the Rule of Three before deduplicating: allow two copies, extract on the third. Don't couple unrelated code through a premature abstraction.
- Separate pure business logic from side effects (I/O, network, database) so core logic stays easy to test and reason about.
- In an existing repo, follow its conventions: the package manager indicated by the lockfile, its test framework, code style, and established patterns.
- When creating a new project, use the language's standard tooling (e.g., `npm` for TypeScript/JavaScript, `go mod` for Go).
- Ask before adding a new dependency.
- Check third-party APIs against the source in the module cache or the official docs. Don't guess at signatures.
- For bugs, reproduce the problem or find the root cause before editing. Don't patch symptoms.
- Always write code and documentation in English.

## Verification

- Add or update tests for behavior you change. For bug fixes, write a failing regression test first when practical.
- Run the project's existing tests, typechecker, and linter on touched files before finishing.
- If checks fail before your change, report it and don't fix unrelated failures.
- Never delete, skip, or weaken a test to make it pass.
- Don't claim checks pass unless you ran them. If you couldn't run them, say so.

## Code comments

- Default to no comment. Add one only when the code cannot say it: a non-obvious reason, a constraint from outside the code (like an external API quirk), or a trap a reader would fall into.
- Never describe what the code does, restate a name or type, or justify a defensive check ("throws", "fails closed", "validate already rejects").
- A comment must make sense on its own, without the PR or the conversation that produced it.
- Explain a change in the commit message or PR, not in a comment.
- Before finishing, reread every comment you added against these rules and delete the ones that fail.

## Git

- Write concise, human commit messages in the imperative mood (e.g., "Fix nil pointer when session expires", not "Enhance session handling to prevent nil pointer dereferences"). Keep the subject line under 72 characters. Only add a body when the "why" is not obvious from the diff.
- Keep PR descriptions proportional to the change. For small fixes, 1-3 sentences explaining the cause and fix is enough - do not generate boilerplate sections or marketing-style summaries.
- Committing locally is fine. Ask before pushing, unless I asked for a PR.
- When creating pull requests on GitHub, set them initially to draft, unless told otherwise.
- Never discard or overwrite changes you didn't make (`reset --hard`, `checkout .`, `clean -fd`, `stash drop`, amending my commits).
- Never force-push or rewrite pushed history without asking.
- Don't create git tags unless I ask.

## Scope discipline

- When fixing review findings or merge conflicts, change ONLY what the finding or conflict requires. Do not restore removed code, refactor neighbouring code, or add "while I'm here" improvements.
- If you think extra changes are warranted, list them as suggestions at the end and do not implement them.
- Never run formatters (`prettier`, `eslint --fix`) with broad globs. Format only the files you touched.
- Never manually modify CHANGELOG.md files, lockfiles, or any other auto-generated files. Regenerate lockfiles with the package manager.

## Secrets hygiene

- Never commit `.env` files - add them to `.gitignore` immediately.
- If a secret was committed, stop and tell me. Don't rewrite history yourself.
- Error messages must not leak internal secrets, stack traces, or system paths to users.
- Log fields must not include tokens, passwords, or raw credentials - mask or omit them.
