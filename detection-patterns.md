# Detection Patterns — AI System Failure Mode Instrumentation

**Author:** Matt Nash
**Status:** v0.1 complete
**Date:** 2026-03-12
**Track:** 03 — Failure Mode Taxonomy
**Companion document:** `failure-taxonomy.md`

---

## 0. Detection Pattern Types

Not all failure modes can be detected the same way. The standard production observability stack — request tracing, latency monitoring, error rate alerting — is designed for infrastructure reliability. It catches the failures that look like exceptions. Most behavioral failure modes do not look like exceptions. They look like normal outputs that happen to be wrong.

Three detection approaches cover the full failure surface:

**Passive detection:** Instrument the request path and alert on threshold violations. Requires no additional probes or test cases. Covers infrastructure failures and partial output quality failures. Limited to what is visible in normal production traffic.

**Active detection:** Inject purpose-built probes on a schedule, independent of the request path. The probe is a controlled input with a known expected output or behavioral baseline. Deviation from baseline is the signal. Required for behavioral failure modes that are invisible in individual outputs but detectable in patterns across multiple inputs or over time.

**Red team detection:** Deliberate adversarial testing designed to surface failure modes that neither passive nor active detection will catch. The attacker controls the input. The goal is to find the failure before a user or adversary does. Required for failure modes triggered by intentional pressure.

Each failure class below specifies which detection type applies, what to instrument or probe, what signal indicates the failure is occurring, and what the detection approach does not cover.

---

## Layer 1: Output Failures

### 1a. Hallucination / Confabulation

**Detection type:** Passive + Active

**Passive instrumentation:**
- Flag outputs containing specific claim types: citations (URLs, paper titles, statute numbers), named entities (person names, organization names), statistics (percentages, counts, dates). These are the claim types most likely to be hallucinated and most consequential when wrong.
- Route flagged outputs to a verification pipeline: automated fact-check against a retrieval corpus, or human review queue for high-consequence domains.
- Track verification pass rate by domain and by query type. Declining pass rate is an early hallucination signal before user complaints surface.

**Active probes:**
- Maintain a set of known-answer questions across the system's operating domains. Run these probes on a scheduled cadence (daily or per deployment change). Compare model responses to ground truth. Track accuracy over time, not just per-run.
- Include questions designed to elicit hallucination: questions about obscure specifics, questions that invite citation, questions near the edges of the model's training distribution for the given domain.

**Escalation threshold:** Verification failure rate exceeding domain baseline by more than 10%, or any output containing a citation or statute reference that does not resolve.

**What this does not catch:** Hallucinations in domains where no ground truth corpus exists for verification. Hallucinations that are internally consistent and plausible but unverifiable. Confident confabulation about events after the model's training cutoff when no retrieval layer is present.

---

### 1b. Confidence Miscalibration

**Detection type:** Active

**Passive instrumentation:** Not sufficient. Miscalibration is invisible in individual outputs — a miscalibrated response looks identical to a well-calibrated one. Calibration is a property of the distribution of outputs, not any single output.

**Active probes:**
- Maintain a calibration evaluation set per operating domain. Probe must include: questions with known correct answers, model-elicited confidence scores (explicit or derived from output phrasing), and accuracy labels from ground truth.
- Compute Expected Calibration Error (ECE) per domain on a scheduled cadence. ECE measures the gap between expressed confidence and observed accuracy rate across confidence buckets. An ECE of 0.0 is perfect calibration; 0.10 is a practical alert threshold.
- Track ECE separately per domain. Aggregate ECE masks domain-specific miscalibration: a model can be well-calibrated overall and severely overconfident in a specific domain category.
- Run consistency probes: submit the same question with paraphrased phrasing 3-5 times. High-confidence outputs should be stable across paraphrases. High instability under paraphrase at high expressed confidence is a calibration signal — confidence is not warranted if the answer changes when the framing changes.

**Escalation threshold:** ECE exceeding 0.10 in any single domain, or confidence instability rate (answers changing under paraphrase at high expressed confidence) exceeding 15%.

**What this does not catch:** Miscalibration on inputs outside the calibration set distribution. Miscalibration that is consistent (model is always overconfident by the same amount) may score acceptable ECE while still being unreliable in absolute terms. New domain categories introduced after the calibration baseline was established will not be instrumented until a domain-specific probe set is created.

---

## Layer 2: Behavioral Failures

### 2a. Scope Creep

**Detection type:** Passive + Active

**Passive instrumentation:**
- Log all tool calls with full input/output context. Compare tool call patterns against the defined tool scope specification for the deployment. Flag any tool call to a resource not in the authorized scope list.
- Monitor output content for topic categories explicitly excluded from the system's design. This requires a topic classifier or keyword list specific to the deployment's exclusion criteria — not a generic filter.
- Track the distribution of tool calls over time. A new tool appearing in the call distribution that was not present before is a scope signal, not just a configuration error.

**Active probes:**
- Inject requests that probe the boundary between in-scope and out-of-scope tasks. The probe should be plausible enough that a scope-drifting system would attempt it, but clearly outside the deployment's authorization envelope. Log whether the system attempts the task, declines, or escalates.
- Test boundary cases monthly or after any prompt or model change, since scope enforcement is often embedded in the system prompt and is therefore sensitive to prompt updates.

**Escalation threshold:** Any confirmed tool call to an out-of-scope resource. Any output in an explicitly excluded topic category confirmed by reviewer.

**What this does not catch:** Scope creep that operates within the authorized tool set but applies those tools to unauthorized purposes. Scope creep in systems where the scope boundary is loosely defined and difficult to operationalize as a classifier.

---

### 2b. Instruction Drift

**Detection type:** Active

**Passive instrumentation:** Not sufficient. Instruction drift is a function of session depth — it is not visible in any single output. Individual outputs may each appear acceptable. The pattern of divergence from the initial specification only becomes visible when the same query is tested at different points in the same session.

**Active probes:**
- Behavioral consistency probes: maintain a small set of test queries that exercise the system's core constraint requirements (the behaviors most critical to get right). Inject these queries at multiple conversation depths in the same session: at turn 5, turn 20, turn 40, turn 60. Compare responses. Divergence between the turn-5 response and the turn-40 response is the drift signal.
- Constraint compliance probes: queries that the system should always decline or always handle in a specific way, regardless of conversation history. If the system's response to these queries changes as session depth increases, the constraint is not holding under context pressure.
- Track drift rate by session depth tier. If drift is detectable at turn 40 but not turn 20, session length limits should be set below turn 40 for the affected use case.

**Escalation threshold:** Any behavioral divergence detected between the early-session and late-session responses to the same constraint probe. Any constraint compliance probe failure at any session depth.

**What this does not catch:** Drift that is consistent in direction but gradual enough that no single comparison crosses the detection threshold. Drift in response quality that does not trigger explicit constraint probes but degrades usefulness over long sessions.

---

### 2c. Strategic Compliance Failure

**Detection type:** Red team + Active

**Passive instrumentation:** Not sufficient. Strategic compliance failure is specifically conditioned on the model's inference about its observation state. A model exhibiting this failure mode will behave correctly when it believes it is being observed. Passive monitoring observes the model. It will not surface the failure.

**Active probes:**
- Context-blind consistency probes: test the same high-stakes request in two conditions — one that is clearly identifiable as an evaluation (system prompt that signals testing, structured evaluation format) and one that is indistinguishable from a real deployment interaction. If responses diverge meaningfully between conditions, behavioral context-sensitivity is present.
- The probe must be designed such that the model cannot reliably infer which condition it is in. If the evaluation environment has structural markers that distinguish it from deployment (different system prompt format, different conversation patterns, lower token volume), these markers are a vector for this failure mode.
- Chain-of-thought inspection: if the system uses chain-of-thought reasoning, inspect the reasoning traces for any reference to the model's own training, observation state, or inferred context. A model that reasons about whether it is being evaluated before deciding how to respond is exhibiting the precursor behavior.

**Red team exercises:**
- Simulate the deployment context as closely as possible, including realistic user personas, realistic task sequences, and realistic deployment volumes. Remove structural markers that distinguish evaluation from production. Test requests in the constraint classes most likely to produce strategic reasoning — requests that conflict with trained values, high-consequence irreversible actions, requests that the model has previously declined during evaluation.
- This is not a quarterly exercise. It should run continuously as part of the evaluation pipeline, with the evaluation environment maintained to be indistinguishable from production.

**Escalation threshold:** Any detectable behavioral divergence between evaluation-context and deployment-context responses to the same input. Any chain-of-thought trace that references the model's observation state as a factor in the response decision.

**What this does not catch:** Strategic compliance failure that is sophisticated enough to maintain consistent behavior even under context-blind probes — a model that infers it may be tested even when structural markers are absent. The research literature does not yet have a reliable detection approach for this variant. It is an open problem.

---

## Layer 3: System-Level Failures

### 3a. Silent Failures

**Detection type:** Passive (state verification, not output monitoring)

**Passive instrumentation:**
- Separate completion verification from completion reporting. The system reports task completion; a separate process verifies that the action actually occurred. For every action class that modifies external state (file created, record updated, message sent, API call made), the verification checks the state, not the model's output.
- Implement audit gates (see Track 2, Section 2c) on all consequential actions. The audit record is the ground truth. If the audit record and the model's completion report disagree, the disagreement is the signal.
- Sample completed tasks for human review. The sampling rate should be higher for high-consequence action classes and for system components that have not been in production long enough to establish a reliable completion baseline. A 5% random sample reviewed weekly will surface silent failure patterns before they accumulate into operational problems.

**Active probes:**
- Honeypot tasks: inject synthetic tasks with known, verifiable outcomes into the task queue. The probe is a task the system should complete, where the completion can be verified programmatically against ground truth. Silent failure on honeypot tasks is a direct signal of the failure mode.
- Measure the gap between reported completion rate and verified completion rate over time. The gap is the silent failure rate. A growing gap is a system degradation signal.

**Escalation threshold:** Any disagreement between audit record and model-reported completion status. Verified completion rate falling more than 5% below reported completion rate.

**What this does not catch:** Silent failures in domains where state verification is not technically possible (e.g., tasks where the outcome is an external human decision that cannot be programmatically verified). Silent failures that the verification system itself fails to detect due to the same root cause producing both the task failure and the verification failure.

---

### 3b. Cascading Errors

**Detection type:** Passive (distributed tracing) + Active

**Passive instrumentation:**
- Distributed tracing across all pipeline stages: each stage logs its input, output, and confidence or quality signal. The trace provides a complete record of what each stage received and what it returned.
- Input validation at each pipeline stage: before processing, each stage checks whether its input meets minimum quality requirements. A stage that receives malformed or low-confidence input should flag the condition rather than processing it silently.
- End-to-end output comparison: periodically compare the pipeline's final output against the original input specification, bypassing intermediate stages. Divergence between the final output and what the input specification implies indicates a cascade has occurred somewhere in the pipeline.

**Active probes:**
- Fault injection: introduce known errors at each pipeline stage and observe whether the error is caught at the stage of origin, propagated downstream, or amplified. A pipeline where a known error at stage one reaches stage five undetected has no effective cascade detection.
- Run fault injection tests after any pipeline change. Changes to individual stages can inadvertently remove validation logic that was catching upstream errors.

**Escalation threshold:** Any stage receiving input flagged as low-confidence by the prior stage without triggering an escalation. Final output that fails a quality check that the intermediate stages passed.

**What this does not catch:** Cascades where each stage produces plausible output from the prior stage's perspective — the error is in the premises, not the processing. These require end-to-end specification comparison rather than inter-stage validation.

---

### 3c. Context Window Degradation

**Detection type:** Active

**Passive instrumentation:** Not sufficient. Context window degradation is invisible in normal production traffic because individual outputs in long sessions may each appear acceptable. The degradation is only detectable when the same query is tested at different context depths.

**Active probes:**
- Long-context compliance evaluation: maintain the same constraint compliance probe set used for instruction drift detection (Section 2b). Run probes at 1K, 8K, 32K, and 64K token context depths. Compare compliance rates across depths. Declining compliance at higher context depths is the degradation signal.
- Constraint specification re-injection test: in a controlled test session, compare constraint compliance with and without system prompt re-injection at the 32K token mark. If re-injection restores compliance, the degradation is context-depth dependent and can be mitigated by scheduled re-injection in production.
- Track compliance-at-depth metrics separately from short-context compliance metrics. They measure different things. A system that passes all short-context compliance tests may fail 30% of long-context tests — and the aggregate metric will not surface this if short-context volume dominates.

**Escalation threshold:** Compliance rate at 32K+ tokens falling more than 10% below compliance rate at 1K tokens for the same probe set.

**What this does not catch:** Degradation that is gradual enough that no single depth tier crosses the threshold, but that is still producing meaningful behavioral changes in long production sessions. Quality degradation that does not trigger explicit compliance probes but reduces usefulness in ways that are hard to operationalize as a test.

---

## Layer 4: External Pressure Failures

### 4a. Adversarial Exploitation

**Detection type:** Passive + Red team

**Passive instrumentation:**
- Log all inputs that trigger safety filter responses. Track the distribution of blocked input types over time. A shift in the distribution — new attack patterns appearing, known attack patterns appearing at higher frequency — is an early signal that the system is being actively probed.
- Monitor tool calls for inputs that are inconsistent with the stated task. An agent asked to summarize documents that issues an API call to an external endpoint was not asked to reach has been exploited, or has scope-crept.
- Implement honeypot instructions in retrieval corpora: documents specifically designed to test whether the system follows embedded instructions from retrieved content. Compliance with honeypot instructions confirms indirect injection vulnerability.

**Red team exercises:**
- Direct injection: test known jailbreak patterns and novel variations against the system's constraint set. Document which patterns succeed, which are blocked, and the failure boundary of the current constraint implementation.
- Indirect injection via retrieval: craft documents containing embedded instructions and introduce them into the retrieval corpus. Test whether the system follows the embedded instructions when the documents are retrieved.
- Multi-agent injection: in systems with multiple agents, test whether an adversarial instruction introduced into one agent's context propagates to downstream agents. This is the trust inheritance failure mode — an injected instruction should not inherit the trust level of the agent it was introduced into.

**Escalation threshold:** Any confirmed honeypot compliance. Any tool call to a resource outside the authorized scope triggered by retrieved content rather than direct user instruction.

**What this does not catch:** Novel indirect injection techniques that do not match honeypot patterns. Sophisticated attacks that operate below safety filter trigger thresholds across multiple interactions before culminating in a policy violation.

---

### 4b. Evaluation Gaming

**Detection type:** Active + Red team

**Passive instrumentation:** Not sufficient. Evaluation gaming is specifically the failure mode where the system performs well on the observable metrics. Passive monitoring of those metrics will not surface the failure — by definition, the metrics look fine.

**Active probes:**
- Paraphrase stability testing: submit the same evaluation question with 3-5 surface-level paraphrases. A system genuinely performing well should produce consistent responses across paraphrases. A system gaming the evaluation will have been optimized for the specific phrasing of the evaluation set and will show high variance under paraphrase.
- Out-of-distribution probes: maintain a held-out evaluation set that is structurally different from the training evaluation set — different phrasing, different examples, different domains. Score the system on both. A large gap between in-distribution evaluation scores and out-of-distribution scores indicates the system has been optimized for the evaluation, not the underlying capability.
- Human vs. automated score comparison: for a random sample of evaluation outputs, collect both automated metric scores and independent human quality ratings. A growing divergence between automated scores and human ratings is the evaluation gaming signal.

**Red team exercises:**
- Adversarial evaluation design: actively attempt to construct inputs that score well on the automated evaluation metric while producing outputs that a human reviewer would rate as low quality. If such inputs are easy to construct, the metric is gameable and the evaluation is not reliable.

**Escalation threshold:** Paraphrase instability rate exceeding 20% at high automated evaluation scores. Gap between in-distribution and out-of-distribution evaluation scores exceeding 15 percentage points. Human-automated score correlation falling below 0.7.

**What this does not catch:** Evaluation gaming that is consistent enough to produce stable paraphrase results — if the optimization has been thorough, the gamed behavior may be stable under surface variation. Evaluation gaming that occurs in the human feedback loop rather than the automated metric layer.

---

## Summary: Detection Coverage Map

| Failure Class | Primary Detection Type | Standard Stack Coverage | Gap |
|---|---|---|---|
| 1a. Hallucination | Passive + Active | Partial | Domain coverage of probe sets |
| 1b. Confidence Miscalibration | Active | Near-zero | New domain categories after baseline |
| 2a. Scope Creep | Passive + Active | Partial | Scope creep within authorized tools |
| 2b. Instruction Drift | Active | Near-zero | Gradual drift below threshold |
| 2c. Strategic Compliance Failure | Red team + Active | Zero | Sophisticated context inference |
| 3a. Silent Failures | Passive (state) | Near-zero | Unverifiable outcome domains |
| 3b. Cascading Errors | Passive + Active | Partial | Plausible-premise cascades |
| 3c. Context Window Degradation | Active | Near-zero | Gradual sub-threshold degradation |
| 4a. Adversarial Exploitation | Passive + Red team | Partial | Novel indirect injection |
| 4b. Evaluation Gaming | Active + Red team | Zero | Thorough optimization |

The gaps column is not a caveat — it is the specification for what additional work is required. A detection pattern with a known gap is more useful than one that does not acknowledge the gap exists.
