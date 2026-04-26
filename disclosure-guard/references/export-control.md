# Export Control & NDA Reference

This reference is used by disclosure-guard during Stage 1a (Export Control Signals) and
Stage 1b (NDA and Confidentiality Markers) to identify signals that may implicate export
control law (EAR/ITAR) or contractual confidentiality obligations.

---

## Part 1 — EAR/ITAR Signal Patterns

### Hard-Block Markers (❌)

These strings in pasted content trigger an immediate hard block regardless of context.
Match case-insensitively; match as substrings (not whole-word only).

**ITAR / Defense-specific markers:**
- `ITAR` (as a designation: "ITAR controlled", "subject to ITAR")
- `USML` (US Munitions List)
- `DFARS` (Defense Federal Acquisition Regulation Supplement — implies defense contract scope)
- `CUI` (Controlled Unclassified Information — post-2016 USG designation)
- `Controlled Unclassified Information`
- `FOUO` (For Official Use Only — pre-CUI legacy marking)
- `For Official Use Only`
- `Distribution Statement` followed by B, C, D, E, or F (DoD restricted distribution markings)
  - Statement A = approved for public release; does NOT trigger a block
  - Statements B–F = restricted; all trigger a hard block
- `export controlled` (as a designation, not a general phrase)
- `export restricted`
- `Subject to EAR` / `EAR controlled`

**Classification markers:**
- `SECRET` as a standalone document or data classification marking
- `CONFIDENTIAL` as a standalone classification marking (USG sense, not commercial)
- `TOP SECRET`
- `SCI` (Sensitive Compartmented Information)
- `classified` when used as a document status marker ("This document is classified")

**ECCN codes that always trigger a hard block when present with technical content:**
- `ECCN 0` series (Munitions)
- `ECCN 1B` series (Munitions manufacturing equipment)
- `ECCN 5A001` (Telecommunications equipment — some subcategories)
- `ECCN 5A002` (Information security hardware)
- `ECCN 5D002` (Encryption software — primary source code category)
- `ECCN 5E002` (Encryption technology)

**Note on EAR99:** `EAR99` designates items NOT on the Commerce Control List and generally
does not require a license for most destinations. `EAR99` alone does not trigger a hard block
unless combined with other controlled-category context.

---

### Soft-Flag Markers (⚠️) — Encryption Algorithm Implementations

These patterns indicate encryption algorithm source code (not just library usage). Focus
detection on implementation patterns, not import statements or API calls.

**Detection threshold:** Flag if **two or more** of the following signals appear in the same
file or code block. A single occurrence may be incidental; two indicate implementation context.

**Symmetric cipher implementation signals:**
- Function/method names: `key_schedule`, `key_expansion`, `round_function`, `mix_columns`,
  `sub_bytes`, `shift_rows` (AES internals)
- Variable names: `sbox`, `s_box`, `inv_sbox`, `round_key`, `subkey`
- 256-element byte arrays in crypto context (S-box constants)
- AES-specific: `AES_encrypt`, `AES_decrypt`, `aes_128`, `aes_256`, `rijndael`
- DES-specific: `DES_key_schedule`, `IP_table`, `PC1`, `PC2`, `E_bit_selection`
- ChaCha20-specific: `quarter_round`, `chacha20_block`

**Asymmetric / public-key implementation signals:**
- RSA: `rsa_private_key`, `modular_exponentiation`, `rsa_decrypt`, `RSA_private_encrypt`,
  `chinese_remainder_theorem` in crypto context, `RSA_PKCS1`
- ECC: `elliptic_curve`, `point_multiplication`, `scalar_multiplication` in crypto context,
  `curve25519`, `secp256k1`, `secp384r1`, `P-256`, `P-384`, `P-521`
- DH: `diffie_hellman`, `DH_generate_key`, `DH_compute_key`

**Post-quantum algorithm signals:**
- `kyber`, `dilithium`, `falcon`, `sphincs`, `ntru`, `frodo`, `saber` in source context
- `lattice-based`, `lattice_reduction`, `learning with errors`, `LWE`, `RLWE`, `MLWE`
- `polynomial_ring`, `ntt` (Number Theoretic Transform) in cryptographic context

**Protocol implementation signals:**
- `tls_handshake`, `ssl_handshake`, `ClientHello`, `ServerHello` in non-library code
- Custom VPN protocol implementations
- `ssh_kex` (SSH key exchange) outside of library usage

---

### ECCN Category 5 Part 2 — Information Security — Quick Reference

This is the primary EAR category for commercial encryption products.

| Control reason | What it covers | License required for |
|---|---|---|
| NS (National Security) | Encryption products capable of end-to-end confidentiality | Most non-EEA, non-Five Eyes destinations without a license |
| AT (Anti-terrorism) | Encryption items to Country Group E | Cuba, Iran, North Korea, Syria |
| EI (Encryption Items) | Encryption source code | Notification to BIS required even for license exceptions |
| Mass market exception | Commonly available encryption | Generally exempt, but notification may still apply |

**Key rule:** Encryption *source code* triggers EI controls under EAR §742.15. Sharing
encryption source code through a service that routes data internationally may implicate
EAR §734.13 (export by release of technology).

---

## Part 2 — NDA and Confidentiality Marker Patterns

### Soft-Flag Markers (⚠️)

Match any of the following in pasted content headers, comments, file metadata, or document
text. Match case-insensitively.

**Explicit confidentiality designations:**
- `Confidential` when used as a document designation ("CONFIDENTIAL", "Confidential — Do Not
  Distribute")
- `Proprietary` when used with a company name ("Acme Corp Proprietary")
- `Trade Secret`
- `Non-Public` / `Non-Public Information`
- `Internal Use Only` / `Internal Only`
- `Restricted Distribution`
- `Under NDA` / `Subject to NDA` / `NDA Protected` / `Pursuant to NDA`
- `DO NOT DISCLOSE` / `DO NOT DISTRIBUTE` / `DO NOT COPY`
- `Attorney-Client Privileged` / `Work Product`

**Third-party copyright headers indicating external origin:**
- `Copyright [Year] [Company Name]. All rights reserved.` when the company name is not the
  user's own organization
- `© [Company Name] — Confidential`
- Any copyright header combined with `Proprietary`, `Confidential`, or `Restricted`

**SDK / vendor agreement indicators:**
- `Proprietary SDK`
- `Vendor SDK` combined with `confidential` or `internal`
- License headers from commercial (non-OSS) SDKs
- `This document contains information that is confidential and proprietary`
- `Subject to the terms of the [Agreement Name]`
- `Disclosure is restricted under [Agreement/Regulation name]`

### Contextual NDA Flags

Flag at ⚠️ level if the user explicitly states any of the following, even if no confidentiality
marker appears in the pasted text:
- "This is code from our vendor"
- "This came from [third-party company name]'s SDK"
- "I got this from the client"
- "We received this under NDA"

The user's statement establishes the disclosure context and is sufficient to trigger the flag.

---

## Part 3 — False Positive Prevention

These terms should NOT trigger flags when used in the following contexts:

| Term | Non-flag context |
|---|---|
| `classified` | Used as a verb: "classify users", "classify the error", "classified the input" |
| `secret` | Non-designation: "secret Santa", `AWS_SECRET_KEY` env variable names (flag separately as secrets, not export control) |
| `confidential` | Lowercase general adjective in business writing without a formal designation context |
| `ITAR` | Clearly academic paper or news article pasted for analysis |
| `export` | Programming context: `export default`, `export const`, `module.exports` |
| `restricted` | CSS/HTML class name, access control vocabulary without designation context |
| Encryption *usage* | `import crypto`, `from cryptography.hazmat...`, calling a library's `encrypt()` method — usage, not implementation |
| `Distribution Statement A` | Approved for public release — does not restrict sharing |

---

## Part 4 — Defense Keyword Expansion

These additional terms trigger a ⚠️ soft flag when appearing in **technical documentation or
source code** (not general business writing):

- `TEMPEST` (emanations security)
- `COMSEC` (communications security)
- `TRANSEC` (transmission security)
- `SIGINT` (signals intelligence)
- `MASINT` (measurement and signature intelligence)
- `C2` / `C4ISR` (command and control systems)
- `MIL-STD` / `MIL-SPEC` combined with a specification number
- `DoD contract` / `Prime contractor` in technical specification context
- `CAGE code` (Commercial and Government Entity — indicates government contractor context)
- `SBIR` / `STTR` (small business innovation research — may include controlled technical data)

---

## When in Doubt

If a signal is ambiguous after consulting this reference:
1. Flag at the next higher severity level (prefer ⚠️ over ℹ️; prefer ❌ over ⚠️ for anything
   touching ITAR or CUI)
2. Describe exactly what was detected in the flag message
3. Add to the Disclosure Risk Summary under "Items Requiring Follow-Up"
4. For EAR/export control questions: refer user to BIS (Bureau of Industry and Security)
5. For ITAR questions: refer user to DDTC (Directorate of Defense Trade Controls)

This reference provides pattern detection guidance, not legal advice. For export control
classification of actual products or technical data, consult a licensed export compliance
consultant or trade attorney.
