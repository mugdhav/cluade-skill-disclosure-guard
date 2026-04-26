# disclosure-guard

**Outbound IP leakage prevention through regulatory and contractual obligation detection at prompt submission time.**

---

## What Is This?

`disclosure-guard` is a Claude skill that detects whether content a user is about to share with Claude may be subject to external legal or contractual obligations — and flags it **before generation proceeds**.

Where tools like `prompt-sanitizer` are driven by internal policy (what your organization considers sensitive), `disclosure-guard` is driven by **external legal obligations**: export control law, NDA commitments, regulated data categories, and enterprise IP agreement restrictions.

The distinction matters: internal policy violations are a business risk. External legal violations are a compliance and liability risk.

> **Analogy:** Existing data loss prevention (DLP) tools are like airport security scanners — they check bags at the gate. `disclosure-guard` is the pre-flight checklist that asks *before you leave for the airport* whether the item should be on the plane at all.

---

## Why This Skill Exists

AI coding assistants are increasingly used on production codebases, vendor SDKs, and regulated datasets. Sharing this content with an AI service can constitute a legal disclosure event — one that users often do not recognize as such:

1. **Export control (EAR/ITAR).** Encryption source code, cryptographic algorithms, and defense-adjacent technology may be subject to US Export Administration Regulations (EAR) or International Traffic in Arms Regulations (ITAR). Sharing controlled technical data through an AI service — particularly one that routes data internationally — can constitute an export violation.

2. **NDA-protected material.** Code or documents annotated with third-party confidentiality notices (vendor SDKs marked proprietary, client-provided specifications under mutual NDA) may be contractually restricted from being shared with AI tooling. The NDA need not mention AI specifically — "third-party services" is usually sufficient to cover it.

3. **Regulated data beyond obvious PII.** HIPAA and GDPR protect categories of data that do not look regulated on the surface: de-identified medical records that can be re-identified in combination, behavioral data inferred to health conditions, financial records subject to PCI DSS. Most DLP tools scan for obvious identifiers (Social Security numbers, credit card patterns) and miss these.

4. **Enterprise IP agreement restrictions.** Some employer IP assignment clauses or open source Contributor License Agreements (CLAs) contractually restrict what code an employee may share with AI services for generation or training purposes.

No public Claude skill currently addresses any of these at prompt submission time. `disclosure-guard` fills that gap.

---

## What the Skill Checks For

### Pre-Prompt Inspection

| Signal | Severity | Action |
|---|---|---|
| Explicit ITAR / CUI / USML markers, Distribution Statement B–F, ECCN codes (5D002, 5E002) | ❌ Hard block | Pauses generation; requires explicit written user acknowledgment before proceeding |
| Encryption algorithm implementations — AES, RSA, ECC, post-quantum (Kyber, Dilithium) | ⚠️ Soft flag | Notes potential EAR Category 5 Part 2 applicability; continues after user acknowledgment |
| Third-party confidentiality notices — `© Vendor — Confidential`, `Proprietary SDK`, `Under NDA`, `DO NOT DISCLOSE` | ⚠️ Soft flag | Asks user to confirm NDA or license agreement permits sharing; continues after acknowledgment |
| De-identified data with quasi-identifier combinations (age + condition + location + date in medical context) | ⚠️ Soft flag | Notes HIPAA re-identification risk; continues after acknowledgment |
| PCI DSS Sensitive Authentication Data — CVV, PIN, magnetic stripe track data | ❌ Hard block | Hard block; notes that this data must not exist post-authorization under PCI DSS |
| OSS license headers in code the user presents as their own work | ℹ️ Informational | Notes potential CLA / employer IP assignment implications; no block |

### Severity Levels

- **❌ Hard block** — Explicit export control markers (ITAR, CUI, USML), ECCN-classified content, or PCI DSS Sensitive Authentication Data. Generation stops until the user types an explicit confirmation of authorization.
- **⚠️ Soft flag** — NDA notices, potential EAR-relevant encryption implementations, quasi-identifier data combinations, GDPR Article 9 special-category data. Flagged for user review; generation continues after acknowledgment.
- **ℹ️ Informational** — OSS license headers, enterprise CLA considerations. Noted in the Disclosure Risk Summary without blocking.

---

## Example Output

### Hard Block — Export Control Marker

```
❌ DISCLOSURE GUARD — HARD BLOCK

Export control marker detected: CUI

This content appears to carry an explicit export control or controlled-data designation.
Sharing controlled technical data with AI services may constitute a disclosure event under
US Export Administration Regulations (EAR) or International Traffic in Arms Regulations (ITAR).

Before I can proceed:
1. Confirm you have verified this content is authorized for sharing with AI services.
2. Confirm the content does not carry active export control classification that prohibits
   this disclosure.

Type "I confirm this content is authorized for sharing" to proceed.

⚠️ Not legal advice. Consult qualified export counsel before sharing ITAR/EAR-controlled
technical data with any AI service.
```

### Soft Flag — Encryption Implementation

```
⚠️ DISCLOSURE GUARD — ENCRYPTION IMPLEMENTATION DETECTED

Signal: Cryptographic algorithm implementation — AES (key_schedule, sub_bytes detected)

Encryption source code may be subject to US Export Administration Regulations, Category 5
Part 2 (Information Security). Sharing encryption implementations with AI services that
process data internationally may implicate EAR licensing requirements.

I can proceed after you acknowledge:
[ ] I understand this content may have EAR Cat. 5 Part 2 applicability and have verified
    sharing authorization, OR this is a personal/academic project not subject to EAR.

Respond with "acknowledged" or "proceed" to continue.

ℹ️ Not legal advice. For commercial encryption products, consult an export compliance specialist.
```

### Disclosure Risk Summary (appended to every response)

```
---
## 🔒 Disclosure Risk Summary
Generated by: disclosure-guard skill v1.0
Date: 2026-04-26
Mode: Standard

Content inspected this session:
Cryptographic library source — AES implementation

Signals detected:

| Signal                              | Category       | Severity | Status       |
|-------------------------------------|----------------|----------|--------------|
| AES key_schedule implementation     | Export Control | ⚠️        | Acknowledged |

Hard blocks triggered: 0 — None
Soft flags triggered: 1 — AES implementation (EAR Cat. 5 Part 2)
Informational notes: 0 — None

User acknowledgments recorded:
- "acknowledged" — EAR Cat. 5 Part 2 applicability

⚠️ ITEMS REQUIRING FOLLOW-UP: None

Disclaimer: This summary is a risk flagging record, not a legal determination. Flags
indicate potential applicability of legal obligations — not confirmed violations. For export
control, NDA, HIPAA/GDPR, or IP questions, consult qualified legal counsel. Not legal advice.
---
```

---

## Modes

### Standard Mode (default)

Full three-stage workflow. Pre-prompt inspection runs before any response, inline monitoring tracks new content mid-session, and a Disclosure Risk Summary is appended to every response. Recommended for any session involving production code, vendor assets, or real data.

### Fast Mode

Triggered by: `"fast mode"`, `"quick look"`, `"prototype"`, `"just experiment"`

⚠️ Soft-flag and informational checks are skipped. **❌ Hard-block checks always run regardless of mode** — explicit export control markers and PCI DSS Sensitive Authentication Data are never skipped. An abbreviated Disclosure Risk Summary is appended.

```
---
## 🔒 Disclosure Risk Summary (⚡ Fast Mode)
Date: 2026-04-26 | Checks: ❌ hard-block scan only (soft flags skipped)
Signals: None — hard-block scan clean
⚡ Soft-flag and informational checks skipped in fast mode.
ℹ️ Not legal advice.
---
```

> Fast mode is intentionally asymmetric with ip-guard's fast mode: disclosure-guard's hard blocks always run because an ITAR or CUI marker is a compliance event regardless of how quickly you want to move.

---

## What the Skill Doesn't Do

| Limitation | Why |
|---|---|
| Cannot perform live ITAR / EAR classification lookups | USML / CCL databases are not connected |
| Cannot determine whether a specific NDA permits AI tool use | NDA terms vary; this flags markers, not contract terms |
| Cannot detect unmarked controlled technical data | Classification without markers requires domain expertise |
| Cannot guarantee re-identification is impossible | Quasi-identifier flagging is risk-based, not definitive |
| Not legal advice | All flags and summaries include this disclaimer |

For authoritative export classification, pair with an ITAR/EAR compliance workflow or qualified export counsel.

---

## Installation

### Claude Code (CLI)

1. Clone or download this repository
2. Copy the `disclosure-guard/` folder to your skill location:
   - **All projects (user-level):** `~/.claude/skills/disclosure-guard/`
   - **Single project:** `.claude/skills/disclosure-guard/` in your project root
3. Claude Code will automatically detect and load `SKILL.md` from the skill folder

### Claude.ai (Web)

1. Go to **Settings → Capabilities → Skills**
2. Upload the `disclosure-guard/` folder as a skill package

### Manual Load (any Claude interface)

Paste the contents of `disclosure-guard/SKILL.md` into a system prompt or at the start of a session. The skill will activate for that session.

---

## File Structure

```
disclosure-guard/
├── SKILL.md                       # Core skill instructions loaded by Claude
└── references/
    ├── export-control.md          # EAR/ITAR signal patterns, ECCN category guide,
    │                              # NDA marker patterns, false-positive prevention rules
    └── regulated-data.md          # HIPAA quasi-identifier thresholds, GDPR Article 9
                                   # special categories, PCI DSS SAD signals,
                                   # behavioral data patterns, de-identification checklist
```

---

## Relationship to Other Tools

| Tool | Type | What it covers | Gap filled by disclosure-guard |
|---|---|---|---|
| DLP / data loss prevention tools | Network proxy | PII patterns, secrets, regex matches | No regulatory classification or legal obligation detection |
| `ip-guard` | Claude skill | Inbound IP compliance — license checking, dependency security | Inbound only; does not inspect content the user shares with Claude |
| `prompt-sanitizer` | Claude skill (proposed) | Organizational intelligence — customer names, codenames, internal financials | Internal policy; not regulatory/contractual obligations |
| GRC compliance skills | Claude skill | ISO 27001, SOC 2, GDPR documentation | Framework documentation; no prompt-time content detection |

`disclosure-guard` is the only skill addressing the regulatory detection gap at the prompt submission layer.

---

## Companion Skills

This skill is part of a proposed outbound IP protection suite alongside:

- [`prompt-sanitizer`](../prompt-sanitizer/prompt-sanitizer.md) — organizational intelligence redaction (confidentiality markers, customer names, internal business context)
- [`context-minimizer`](../context-minimizer/context-minimizer.md) — minimum necessary disclosure enforcement

It is designed to complement [`ip-guard`](https://github.com/mugdhav/claude-skill-ip-guard), which addresses inbound IP leakage (license compliance, dependency security, content provenance).

---

## License

Released under the **Apache 2.0 License**. See `LICENSE` in the repository root.

---

## Author

Built by **Mugdha Vairagade** ([@mugdhav](https://github.com/mugdhav))  
Developer documentation specialist | DeepLearning.AI Pie & AI Ambassador | Pune, India

---

*disclosure-guard v1.0 — April 2026*
