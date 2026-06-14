# Project Rules

This project turns OpenRouter Fusion-style deliberation into a Codex skill.

## Product Principle

User experience is the highest priority. The skill should make complex tasks feel smoother by automatically choosing when parallel subagents are worth the latency, preserving independent reasoning, and returning a clear final answer instead of exposing raw orchestration noise.

## Skill Design Rules

* Keep the public trigger description broad enough for explicit Fusion requests and complex multi-perspective work.
* Encode the core Fusion behavior as a strict workflow: route, fan out, collect, judge comparatively, synthesize, and degrade gracefully.
* Preserve OpenRouter's publicly documented distinction between panel responses, judge analysis, and outer-model final synthesis.
* Keep model selection provider-agnostic: default to the current model, honor user-specified panel models when the host agent runtime supports them, and clearly degrade when requested models are unavailable.
* Use references for detailed OpenRouter behavior, judge schema, and subagent prompt templates.
* Avoid claiming exact parity with private OpenRouter internals; claim high-fidelity alignment with public behavior.

## Validation Rules

* Run `quick_validate.py` against every skill folder before delivery.
* Inspect generated `agents/openai.yaml` after initialization or regeneration.
* Prefer forward testing with subagents when the environment makes it available and the task does not require extra approvals.
