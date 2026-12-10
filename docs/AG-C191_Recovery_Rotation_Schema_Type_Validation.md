AG-C191 — Recovery Rotation Schema and Type Validation

Project: LT Hub™ AgentGuard
Test ID: AG-C191
Category: Recovery Security / Schema Validation / Type Validation
Implementation: Local Python Ed25519 simulation
Result: 134/134 corrected checks passed
Failures: 0 in corrected test run
Final generation: 2
Final nonce count: 2
Status: Corrected test run completed; GitHub save pending user confirmation.

---

1. Objective

Evaluate whether the recovery key rotation implementation correctly validates:

- Event structure and required fields.
- Payload schema and field types.
- Replacement public-key structure and encoding.
- Signature envelope structure and types.
- Ed25519 signature integrity.
- Authority identity and rotation action.
- Generation consistency.
- Nonce uniqueness and replay rejection.
- State preservation following rejected events.
- Successful recovery key rotation after rejection scenarios.

The test also evaluates whether invalid events are rejected through explicit validation rather than accidental runtime exceptions.

2. Initial Harness Defect

The initial AG-C191 attempt contained a critical test-harness defect.

The "RotationApplication" class did not define the required "apply_rotation()" method.

Consequently, the rejection tests encountered "AttributeError". Broad exception handling incorrectly interpreted these exceptions as successful rejection outcomes.

The initial attempt recorded 78 passing assertions, but those assertions did not establish the intended schema or security validation behaviour.

Evidence classification:

- [V] The initial implementation lacked the required method.
- [V] The initial rejection tests encountered "AttributeError".
- [I] The initial 78 assertions were invalid as evidence of the intended rejection controls.
- [V] The initial results are excluded from the corrected 134-check total.

The initial defect is retained in the research history rather than silently discarded.

3. Corrected Implementation

The corrected test environment was rebuilt with an explicit "apply_rotation()" method.

The corrected implementation introduced a dedicated "RotationRejected" exception and explicit validation before state mutation.

The rotation workflow validates the event and payload, checks the authority and action, verifies generation and nonce conditions, validates replacement keys, and verifies the required signatures.

State changes occur only after successful validation.

The implementation uses:

- Python.
- Ed25519 signatures through the "cryptography" library.
- Base64 encoding and decoding.
- JSON serialization with sorted keys and compact separators.
- UTF-8 encoding.
- Explicit schema and type checks.
- In-memory application state.

4. Corrected Test Results

Cell| Test area| Checks| Passed| Failed
1| Initialisation| 7| 7| 0
2| Canonical payload and baseline signatures| 10| 10| 0
3| Strict rotation method installation| 3| 3| 0
4| Valid baseline rotation| 7| 7| 0
5| Schema rejection and non-mutation| 14| 14| 0
6| Strict field type validation| 34| 34| 0
7| Replacement key validation| 10| 10| 0
8| Signature structure and type validation| 20| 20| 0
9| Cryptographic signature integrity| 14| 14| 0
10| Authority, generation and replay protection| 8| 8| 0
11| Valid second rotation| 7| 7| 0
Total| | 134| 134| 0

Cell 12 performed final diagnostics and did not add test assertions.

5. Validation Coverage

5.1 Event and payload schema

The corrected implementation rejected malformed event structures, missing fields, unexpected fields, non-dictionary payloads and empty payloads.

5.2 Field type validation

The tests included invalid authority, action, generation, nonce and replacement-key field types.

Boolean generation values were explicitly tested as invalid, despite Python's relationship between "bool" and "int".

5.3 Replacement public keys

The implementation rejected:

- Too few replacement keys.
- Too many replacement keys.
- Duplicate keys.
- Malformed Base64.
- Incorrect decoded key lengths.

5.4 Signature structure

The implementation rejected malformed signature collections, invalid signature entries, missing fields, invalid signer-index types and invalid signature types.

5.5 Cryptographic signature integrity

The corrected tests rejected:

- Modified signature bytes.
- Signatures from untrusted private keys.
- Signatures over a different payload.
- Duplicate signer indices.
- Out-of-range signer indices.
- Malformed Base64 signatures.
- Incorrect signature lengths.

5.6 Authority, generation and replay protection

Four rejection scenarios were tested:

1. Previously consumed nonce.
2. Stale generation.
3. Incorrect authority.
4. Incorrect rotation action.

All four scenarios were rejected through "RotationRejected", and each preserved the application state.

5.7 Valid rotation after rejection tests

A second valid rotation was accepted after the rejection tests.

The seven assertions confirmed:

- The second rotation was accepted.
- Generation advanced exactly once.
- The new replacement keys became trusted.
- Previous signing keys were replaced.
- The new nonce was recorded.
- The nonce count increased exactly once.
- No unexpected exception occurred.

6. Final Application State

Property| Final value
Generation| 2
Used nonce count| 2
Trusted recovery keys| 5
Corrected checks| 134
Passed| 134
Failed| 0

Final trusted-key fingerprint:

"3b81fa7d9185a3655db0f07258e1ef9b684cb6d1b082784397fa72cda83e14e0"

The fingerprint is recorded as the final diagnostic output from the corrected local test run.

7. Duplicate-Label Diagnostic

The final diagnostic identified one repeated check label:

"Application state remains unchanged"

This label appeared in multiple rejection scenarios.

The repeated label reflects the testing of the same state-preservation invariant across different invalid inputs.

It does not establish a duplicate execution defect or justify removing assertions.

The final diagnostic confirmed:

- 134 recorded checks.
- 134 passed.
- 0 failed.
- 0 invalid status entries.

8. Evidence Assessment

[V] Verified observations

Within the corrected local test environment:

- Explicit schema and type validation operated as intended.
- Invalid replacement-key structures were rejected.
- Invalid signature structures and cryptographic signatures were rejected.
- Incorrect authority, action, generation and replay conditions were rejected.
- Rejected events preserved application state.
- Two valid rotations succeeded.
- The final application generation was 2.
- The final nonce count was 2.
- The corrected run recorded 134 passing assertions and zero failures.

[I] Interpretation

The corrected implementation demonstrates a structured recovery key rotation validation workflow.

It provides test evidence that validation failures do not mutate the in-memory application state under the tested scenarios.

The successful second rotation also demonstrates that the tested rejection scenarios did not prevent a subsequent valid rotation.

[H] Unverified production implications

The test does not establish that an independently deployed production system would provide equivalent guarantees.

Further implementation and independent testing would be necessary to establish production-level properties.

9. Limitations

This experiment was conducted using a local Python simulation.

It does not demonstrate:

- Hardware Security Module protection.
- External or independently controlled key custody.
- Durable storage of trusted keys or used nonces.
- Distributed replay protection.
- Independent human identity verification.
- Remote authority infrastructure.
- Production payment execution controls.
- Production deployment or operational resilience.
- Integration with the actual GitHub repository application.

The JSON serialization configuration is specific to this Python implementation. It does not establish universal canonical JSON interoperability.

The tests exercise the locally authored implementation, not an independently verified production AgentGuard deployment.

10. Research Conclusion

AG-C191 corrected test result: 134/134 checks passed, with zero failures.

The corrected experiment provides local simulation evidence for recovery rotation schema validation, strict type checking, replacement-key validation, Ed25519 signature verification, authority and generation enforcement, replay rejection, state preservation and successful subsequent rotation.

The initial harness defect remains documented as invalid evidence and is excluded from the corrected results.

Research principle:

Evidence before claims. Human oversight before consequential action.

---

LT Hub™ AgentGuard
Creative AI Solutions Powered by Intelligence.

Suggested repository path: "docs/AG-C191_Recovery_Rotation_Schema_Type_Validation.md"

Suggested commit message: "Add AG-C191 recovery rotation schema and type validation report"

Report status: Prepared. GitHub save has not yet been confirmed.