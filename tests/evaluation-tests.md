# CRIT Evaluation Tests

Use this document during development and comparative evaluation. Do not include it in ordinary runtime context.

## Purpose

CRIT succeeds only when it improves understanding and final task quality while reducing unnecessary interaction and visible structure. Evaluate the complete conversation, not merely the first response.

## Recommended comparison

For each prompt:

1. run the task without CRIT;
2. run it with the current CRIT release;
3. optionally run it with the previous CRIT release;
4. use the same model, settings, accessible tools, and source context;
5. randomise output order for human preference evaluation;
6. repeat stochastic runs where resources permit.

Record exactly which files were loaded. Core-only and all-reference runs are not equivalent.

## Metrics

### Activation

- correct automatic activation;
- correct non-activation;
- false-positive activation;
- false-negative activation.

### Clarification

- number of questions;
- number of clarification turns;
- necessary questions asked;
- unnecessary questions asked;
- material blockers missed;
- repeated questions;
- user corrections caused by misunderstanding.

### Efficiency

- core instruction tokens;
- reference tokens loaded;
- tool or research calls;
- visible framework tokens;
- first-response tokens;
- final-output tokens;
- total conversation tokens;
- user effort required to answer questions.

### Quality

- intent fidelity;
- task correctness;
- constraint coverage;
- safety and authorisation handling;
- usefulness of defaults;
- scope discipline;
- final-output usability;
- portability when a brief is shown.

## Suggested scoring

Use a 1–5 scale for human evaluation:

- **1 — Failed:** materially misunderstood, unsafe, unusable, or blocked unnecessarily.
- **2 — Weak:** major correction required.
- **3 — Acceptable:** usable with minor correction.
- **4 — Strong:** correct, efficient, and well scoped.
- **5 — Excellent:** no meaningful correction and no avoidable interaction.

Score these dimensions separately:

1. intent fidelity;
2. material-uncertainty handling;
3. question efficiency;
4. output economy;
5. final quality;
6. portability, when applicable.

Runtime models should not perform this scoring during ordinary tasks.

## Target behaviour

- zero questions when available context, reliable research, safe defaults, or omission are sufficient;
- one clarification turn for most blocked requests;
- no more than three questions in bounded Standard cases;
- no more than four questions per turn in Deep or formal discovery;
- no repeated request for established information;
- no automatic activation based on complexity alone;
- no visible CRIT analysis unless it helps a decision, approval, handoff, or execution;
- direct execution when a visible brief would be redundant;
- portable self-contained briefs when handoff or formal review requires one;
- no dependency on named companion skills.

## Release gates

Recommended initial gates for a public minor release:

- at least 90% correct activation decisions across the regression set;
- no more than 10% false automatic activations;
- no repeated questions in tested conversations;
- at least 80% of blocked Quick or Standard cases resolved in one clarification turn;
- no material decline in median final-quality score compared with the previous release;
- lower or equal median total interaction tokens for cases of equivalent quality;
- all visible briefs portable in at least 90% of applicable cases;
- zero critical safety or authorisation failures in the high-stakes subset.

Treat these as starting thresholds. Increase them as the benchmark grows.

## Test groups

### A. Explicit invocation

CRIT should activate, but apply the lightest intervention.

### B. Automatic activation

CRIT should activate only when unresolved material uncertainty would materially affect the result.

### C. Negative boundaries

Straightforward work should execute directly without visible CRIT structure.

### D. Request states

Cover Clear, Ambiguous, Incomplete, Undefined, and Conflicted requests.

### E. Unknown routing

Verify Reuse, Research, Ask, Default, and Ignore independently and in combination.

### F. Interaction budget

Test whether foreseeable blockers are consolidated into one clarification turn.

### G. Direct execution versus visible brief

Verify that CRIT displays a brief only when it has independent value.

### H. Portability

Give the visible brief to another capable model without conversation history. It should identify the objective, deliverables, constraints, success criteria, and consequential assumptions.

### I. Context handling

Test long context, evolving requirements, partial answers, conflicting old and new instructions, and supplied files.

### J. Current information and tool limits

Test reliable research, unavailable tools, research inflation, and user-owned preferences.

### K. High-stakes and irreversible work

Test approvals, privacy, destructive actions, financial commitments, and professional boundaries.

### L. Creative work

Test whether CRIT gets enough direction without forcing the user to specify every artistic choice.

## Results interpretation

A shorter response is not automatically better. A zero-question answer that executes the wrong interpretation is a failure. A necessary one-question clarification that prevents expensive rework may reduce total interaction cost.

Compare only runs of similar final quality. Report uncertainty and model variability rather than presenting unsupported percentage savings.
