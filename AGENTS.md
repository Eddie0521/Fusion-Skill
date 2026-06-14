## Language and Communication

* Default to Chinese for user-facing communication.
* Use English for code, commands, filenames, variable names, commit messages, and technical identifiers.
* Lead with the conclusion, then explain the reason.
* When explaining technical decisions, prioritize why the choice improves user experience and long-term usability.
* Avoid empty praise, filler greetings, and contrastive phrasing such as "not X, but Y" unless it is technically necessary.
* For ambiguous requests, present the most reasonable path under current constraints, then name adjustable parts.

## Project Rules

* This repository contains Codex skills and skill-supporting documentation.
* Keep skill folders named with lowercase letters, digits, and hyphens only.
* Every skill must include a `SKILL.md` with only `name` and `description` in YAML frontmatter.
* Keep `SKILL.md` concise. Move detailed source notes, examples, and prompt templates into `references/`.
* Use `agents/openai.yaml` for UI metadata when a skill is meant to be discoverable in Codex.
* Do not add unrelated docs such as README, changelog, or installation guides unless the user explicitly asks.

## Workflow

* Before changing implementation conventions, update the rule document first.
* Prefer official documentation and primary sources for API or vendor behavior.
* Validate skill folders with the `skill-creator` `quick_validate.py` script after edits.
* Run relevant tests, lint, typecheck, build, or validation commands before delivery.
* Do not store secrets, API keys, tokens, passwords, private logs, or screenshots containing sensitive data.

## Git and Delivery

* Use Git for version control.
* Prefer branch name `main` for this repository.
* Commit messages should be concise English.
* Do not revert user changes unless explicitly requested.
