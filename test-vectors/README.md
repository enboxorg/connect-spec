# Enbox Connect Protocol Test Vectors

Language-agnostic, deterministic JSON conformance test vectors for the
[Enbox Connect Protocol Specification](https://web5-connect-spec.pages.dev).

All signing and owner DIDs use offline `did:jwk` identities from
[`dwn-spec/test-vectors/identities.json`](https://github.com/enboxorg/dwn-spec/blob/main/test-vectors/identities.json)
(**test keys only — never use in production**).

## Files

| File | Coverage |
|---|---|
| [`jcs-canonicalization.json`](./jcs-canonicalization.json) | JCS-based canonical JSON profile and SHA-256 base64url `request_hash` digests, including UTF-16 code-unit key ordering (`U+1F600` before `U+E000`), `-0` / integer-float formatting, and the profile's lowercase `\ud800` lone-surrogate escape (deviating from strict RFC 8785 §3.2.2.2 rejection) |
| [`jwe-envelopes.json`](./jwe-envelopes.json) | Deterministic 5-part Compact JWE (`XC20P`) vectors across all 3 Connect channel pairs (6 envelopes): Relay `dir` request + `ECDH-ES` response (`apu` + `walletEpk.x` `apv`), Popup `ECDH-ES` request (`apv`) + `ECDH-ES` response (`apu`), and Same-Device Redirect `dir` request + `ECDH-ES` response (`apu` + `responseSecret` HKDF, with wrong-secret AEAD failure). Each response carries a verified `authenticationProof` over its paired `request_hash` (`verifyAtNow: 1780272010`) |
| [`sas-verification.json`](./sas-verification.json) | Deterministic pre-approval ECDH SAS 3-of-9 verification vectors (X25519 + HKDF-SHA-256 with `uint32be` length-prefixed transcript fields and `SHA-256(requestJwe)` salt), embedded-NUL field-boundary disambiguation, and low-order / non-canonical X25519 rejection cases |
| [`owner-authentication-proof.json`](./owner-authentication-proof.json) | Offline-verifiable `enbox-connect-owner-authentication+jwt` proofs across `EdDSA` (`Ed25519`), `ES256K` (`secp256k1`), and `ES256` (`P-256`), clock-skew & expiry boundaries (`iat - 30` vs `iat - 31`, `exp - 1` vs `exp`), and `context-mismatch` rejection |
