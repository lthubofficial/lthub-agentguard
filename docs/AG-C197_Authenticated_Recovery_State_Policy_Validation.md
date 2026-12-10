AG-C197 — Authenticated Recovery-State Policy Validation and Strict Envelope-Version/Schema Enforcement

Project: LT Hub™ AgentGuard
Research classification: Local cryptographic and recovery-state validation experiment
Status: Testing completed; report preparation completed; GitHub save pending
Test environment: Google Colab / local Python simulation
Cryptographic mechanism: Ed25519
Final corrected assertion result: 74/74
Final audit: 6/6
Failures in corrected test suite: 0

---

1. Research Objective

AG-C197 investigates whether a recovery-state envelope that has a valid cryptographic signature can nevertheless be rejected when its contents violate recovery policy, schema requirements, version constraints or consistency rules.

The research examines the distinction between:

- Authentication: whether the envelope's serialized contents verify against the configured Ed25519 verification key.
- Structural validation: whether the envelope contains the required fields and uses the expected data types.
- Policy validation: whether the recovery state satisfies the configured recovery constraints.
- Restoration safety: whether rejected recovery attempts leave the active in-memory state unchanged.

The central research question is:

«Does successful cryptographic authentication improperly authorize recovery-state restoration, or does the restoration process independently enforce schema and recovery-policy requirements?»

2. Threat Model

The experiment considers recovery envelopes that may contain:

- Unsupported envelope versions.
- Missing or additional fields.
- Invalid data types.
- Invalid recovery thresholds.
- Duplicate authority keys.
- Duplicate replay-prevention nonces.
- Negative or inconsistent generation values.
- Unsupported schema versions.
- Authenticated but policy-invalid recovery states.

The experiment also evaluates whether invalid restoration attempts modify the active recovery state.

This is a bounded local simulation. It does not establish resistance to every possible attacker, compromised signing authority or production recovery environment.

3. Environment and Cryptographic Configuration

Environment verification — Cell 1

The user-provided environment output recorded:

- Python 3.13.18.
- Linux 6.6.159 x86_64.
- Cryptography library 51.0.0.
- Ed25519 key generation, signing and verification available.
- Public-key serialization available.
- JSON, SHA-256 and Base64 operations available.

Cell 1 environment verification passed separately and is not included in the 74-assertion total.

Baseline configuration — Cell 2

The experiment established:

- Five unique Ed25519 recovery authority key pairs.
- Recovery threshold: 3-of-5.
- Initial generation: 0.
- State schema version: 1.
- Initial used-nonce list: empty.
- A separate Ed25519 state-authentication key.
- A baseline envelope containing metadata and recovery state.

State-authentication verification-key fingerprint:

"826b20357a3f4e9bd213697b5bf4db0df9bb759005b46c0e33c750450e4c3206"

The baseline serialized envelope was 531 bytes, and its signature was 64 bytes.

The state-authentication key and recovery authority keys serve different purposes in this simulation.

4. Validation Design

The experiment implemented a layered validation sequence.

4.1 Envelope-version validation

The version validator requires the complete envelope and checks its metadata.

It accepts only the exact integer value "1".

The implementation uses an exact type check, preventing Boolean values from being accepted merely because Python treats Boolean values as a subclass of integers.

Tested rejection cases included:

- Unsupported version 2.
- Version 0.
- String ""1"".
- Missing version.
- Boolean and other non-integer representations through the validation logic.

4.2 Exact field validation

The envelope must contain the exact expected structure.

Root fields:

- "metadata"
- "state"

Metadata fields:

- "envelope_version"
- "algorithm"
- "generation"
- "state_schema_version"
- "verification_key_fingerprint"

State fields:

- "schema_version"
- "generation"
- "trusted_recovery_keys"
- "threshold"
- "used_nonces"

The validator rejects missing fields and unexpected additional fields at the tested levels.

4.3 Strict type validation

The experiment checks the expected types of:

- Generation values.
- Threshold values.
- Trusted recovery-key collections.
- Public-key byte representations and lengths.
- Nonce entries.
- Schema-version values.

Tested invalid representations included Boolean generation, string threshold, string key collection, invalid public-key length, non-string nonce and floating-point schema version.

4.4 Recovery-policy validation

The configured policy validator checks:

- Envelope version equals 1.
- Algorithm is Ed25519.
- Metadata schema version equals 1.
- State schema version equals 1.
- Generation is non-negative.
- Metadata and state generation values match.
- Exactly five trusted recovery keys are present.
- Trusted recovery keys are unique.
- Threshold equals 3.
- Each recovery key can be parsed as an Ed25519 public key.
- Nonces are unique.
- Verification-key fingerprint has the expected 64-character hexadecimal representation.

The experiment therefore tests a fixed 3-of-5 configuration rather than a general configurable threshold policy.

Parsing a public key does not independently establish the identity, provenance or authority of the person or system associated with that key.

5. Test Results

All results below are based on the outputs supplied from the user's Google Colab execution.

Cell| Test area| Result
2| Baseline and fixtures| 9/9
3| Envelope-version enforcement| 6/6
4| Required and prohibited fields| 6/6
5| Strict data-type validation| 7/7
6| Recovery-policy constraints| 7/7
7| Authenticated but policy-invalid state| 4/4
8| Generation and schema consistency| 5/5
9| Invalid-state restoration rejection| 4/4
10| Failure atomicity across rejected restorations| 16/16
11R| Corrected negative test matrix and valid-state control| 10/10
Total| Corrected test suite| 74/74

5.1 Authenticated but policy-invalid state — Cell 7

The experiment modified a copy of the baseline recovery state by changing its threshold from 3 to 4.

The modified envelope was serialized and signed using the configured state-authentication signing key.

The resulting signature verified successfully.

However, the recovery-policy validator rejected the modified state.

The original baseline policy and signature remained valid.

Finding: A valid signature did not override recovery-policy rejection.

This test demonstrates separation between authentication and policy validation. It does not simulate compromise of the state-authentication signing key.

5.2 Generation and schema consistency — Cell 8

The experiment tested:

- Metadata/state generation mismatch.
- Metadata/state schema mismatch.
- Unsupported state schema.
- Consistent generation values.
- Consistent supported schema values.

The tested inconsistent or unsupported cases were rejected, while the consistent supported cases were accepted.

Generation consistency does not establish freshness. A previously valid signed envelope may still be replayed if no independently protected monotonic reference is available.

5.3 Invalid-state restoration rejection — Cell 9

The restoration function performed signature verification before recovery-policy validation.

The policy-invalid envelope had a valid signature, but restoration returned rejection.

The active live state remained unchanged and continued to match the original baseline.

Result: 4/4 assertions passed.

5.4 Failure atomicity — Cell 10

Five independently signed invalid recovery envelopes were tested:

1. Invalid threshold.
2. Negative generation.
3. Unsupported schema.
4. Duplicate nonce.
5. Metadata/state generation mismatch.

Each envelope had a valid signature.

Each restoration attempt was rejected.

The live recovery state remained unchanged after every attempt.

The final live state matched the original baseline.

Result: 16/16 assertions passed.

This is evidence of failure atomicity for the tested in-memory restoration scenarios, not proof of transactional guarantees across processes, storage systems or distributed environments.

6. Original Cell 11 Failure and Corrected Retest

6.1 Original execution

The initial negative test matrix produced:

9/10 assertions passed.

The valid baseline was unexpectedly rejected. The four invalid cases were rejected as expected.

The failure was not silently discarded.

6.2 Diagnostic investigation

The diagnostic output showed:

- Envelope root keys were correct.
- Baseline metadata contained envelope version 1.
- Metadata and state generations both equalled 0.
- Metadata and state schema versions both equalled 1.
- Five recovery authority keys were present.
- Threshold was 3.
- The baseline nonce list was empty.

Individual validator results:

Validator| Result
Version| False
Fields| True
Types| True
Policy| True

Source inspection established that "AG197_validate_envelope_version()" expects the complete envelope.

The original Cell 11 passed only the metadata dictionary.

The diagnostic confirmed:

- Metadata-only input: rejected.
- Complete-envelope input: accepted.

6.3 Corrected execution — Cell 11R

The corrected test changed the validator call to pass the complete candidate envelope.

The test cases remained unchanged.

Corrected results:

Case| Expected| Actual
Valid baseline| Accept| Accepted
Unsupported envelope version| Reject| Rejected
Missing state field| Reject| Rejected
Boolean generation| Reject| Rejected
Invalid threshold| Reject| Rejected

Corrected result: 10/10 assertions passed.

The underlying validator implementation was not changed. The defect was in the test harness's input argument.

The original 9/10 result remains part of the research history and is excluded from the corrected 74/74 assertion total.

7. Final Audit — Cell 12

The final audit independently accounted for the corrected test results.

Audit item| Result
Total corrected assertions| 74/74
Failures| 0
All corrected cells passed| True
Baseline signature valid| True
Live state matches original baseline| True
Final audit checks| 6/6

Final output: "AG-C197 FINAL AUDIT: PASS"

Cell 1 environment verification passed separately.

Cell 12 is an accounting and consistency audit. Its six checks are not additional implementation assertions and are not added to the 74/74 total.

8. Evidence Classification

[V] Verified observations

Within the supplied local test outputs:

- The baseline envelope was authenticated successfully.
- The configured validators rejected the tested invalid versions, fields, types and policy conditions.
- A correctly signed but policy-invalid recovery state was rejected.
- Metadata/state generation and schema inconsistencies were detected.
- Five independently signed invalid restoration scenarios were rejected.
- The active in-memory state remained unchanged across those five rejected scenarios.
- The corrected negative test matrix accepted the valid baseline and rejected the four invalid cases.
- The final corrected assertion total was 74/74.
- The final audit passed 6/6.

[I] Interpretation

The results support a layered recovery-validation design in which cryptographic authentication is necessary but insufficient for recovery-state acceptance.

A recovery system should independently evaluate:

1. Envelope authenticity.
2. Envelope structure.
3. Data types.
4. Schema compatibility.
5. Recovery-policy constraints.
6. Generation consistency.
7. Restoration failure atomicity.

The experiment provides evidence for these behaviours in its local implementation and test fixtures.

It does not establish that all possible malformed or adversarial inputs are safely handled.

[H] Further research hypotheses

Future experiments should investigate whether:

- An attacker can substitute or weaken the policy configuration used during validation.
- The verification-key trust anchor can be replaced or downgraded.
- Previously valid signed states can be replayed against a protected generation reference.
- Rollback protection can survive restoration of both the recovery state and its associated local reference.
- Policy validation can be enforced independently of the component requesting recovery.

These remain research questions, not established findings.

9. Limitations and Scope

AG-C197 is a local Python/Google Colab simulation.

It does not demonstrate:

- Hardware Security Module protection.
- External or independently controlled signing-key custody.
- Secure verification-key distribution.
- Independent human identity or authority verification.
- Durable database persistence.
- Actual process restart or crash-consistency guarantees.
- A protected monotonic generation counter.
- Resistance to rollback when both state and trusted reference are rolled back together.
- Distributed replay protection.
- Concurrency safety.
- Production agent deployment.
- External payment or financial execution integration.
- End-to-end enforcement by an independent production policy engine.

The configured verification-key fingerprint is checked for its expected representation, but this experiment does not independently prove that the fingerprint or associated trust anchor was obtained through a secure external process.

The fixed 3-of-5 threshold and five-key configuration also limit generalization to other recovery policies.

10. Research Conclusion

AG-C197 provides local experimental evidence that a correctly authenticated recovery envelope can still be rejected when its contents violate strict schema or recovery-policy requirements.

The experiment also demonstrates that the tested rejected restoration attempts leave the active in-memory recovery state unchanged.

The corrected negative test matrix confirms that the supported baseline remains acceptable while the selected invalid cases are rejected.

The final corrected result is 74/74 assertions passed, with zero failures and a 6/6 final audit.

The original Cell 11 test-harness error and its corrected retest are preserved as part of the research record.

The results support the principle:

Authentication must not be treated as authorization to restore recovery state.

AG-C197 strengthens the local AgentGuard recovery-validation evidence base, but it does not establish production-grade security or rollback resistance.

11. Next Research Milestone

AG-C198 — Recovery-State Policy Binding, Trust-Anchor Integrity and Rollback Resistance Analysis

Proposed research areas:

1. Policy-configuration integrity and substitution resistance.
2. Verification-key trust-anchor binding.
3. Recovery-state replay and rollback scenarios.
4. Independent generation-reference protection.
5. Rejection atomicity when policy or trust configuration is invalid.

AG-C198 is proposed as the next research milestone. It has not been executed or validated by this report.

---

LT Hub™ AgentGuard

Evidence before claims. Human oversight before consequential action.

Report status: Prepared for repository review.
Target location: "docs/AG-C197_Authenticated_Recovery_State_Policy_Validation.md"
Suggested commit message: "Add AG-C197 authenticated recovery state policy validation report"
GitHub status: Save and commit not yet confirmed.