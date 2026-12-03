LT Hub™ AgentGuard — AG-C139

Revocation Authority Key Compromise, Recovery and Trust Re-establishment

Test ID: AG-C139
Initial execution: 19/20 checks passed; 1 failed
Corrected execution: 20/20 checks passed; 0 failed
Evidence classification: Local Python simulation

1. Objective

Investigate the consequences of compromising an independent registry-anchor authority, including whether an attacker could authorize an older registry snapshot and whether an independent recovery authority could establish a replacement trust anchor.

2. Implementation

The simulation used:

- Ed25519 registry signatures.
- An independent Ed25519 anchor authority.
- A separate Ed25519 recovery authority.
- Generation-number and snapshot-hash binding.
- Authenticated anchor replacement events.
- Simulated application restart and recovery.

The authorities were represented by separate Python objects in the same process.

3. Initial execution

Observed result: 19 PASS, 1 FAIL.

The failed check attempted to reproduce rollback using an application instance that had already accepted generation 2.

The application's in-memory high-water mark therefore rejected generation 1.

This was a test-fixture issue: the application retained generation history, so the intended scenario of recovery without preserved high-water protection had not been tested.

The initial result is retained rather than discarded.

4. Corrected execution

A fresh application instance was created with the compromised anchor public key but without previous generation history.

The corrected check attempted to validate the older generation-1 registry using a valid signature created with the compromised anchor private key.

Observed result: The older registry was accepted.

The complete corrected execution produced:

- Total checks: 20
- PASS: 20
- FAIL: 0

5. Key observed findings [V]

Attack reproduction

- The compromised anchor private key generated a valid signature for an older registry snapshot.
- The fresh application accepted the rollback when it lacked preserved generation history.

Recovery behaviour

- The independent recovery authority signed an anchor-replacement event.
- The application accepted the authorized replacement.
- The replacement anchor validated the current registry.
- The old compromised anchor was rejected after replacement.
- Tampered, replayed, untrusted, malformed and incorrectly bound recovery events were rejected.
- Invalid replacement-anchor signatures failed closed.

6. Evidence assessment

[V] The corrected local simulation reproduced rollback acceptance when the compromised anchor authority was trusted by a fresh application instance without preserved high-water protection.

[V] The simulated independent recovery workflow replaced the compromised anchor and rejected subsequent use of the old anchor.

[I] An in-memory generation counter is insufficient to protect against rollback when its history can be lost during restart or recovery.

[I] Independent recovery authorization can provide a useful trust-re-establishment mechanism, provided its own credentials and state are protected independently.

[H] A production architecture using independently protected recovery credentials, durable rollback-resistant state and externally verifiable recovery records may reduce this risk. This requires further implementation and testing.

7. Limitations

- Private-key compromise was simulated by exposing an in-memory private key.
- Registry, anchor and recovery authorities were separate objects in one process.
- No hardware security module or external key vault was used.
- No independent machine or remote recovery service was used.
- No durable recovery log or rollback-resistant database was tested.
- Simulated restart does not demonstrate production persistence.
- The corrected rollback scenario demonstrates a weakness under the tested conditions, not a universal vulnerability in all registry systems.

8. Conclusion

AG-C139 completed with 20/20 checks passed in the corrected execution.

The research reproduced a registry rollback scenario made possible by a compromised anchor key when the application lacked preserved generation history. It also demonstrated a simulated independent recovery process that replaced the compromised anchor and rejected subsequent use of the old key.

The initial 19/20 result and its test-fixture explanation are retained as part of the evidence history.

Research conclusion: Recovery authority protection and durable rollback-resistant state are critical areas for further investigation.

LT Hub™ AgentGuard

Evidence before claims. Human oversight before consequential action.