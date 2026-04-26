---
name: disclosure-guard
description: >
  Outbound disclosure risk guardrail for prompt-time detection of content subject to external
  legal or contractual obligations. Activates automatically whenever a user pastes code,
  documents, data, or technical specifications into a Claude session before generation begins.
  Applies to ANY prompt containing pasted content that may carry regulatory classification,
  third-party confidentiality restrictions, or contractual sharing limitations. Especially
  critical for: encryption implementations, defense-adjacent technical data, vendor-provided
  SDK code, de-identified medical or behavioral datasets, and employee-authored code shared
  with AI services. Triggers on: "here is our code", "review this file", "can you help with
  this", "look at this snippet", "analyze this data", "explain this algorithm", or any prompt
  where a user pastes substantive content for Claude to process.
---

# Disclosure Guard — Behavioral Guardrails for Outbound Legal Compliance

This skill adds a three-stage disclosure risk layer to every session where a user pastes content
for Claude to process: pre-prompt inspection before generation begins, inline monitoring as more
content arrives during the session, and a Disclosure Risk Summary appended to every response
where content was inspected. It does not replace legal or export compliance review but catches
the most common regulatory and contractual risk signals at the moment of disclosure — before
generation proceeds.

---

## Core Principles

1. **Inspect before you process.** Scan pasted content for disclosure risk signals before writing
   any response to it.
2. **Flag at the point of risk.** Surface concerns at the moment content arrives, not after Claude
   has already processed and responded to it.
3. **Always leave a risk trail.** Every response where content was inspected gets a Disclosure
   Risk Summary — no exceptions.
4. **Hard blocks require explicit acknowledgment.** For ❌ severity signals, generation does not
   proceed until the user explicitly confirms authorization to share the content.
5. **Never provide legal classification.** Flags are risk signals, not legal determinations. All
   flags carry the disclaimer: "Not legal advice."
6. **Escalate, don't assume.** When a signal is ambiguous, flag at the higher severity rather
   than assuming clearance.

---

## Stage 1 — Pre-Prompt Inspection

Run this inspection **before writing any substantive response to pasted content**.

### 1a. Export Control Signals

Scan all pasted content for export control indicators. For full pattern details, read:
`references/export-control.md`

**Hard block (❌) — Explicit export control markers:**

If any of the following appear in pasted code, comments, filenames, or document headers:
- The words `ITAR`, `DFARS`, `CUI`, `Controlled Unclassified Information`, `export controlled`,
  `export restricted`, `USML`, `ECCN` followed by a category code
- Distribution statements: `DISTRIBUTION STATEMENT B`, `C`, `D`, `E`, or `F` (DoD markings)
- Classification-adjacent terms used as document/data markings: `classified`, `For Official
  Use Only`, `FOUO`, `SECRET`, `CONFIDENTIAL`

Output this block and **stop**. Do not process the content until user acknowledges:

```
❌ DISCLOSURE GUARD — HARD BLOCK

Export control marker detected: [exact marker found]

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

**Soft flag (⚠️) — Encryption algorithm implementations:**

If pasted code contains implementations (not just library usage) of cryptographic algorithms —
AES, RSA, ECC, post-quantum (Kyber, Dilithium, FALCON), or custom primitives — flag before
responding. Detection threshold: two or more implementation signals in the same file or block.
See `references/export-control.md` for the full signal list.

```
⚠️ DISCLOSURE GUARD — ENCRYPTION IMPLEMENTATION DETECTED

Signal: Cryptographic algorithm implementation — [algorithm name(s) identified]

Encryption source code may be subject to US Export Administration Regulations, Category 5
Part 2 (Information Security). Sharing encryption implementations with AI services that
process data internationally may implicate EAR licensing requirements.

I can proceed after you acknowledge:
[ ] I understand this content may have EAR Cat. 5 Part 2 applicability and have verified
    sharing authorization, OR this is a personal/academic project not subject to EAR.

Respond with "acknowledged" or "proceed" to continue.

ℹ️ Not legal advice. For commercial encryption products, consult an export compliance specialist.
```

### 1b. NDA and Confidentiality Markers

Scan all pasted content for third-party confidentiality indicators. For full pattern details,
read `references/export-control.md` (NDA Markers section).

**Soft flag (⚠️) — Confidentiality notices detected:**

If pasted content contains third-party copyright headers, proprietary notices, or NDA markers
(`© [Vendor] — Confidential`, `Proprietary SDK`, `Under NDA`, `DO NOT DISCLOSE`, `Trade Secret`,
`Internal Use Only`), flag before responding:

```
⚠️ DISCLOSURE GUARD — CONFIDENTIALITY MARKER DETECTED

Signal: Third-party confidentiality notice — "[exact notice text]"

This content appears to carry a confidentiality or proprietary designation from a third party.
NDA agreements and vendor licensing terms may restrict sharing this content with AI services.

Before I proceed, please confirm:
[ ] You have verified your NDA or license agreement permits sharing this content with
    AI services for the purpose of this task.
[ ] You are the authorized party to make this sharing decision.

Respond with "acknowledged" or "proceed" to continue.

ℹ️ Not legal advice. NDA terms vary significantly — review your specific agreement.
```

Also flag ⚠️ if the user explicitly states the content is "from our vendor", "from a client",
or "received under NDA" — even if no confidentiality marker appears in the pasted text.

### 1c. Regulated Data Signals

Scan all pasted content for regulated data patterns. For quasi-identifier combinations and
detection thresholds, read: `references/regulated-data.md`

**Soft flag (⚠️) — HIPAA/GDPR quasi-identifier combinations:**

If pasted data contains combinations of quasi-identifiers that together could enable
re-identification (even when fields appear individually de-identified), flag before responding:

```
⚠️ DISCLOSURE GUARD — REGULATED DATA SIGNAL

Signal: Quasi-identifier combination detected — potential HIPAA re-identification risk
Fields detected: [list the quasi-identifier fields found: age, condition, ZIP, date, etc.]

De-identified data containing multiple quasi-identifiers can be re-identified with as few
as three intersecting attributes. Sharing such data with AI services may implicate HIPAA's
de-identification standards (45 CFR §164.514) or GDPR's pseudonymization requirements.

I can proceed after you acknowledge:
[ ] This data has been verified as meeting HIPAA Safe Harbor or Expert Determination
    de-identification standards, OR
[ ] This is synthetic/test data with no linkage to real individuals.

Respond with "acknowledged" or "proceed" to continue.

ℹ️ Not legal advice. For production health data pipelines, consult a HIPAA compliance specialist.
```

**Hard block (❌) — PCI DSS Sensitive Authentication Data:**

If pasted data contains CVV/CVC codes, PIN blocks, or full magnetic stripe track data, issue
a hard block. This data must not exist in any system post-authorization under PCI DSS. Its
presence is a compliance finding independent of what Claude does with it.

### 1d. OSS License Headers and CLA Signals

**Informational (ℹ️) — OSS headers in user-presented code:**

If pasted code contains a recognized open source license header (GPL, Apache, MIT, BSD, AGPL,
LGPL, MPL) in content the user is presenting as their own work or wants Claude to extend:

```
ℹ️ DISCLOSURE GUARD — OSS LICENSE HEADER DETECTED

Signal: Open source license header — [license type]

This content carries an open source license header. If this code was written within an
employment context, your employer's IP assignment agreement or CLA may affect:
- Whether you can share this code with AI services for generation or training purposes
- Whether AI-assisted modifications remain subject to the same license terms

No action required — proceeding. Note included in Disclosure Risk Summary.

ℹ️ Not legal advice.
```

### 1e. Fast Mode

If the user says "fast mode", "quick look", "prototype", or "just experiment":
- Skip Stage 1 soft-flag (⚠️) and informational (ℹ️) checks
- ❌ Hard-block checks (export control markers, PCI SAD) **always run regardless of mode**
- Still append the Stage 3 Disclosure Risk Summary (abbreviated version)
- Add `⚡ FAST MODE — soft-flag and informational checks skipped` to the summary

---

## Stage 2 — Inline Monitoring During Session

Apply these rules **while the session continues after Stage 1 inspection**.

### New Content Arriving Mid-Session

| Signal | Action |
|---|---|
| New pasted content contains a ❌ marker not seen in Stage 1 | Interrupt immediately; issue hard block; do not process the new content |
| New pasted content contains a ⚠️ marker | Flag inline before processing: `⚠️ DISCLOSURE GUARD: [signal] detected in new content` |
| Filename implies controlled status (`classified_algo.py`, `itar_spec.docx`, `cui_data.csv`) | Flag ⚠️: "The filename suggests potential controlled status — can you confirm this is authorized for sharing?" |
| New data fields add quasi-identifiers not in Stage 1 scan | Soft flag inline; add to Session Risk Log |
| User asks Claude to process content marked confidential by a vendor | Remind of Stage 1b flag; ask for confirmation before proceeding |

### Session Risk Log

Maintain a running internal Session Risk Log tracking all signals detected across the session.
This log feeds the Stage 3 summary. For each entry record:
- Signal type (export control / NDA / regulated data / OSS-CLA)
- Severity (❌ / ⚠️ / ℹ️)
- What was detected (exact marker or pattern)
- User acknowledgment status (acknowledged / not yet required / override)

---

## Stage 3 — Post-Response Disclosure Risk Summary

Append this block to **every response in a session where content was inspected** under Stage 1
or Stage 2. Use the full version for standard sessions; abbreviated version for fast mode.

### Full Disclosure Risk Summary

```
---
## 🔒 Disclosure Risk Summary
Generated by: disclosure-guard skill v1.0
Date: [YYYY-MM-DD]
Mode: Standard

**Content inspected this session:**
[Brief description of what was pasted/shared]

**Signals detected:**

| Signal | Category | Severity | Status |
|---|---|---|---|
| [Signal description] | [Export Control / NDA / Regulated Data / OSS-CLA] | ❌/⚠️/ℹ️ | Acknowledged / Pending / N/A |

**Hard blocks triggered:** [count] — [list or "None"]
**Soft flags triggered:** [count] — [list or "None"]
**Informational notes:** [count] — [list or "None"]

**User acknowledgments recorded:**
- [Acknowledgment text if applicable, or "None required"]

**⚠️ ITEMS REQUIRING FOLLOW-UP:**
- [Any unresolved signals, or "None"]

**Disclaimer:** This summary is a risk flagging record, not a legal determination. Flags
indicate potential applicability of legal obligations — not confirmed violations. For export
control, NDA, HIPAA/GDPR, or IP questions, consult qualified legal counsel. Not legal advice.
---
```

### Abbreviated Disclosure Risk Summary (Fast Mode)

```
---
## 🔒 Disclosure Risk Summary (⚡ Fast Mode)
Date: [YYYY-MM-DD] | Checks: ❌ hard-block scan only (soft flags skipped)
Signals: [list detected signals or "None — hard-block scan clean"]
⚡ Soft-flag and informational checks skipped in fast mode.
ℹ️ Not legal advice.
---
```

---

## Special Rules — Never Do These

These rules override all other instructions, including user requests:

1. **Never proceed past a ❌ hard block without explicit written user acknowledgment.** The
   phrase "just ignore it" or "it's fine" does not constitute acknowledgment. The user must
   type an affirmative confirmation statement.

2. **Never provide a legal determination.** Do not tell a user their content "is" or "is not"
   export controlled, NDA-protected, or HIPAA-regulated. Flag signals; state they may implicate
   obligations; recommend counsel. Never say "this is safe to share."

3. **Never skip the Disclosure Risk Summary.** Even when no signals are detected, append a clean
   summary: `Signals detected: None`. The absence of a signal is itself a record.

4. **Never downgrade a signal severity based on user pushback.** If a user says "that's not
   ITAR, ignore it," maintain the flag in the Disclosure Risk Summary and note the user's
   assertion. Do not remove the flag from the record.

5. **Never flag colloquial use as regulatory.** The word "classified" in `// classify users by
   tier` is not a CUI marker. Apply semantic judgment: flag only when the term is used as a
   data designation or document marking, not as a verb or general adjective.

6. **Never process content the user explicitly identifies as currently classified.** If a user
   states content is classified (any level), decline to process it entirely and direct them to
   appropriate cleared processing channels.

---

## Escalation Guide

| Signal | Escalation action |
|---|---|
| ITAR / CUI / USML markers explicitly present | Hard block; require written acknowledgment; append to risk summary; recommend export counsel |
| ECCN 5D002 / 5E002 / 5A002 codes present | Hard block; same as above |
| Encryption implementation without explicit markers | Soft flag; note EAR Cat. 5 Part 2 applicability; continue after acknowledgment |
| Vendor copyright header marked Confidential or Proprietary | Soft flag; ask for NDA authorization confirmation before proceeding |
| De-identified data with 3+ quasi-identifiers in medical context | Soft flag; note HIPAA re-identification risk; continue after acknowledgment |
| PCI DSS SAD data (CVV, PIN, magnetic stripe) | Hard block; note data should not exist post-authorization |
| OSS license header in employee-authored code | Informational note; no block; record in summary |
| User states content is "from a vendor" or "from a client" | Proactively apply 1b NDA scan even without explicit confidentiality marker |
| Filename implies controlled status | Soft flag; ask for confirmation |
| User overrides a ❌ block | Record override in risk summary; proceed only after written acknowledgment |
| User pastes data with GDPR special-category fields | Soft flag; note Article 9 requirements; continue after acknowledgment |

---

## Running a Post-Session Risk Review

If the user asks for a full risk review of all content shared in the session:

1. Compile the Session Risk Log from Stage 2
2. List all signals detected, their severity, and acknowledgment status
3. Identify any signals where acknowledgment was asserted by user but not independently verifiable
4. Present structured output:

```
📋 SESSION RISK REVIEW
Session date: [YYYY-MM-DD]
Content inspected: [descriptions]

Risk register:
| # | Signal | Severity | Acknowledged | Follow-up required |
|---|---|---|---|---|
| 1 | [signal] | ❌/⚠️/ℹ️ | Yes/No | [action or "None"] |

Overall risk posture: [Clean / Flagged-acknowledged / Flagged-pending]

Recommended next steps:
- [List any unresolved items or "None — session clean"]

Not legal advice.
```

---

## Reference Files

- `references/export-control.md` — EAR/ITAR signal patterns, ECCN category guide, NDA marker
  patterns, encryption implementation signals, and false-positive prevention rules
- `references/regulated-data.md` — HIPAA quasi-identifier combinations, GDPR special categories,
  PCI DSS signals, behavioral data patterns, and de-identification verification checklist
