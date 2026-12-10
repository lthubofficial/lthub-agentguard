AG-C195 — Recovery State Integrity Authentication and Tamper Detection

Project: LT Hub™ AgentGuard
Research area: Recovery-state integrity and restoration security
Test environment: Google Colab / local Python simulation
Cryptographic mechanism: Ed25519
Status: Testing completed
Evidence classification: Local simulation results

---

1. Research objective

Evaluate whether an authenticated recovery-state record can detect tested cases of:

- Individual state-field modification.
- Complete record substitution.
- Rollback to an older signed state.
- Missing or invalid authentication evidence.
- Restoration attempts that must not modify live state when rejected.

The experiment also examines whether a valid signed state can be restored successfully after rejected attempts.

2. Environment

[V] Environment verification

- Python 3.13.18.
- cryptography 51.0.0.
- Ed25519 signing and verification.
- JSON serialization.
- Base64 encoding.
- SHA-256 hashing.

The experiment used local Python execution in Google Colab.

3. Test results

Cell| Test| Result
1| Environment verification| PASS
2| Recovery-state baseline| 8/8
3| Deterministic serialization| 7/7
4| Independent authentication key| 5/5
5| State signing| 6/6
6| Valid state verification| 5/5
7| Individual field tampering| 2/2
8| Complete record substitution| 3/3
9| Rollback detection| 4/4
10| Invalid authentication evidence| 2/2
11| Original restoration atomicity execution| Incomplete
11R| Corrected restoration verification| 6/6
12| Final security audit| 12/12

Cell 1 passed environment checks separately. The other numerical results are assertion counts from their respective cells.

Cell 2 — Baseline recovery state

[V] 8/8 assertions passed.

The baseline contained:

- Schema version 1.
- Generation 0.
- Threshold 3-of-5.
- Five unique Ed25519 authority public keys.
- Empty nonce ledger.
- Five authority fingerprints.

Cell 3 — Deterministic serialization

[V] 7/7 assertions passed.

The selected serialization configuration used UTF-8, sorted JSON keys, compact separators, "ensure_ascii=False", and "allow_nan=False".

- Serialized length: 320 bytes.
- SHA-256: "ea0b408016cc4ffbe0da80f5a25c576d38cc41e45911cddf30104c2a06727011".
- Repeated serialization produced identical bytes.
- Decoded fields were preserved.

This is a deterministic serialization configuration selected for this experiment, not a claim of universal canonical JSON.

Cell 4 — Independent authentication key

[V] 5/5 assertions passed.

A separate Ed25519 state-authentication key was generated.

- Public verification key length: 32 bytes.
- Fingerprint: "c4ca3bf4783322329cef12e1a094ddc7673dfe165e9aff9845f3f413b7978eea".

The authentication key was distinct from the five recovery authority keys.

The private key remained in notebook memory. Protected key storage was not demonstrated.

Cell 5 — State signing

[V] 6/6 assertions passed.

The serialized baseline was signed using Ed25519.

- Signature length: 64 bytes.
- Base64 signature length: 88 characters.
- Signed generation: 0.
- Digest matched the serialized baseline.
- Verification-key fingerprint matched the generated key.

Cell 6 — Valid state verification

[V] 5/5 assertions passed.

The local verification function accepted the valid signed baseline.

It checked the algorithm, generation consistency, SHA-256 digest, Base64 signature and Ed25519 signature validity.

This demonstrates the tested verification path, not a complete hardened restoration boundary.

Cell 7 — Individual field tampering

[V] 2/2 assertions passed.

Four modification cases were rejected:

1. Generation modification.
2. Threshold modification.
3. Authority-key substitution.
4. Nonce-ledger modification.

The original signature did not validate the modified serialized state.

Cell 8 — Complete record substitution

[V] 3/3 assertions passed.

The original signature rejected a substituted generation-1 state.

A newly signed substitute was accepted.

- Original digest: "ea0b408016cc4ffbe0da80f5a25c576d38cc41e45911cddf30104c2a06727011".
- Substitute digest: "67c764310f9819465d60699c342b30233b30a59b58c94f2c8bb0005a35b3823c".

[I] Security interpretation: A valid signature demonstrates that the record verifies under the relevant signing key. It does not independently establish that the record is the newest state or that its contents comply with the intended recovery policy.

Cell 9 — Rollback detection

[V] 4/4 assertions passed.

The in-memory trusted generation reference was set to 1.

- Older signed generation-0 record: rejected.
- Current signed generation-1 record: accepted.

Limitation: The trusted generation reference existed only in notebook memory. This test does not establish protection against an attacker who can roll back both the recovery state and its trusted reference.

Cell 10 — Invalid authentication evidence

[V] 2/2 assertions passed.

Four invalid evidence cases were rejected:

- Missing signature.
- Invalid Base64.
- Corrupted cryptographic signature.
- Unsupported algorithm.

The test covers these four cases only.

Cell 11 — Original restoration atomicity execution

Status: Incomplete; original execution error preserved.

Three rejected restoration attempts were observed:

Attempt| Rejected| Live state unchanged
Modified state with original signature| Yes| Yes
Missing signature| Yes| Yes
Older signed record| Yes| Yes

The subsequent valid restoration was invoked.

The final assertion failed because the test attempted to Base64-decode authority-key values that were already raw bytes.

The error was:

"binascii.Error: Only base64 data is allowed"

This was an assertion/fixture mismatch. It does not establish that signature verification failed. The original cell is not counted as a complete pass.

Cell 11R — Corrected restoration verification

[V] 6/6 assertions passed.

The corrected retest compared the raw authority-key bytes directly.

Observed results:

- All three rejected attempts left live state unchanged.
- Valid restoration committed successfully.
- Live generation matched expected generation 1.
- Live nonce ledger matched the expected substitute nonce.
- Live authority keys matched the expected authority keys.

Nonce ledger:

"['AG-C195-SUBSTITUTE-NONCE-001']"

The corrected test verified the resulting live state without rerunning or erasing the original Cell 11 error.

Cell 12 — Final security audit

[V] 12/12 assertions passed.

The final audit independently checked the recorded outcomes:

- Four field-tampering cases were rejected.
- Original signature rejected the substituted record.
- Newly signed substitute was accepted.
- Older signed record was rejected.
- Current signed record was accepted.
- Four invalid authentication-evidence cases were rejected.
- Three rejected restoration attempts preserved live state.
- Valid restoration committed.
- Generation, authority keys and nonce ledger matched the expected state.

Final output:

"Final audit assertions: 12/12"

"AG-C195 Cell 12: PASS"

4. Overall findings

[V] Observed evidence

The local simulation demonstrated that:

1. Ed25519 signatures detected the tested modifications to serialized state bytes.
2. The original signature rejected a substituted record.
3. Invalid authentication evidence was rejected in the four tested cases.
4. An in-memory generation reference rejected the tested older signed record.
5. The three tested rejected restoration attempts preserved live state.
6. The corrected valid restoration committed the expected generation, authority keys and nonce ledger.

[I] Interpretation

Authenticated state serialization provides a useful integrity control, but it is not sufficient by itself to establish freshness, trusted recovery authority, durable rollback resistance or complete restoration safety.

A valid signature can authenticate a state that is outdated or undesirable if a legitimate signing key signs it. Independent freshness and policy controls remain necessary.

5. Implementation limitations

This experiment does not demonstrate:

- Production deployment.
- HSM-backed or otherwise protected private-key custody.
- Durable trusted monotonic counters.
- Protection against coordinated rollback of state and its reference.
- Independent external verification or trusted key distribution.
- Durable persistence or actual runtime restart.
- Distributed or concurrent replay protection.
- Payment-system or external authority integration.
- Independent human identity verification.
- Comprehensive schema and authority-key validation.
- Authentication of a complete separately bound metadata envelope.

The signature authenticates the serialized state bytes. The experiment's verification function does not fully bind every separate metadata field into one authenticated envelope. In particular, the verification-key fingerprint metadata is not independently enforced by that function.

SHA-256 hashing alone is not authentication.

6. Research conclusion

[V] The tested local Python simulation successfully demonstrated detection of the specified state modifications, rejection of the tested invalid evidence and rollback attempt, and preservation of live state during the three rejected restoration attempts.

[I] The results support further investigation into authenticated recovery-state handling and failure-atomic restoration.

[H] A future design combining protected signing-key custody, independently trusted monotonic state, authenticated metadata, strict schema validation and durable recovery-state storage may provide stronger resistance to state substitution and rollback. That proposition requires separate implementation and testing.

7. Final status

AG-C195 — Testing completed.

- Cell 1: environment verification passed.
- Cells 2–10: all recorded assertion sets passed.
- Cell 11: original execution defect preserved.
- Cell 11R: corrected verification passed 6/6.
- Cell 12: final audit passed 12/12.

All results are from a local Python/Colab simulation. They must not be represented as production security validation.

LT Hub™ AgentGuard

Evidence before claims. Human oversight before consequential action.