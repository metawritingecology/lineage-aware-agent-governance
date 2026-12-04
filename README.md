# Lineage-Aware Multi-Agent Governance Surface

When several agents work on the same task, getting an answer back does not show that the requested outcome was verified. This public account describes how one multi-agent working environment distinguished execution, review, and acceptance, and which decisions remained with people.

- **Status:** Public Draft / Independent Review
- **Maturity:** Operator-derived, operationally exercised, externally unvalidated
- **Relation to Meta-Writing Ecology:** Candidate / related surface — compatible
  with MWE concerns but **not** a confirmed MWE component. Any formal relation
  must be established separately through the applicable MWE authority process.
  Canonical MWE public orientation: <https://metawritingecology.org/>
- **License:** [CC BY 4.0](LICENSE) for text and diagrams; source code under
  `scripts/` is under the [MIT License](scripts/LICENSE). Attribution does not
  imply endorsement.

## Architecture at a glance

This candidate / related MWE surface remains a selected structural projection, intentionally incomplete and not a confirmed MWE component or a full production specification.

- **Authority:** Supervisor is the sole execution-governance authority within policy and retained human authorization. Routing, capacity, credential, and execution-boundary systems provide subordinate capabilities or evidence; they do not independently make governance decisions.
- **Routes and independence:** Route = Interface × Lineage remains the route model. Qualification precedes optimization, and lineage gates reviewer independence. Another interface alone does not provide an independent reviewer. Lineage independence is a necessary gate, distinct from review-context independence.
- **Lifecycle:** Managed Dispatch bounds execution and review, permits one writer per candidate, and uses candidate freeze and refreeze to bind review to the work being assessed. Blocking findings require repair, refreeze, and return to review before verification.
- **Convergence:** COMPLETE means usable work that satisfies explicit acceptance requirements without a known material blocker. ACCEPT requires COMPLETE and no unresolved blocking finding, then STOP. Completion ≠ perfection; non-blocking findings do not automatically reopen work.
- **Observation:** Operational observations inform Supervisor judgment without deciding it. Evidence ≠ completion, and observation ≠ authorization. Live operational records remain separate from this public account.

See [the governance surface](GOVERNANCE_SURFACE.md#execution-authority-lifecycle-and-observation-boundary) for these architectural boundaries and their deliberately limited public scope. Human retained authority remains in force.

## What this is

This repository publishes a single boundary document,
[`GOVERNANCE_SURFACE.md`](GOVERNANCE_SURFACE.md), read as one continuous
argument rather than a fragmented specification.

It describes structures that emerged from actual operation — routing conflicts,
reviewer saturation, non-convergent revision cycles, changing model
availability, and the need to distinguish delegated execution from retained
judgment.

## What this is not

It is not a production-ready orchestration system, an enterprise governance
product, a compliance framework, a security architecture, a benchmark, or a
deterministic policy engine. The public surface is intentionally incomplete.

`Public visibility ≠ operational completeness`

## Core distinction

A route's identity is `Interface × Lineage`. Independence between reviewers is
judged on lineage, not on interface, machine, or session. Execution environment
and authorized role are gates and attributes layered on that identity — they
govern dispatchability, not identity, and never convert interface diversity
into reviewer diversity.

See [`GOVERNANCE_SURFACE.md`](GOVERNANCE_SURFACE.md) for the full account,
including review independence, qualification-before-optimization, convergence
and escalation boundaries, live operational records, evidence requirements, and
retained answerability.

## Reading it

External reviewers are invited to challenge the framework rather than assume its
necessity. Negative findings are relevant findings. A simpler structure
producing equivalent assurance is a successful challenge to unnecessary
governance complexity. The document ends with an explicit list of review
questions.

## Contents

```
lineage-aware-agent-governance/
├── README.md              this file
├── GOVERNANCE_SURFACE.md  the full boundary surface (single authoritative doc)
├── AGENTS.md              agent-participation rules (operational scaffolding)
├── AGENT_WORKLOG.md       append-only agent worklog (operational scaffolding)
├── scripts/               worklog governance check (MIT-licensed)
├── LICENSE                CC BY 4.0, full legal code (text and diagrams)
├── NOTICE                 licensing and relation notice
└── CITATION.cff           citation metadata
```

The conceptual public surface is the single boundary document
`GOVERNANCE_SURFACE.md`. `AGENTS.md`, `AGENT_WORKLOG.md`, and `scripts/` are
repository-local operational scaffolding; they do not constitute additional
conceptual specification.

Additional topic files, worked examples, or schemas may be added later if
external demand justifies them. They are intentionally omitted from the first
version to keep the surface readable as one boundary.

## Possible relations (not asserted)

This surface emerged from one operating practice in parallel with other
candidate surfaces: lineage-admission-control, disclosure-order-review,
falsifiability-first-protocol, claim-strength-profile, scoped-rejection.
Common origin is asserted as a fact of production history; no relation
BEYOND common origin is asserted, and none is confirmed. Composition, dependency, or a
unified framework among any of them is possible and deliberately NOT
asserted; no confirmed relation exists, and none should be inferred from
co-ownership, shared vocabulary, or structural resemblance. Read under a
weakest-compatible-relation default: navigation adjacency. If a
composition is ever established it will be stated explicitly; absence of
that statement means it has not been. This note is repository scaffolding;
it adds nothing to, and changes nothing in, GOVERNANCE_SURFACE.md.
