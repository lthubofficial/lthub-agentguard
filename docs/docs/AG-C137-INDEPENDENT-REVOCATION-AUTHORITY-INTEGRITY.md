AG-C137 — Independent Revocation Authority and Compromised-Key Recovery Integrity

Project: LT Hub™ AgentGuard
Test ID: AG-C137
Status: Passed
Total checks: 17
Passed: 17
Failed: 0
Cryptographic mechanism: Ed25519
Environment: Local Python simulation

1. Objective

Evaluate whether an independent revocation authority can revoke a compromised approval-signing key without relying on the compromised approval authority.

The simulation also examines revocation-event authenticity, registry-generation replay rejection, replacement authority registration and rejection of the old compromised authority.

2. Implementation

The simulation implemented three separate Python objects:

- Approval authority: signs approval responses using an Ed25519 private key.
- Independent revocation authority: signs revocation and replacement-registration events using a different Ed25519 private key.
- Application: verifies approval responses and independently signed registry events.

The application maintains a simulated trusted-key registry, revoked-key set and highest accepted registry generation.

3. Observed Results

[V] Final execution results

Measurement| Result
Total checks| 17
Passed| 17
Failed| 0
Final outcome| PASS

3.1 Compromised approval authority

The simulation reproduced successful approval forgery after deliberate exposure of the original approval authority's private key.

The forged approval was accepted before revocation.

Result: PASS — attack successfully reproduced.

3.2 Independent revocation

The independent authority successfully generated a signed revocation event.

The application verified and applied the event. The compromised approval key was subsequently rejected.

The compromised approval key could not produce a valid event for the independent revocation authority.

3.3 Registry integrity

The simulation rejected:

- Tampered revocation events.
- Previously consumed registry generations.
- Events signed by an untrusted revocation authority.
- Malformed replacement registrations.

3.4 Replacement authority

The independent revocation authority successfully signed a replacement registration.

The application registered the replacement authority, accepted its approval and continued rejecting the old compromised authority.

4. Evidence Assessment

[V] Observed

All 17 checks passed.

The simulation demonstrated successful separation of approval-signing and revocation-signing responsibilities within the tested application logic.

The compromised approval authority could not independently authorize itself back into the simulated trusted registry.

[I] Interpretation

Separating approval authority from revocation authority can reduce the risk that compromise of one signing key automatically compromises the entire authorization lifecycle.

The design supports further research into independent trust administration, protected revocation records and controlled authority replacement.

5. Limitations

- The authorities are separate Python objects within the same process.
- Both private keys are generated and retained in memory.
- The revocation authority's private key is not protected by external key-management infrastructure.
- The trusted registry and highest-generation value are application-side in-memory state.
- No durable database, external integrity anchor or rollback-resistant storage was tested.
- No independent process, remote service or network security boundary was tested.
- No production payment system or real AI-agent execution was tested.
- No independent security audit was performed.

6. Conclusion

AG-C137: PASS — All 17 independent revocation checks passed.

The simulation demonstrated that a separate revocation authority can issue authenticated revocation events, prevent the compromised approval key from authorizing recovery after revocation, and authorize registration of a replacement authority.

The results support further investigation into durable revocation-state integrity, rollback resistance and independent authority protection.

All findings are limited to the local Python simulation environment.

LT Hub™ AgentGuard

Evidence before claims. Human oversight before consequential action.

Human Authority is a Security Boundary.