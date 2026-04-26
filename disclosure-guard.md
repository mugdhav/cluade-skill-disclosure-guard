# disclosure-guard

**Outbound IP leakage prevention through regulatory and contractual obligation detection at prompt submission time.**

---

## What Is This?

`disclosure-guard` is a Claude skill that detects whether content a user is about to share with Claude may be subject to external legal or contractual obligations — and flags it before generation proceeds.

Where `prompt-sanitizer` is driven by internal policy (what your organization considers sensitive), `disclosure-guard` is driven by **external legal obligations**: export control law, NDA commitments, regulated data categories, and open source contribution agreement restrictions.

The distinction matters: internal policy violations are a business risk. External legal violations are a compliance and liability risk.

---

## Why This Skill Exists

AI coding assistants are increasingly used on production codebases, sensitive documents, and regulated data. Sharing this content with a third-party AI service can constitute a legal disclosure event — one that users may not recognize as such:

1. **Export control (EAR/ITAR).** Encryption source code, cryptographic algorithms, and defense-adjacent technology may be subject to US Export Administration Regulations or International Traffic in Arms Regulations. Sharing controlled technical data with a foreign AI service (or even a US service processing internationally) can constitute an export violation.

2. **NDA-protected material.** Code or documents annotated with third-party confidentiality notices (vendor SDKs marked proprietary, client-provided specifications under mutual NDA) may be contractually restricted from being shared with AI tooling.

3. **Regulated data beyond obvious PII.** HIPAA and GDPR protect categories of data that don't look like PII on the surface — de-identified medical records that could be re-identified in context, behavioral data tied to inferred health conditions, financial data subject to PCI DSS.

4. **Enterprise OSS contribution agreement restrictions.** Some enterprise open source contribution agreements (CLAs, DCOs) or employer IP assignment clauses contractually restrict what code an employee may share with AI services for generation or training purposes.

No public Claude skill currently addresses any of these at prompt submission time. The GRC-focused skills that exist address compliance framework documentation — not real-time detection of regulated content in prompts.

---

## What the Skill Checks For

### Pre-Prompt Inspection

| Signal | Action |
|---|---|
| Encryption algorithm implementations (AES, RSA, ECC, post-quantum) | Flag potential EAR Category 5 Part 2 (Information Security) applicability; recommend export control review before sharing |
| Defense-adjacent keywords in code or comments (`ITAR`, `DFARS`, `classified`, `CUI`, `export controlled`) | Hard flag; pause and require user acknowledgment before proceeding |
| Third-party confidentiality notices in pasted code (`© [Vendor] — Confidential`, `Proprietary SDK`, `Under NDA`, `DO NOT DISCLOSE`) | Flag NDA marker; ask user to confirm they have authorization to share |
| De-identified data with quasi-identifiers that could enable re-identification (combinations of age, condition, location, date in medical context) | Flag potential HIPAA re-identification risk |
| OSS license headers in code the user is presenting as their own work | Flag potential IP ownership question; note this may be relevant to CLA/employer IP assignment obligations |

### Severity Levels

- **❌ Hard block** — Explicit export control markers, ITAR/CUI designations. Requires explicit user acknowledgment and confirmation of authorization before generation proceeds.
- **⚠️ Soft flag** — NDA notices, potential EAR-relevant technical content, quasi-identifier combinations. Flags for user review; generation can continue after acknowledgment.
- **ℹ️ Informational** — OSS license headers, enterprise CLA considerations. Notes without blocking.

---

## What This Skill Doesn't Do

| Limitation | Why |
|---|---|
| Cannot perform live ITAR/EAR classification lookups | USML/CCL databases are not connected |
| Cannot determine whether a specific NDA permits AI tool use | NDA terms vary; this flags markers, not contract terms |
| Cannot detect unmarked controlled technical data | Classification without markers requires domain expertise |
| Not legal advice | All flags include this disclaimer |

For authoritative classification, pair with an ITAR/EAR compliance workflow or qualified export counsel.

---

## Relationship to Existing Tools

| Tool | Type | What it covers | Gap |
|---|---|---|---|
| Sushegaad GRC skill | Skill | ISO 27001, SOC 2, GDPR/HIPAA compliance docs | No prompt-time detection of regulated content |
| ai-legal-claude | Skill | NDA generation and contract review | Reviews NDAs you give Claude; doesn't detect NDA-marked content in your prompts |
| AegisGate | Proxy | PII/secrets pattern matching | No regulatory classification or legal obligation detection |

`disclosure-guard` is the only proposed tool addressing the regulatory detection gap at the prompt submission layer.

---

## Companion Skills

This skill is part of a proposed outbound IP protection suite alongside:

- [`prompt-sanitizer`](../prompt-sanitizer/prompt-sanitizer.md) — organizational intelligence redaction (confidentiality markers, customer names, internal business context)
- [`context-minimizer`](../context-minimizer/context-minimizer.md) — minimum necessary disclosure enforcement

It is designed to complement [`ip-guard`](../ip-guard/SKILL.md), which addresses inbound IP leakage (license compliance, dependency security, content provenance).

---

## Status

Proposal — not yet implemented as a full `SKILL.md`.
