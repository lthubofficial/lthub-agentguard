AG-C142 — Guardian Authority Compromise, Threshold Integrity and Emergency Guardian Replacement

Project: LT Hub™ AgentGuard
Research area: AI Agent Security — Human Authority and Trust Recovery
Test ID: AG-C142
Evidence status: Local simulation results observed
Final result: 26/26 checks passed, 0 failures

1. Objective

Evaluate whether the simulated AgentGuard trust architecture can:

1. Prevent one compromised guardian from authorizing root replacement.
2. Demonstrate the consequences of two compromised guardians meeting a 2-of-3 threshold.
3. Detect unauthorized guardian configuration modification.
4. Fail closed when guardian registry integrity is broken.
5. Replace a compromised guardian configuration through an independent simulated 3-of-4 governance threshold.
6. Reject compromised guardians after authorized replacement.
7. Restore root authority using the replacement guardian configuration.

2. Implementation

The test used Python and Ed25519 cryptographic signatures.

The simulation included:

- A root authority.
- Three guardian identities with a 2-of-3 recovery threshold.
- A separate simulated governance authority with four identities and a 3-of-4 replacement threshold.
- Guardian configuration integrity checking.
- Guardian and governance event replay prevention.
- Generation and application-binding checks.
- Emergency guardian replacement and subsequent root recovery.

The authorities were represented by separate Python objects, but remained within the same local process.

3. Observed results [V]

Final execution: 26 checks, 26 passed, 0 failed.

A. Guardian compromise and threshold takeover

- One compromised guardian could not authorize root replacement.
- Two compromised guardians satisfied the simulated 2-of-3 threshold.
- An attacker-controlled root subsequently authenticated a legitimate test statement.
- The original root was revoked.

Security finding: The simulated threshold design does not protect against compromise of the required number of guardian credentials.

The takeover is a reproduced attack, not a defensive success.

B. Guardian configuration integrity

- Unauthorized guardian configuration modification was detected.
- Guardian recovery failed closed when registry integrity was broken.
- The stored integrity reference remained unchanged.

C. Independent governance replacement

- Two governance signatures could not satisfy the 3-of-4 threshold.
- Unknown and duplicate governance identities were rejected.
- Tampered, replayed, incorrectly bound and lower-generation governance events were rejected.
- A valid independent 3-of-4 governance event successfully replaced the guardian configuration.
- The replacement configuration matched its integrity reference.
- Guardian generation advanced.

D. Emergency recovery after replacement

- Old compromised guardians could not authorize recovery after replacement.
- The new guardian threshold successfully authorized emergency root recovery.
- The recovered root became active.
- The attacker-controlled root was revoked.
- The new recovered root authenticated a legitimate test statement.

4. Evidence assessment

[V] Observed: All 26 Boolean test results were "True". The final summary was generated from the original in-memory "results" variable and reported 26 passed and zero failed.

[I] Interpretation: The simulation demonstrates the consequences of guardian threshold compromise and the tested recovery behaviour after an independently authorized guardian replacement.

[H] Hypothesis: A production architecture with independently protected governance credentials, durable integrity anchors and externally enforced recovery controls may improve resilience against guardian compromise. This remains untested.

5. Evidence limitations

This was a local Python Ed25519 simulation only.

- Guardian and governance authorities were simulated objects.
- Keys and integrity references were held in memory.
- The integrity reference was not protected by an external trust anchor.
- No production HSM or external key custody was tested.
- No durable database or rollback-resistant storage was tested.
- No remote authority service was tested.
- No production identity infrastructure or payment integration was tested.
- The simulation does not establish resistance to compromise of the application or governance authority.

The simulated 3-of-4 governance process must not be described as independently secured in a production environment.

6. Conclusion

AG-C142 completed with 26/26 checks passed and zero failures.

The test reproduced a root takeover when two of three guardian credentials were compromised. It also demonstrated that the simulated independent 3-of-4 governance process could replace the compromised guardian configuration and that the replacement guardians could subsequently authorize root recovery.

The findings support further research into guardian threshold integrity, governance authority separation and emergency trust re-establishment.

Research principle: Evidence before claims. Human oversight before consequential action.

LT Hub™ AgentGuard — Human Authority is a Security Boundary.