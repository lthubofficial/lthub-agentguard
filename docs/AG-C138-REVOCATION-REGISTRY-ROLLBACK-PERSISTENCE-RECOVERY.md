LT Hub™ AgentGuard — AG-C138

Revocation Registry Rollback, Persistence and Recovery Integrity

Test ID: AG-C138
Result: 18/18 checks passed
Failures: 0
Evidence classification: Local simulation

1. Objective

Evaluate whether an older trusted registry snapshot, altered revocation record, manipulated generation counter, or replayed version anchor could restore a previously revoked authority.

2. Implementation

The simulation used:

- Ed25519 signatures for registry snapshots.
- A separate Ed25519 signing authority for version anchors.
- Generation-number and snapshot-hash binding.
- Application-side registry verification.
- Simulated application restart and recovery.

The registry authority and anchor authority were represented by separate Python objects in the same process.

3. Observed results [V]

All 18 checks passed:

1. Current generation-2 registry accepted.
2. Compromised-key revocation present.
3. Older generation-1 registry rollback rejected.
4. Older signed generation-1 anchor rejected.
5. Revocation-record removal detected.
6. Unauthorized trusted-key restoration detected.
7. Generation-counter rollback detected.
8. Invalid registry signature rejected.
9. Modified snapshot hash rejected.
10. Missing current anchor failed closed.
11. Forged anchor signature rejected.
12. Untrusted anchor authority rejected.
13. Current registry accepted after simulated restart.
14. Old registry rejected after simulated restart.
15. Old anchor replay rejected after simulated restart.
16. Lower-generation anchor update refused.
17. Replacement authority trusted while old key remained revoked.
18. Malformed registry structure rejected.

Final execution: 18 PASS, 0 FAIL.

4. Evidence assessment

[V] The observed execution matched all 18 expected outcomes within the supplied local simulation.

[I] Authenticated version anchors and snapshot-hash binding can help detect rollback and unauthorized registry modification.

[H] A production design using independently protected, durable, rollback-resistant anchor storage may provide stronger recovery integrity. This requires separate implementation and testing.

5. Limitations

- Registry and anchor authorities were separate objects in one Python process.
- Anchor state was stored in memory.
- No durable database or external monotonic counter was used.
- No hardware security module or production key-management system was tested.
- No remote service, network security, or payment integration was tested.
- Simulated restart does not establish real persistence across machine or process failure.

6. Conclusion

AG-C138 completed with 18/18 checks passed and zero failures.

The simulation demonstrated that the tested verification logic rejected the specified rollback, tampering, replay, and malformed-state scenarios.

This is scoped local simulation evidence, not proof of production-grade rollback protection.

LT Hub™ AgentGuard

Evidence before claims. Human oversight before consequential action.