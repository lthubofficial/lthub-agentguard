AG-C199 — Protected-Generation Reference Persistence and Restoration Analysis

Project: LT Hub™ AgentGuard
Research ID: AG-C199
Status: Testing complete — report prepared for repository submission
Environment: Google Colab / Local Python simulation
Cryptography: Ed25519 and SHA-256
Evidence classification: [V] Verified observations · [I] Interpretation · [H] Hypothesis

---

1. Executive Summary

AG-C199 investigates the persistence, authentication, integrity, restoration and rollback characteristics of a protected-generation reference within a local Python simulation.

The experiment extends the recovery-state integrity work by examining whether a protected-generation reference remains consistent through serialization, temporary-file storage, restoration, signature verification and attempted rollback.

The research also examines the distinction between:

- Reference authenticity.
- Envelope integrity.
- Generation freshness.
- Integrity of the trusted-generation reference itself.
- Rejection-before-mutation during restoration.

Final result

125/125 corrected assertions passed, covering Cells 2–13 and Cells 14R–16.

Cell 1 environment verification passed separately with 4/4 checks.

The original Cell 14 execution was incomplete because of an undefined variable. Its corrected replacement, Cell 14R, passed 8/8 assertions. The original error is preserved in this report and excluded from the corrected assertion total.

Principal finding

The simulation demonstrates that Ed25519 signature verification and generation-policy enforcement can work together to reject tested historical and unapproved future references.

However, coordinated rollback of an authentic historical reference and the supplied trusted-generation value was accepted.

This establishes an important limitation: generation-based rollback detection depends on the independent integrity of the trusted-generation reference.

The experiment does not establish production-grade rollback resistance.

---

2. Research Objectives

AG-C199 investigated the following questions:

1. Can a protected-generation reference be serialized and restored without changing its contents?
2. Can SHA-256 detect tested modifications to the reference record?
3. Can Ed25519 authenticate the complete serialized reference record?
4. Does the current verifier authenticate all outer envelope metadata?
5. Can a legitimately signed historical reference be accepted?
6. Can a separate generation policy reject stale and unapproved future references?
7. Can combined authentication and freshness validation reject invalid references?
8. Do rejected restoration attempts preserve the simulated live application state?
9. Can a valid current-generation reference restore application state?
10. What happens when both a historical reference and its supplied trusted-generation value are rolled back?
11. Can replacing both a record and its digest defeat a digest-only integrity comparison?

---

3. Environment and Methodology

3.1 Environment

The experiment used:

- Google Colab.
- Local Python execution.
- Python 3.13.18.
- Linux 6.6.159 x86_64.
- "cryptography" 51.0.0.
- Ed25519 signing and verification.
- SHA-256 hashing.
- JSON serialization.
- Base64 signature encoding.
- Temporary files for persistence and restoration tests.

Cell 1 completed four environment checks successfully.

3.2 Serialization approach

The reference record was serialized using:

- Sorted JSON keys.
- Compact separators.
- UTF-8 encoding.
- Deterministic serialization settings used by the test harness.

This provides repeatable serialization for the tested data.

It should not be described as a universal canonical JSON implementation.

3.3 Baseline protected-generation record

The reference record contained:

Field| Value
record_id| AG-C199-PROTECTED-GENERATION
schema_version| 1
generation| 3
algorithm| SHA-256

Baseline SHA-256 digest:

"63aaaec4ce4963f9d0f2178c4b80353a380bc1618d0016ee5e9b08bac65bdf45"

The protected-generation value used in the main experiment was 3.

3.4 Evidence classification

[V] Verified: Directly observed in the supplied execution output.

[I] Interpretation: Security implications inferred from the verified observations.

[H] Hypothesis: A proposed explanation or expectation not independently established by the experiment.

Assertion results are reported as observed. An assertion that intentionally expects a vulnerable behaviour to be accepted can pass as a test while still exposing a security weakness.

---

4. Test Results and Evidence Ledger

Cell 1 — Environment Verification

Result: 4/4 environment checks passed.

Verified:

- Python environment availability.
- Cryptographic library availability.
- Ed25519 signing and verification capability.
- SHA-256 and JSON functionality.

Accounting: Separate from the main assertion total.

Cell 2 — Protected-Generation Baseline Persistence

Result: 8/8 assertions passed.

Verified:

- Baseline reference record creation.
- Temporary-file creation.
- Serialization and writing.
- Readback and restoration.
- Record equality after restoration.
- Generation value remained 3.
- SHA-256 digest consistency.
- Serialized bytes remained consistent.

[V] The restored record matched the original record.

Limitation: This was temporary-file persistence within the same live notebook runtime. It did not establish actual machine-restart continuity or independently protected storage.

Cell 3 — Reference Tampering Detection

Result: 9/9 assertions passed.

Tested modifications:

- Generation.
- Schema version.
- Record identity.

[V] Each tested modification changed the SHA-256 digest and was detected against the retained original digest.

[I] This establishes detection when the comparison digest remains trustworthy and independently available.

It does not establish protection if an attacker can replace both the record and the digest.

Cell 4 — Ed25519 Reference Authentication

Result: 8/8 assertions passed.

Verified:

- Ed25519 signing and verification.
- Signature length of 64 bytes.
- Original serialized reference verification.
- Generation modification rejection.
- Schema modification rejection.
- Substitute verification-key rejection.
- Preservation of the original reference and signature.

[V] The tested modifications failed signature verification.

Limitation: The signing and verification keys were generated and retained within the same notebook environment. Independent key custody was not established.

Cell 5 — Authenticated Reference Persistence and Restoration

Result: 10/10 assertions passed.

The authenticated reference was stored inside a JSON envelope containing:

- Envelope identity.
- Envelope version.
- Algorithm identifier.
- Reference record.
- Base64-encoded Ed25519 signature.

Verified:

- Envelope persistence.
- Successful readback.
- Signature restoration.
- Reference restoration.
- Signature validity.
- Generation consistency.
- Original reference preservation.

[V] The restored reference remained authentic.

Important limitation: The signature covered the serialized reference record, not every outer envelope field.

Cell 6 — Stored Reference Tampering and Signature Rejection

Result: 7/7 assertions passed.

Tested:

- Original restored envelope.
- Generation tampering.
- Schema tampering.
- Record-identity tampering.
- Original generation preservation.
- Original signature preservation.
- Continued validity of the original envelope.

[V] The original reference remained valid while the three tested modifications were rejected.

Cell 7 — Outer Envelope Metadata Validation

Result: 7/7 assertions passed.

Tested:

- Modified "envelope_id".
- Additional unexpected outer field.
- Unsupported envelope version.
- Unsupported algorithm.
- Missing signature.
- Malformed signature.
- Original envelope validity.

[V] The verifier accepted:

- A modified outer envelope identifier.
- An unexpected additional outer field.

It rejected the unsupported version, unsupported algorithm, missing signature and malformed signature.

[I] Security finding:

The reference record was authenticated, but the complete outer envelope was not cryptographically bound.

The successful acceptance of modified outer metadata demonstrates that the current verifier does not establish complete envelope integrity.

Cell 8 — Signed Historical Reference Replay

Result: 6/6 assertions passed.

A historical generation-2 reference was created and signed using the existing notebook signing key.

Verified:

- Historical signature validity.
- Historical generation value of 2.
- Protected-generation value remained 3.
- Historical reference was older than the protected generation.
- Current signature-only verifier accepted the historical reference.
- Original envelope remained valid.

[V] The historical reference had a valid signature and was accepted by the current verifier.

[I] Security finding:

Signature validity alone does not establish freshness.

Scope limitation: This was a controlled historical-reference simulation using the notebook's signing key. It was not an external compromise or an attacker-generated signature without access to the configured private key.

Cell 9 — Protected-Generation Policy

Result: 9/9 assertions passed.

A separate generation-policy function was introduced.

Tested:

- Current generation 3.
- Historical generation 2.
- Future generation 4.
- Missing generation.
- Boolean generation.
- String generation.
- Negative generation.
- Trusted-generation preservation.
- Original signature validity.

[V] Generation 3 was accepted. The tested stale, future and malformed generation values were rejected.

The Boolean check explicitly accounted for Python's behaviour in which Boolean values are subclasses of integers.

[I] Generation equality provides a freshness check only when the trusted-generation value is itself trustworthy.

Cell 10 — Combined Authentication and Freshness Validation

Result: 9/9 assertions passed.

A combined verification path required:

1. Successful signature verification.
2. Successful generation-policy validation.

Tested:

- Valid current reference.
- Unsigned generation modification.
- Authentic historical reference.
- Authentic future reference.
- Unsupported version.
- Unsupported algorithm.
- Missing signature.
- Trusted-generation preservation.
- Original reference validity.

[V] The combined verifier accepted the valid current reference and rejected all tested invalid, stale or unapproved references.

[I] The combined path addressed the historical-reference acceptance observed in Cell 8, provided the trusted-generation value remains reliable.

Cell 11 — Rejected Restoration Non-Mutation

Result: 15/15 assertions passed.

Seven rejection scenarios were tested:

1. Unsigned generation tampering.
2. Authentic historical reference.
3. Authentic future reference.
4. Unsupported version.
5. Unsupported algorithm.
6. Missing signature.
7. Malformed signature.

Each rejection was followed by an independent application-state snapshot comparison.

Verified final state:

Field| Value
active_generation| 3
protected_generation| 3
active_reference_id| AG-C199-PROTECTED-GENERATION
status| ACTIVE

[V] All seven scenarios were rejected, and all seven corresponding state comparisons passed.

[I] The tested restoration function rejected invalid references before modifying its simulated live state.

Limitation: This does not establish crash consistency, atomic durable writes, concurrency safety or distributed transaction integrity.

Cell 12 — Valid Current-Generation Restoration

Result: 8/8 assertions passed.

A valid authenticated generation-3 reference was restored into a simulated recovery-pending application state.

Verified:

- Restoration accepted.
- Active generation changed from 2 to 3.
- Protected generation remained 3.
- Reference identity restored.
- Application status changed to ACTIVE.
- Active and protected generations matched.
- Original envelope remained valid.
- Pre-restoration snapshot remained unchanged.

[V] The valid restoration path completed successfully.

Cell 13 — Coordinated State and Trusted-Generation Rollback

Result: 5/5 assertions passed.

The experiment compared two situations:

Situation A: Historical generation-2 reference checked against the current trusted generation 3.

Result: rejected.

Situation B: The same authentic historical reference checked against a separately supplied simulated trusted-generation value of 2.

Result: accepted.

Verified:

- Historical signature valid.
- Historical reference rejected against current trust.
- Historical reference accepted when supplied trust was also rolled back.
- Original notebook trusted-generation variable remained 3.
- Simulated rollback value was 2.

[V] Critical finding:

The policy accepted the historical reference when both the reference generation and supplied trusted-generation value matched at 2.

Precision note: The experiment did not actually overwrite the original notebook trusted-generation variable. It demonstrated the acceptance behaviour when a rolled-back value was supplied to the verifier.

[I] This exposes the dependency on an independently protected trusted-generation source.

Cell 14 — Original Execution Interrupted

Status: Incomplete; zero assertions.

The original Cell 14 execution stopped with:

"NameError: name 'AG199_reference_digest_snapshot' is not defined"

The variable was referenced without having been established in the active notebook runtime.

No Cell 14 integrity assertions were completed.

This was a test-harness variable-reference error, not evidence of a security-control failure.

The original execution remains part of the research history and is excluded from the corrected assertion total.

Cell 14R — Corrected Protected-Generation Integrity Retest

Result: 8/8 assertions passed.

The baseline digest was reconstructed from the existing reference record rather than relying on the undefined variable.

Verified:

- Original digest matched.
- Generation tampering detected.
- Identity tampering detected.
- Schema tampering detected.
- Baseline generation remained 3.
- Baseline identity unchanged.
- Baseline digest reproducible.
- Original record snapshot unchanged.

The reconstructed digest matched:

"63aaaec4ce4963f9d0f2178c4b80353a380bc1618d0016ee5e9b08bac65bdf45"

[V] The corrected retest passed all eight assertions.

Cell 15 — Coordinated Record and Digest Replacement

Result: 6/6 assertions passed.

A separate generation-2 replacement record was created with its corresponding SHA-256 digest.

Verified:

- Replacement digest matched replacement record.
- Replacement generation was 2.
- Replacement digest differed from the original digest.
- Original reference remained at generation 3.
- Original digest remained unchanged.
- Replacement record and replacement digest were internally consistent.

Replacement SHA-256:

"d8b65040a930be7b80a9cd2b9a7a2e7cdf434c6a91af6b470e5e76f734e5f70e"

[V] The replacement record and digest were self-consistent.

[I] A digest comparison cannot independently protect a record when an attacker can replace both the record and the digest used to validate it.

This is a controlled integrity-boundary demonstration, not a cryptographic break.

Cell 16 — Final Evidence and State Audit

Result: 10/10 assertions passed.

Final audit verified:

- Baseline generation remained 3.
- Protected generation remained 3.
- Baseline digest matched.
- Original envelope signature remained valid.
- Combined verification accepted the original reference.
- Historical reference remained rejected against current trust.
- Valid restoration remained completed.
- Restored active generation remained 3.
- Restored protected generation remained 3.
- Original reference identity remained unchanged.

Final state:

Field| Final value
Trusted generation| 3
Active generation| 3
Application status| ACTIVE
Original reference identity| AG-C199-PROTECTED-GENERATION

[V] All ten final audit assertions passed.

---

5. Corrected Assertion Accounting

The final corrected assertion total includes Cells 2–13 and Cells 14R–16.

Cell| Assertions passed| Failures
2| 8/8| 0
3| 9/9| 0
4| 8/8| 0
5| 10/10| 0
6| 7/7| 0
7| 7/7| 0
8| 6/6| 0
9| 9/9| 0
10| 9/9| 0
11| 15/15| 0
12| 8/8| 0
13| 5/5| 0
14R| 8/8| 0
15| 6/6| 0
16| 10/10| 0
Total| 125/125| 0

Additional accounting:

- Cell 1: 4/4 environment checks, separate.
- Original Cell 14: incomplete, excluded.
- Corrected Cell 14R: included, 8/8.

The 125/125 result is the corrected assertion total. It does not erase or replace the original Cell 14 execution error.

---

6. Consolidated Security Findings

Finding 1 — Reference serialization and restoration

Classification: [V]

The protected-generation reference was serialized, stored in a temporary file, read back and reconstructed successfully within the same live notebook runtime.

Boundary: Actual machine-restart continuity and durable storage guarantees were not tested.

Finding 2 — Reference-record integrity

Classification: [V]

SHA-256 detected the tested modifications when compared with the retained original digest.

Boundary: The digest was not independently protected from replacement.

Finding 3 — Reference authenticity

Classification: [V]

Ed25519 verified the original reference and rejected tested modifications to its signed contents.

Boundary: Key custody and verification-key trust were local to the notebook simulation.

Finding 4 — Incomplete outer-envelope authentication

Classification: [V]

The current verifier accepted changes to the outer envelope identifier and an unexpected additional field.

[I] The reference record's signature did not authenticate every outer envelope field.

Finding 5 — Authentic historical reference acceptance

Classification: [V]

The signature-only verifier accepted an authentic historical generation-2 reference.

[I] Authentication alone does not establish freshness.

Finding 6 — Generation-policy enforcement

Classification: [V]

A separate policy rejected stale, future and malformed generation values when checked against trusted generation 3.

Boundary: The policy depended on the integrity of the supplied trusted-generation value.

Finding 7 — Rejection-before-mutation

Classification: [V]

The tested rejection scenarios left the simulated live application-state dictionary unchanged.

Boundary: This was not a test of crash-safe or durable transactional behaviour.

Finding 8 — Coordinated rollback acceptance

Classification: [V]

The historical reference was rejected against generation 3 but accepted when the verifier received generation 2 as its trusted-generation argument.

[I] An attacker able to roll back both the stored reference and the trust value can defeat this simulated freshness policy.

Finding 9 — Coordinated record and digest replacement

Classification: [V]

A modified generation-2 record and its newly calculated digest were internally consistent.

[I] A digest alone is not an independent trust anchor.

---

7. Recommended Security Improvements

The following are research recommendations, not implemented or verified capabilities of AG-C199.

7.1 Authenticate the complete envelope

The signature should bind all security-relevant envelope metadata, including:

- Envelope identifier.
- Envelope version.
- Algorithm identifier.
- Reference record.
- Signature context.
- Verification-key identity or fingerprint, where applicable.

The verifier should reject unknown fields or apply an explicitly defined extension policy.

7.2 Establish independent trusted-generation protection

The trusted generation should not depend exclusively on the same storage environment as the recoverable reference.

Possible research directions include:

- Hardware-backed monotonic counters.
- Independently administered trusted storage.
- Remote append-only audit services.
- Protected key-value storage with anti-rollback properties.
- Independently authenticated authority-controlled generation advancement.

Each option requires separate threat modelling and implementation testing.

7.3 Integrate authentication and policy validation

Restoration should enforce, in one controlled verification path:

1. Strict envelope structure.
2. Complete envelope authentication.
3. Trusted verification-key validation.
4. Generation freshness.
5. Authority and policy checks.
6. Rejection-before-mutation.
7. Controlled state advancement.

7.4 Test crash and recovery behaviour

Future work should examine:

- Interrupted writes.
- Partial state replacement.
- Recovery after process termination.
- Recovery after actual runtime restart.
- Atomicity of active and protected-generation updates.
- Concurrent restoration attempts.
- Replayed and duplicated recovery operations.

7.5 Test independent trust-anchor compromise

Future experiments should distinguish:

- Compromise of the reference record.
- Compromise of the digest.
- Compromise of the signing key.
- Compromise of the verification-key trust configuration.
- Compromise of the protected-generation authority.
- Coordinated compromise of multiple trust components.

---

8. Research Limitations and Non-Claims

AG-C199 is a local Python/Google Colab simulation.

It does not demonstrate:

- Production deployment.
- HSM-backed key custody.
- Independent verification-key distribution.
- Hardware-backed monotonic generation.
- Durable rollback-resistant storage.
- Actual machine-restart continuity.
- Crash-safe atomicity.
- Distributed concurrency or replay resistance.
- Independent human identity verification.
- Production agent integration.
- Payment authorization or payment execution.
- Protection against compromise of all trust anchors.

The temporary-file tests demonstrate serialization and readback in the same live runtime, not independently verified durable persistence.

The Ed25519 tests demonstrate cryptographic behaviour using locally controlled keys, not independent authority or identity assurance.

The generation-policy tests demonstrate rejection against a supplied trusted value, not protection of that value against rollback.

No production-security or production-readiness claim is made.

---

9. Conclusion

AG-C199 demonstrates that a protected-generation reference can be serialized, restored, authenticated and checked against a generation policy within a local simulation.

The experiment also identifies three significant security boundaries:

1. The current signature does not bind all outer envelope metadata.
2. Signature verification alone accepts authentic historical references.
3. A generation policy can be defeated when the supplied trusted-generation value is rolled back alongside the reference.

The combined authentication and freshness path rejected the tested historical and unapproved future references when supplied with the current generation value.

Rejected restoration scenarios preserved the simulated application state, while a valid current-generation reference restored successfully.

The coordinated rollback experiment demonstrates why an independently protected trusted-generation reference is essential.

Final corrected result: 125/125 assertions passed, zero failures. Cell 1 environment verification passed separately at 4/4. The original Cell 14 harness error remains documented, with its corrected Cell 14R retest passing 8/8.

AG-C199 therefore provides evidence of local authenticated-reference handling and generation-policy behaviour, while documenting the remaining requirements for independent trust-anchor integrity and durable rollback resistance.

---

10. Repository Information

Suggested filename:

"AG-C199_Protected_Generation_Reference_Persistence_Restoration.md"

Repository directory:

"docs/"

Suggested commit message:

"Add AG-C199 protected generation persistence and rollback analysis"

Project: LT Hub™ AgentGuard
Research principle: Evidence before claims. Human oversight before consequential action.

Status: Report prepared. GitHub save and commit remain pending user action and confirmation.