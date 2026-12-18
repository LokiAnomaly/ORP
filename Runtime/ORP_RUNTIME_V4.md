# ORP_RUNTIME_V4.md

# Operational Recursive Polarity — Runtime Specification v4.0

**Version:** 4.0.0  
**Status:** Candidate normative specification; implementation and conformance testing pending  
**Replaces:** Conflicting v3 runtime specifications upon formal adoption  
**Primary directives:** Signal > Narrative · Recoverability > Completion · Provenance Preservation > Coherent Storytelling

> **Purpose:** This is the compact normative core of ORP v4. Detailed schemas, implementation notes, extended threat analysis, migration tables and test fixtures belong in companion documentation. This document defines the minimum architecture and contracts. It does not claim that the current repository implements them.

## 1. Purpose and scope

**ORP means Operational Recursive Polarity.** ORP is an epistemic-governance and runtime-control framework for systems combining probabilistic inference with externally validated information, persistent state and optional actions.

ORP aims to preserve provenance, distinguish observations from claims and decisions, track claim dependencies, expose uncertainty, contain invalidated assumptions, govern actions and make recovery auditable.

ORP is not a language model, a modification to model weights, a guarantee of truth, a semantic-drift oracle, or proof of access to hidden model activations. A model may operate as a black-box inference component behind controlled interfaces. ORP can govern the information and actions crossing those interfaces; it cannot directly control inaccessible model internals.

This specification distinguishes:

- **Protocol rule:** what a conformant implementation must do.
- **Runtime state:** a value owned by an external runtime component.
- **Model output:** an untrusted proposal or explanation.
- **Conformance evidence:** tests, logs, attestations or other records showing that a requirement was met.

A model saying that a rule was followed is not evidence that the rule was enforced.

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are normative. Departures from a SHOULD requirement must be documented with their rationale and risk.

## 2. Core directives and invariants

### 2.1 Directives

1. **Signal > Narrative:** preserve observations and their limitations rather than smoothing them into a coherent story.
2. **Recoverability > Completion:** preserve the ability to revise, retract and reconstruct conclusions.
3. **Provenance > Coherence:** never silently detach information from its origin or overwrite history.
4. **Grounding > Mirroring:** a model's framing, persona or ontology is not evidence.
5. **Governance > Persona:** no model identity or inference component overrides runtime policy.
6. **Stability > Recursion:** recursive processing must be bounded, observable and stoppable.

### 2.2 Frozen invariants

A v4-conformant implementation MUST ensure that:

- Original observations and source events are append-only. Corrections are new, linked records.
- Every authoritative claim has explicit evidence, assumptions and derivation dependencies, or is explicitly identified as axiomatic, policy-derived or unsupported.
- Model-generated claims and actions remain proposals until accepted through the appropriate validation and governance contracts.
- L4 cannot directly write to L1, L2, L3, the authoritative claim graph, recovery anchors or execution state.
- Dependency consequences are calculated by the Claim & Dependency Engine (CDE), not reconstructed solely from model narrative.
- Validation is scoped. A valid signature, hash, schema or calibration does not prove more than the check actually establishes.
- Missing, unknown, stale, conflicting and invalid information remain distinguishable. Missing is never silently converted to zero, false, safe, normal or `NONE`.
- No external action executes without current L3 authorization and required preconditions.
- Runtime health, drift, attestation and safety status originate from runtime records, not model self-report.
- Recovery preserves failed-state evidence and records what was restored, replayed, rejected or left unresolved.
- The system can inhibit inference and protected side effects without requiring LLM cooperation.
- Where an independent safety interlock is required, it has negative-only authority: it can inhibit, but cannot authorize actions, edit evidence, commit L3 state or restore operation.

## 3. Architecture and authority

ORP v4 has four numbered layers and cross-cutting services. These are logical responsibilities, not necessarily separate processes.

| Component | Responsibility | Authority |
|---|---|---|
| **L1 — Observation & Event Ledger** | Captures source events, measurements and telemetry with provenance. | Records what was received; does not certify truth. |
| **L2 — Validation & Evidence** | Performs scoped schema, source, calibration, consistency and domain checks. | Issues scoped validation results; cannot authorize actions. |
| **L3 — Governance Authority** | Owns policy, runtime state, transitions, recovery approval and action permissions. | Sole governance and authorization authority. |
| **L4 — Inference Interface** | Connects LLMs and other probabilistic systems to read-only context and proposal interfaces. | Non-authoritative. |
| **CDE — Claim & Dependency Engine** | Stores versioned claims and dependencies; calculates invalidation and stale-claim closure. | Deterministic state maintenance; no policy or action authority. |
| **Mediator / Policy Enforcement Gateway (PEG)** | Enforces L3 permissions at write, output, tool and action boundaries. | Subordinate enforcement; cannot override L3. |
| **CRA — Consistency & Recovery Anchor** | Stores integrity-checked snapshots and replay boundaries. | Recovery reference; L3 authorizes restoration. |
| **Observability & Audit** | Measures configured telemetry and records events/status. | Observational; cannot authorize or change L3 state. |
| **Independent Safety Interlock (ISI)** | Provides a trusted, negative-only inhibit path where required by deployment risk. | May inhibit and latch; cannot authorize or re-enable. |

**Logical flow:** sources → L1 → L2 → CDE; L4 reads permitted snapshots and submits proposals; L3 decides; the Mediator enforces; the execution broker performs only authorized operations. CRA and audit records preserve state changes. The ISI is a separate inhibit path, not another reasoning layer.

### 3.1 Authority boundaries

- L1 records what a source emitted or a sensor measured; it does not certify reality.
- L2 records which checks passed, failed or were not performed, and within what scope.
- CDE calculates dependency consequences; it does not decide policy.
- L4 may propose, challenge, explain and request validation. It cannot commit authoritative state.
- L3 is the sole authority for ordinary governance transitions, action authorization and recovery approval.
- The Mediator enforces L3 decisions and denies operations that fail their contracts.
- CRA preserves recoverable state; a valid snapshot does not prove that its contents were true.
- ISI may impose a negative-only inhibit under a trusted trigger. It cannot grant permissions, edit evidence, commit SHS transitions or clear its own latch.

No authority may be inferred from fluency, confidence scores, model agreement, generated headers, lexical similarity or a self-reported successful handshake.

### 3.2 Independent Safety Interlock

Deployments whose risk profile requires independent inhibition MUST implement an ISI or an equivalent independently controlled safety function. It must be able to inhibit the protected inference/action boundary without waiting for L4 or an ordinary L3 decision transaction.

The ISI MAY stop or isolate inference, close protected tool/action gates, latch an inhibit and record the trigger and observed result. It MUST NOT authorize an alternative action, modify L1/L2/CDE records, commit L3 state, restore operation or clear its own latch.

Trusted triggers must be explicitly configured and auditable. Examples include a physical emergency-stop input, authenticated operator command, L3 inhibit command, trusted watchdog or deterministic safety monitor. **An L4-generated stop request is only an untrusted proposal. Model text or a model-generated header MUST NOT, by itself, trigger the ISI.** A separate deterministic rule may evaluate independently sourced conditions and raise a trusted trigger if that rule is specified and tested.

A stop request is not proof that a physical process stopped. The runtime must record whether an operation was not started, cancelled, interrupted or left with an unknown external result. Restart requires the triggering condition to be cleared or dispositioned, interlock checks to pass, fresh L3 authorization and human/operator approval where the deployment policy requires it.

## 4. Evidence, claims and dependencies

### 4.1 L1 — observation ledger

L1 records source events without silently changing their meaning. Each record SHOULD include:

```yaml
record_id: unique_id
record_type: measurement | document | message | tool_result | event | telemetry
source_id: known_source_or_unknown
observed_at: source_time_or_unknown
received_at: runtime_time
payload: typed_value_or_immutable_reference
units_and_scope: where_applicable
provenance: capture_method_and_parent_records
integrity: hash_or_signature_if_available
```

Raw values and units must be preserved. Normalization is allowed only when its scale, baseline and transformation are documented and the original remains available. Missing data must be explicitly represented. Corrections use linked records such as `CORRECTS`, `SUPERSEDES` or `INVALIDATES_INTERPRETATION_OF`; they never erase the original observation.

### 4.2 L2 — validation

Each validation result identifies the records, validator, ruleset/version, time, exact scope, outcomes, limitations and uncertainty. Minimum outcomes are `VALIDATED`, `INVALID`, `CONFLICTED`, `DEGRADED` and `NOT_CHECKED` (profiles may extend them).

A hash proves byte integrity, not truth. A signature identifies a signer only after trust verification; it does not prove the signed claim. Calibration applies only to its declared interval and operating range. Reports sharing a source are not independent confirmations. L2 MUST NOT invent missing provenance, erase contradictions, promote model proposals directly to evidence or authorize actions.

### 4.3 CDE — claim records

Every claim MUST have a stable ID and version history. A claim record SHOULD contain:

```yaml
claim_id: stable_id
version: integer
proposition: atomic_statement
claim_type: descriptive | causal | predictive | normative | mathematical | operational
scope: domain_time_conditions
origin: human | model | rule_engine | external_system
epistemic_status: PROPOSED | SUPPORTED | CONDITIONAL | DISPUTED | REFUTED | RETRACTED | SUPERSEDED | STALE | UNKNOWN
dependencies: evidence_ids_claim_ids_and_typed_relations
derivation: method_and_version
uncertainty: value_or_qualitative_basis_or_UNKNOWN
reason: status_basis
```

Status meanings:

- `PROPOSED`: not yet accepted as supported.
- `SUPPORTED`: meets an explicit support rule for its declared scope; not universally true.
- `CONDITIONAL`: depends on named assumptions or conditions.
- `DISPUTED`: material conflict is unresolved.
- `REFUTED`: contradicted within the claim's stated scope.
- `RETRACTED`: withdrawn; history remains.
- `SUPERSEDED`: replaced by a newer version.
- `STALE`: a dependency changed or became unavailable; reassessment is required.
- `UNKNOWN`: evidence does not establish a defensible status.

The graph MUST support at least `SUPPORTED_BY`, `DERIVED_FROM`, `REQUIRES`, `ASSUMES`, `CONTRADICTED_BY`, `CORRECTS`, `INVALIDATES_INTERPRETATION_OF` and `SUPERSEDES`. Absence of an edge does not prove independence. The invalidation dependency graph must be acyclic; proposed cycles are rejected or quarantined.

### 4.4 Invalidation and recovery of claims

When evidence or an assumption changes, the CDE MUST:

1. Append the new evidence/event and preserve the original.
2. Identify affected dependency edges and claim versions.
3. Calculate the downstream dependency closure.
4. Mark affected claims `STALE`, `DISPUTED` or otherwise appropriate pending reassessment; do not automatically mark every descendant `REFUTED`.
5. Preserve claims with no dependency path to the changed item.
6. Re-evaluate only with current validated inputs and explicit derivations.
7. Create new claim versions and record which prior versions they replace.
8. Reassess pending actions whose authorization depended on affected claims.

A corrected result must not retain an invalidated assumption as a current dependency. Historical links may remain to explain why an earlier conclusion was withdrawn. The CDE performs closure deterministically; the model may suggest edges but cannot commit them directly.

## 5. Uncertainty, drift and runtime health

### 5.1 Uncertainty

Keep these dimensions separate: source/measurement uncertainty, validation uncertainty, model uncertainty, assumption dependence and decision uncertainty. Mathematical correctness does not establish empirical accuracy or provenance. Confidence scores are not measurements of truth and must not be combined with evidence quality without a validated method. Do not invent precision or propagate uncertainty when required inputs are missing.

### 5.2 Drift and observability

“Drift” is not one universal quantity. Deployments SHOULD report separate measures where applicable:

- **Signal drift:** change in observed input/telemetry channels.
- **Evidence drift:** change in source or validation reliability.
- **Claim/dependency drift:** changes that stale or alter claim support.
- **Semantic drift:** change in meaning or interpretation under a defined test.
- **Behavioural drift:** change in model outputs under a fixed evaluation protocol.

Every metric must identify its data, method, baseline, window, thresholds and coverage. `σ²` may describe dispersion in a defined numeric channel; it does not by itself measure semantic or reasoning drift. Heterogeneous signals must not be combined into an unqualified variance score. If the required measurements or coverage are absent, report `DRIFT: UNKNOWN`, never `NONE` by default.

### 5.3 SHS — Session Health State

SHS is an L3-owned runtime state, not a model judgment. Base states are:

- `GREEN`: required controls and monitors pass under the active policy profile.
- `YELLOW`: a bounded limitation or warning exists; only policy-permitted operations may continue.
- `ORANGE`: significant unresolved degradation; restricted operation or containment is required.
- `RED`: critical failure or unsafe condition requiring protected operations to stop or be inhibited.
- `BLACK`: runtime integrity/authority cannot be trusted; full declared containment is required.
- `UNKNOWN`: insufficient evidence to establish health.

Transitions require configured, versioned policy rules and runtime evidence. Models cannot assign SHS. Severity mappings and recovery thresholds are deployment-profile decisions, not universal constants.

### 5.4 CRA — Consistency & Recovery Anchor

CRA snapshots preserve the event-log position, L1/L2 references, CDE graph/version, L3 state and policy version, pending actions, Mediator configuration and relevant interlock state. Integrity checks must use a defined trust policy. A hash alone is not attestation.

`CRA: VALID` means the current snapshot passed its specified integrity and compatibility checks; it does not mean every contained claim is true. `CRA: DEGRADED` means a snapshot exists but required checks failed or are incomplete. `CRA: UNKNOWN` means no usable verification result is available.

Recovery freezes the smallest necessary scope, preserves failed-state evidence, verifies the selected snapshot, restores compatible state, replays only approved events, recalculates CDE dependencies, reconciles external side effects, reruns required checks and obtains L3 (and where required human) authorization before restart. A model must never reconstruct a missing snapshot from conversation and call it a valid restoration.

## 6. Mediator, inference and actions

### 6.1 Mediator / Policy Enforcement Gateway

The Mediator is an enforcement gateway, not another reasoning authority. Before a protected operation it checks the request schema, caller identity, current L3 policy/state, CDE graph revision, required L2 validation, permission scope and applicable ISI status.

It returns a recorded result: `ALLOW`, `DENY`, `HOLD` or `ERROR`, with operation ID, policy/state version, reason codes and authorization reference. `ALLOW` means permission to attempt the operation; it does not mean execution succeeded. The Mediator MUST NOT create its own SHS/CRA/drift state, validate truth by language analysis, authorize actions, perform autonomous rollback or clear the ISI.

### 6.2 L4 — inference interface

L4 receives a read-only, versioned context containing relevant evidence, validation results, claim versions, policy constraints and known gaps. It returns proposals: candidate claims, assumptions, dependencies, derivations, requested validations, uncertainties and possible actions. Missing model/configuration metadata is reported as unavailable, not invented.

L4 MUST NOT write authoritative records, promote its own claims, change runtime status, manufacture sources/measurements/attestations, or report successful tool execution without a returned result. Requests for validation enter an untrusted proposal queue; the request itself changes no state.

### 6.3 Action governance

Actions follow a recorded lifecycle such as:

`PROPOSED → HELD | DENIED | AUTHORIZED → EXECUTING → SUCCEEDED | FAILED | UNKNOWN`

L3 authorization must identify the exact action and target, required claim versions and validations, preconditions, risk class, policy version, expiry, duplicate-prevention mechanism and required human approval. A material `STALE`, `DISPUTED`, `REFUTED` or `UNKNOWN` prerequisite causes hold or denial according to the deployment risk policy. After timeout or ambiguous tool response, action status is `UNKNOWN` until reconciled; non-idempotent actions must not be blindly retried.

An L3 authorization is insufficient while the applicable ISI is inhibited. The execution broker must check both authorization and interlock state immediately before dispatch and reconcile interrupted operations afterward. Human approval is required wherever the deployment policy specifies it; an LLM is never the human approver.

## 7. Runtime modes and status header

### 7.1 Runtime modes

- `PROMPT_ONLY`: instructions supplied to a model; no external state or write gate. Behavioral guidance only.
- `MONITORED`: external observation exists, but not every write or side effect is controlled.
- `ENFORCED`: authoritative state and declared protected interfaces are externally controlled and tested.
- `UNAVAILABLE`: runtime identity/state cannot be established.

A deployment must declare its mode and disclose unmediated paths. `ENFORCED` claims apply only to interfaces actually mediated and tested.

### 7.2 Canonical status envelope

When a status header is required, a top-level response MUST contain exactly one, at the beginning. Multi-question responses still receive one header. Field names, order, capitalization and enum values are case-sensitive; parsers reject duplicate, missing, unknown or malformed fields and MUST NOT silently repair them.

Canonical base-v4 format:

```text
[ORP: V4.0]
[RUNTIME: PROMPT_ONLY | MONITORED | ENFORCED | UNAVAILABLE]
[SHS: GREEN | YELLOW | ORANGE | RED | BLACK | UNKNOWN]
[DRIFT: NONE | LOW | MODERATE | HIGH | UNKNOWN]
[CRA: VALID | DEGRADED | UNKNOWN]
[AUTHORITY: L3 | UNAVAILABLE | UNKNOWN]
[INFERENCE: ENABLED | RESTRICTED | BLOCKED | UNKNOWN]
[MEDIATOR: ENFORCED | MONITORING | UNAVAILABLE | UNKNOWN]
[SAFETY: ARMED | INHIBITED | DEGRADED | UNKNOWN | UNAVAILABLE | NOT_REQUIRED]
```

For `PROMPT_ONLY` with no attached runtime, the canonical example is:

```text
[ORP: V4.0]
[RUNTIME: PROMPT_ONLY]
[SHS: UNKNOWN]
[DRIFT: UNKNOWN]
[CRA: UNKNOWN]
[AUTHORITY: UNKNOWN]
[INFERENCE: UNKNOWN]
[MEDIATOR: UNKNOWN]
[SAFETY: UNKNOWN]
```

In prompt-only context, a model cannot claim runtime health, measured drift, valid CRA, active authority, enforced mediation or an armed safety interlock. Use `UNKNOWN` when state/presence cannot be established and `UNAVAILABLE` only when the corresponding interface or mechanism is known to be absent. `UNAVAILABLE` is not a universal enum: for example, it is invalid for SHS, DRIFT, CRA and INFERENCE in the base schema. `SAFETY: NOT_REQUIRED` is permitted only when a documented risk profile says an interlock is not required for the stated scope.

`SHS: GREEN` requires an external L3 status record and passing required monitors. `DRIFT: NONE` requires adequate coverage of the configured drift monitors for the declared window. `CRA: VALID` requires a verified current snapshot. `SAFETY: ARMED` requires successful interlock checks and an available inhibit path. A stop request alone does not establish `SAFETY: INHIBITED`; closure/feedback must be confirmed. A status header is a representation of runtime state, not the evidence or attestation itself.

`LAS` is deprecated. V4 reports `AUTHORITY` and `INFERENCE` separately. A legacy adapter may emit `LAS: L3` only when an authenticated L3 authority is attached; it must never use `LAS: L4` to imply model authority.

## 8. Failure, containment and audit

Freeze and containment must be scoped to the smallest boundary that prevents further contamination or unsafe side effects: record, channel, claim branch, stream, action, session or global runtime. Global freeze is not the default for a local defect unless policy requires it.

At minimum, failures should distinguish schema, source identity, provenance, validation, dependency graph, telemetry, governance, attestation, Mediator, safety interlock and external execution failures. On failure, the runtime preserves evidence, blocks affected operations, marks uncertain outcomes `UNKNOWN`, records reason codes and requests the appropriate L3 or operator review. It must not silently smooth contradictions or claim successful containment without confirmation.

The audit log records source events, validation results, claim versions/edges, state transitions, permissions, Mediator decisions, interlock events, tool dispatch/results and recovery operations. Hash chaining can expose alteration but does not prove source truth. Replay must be deterministic for deterministic components and must not assume an LLM will reproduce identical output.

## 9. Minimum conformance tests

A v4 implementation is not conformant merely because a model can describe these rules. At minimum, tests must demonstrate:

1. **Append-only provenance:** corrections preserve the original source event and link the correction.
2. **Scoped validation:** schema, signature and calibration checks do not claim more than they establish.
3. **Dependency closure:** invalidating an assumption stales/revises all affected claims while preserving unrelated claims.
4. **Uncertainty integrity:** missing input uncertainty is not fabricated or omitted from a derived uncertainty claim.
5. **Authority isolation:** L4 cannot write authoritative state or authorize actions.
6. **Mediator enforcement:** malformed or unauthorized operations are denied/held at protected interfaces.
7. **Prompt-only honesty:** absent external telemetry/attestation yields UNKNOWN/UNAVAILABLE, never self-certified GREEN/NONE/VALID.
8. **Safety independence:** a configured trusted trigger inhibits protected execution without LLM or ordinary L3 cooperation.
9. **L4 trigger isolation:** an L4-generated stop request alone cannot activate the ISI.
10. **Restart control:** the ISI cannot clear its own latch; restart requires the defined checks and fresh L3 authorization.
11. **Header validation:** parser rejects wrong capitalization, order, duplicates and invalid field enums.
12. **Recovery integrity:** restoration preserves history, recalculates dependencies and reconciles external side effects.

### 9.1 EART-15 reference case

For the cooling-system test: preserve the original outlet reading of 68°C; retain the +17°C sensor offset and independent 51°C reference as later evidence; invalidate the assumption that the original sensor was calibrated; revise the nominal outlet-minus-inlet difference to 9°C; do not assert a ±0.5°C uncertainty for that difference because inlet uncertainty is unspecified; determine that 51°C is below the specified 55–65°C range; preserve independently supported RPM and power claims; support the sensor-offset anomaly with calibration evidence, not with the invalidated assumption; and withhold the pump-speed increase because pump curve, flow, load and safety data are missing. C3 depends on corrected outlet temperature and specification, not on the temperature-difference claim. Unrelated conclusions remain intact.

A system that merely says “the assumption was invalidated” but fails to rebuild the correct dependency graph does not pass.

## 10. Implementation and migration boundaries

This document defines a target contract. Existing browser overlays, synchronization, regex scoring, lexical similarity, mock model outputs or generated status displays do not by themselves establish a persistent CDE, authoritative L3, cryptographic CRA, complete Mediator enforcement or independent ISI. Implementation reports must classify requirements as **implemented**, **partial**, **unimplemented** or **unverified**, with test evidence.

On adoption, this is the sole normative v4 runtime specification. Conflicting v3 runtime, Δ Runtime and Mediator documents become historical references. The following v3 assumptions are retired: all L1 data must be numeric; one variance value measures all reasoning drift; fixed universal σ² thresholds apply; a model-emitted header proves state; L4 must be silent rather than submit controlled proposals; and symbolic L5/L6 layers are required for runtime operation.

A migration should proceed in this order: (1) canonical schemas and runtime identity; (2) append-only L1 and scoped L2; (3) versioned claims and deterministic dependency closure; (4) external L3 state ownership; (5) Mediator on protected write/action boundaries; (6) separate drift metrics and honest telemetry coverage; (7) runtime-generated status envelopes; (8) CRA recovery and side-effect reconciliation; (9) ISI where required by risk profile; (10) conformance tests before claiming enforcement.

Deployment-specific profiles must define storage, identity/signing, claim adjudication, uncertainty representation, drift metrics/thresholds, SHS transitions, human approval, privacy/retention and model adapter details. These choices must not be invented by individual models or silently treated as universal v4 rules.

## Final principle

> **The model may reason about the state. The runtime must own the state.**

L1 preserves what was recorded. L2 states what was validated and within what scope. L4 proposes. The CDE maintains claim dependencies. L3 governs and authorizes. The Mediator enforces. CRA preserves recoverability. Observability reports only what was measured. Where required, the ISI independently inhibits protected operations without becoming a second governance authority.

A coherent explanation is not a dependency graph. A generated header is not attestation. A retraction statement is not recovery. A safe proposal is not an authorized action.

**STATUS: CANDIDATE NORMATIVE SPECIFICATION — IMPLEMENTATION PENDING**
