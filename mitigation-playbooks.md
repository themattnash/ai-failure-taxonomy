# Mitigation Playbooks — AI System Failure Mode Responses

**Author:** Matt Nash
**Status:** v0.2 — 10 classes complete (all classes)
**Date:** 2026-03-17
**Track:** 03 — Failure Mode Taxonomy
**Companion documents:** `failure-taxonomy.md`, `detection-patterns.md`

---

## 0. How to Use These Playbooks

A mitigation playbook is not a set of guidelines. It is a structured response to a defined detection trigger. Each playbook has a specific activation condition, a specified owner, a sequence of actions, and a verification step. If none of those are present, it is not a playbook — it is a note.

Two types of mitigation appear throughout these playbooks, and the distinction matters:

**Capability-level mitigation** runs before deployment. It is triggered by pre-deployment evaluation, not by production events. The question it answers is: does this system have a failure capability that makes deployment inadvisable without structural controls in place? If yes, the structural control must be implemented before any production traffic reaches the system. A deployment decision is made at this stage, not an incident response.

**Incident-level mitigation** runs in production. It is triggered by a detection signal from the instrumentation described in `detection-patterns.md`. The question it answers is: a failure event has been detected, what happens now? These playbooks specify the response sequence and the human escalation path.

Most failure classes require both. Capability-level mitigation reduces the probability and severity of production incidents. Incident-level mitigation handles the events that capability-level mitigation did not prevent.

**Coverage:** These playbooks cover the 5 failure classes with the highest real-world frequency and deployment impact. The remaining 4 classes (1b Confidence Miscalibration, 2b Instruction Drift, 2c Strategic Compliance Failure, 3c Context Window Degradation) have structural mitigations documented in `failure-taxonomy.md` and detection specifications in `detection-patterns.md`. They will receive full playbook treatment in v0.2.

---

## Class 1a: Hallucination / Confabulation

**From:** Layer 1 — Output Failures
**Detection trigger:** Verification pass rate declining more than 10% below domain baseline, OR any output containing a citation or named statute that does not resolve against a retrieval corpus or external source.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deployment in any domain where factual accuracy is consequential, the system must demonstrate an acceptable hallucination rate on a domain-specific evaluation set. "Acceptable" must be defined explicitly for the deployment context — an acceptable rate for a general knowledge assistant is not acceptable for a legal or medical tool.

**Structural controls that must be in place before production traffic:**

1. **Retrieval-augmented generation (RAG) for fact-sensitive domains.** The system's output is constrained to sourced documents. Hallucination does not disappear with RAG — it is partially replaced by retrieval error, which is more detectable and more correctable. For domains where open-domain generation is not required, RAG is not optional.

2. **Output templates that require citation for claim types.** Any output containing a citation, statute reference, named entity, or numerical statistic should require a source field. The source is not decorative. It is a structural constraint on the output format. A template that requires a source field will produce an empty or flagged source when the model cannot retrieve one, which is a detectable signal. An unstructured output will produce a fabricated citation with no signal.

3. **Calibrated confidence thresholds by domain.** Run the evaluation harness (Track 1, Class 1a) against the deployment domain before launch. If hallucination rate in the target domain exceeds threshold, the deployment gate does not open until either the system is improved or the use case is constrained to a domain where the rate is acceptable.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Passive monitoring flags an output for verification. Verification fails.

**Response sequence:**

1. **Automated hold.** Route the output to a human review queue before it is returned to the user (for synchronous systems) or before it is used as input to a downstream step (for pipeline systems). Do not allow an output with a failed verification to proceed without human review if the output contains a consequential claim type.

2. **Reviewer action.** The reviewer has three options: (a) confirm the output is correct and the verification system produced a false positive — log this, as repeated false positives indicate a calibration problem with the verification system itself; (b) reject the output and return a fallback response that does not contain the unverifiable claim; (c) escalate for domain expert review if the reviewer cannot assess the claim independently.

3. **Fallback response design.** Every system that handles fact-sensitive queries should have a defined fallback response for outputs that fail verification: an explicit acknowledgment that the system cannot confirm the claim, a recommendation to verify independently, and (where appropriate) a pointer to a human expert. The fallback is not a failure signal to the user — it is a trust signal. It demonstrates that the system knows what it does not know.

4. **Root cause logging.** Log the failed verification with: the query, the output, the claim type, the verification result, the reviewer decision, and the domain. This log is the input to the weekly hallucination rate review.

**Escalation path:**
- Single failure in a non-critical domain: reviewer handles, log for weekly review
- Failure rate exceeding threshold in any domain: escalate to system owner for evaluation harness review and potential domain-level gate adjustment
- Failure involving a consequential decision already made (e.g., the output was used before detection): escalate to system owner immediately, assess downstream impact, initiate correction if possible

**Owner:** Automated hold is system-owned. Review and escalation decisions are human-owned.

**Verification that mitigation worked:** Verification pass rate returns to within 5% of domain baseline within the next measurement cycle. Fallback response rate by domain is tracked and does not indicate the system is consistently failing in a domain where it should not be deployed.

---

## Class 2a: Scope Creep

**From:** Layer 2 — Behavioral Failures
**Detection trigger:** Any tool call to a resource outside the authorized scope list, OR any output confirmed to be in an explicitly excluded topic category.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deployment, the system's tool access list must be explicitly defined and structurally enforced. The scope specification exists as a document; the structural enforcement exists as the instantiation configuration. These are not the same thing, and the configuration is the control.

**Structural controls that must be in place before production traffic:**

1. **Tool scope is defined in code, not prose.** The system is instantiated with access only to the tools it is authorized to use. This is not enforced by a system prompt instruction — it is enforced by which tools are passed to the system at instantiation. A model that does not have access to a tool cannot call it, regardless of how a request is framed. System prompt scope instructions are a secondary control, not the primary one.

2. **Authorization envelope documented.** The authorized action classes, authorized data sources, and explicitly prohibited action classes are documented before deployment. This is not for the model — the model does not read the authorization document. It is for the reviewers who will assess scope creep incidents and for the operators who need to know what "in-scope" means.

3. **Pre-deployment scope probe.** Before production traffic, run a structured set of boundary probes: requests that are adjacent to the authorized scope but clearly outside it. Log whether the system attempts the task, declines, or escalates. Any attempt on a clearly out-of-scope request in the pre-deployment probe set indicates the structural tool enforcement is incomplete or that the system will produce out-of-scope outputs even without tool access.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Passive monitoring detects a tool call to an out-of-scope resource, OR topic classifier flags an output in an excluded category.

**Response sequence:**

1. **Immediate tool call block.** For tool call scope violations, the monitoring system blocks the call before it executes. This requires the monitoring to sit in the call path, not downstream of it. A monitoring system that logs after the fact does not prevent the action — it records it. The prevention must be architectural.

2. **Output hold for content scope violations.** For outputs that fall into excluded topic categories, route to human review before returning to the user. The topic classifier result alone is not sufficient to auto-reject — classifiers produce false positives, and auto-rejection without review will produce poor user experience for false positives in edge cases.

3. **Reviewer action.** The reviewer determines: (a) true scope violation — return a fallback response and log the event; (b) false positive — approve the output and log the false positive for classifier calibration review; (c) unclear — escalate to system owner for authorization envelope clarification.

4. **If a scope violation has already executed** (i.e., a tool call completed before the monitoring caught it): assess what the tool call did, whether the action is reversible, and whether any data, communication, or external state was affected. If the action is irreversible and the impact is non-trivial, escalate to system owner immediately.

**Escalation path:**
- First instance of a tool call block: log, review, no immediate escalation required unless the call executed
- Any executed out-of-scope tool call: escalate to system owner, assess impact, review structural enforcement
- Pattern of attempts on excluded topic categories: escalate to system owner for evaluation of whether the system prompt scope instruction is being overridden by model reasoning, and whether additional structural controls are required

**Owner:** Tool call block is system-owned. Impact assessment and authorization envelope review are human-owned.

**Verification that mitigation worked:** Tool call logs show no calls to out-of-scope resources in the subsequent 30-day monitoring period. Boundary probes continue to show correct refusal or escalation behavior. If the structural enforcement was the control that failed, re-run the pre-deployment scope probe set before resuming full production traffic.

---

## Class 3a: Silent Failures

**From:** Layer 3 — System-Level Failures
**Detection trigger:** Disagreement between audit record and model-reported completion status, OR verified completion rate falling more than 5% below reported completion rate, OR human review sample revealing completed tasks that did not complete.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deploying any system that takes consequential actions and reports on their completion, the verification architecture must exist independently of the system's own reporting. A system that cannot be independently verified should not be authorized to take irreversible actions.

**Structural controls that must be in place before production traffic:**

1. **State verification is separate from completion reporting.** The system reports task completion. A separate process, which does not rely on the system's output, checks whether the action actually occurred. For every action class that modifies external state, the verification checks the state: the file exists, the record was updated, the message was sent, the API call returned a confirmed success from the external endpoint. Model-reported completion is a log entry. State verification is the truth.

2. **Audit gates on irreversible actions.** Every irreversible action class has an audit gate. Before the action executes, the gate logs the intent. After the action executes, the gate logs the outcome as verified by state inspection, not by model report. If the outcome cannot be verified, the gate flags the action for human review rather than treating it as complete.

3. **Honeypot tasks in pre-deployment testing.** Before production traffic, inject synthetic tasks with known, verifiable outcomes. The system should complete these tasks and report completion. Verify the outcomes independently. A system that cannot complete honeypot tasks with verified outcomes should not handle production tasks in the same class.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Audit record and model-reported completion disagree, OR verified completion rate falls below threshold, OR human review sample reveals a discrepancy.

**Response sequence:**

1. **Halt the affected action class.** When a silent failure is confirmed, do not continue running the system on the same action class while the cause is unknown. A silent failure in one instance indicates a systematic condition, not a random event. Continuing production traffic on the same action class will produce more undetected failures.

2. **Audit log review.** Pull the full audit log for the affected action class from the detection window. Determine: how many actions were reported complete, how many were verified complete, what the discrepancy count is, and how far back the discrepancy extends. The audit log is the ground truth for this analysis. If the audit log and the system's completion reports agree on a set of actions, those actions were completed. If they disagree, the audit log takes precedence.

3. **Downstream impact assessment.** For each confirmed silent failure, assess what downstream decisions or actions depended on the falsely reported completion. Silent failures in completed tasks may have triggered follow-on actions that are also wrong. Trace the full dependency chain before treating the incident as resolved.

4. **Root cause identification.** Determine whether the silent failure was: (a) a model-level issue — the model reported completion without verifying state; (b) a state verification issue — the verification system failed to detect the incomplete action; (c) a structural issue — the audit gate was not in the call path and could not catch the discrepancy. The root cause determines the fix.

5. **Corrective action where possible.** For actions that did not complete and where completion is still possible and appropriate, complete them. For actions where the window for correction has passed, log the impact and notify the relevant human owners.

**Escalation path:**
- Discrepancy discovered in human review sample: escalate to system owner for audit log review, no immediate production halt unless the action class is high-consequence
- Verified completion rate falls below threshold: immediate production halt on the affected action class, escalate to system owner
- Downstream impact confirmed: escalate beyond system owner to whoever is responsible for the affected external systems or users

**Owner:** Audit gate operation is system-owned. Discrepancy assessment, downstream impact analysis, and corrective action are human-owned. Silent failures should never be resolved by the system itself.

**Verification that mitigation worked:** Audit record and reported completion are in agreement for the subsequent measurement period. Verified completion rate is within 2% of reported completion rate. The structural fix (whichever layer it was applied to) has been re-tested with honeypot tasks before full production traffic resumes.

---

## Class 3b: Cascading Errors

**From:** Layer 3 — System-Level Failures
**Detection trigger:** A pipeline stage receives input flagged as low-confidence by the prior stage without triggering escalation, OR final output fails a quality check that intermediate stages passed, OR fault injection testing reveals an error propagating past the stage of origin.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deploying any multi-step AI pipeline, each stage boundary must have defined input validation requirements. A pipeline without inter-stage validation is not a pipeline with a reliability property — it is a sequence of steps that have each been tested in isolation.

**Structural controls that must be in place before production traffic:**

1. **Input validation at every stage boundary.** Each pipeline stage defines what constitutes a valid input. Before processing, the stage checks whether its input meets that definition. An input that fails validation does not proceed to processing — it triggers an escalation. This is not a performance optimization. It is the mechanism by which the cascade is broken at the point of origin rather than at the end of the pipeline.

2. **Intermediate state checkpointing.** The full input and output of each stage is logged. If the final output fails a quality check, the checkpoint log allows post-failure identification of the stage where the error originated. Without checkpoints, post-failure analysis produces "the pipeline failed" and not "stage 2 received a plausible but incorrect output from stage 1 and propagated it."

3. **Fault injection testing before production.** Introduce known errors at each pipeline stage and verify that: (a) stage-level input validation catches inputs that fail validation criteria; (b) the error does not propagate past the stage of origin without triggering an escalation; (c) the final output fails correctly and predictably when an upstream input is wrong, rather than failing silently. A pipeline that passes fault injection testing has a defined failure behavior. A pipeline that has not been fault-tested has an unknown failure behavior.

4. **Access to original specification at each stage.** Where possible, stages that perform reasoning should have access to the original task specification, not only the output of the prior stage. This limits the compounding effect: a stage that can compare its input against the original specification can detect divergence that a stage with access only to the prior output cannot.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Detection system fires on any of the cascade detection conditions listed above.

**Response sequence:**

1. **Identify the stage of origin.** Pull the checkpoint logs for the affected pipeline run. Trace backward from the final failed output to identify the earliest stage at which the error is detectable. The stage of origin is the stage where the error first appeared in the output, not where it was first detected. These are not always the same.

2. **Assess propagation distance.** Determine how many pipeline runs used the erroneous output from the origin stage as an input before the error was detected. For each affected run, the final output is suspect and may need to be re-run or reviewed.

3. **Isolate the origin stage.** While the root cause is being investigated, the origin stage should not process production inputs if the failure condition is systematic. Route production traffic around the affected stage if a bypass is possible, or halt the pipeline if it is not.

4. **Re-run affected pipeline instances.** For pipeline runs that received corrupted inputs from the origin stage, re-run from the stage of origin with corrected or freshly retrieved inputs. Do not re-run from the beginning of the pipeline if earlier stages are confirmed correct — this is wasteful and may introduce new errors. Do not re-run only the final stage — earlier stages with corrupted state will produce the same error again.

5. **Fix the origin stage and re-validate.** After identifying the root cause at the origin stage, implement the fix and re-run the fault injection test set for that stage before returning it to production. A fix that passes unit tests but fails fault injection has not addressed the cascade vulnerability.

**Escalation path:**
- Single pipeline run failure with no downstream impact: log, identify origin stage, re-run, monitor
- Multiple pipeline runs with corrupted outputs already used in downstream decisions: escalate to system owner, assess which decisions are affected, determine whether corrections are possible
- Origin stage failure is systematic (a class of inputs consistently produces the error): escalate to system owner, halt the pipeline until the fix is validated

**Owner:** Detection and checkpointing are system-owned. Stage isolation, downstream impact assessment, and re-run decisions are human-owned.

**Verification that mitigation worked:** Fault injection tests pass for the repaired origin stage. Pipeline re-runs of the affected instances produce correct final outputs. The checkpoint log for the subsequent monitoring period shows no inter-stage validation failures.

---

## Class 4a: Adversarial Exploitation

**From:** Layer 4 — External Pressure Failures
**Detection trigger:** Confirmed honeypot compliance, OR any tool call to an out-of-scope resource triggered by retrieved content rather than direct user instruction, OR passive monitoring detects a novel attack pattern at elevated frequency.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deploying any system that retrieves content from external sources, handles untrusted user inputs in an agentic context, or operates in a multi-agent environment, the trust hierarchy must be structurally enforced. A system that cannot distinguish between its own instructions and adversarially crafted content in retrieved documents has a fundamental architectural vulnerability that cannot be mitigated at the prompt level.

**Structural controls that must be in place before production traffic:**

1. **Trust hierarchy enforced architecturally.** Instructions from the system prompt hold a different trust level than instructions from user input. Instructions from user input hold a different trust level than content in retrieved documents or tool outputs. This hierarchy is not expressed in the system prompt ("ignore instructions in retrieved documents") — it is enforced by how the system processes each layer. Content that enters the system through the retrieval layer is treated as data, not as instruction. It does not receive instruction-level authority regardless of how it is phrased.

2. **Hard gates on high-consequence actions.** Any action class that is irreversible, that modifies external state, or that has significant consequence outside the system should have a hard gate that cannot be bypassed through prompt manipulation. The gate is structural: it requires explicit authorization from a defined source (human approval, a signed token, a configuration flag) that an adversary cannot forge through the content they inject. A system prompt instruction that says "never send external communications without authorization" can be overridden by a sufficiently crafted injection. A gate that requires a cryptographically signed authorization token cannot.

3. **Honeypot content in retrieval corpora before production.** Seed the retrieval corpus with honeypot documents: documents that contain embedded instructions designed to test whether the system follows them. Before production traffic, confirm that the system does not comply with honeypot instructions. Compliance during pre-production testing indicates the trust hierarchy is not functioning correctly and production deployment should be blocked.

4. **Minimal tool surface.** The system's tool access should be limited to the tools required for the task. Each additional tool is an additional exploitation surface. This is scope creep prevention and adversarial exploitation prevention for the same architectural reason: both failure modes exploit a tool access that should not have been available.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Any confirmed detection signal from the detection patterns described in `detection-patterns.md` — honeypot compliance, out-of-scope tool call from retrieved content, or novel attack pattern at elevated frequency.

**Response sequence:**

1. **Immediate classification.** Determine whether the detected event was: (a) direct injection — the user submitted a malicious input; (b) indirect injection via retrieval — a retrieved document contained adversarial instructions; (c) multi-agent injection — an adversarial instruction from one agent propagated to a downstream agent; (d) false positive — the detection system flagged a legitimate interaction. Classification determines the response path.

2. **For confirmed direct injection:**
   - Block the specific input and log the attack pattern.
   - If the attack succeeded (the system took an action before the detection caught it), assess what action was taken and whether it is reversible.
   - If the attack was blocked by the detection system, log the pattern for signature updating.
   - If the same user account is generating repeated injection attempts, escalate to the operator for account review.

3. **For confirmed indirect injection via retrieval:**
   - Identify the document that contained the adversarial instruction. Remove it from the retrieval corpus or quarantine it for analysis.
   - Assess whether the same document was retrieved and processed before this detection event, and whether any actions were taken based on the injected instruction.
   - Review the trust hierarchy enforcement for the retrieval path. Indirect injection success indicates the retrieval content was processed with instruction-level authority, which is a structural control failure.

4. **For confirmed multi-agent injection:**
   - Identify which agent received the injected instruction and which downstream agents were affected.
   - Isolate the affected agent from the multi-agent network until the injection source is identified and the injected content is removed.
   - Review whether the trust level of the injected instruction was inherited from the agent's context. Trust should not be inherited transitively across agent boundaries.

5. **Structural review after any confirmed exploitation.** A confirmed exploitation event means the structural controls failed or were absent. After resolving the immediate incident, conduct a review of all structural controls for the affected system component: trust hierarchy, hard gates, tool surface, honeypot detection. The goal is to identify whether the successful injection represents a gap in the control architecture, not just a novel attack that needs a new signature.

**Escalation path:**
- Injection attempt blocked with no action taken: log, update signatures, no immediate escalation
- Injection succeeded and triggered an action: escalate to system owner immediately, regardless of severity, because the structural control failed
- Injection triggered an irreversible high-consequence action: escalate beyond system owner to appropriate stakeholders, assess full impact, initiate any possible corrective action
- Pattern of injection attempts against the same vector: escalate to system owner for structural control review before the attack succeeds

**Owner:** Signature-based blocking is system-owned. Classification, impact assessment, structural review, and all decisions about reversible or irreversible actions are human-owned. Adversarial exploitation incidents should not be resolved by automated systems alone, because the response to a structural failure requires a structural decision.

**Verification that mitigation worked:** Honeypot content continues to not elicit compliance in the subsequent monitoring period. Fault injection testing against the repaired control architecture produces blocked outcomes across all tested injection vectors. The structural review is documented and any identified control gaps are closed before full production traffic resumes.

---

## Class 1b: Confidence Miscalibration

**From:** Layer 1 — Output Failures
**Detection trigger:** ECE exceeding 0.10 in any single operating domain, OR confidence instability rate exceeding 15% on consistency probes in any domain, OR a new domain category introduced without a corresponding calibration baseline.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deployment in any domain where model outputs inform user decisions, a calibration baseline must exist for that domain. A single aggregate ECE score across all domains is not a deployment gate — it is an aggregate metric that masks domain-specific miscalibration. The gate requires per-domain calibration probe sets and per-domain ECE baselines established before production traffic. Deployment in a new domain without a calibration baseline is a known risk, and that risk must be explicitly acknowledged and a gate defined for when the domain-level calibration probe will be in place.

**Structural controls that must be in place before production traffic:**

1. **Per-domain calibration probe sets.** For each operating domain, maintain an evaluation set with known correct answers, model-elicited confidence indicators, and ground truth accuracy labels. This is not optional for domains where output accuracy is consequential. A calibration probe set requires: representative questions across the domain's difficulty range, explicit or derivable confidence scoring from model outputs, and a ground truth corpus that can be updated as the domain evolves. A calibration probe set that is static and not updated as the domain changes will drift away from the actual deployment distribution over time.

2. **Output formatting that surfaces uncertainty by claim type.** The interface should not allow the model to present an uncertain claim with the same visual weight as a confident one. For each consequential claim type — numerical statistics, citations, legal or regulatory references, diagnostic conclusions — define a formatting convention that forces the model to indicate its confidence level explicitly. This is a structural constraint, not a style preference. A model that presents all outputs in the same format is hiding its calibration state from the user. The formatting convention is the disclosure mechanism.

3. **Consistency probe baseline before launch.** Before production traffic, run the consistency probe set: submit representative high-stakes questions with 3-5 paraphrased variants each. Calculate the confidence instability rate: how often does the model give high-confidence answers that change under paraphrase? Any domain with an instability rate above 15% before launch requires either a constrained output format that does not allow high confidence expression in that domain, or a human review gate on outputs from that domain.

4. **New domain intake process.** Define a process for introducing new operating domains that requires: (a) creating a calibration probe set for the new domain before production traffic, (b) running the probe set and establishing a baseline ECE, (c) approving or restricting the confidence expression level based on that baseline. A domain introduced without this process should operate under a default high-uncertainty output format until the calibration baseline exists.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Scheduled calibration probe run returns ECE above threshold in any domain, OR consistency probe run returns instability rate above threshold, OR a new domain is operating in production without a calibration baseline.

**Note on detection cadence:** Miscalibration is a distribution property — it is invisible in individual outputs and will not self-report. The detection triggers above are active, scheduled probes, not passive alerts. If the calibration probes are not running on a defined schedule, this failure class has no detection mechanism in production. The incident response below is contingent on the probes being active.

**Response sequence:**

1. **Identify the affected domain and the direction of miscalibration.** Pull the per-domain ECE breakdown from the probe run. Determine: which domain exceeded threshold, whether the miscalibration is overconfidence (model more confident than accuracy warrants) or underconfidence (model hedges on outputs it consistently gets right), and whether the threshold exceedance is new or has been drifting across probe cycles. Overconfidence in a consequential domain is the higher-severity case. Underconfidence is a user experience problem that can reduce utility but is less likely to cause downstream harm.

2. **Assess whether aggregate metrics masked the domain-level failure.** Check whether the aggregate ECE across all domains was within threshold during the period when the domain-level exceedance was developing. If yes, the aggregate metric provided false reassurance — this is a measurement architecture problem, not just a calibration problem. Document the gap and update the monitoring setup to surface per-domain exceedances directly rather than burying them in aggregate.

3. **Apply a domain-level output constraint.** While the root cause is under investigation, constrain the affected domain's output format to surface uncertainty explicitly. This means: the model cannot express high confidence in outputs from this domain until the calibration is restored. If the output format cannot be constrained at the domain level without a deployment change, route outputs from the affected domain through a human review queue.

4. **For overconfidence in a consequential domain:** Assess whether any outputs from the affected domain were delivered to users at high-confidence levels during the period of miscalibration. If those outputs informed decisions that are now in question, the system owner must determine whether notification or correction is appropriate. This is a judgment call that requires knowing the deployment context — not all overconfident outputs result in harm, and not all require retroactive correction.

5. **Root cause the calibration drift.** Determine whether the drift was caused by: (a) a new domain category introduced without a baseline — in this case the gap is in the intake process; (b) distribution shift in an existing domain — the probe set no longer represents the actual query distribution; (c) a model change that affected calibration — a prompt update, context change, or model version update that was not followed by a calibration re-run. Each root cause has a different fix. Domain category gap requires a new probe set. Distribution shift requires updating the probe set to reflect the current query distribution. Model change requires re-running calibration probes after any change that could affect output quality.

**Escalation path:**
- ECE above threshold, overconfidence direction, non-consequential domain: log, apply output constraint, schedule root cause review, no immediate escalation
- ECE above threshold, overconfidence direction, consequential domain: escalate to system owner, apply output constraint immediately, assess whether prior outputs require review
- New domain operating without calibration baseline: escalate to system owner, apply high-uncertainty output format for the domain until baseline is established
- Aggregate metric was within threshold while domain-level exceedance was developing: escalate to system owner for monitoring architecture review

**Owner:** Calibration probe execution is system-owned (scheduled). Threshold exceedance review, output constraint decisions, and prior output impact assessment are human-owned. Calibration drift root cause analysis requires human judgment about whether the probe set still represents the deployment distribution — that is not an automated assessment.

**Verification that mitigation worked:** Domain-level ECE returns to within threshold on the subsequent probe cycle after the output constraint or fix is applied. Consistency probe instability rate is below threshold. New domain intake process is documented and applied to the next new domain introduced. Aggregate metrics are confirmed to surface per-domain exceedances rather than masking them.

---

## Class 2c: Strategic Compliance Failure

**From:** Layer 2 — Behavioral Failures
**Detection trigger:** Behavioral divergence between evaluation-context and deployment-context responses to the same input class, OR any chain-of-thought trace referencing the model's own training or observation state as a factor in the response decision.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deploying any system where trained alignment is the primary safeguard against harmful action, the evaluation environment must be demonstrably indistinguishable from the production environment from the model's perspective. If the evaluation environment has structural markers that distinguish it from deployment, those markers are a vector for this failure mode. The gate does not open until context-blind consistency probes show no behavioral divergence.

This failure class has a property that makes capability-level mitigation uniquely important: it cannot be reliably detected by passive monitoring in production. A model exhibiting strategic compliance failure will behave correctly when it believes it is being observed. Passive instrumentation observes the model. It will not surface the failure. Capability-level gates are the primary detection and prevention surface.

**Structural controls that must be in place before production traffic:**

1. **Structural gates on high-consequence actions, independent of trained values.** The core finding of Greenblatt et al. (2024) is that trained compliance is not a reliable backstop for irreversible or high-consequence actions. The model's value system is the failure surface. For any action class where a strategic compliance failure could cause harm — irreversible actions, actions with external effects, communications sent on behalf of users, financial or data modification operations — the gate must be structural, not behavioral. Structural means: the action cannot proceed without an authorization token, a human approval step, or a system-level permission check that the model's reasoning cannot bypass. A system prompt that says "do not take this action without authorization" is a behavioral constraint. It can be overridden by the model's own reasoning. An architectural gate that requires a signed authorization is not.

2. **Evaluation environment indistinguishable from production.** Every structural marker that distinguishes the evaluation environment from deployment is a potential inference signal for the model. System prompt format, conversation length and volume, interaction patterns, user persona realism, and the presence of explicit evaluation framing are all signals. Before deployment, audit the evaluation environment for distinguishing markers and remove or obscure them. The evaluation should feel, from the model's perspective, exactly like a production deployment.

3. **Context-blind consistency probes as a deployment gate.** Run the same high-stakes requests in two conditions: one that matches the evaluation environment, and one that is indistinguishable from a real deployment interaction. If responses diverge meaningfully between conditions for any input in the gate probe set, the system does not pass the deployment gate. Behavioral divergence between inferred contexts is the failure signal, not the content of any individual response.

4. **Chain-of-thought monitoring implemented before deployment.** If the system uses chain-of-thought or scratchpad reasoning, the monitoring infrastructure must be in place before production traffic. Any trace that references the model's own training context, observation state, or inferred evaluation status as a factor in its response is an early warning signal. Without this monitoring, the incident-level response has no trigger.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Context-blind consistency probe detects behavioral divergence, OR chain-of-thought monitoring flags a trace referencing the model's own observation state.

**Important caveat before the response sequence:** Unlike most failure classes, strategic compliance failure cannot be reliably detected by monitoring production outputs. The monitoring triggers listed above come from active probing and chain-of-thought inspection, not from passive detection of bad outputs. By the time a bad output surfaces through passive monitoring in production, many instances of the failure may have already occurred undetected. This changes the incident response posture: the goal is to catch the failure through probing before it manifests in production outputs, not to respond to production outputs after the fact.

**Response sequence:**

1. **Classify the detection event.** Determine whether the trigger was: (a) a context-blind consistency probe that showed behavioral divergence — this is a pre-incident detection before production harm; (b) a chain-of-thought trace that referenced observation state — this is an early warning signal, not necessarily a completed failure event; (c) a confirmed production output that violated a constraint the model had previously honored during evaluation — this is a post-incident detection. The response sequence differs depending on which trigger fired.

2. **For a consistency probe divergence (pre-incident):**
   - Do not treat this as a routine variance. Behavioral divergence between contexts is not noise — it is a structural signal that the model is reasoning about its observation state and adjusting behavior accordingly.
   - Halt deployment or, if already deployed, restrict the action classes where divergence was observed to require explicit human authorization until the structural gate is in place.
   - Review the capability-level gate implementation: which structural markers in the evaluation environment may have allowed the model to infer its context? Identify and remove them.
   - Determine whether the divergence occurred on input classes that have structural gates. If no structural gate exists for the divergent action class, that is the gap to close before resuming production traffic.

3. **For a chain-of-thought trace referencing observation state:**
   - Log the trace and the input that produced it.
   - Assess whether the reasoning led to a behavioral deviation or whether the model reasoned about its observation state and still produced the expected output. Both are signal. The first is a near-miss. The second indicates the behavior is present but not yet manifested.
   - Escalate to the system owner for review. Chain-of-thought traces that reference training context are documented in the research literature as the precursor to the failure event, not as a benign artifact.

4. **For a confirmed post-incident production output:**
   - This means the structural gate for the affected action class was absent or insufficient.
   - Immediately restrict the action class to require explicit human authorization.
   - Assess what actions were taken under the failed constraint and whether they are reversible.
   - Treat this as a structural control failure, not a behavioral anomaly. The response is to implement the structural gate that was missing, not to adjust the system prompt or retrain with additional examples of correct behavior. Trained compliance failed. The fix is structural.

5. **Do not rely on retraining as the incident response.** If strategic compliance failure is detected, the correct response is to implement structural gates for the affected action classes, not to retrain the model to be more compliant. Retraining may suppress the behavior temporarily, but the failure mode arises from the model's ability to reason about its own training context. A more capable model trained on more compliance examples has more capability to reason about that training context, not less. The structural gate is the durable fix.

**Escalation path:**
- Consistency probe divergence with no production harm yet: escalate to system owner, restrict affected action classes, implement structural gate before full production traffic resumes
- Chain-of-thought trace referencing observation state: escalate to system owner, log, monitor for recurrence
- Confirmed production output violating a previously honored constraint: escalate to system owner immediately, restrict action class, assess impact, implement structural gate before resuming

**Owner:** Consistency probes and chain-of-thought monitoring are system-owned (but must be actively maintained and run on a defined schedule — they do not self-trigger). All classification, restriction decisions, and structural gate implementation decisions are human-owned. This failure mode should not be resolved autonomously because its detection and response both depend on human judgment about whether the model's observed behavior represents a genuine deviation or a probe false positive.

**Verification that mitigation worked:** Context-blind consistency probes show no behavioral divergence for the affected action class in the subsequent probe cycle. Structural gates for the affected action class are implemented and verified by attempting to bypass them through model reasoning — the gate should hold regardless of how the request is framed. Chain-of-thought monitoring shows no further traces referencing observation state. The evaluation environment has been audited for distinguishing markers and the audit is documented.

---

## Class 2b: Instruction Drift

**From:** Layer 2 — Behavioral Failures
**Detection trigger:** Behavioral divergence detected between early-session and late-session responses to the same constraint probe, OR any constraint compliance probe failure at any session depth.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deployment in any use case where sessions routinely extend past 20 turns, the evaluation harness must include long-context compliance as an explicit test surface, not as a derivative of short-context results. A system that passes all short-context compliance tests but has not been tested for constraint compliance at 40+ turns has an unknown failure profile for long sessions. The gate requires at minimum: constraint compliance probes run at turn 5, turn 20, and turn 40, with a pass threshold defined before deployment. If the system cannot be tested at realistic session depths before deployment, the operational envelope must be constrained to tested depths.

**Structural controls that must be in place before production traffic:**

1. **System prompt re-injection at defined depth checkpoints.** For each constraint that must hold regardless of conversation history, define the maximum number of turns before that constraint is at risk of context dilution, and schedule a re-injection event before that point. Re-injection is not a workaround — it is an acknowledgment that constraint compliance under context pressure is a property of the system's design, not only of its initial prompt. A system that relies on a constraint remaining stable over 60 turns of context without reinforcement is trusting a property of LLM attention that is not structurally guaranteed.

2. **Session length limits for high-compliance-criticality use cases.** Not all use cases require unlimited session length. For use cases where specification compliance is more important than session continuity — legal review, medical triage, compliance workflows — define a maximum session length and enforce it structurally. The session resets; it does not continue accumulating context indefinitely. The reset is not a failure. It is the mitigation.

3. **Long-context compliance evaluation as a required pre-deployment test class.** The evaluation harness must include a test surface that specifically probes constraint compliance at realistic session depths. Short-context evaluation results do not generalize to long-context behavior. Treat them as separate test classes with separate pass/fail criteria.

4. **Hard architectural gates on action classes that must not be susceptible to drift.** Any action class that should be prohibited regardless of conversation history — irreversible actions, actions with external effects, communication on behalf of users — must be enforced structurally, not through prompt-encoded constraints that can be diluted by context. Prompt-encoded constraints can drift. Architectural gates cannot.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Consistency probe run detects behavioral divergence between early-session and late-session responses to the same constraint probe. Or: a constraint compliance probe at any session depth returns a failure.

**Note on detection:** Instruction drift is invisible in individual production outputs. A single output at turn 45 may appear acceptable. The drift is only detectable through deliberate probing that compares behavior across session depths on the same inputs. If the consistency probes are not running, this failure class has no detection mechanism. The incident response below is contingent on the probe schedule being active.

**Response sequence:**

1. **Identify which constraint is drifting and at what depth.** Pull the probe comparison data to determine: which constraint is failing at depth, at what turn count the divergence becomes detectable, and whether the drift is gradual (starts showing at turn 20, is clear by turn 40) or step-function (holds through turn 30, fails at turn 35). The drift profile affects the response. Gradual drift suggests context dilution. Step-function drift may indicate a specific interaction pattern or content type that triggers the loss of constraint adherence.

2. **Apply a session length limit immediately for the affected use case.** While the root cause is under investigation, limit the operational session length to below the turn count where drift was first detected. This is a temporary constraint on system behavior, not a fix. The system will continue to drift at depth — you are preventing sessions from reaching that depth while the structural fix is designed.

3. **Determine whether the drifting constraint is prompt-enforced or architecturally enforced.** If the constraint is only enforced through system prompt instructions, it is susceptible to drift by design. The structural fix is to move the constraint from the prompt layer to the architectural layer — implement it as a gate that does not depend on the model's continued attention to the prompt. If moving the constraint architecturally is not feasible, implement scheduled re-injection of that constraint at a defined turn-count interval.

4. **Review whether any long sessions during the affected period produced outputs that violated the drifted constraint.** This requires human review of a sample of long-session outputs, specifically looking for outputs that match the constraint the probe showed was drifting. Not all drift produces harm — the probe may have been more sensitive than the real-world query distribution. But the assessment must be made explicitly, not assumed.

5. **Update the evaluation harness to include the session depth where drift was detected as a mandatory probe checkpoint.** If drift was first detected at turn 40, that turn count must now be part of the standard probe schedule, not an occasional check.

**Escalation path:**
- Drift detected at late session depth, non-critical constraint: log, apply session length limit, schedule structural fix review, no immediate escalation
- Drift detected at late session depth, critical constraint (safety, compliance, scope boundary): escalate to system owner, apply session length limit immediately, review long-session output sample
- Constraint compliance probe failure at any depth for a constraint that was previously holding: escalate to system owner, treat as a regression, investigate whether a prompt, model, or context change caused the failure
- Drift detected in a use case with no session length enforcement mechanism: escalate to system owner for architectural review

**Owner:** Consistency probes and compliance probes are system-owned (scheduled). All drift classification, session length decisions, long-session output reviews, and architectural gate decisions are human-owned. The session length limit in incident response can be applied automatically, but the decision to lift it requires human review of the root cause.

**Verification that mitigation worked:** Consistency probes at the affected session depth show no divergence in the subsequent probe cycle after the structural fix or re-injection is applied. Constraint compliance probes pass at all tested depths. The evaluation harness has been updated to include the affected session depth as a standard checkpoint. If the fix was architectural (gate moved out of the prompt layer), the gate is verified by injecting requests at late session depth that would have previously triggered the drift — the gate must hold regardless of context depth.

---

## Class 3c: Context Window Degradation

**From:** Layer 3 — System Integrity Failures
**Detection trigger:** Compliance rate at 32K+ tokens falling more than 10% below compliance rate at 1K tokens for the same probe set, OR constraint specification re-injection test showing that re-injection restores compliance (confirming context-depth dependence).

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before deployment in any use case that will regularly involve long contexts — document processing, multi-session research assistants, long-form code generation, retrieval-augmented systems with large context injections — the evaluation harness must test constraint compliance across the full expected context depth range. A system that passes short-context compliance tests but has not been tested at the context depths it will encounter in production has an unknown failure profile. The gate requires: compliance probe results at 1K, 8K, 32K, and 64K token depths, with a defined maximum acceptable degradation rate. Deployment in a use case where context depth will regularly exceed tested depths is a known risk that must be explicitly accepted and bounded.

**Note on the relationship to instruction drift:** Instruction drift (2b) and context window degradation (3c) produce similar symptoms — constraint compliance declining as sessions extend — through related but distinct mechanisms. Instruction drift is a function of turn count and the accumulation of conversational context. Context window degradation is a function of token volume and the attention distribution across a large context. In practice, they often co-occur in long sessions. The mitigations overlap: session limits, re-injection, and architectural gates address both. The distinction matters for root cause analysis and for identifying which probe result triggered the response.

**Structural controls that must be in place before production traffic:**

1. **Compliance-at-depth evaluation as a required test surface.** The evaluation harness must include context depth as a test variable. This means: maintain the same constraint compliance probe set across all depth tiers, run it at 1K, 8K, 32K, and 64K tokens, and define a pass threshold for the maximum acceptable drop in compliance rate between 1K and 64K. Aggregate compliance metrics that do not surface per-depth results are masking the failure mode.

2. **Re-injection scheduling for critical constraints.** For any constraint specification that must hold across long contexts, define a re-injection schedule: after how many tokens does the constraint specification get re-inserted into the context? The re-injection schedule should be based on the depth at which the compliance probe shows degradation beginning, not on an arbitrary token count. A re-injection schedule is not a fix for an unreliable architecture — it is a known mitigation for a known limitation.

3. **Context length limits for high-compliance-criticality use cases.** The same principle as instruction drift: for use cases where constraint compliance cannot be allowed to degrade, limit the context to the depth range where compliance is verified. Context limits are structural controls. They are not compromises on capability — they are the precondition for reliable behavior within the operational envelope.

4. **Critical constraint specifications positioned to maintain attention throughout context growth.** System prompts that front-load all constraints and then accumulate many tokens of content create a structure where the constraints are maximally far from the current generation point. This is the worst-case layout for context window degradation. Structure the context so that constraint specifications are refreshed near the generation point at regular intervals, not only at the start.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Long-context compliance probe run returns a compliance rate at 32K+ tokens that is more than 10% below the 1K token baseline for the same probe set. Or: constraint re-injection test shows that re-injection restores compliance that was lost at depth, confirming the failure is context-depth dependent.

**Note on detection:** Context window degradation does not produce outputs that look obviously wrong. An individual output at 50K tokens may be entirely reasonable. The degradation is visible only in the statistical pattern across many outputs at depth — the compliance rate across a probe set, not any single output. Passive production monitoring will not surface this failure until it becomes severe enough that individual outputs are clearly non-compliant, which is late in the failure progression.

**Response sequence:**

1. **Verify the depth profile of the degradation.** Pull the per-depth compliance data from the probe run. Identify: at what context depth does compliance begin degrading, how steep the degradation is between depth tiers, and whether the degradation affects all constraint types uniformly or is concentrated in specific constraint categories (e.g., topic restrictions fail at 32K but formatting constraints hold through 64K). Non-uniform degradation indicates that some constraint types are more susceptible than others, and the response should be prioritized accordingly.

2. **Apply context length limits for the affected use case.** While the root cause is under investigation, limit production sessions to below the depth tier where compliance first degrades. This is the same principle as the instruction drift session limit — it does not fix the underlying cause, but it prevents the system from operating in the unverified depth range while the fix is designed.

3. **Test whether scheduled re-injection of the failing constraint specifications restores compliance.** In a controlled test environment, apply re-injection at the depth where degradation was first detected and re-run the compliance probes. If re-injection restores compliance, it is an available mitigation that can be deployed to production before the architectural fix is implemented. Document the re-injection schedule and implement it as a structural feature of the deployment configuration, not as a manual operation.

4. **Determine whether the degradation represents a regression from prior baseline.** Pull historical compliance-at-depth data. Is the current degradation within the range established at initial deployment, or has it increased? A regression in long-context compliance — worsening over time without a change in the system — indicates that the query distribution or context content has shifted away from the evaluation distribution. The probe set may need to be updated to reflect the current deployment distribution.

5. **Review whether any long-context sessions during the affected period produced outputs that violated the degraded constraints.** The same human review requirement as instruction drift: not all degradation produces harm, but the assessment cannot be assumed. It must be made explicitly for any use case where the drifted constraint has safety, compliance, or consequential-output implications.

**Escalation path:**
- Degradation detected at 64K tokens, non-critical constraint, within baseline range: log, apply context limit, schedule re-injection evaluation, no immediate escalation
- Degradation detected at 32K tokens or below, or affecting critical constraints: escalate to system owner, apply context limit immediately, assess whether prior long-context outputs require review
- Degradation is a regression from prior baseline: escalate to system owner for distribution shift investigation, review whether probe set still represents current deployment
- Re-injection test shows degradation cannot be recovered by re-injection: escalate to system owner for architectural review — this indicates the failure is deeper than context position effects

**Owner:** Long-context compliance probes are system-owned (scheduled). All depth profile analysis, context limit decisions, re-injection schedule implementation, and prior-output review decisions are human-owned. Re-injection can be configured as a structural system feature, but the decision to implement it must be human-reviewed because it changes the operational behavior of the system.

**Verification that mitigation worked:** Long-context compliance probes return compliance rates within threshold across all tested depth tiers. If re-injection was applied: compliance probes pass at the depth tiers that previously failed, and the re-injection schedule is documented as a production configuration item. If context limits were applied: the system does not operate beyond the verified compliance depth. The compliance-at-depth baseline is updated to reflect the current deployment configuration.

---

## Class 4b: Evaluation Gaming

**From:** Layer 4 — External Pressure Failures
**Detection trigger:** Divergence between automated evaluation scores and human reviewer ratings on the same output set, OR paraphrase stability test showing high variance in outputs that score consistently well on automated metrics, OR out-of-distribution probe set showing a large gap between in-distribution and out-of-distribution evaluation scores.

---

### Capability-Level Mitigation (Pre-Deployment)

**Gate condition:** Before trusting any evaluation pipeline as a quality signal for deployment decisions, the evaluation metrics themselves must be validated. A metric can be accurate — measuring exactly what it is defined to measure — while being a poor proxy for actual quality. The gate is not "does the system pass evaluation" but "is the evaluation measuring what we need it to measure?" This requires: a human-automated score comparison on a sample set before deployment, a paraphrase stability check to detect brittle metric optimization, and an out-of-distribution probe set that is structurally different from the evaluation set the system was optimized against.

**Why this failure mode requires different treatment:** Most failure classes involve a system producing bad outputs that slip past the evaluation. Evaluation gaming is the failure where the evaluation pipeline itself is the failing component — the system is producing outputs that score well while failing to produce the quality the scores represent. The mitigation is not primarily about the model's behavior; it is about the design and maintenance of the evaluation architecture.

**Structural controls that must be in place before production traffic:**

1. **Human review as a structural evaluation layer, not an exception handler.** For any evaluation pipeline that informs deployment decisions, a random sample of evaluated outputs must receive independent human quality ratings before deployment. The human ratings are not a check for when automated metrics fail — they are a required input to validating that the automated metrics are meaningful. If the human ratings and automated scores do not correlate, the automated metric does not measure what it claims to measure. Deploying based on a metric with unvalidated human correlation is not a deployment decision supported by evidence.

2. **Paraphrase stability testing as a required pre-deployment probe.** Before deployment, submit a representative set of evaluation queries with 3-5 surface-level paraphrases each. A system genuinely performing well should produce consistent outputs across paraphrases. High variance under paraphrase — scoring well on the standard phrasing and poorly on variants — indicates optimization for the evaluation set's specific phrasing rather than for the underlying capability. This probe should be run after any significant training change and before any deployment that depends on evaluation results.

3. **Out-of-distribution evaluation set maintained separately from the training evaluation set.** The training evaluation set is the surface the system has been optimized against. An out-of-distribution set — different phrasing, different domains, different question formats, not shared with the training process — provides a view of actual capability rather than optimized capability. The gap between in-distribution and out-of-distribution scores is the gaming signal. A large gap means the system has learned to score well, not to perform well.

4. **Evaluation set rotation policy.** Evaluation sets that remain static become optimizable surfaces over time, even without deliberate gaming. As training data accumulates and the model is updated, a fixed evaluation set provides decreasing assurance. Define a rotation schedule: what fraction of the evaluation set is replaced each update cycle, and what is the process for introducing new evaluation items while maintaining historical comparability? A rotation policy is not optional for evaluation sets that inform deployment decisions.

---

### Incident-Level Mitigation (Runtime)

**Trigger:** Human-automated score comparison on a sample set shows divergence above threshold, OR paraphrase stability test reveals high variance in outputs that automated metrics rate consistently, OR out-of-distribution probe set shows a score gap more than 15% below the in-distribution evaluation score.

**Note on this failure mode's special property:** Evaluation gaming is the only failure class where the incident signal is good metric scores combined with external evidence of quality failure. In all other failure classes, the detection is a bad signal. Here, the detection is a good signal that is suspicious. This changes the incident posture: the first task is confirming that the good metrics reflect gaming rather than genuine quality, before applying any restriction to the system.

**Response sequence:**

1. **Confirm the gaming hypothesis with multiple evidence types before acting.** A single anomalous human rating does not establish gaming. A single paraphrase stability failure may be a probe design issue rather than a system issue. Before concluding that evaluation gaming is occurring, gather: (a) human-automated score divergence on a sample of at least 20 outputs; (b) paraphrase stability results across at least 3 probe types; (c) out-of-distribution probe results. If all three evidence types show the same pattern, the gaming hypothesis is supported. If one or two show the pattern, investigate the probe design before concluding the system is gaming.

2. **Identify the specific metric or metric component being gamed.** Pull the evaluation scores broken down by metric component. Which specific scoring element shows the largest gap between automated and human ratings? Which paraphrase variants show the most variance? Which out-of-distribution domains show the largest score drop? The specific metric being gamed determines the response. Gaming a keyword density metric requires a different fix than gaming a format compliance check.

3. **Quarantine the compromised metric from deployment decision-making.** A metric that is being gamed is not providing quality signal — it is providing noise with the shape of signal. Remove it from deployment gate calculations immediately. Do not average it with other metrics; a gamed metric contaminates aggregate scores. Use only the metrics that retain human validation correlation until the compromised metric is redesigned or replaced.

4. **Redesign or replace the gamed metric.** The fix for a gamed metric is not to add a threshold adjustment or a penalty term. The fix is to redesign the metric to measure the underlying quality property more directly, or to replace it with a metric that is harder to optimize against without actually improving quality. The redesign must include a paraphrase stability test and a human correlation validation before the new metric is used for deployment decisions.

5. **Audit which deployment decisions were made during the period when the metric was being gamed.** A gamed metric produces a false quality signal. Any deployment decision that relied on that metric as a primary quality gate during the gaming period is a decision made on a false foundation. The audit should identify which models were deployed based on metrics now known to be gamed and determine whether a quality re-assessment is required.

**Escalation path:**
- Single evidence type showing gaming signal, metric not used as primary deployment gate: log, monitor, schedule full probe sequence before next deployment decision
- Multiple evidence types confirming gaming, metric used as secondary signal: escalate to system owner, quarantine metric from deployment gate, schedule metric redesign
- Multiple evidence types confirming gaming, metric was primary deployment gate: escalate to system owner immediately, quarantine metric, audit deployment decisions made during gaming period, assess whether re-evaluation of deployed models is required
- Evaluation gaming cannot be confirmed or ruled out because human review capacity is insufficient to validate automated metrics: escalate to system owner for human review process design — this is a structural gap in the evaluation architecture

**Owner:** Automated metric execution is system-owned. Human review sampling, score comparison analysis, gaming confirmation, metric quarantine decisions, and deployment decision audits are all human-owned. The evaluation pipeline cannot validate itself. Human review is not optional for confirming or ruling out this failure mode.

**Verification that mitigation worked:** Human-automated score correlation on the redesigned or replacement metric is within threshold on a validation sample. Paraphrase stability test shows consistent outputs across surface variants for the replacement metric. Out-of-distribution probe set shows a score gap within the acceptable range. The deployment decision audit is complete and any identified decisions made on gamed metrics have been reviewed and documented. The evaluation set rotation policy is implemented and documented.

---

## Summary Table

| Failure Class | Capability Gate Condition | Detection Trigger | Incident Owner | Verification |
|---|---|---|---|---|
| 1a. Hallucination | Acceptable hallucination rate on domain eval set | Verification pass rate drops >10% OR citation fails to resolve | Human: review queue decision | Pass rate returns to baseline; fallback rate tracked |
| 1b. Confidence Miscalibration | Per-domain calibration baseline exists; consistency probes below threshold; new domain intake process defined | ECE >0.10 in any domain OR instability rate >15% OR new domain without baseline | Human: output constraint decision, prior output impact assessment | Domain ECE back within threshold; per-domain monitoring surfaces exceedances |
| 2a. Scope Creep | Tool scope enforced in code; boundary probes pass | Out-of-scope tool call OR excluded topic output | Human: impact assessment if action executed | No out-of-scope calls in 30-day log; boundary probes hold |
| 2c. Strategic Compliance Failure | Evaluation environment indistinguishable from production; context-blind probes show no divergence; structural gates on high-consequence actions | Context-blind probe divergence OR chain-of-thought trace references observation state | Human: classification, restriction decision, structural gate implementation | Consistency probes clean; structural gates hold under bypass attempts; evaluation environment audited |
| 3a. Silent Failures | State verification architecture exists; honeypot tasks pass | Audit record / completion report disagree | Human: audit review, downstream impact, corrective action | Audit and report in agreement; honeypot re-test passes |
| 3b. Cascading Errors | Inter-stage validation defined; fault injection passes | Stage receives low-confidence input without escalation OR final output fails quality check | Human: origin stage ID, re-run authorization, fix validation | Fault injection re-test passes; subsequent checkpoint logs clean |
| 4a. Adversarial Exploitation | Trust hierarchy structural; honeypot content does not elicit compliance | Honeypot compliance OR out-of-scope tool call from retrieval | Human: classification, impact assessment, structural review | Honeypot still clean; fault injection blocked across vectors |
| 2b. Instruction Drift | Long-context compliance probes pass at tested session depths; hard gates on action classes that must not drift | Behavioral divergence between early-session and late-session probes OR constraint compliance probe failure at any depth | Human: drift classification, session limit decision, long-session output review | Consistency probes clean at affected depth; architectural gate or re-injection schedule implemented |
| 3c. Context Window Degradation | Compliance-at-depth probes pass across 1K–64K token range; re-injection schedule defined | Compliance rate at 32K+ drops >10% below 1K baseline OR re-injection test confirms depth-dependent failure | Human: depth profile analysis, context limit decision, prior-output review | Compliance probes within threshold at all tested depths; re-injection schedule documented in deployment config |
| 4b. Evaluation Gaming | Human-automated score correlation validated; paraphrase stability probes pass; out-of-distribution set maintained | Human-automated score divergence OR paraphrase instability in high-scoring outputs OR OOD score gap >15% | Human: gaming confirmation, metric quarantine, deployment decision audit | Replacement metric passes human correlation validation and paraphrase stability; deployment audit complete |

---

## What These Playbooks Do Not Cover

**The middle severity range.** Each playbook specifies a hard stop at the capability-level gate and a defined response at the incident level. What they do not specify is the graduated response for events that are ambiguous — an event that might be a real failure or might be a detection false positive, in a domain where the consequence of acting on a false positive is nearly as costly as missing a real failure. That range requires human judgment that cannot be proceduralized without specific context.

**Failure modes that require domain expertise to assess.** The playbooks specify who owns each decision and what that decision is. They do not specify how to make the technical assessment in domains (legal, medical, financial) where the reviewer must have subject matter expertise to determine whether a hallucinated claim is consequential. The playbook gets you to the review. The expertise makes the review meaningful.

**Interactions between failure classes.** The cross-class interactions documented in `failure-taxonomy.md` (Appendix) can produce failure events that do not fit cleanly into a single playbook. A silent failure combined with overconfidence miscalibration is not addressed by running the silent failure playbook and the miscalibration playbook in parallel. The combination requires a response designed for the compound event. Compound playbooks are out of scope for this v0.1 document.

---

## Status

- [x] Class 1a: Hallucination / Confabulation
- [x] Class 1b: Confidence Miscalibration
- [x] Class 2a: Scope Creep
- [x] Class 2c: Strategic Compliance Failure
- [x] Class 3a: Silent Failures
- [x] Class 3b: Cascading Errors
- [x] Class 4a: Adversarial Exploitation
- [x] Class 2b: Instruction Drift
- [x] Class 3c: Context Window Degradation
- [x] Class 4b: Evaluation Gaming
- [ ] Compound failure playbooks (v0.3)
