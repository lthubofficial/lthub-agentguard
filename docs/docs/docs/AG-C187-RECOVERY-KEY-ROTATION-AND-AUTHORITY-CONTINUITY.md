AG-C187 — Recovery Key Rotation and Authority Continuity

Project: LT Hub™ AgentGuard
Test ID: AG-C187
Test category: Recovery authority integrity, key rotation, and authority continuity
Status: PASS — 270/270 checks passed, zero failures
Execution environment: Local Python Ed25519 simulation

1. Objective

Evaluate whether an independently authorized recovery operation can rotate a target authority's public keys while preserving authority continuity and preventing the previous target credentials from authorizing downstream changes.

The test extends the AG-C186 recovery-integrity work with explicit checks for successful key rotation, replay rejection, old-key rejection, new-key authorization, and downstream authority replacement.

2. Execution results

Measurement| Observed result
Total checks| 270
Passed| 270
Failed| 0
Attack generation| 44
Main application final generation| 89
Rotation application final generation| 91
AG-C187-specific checks| 12/12

Result: All 270 checks passed.

3. Combined test inventory

The combined execution recorded the following checks:

Test section| Checks passed
Initial trust configuration| 93
Target authority compromise and cascade| 47
Independent recovery| 5
Full trust hierarchy restoration| 91
Fail-closed validation| 10
Recovery authority integrity| 12
AG-C187 key rotation and continuity| 12
Total| 270

The combined execution's AG-C186 sections contain 258 checks, followed by 12 AG-C187 checks. This is the inventory of this combined notebook execution and should be distinguished from the separately recorded AG-C186 corrected retest of 262/262.

4. AG-C187 test scenario

The rotation test used a separate application instance created from the clean final configuration.

The test evaluated whether:

1. A valid independent recovery authority could authorize target key rotation.
2. The target authority received the newly generated public keys.
3. The top recovery authority remained unchanged.
4. All non-target authorities remained unchanged during rotation.
5. A successful rotation advanced the generation exactly once.
6. The successful rotation nonce was recorded.
7. Replaying the successful rotation event was rejected without state mutation.
8. The old target credentials could not authorize downstream replacement.
9. The newly rotated target credentials could authorize downstream replacement.
10. The downstream authority received its intended replacement keys.
11. Two successful transitions advanced the rotation application's generation exactly twice.
12. The downstream replacement nonce was recorded.

5. Observed AG-C187 results

[V] Valid independent rotation accepted. The simulation accepted the authorized target key-rotation event.

[V] New public keys installed. The target authority's trusted public keys matched the newly rotated keyset.

[V] Top authority preserved. The top recovery authority remained unchanged after rotation.

[V] Non-target authorities preserved. The rotation did not alter the other authorities in the rotation application.

[V] Generation advanced once. The successful rotation advanced the generation exactly once.

[V] Replay rejected. Replaying the successful rotation event was rejected without changing application state.

[V] Previous credentials rejected. The old target credentials could not authorize the downstream replacement.

[V] New credentials accepted. The newly rotated target credentials successfully authorized the downstream replacement.

[V] Downstream replacement confirmed. The downstream authority received the intended replacement keys.

[V] Two transitions accounted for. The rotation application advanced exactly twice, reaching generation 91.

6. Evidence interpretation

[V] Verified within this execution

- All 270 recorded checks passed.
- No failed checks were reported.
- The simulated independent recovery authority authorized the target key rotation.
- The previous target credentials were rejected for downstream authorization.
- The new target credentials authorized the downstream replacement.
- Replay of the rotation event was rejected without state mutation.
- The main application remained at generation 89.
- The separate rotation application reached generation 91.

[I] Interpretation

The simulation demonstrates a tested model in which recovery key rotation can be followed by downstream authority continuity without accepting the previous target credentials.

The result supports further investigation of key rotation as a distinct recovery-integrity operation.

[H] Unverified production hypothesis

A production implementation may benefit from enforcing equivalent independent authorization, key replacement, replay protection, and downstream continuity controls. This requires a separate implementation and independent testing.

7. Scope and limitations

This test was performed in a local Python Ed25519 simulation.

It does not establish:

- Production-grade security.
- Genuinely offline or independently protected recovery authority.
- Hardware Security Module (HSM) protection.
- External key-vault or custody security.
- Independent human identity verification.
- Durable database integrity or rollback-resistant external storage.
- Remote governance-service security.
- Production deployment readiness.
- Integration with an AI agent, supplier workflow, or payment system.

Private keys and authority objects existed within one local process. The results must therefore be interpreted only within the simulation's tested scope.

8. Conclusion

AG-C187 completed successfully with 270/270 checks passed and zero failures.

The 12 AG-C187-specific checks verified the simulated recovery key-rotation sequence, preservation of the top and non-target authorities, rejection of replay and previous credentials, acceptance of the newly rotated credentials, and downstream authority continuity.

Research conclusion: The local simulation provides evidence that the modeled recovery process can rotate target authority keys and preserve downstream authorization continuity under the tested conditions.

It is not evidence of production-grade security or independently protected real-world recovery.

---

LT Hub™ AgentGuard
Human Authority is a Security Boundary.

Evidence before claims. Human oversight before consequential action.