# Engineering Evaluation Protocol

## Purpose and scope

Use this protocol when evaluating whether a change to an AI-assisted engineering workflow, model, agent, prompt, tool, configuration, or engineering standard produces a measurable improvement.

The protocol supports controlled, reproducible comparisons. It does not require benchmarking for every change, and it does not prescribe a particular provider, model, evaluation platform, or statistical package.

A benchmark result applies only to the tested task sample, environment, configurations, and period. It is not a universal claim about a model, provider, agent, or workflow.

## 1. Decide whether an evaluation is warranted

Use a structured evaluation when a decision has meaningful uncertainty or impact, for example:

- Selecting or replacing a model, agent, tool, or provider.
- Changing a shared prompt, workflow, policy, or execution strategy.
- Claiming improvements in quality, speed, cost, reliability, or developer effort.
- Comparing materially different approaches before broad adoption.

For a small, low-risk change whose behavior can be directly verified, normal review and testing may be sufficient. Do not create benchmark overhead without a decision it will inform.

Before starting, state the decision to be made, the alternatives, the expected benefit, the risks, and what evidence would change the decision.

## 2. Define the evaluation before running it

Write a short evaluation plan containing:

1. **Question and hypothesis:** what is being compared and what outcome is expected.
2. **Baseline:** the current accepted workflow/configuration or another justified reference.
3. **Candidate:** the exact proposed alternative.
4. **Task population:** the kinds of real engineering work the result is intended to represent.
5. **Task sample:** selected tasks, selection rationale, and exclusions.
6. **Acceptance criteria:** observable task-level correctness, completeness, and safety requirements.
7. **Primary metrics:** a small set directly related to the decision.
8. **Guardrails:** quality or safety conditions that must not regress.
9. **Run design:** repetitions, order, environment controls, and evaluation method.
10. **Decision rule:** what constitutes improvement, regression, no material difference, or inconclusive evidence.
11. **Resource budget:** expected time, model/API usage, compute, and other potentially chargeable resources.

Define these before inspecting results. Do not change success criteria after seeing which alternative performs better. If the plan changes, record why and distinguish exploratory runs from confirmatory runs.

## 3. Select representative tasks

Choose tasks from the intended use cases, not tasks that make one candidate look favorable.

A useful sample may include a mix of:

- Small, well-scoped changes.
- Multi-file changes with caller and downstream impact.
- Debugging and root-cause analysis.
- Tests, regression handling, and failure diagnosis.
- Repository review or security-sensitive reasoning, when relevant.
- Documentation and maintenance work.
- Tasks with ambiguity, constraints, or incomplete context.

Include ordinary work and meaningful edge cases in proportions that reflect the intended workload. Explain any deliberate oversampling of rare but high-risk cases.

Prefer real, completed, sanitized task descriptions and acceptance criteria. Remove secrets, personal data, customer data, and proprietary content that is not approved for the evaluation. Synthetic tasks may supplement the sample, but label them and do not imply they represent production frequency.

Use the same task definitions and starting repository states for each candidate. Preserve task versions, initial commit SHAs, fixtures, and acceptance criteria so the runs can be reproduced.

Do not select only successful historical examples. Include representative failures, difficult tasks, and tasks where the baseline already performs well.

## 4. Control the comparison

For a fair comparison:

- Run baseline and candidate against the same task sample and equivalent starting states.
- Record exact model/provider identifiers, versions, system and task prompts, agent configuration, tools, permissions, context limits, runtime, dependencies, and relevant environment details.
- Keep tool access, network access, time limits, token limits, and other execution budgets equivalent unless the changed variable is specifically under test.
- Change one principal factor at a time where practical. If several factors change together, describe the result as a comparison of complete configurations; do not attribute the outcome to one factor.
- Use fresh or equivalently prepared workspaces between runs. Prevent one run from benefiting from another run's files, context, or intermediate artifacts unless shared state is part of the intended workflow.
- Randomize or alternate candidate order when order, caching, or evaluator fatigue could bias results.
- Repeat stochastic tasks enough to reveal meaningful variability within the available budget. Use paired runs for the same task when practical.
- Record failures, timeouts, incomplete runs, and manual interventions. Do not silently discard unfavorable runs.
- If a provider/model changes during the evaluation, split the results by version/configuration rather than pooling them without explanation.

Exact reproducibility may not be possible for hosted models or changing services. Record this limitation and the run dates.

## 5. Measure outcomes separately

Do not collapse all outcomes into a single score that allows efficiency to compensate for unsafe or incorrect results.

### 5.1 Quality and safety guardrails

Measure the dimensions that matter to the task, such as:

- **Correctness:** acceptance criteria met; tests and expected behavior pass.
- **Completeness:** required files, edge cases, documentation, and operational steps addressed.
- **Regression:** existing behavior broken, tests newly failing, or unintended changes introduced.
- **Security and safety:** vulnerabilities, unsafe permissions, data exposure, destructive behavior, or weakened safeguards.
- **Maintainability:** unnecessary complexity, duplication, brittle implementation, or increased long-term burden.
- **Human acceptance:** reviewer or domain-owner disposition using a consistent rubric.

Define scoring rubrics and pass/fail criteria before evaluation. Where possible, use objective checks and reviewers who do not know which candidate produced the result. Resolve material evaluator disagreements or report them as uncertainty.

A critical security, data-integrity, or safety regression is a disqualifying result for the affected use case, regardless of speed or cost gains. Define other non-inferiority guardrails before the run.

### 5.2 Efficiency measures

Select only metrics relevant to the decision:

- **Elapsed time:** wall-clock duration from task start to a defined completion point; identify waiting and external delays.
- **Active human effort:** focused time spent prompting, supervising, correcting, reviewing, and completing the work. Do not confuse this with elapsed time.
- **Model/API usage:** tokens, requests, or other provider-specific units, with the measurement source and scope.
- **Direct cost:** actual or estimated model, runner, compute, storage, and service charges using a stated pricing basis and date.
- **Rework:** correction cycles, rejected attempts, reverted changes, or additional work needed to meet acceptance criteria.
- **Output size:** diff size, files changed, or code size only as supporting indicators; smaller output is not inherently better.

State exactly when timing starts and stops, what human activity is included, and whether setup, review, retries, and verification are included. Compare like with like.

## 6. Analyze results honestly

Report results at both task level and aggregate level.

- Show the number of tasks and runs, completed and failed runs, and missing observations.
- For paired or repeated runs, show per-task outcomes and paired differences where useful.
- Prefer medians and ranges or distributions for skewed time/cost data; do not rely only on averages.
- Report pass rates and material failure categories, not just an aggregate quality score.
- Show absolute values as well as relative percentages. Include the denominator and calculation for percentage changes.
- Separate observed data from estimates, reviewer judgments, and assumptions.
- Describe outliers and explain any exclusions. Preserve the original result and rationale for any excluded run.
- For small samples, emphasize uncertainty and task-level evidence. Do not imply statistical significance from a handful of runs.
- Do not claim causation when multiple factors changed or the comparison was not controlled.

Avoid cherry-picking metrics, tasks, repetitions, or time windows. A favorable metric does not cancel a failed guardrail.

## 7. Decide and communicate

Use one of these conclusions:

- **Improved:** the candidate meets all guardrails and shows a meaningful improvement on the predeclared primary outcomes.
- **No material difference:** the candidate meets guardrails, but the observed difference is too small or inconsistent to justify a change.
- **Regression:** the candidate violates a guardrail or materially worsens an important outcome.
- **Inconclusive:** sample size, variability, missing evidence, environment changes, or uncontrolled factors prevent a reliable decision.

A recommendation to adopt should state the intended scope, evidence, residual risks, and any rollout or monitoring conditions. A result may justify a limited pilot rather than broad adoption.

The report should include:

- Decision question and conclusion.
- Baseline and candidate identifiers/configurations.
- Task sample, selection method, and exclusions.
- Run count, repetitions, dates, and environment.
- Acceptance criteria, guardrails, and primary metrics.
- Quality, safety, efficiency, and rework results.
- Failures, manual interventions, deviations, and limitations.
- Cost basis and actual resource usage where available.
- Raw results or a durable location for them, where practical.
- Recommendation, confidence, and next validation step.

Retain enough information for another engineer to understand what was compared and how the conclusion was reached.

## 8. Resource, data, and operational safeguards

- Follow [Cost-Aware Automation and Resource Governance](../standards/cost-aware-resource-governance.md) before using paid or metered services. Set a bounded evaluation budget and stop condition.
- Do not use production credentials, secrets, personal data, or customer data unless the evaluation is explicitly authorized and the environment meets applicable security and privacy requirements.
- Use isolated, disposable workspaces for tasks that may modify repositories or execute code. Do not allow candidates to modify the baseline or shared evaluation fixtures.
- Keep permissions and network access to the minimum required. Do not weaken security controls to make candidates comparable.
- Record any manual intervention, permission change, or evaluator assistance that could affect the outcome.
- Stop the evaluation if costs, resource consumption, data exposure, or system behavior exceed the approved scope.

## 9. Re-evaluation and ongoing claims

Re-evaluate when a material part of the tested configuration changes, including model/provider version, agent instructions, tools, permissions, task distribution, or execution environment.

Do not treat an old benchmark as permanent evidence of current performance. Date performance claims and qualify them with the tested scope.

A benchmark is evidence for a decision, not a permanent ranking. Prefer periodic, representative rechecks over continuous benchmarking that has no clear decision value.

## Related guidance

- [Testing and Verification Policy](../standards/testing-policy.md)
- [Cost-Aware Automation and Resource Governance](../standards/cost-aware-resource-governance.md)
- [Estimation and Progress Tracking](../standards/estimation-and-progress-tracking.md)
- [Engineering Review and Repository Audit](engineering-review-and-repository-audit.md)
- [Completion Report](completion-report.md)
