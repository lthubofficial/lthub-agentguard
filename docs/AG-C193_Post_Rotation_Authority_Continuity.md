AG-C193 — Post-Rotation Authority Continuity and Old-Key Revocation Validation

Project: LT Hub™ AgentGuard
Report ID: AG-C193
Test date: 10 December 2026
Environment: Google Colab / Local Python simulation
Cryptographic algorithm: Ed25519
Authority configuration: Five trusted authorities, threshold 3-of-5
Status: Completed with documented fixture and audit corrections

---

1. Executive Summary

AG-C193 evaluates whether a recovery authority rotation preserves the ability of newly installed authorities to authorise subsequent rotations while preventing retired authorities from authorising changes.

The investigation also examines rejection behaviour for:

- Below-threshold signatures.
- Duplicate signer identities.
- Invalid or corrupted signatures.
- Previously recorded nonces.
- Stale generation values.
- Rejected-event state mutation.

The test sequence used a local Python Ed25519 simulation with five authority keypairs and a 3-of-5 signature threshold.

Final corrected audit: 7/7 checks passed, with zero failures.

The primary continuity application finished at generation 2, with five trusted public keys and one recorded successful continuity nonce.

The investigation also preserved two important test-process defects:

1. An initial continuity test used mismatched signer keys and failed before rotation execution.
2. An initial final audit compared snapshots belonging to different application instances and failed one assertion.

Both issues were documented and addressed through corrected tests. Neither original failure was deleted or reclassified as a successful initial execution.

2. Research Objective

The objective was to investigate four questions:

1. Can newly installed authorities authorise another recovery-key rotation?
2. Can retired authorities still authorise a subsequent rotation?
3. Does the application reject invalid approval configurations without mutating its state?
4. Does the application reject stale-generation events and previously recorded nonces?

The central security property under investigation is authority continuity following recovery-key replacement.

3. Test Environment

Observed environment:

- Python 3.13.18.
- "cryptography" 51.0.0.
- Ed25519 support available.
- JSON, Base64 and SHA-256 available.
- Fresh Google Colab runtime.

The implementation used:

- Five Ed25519 authority keypairs.
- Five replacement authority keypairs.
- A further continuity key set.
- Three distinct signatures as the minimum approval threshold.
- Application generation tracking.
- A used-nonce set.
- Application-state snapshots for non-mutation checks.

Canonical payload representation

The signing implementation used JSON serialization with:

- Sorted keys.
- Compact separators.
- UTF-8 encoding.
- "ensure_ascii=False".
- "allow_nan=False".

This describes the implementation's serialization approach. It does not establish universal or standards-compliant canonical JSON.

4. Authority Rotation Sequence

4.1 Initial authority set

Five initial Ed25519 authority keypairs were generated.

All five public keys were 32 bytes, unique, and had unique SHA-256 fingerprints.

4.2 First replacement authority set

Five replacement keypairs were generated.

The observed results confirmed:

- All five replacement public keys were unique.
- No replacement public key overlapped with the initial authority set.

4.3 Initial rotation — Cell 6

The initial application accepted a rotation authorised by initial signers "[0, 1, 2]".

Observed results:

Measurement| Result
Initial generation| 0
Final generation| 1
Trusted authorities| 5
Signers| 3
Application returned| True
Replacement keys installed| True
Nonce recorded| True

The initial application advanced exactly one generation.

A separate continuity application was subsequently initialised using the replacement public keys at generation 1.

5. Initial Continuity Test Failure — Cell 7

The first continuity test did not reach the rotation application.

The test generated a new continuity key set but attempted to sign using its private keys while the continuity application trusted the preceding replacement public keys.

Consequently, the independent signature-verification assertion failed.

Failure classification: Test-fixture signer-key mismatch.

Security interpretation: This was not evidence that the rotation application rejected a valid continuity rotation. The test supplied signatures that did not correspond to the application's trusted authority keys.

The original failure was preserved.

6. Corrected Continuity Test — Cell 7R

The corrected test used the private keys corresponding to the public keys actually trusted by the continuity application.

The corrected event was authorised by three distinct trusted signers.

Observed results:

Measurement| Result
Signer indexes| 0, 1, 2
Distinct signers| 3
Signatures independently verified| True
Starting generation| 1
Final generation| 2
Application returned| True
Next replacement keys installed| True
Expected nonce recorded| True

The successful event installed the third authority key set generated during the original Cell 7 attempt.

That third set became the active authority set for subsequent tests.

Finding: The corrected continuity application accepted a subsequent rotation authorised by its currently trusted authorities.

7. Retired Authority Rejection — Cell 8

The next test attempted to authorise a rotation using the original initial authority private keys.

The original signatures were cryptographically valid against their own original public keys.

However, those keys were no longer trusted by the continuity application.

Observed results:

Measurement| Result
Original signatures cryptographically valid| True
Original signer indexes| 0, 1, 2
Current trusted keys| Third continuity key set
Rotation rejected| True
Application state unchanged| True
Final generation| 2
Nonce count| 1

The application returned the generic rejection reason:

"Rotation validation failed"

Finding: The retired initial authorities could not authorise a rotation in the tested application state.

This is evidence of cryptographic authority replacement within the simulation. It does not prove the independent identity or physical control of any human authority.

8. Below-Threshold Rejection — Cell 9

Two scenarios were tested using the private keys corresponding to the currently trusted continuity authorities.

Signatures supplied| Rejected| State unchanged
1| Yes| Yes
2| Yes| Yes

Results:

- Total scenarios: 2.
- Rejected scenarios: 2.
- Non-mutation checks: 2.

Both events were rejected with:

"Rotation validation failed"

Finding: One or two signatures did not satisfy the configured 3-of-5 threshold.

9. Duplicate Signer Identity Rejection — Cell 10

Three duplicate-identity configurations were tested.

Signer indexes| Distinct identities| Rejected| State unchanged
"[0, 0, 0]"| 1| Yes| Yes
"[0, 1, 0]"| 2| Yes| Yes
"[0, 1, 1]"| 2| Yes| Yes

Results:

- Total scenarios: 3.
- Rejected scenarios: 3.
- Non-mutation checks: 3.

All three configurations were rejected.

Finding: Repeated signer identities were not accepted as independent approvals.

10. Invalid Signature Rejection — Cell 11

The application received three signature entries from three distinct signer identities.

One signature was deliberately corrupted.

The corrupted signature retained a 64-byte length and valid Base64 representation.

Observed results:

Measurement| Result
Distinct signer indexes| 3
Signatures supplied| 3
Corrupted signatures| 1
Corrupted signature length| 64 bytes
Event rejected| True
Application state unchanged| True

The application returned:

"Rotation validation failed"

Finding: A correctly structured but cryptographically corrupted signature did not satisfy the approval requirement.

11. Isolated Replay-Nonce Rejection — Cell 12

A separate application instance was created using the current continuity public keys.

The test deliberately seeded its replay ledger with:

"AG-C193-REPLAY-001"

An event was then constructed using:

- The matching current generation.
- The already recorded nonce.
- Three distinct trusted signer identities.

Observed results:

Measurement| Result
Event generation matches application| True
Nonce already recorded| True
Trusted signer indexes| 0, 1, 2
Event rejected| True
State unchanged| True
Rejection reason| "Nonce already used"

Finding: The application explicitly rejected an already recorded nonce while the event generation matched.

Replay protection qualification

This was a controlled seeded-ledger test.

It isolated nonce-reuse rejection from generation mismatch. It did not demonstrate replay of an event after its original successful execution.

The implementation checks generation before nonce reuse. Consequently, replaying an already accepted event may encounter a stale-generation rejection first.

This test does not establish persistent, distributed or restart-resistant replay protection.

12. Stale-Generation Rejection — Cell 13

The primary continuity application was at generation 2.

A new event was constructed with generation 1 and signed by three currently trusted continuity authorities.

Observed results:

Measurement| Result
Current generation| 2
Event generation| 1
Trusted signers supplied| 3
Event rejected| True
State unchanged| True
Rejection reason| "Generation mismatch"

Finding: An event carrying an outdated generation was rejected even though the test supplied three signatures from currently trusted authorities.

13. Initial Final Audit Failure — Cell 14

The first final integrity audit returned:

6/7 checks passed.

Six substantive application-state checks passed:

1. Generation remained 2.
2. Five trusted authorities remained installed.
3. Expected continuity keys remained installed.
4. Threshold remained 3.
5. Successful continuity nonce was recorded.
6. Rejected attempt nonces were not recorded.

The seventh assertion compared:

"final_snapshot == post_rotation_snapshot"

This was an invalid comparison because the snapshots represented different application instances and different stages of the rotation sequence.

The original "post_rotation_snapshot" belonged to the initial application after Cell 6.

The final snapshot belonged to "continuity_app" after Cell 7R.

The two snapshots were not expected to be equal.

Failure classification: Final audit fixture/design defect.

The assertion failure was preserved and not treated as evidence of an application-state integrity failure.

14. Corrected Final Integrity Audit — Cell 14R

The corrected audit removed the invalid cross-instance snapshot comparison.

It checked the final continuity application directly and verified that the isolated replay test used a separate application object.

Corrected audit results

Audit check| Result
Generation remains 2| PASS
Exactly five trusted authorities| PASS
Expected continuity keys installed| PASS
Threshold remains 3| PASS
Successful continuity nonce recorded| PASS
Rejected attempt nonces absent| PASS
Replay test used separate application| PASS

Final result: 7/7 checks passed.

- Failed checks: 0.
- Final generation: 2.
- Trusted authority count: 5.
- Threshold: 3.
- Recorded primary application nonces: 1.

The sole recorded nonce was:

"AG-C193-CONTINUITY-001"

The corrected audit verified the final application state. It did not retroactively prove that the primary application remained unchanged at the exact moment Cell 12 executed.

15. Final Trusted Authority Fingerprints

The following SHA-256 fingerprints were printed by the corrected final audit.

These identify the five public keys currently installed in the final continuity application.

Authority 0:
fe24769b65c328750baab1f50484c3f585050b02b149361227129df58f43bbef

Authority 1:
b39642183650b7917f4d73a42d3f3547a621b2e05724c6c729a46f580a2447ec

Authority 2:
820fbc1c76de3f6ee656f124b66872fea7d3c94ab9c335dbfc65e9ffe45f4551

Authority 3:
440969e39bd2946fe9dce6265249d40ab63f5ce28324c9d4dda5d30c0a09f856

Authority 4:
1b79e11bab0c2d4a81d3611c1a640e2dfd6a83c2f043628a4970d8451cef87f9

These fingerprints are test outputs, not independently attested identities or external key-custody records.

16. Consolidated Findings

Verified observations [V]

Within the tested local application:

1. An initial authority rotation succeeded.
2. A subsequent rotation authorised by the current continuity authorities succeeded.
3. Retired initial authorities were rejected.
4. Below-threshold signature configurations were rejected.
5. Duplicate signer identities were rejected.
6. A corrupted Ed25519 signature was rejected.
7. An already recorded nonce was rejected under a matching-generation test.
8. A stale-generation event was rejected.
9. The corrected final integrity audit passed 7/7 checks.

Interpretation [I]

The results support the following properties in the tested implementation:

- Post-rotation authority continuity.
- Replacement of previously trusted public keys.
- Rejection of retired authority signatures.
- Enforcement of distinct signer identities.
- Enforcement of the configured signature threshold.
- Rejection of invalid signatures.
- Non-mutation during the tested rejection scenarios.
- Generation and nonce validation.

These are implementation-level findings from controlled local tests.

Hypotheses and unverified claims [H]

The following remain unverified:

- Resistance to real-world private-key compromise.
- Independent human authorisation.
- Resistance to collusion among compromised authorities.
- Protection against concurrent rotation attempts.
- Durable replay protection across process restarts.
- Distributed consensus over authority state.
- External key custody or HSM enforcement.
- Production payment execution security.

17. Limitations

AG-C193 was executed as a local Python simulation.

It did not establish:

- Production deployment.
- Hardware Security Module integration.
- External or independent private-key custody.
- Durable database persistence.
- Distributed replay protection.
- Distributed concurrency safety.
- Independent human identity verification.
- Remote authority verification.
- Real payment-system integration.
- Real-world resistance to a compromised execution environment.

The application used in-memory state and locally generated cryptographic keys.

The observed results must not be interpreted as proof of production-grade AgentGuard security.

18. Research Integrity and Failure Preservation

The following issues were retained in the research record:

Test| Initial result| Correction
Cell 7| Signer-key mismatch; failed before application execution| Cell 7R used the matching trusted private keys
Cell 14| 6/7; invalid cross-instance snapshot comparison| Cell 14R performed a corrected 7/7 audit

The original failures remain part of the experimental history.

Corrected results do not erase initial defects or convert earlier executions into successful tests.

19. Conclusion

AG-C193 provides local simulation evidence that a recovery authority rotation can be followed by a second successful rotation using the newly trusted authority keys.

The tests also demonstrate rejection of retired authority signatures, insufficient approvals, duplicate signer identities, corrupted signatures, recorded nonces and stale-generation events.

The corrected final audit confirmed the expected final application state:

- Generation 2.
- Five trusted authorities.
- Three-of-five threshold.
- One recorded successful continuity nonce.
- Seven final audit checks passed.

The findings support further research into recovery authority continuity and authority replacement within LT Hub™ AgentGuard.

They do not establish production deployment readiness or real-world security guarantees.

---

Research project: LT Hub™ AgentGuard
Milestone: AG-C193
Report: Post-Rotation Authority Continuity and Old-Key Revocation Validation
Evidence classification: Local simulation observations, interpretations and explicitly identified unverified claims.

Guiding principle: Evidence before claims. Human oversight before consequential action.