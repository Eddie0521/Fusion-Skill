# Model Selection

Use this reference whenever the user names panel models, asks for a cheaper/faster/stronger panel, or the host runtime does not support built-in model routing.

## Default

If the user does not specify panel models:

```yaml
panel_models: inherit_current_model
judge: current_model
final_synthesizer: current_model
```

Every panel subagent should run as the current model or the host runtime's default subagent model.

## User-Specified Models

Honor explicit user model choices when the host agent runtime can route subagents to those models.

Examples:

```text
"Use 5.4 Mini"
```

Run the default number of panel subagents with the host model that best matches `5.4 Mini`.

```text
"Use Kimi K2.6, DeepSeek v4, and Flash MIMO v2.5"
```

Run one panel subagent per requested model, preserving the user-specified list as the panel model plan.

```text
"Use two cheap models and one strongest model"
```

Choose host-supported models matching the cost/performance intent. If model availability is unclear, state the planned mapping before running the panel.

## Provider-Agnostic Rules

Do not hard-code Codex-only model names into the skill behavior.

Use the host runtime's native model routing mechanism:

* Codex: use the subagent `model` override only when the requested model is supported by the available subagent tool.
* Claude Code: use Claude Code's native model or subagent routing if available.
* OpenCode: use OpenCode's native agent/model routing if available.
* Other agent runtimes: use their native model selection syntax or configuration.

If the runtime cannot route to the requested model, do not pretend it did.

## Panel Size From Models

Use these rules:

* No user model specified: use the default panel size.
* One user model specified: run the default panel size with that model.
* Multiple user models specified: panel size equals the number of requested models, capped by the skill maximum unless the user explicitly asks to exceed it and the host supports it.
* User specifies both models and roles: pair models and roles in the user-provided order.
* User specifies fewer models than roles: reuse the last specified model or ask only if that would materially change cost or quality.
* User specifies more models than roles: assign default lenses cyclically, then preserve model names in the judge report.

## Model Plan

Before spawning, construct an internal model plan:

```yaml
panel:
  - role: Direct Analyst
    requested_model: "..."
    resolved_model: "..."
    status: available|unavailable|approximated
  - role: Skeptical Critic
    requested_model: "..."
    resolved_model: "..."
    status: available|unavailable|approximated
judge:
  requested_model: current_model
  resolved_model: current_model
final_synthesizer:
  requested_model: current_model
  resolved_model: current_model
```

Keep this plan internal unless model availability, cost, latency, or approximation affects the user.

## Degradation

If a requested model is unavailable:

* Use an exact host-supported alias if one is obvious.
* Use an approximation only if the user allowed approximate matching or the task is low-risk and the substitution does not change the user's intent.
* Otherwise stop and say which requested models are unavailable in the current runtime.

If some requested panel models fail:

* Continue when at least one useful panel response exists.
* Include failed model names in the internal judge analysis.
* Mention the failure in the final answer only when it changes confidence, coverage, cost, or user expectations.

## Judge Model

Default judge is always the current model.

Only change the judge model when the user explicitly asks, for example:

```text
"Use Kimi, DeepSeek, and Gemini as panel, but judge with Claude."
```

If the requested judge is unavailable, ask before substituting because the judge controls final selection quality.
