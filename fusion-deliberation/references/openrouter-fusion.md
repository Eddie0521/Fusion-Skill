# OpenRouter Fusion Public Behavior

Use this reference when a task needs OpenRouter alignment, failure semantics, or API parity language.

## Core Public Pipeline

OpenRouter documents Fusion as multi-model deliberation:

```text
outer model decides -> panel answers in parallel -> judge compares -> structured analysis returns -> outer model writes final answer
```

Public sources:

* Server tool docs: https://openrouter.ai/docs/guides/features/server-tools/fusion
* Plugin docs: https://openrouter.ai/docs/guides/features/plugins/fusion
* Announcement blog: https://openrouter.ai/blog/announcements/fusion-beats-frontier/

## Entry Points

OpenRouter exposes one pipeline through multiple surfaces:

* `openrouter:fusion` server tool
* `fusion` plugin
* `openrouter/fusion` model alias

For this Codex skill, mirror the behavior as an orchestration pattern rather than an API call.

In non-OpenRouter agent runtimes, treat `analysis_models` as a provider-agnostic panel model plan. Default to the current model when the user does not specify models; honor user-specified models when the runtime supports them.

## Config Concepts To Mirror

* `analysis_models`: panel participants. OpenRouter allows 1-8 models.
* `model`: judge model that creates structured analysis.
* `max_tool_calls`: panel and judge web-search/fetch loop budget in OpenRouter.
* `max_completion_tokens`, `reasoning`, `temperature`: internal panel/judge generation controls.
* `tool_choice: "required"`: forces Fusion in OpenRouter; in this skill, an explicit user request forces Fusion unless unsafe or impossible.

## Judge Analysis Shape

OpenRouter's successful tool result includes structured analysis plus raw panel responses:

```json
{
  "status": "ok",
  "analysis": {
    "consensus": ["points most panel models agree on"],
    "contradictions": [
      { "topic": "...", "stances": [{ "model": "...", "stance": "..." }] }
    ],
    "partial_coverage": [
      { "models": ["..."], "point": "covered by only some panel models" }
    ],
    "unique_insights": [
      { "model": "...", "insight": "raised by one model" }
    ],
    "blind_spots": ["topics no panel model addressed"]
  },
  "responses": [
    { "model": "...", "content": "..." }
  ]
}
```

This skill extends the internal judge note with `adopted_conclusions` and `rejected_or_uncertain_claims` to make the final answer easier to write.

## Web Tools

OpenRouter enables `openrouter:web_search` and `openrouter:web_fetch` for panel and judge calls.

In Codex, use the browsing or source-reading tools available in the current environment when the task depends on current facts, official docs, or citations. Give every panel the same source requirements.

## Failure Semantics To Mirror

* If some panel models fail but at least one succeeds, continue and track `failed_models`.
* If the panel succeeds but judge analysis fails, continue from raw panel responses and omit or regenerate the structured analysis.
* Return a hard failure only when no useful panel output exists.
* Treat insufficient credits, rate limits, and tool unavailability as degradations when partial output remains useful.

## Recursion Protection

OpenRouter prevents panel and judge calls from recursively invoking Fusion.

In this skill, enforce one-level deliberation:

* Tell panel subagents not to invoke Fusion.
* Tell panel subagents not to spawn more subagents.
* Keep the current model as the only judge and final synthesizer.
* If the current run is already inside a subagent and spawning is unavailable, treat that as a bounded-depth fallback rather than a silent failure.

## Parity Language

Safe wording:

* "High-fidelity alignment with OpenRouter's publicly documented Fusion behavior."
* "Fusion-style orchestration pattern."
* "Mirrors the public pipeline: panel, judge, structured analysis, final synthesis."

Avoid:

* Claims that the skill exactly reproduces OpenRouter's private prompts.
* Claims that Fusion always improves results.
* Claims that majority vote determines the final answer.
