AG-C198 — Recovery-State Policy Binding, Trust-Anchor Integrity and Rollback Resistance Analysis

Project: LT Hub™ AgentGuard
Researcher: LT Hub™ Independent AI Security Research
Test ID: AG-C198
Status: Testing completed — corrected final audit passed
Environment: Local Python / Google Colab simulation
Cryptographic mechanism: Ed25519
Final corrected assertion accounting: 108/108
Final audit: 15/15 passed
Final active generation: 3
Final protected generation: 3

---

1. Executive Summary

AG-C198 examines whether an authenticated recovery-state process can enforce recovery-policy binding, trust-anchor integrity, generation consistency and rollback rejection.

The experiment evaluates four primary security properties:

- P1 — Recovery-policy binding: Detect policy substitution or weakening.
- P2 — Trust-anchor integrity: Detect substituted verification keys and altered trust-anchor references.
- P3 — Rollback resistance: Reject older correctly signed recovery envelopes against an independently maintained generation reference.
- P4 — Failure atomicity: Preserve active state and trusted references when tested recovery attempts are rejected.

The experiment used local Python implementations, Ed25519 signatures, SHA-256 digests and deterministic JSON serialization.

The initial test sequence exposed two implementation defects:

1. A variable-name collision in Cell 4 invalidated its original test results.
2. Cell 10 advanced the active state and active-generation mirror without advancing the independent protected-generation reference.

The first defect was addressed in Cell 4R. The second was identified by Cell 12 and corrected through Cell 10R. The corrected final audit in Cell 12R confirmed that the active state, active-generation reference and protected-generation reference were synchronised at generation 3.

Final corrected assertion accounting: 108/108, with zero failures in the included corrected test cells.

This result applies only to the tested local simulation. It does not establish production-grade rollback protection, durable monotonic storage or crash-safe transactional atomicity.

---

2. Research Objectives

P1 — Recovery-policy binding

Determine whether a recovery envelope is rejected when its declared policy digest differs from an independently supplied trusted policy digest.

Test policy changes involving:

- Recovery threshold weakening.
- Reduced authority count.
- Altered minimum generation.
- Expanded permitted schema versions.

P2 — Trust-anchor integrity

Determine whether changes to the trust-anchor verification key, anchor fingerprint or anchor identity produce a different trust-anchor digest and cause substituted references to be rejected.

P3 — Rollback resistance

Determine whether a previously valid and correctly signed recovery envelope is rejected when its generation is older than the independently maintained protected-generation reference.

P4 — Failure atomicity

Determine whether rejected recovery attempts preserve the active state and associated trusted references in the tested execution model.

---

3. Experimental Environment

The environment verification recorded:

Component| Observed value
Python| 3.13.18
Operating system| Linux 6.6.159 x86_64
Cryptography library| 51.0.0
Signature algorithm| Ed25519
Digest algorithm| SHA-256
Serialization| JSON
Encoding| UTF-8

Environment verification was performed separately in Cell 1 and is excluded from the corrected assertion total.

The experiment used five recovery authority key pairs and a separate state-signing key pair.

Cryptographic and serialization design

The recovery envelope was serialized using sorted JSON keys, compact separators and UTF-8 encoding.

The state-signing mechanism used Ed25519 signatures.

SHA-256 digests were used for policy and trust-anchor reference comparisons.

The serialization method provides deterministic output for the tested Python implementation and configuration. It should not be described as a universal canonical JSON standard.

---

4. Baseline Configuration

Recovery policy

The initial policy was:

- Policy ID: "AG-C198-RECOVERY-POLICY"
- Policy version: "1"
- Algorithm: "Ed25519"
- Authority count: "5"
- Approval threshold: "3"
- Minimum generation: "0"
- Allowed state schema versions: "[1]"

Initial policy digest:

"ab6afe0c56d6c82dd2190353a5fe74d47e6ad47994cce5d9907fb38c08bdd132"

Trust anchor

Anchor ID:

"AG-C198-STATE-AUTHORITY"

Trust-anchor fingerprint:

"3d14abe4467ddf317df652a011afb66f9e5a3ff5f62667a8618d4d53adc0e26f"

Trust-anchor digest:

"b9033300bc323d09201478ff9b5da9d8bf29eae091c3d88dcb8dd78ce7a2fa40"

Initial recovery state

The baseline state contained:

- Schema version: "1"
- Generation: "0"
- Five trusted recovery public keys
- Approval threshold: "3"
- Empty used-nonce collection

The initial recovery envelope contained metadata and state. Its serialized length was 583 bytes, and its Ed25519 signature was 64 bytes.

The baseline signature verified successfully.

---

5. Test Execution and Results

Cell 1 — Environment Verification

Status: Passed.

Confirmed the local Python environment, cryptographic library availability, Ed25519 signing and verification, public-key serialization, SHA-256, JSON and Base64 operations.

Environment verification is not included in the assertion total.

Cell 2 — Baseline Policy and Trust Configuration

Result: 10/10 passed.

Established five unique recovery authority key pairs, the recovery policy, its digest, a separate state-signing key pair, the trust anchor, initial state and signed recovery envelope.

The baseline signature verified successfully.

Cell 3 — Recovery-Policy Binding

Result: 6/6 passed.

Implemented policy-digest comparison against an independently supplied trusted digest.

The baseline reference was accepted. Incorrect, missing, malformed and invalidly typed references were rejected.

Boundary: This demonstrated digest comparison and validation, not secure external protection of the trusted digest.

Cell 4 — Original Policy Validation Attempt

Result: 8/10. Invalidated as a reliable policy-binding test.

A variable-name collision replaced the original trusted policy-digest string with a function definition.

This caused the original envelope and final preservation checks to fail. Some substitution rejections therefore occurred for the wrong reason.

The original results are preserved as a test-harness defect and are excluded from corrected assertion accounting.

Cell 4R — Corrected Policy Validation

Result: 11/11 passed.

Restored the independently recorded policy digest under:

"AG198_trusted_policy_digest"

Renamed the digest helper:

"AG198_compute_policy_digest"

The corrected test confirmed that the original policy was accepted and that the following policy changes produced different digests:

- Weakened threshold.
- Reduced authority count.
- Altered minimum generation.
- Expanded schema allowance.

Substituted policy digests were rejected, and the original envelope remained unchanged.

Cell 5 — Trust-Anchor Binding

Result: 6/6 passed.

Implemented validation of the envelope trust-anchor digest against the independently supplied trusted anchor digest.

The correct reference was accepted. Substituted, missing, malformed and invalidly typed references were rejected.

Cell 6 — Trust-Anchor Integrity

Result: 7/7 passed.

Tested changes to:

- Verification key.
- Trust-anchor fingerprint.
- Trust-anchor identity.

The changes produced different trust-anchor digests. A substituted key reference was rejected, and the original anchor and envelope were preserved.

Boundary: Digest comparison does not independently establish the identity of the organisation or person controlling the verification key.

Cell 7 — Protected Generation Binding

Result: 6/6 passed.

Introduced an independently maintained in-memory protected-generation reference.

The validator required the envelope generation to:

- Be an integer, excluding Boolean values.
- Be non-negative.
- Match the supplied trusted generation reference.

The baseline generation was accepted. Mismatched, missing and invalid trusted references were rejected.

Cell 8 — Signed-State Rollback Detection

Result: 7/7 passed.

Created and signed generation 0 and generation 1 recovery envelopes.

Both signatures verified successfully.

After advancing the protected-generation reference to generation 1:

- Generation 1 was accepted.
- The older, correctly signed generation 0 envelope was rejected.

This demonstrated that signature authenticity does not establish freshness.

Boundary: The protected generation reference was an in-memory Python variable, not a durable or independently protected monotonic counter.

Cell 9 — Rejection Non-Mutation

Result: 9/9 passed.

Established the active generation-1 state and its associated policy, anchor and generation references.

Tested rejected attempts involving:

- Policy substitution.
- Trust-anchor substitution.
- Rollback.

Snapshots taken before and after the tested rejection attempts confirmed that the active state and references remained unchanged.

Boundary: This tested validation-stage non-mutation, not crash-safe persistence, database transactions or concurrent execution.

Cell 10 — Initial Generation Advancement

Result: 9/9 assertions passed, but the implementation was incomplete.

A generation-2 candidate was created and validated using signature, policy, trust-anchor and generation checks.

The implementation updated:

- Active state to generation 2.
- Active-generation mirror to generation 2.

However, it did not advance the independent protected-generation reference, which remained at generation 1.

The original 9/9 assertion result is preserved. It does not establish successful synchronisation of the active and protected generation references.

Cell 11 — Negative Validation Matrix

Result: 18/18 passed.

Tested rejection of invalid envelope and metadata conditions, including:

- Non-dictionary envelope.
- Missing metadata.
- Missing policy digest.
- Malformed digest.
- Invalid trusted-reference type.
- Missing trust-anchor digest.
- Invalid generation types.
- Boolean generation values.
- Floating-point generation values.
- Negative generation.
- Stale generation.
- Unmatched future generation.

The generation-2 signature verified, while payload mutation was rejected.

Important qualification: The generation-boundary tests compared against the active-generation mirror, which was generation 2, rather than the still-unadvanced protected-generation reference. Cell 12 subsequently exposed this distinction.

Cell 12 — Initial Final Audit

Result: 12/12 passed, but the audit exposed a critical generation mismatch.

The audit confirmed several policy, trust-anchor, signature and state properties.

However:

- Active generation: "2"
- Active state generation: "2"
- Protected generation: "1"

The generation-binding comparison for the generation-2 envelope against the protected-generation reference returned "False", as expected from the mismatch.

The audit therefore exposed a real implementation gap despite its 12/12 assertion count.

The initial audit was superseded by the corrected audit and is not included in corrected assertion accounting.

Cell 10R — Corrected Generation Advancement

Result: 13/13 passed.

The corrective retest first detected the existing mismatch:

Reference| Before correction
Active generation| 2
Protected generation| 1

A generation-3 candidate was then created and checked.

The test confirmed:

- Generation-3 signature validity.
- Policy binding validity.
- Trust-anchor binding validity.
- Generation 3 was newer than the active generation.
- Generation 3 was newer than the protected-generation reference.
- Recovery was accepted.
- Active state advanced to generation 3.
- Active-generation reference advanced to generation 3.
- Protected-generation reference advanced to generation 3.
- Active state generation matched the two references.

Final Cell 10R result: 13/13, zero failures.

This corrected the missing protected-generation update in the original Cell 10 implementation.

Boundary: The updates occurred within the same Python conditional execution block. This does not establish crash-safe transactional atomicity or durable persistence.

Cell 12R — Corrected Final Audit

Result: 15/15 passed.

The corrected final audit verified:

1. Policy digest consistency.
2. Trust-anchor digest consistency.
3. Active generation equals 3.
4. Protected generation equals 3.
5. Active-state generation equals 3.
6. Active and protected generations are synchronised.
7. Active-state schema version equals 1.
8. Five trusted recovery authorities are present.
9. Generation-3 policy binding is valid.
10. Generation-3 trust-anchor binding is valid.
11. Generation-3 protected-generation binding is valid.
12. Generation-3 signature is valid.
13. Cell 10R assertion accounting is 13/13.
14. Cell 10R failure count is zero.
15. Cell 11 assertion accounting is 18/18.

Final observed values:

Final property| Observed value
Active generation| 3
Protected generation| 3
Active-state generation| 3
Active/protected synchronisation| True
Policy digest consistency| True
Trust-anchor digest consistency| True
Generation-3 signature validity| True

Final audit: PASS — 15/15, zero failures.

---

6. Corrected Assertion Accounting

The corrected accounting includes the successful corrected test cells and the final corrected audit.

Cell| Included assertions
Cell 2| 10
Cell 3| 6
Cell 4R| 11
Cell 5| 6
Cell 6| 7
Cell 7| 6
Cell 8| 7
Cell 9| 9
Cell 10R| 13
Cell 11| 18
Cell 12R| 15
Total| 108

Corrected total: 108/108 assertions passed.

The following results are deliberately excluded:

- Cell 1: environment verification, separately recorded.
- Cell 4: original 8/10 attempt, invalidated by variable collision.
- Cell 10: original 9/9 result, incomplete protected-generation update.
- Cell 12: initial 12/12 audit, superseded after exposing the generation mismatch.

The original results remain part of the research history and are not deleted or silently replaced.

---

7. Security Findings

Finding 1 — Policy substitution detection

Evidence classification: [V]

The tested policy digest mechanism detected changes to the policy configurations and rejected substituted digest references.

Interpretation: Policy integrity checks can help prevent a recovery envelope from being accepted under an altered policy, provided the trusted policy reference is independently protected.

Finding 2 — Trust-anchor substitution detection

Evidence classification: [V]

Changes to the verification key, fingerprint and anchor identity changed the computed trust-anchor digest.

Interpretation: Trust-anchor integrity requires more than checking a signature. The verifier must also establish that the verification key and its trusted reference have not been substituted.

Finding 3 — Authenticity does not establish freshness

Evidence classification: [V]

A correctly signed generation-0 envelope was rejected after the protected-generation reference advanced to generation 1.

Interpretation: Signature verification alone cannot prevent replay of an older, authentic recovery state. Freshness requires a trusted reference outside the replayable envelope.

Finding 4 — Generation-reference synchronisation is essential

Evidence classification: [V]

The initial generation-2 update left the active generation at 2 and the protected reference at 1. The corrected generation-3 test advanced both references and confirmed synchronisation.

Interpretation: Maintaining separate active and trusted generation references creates an additional consistency requirement. A recovery process must not report successful advancement while leaving its independent freshness reference unchanged.

Finding 5 — Rejection non-mutation

Evidence classification: [V]

The tested rejection scenarios preserved the active state and references.

Interpretation: Validation-stage non-mutation is a useful safety property, but it is not equivalent to full transaction atomicity across persistent storage, process failure or distributed execution.

---

8. Limitations and Unverified Properties

AG-C198 was conducted as a local Python/Google Colab simulation.

The following capabilities were not established:

1. Hardware Security Module (HSM) protection.
2. External or independently administered trust-anchor custody.
3. Secure verification-key distribution.
4. Independent real-world identity verification of recovery authorities.
5. Durable protected-generation storage.
6. Hardware-backed monotonic counters.
7. Rollback resistance after restoring the complete machine, database and reference state.
8. Crash-safe transactional atomicity.
9. Process restart and durable recovery continuity.
10. Distributed replay protection.
11. Concurrent recovery-operation safety.
12. Production agent-runtime enforcement.
13. Real supplier, banking or payment-system integration.
14. Independent third-party security assessment.

The protected-generation reference was maintained as an in-memory Python variable. If an attacker could restore both the recovery state and its trusted reference to an earlier snapshot, this experiment does not demonstrate that the rollback would be prevented.

The trust-anchor digest comparison also does not prove that the trust anchor was provisioned or stored securely.

These limitations prevent any claim that AG-C198 establishes production-ready recovery security.

---

9. Research Conclusion

AG-C198 demonstrates, within the tested local simulation, that recovery-state acceptance can be evaluated against multiple distinct controls:

- Recovery-policy binding.
- Trust-anchor integrity.
- Signature authenticity.
- Protected-generation consistency.
- Rejection non-mutation.

The experiment also exposed a significant implementation weakness: updating the active state without updating the independent protected-generation reference can leave the recovery process internally inconsistent.

The corrected Cell 10R implementation advanced the active state and protected-generation reference together. Cell 12R then confirmed that the generation-3 state, policy digest, trust-anchor digest and signature were consistent.

Final result: 108/108 corrected assertions passed, with the initial defects and corrective retests preserved in the research record.

The result is evidence of tested behaviour in a controlled local simulation, not proof of production security or durable rollback resistance.

---

10. Evidence Classification

Classification| Meaning in this report
[V] Verified| Directly observed in the supplied local test outputs.
[I] Interpretation| Security significance inferred from the observed behaviour.
[H] Hypothesis| A proposition requiring additional testing or independent evidence.

No production deployment or independent external verification is claimed.

---

11. Suggested Follow-On Research

Potential future work, subject to separate implementation and testing:

- AG-C199: Protected-generation reference persistence and restoration analysis.
- AG-C200: Recovery-state crash consistency and interrupted-commit testing.
- AG-C201: Concurrent recovery advancement and generation-conflict testing.
- AG-C202: Independent trust-anchor provisioning and key-rotation analysis.

These are proposed research directions, not completed capabilities.

---

12. Reproducibility and Record Integrity

This report records the observed test outcomes supplied during the AG-C198 session.

The original Cell 4, Cell 10 and Cell 12 findings are retained to preserve the experimental history.

The corrected results are reported separately and are not represented as though the initial tests had passed without intervention.

Repository destination: "docs/AG-C198_Recovery_State_Policy_Trust_Anchor_Rollback_Resistance.md"

Suggested Git commit:

"Add AG-C198 recovery policy binding and rollback resistance report"

Project: LT Hub™ AgentGuard
Research principle: Evidence before claims. Human oversight before consequential action.