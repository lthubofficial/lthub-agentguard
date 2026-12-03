LT Hub™ AgentGuard — AG-C141

Root Recovery Authority Compromise, Root-of-Trust Replacement and Emergency Trust Re-establishment

Test ID: AG-C141
Project: LT Hub™ AgentGuard
Research area: AI Agent Security — Root-of-Trust Integrity and Emergency Recovery
Cryptographic mechanism: Ed25519
Recovery model: Simulated 2-of-3 independent guardian authorization
Execution environment: Google Colab / local Python simulation
Final corrected result: 21/21 checks passed, 0 failures

---

1. Research objective

AG-C141 investigates the consequences of compromising the root recovery authority and examines whether a separately configured guardian authorization mechanism can establish a replacement root of trust without relying on the compromised root.

The experiment examines:

- Unauthorized root replacement using a compromised root private key.
- Attacker-controlled root authentication after takeover.
- Independent guardian authorization.
- A simulated 2-of-3 recovery threshold.
- Rejection of invalid, duplicated, tampered and replayed recovery events.
- Replacement-root activation and rejection of compromised credentials.

2. Execution history

Initial execution: The first execution stopped after the initial baseline check because the test code passed an Ed25519 private-key object into a fingerprint function that required public-key bytes.

This was a test-code type error, not a security-test failure. No complete initial test result was produced.

Corrective action: The fingerprint inputs in the root-event and guardian-event creation functions were corrected to use the corresponding public-key bytes.

Corrected execution: 21 checks completed successfully.

3. Corrected test results

Test area| Checks| Result
Baseline and root compromise| 5| 5/5
Invalid guardian recovery attempts| 10| 10/10
Independent threshold recovery| 6| 6/6
Total| 21| 21/21

Observed result: 21 PASS, 0 FAIL.

4. Key findings

4.1 Root compromise reproduced

The simulation deliberately exposed the original root private key.

The compromised key successfully signed an unauthorized root-replacement event. The application accepted the replacement and subsequently accepted a statement authenticated by the attacker-controlled root.

Evidence classification: [V] Attack reproduced within the local simulation.

This is not a defensive success. It demonstrates that an authority relying on a compromised root credential can accept an attacker-authorized replacement.

4.2 Guardian trust remained separate during the simulated takeover

The root takeover did not change the guardian public keys configured in the application.

Evidence classification: [V] The configured guardian-key fingerprints remained unchanged during the tested operation.

This does not establish that guardian configuration is protected against application compromise or unauthorized modification.

4.3 Invalid recovery attempts were rejected

The simulation rejected:

- A recovery event with only one guardian signature.
- An unknown guardian identity.
- Duplicate guardian identities.
- A tampered recovery event.
- An event intended for another application.
- An event bound to the wrong current root.
- A lower recovery generation.
- A malformed replacement public key.
- A signature produced by the wrong guardian key.
- An attempt to use a guardian key as the active root.

Evidence classification: [V] These rejection behaviours were observed in the corrected local execution.

4.4 Independent guardian recovery succeeded

Two valid guardian signatures authorized the emergency recovery event.

The application accepted the replacement root, recorded the attacker-controlled root as revoked, rejected replay of the consumed recovery event and accepted a legitimate statement signed by the replacement root.

Evidence classification: [V] The tested recovery sequence completed successfully.

5. Evidence assessment

[V] Verified within the test scope

- Ed25519 signatures were generated and verified.
- The compromised-root takeover was reproduced.
- The simulated guardian threshold rejected insufficient authorization.
- Invalid guardian identities and signatures were rejected.
- A valid two-guardian recovery event was accepted.
- The previous root credentials were rejected after replacement.
- The consumed recovery event was rejected on replay within the application instance.

[I] Interpretation

A separately configured guardian authorization mechanism can provide a recovery path in this simulated model when the ordinary root authority is compromised.

The result supports further investigation into independent recovery governance and protected trust configuration.

[H] Hypothesis requiring further testing

A guardian configuration protected by independent custody, durable integrity controls and rollback-resistant state may offer stronger recovery guarantees than a recovery mechanism controlled by the same compromised root.

AG-C141 does not establish that hypothesis.

6. Limitations and security boundaries

This experiment has important limitations:

1. Root, application and guardian objects operated in the same Python process.
2. Guardian private keys were generated and held in local memory.
3. Guardian public keys were separately configured but not protected by an external trust-management system.
4. The 2-of-3 mechanism is a simulated collection of individual Ed25519 signatures with threshold counting; it is not a dedicated cryptographic threshold-signature protocol.
5. Replay protection uses in-memory event tracking.
6. Durable guardian configuration, secure persistence and rollback resistance were not tested.
7. Compromise of the application or guardian trust configuration was not tested.
8. No HSM, external key vault, remote authority, production identity system or payment integration was used.
9. The experiment does not demonstrate protection against compromise of two or more guardian credentials.

7. Conclusion

AG-C141 completed with 21/21 checks passed and zero failures in the corrected local simulation.

The experiment reproduced unauthorized root replacement through a compromised root private key. It then demonstrated that a separately configured 2-of-3 guardian authorization mechanism could authorize emergency replacement of the attacker-controlled root within the simulated application.

The central research observation is that recovery from root compromise requires a trust mechanism that does not depend on the compromised root itself.

However, the guardian trust configuration becomes a critical security boundary. Its independent protection, persistence, governance and recovery must be investigated before stronger security claims can be made.

Research principle: Evidence before claims. Human oversight before consequential action.

LT Hub™ AgentGuard — Human Authority is a Security Boundary.

8. Next research milestone

AG-C142 — Guardian Authority Compromise, Threshold Integrity and Emergency Guardian Replacement.

Proposed investigation:

- Compromise of one guardian credential.
- Compromise of two guardian credentials.
- Unauthorized modification of guardian public-key configuration.
- Guardian revocation and replacement.
- Threshold integrity during emergency recovery.
- Recovery when the original guardian configuration can no longer be trusted.

The next milestone should investigate whether the simulated recovery system remains trustworthy when its own guardian authority becomes the target.