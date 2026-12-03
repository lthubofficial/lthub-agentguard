AG-C150 — Origin Authority Compromise and Genesis Trust Reconstitution

Project: LT Hub™ AgentGuard
Test ID: AG-C150
Status: Completed — 43/43 checks passed
Final generation: 17
Cryptographic mechanism: Ed25519
Evidence classification: Local Python simulation

1. Objective

Evaluate whether compromise of the Origin Authority can enable an attacker to replace the downstream trust hierarchy, including the root authority.

Then evaluate whether a separately modelled Genesis Authority can replace the compromised Origin Authority and support restoration of the complete trust chain.

The central research question:

If the Origin Authority itself is compromised, can an independently modelled Genesis Authority restore the trust hierarchy?

2. Authority configuration

Authority| Trusted credentials| Recovery threshold
Genesis| 25| 13 of 25
Origin| 21| 11 of 21
Foundation| 17| 9 of 17
Safeguard| 13| 7 of 13
Emergency| 11| 6 of 11
Offline recovery| 9| 5 of 9
Bootstrap| 7| 4 of 7
Constitution| 5| 3 of 5
Guardians| 3| 2 of 3

The initial trust configuration contained 10 checks.

3. Execution results

A. Initial trust configuration

10/10 checks passed.

The simulation confirmed the expected trusted-key counts for all nine authority levels and an initial generation of zero.

B. Origin Authority compromise

9/9 checks passed.

The simulation reproduced the following compromise cascade:

1. Eleven compromised Origin credentials replaced Foundation.
2. Attacker-controlled Foundation replaced Safeguard.
3. Attacker-controlled Safeguard replaced Emergency.
4. Attacker-controlled Emergency replaced Offline Recovery.
5. Attacker-controlled Offline Recovery replaced Bootstrap.
6. Attacker-controlled Bootstrap replaced the Constitution.
7. Attacker-controlled Constitution replaced Guardians.
8. Attacker-controlled Guardians replaced the root.
9. The Origin compromise therefore reached an attacker-controlled root.

Finding: The simulated trust hierarchy was vulnerable to cascading authority compromise once the Origin threshold was controlled.

These PASS results indicate successful attack reproduction, not successful prevention.

C. Independent Genesis Authority recovery

5/5 checks passed.

The simulation confirmed:

- Independent 13-of-25 Genesis recovery was accepted.
- A replacement Origin Authority became trusted.
- Compromised Origin credentials were no longer trusted.
- Genesis recovery advanced the generation to nine.
- Replayed Genesis recovery was rejected.

Finding: The simulated Genesis Authority successfully replaced the compromised Origin Authority and rejected replay of the recovery event.

D. Full trust-chain restoration

10/10 checks passed.

The replacement Origin Authority restored the downstream hierarchy:

- Foundation
- Safeguard
- Emergency
- Offline Recovery
- Bootstrap
- Constitution
- Guardians
- Root

The replacement root became active, and the final generation reached 17.

Finding: Complete trust-chain restoration was demonstrated within the local simulation.

E. Fail-closed validation

9/9 checks passed.

The simulation rejected:

1. Original compromised Origin credentials.
2. A tampered Genesis recovery event.
3. Incorrect application binding.
4. A stale generation.
5. A duplicate Genesis signer.
6. An insufficient Genesis threshold.
7. An invalid Genesis signature.
8. A missing Genesis recovery nonce.
9. An incorrect Genesis recovery action.

Finding: The tested validation conditions rejected the specified invalid recovery attempts within the simulation.

4. Final results

Test area| Checks passed
Initial trust configuration| 10/10
Origin compromise| 9/9
Genesis recovery| 5/5
Trust-chain restoration| 10/10
Fail-closed validation| 9/9
Total| 43/43

Failed checks: 0
Final status: PASS
Final generation: 17

5. Evidence assessment

[V] Observed in the supplied execution output

- The Origin compromise cascade reached an attacker-controlled root.
- Genesis recovery replaced the compromised Origin Authority.
- The compromised Origin credentials were rejected after replacement.
- A replayed Genesis recovery event was rejected.
- The complete downstream trust hierarchy was restored.
- All nine specified fail-closed validation cases were rejected.
- All 43 reported checks passed.

[I] Interpretation

The simulation demonstrates a hierarchical trust-reconstitution model in which an authority above the Origin level can replace a compromised Origin Authority and support restoration of downstream authorities.

The result also illustrates a critical architectural dependency: the Genesis Authority becomes the ultimate recovery dependency in this model. Its compromise would require a further independent recovery mechanism.

[H] Further research hypothesis

A separately protected Genesis recovery mechanism, with independently controlled credentials and durable trust-state protection, may reduce the risk of permanent trust loss following Origin compromise. This requires additional testing and cannot be concluded from the present simulation.

6. Limitations and evidence boundary

This was a local Python Ed25519 simulation only.

- All authority objects and private keys existed in the same process.
- Genesis was separately modelled but was not externally protected or genuinely offline.
- No hardware security module (HSM) was tested.
- No external key custody or production key-management service was tested.
- No durable database or rollback-resistant storage was tested.
- No independent remote authority or production identity system was tested.
- No payment integration or real-world consequential action was tested.

The simulation does not establish production security, operational independence, or resistance to real-world compromise.

7. Conclusion

AG-C150 completed with 43/43 checks passed and zero failures.

The Origin Authority compromise reproduced a complete simulated takeover of the downstream trust hierarchy, including the root.

The independently modelled Genesis Authority successfully replaced the compromised Origin Authority, rejected replay, and supported restoration of all downstream trust levels.

The result establishes a useful local research demonstration of Genesis-level trust reconstitution. It does not establish that the Genesis Authority is independently secure or that the architecture is production-ready.

Research principle: Evidence before claims. Human oversight before consequential action.

LT Hub™ AgentGuard — Human Authority is a Security Boundary.