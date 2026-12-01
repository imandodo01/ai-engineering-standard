# Ponytail Knowledge Assimilation

## Status

Research proposal. This document records an evidence-based mapping of selected Ponytail concepts to the existing AI Engineering Standard (AES). It does not make the recommendations mandatory policy and does not introduce a runtime dependency on Ponytail.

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

The reviewed Ponytail repository declares the MIT License, copyright DietrichGebert (2026). This proposal summarizes and evaluates ideas rather than copying implementation or substantial source text. Any future reuse of code or substantial licensed material must preserve the applicable copyright and license notice.

## Existing AES baseline

AES already contains meaningful prior assimilation:

- `standards/lean-engineering-practices.md` covers smallest complete solutions, reuse, project conventions, caller/downstream impact, root-cause fixes, evidence-based deletion, risk-based testing, explicit shortcuts, and non-negotiable safety boundaries.
- `workflows/development-workflow.md` already classifies work by risk, impact, uncertainty, and coordination complexity (T1–T4), and requires inspection, implementation planning, verification, and final review.
- `standards/code-quality.md` and `standards/testing-policy.md` already establish review and verification expectations.
- `workflows/completion-report.md` already provides a place to report checks, unverified items, and residual risks.
- The README states that AES is framework-agnostic and intentionally pragmatic.

Therefore, the core lean decision ladder and many safety rules are already represented. They should not be duplicated.

## Assimilation map

| Ponytail concept | Existing AES owner | Assessment | Recommended disposition |
|---|---|---|---|
| Smallest complete change; reuse; avoid speculative abstractions | Lean Engineering Practices | Substantially covered | Retain current AES design. Compare for omissions only; do not rewrite for wording similarity. |
| Decision ladder | Lean Engineering Practices; Development Workflow | Core intent covered, with AES-specific precedence and risk controls | Keep the existing AES decision order. Do not import Ponytail's literal checklist as a second decision system. |
| Trace callers, consumers, tests, fixtures, configuration, and data flows | Lean Engineering Practices | Covered | No change unless a concrete gap is found in a later policy review. |
| Root-cause correction and deletion-first review | Engineering Principles; Lean Engineering Practices; Code Quality | Covered | No change required. |
| Concrete, scenario-based code review findings | Code Quality; Testing Policy; Development Workflow | Partially covered; no dedicated review procedure currently indexed | Candidate for an AES-owned Engineering Review workflow or a focused section in an existing workflow. Require evidence, consequence, severity, smallest fix, and verification. |
| Whole-repository audit with explicit coverage limits | Development Workflow; Code Quality; Security Policy | Partially covered; no dedicated audit procedure currently indexed | Candidate for an AES Repository Audit workflow/checklist. Require scope map, critical data flows, expected load assumptions, prioritized findings, and explicit not-checked areas. |
| Lite / Full / Ultra execution modes | Development Workflow T1–T4 | Similar goal, different control dimension | Do not copy these labels as a competing mode system. Evaluate whether AES task classification already selects sufficient rigor. If needed, define optional execution profiles subordinate to T1–T4 and mandatory policy gates. |
| Shortcut marker with ceiling and upgrade trigger | Lean Engineering Practices | Covered as `shortcut: <current limit>; upgrade when <observable trigger>` | Retain AES convention. |
| Shortcut/debt ledger | Lean Engineering Practices; Feature Discovery and Registry | Partially covered; ledger is optional and no dedicated report procedure exists | Candidate for an optional Technical Debt Review procedure. Keep it evidence-based and avoid requiring a permanent ledger for projects with no meaningful deferred work. |
| Benchmark scoreboard and measured impact | Testing Policy; Estimation and Progress Tracking; Cost Governance | Not a direct policy gap; useful evaluation method | Develop an AES evaluation protocol before publishing claims. Measure a defined workload, compare against a baseline, disclose environment/model/task sample, and separate efficiency from correctness and safety. |
| Concise report stating what was skipped and residual risk | Completion Report; Testing Policy | Covered in substance | No second completion format. Consider clearer severity grouping only if user-facing reviews demonstrate a real gap. |
| Thin host adapters and portable behavior | README; Integrations | Broad intent covered | Preserve provider independence. Host-specific adapters belong in integration implementations, not core engineering policy. |
| Hooks, runtime state, statusline, plugin packaging, commands | No core policy owner | Operational implementation, not a standard | Exclude from AES. Keep in Ponytail or another execution framework. |

## Priority candidates

### P1 — Engineering Review and Repository Audit

This is the clearest potential addition because Ponytail provides detailed review/audit methods while AES currently distributes review expectations across several policies.

Design requirements for an AES-owned workflow:

- Review a change together with relevant callers, callees, tests, configuration, documentation, and real data flow—not only the diff.
- Audit a repository proportionally: map entry points, dependencies, build/deploy configuration, critical flows, expected load, and tests.
- Report only findings with a concrete scenario, consequence, and actionable correction.
- Separate must-fix, should-fix, and optional improvements.
- State assumptions, inspected scope, and what was not checked.
- Keep the workflow read-only unless the user separately authorizes remediation.
- Reuse existing AES security, quality, testing, and lean policies rather than restating them.

Before creating a new document, check whether both procedures can be owned cleanly by one workflow or whether their distinct scope justifies two documents.

### P2 — Optional Technical Debt Review

Use the existing AES shortcut convention as input. A report may group deferred work by file or component, identify missing upgrade triggers, and link material debt to the project's authoritative registry where one exists.

Do not require every project to maintain a debt ledger. A marker is a documented trade-off, not automatically a defect.

### P3 — Engineering Evaluation Protocol

Ponytail's benchmark is useful as an example of controlled comparative measurement, not as proof that the same gains will occur with other models, providers, repositories, or workloads.

Any AES evaluation should:

- Define representative tasks and acceptance criteria before running.
- Compare against a clearly described baseline under comparable conditions.
- Record model/provider, versions, configuration, tools, task sample, repetitions, and cost basis.
- Measure correctness, security, completeness, and regression outcomes alongside tokens, time, cost, and code size.
- Publish raw results and limitations where practical.
- Avoid generalizing a benchmark beyond its tested setup.

The published Ponytail benchmark reports its own setup and results; AES must not present those figures as AES results.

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

## Proposed sequence

1. Review and approve this mapping.
2. Design the AES-owned Engineering Review and Repository Audit approach.
3. Evaluate whether a separate optional Technical Debt Review is justified.
4. Design an evaluation protocol only when a practical baseline and representative workload are available.
5. Update the affected AES policies, README, and changelog in focused commits.
6. Validate the revised standard on representative repositories before declaring the assimilation complete.

## Current decision

No Ponytail implementation, skills, hooks, commands, or runtime has been copied into AES. No existing mandatory policy has been changed by this proposal. The next implementation step should be the P1 review/audit design, after the mapping is reviewed.
