AG-C188 — Recovery and Non-Mutation Verification

Project: LT Hub™ AgentGuard
Test ID: AG-C188
Environment: Local Python Ed25519 simulation
Status: Completed with repeated-execution findings documented
Scope: Simulated authority compromise, rejected recovery attempts, and recovery of the authority hierarchy

1. Objective

Evaluate whether a simulated authority hierarchy can recover from a downstream authority compromise while rejecting invalid recovery events without mutating trusted keys, generation state, or used nonces.

2. Test configuration

- 46 configured authorities.
- Ed25519 signing and verification.
- 44 simulated compromise transitions.
- 10 isolated recovery rejection scenarios.
- Four non-mutation assertions per rejection scenario.
- 45 recovery transitions in the first recovery execution.

3. Initial compromise simulation

The simulated compromise cascade successfully executed 44 authority transitions.

The resulting attack state reached generation 44, with 44 recorded events and 44 nonces.

The top authority and designated target authority remained outside the simulated downstream compromise.

4. Rejected recovery and non-mutation tests

Ten rejection scenarios were tested:

1. Stale generation.
2. Previously used nonce.
3. Insufficient signatures.
4. Duplicate signer index.
5. Unauthorized signer authority.
6. Unauthorized action.
7. Incorrect replacement key count.
8. Malformed replacement public key.
9. Tampered signature.
10. Unknown target authority.

Each scenario was evaluated against four conditions:

- The event was rejected.
- Trusted keys remained unchanged.
- Generation remained unchanged.
- Used nonces remained unchanged.

The first execution produced 40/40 passing checks.

The rejection test cell was subsequently executed again, producing another 40 recorded passing executions. These are repeated executions, not additional unique test labels.

5. First recovery execution

The first recovery execution completed 45 successful transitions.

Observed results:

- Starting generation: 44.
- Final generation: 89.
- Recovery events: 45.
- Recorded nonces: 89.
- Configured authorities: 46.
- All 46 authorities matched their intended recovered keysets.
- Compromised target credentials were no longer trusted.
- Original top authority keys remained trusted.
- The recovered target used fresh replacement keys.

All 52 checks in the first recovery execution passed.

6. Repeated execution and assertion failures

The recovery cell was executed a second time against the same application instance.

The application therefore continued from generation 89 to generation 134, with 134 recorded nonces.

Two fixed-value assertions failed because they continued to expect the first execution's final values:

- Expected generation 89; observed generation 134.
- Expected nonce count 89; observed nonce count 134.

The other five final integrity checks passed during the repeated execution.

These failures are recorded and preserved. They represent stale expected-value assertions during a repeated stateful execution, not a failure of the first recovery execution.

7. Consolidated notebook accounting

Measurement| Result
Unique check labels| 235
Recorded executions| 327
Passed executions| 325
Failed executions| 2
Extra repeated executions| 92
First recovery cell| 52/52
Repeated recovery cell| 50/52
Final application generation| 134
Final nonce count| 134

The 92 extra executions comprise 40 repeated rejection checks and 52 repeated recovery checks.

The two failed executions are retained in the consolidated count.

8. Evidence classification

[V] Observed in the local simulation

- 44 compromise transitions were accepted.
- Ten rejection scenarios were exercised.
- The first rejection-test execution passed all 40 checks.
- The first recovery execution passed all 52 checks.
- The first recovery execution reached generation 89.
- The repeated recovery execution advanced the same application to generation 134.
- The two fixed-value assertions failed during that repeated execution.
- The final application contained 134 recorded nonces.

[I] Interpretation

The simulation demonstrates the tested recovery sequence and rejection non-mutation behavior under the implemented local application model. Re-executing a stateful recovery cell without resetting the application changes the expected generation and nonce values.

[H] Not established

This test does not establish production security, real-world key custody, independent human identity, HSM protection, durable storage, distributed consensus, remote authority independence, payment integration, or production deployment.

9. Conclusion

AG-C188 provides evidence of a successful first simulated recovery across 45 authority transitions, together with 40 successful rejection and non-mutation checks.

The notebook also records a repeated execution that advanced the application beyond its original expected final generation. Two assertions failed because their expected values were not updated for that second execution.

The complete execution history, including repeated checks and both failures, must remain available for auditability.

LT Hub™ — Creative AI Solutions Powered by Intelligence.