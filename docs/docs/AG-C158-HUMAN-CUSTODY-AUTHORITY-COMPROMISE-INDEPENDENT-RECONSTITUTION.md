AG-C158 — Human-Custody Authority Compromise and Independent Human Reconstitution

Project: LT Hub™ AgentGuard
Test ID: AG-C158
Final result: 92/92 checks passed
Failures: 0
Final generation: 33
Cryptography: Ed25519
Execution: Local Python simulation

1. Objective

Test whether compromise of the Human-Custody recovery authority can cascade through the normal trust hierarchy, and whether a separately configured Human Reconstitution Authority can replace the compromised recovery authority and restore the clean trust hierarchy.

2. Initial trust configuration

The test initialized and verified the following trusted public-key counts:

Authority| Credentials
Eternal| 49
Primordial| 45
Transcendent| 41
Sovereign| 37
Apex| 33
Ultimate| 29
Genesis| 25
Origin| 21
Foundation| 17
Safeguard| 13
Emergency| 11
Offline| 9
Bootstrap| 7
Constitution| 5
Guardians| 3
Root| 1
HumanCustody| 53
HumanReconstitution| 57

Initial generation was zero.

Result: 19/19 passed.

3. Human-Custody authority compromise

The simulation modelled compromise of 27 trusted Human-Custody credentials, meeting the configured 27-of-53 threshold.

The compromised authority replaced Eternal with attacker-controlled credentials. The attacker then cascaded through the normal hierarchy, replacing each downstream authority through Root.

The simulated takeover reached generation 16.

Result: 20/20 passed.

Finding [V]: Within this local simulation, compromise of the configured Human-Custody threshold enabled complete downstream trust takeover.

4. Independent Human Reconstitution

A separately configured Human Reconstitution Authority used a 29-of-57 threshold.

It replaced the compromised Human-Custody credentials with a replacement keyset.

The test verified:

- The reconstitution authority had 57 credentials.
- It was configured outside the normal authority hierarchy.
- Its recovery event replaced Human-Custody.
- Replacement credentials became trusted.
- Compromised credentials were no longer trusted.
- Generation advanced from 16 to 17.
- Replay of the recovery event was rejected.
- Reconstitution credentials remained unchanged.

Result: 8/8 passed.

Finding [V]: The simulated independent reconstitution authority successfully replaced the compromised Human-Custody authority.

5. Full trust hierarchy restoration

The replacement Human-Custody authority restored the original clean Eternal credentials.

The clean hierarchy was then restored from Eternal through Root.

All 16 normal authorities matched their original clean trusted configurations. The replacement Human-Custody credentials remained trusted, and the Human Reconstitution credentials remained unchanged.

Final generation reached 33.

Result: 35/35 passed.

6. Fail-closed validation

The application rejected all ten tested invalid conditions:

1. Old compromised Human-Custody credentials.
2. Tampered human reconstitution event.
3. Event for the wrong application.
4. Stale generation.
5. Duplicate signer identity.
6. Insufficient 28-of-57 threshold.
7. Invalid Ed25519 signature.
8. Missing nonce.
9. Wrong recovery action.
10. Unknown authority target.

Result: 10/10 passed.

7. Execution and correction history

The first full execution stopped during fail-closed validation because the test fixture referenced "clean["HumanCustody"]", which did not exist in the normal authority keyset dictionary.

This produced a "KeyError". It was a test-fixture coding error, not a demonstrated security failure.

The fixture was corrected to use an existing normal authority public key when modifying the signed event. The entire cell was rerun from the beginning.

The corrected execution completed with 92/92 checks passed and zero failures.

The interrupted execution must remain part of the research history and must not be represented as a completed successful run.

8. Evidence assessment

[V] Observed within the test scope

- Compromise of 27-of-53 Human-Custody credentials enabled the simulated hierarchy takeover.
- The takeover reached Root at generation 16.
- The 29-of-57 Human Reconstitution threshold replaced the compromised Human-Custody authority.
- The recovery event replay was rejected.
- The clean trust hierarchy was restored through Root.
- All ten fail-closed cases were rejected.
- Final generation was 33.

[I] Interpretation

Separating emergency reconstitution authority from the ordinary recovery authority can provide an additional recovery boundary in the model. However, the separation is meaningful in production only if credentials, custody, governance, storage and operations are independently protected.

[H] Further research

A genuinely independent human reconstitution process may reduce correlated compromise risk. Its real-world effectiveness would require testing independent identity verification, credential custody, governance approval and recovery operations.

9. Limitations

This test is a local Python Ed25519 simulation.

Authority objects and private keys remain in the same process and memory environment. The Human Reconstitution Authority is separately modelled but is not demonstrated to be genuinely offline, physically independent or externally protected.

The results do not establish:

- Hardware security module or production key-vault protection.
- Independent human identity verification.
- Geographically or organizationally independent custody.
- Durable rollback-resistant storage.
- Independent remote services.
- Production governance assurance.
- Protection of a deployed AI agent, payment system or financial transaction.

No production security claim should be inferred from these results.

10. Final results

Phase| Passed| Failed
Initial Trust Configuration| 19| 0
Human-Custody Authority Compromise| 20| 0
Independent Human Reconstitution| 8| 0
Full Trust Hierarchy Restoration| 35| 0
Fail-Closed Validation| 10| 0
Total| 92| 0

Final generation: 33
Result: ALL CHECKS PASSED

LT Hub™ AgentGuard principle:
Evidence before claims. Human oversight before consequential action.

Research conclusion: AG-C158 demonstrates a complete simulated compromise of the Human-Custody authority, independent replacement through Human Reconstitution, and restoration of the clean trust hierarchy. Production assurance remains unestablished.