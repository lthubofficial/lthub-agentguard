AG-C192R — Cell 9 Execution Consistency Retest

Project: LT Hub™ AgentGuard
Test classification: Controlled follow-up retest
Cryptographic mechanism: Ed25519
Execution environment: Local Python simulation
Threshold configuration: 3-of-5 trusted authorities
Report status: Prepared for review; GitHub save not yet confirmed

---

1. Objective

AG-C192R was conducted to investigate an execution-consistency anomaly observed in Cell 9 of the original AG-C192 notebook.

The specific objective was to determine whether a single controlled recovery-key rotation could:

1. Validate a correctly signed rotation event.
2. Execute exactly once.
3. Install the intended replacement public keys.
4. Increment the generation exactly once.
5. Record the expected nonce exactly once.
6. Preserve consistency between the immediate execution snapshot and subsequent live application state.

This retest was conducted in a fresh Colab notebook and runtime.

Important distinction: AG-C192R is a separate follow-up investigation. It does not replace, overwrite, or retrospectively repair the original AG-C192 evidence.

2. Original AG-C192 evidence and anomaly

The original AG-C192 notebook tested recovery rotation threshold enforcement and signer independence.

2.1 Verified original test results

Cells 1–8 recorded 68/68 checks passing.

The original test configuration included:

- Five trusted authorities.
- A three-signature approval threshold.
- Ed25519 signatures.
- Rejection of below-threshold signature sets.
- Acceptance of valid three-, four-, and five-signer events.
- Rejection of duplicate signer identities.
- Rejection of invalid signatures.
- Rejection of untrusted signer impersonation.
- Rejection of invalid signer indexes and Boolean signer indexes.
- State-preservation checks for rejected events.

2.2 Original Cell 9 anomaly

The intended final valid rotation encountered several execution problems:

- The first attempt referenced undefined "AUTHORITY_ID" and "ROTATION_ACTION" names.
- The second attempt supplied raw byte values where JSON-compatible Base64 strings were required.
- A later attempt reached "app.apply_rotation(final_event)", but an undefined "record" variable caused an exception before the expected assertions completed.
- Subsequent diagnostics showed generation and nonce changes, but the installed trusted-key fingerprints did not match the intended replacement-key set.
- Source inspection showed the application commit sequence assigning replacement keys, incrementing generation, and recording the nonce.

The observed results were inconsistent with the expected final assertions.

Original AG-C192 Cell 9 classification: INCONCLUSIVE / NOT CLEAN.

The cause of the anomaly was not established. No root cause is claimed in this report.

The original notebook remains an independent investigation record and should be preserved unchanged.

3. AG-C192R controlled retest environment

A fresh notebook was created:

"AG-C192R_Cell9_Execution_Consistency_Retest"

Environment output:

- Python: 3.13.18
- Ed25519 library: available
- Base64: available
- JSON: available
- Hashing: SHA-256
- Fresh runtime initialisation: complete

The retest reproduced the original signing and rotation-application logic for the controlled execution path.

The application was initialised with five trusted initial public keys, threshold three, generation zero, and an empty nonce registry.

Code-equivalence qualification: The application logic was reproduced from the original notebook. No independent source-code hash or binary-equivalence verification was performed.

4. Key-generation evidence

4.1 Initial trusted keys

Five initial Ed25519 keypairs were generated.

All five public keys were 32 bytes, unique, and had unique SHA-256 fingerprints.

Key| Initial public-key fingerprint
0| "57dc8b0b19031ab435fb7354e1a29771297c2ba0bb7da21bf79c9790d5e47948"
1| "f40a14a2286f89841036f96ba70285443c003ea49f4b929f1fe3cf588269035a"
2| "e710341939ba34ae227752b61ed4ada6ce001abd817fe19f465850153eb52bd1"
3| "b2a79eed4940948a94dc0741574e2433997724a18ae154f9de982f5a876642f6"
4| "bfbe67f7bb86e67b57680bb1c193ec1b4439da56f341dff23e685d054edab3b7"

4.2 Replacement-key generation and repeated cell execution

The replacement-key generation cell was executed twice.

The first generated replacement set was:

Key| First replacement fingerprint
0| "8bf3982602905257367879f8991f81034230b4b2f96de8731515ead9baa5f451"
1| "563b118ea0851237c081adb1e76e6ce0b8cc22af7084eef1604f818012e73e9c"
2| "4a84cd613a0e9e78ed20d9a82d5cb70416f80c78e51df27b7d0ba035c1ca38cb"
3| "88faaac140778cae2e25656a871a1740c512a75e95da24a5640ac47b30fcf0a4"
4| "06e68d288c6781d3884cdc057645caec88b636f62de759c4054c484465a67333"

The second execution generated a new replacement set. This second set became the active set used in the controlled rotation.

Key| Active replacement fingerprint
0| "a8544187b32e82684400e1d445034ce5837e81687f5555998a93eb84a4cf8ea2"
1| "d8df98ae6963296d0f620696fd3b0023fe099fa9023b9766bbc04b8ca0b9b3d2"
2| "f42b8a39e1809740a675621a680814680a7d02e6f88fef9ebcd32c8589711944"
3| "9df64926693d80760144d6de4f1fdc205b19474cd2097a4fc6e3c246e2d35999"
4| "343f80725b85f5a3c3983bd83d3adc886f845f69c1a960e7d23eaaa2d7c7775c"

A subsequent diagnostic confirmed that the second set was active, contained five private/public keypairs, and differed from the initial trusted-key set.

Evidence-handling note: Both replacement sets are retained in this report to disclose the repeated cell execution. Only the second set was used for the controlled rotation event.

5. Application initialisation

The reproduced application was initialised successfully.

Observed state:

Property| Initial value
Trusted public keys| 5
Approval threshold| 3
Generation| 0
Used nonce count| 0
Initial state matches generated keys| True

Cell 5 reported "PASS".

The application logic included validation of:

- Event schema and required fields.
- Authority identity and requested action.
- Exact integer generation values.
- Nonce validity.
- Base64 replacement-key decoding.
- Public-key length and uniqueness.
- Signature envelope structure.
- Signer-index type and range.
- Distinct signer identities.
- Ed25519 signature validity.
- Approval threshold.

State mutation occurred after the validation path.

6. Controlled rotation-event construction

A single rotation event was constructed using:

- Authority: "LT_HUB_RECOVERY_AUTHORITY"
- Action: "ROTATE_RECOVERY_KEYS"
- Payload generation: 0
- Application generation: 0
- Nonce: "AG-C192R-ROTATION-001"
- Replacement public keys: five Base64-encoded active replacement keys
- Signers: indexes "[0, 1, 2]"
- Required threshold: 3

The event was signed using the corresponding initial trusted private keys.

The event payload SHA-256 hash was:

"c7c2c18ad46e4c0cac70f6f2e3520b2411df929572e754725b7f5419690b3ff7"

Cell 6 reported successful construction.

7. Independent pre-execution audit

Before executing the event, the retest checked:

Pre-execution assertion| Result
Payload unchanged| PASS
Payload hash unchanged| PASS
Application state unchanged| PASS
Replacement keys match generated active keys| PASS
Signer identities are distinct| PASS
Three Ed25519 signatures verify| PASS
Required threshold satisfied| PASS

The pre-execution audit reported "PASS".

This established that the event and application were in the expected state immediately before the controlled execution.

8. Single controlled execution

The execution cell performed a preflight check of:

- Generation zero.
- Original trusted keys.
- Empty nonce registry.
- Unchanged event bytes.
- Unchanged event hash.

The application method was then called once.

8.1 Immediate execution results

Observation| Result
Application returned| "True"
Execution exception| None
Pre-execution generation| 0
Post-execution generation| 1
Generation incremented exactly once| True
Pre-execution nonce count| 0
Post-execution nonce count| 1
Expected nonce recorded| True
Old trusted keys replaced| True
Expected replacement keys match installed keys| True

The five immediately captured post-execution fingerprints matched the active replacement-key set in Section 4.2.

The execution cell reported:

"CELL 8 EXECUTION CAPTURE COMPLETE"

9. Independent post-execution audit

Cell 9 performed eleven post-execution assertions.

#| Assertion| Result
1| Execution returned "True"| PASS
2| No execution exception| PASS
3| Generation advanced exactly once| PASS
4| Exactly one nonce recorded| PASS
5| Expected nonce recorded| PASS
6| All intended replacement keys installed| PASS
7| All five trusted keys unique| PASS
8| All old keys replaced| PASS
9| Live keys match immediate snapshot| PASS
10| Live generation matches immediate snapshot| PASS
11| Live nonce registry matches immediate snapshot| PASS

<text>Final post-execution audit:</text>

- Total checks: 11
- Passed: 11
- Failed: 0
- Audit result: "PASS"

AG-C192R post-execution audit: 11/11.

This is the numerical result for the post-execution audit only. It must not be presented as an overall 11/11 result for every notebook cell.

10. Findings and evidence classification

[V] Verified observations

Within the recorded local test execution:

1. The fresh runtime initialised successfully.
2. Five initial trusted Ed25519 public keys were generated and validated as unique.
3. The replacement-key generation cell executed twice; the second set became active.
4. The reproduced application initialised with five trusted keys, threshold three, generation zero, and no used nonces.
5. The constructed event contained three distinct signer identities and three valid Ed25519 signatures.
6. The pre-execution audit passed.
7. The application returned "True" on the single controlled rotation call.
8. No exception occurred during that call.
9. Generation advanced from zero to one.
10. The expected nonce was recorded once.
11. All five intended active replacement keys were installed.
12. The independent post-execution audit passed 11/11 assertions.

[I] Interpretation

The controlled test demonstrates that the reproduced rotation-application logic completed the tested valid rotation path consistently under the conditions of this fresh local runtime.

The specific execution-consistency anomaly observed in original AG-C192 Cell 9 was not reproduced in this controlled run.

This result increases confidence in the tested execution path, but does not establish that the original anomaly has been explained or eliminated.

[H] Unresolved hypothesis

Notebook execution order, repeated cell execution, variable reassignment, or runtime state may have contributed to the original anomaly.

However, none of these explanations has been established by the available evidence. They remain hypotheses, not findings.

11. Limitations

AG-C192R was a local Python simulation.

It does not establish:

- Hardware Security Module protection.
- External or independently controlled private-key custody.
- Durable database transaction guarantees.
- Distributed nonce or replay protection.
- Independent human identity verification.
- Separation of duties across real-world organisations.
- Remote authority enforcement.
- Payment-system or supplier-payment integration.
- Concurrency or race-condition safety.
- Crash recovery or process-restart durability.
- Production deployment readiness.
- Resistance to all possible attacks or implementation defects.

The test used an in-memory application state and a single controlled execution path. It was not a production security assessment.

12. Conclusion

AG-C192R completed its controlled execution-consistency retest with an 11/11 passing post-execution audit.

The application accepted the correctly signed three-of-five rotation event, installed the five intended replacement keys, advanced generation exactly once, and recorded the expected nonce exactly once.

The original AG-C192 Cell 9 anomaly was not reproduced.

Its cause remains undetermined. The original notebook and its anomalous evidence must remain preserved as a separate investigation record.

No claim of production readiness, complete recovery security, or universal execution consistency is made.

Evidence-first conclusion: The controlled valid rotation path passed the recorded local simulation. The original anomaly remains unexplained.

---

13. Evidence preservation and repository record

Suggested report filename:

"AG-C192R_Cell9_Execution_Consistency_Retest.md"

Repository destination:

"docs/AG-C192R_Cell9_Execution_Consistency_Retest.md"

Suggested Git commit message:

"Add AG-C192R execution consistency retest report"

Preservation instructions:

1. Keep the original AG-C192 notebook unchanged.
2. Keep the AG-C192R retest notebook as a separate artifact.
3. Save this report as a separate document under "docs/".
4. Do not replace the original AG-C192 Cell 9 anomaly with the AG-C192R result.
5. Record the repeated replacement-key generation cell execution and both generated key sets.
6. Treat the report as saved only after confirming the GitHub commit.

Final status: Retest evidence documented; repository save pending user confirmation.