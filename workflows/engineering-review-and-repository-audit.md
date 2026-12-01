# Engineering Review and Repository Audit

## Purpose and boundaries

Use this workflow to evaluate a proposed or completed change, or to assess a repository's engineering health. It turns the review expectations in [Code Quality](../standards/code-quality.md), [Lean Engineering Practices](../standards/lean-engineering-practices.md), [Testing and Verification](../standards/testing-policy.md), and [Security and Operational Safety](../standards/security-policy.md) into a repeatable, evidence-based assessment.

This workflow is **read-only by default**. Reviewing or auditing does not authorize code changes, dependency updates, cleanup, issue creation, or remediation. Obtain separate authorization before making changes.

Choose the narrowest scope that answers the request:

- **Change review:** a diff, commit, branch, pull request, or named set of files.
- **Repository audit:** a package, subsystem, critical flow, or whole repository.
- **Focused investigation:** a named concern such as authorization, data integrity, performance, or unnecessary complexity.

Do not silently expand a change review into a whole-repository audit. For a large repository, prioritize high-risk paths and disclose the sampling boundary.

## 1. Establish context

Before assessing quality:

1. Confirm the review target and comparison base. If the user names no target, inspect the current uncommitted changes; if none exist, inspect the latest commit and state that choice.
2. Read repository instructions, README, relevant architecture and domain documentation, build/deployment configuration, dependency manifests, and applicable tests.
3. Identify the expected users, deployment topology, workload, supported runtimes, and operational constraints from repository evidence. Separate documented facts from assumptions.
4. For a change review, inspect the diff and then follow affected behavior into relevant callers, callees, consumers, data flows, configuration, tests, fixtures, and public contracts.
5. For a repository audit, map entry points and major flows end to end: input, validation, authorization, processing, persistence, external effects, and output. Prioritize authentication, sensitive data, money, destructive writes, concurrency, background jobs, and critical integrations.
6. Check the Git state and preserve unrelated work. Do not modify the target while reviewing.

If evidence is unavailable, do not infer that a behavior, test, caller, or control does not exist. Record the uncertainty and the search boundary.

## 2. Assess the relevant dimensions

Select only dimensions relevant to the target, but consider these in order:

1. **Correctness:** incorrect results, crashes, boundary cases, inconsistent business rules, broken contracts, or incomplete behavior.
2. **Security and safety:** authorization gaps, injection, unsafe trust boundaries, secret exposure, privacy failures, data loss, unsafe partial operations, or missing audit controls.
3. **Reliability and concurrency:** retries, idempotency, transactions, race conditions, resource lifecycle, failure recovery, and cross-process state.
4. **Scale and performance:** compare behavior with the documented or reasonably established workload. Look for material bottlenecks such as unbounded growth, N+1 access, repeated work on hot paths, quadratic processing, or process-local state where shared state is required.
5. **Verification:** meaningful logic or high-risk behavior without a regression check that would detect its failure; tests that do not exercise the relevant behavior; and important supported environments that remain unverified.
6. **Maintainability and lean design:** demonstrably dead or duplicated code, existing capabilities that should be reused, unnecessary dependencies, speculative abstractions, unused configuration, or responsibilities combined in a way that materially obstructs change or testing.

Do not report style preferences, hypothetical future problems, or micro-optimizations without a concrete consequence. Do not assume shorter code is better. Apply the existing AES safety and verification policies even when a simpler implementation appears possible.

## 3. Verify each candidate finding

Before reporting a finding:

- Re-read the relevant implementation and its context.
- Confirm the scenario can occur under the stated inputs, permissions, runtime, and workload.
- Trace relevant callers or consumers when a contract or shared behavior is involved.
- Search the full relevant repository scope before calling code unused; include tests, fixtures, configuration, generated references, and dynamic/string-based references where applicable.
- Distinguish an observed defect from an unverified risk or a design trade-off.
- Check whether a documented `shortcut:` has a stated limit and upgrade trigger. It is not automatically a defect unless the actual workload or requirements cross that limit.
- Propose the smallest correction that resolves the demonstrated problem without weakening safety or completeness.

A candidate that cannot be verified should be reported as an open question or not-checked item, not as a confirmed defect.

## 4. Prioritize findings

Use these severity levels:

- **Critical:** credible immediate risk of severe security compromise, major data loss, or a production-critical failure. State any containment urgency.
- **High:** confirmed or strongly evidenced security, authorization, data-integrity, major correctness, or material reliability failure.
- **Medium:** meaningful functional defect, broken contract, missing risk-relevant verification, or demonstrated maintainability/performance issue with material impact.
- **Low:** bounded improvement with a concrete but limited benefit; normally optional.

Severity reflects consequence and exposure, not code size or personal preference. If likelihood or exposure is uncertain, say so instead of inflating severity.

Every finding must include:

1. **Title and location:** file and line/range, symbol, or other precise locator.
2. **Evidence / scenario:** what input, state, sequence, or operating condition triggers it.
3. **Impact:** the observable consequence and affected boundary or user.
4. **Recommended correction:** the smallest reasonable fix or mitigation.
5. **Confidence:** confirmed, strongly evidenced, or needs validation.

Group findings by severity, highest first. Number them consistently so the user can refer to them. If no finding is supported, say so and summarize the inspected scope; do not invent a recommendation to fill space.

## 5. Report review coverage and outcome

For a **change review**, begin with a short description of what the change does and the base/target reviewed. Then list prioritized findings, followed by the overall disposition:

- **Approve:** no material finding remains in the reviewed scope.
- **Approve with follow-up:** no blocking finding remains, but bounded non-blocking work is recorded.
- **Changes required:** one or more findings should be resolved before integration.
- **Unable to conclude:** critical evidence or scope is unavailable.

For a **repository audit**, begin with the repository purpose and workload assumptions, then findings and a concise health assessment. State which major paths were inspected, which were sampled, and what was not checked.

For both report types:

- Separate confirmed findings from assumptions and open questions.
- State checks actually executed and their outcomes; distinguish tests run from static inspection and manual reasoning.
- Identify relevant unverified environments, runtime paths, or integrations.
- Do not claim a whole-repository review when only selected paths were inspected.
- Keep the report concise enough to act on, but include the evidence needed to reproduce and assess each finding.

## 6. Remediation and closure

After the report:

1. Present findings for the user's prioritization when remediation scope is not already authorized.
2. If remediation is requested, convert accepted findings into bounded work items with observable acceptance criteria.
3. Implement fixes under the normal [Development Workflow](development-workflow.md), including applicable project instructions, Git, security, and testing requirements.
4. Re-review the changed paths and run the required verification against the resulting commit.
5. Close each finding only when its correction and verification evidence are recorded. A code change alone does not prove the issue is resolved.

A review or audit is complete when its declared scope has been assessed, findings have evidence and priorities, limitations are disclosed, and the report states the outcome. Remediation is a separate work item unless explicitly included in the request.
