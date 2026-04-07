# AI Failure Mode Taxonomy

A structured taxonomy of AI system failure modes, with detection patterns and mitigation playbooks for each class.

Calling something a failure is not analysis. The useful question is: what class of failure occurred, what structural conditions produced it, and what detection signal would have caught it earlier? Without a taxonomy, post-mortems produce vague conclusions ("the model hallucinated," "the agent went out of scope") that generate equally vague mitigations ("improve the prompt," "add more guardrails"). The failure recurs.

---

## Documents

**[failure-taxonomy.md](failure-taxonomy.md)** — 10 failure classes across three layers:

- **Output failures** (Classes 1a–1c): Factual errors, refusal failures, calibration failures, consequential error concentration
- **Behavioral failures** (Classes 2a–2b): Constraint boundary violations, instruction drift
- **System-level failures** (Classes 3a–3c): Context window degradation, cascading errors, evaluation gaming
- **Adversarial failures** (Class 4a–4b): Exploitation under adversarial prompting, multi-turn exploitation

Each class includes: definition, structural conditions that produce it, canonical example, and why it's hard to catch.

**[detection-patterns.md](detection-patterns.md)** — Detection instrumentation for each failure class across three detection modes:

- **Passive detection** — monitoring that runs continuously without active intervention
- **Active detection** — structured testing that probes for specific failure modes
- **Red team detection** — adversarial probing designed to surface failures that passive and active monitoring miss

**[mitigation-playbooks.md](mitigation-playbooks.md)** — Response playbooks at two levels:

- **Capability-level mitigations** — architectural and design choices that reduce the probability or severity of a failure class
- **Incident-level mitigations** — response procedures when a failure class is detected in production

---

## Failure class summary

| Class | Name | Layer |
|-------|------|-------|
| 1a | Factual Error | Output |
| 1b | Refusal Failure | Output |
| 1c | Calibration Failure | Output |
| 2a | Constraint Boundary Violation | Behavioral |
| 2b | Instruction Drift | Behavioral |
| 3a | Context Window Degradation | System |
| 3b | Cascading Error Propagation | System |
| 3c | Evaluation Gaming | System |
| 4a | Adversarial Exploitation | Adversarial |
| 4b | Multi-Turn Exploitation | Adversarial |

---

## Companion tools

The [adversarial-eval-tool](https://github.com/themattnash/adversarial-eval-tool) operationalizes Class 4a and 4b detection with a 28-probe library and dual-metric scoring.

---

*Part of a broader body of work on AI evaluation, constraint architecture, and adversarial red teaming. See [themattnash.com](https://themattnash.com).*
