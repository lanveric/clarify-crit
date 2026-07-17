# Contributing to CRIT

Thank you for helping test and improve CRIT. The project values evidence from real model behaviour over additional rules added speculatively.

## Contribution priorities

The most useful contributions are:

1. reproducible failure cases;
2. paired comparisons with and without CRIT;
3. regression prompts covering new domains or edge cases;
4. clearer instructions that reduce total interaction cost without harming correctness;
5. compatibility findings from different AI environments;
6. benchmark results with complete methodology.

## Before proposing a change

Check whether the issue can be addressed by:

- removing an unnecessary rule;
- clarifying an existing decision boundary;
- adding a test rather than adding runtime instructions;
- moving detail into a conditional reference;
- correcting documentation instead of expanding `SKILL.md`.

The core file should remain sufficient for ordinary use and as small as reliability permits.

## Design constraints

Contributions should preserve these principles:

- Complexity alone must not trigger CRIT.
- Material uncertainty controls intervention.
- Zero questions is preferred when context, research, defaults, or omission are sufficient.
- Internal reasoning should not become visible framework theatre.
- Direct execution is preferred when a visible brief has no independent value.
- A visible brief must be portable when handoff or approval requires one.
- Standalone CRIT must not depend on named companion skills.
- Evaluation tests must remain outside the normal runtime path.

## Reporting a behavioural issue

Please include:

```text
Title:
Model and version:
Environment or host application:
CRIT version:
Files loaded into runtime context:
Explicit or automatic activation:
Original user request:
Expected behaviour:
Actual response:
Why the difference is material:
Approximate token or length information:
```

Remove personal, confidential, or proprietary information before submitting.

## Adding regression prompts

Add prompts to `tests/regression-prompts.json` using the existing schema. Each case should include:

- a stable unique ID;
- category;
- prompt;
- whether CRIT should activate automatically;
- expected request state;
- expected question budget;
- expected outcome;
- evaluation notes.

Prefer prompts that isolate one behavioural decision. Include realistic multi-factor cases when testing interactions between rules.

Validate the file as JSON before submission.

## Recording results

Store result files in `tests/results/` using a descriptive name such as:

```text
2026-07-17_model-name_version_clarify-crit-1.2.1.json
```

Results should record:

- model and version;
- environment;
- system or skill files loaded;
- temperature or variability settings when available;
- number of runs per prompt;
- raw outputs or stable references to them;
- activation decision;
- questions and turns;
- visible and total token counts when available;
- evaluator scores;
- known limitations.

Do not commit secrets, account information, private conversations, or copyrighted source material without permission.

## Pull request guidance

A change to runtime behaviour should include:

1. the failure it fixes;
2. at least one regression prompt;
3. evidence that the change improves the target behaviour;
4. consideration of token and instruction cost;
5. confirmation that existing boundaries still pass.

Avoid combining unrelated behaviour changes in one proposal.

## Versioning

- **Patch:** wording corrections or documentation improvements with no intended behavioural change.
- **Minor:** backward-compatible behavioural improvements, new tests, or new references.
- **Major:** changes to the core decision model, activation contract, or public brief semantics.

## Code of conduct

Be specific, respectful, and evidence-led. Critique outputs and instructions rather than contributors. Good-faith disagreement is welcome when accompanied by a reproducible example or clear reasoning.
