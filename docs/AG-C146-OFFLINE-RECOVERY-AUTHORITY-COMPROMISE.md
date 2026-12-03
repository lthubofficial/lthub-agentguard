AG-C146 — Offline Recovery Authority Key Compromise and Recovery

Project: LT Hub™ AgentGuard
Research principle: Evidence before claims. Human oversight before consequential action.
Final execution: 38/38 checks passed
Failed checks: 0
Final generation: 9

1. Objective

Investigate whether compromise of the offline recovery authority can enable an attacker to replace the bootstrap authority and subsequently take control of the constitutional, guardian and root authorities.

Evaluate whether a separately modelled emergency reconstitution authority can replace the compromised offline recovery authority and restore the trust chain.

2. Authority configuration

Authority| Threshold
Emergency reconstitution authority| 6 of 11
Offline recovery authority| 5 of 9
Bootstrap authority| 4 of 7
Constitutional authority| 3 of 5
Guardian authority| 2 of 3

3. Execution results

Phase| Passed
Initial trust configuration| 6/6
Offline recovery compromise| 10/10
Independent emergency recovery| 4/4
Trust-chain restoration| 10/10
Invalid authority rejection| 8/8
Total| 38/38

Final status: PASS
Failed checks: 0
Final generation: 9

4. Observed findings

4.1 Offline recovery authority compromise

[V] Five compromised offline recovery credentials satisfied the simulated 5-of-9 threshold.

[V] The attacker replaced the bootstrap authority.

[V] The attacker-controlled bootstrap replaced the constitutional authority.

[V] The attacker-controlled constitution replaced the guardian authority.

[V] The attacker-controlled guardians authorized root replacement.

[V] The simulated compromise chain reached the root of trust.

Interpretation: An offline recovery authority is not inherently safe merely because it has a recovery role. If an attacker obtains enough trusted credentials, that authority can become a path to complete trust-chain compromise.

4.2 Independent emergency reconstitution

[V] Six of eleven emergency credentials authorized replacement of the compromised offline recovery authority.

[V] The replacement offline recovery authority became trusted.

[V] The replacement offline authority restored the bootstrap authority.

[V] The replacement bootstrap restored the constitution.

[V] The restored constitution installed clean guardians.

[V] The clean guardians restored root authority.

[V] The final simulated generation reached nine.

4.3 Invalid-event rejection

[V] The corrected execution rejected:

- Original compromised offline recovery credentials.
- Tampered emergency recovery events.
- Incorrect application binding.
- Stale generation.
- Duplicate emergency signers.
- Insufficient emergency threshold.
- Invalid emergency signatures.
- Missing recovery nonce.
- Incorrect recovery action.
- Replayed emergency recovery.

5. Evidence classification

[V] The local simulation reproduced the configured offline recovery authority takeover and demonstrated the defined emergency recovery sequence.

[I] Separating emergency reconstitution authority from ordinary recovery authority creates a useful architectural boundary, but separate Python objects do not prove independent infrastructure or independent key custody.

[H] A genuinely independently controlled emergency authority may reduce the risk of recovery-chain compromise. This requires further testing of physical separation, governance, key custody, revocation, persistence and recovery procedures.

6. Security limitations

The experiment used:

- Ed25519 signatures.
- Local Python authority objects.
- In-memory private and public keys.
- In-memory generation tracking.
- In-memory replay prevention.
- A simulated 6-of-11 emergency threshold.
- A simulated 5-of-9 offline recovery threshold.
- A simulated 4-of-7 bootstrap threshold.
- A simulated 3-of-5 constitutional threshold.
- A simulated 2-of-3 guardian threshold.

All authority objects and private keys existed in the same process.

The emergency reconstitution authority was separately modelled but was not externally protected or genuinely offline.

The experiment did not test:

- Hardware Security Modules.
- External key custody.
- Separate physical or administrative control.
- Durable database persistence.
- Rollback-resistant storage.
- Remote authority services.
- Production identity infrastructure.
- Real payment execution.

The successful recovery sequence must not be interpreted as proof of production security.

7. Conclusion

AG-C146 completed with 38/38 checks passed and zero failures.

The simulation reproduced an offline recovery authority compromise that cascaded through bootstrap, constitutional, guardian and root replacement.

It also demonstrated that a separately modelled six-of-eleven emergency reconstitution authority could replace the compromised offline authority and restore the trust chain.

Research conclusion: The final recovery authority is itself a critical security dependency. Its independence, protection, governance and recovery procedures must be tested rather than assumed.

LT Hub™ AgentGuard

Human Authority is a Security Boundary.

Evidence before claims. Human oversight before consequential action.