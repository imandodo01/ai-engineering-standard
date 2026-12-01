# Ponytail Knowledge Assimilation

## Status

Consolidated implementation record. The P1, P2, and P3 workflows have been authored on the integration branch derived from `feat/engineering-evaluation-protocol`. This document records the original evidence-based mapping and the resulting AES-owned design. The changes remain pending integration into `main` until the pull request is merged.

## Objective

Improve AES by independently redesigning useful engineering ideas observed in Ponytail. The goal is not to reproduce Ponytail's repository, skills, commands, hooks, plugins, or runtime. AES remains provider-independent and retains its own terminology, policy ownership, and architecture.

## Sources reviewed

- Ponytail fork: https://github.com/imandodo01/ponytail
- Core behavior: `skills/ponytail/SKILL.md`
- Review method: `skills/ponytail-review/SKILL.md`
- Repository audit method: `skills/ponytail-audit/SKILL.md`
- Deferred-work ledger: `skills/ponytail-debt/SKILL.md`
- Benchmark reporting: `skills/ponytail-gain/SKILL.md`
- Portability guidance: `docs/agent-portability.md`
- Published benchmark: `benchmarks/results/2026-10-07-agentic.md`

The reviewed Ponytail repository declares the MIT License, copyright DietrichGebert (2026). This document summarizes and evaluates ideas rather than copying implementation or substantial source text. No Ponytail implementation, skills, hooks, commands, or runtime have been copied into AES. Any future reuse of code or substantial licensed material must preserve the applicable copyright and license notice.

## Existing AES baseline

AES already contains meaningful prior assimilation:

- `standards/lean-engineering-practices.md` covers smallest complete solutions, reuse, project conventions, caller/downstream impact, root-cause fixes, evidence-based deletion, risk-based testing, explicit shortcuts, and non-negotiable safety boundaries.
- `workflows/development-workflow.md` classifies work by risk, impact, uncertainty, and coordination complexity (T1–T4), and requires inspection, implementation planning, verification, and final review.
- `standards/code-quality.md` and `standards/testing-policy.md` already establish review and verification expectations.
- `workflows/completion-report.md` already provides a place to report checks, unverified items, and residual risks.
- The README states that AES is framework-agnostic and intentionally pragmatic.

Therefore, the core lean decision ladder and many safety rules are already represented. They should not be duplicated.

## Assimilation map

| Ponytail concept | Existing AES owner | Assessment | Disposition |
|---|---|---|---|
| Smallest complete change; reuse; avoid speculative abstractions | Lean Engineering Practices | Substantially covered | Retain the AES design; no duplicate checklist. |
| Decision ladder | Lean Engineering Practices; Development Workflow | Core intent covered, with AES-specific precedence and risk controls | Keep the existing AES decision order and T1–T4 classification. |
| Trace callers, consumers, tests, fixtures, configuration, and data flows | Lean Engineering Practices | Covered | Retain existing policy. |
| Root-cause correction and deletion-first review | Engineering Principles; Lean Engineering Practices; Code Quality | Covered | Retain existing policy. |
| Concrete, scenario-based code review findings | Code Quality; Testing Policy; Development Workflow | Previously distributed across policies | Adopted through the AES-owned Engineering Review and Repository Audit workflow. |
| Whole-repository audit with explicit coverage limits | Development Workflow; Code Quality; Security Policy | Previously lacked a dedicated procedure | Adopted in the same review/audit workflow, with risk-based scope and explicit unchecked areas. |
| Lite / Full / Ultra execution modes | Development Workflow T1–T4 | Similar goal, different control dimension | Not adopted; T1–T4 already select task rigor and remain authoritative. |
| Shortcut marker with ceiling and upgrade trigger | Lean Engineering Practices | Covered as `shortcut: <current limit>; upgrade when <observable trigger>` | Retain AES convention. |
| Shortcut/debt ledger | Lean Engineering Practices; Feature Discovery and Registry | A separate ledger could duplicate existing tracking | Adopted as an optional Technical Debt Review that reuses shortcut markers and the project's authoritative registry; no mandatory new ledger. |
| Benchmark scoreboard and measured impact | Testing Policy; Estimation and Progress Tracking; Cost Governance | Useful evaluation method, not a direct policy gap | Adopted through the Engineering Evaluation Protocol, with quality/safety guardrails separated from efficiency metrics. |
| Concise report stating what was skipped and residual risk | Completion Report; Testing Policy | Covered in substance | Reuse the existing completion/reporting approach. |
| Thin host adapters and portable behavior | README; Integrations | Broad intent covered | Preserve provider independence; host-specific adapters remain outside core policy. |
| Hooks, runtime state, statusline, plugin packaging, commands | No core policy owner | Operational implementation, not a standard | Excluded from AES core. |

## Assimilated components

### P1 — Engineering Review and Repository Audit

Implemented in [Engineering Review and Repository Audit](../workflows/engineering-review-and-repository-audit.md).

The workflow:

- Reviews a change together with relevant callers, callees, tests, configuration, documentation, and data flow—not only the diff.
- Audits a repository proportionally by mapping entry points, dependencies, build/deploy configuration, critical flows, expected workload, and tests.
- Reports findings with a concrete scenario, consequence, severity, evidence, and actionable recommendation.
- States assumptions, inspected scope, sampled areas, and what was not checked.
- Is read-only by default; remediation requires separate authorization.
- Reuses existing AES security, quality, testing, and lean policies instead of restating them.

### P2 — Optional Technical Debt Review

Implemented as an optional section within the P1 review/audit workflow.

The procedure:

- Uses existing AES `shortcut:` markers and the project's authoritative issue or Feature Registry where available.
- Distinguishes active debt, reached upgrade triggers, resolved/obsolete items, and unverified candidates.
- Does not treat age, unattractive code, or a shortcut marker alone as proof of debt.
- Does not require a separate permanent ledger or invent owners, rationale, costs, or dates.
- Keeps defects and critical safety issues in the normal severity/defect process.
- Does not authorize remediation by itself.

### P3 — Engineering Evaluation Protocol

Implemented in [Engineering Evaluation Protocol](../workflows/engineering-evaluation-protocol.md).

The protocol:

- Defines representative tasks, baseline, candidate, acceptance criteria, metrics, guardrails, and decision rules before evaluation.
- Controls task states, environment, model/provider/configuration, tools, permissions, budgets, and repetitions as far as practical.
- Separates correctness, completeness, security, regression, maintainability, and human acceptance from efficiency metrics such as time, human effort, tokens, and cost.
- Treats critical safety, security, and data-integrity regressions as disqualifying regardless of efficiency gains.
- Reports sample size, uncertainty, failures, interventions, cost, limitations, and scoped conclusions.
- Prohibits generalizing benchmark results beyond the tested setup.

The published Ponytail benchmark remains evidence about Ponytail's reported setup only. Its figures are not AES results or expected outcomes for other providers, models, repositories, or workloads.

## Concepts deliberately not adopted

- Ponytail's branding, persona, commands, skill names, and mode names.
- Host-specific hook and plugin implementations.
- Runtime persistence and session-state mechanisms.
- Ponytail's exact response wording or output templates.
- Published performance figures as expected AES outcomes.

These may be useful in an execution framework, but they are not universal engineering standards.

## Integration principles

1. **Understand before adopting:** preserve the problem each idea was designed to solve.
2. **Redesign before integrating:** express accepted ideas using AES concepts, terminology, and policy hierarchy.
3. **One authoritative owner:** each mandatory rule has one primary AES document; other documents cross-reference it.
4. **No weakening of guardrails:** efficiency or execution modes cannot override security, correctness, data integrity, accessibility, acceptance criteria, or required verification.
5. **Provider independence:** core AES policies must remain usable without Ponytail or any specific agent runtime.
6. **Evidence before claims:** validate changes against representative real work before claiming improved outcomes.
7. **Attribution and licensing:** acknowledge Ponytail as an inspiration/source where appropriate; preserve MIT notices if any code or substantial licensed material is reused.

## Validation and remaining work

The P1 and P3 workflows are indexed through the AES agent entry point and README; P2 is available as an optional section within P1. The consolidated documents have been reviewed for their principal cross-references. The changes are documentation-only; no automated test suite or representative-repository field evaluation is claimed by this integration.

Before claiming that the new procedures improve engineering outcomes, apply them to representative repositories and record usability, coverage gaps, false positives, and decision quality. Any later changes should be evidence-driven and remain within the existing AES policy hierarchy.

## Current decision

The selected Ponytail concepts have been independently redesigned as AES-owned workflows. P1 and P2 share one review/audit document; P3 is a separate evaluation protocol. AES T1–T4 remains the task-rigor selector. No Ponytail implementation, skills, hooks, commands, or runtime has been copied, and no Ponytail benchmark figures are represented as AES results.

The consolidated changes are pending review and merge into `main`.
