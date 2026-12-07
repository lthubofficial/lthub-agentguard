AG-C190 — Recovery Rotation Signature Binding and Canonicalization

Project: LT Hub™ AgentGuard
Test ID: AG-C190
Test status: Completed
Final result: 70/70 checks passed
Failures: 0
Environment: Local Python Ed25519 simulation

1. Objective

Evaluate whether recovery rotation signatures authorize the exact serialized payload and whether altered payloads or invalid signature envelopes are rejected without modifying protected application state.

The test also evaluates whether an original valid event remains acceptable after multiple rejected mutation and signature-envelope attempts.

2. Test configuration

- Authority: "LT_HUB_RECOVERY_AUTHORITY"
- Initial Ed25519 key count: 5
- Signature threshold: 3
- Initial generation: 0
- Initial nonce count: 0
- Serialization: Python JSON with sorted keys, compact separators, UTF-8 encoding, and non-finite numbers disabled.

3. Results by cell

Cell| Test area| Passed
1| Environment and key initialisation| 5/5
2| Canonical serialization and signature baseline| 10/10
3| Signed payload mutation rejection| 20/20
4| Signature envelope integrity| 28/28
5| Original event acceptance and final diagnostics| 7/7
Total| All cells| 70/70

Zero failed assertions were recorded.

4. Canonical serialization findings

The baseline serialization checks established that:

- Reordering dictionary fields produced identical canonical bytes.
- Repeated serialization was deterministic.
- Changing authority, action, generation, nonce or replacement keyset changed the serialized message.
- All three baseline signatures verified against the original payload.
- Creating the baseline event did not mutate application state.

Observed canonical message length: 375 bytes.

These findings concern the specific serialization implementation tested. They do not establish universal canonical JSON compliance.

5. Signed payload mutation rejection

Five mutation scenarios were evaluated:

1. Authority mutation.
2. Action mutation.
3. Generation mutation.
4. Nonce mutation.
5. Replacement keyset mutation.

Each scenario evaluated four assertions:

- Altered event rejected.
- Trusted keys unchanged.
- Generation unchanged.
- Used nonces unchanged.

Result: 20/20 checks passed.

6. Signature envelope integrity

Seven scenarios were evaluated:

1. Insufficient signatures.
2. Duplicate signer index.
3. Tampered signature.
4. Untrusted signer substitution.
5. Malformed signature encoding.
6. Invalid signer index.
7. Missing signature field.

Each scenario evaluated four assertions:

- Event rejected.
- Trusted keys unchanged.
- Generation unchanged.
- Used nonces unchanged.

Result: 28/28 checks passed.

7. Original event acceptance

After the rejection scenarios, the original unmodified baseline event was submitted.

Observed results:

- Original event accepted.
- Trusted keys matched the intended replacement keyset.
- Generation advanced from 0 to 1.
- Baseline nonce was recorded.
- Exactly one nonce was present.
- Final trusted-key fingerprint differed from the initial fingerprint.
- Application snapshot matched the committed state.

Result: 7/7 checks passed.

8. Final diagnostic

Diagnostic| Result
Recorded checks| 70
Passed| 70
Failed| 0
Unique labels| 70
Duplicate labels| 0
Final generation| 1
Final nonce count| 1
Overall diagnostic| PASS

Final trusted-key fingerprint:

"b0e72bcce8aa3ab752553c4ec1007aa4e672757c7127bcb0869a97acf4baca00"

9. Evidence classification

[V] Verified within this local test execution

- The tested canonical serializer produced deterministic bytes for the tested payloads.
- The five tested payload mutations were rejected.
- The seven tested signature-envelope scenarios were rejected.
- Protected application state remained unchanged across the 12 rejection scenarios.
- The original valid event was accepted afterward.
- All 70 assertions passed.

[I] Interpretation

The tested implementation bound Ed25519 signature verification to the canonical byte representation of the complete tested payload.

The successful original-event acceptance indicates that the tested rejection paths did not prevent the subsequent valid operation.

[H] Not established

- Universal canonicalization compatibility across programming languages or platforms.
- Security against all JSON ambiguity, parser differential or Unicode normalization attacks.
- Security against all signature-envelope manipulation strategies.
- Production identity verification or external authority custody.
- Hardware-backed key security.
- Distributed consensus or production transaction guarantees.
- Production deployment security.

10. Technical limitations

This test used a locally generated Ed25519 keyset and an in-memory Python application.

The serializer is a specific Python JSON implementation, not a demonstrated implementation of a universal canonicalization standard.

No HSM, external key custody, durable database, remote authority service or production payment integration was established.

The findings apply only to the tested implementation and scenarios.

11. Conclusion

AG-C190 completed with 70 of 70 assertions passing and zero failures.

The tested application rejected all five signed-payload mutations and all seven signature-envelope scenarios without modifying trusted keys, generation or used nonces.

The original unmodified event was subsequently accepted, advancing the application generation from 0 to 1.

Final result: PASS — within the scope of the local Python Ed25519 simulation and tested scenarios.

---

LT Hub™ — Creative AI Solutions Powered by Intelligence.

Evidence before claims. Human oversight before consequential action.