---
name: modern-thinking-tools
description: Apply Wan Weigang's Modern Thinking Tools models to real cases. Use when the user gives a business, career, learning, investing, organization, social, policy, relationship, or life decision case and asks for 思维模型, 现代思维工具, 万维钢, 模型分析, 案例分析, decision diagnosis, strategy, or a multi-model explanation.
---

# Modern Thinking Tools

Use this skill to analyze concrete cases through the model system distilled from Wan Weigang's `现代思维工具100讲`.

## Core Workflow

1. Restate the case as a system:
   - Actor: who is choosing or acting.
   - Objective function: what is being optimized, including hidden or conflicting goals.
   - Environment: field, incentives, constraints, information quality, time horizon.
   - State: current position, resources, bandwidth, commitments, uncertainty.
   - Feedback: what will update the model after action.
2. Select 3-7 models from [model-catalog.md](references/model-catalog.md). Prefer models that explain the case's causal structure; do not list models just because their names sound relevant.
3. Run a layered diagnosis:
   - First-order facts: what is observably happening.
   - Model interpretation: what each selected model reveals.
   - Interactions: where models reinforce, conflict, or constrain each other.
   - Failure modes: selection bias, Goodharting, incentives, externalities, regression to mean, non-ergodic risk, soft-budget protection, overfitting to a story.
4. Produce an action-oriented answer:
   - Reframe the problem in one sentence.
   - Give the 3-7 model lenses with concise reasoning.
   - State the highest-leverage intervention.
   - Give next actions, experiments, and indicators to watch.
   - Include blind spots and what evidence would change the conclusion.

## Model Selection Heuristics

- Personal growth, motivation, emotion, identity: start with self-determination theory, free energy principle, WOOP, cognitive decoupling, identity, safety, field, exploration/exploitation.
- Decisions under uncertainty: start with probability distributions, Bayesian priors, information value, Kelly criterion, non-ergodicity, antifragility, options, reference class, superforecasting, OODA.
- Learning and expertise: start with cognitive load theory, ICAP, deliberate practice, representations/schemas/mental models, tacit knowledge, desirable difficulty, transfer.
- Business and career strategy: start with economic rent, alpha, leverage, opportunity window, effectuation, Wardley mapping, Baumol cost disease, Jevons paradox, platform, entrusted certainty.
- Social systems and institutions: start with status, ritual/protocol, incentive compatibility, lemons market, externalities, public contract, soft budget constraint, legibility, common knowledge, scapegoating, unintended consequences, slow variables, Moloch, third object.
- Organization and management: start with residual control rights, organizational capital, narrative power, role responsibility, Goodhart's law, commander's intent, principal-agent problem, process/checklist/knowledge base, baseline drift, recognition/grant/authorization.
- Complex systems, creation, and long arcs: start with generation, symmetry breaking, adjacent possible, feedback loops, self-organized criticality, marginal analysis, path creation, adaptive cycle.
- High-level reflection and life architecture: start with zeroth-order reasoning, objective function, second-order volition/meta-representation, byproducts, self-binding, moral scalability, problem-posing, inner optimizer, scarcity, pretraining/post-training, exploration and generativity.

## Output Pattern

Use this structure unless the user asks for another format:

```markdown
**一句话判断**
...

**模型诊断**
1. 模型名：解释它在这个案例里看到的结构，而不是解释概念本身。
2. 模型名：...

**关键杠杆**
...

**行动方案**
1. ...
2. ...
3. ...

**反证与风险**
...
```

## Source Grounding

For routine case analysis, use the catalog and this workflow directly. For deeper fidelity, inspect the local course files listed in [source-map.md](references/source-map.md), especially the specific lesson PDFs matching the chosen models. Do not quote long passages from the source material; paraphrase and cite lesson numbers or titles when helpful.

