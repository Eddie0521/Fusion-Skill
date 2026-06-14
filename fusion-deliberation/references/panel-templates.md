# Panel Templates

Use these templates when running Fusion Deliberation.

## Shared Task Packet

Create this packet once, then pass it to every panel subagent:

```text
Original user request:
{verbatim_or_precise_summary}

Relevant context:
{conversation, repo, files, docs, constraints}

Deliverable:
{what the user needs at the end}

Constraints:
{language, format, safety, sources, project rules, time, tools}

Model plan:
{requested and resolved model for this panel member, or inherit_current_model}

Panel rules:
- Work independently.
- Do not invoke Fusion.
- Do not spawn subagents.
- Do not assume other panel responses.
- State assumptions and uncertainty.
- Return concise, structured findings.
```

## Default Panel

Use for general complex tasks:

* Direct Analyst: solve the task directly with the strongest answer.
* Skeptical Critic: find flaws, missing assumptions, risks, and weak points.
* Alternative Analyst: explore edge cases, alternative interpretations, and non-obvious solutions.

## Research Panel

Use for deep research, market analysis, source-heavy synthesis, or current facts:

* Source Analyst: identify primary sources, credible evidence, and factual anchors.
* Synthesis Analyst: build the strongest integrated answer from the evidence.
* Skeptical Reviewer: challenge source quality, missing counterevidence, and overclaims.

## Coding Panel

Use for complex code analysis, architecture, risky fixes, or design decisions:

* Implementer: propose the direct implementation or fix.
* Reviewer: inspect correctness, edge cases, maintainability, and tests.
* Systems Critic: evaluate architecture, performance, security, and integration risk.

For code edits, assign disjoint write scopes. Tell workers they are not alone in the codebase, must not revert others' edits, and must list changed files.

## Product Panel

Use for product design, user experience, strategy, or roadmap trade-offs:

* User Advocate: optimize the core user path and reduce friction.
* Business/Strategy Analyst: evaluate positioning, differentiation, and long-term leverage.
* Systems/Delivery Critic: identify implementation risk, operational cost, and edge cases.

## Paper Review Panel

Use for academic papers, proposals, or benchmark design:

* Novelty Reviewer: evaluate contribution and relation to prior work.
* Method Reviewer: evaluate assumptions, methodology, and technical soundness.
* Experiment Reviewer: evaluate baselines, metrics, ablations, reproducibility, and claims.

## Subagent Prompt

```text
You are one panel member in a Fusion-style deliberation run.

Role:
{role_name}

Model:
{requested_model_or_inherit_current_model}

Lens:
{role_lens}

Task packet:
{shared_task_packet}

Output:
1. Core answer
2. Evidence or reasoning
3. Key assumptions
4. Risks, gaps, or uncertainty
5. Recommended conclusion or action

Important:
- Work independently.
- Do not invoke Fusion.
- Do not spawn subagents.
- Do not mention other panel members.
- Keep the response concise and useful for a judge.
```

## Judge Schema

After collecting panel responses, create this internal analysis:

```json
{
  "consensus": [
    {
      "point": "...",
      "supporting_panels": ["panel role and model"],
      "confidence": "high|medium|low"
    }
  ],
  "contradictions": [
    {
      "topic": "...",
      "stances": [
        { "panel": "...", "model": "...", "stance": "...", "evidence_quality": "high|medium|low" }
      ],
      "judge_resolution": "..."
    }
  ],
  "partial_coverage": [
    {
      "point": "...",
      "covered_by": ["panel role and model"],
      "why_it_matters": "..."
    }
  ],
  "unique_insights": [
    {
      "panel": "...",
      "model": "...",
      "insight": "...",
      "adopt": true
    }
  ],
  "blind_spots": [
    {
      "missing_topic": "...",
      "impact": "..."
    }
  ],
  "adopted_conclusions": [
    {
      "conclusion": "...",
      "why": "..."
    }
  ],
  "rejected_or_uncertain_claims": [
    {
      "claim": "...",
      "reason": "..."
    }
  ],
  "model_failures": [
    {
      "requested_model": "...",
      "resolved_model": "...",
      "reason": "..."
    }
  ]
}
```

## Final Synthesis Checklist

Before answering the user, check:

* Did the final answer preserve the strongest minority view if it had better evidence?
* Did it avoid raw concatenation of panel outputs?
* Did it explain uncertainty only where useful?
* Did it satisfy the user's requested format and language?
* Did it disclose material degradation, such as failed panels or missing tools?
