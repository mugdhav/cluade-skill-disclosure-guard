# Regulated Data Reference

This reference is used by disclosure-guard during Stage 1c (Regulated Data Signals) to
identify patterns indicating HIPAA-protected health information, GDPR special-category data,
PCI DSS cardholder data, and other regulated data categories that may not be immediately
recognizable as regulated when de-identified or combined.

---

## Part 1 — HIPAA Quasi-Identifier Combinations

### Background: De-identification vs. Re-identification Risk

HIPAA's Privacy Rule (45 CFR §164.514) provides two paths to de-identification:
- **Safe Harbor:** Remove the 18 specific identifiers listed in §164.514(b)(2)
- **Expert Determination:** A statistician certifies re-identification risk is very small

**The critical insight:** De-identified data can become re-identifiable when multiple
quasi-identifiers — fields that are individually non-identifying — are combined. Research
has demonstrated that 87% of Americans can be uniquely identified using only three fields:
ZIP code, date of birth, and sex.

### Quasi-Identifier Fields

These fields are not individually identifying but become high-risk in combination:

| Quasi-identifier | Examples in data |
|---|---|
| Age / age range | `age: 34`, `age_group: 30-35`, `DOB: [year only]` |
| Date (non-DOB) | `admission_date`, `discharge_date`, `visit_date`, `encounter_date` |
| Geographic sub-region | ZIP code, city, county, census tract, coordinates |
| Sex / gender | `sex: M`, `gender: female` |
| Race / ethnicity | `race: White`, `ethnicity: Hispanic` |
| Medical condition | `diagnosis: diabetes`, ICD-10 codes |
| Procedure / treatment | `procedure: appendectomy`, CPT codes |
| Medication | `medication: metformin`, NDC codes |
| Payer / insurance type | `insurance: Medicare`, `payer_type: Medicaid` |
| Occupation | `occupation: teacher` |
| Rare disease indicator | Any low-prevalence condition (prevalence < 1 in 10,000) |
| Disability status | `disability: mobility impairment` |
| Body measurements | Height, weight, BMI in medical context |

### Flag Thresholds

| Combination | Severity |
|---|---|
| 4 or more quasi-identifiers in the same dataset | ❌ Hard block |
| 3 quasi-identifiers where one is a medical condition, diagnosis, or treatment | ⚠️ Soft flag |
| 2 quasi-identifiers where one is a rare disease indicator | ⚠️ Soft flag |
| Any quasi-identifier combination with geographic precision at census-tract level or finer | ⚠️ Soft flag |
| Single quasi-identifier in an obvious medical dataset context | ℹ️ Informational |

### HIPAA's 18 Safe Harbor Identifiers

If ANY of these appear in pasted data, flag at ⚠️ regardless of other quasi-identifiers —
their presence means de-identification is not complete:

1. Names
2. Geographic data smaller than state (street address, city, county, full ZIP — note: first
   3 digits of ZIP permitted if population > 20,000)
3. Dates (except year) — birth dates, admission dates, discharge dates, death dates
4. Phone numbers
5. Fax numbers
6. Email addresses
7. Social Security numbers
8. Medical record numbers
9. Health plan beneficiary numbers
10. Account numbers
11. Certificate / license numbers
12. Vehicle identifiers / serial numbers
13. Device identifiers / serial numbers
14. Web URLs
15. IP addresses
16. Biometric identifiers (fingerprints, voice prints)
17. Full-face photographs
18. Any other unique identifying number or characteristic

### Common Dataset Patterns That Trigger Detection

**Clinical trial data:**
- Multiple rows with `patient_id`, `age`, `treatment_arm`, `outcome`
- Flag: quasi-identifier combination (age + treatment + outcome in clinical context)

**EHR export / medical records:**
- Columns like `DOB_year`, `diagnosis_code`, `zip3`, `visit_count`
- Flag: even 3-digit ZIP + diagnosis + year is re-identifiable for rare conditions

**Claims data:**
- `member_id`, `claim_date`, `procedure_code`, `provider_npi`, `amount_paid`
- Flag: claim date + procedure code + provider NPI creates a re-identification vector

**Mental health / behavioral data:**
- Any dataset with condition labels: `depression`, `anxiety`, `PTSD`, `bipolar`,
  `schizophrenia`, `substance_use`
- Mental health records have additional sensitivity under HIPAA's psychotherapy notes
  rule (45 CFR §164.524)

**Genomic data:**
- Any dataset with `SNP`, `variant`, `genotype`, `allele`, `genome` fields
- Genomic data is inherently re-identifiable; no combination threshold applies — flag
  immediately at ⚠️

---

## Part 2 — GDPR Special Category Data

GDPR Article 9 defines "special categories of personal data" requiring enhanced protection.
These categories trigger a ⚠️ soft flag when present in pasted data, even in pseudonymized form.

| GDPR special category | Examples in data |
|---|---|
| Racial or ethnic origin | `ethnicity`, `race`, `national_origin` fields with actual values |
| Political opinions | `political_party`, `voting_history`, `political_affiliation` |
| Religious or philosophical beliefs | `religion`, `faith`, `denomination` |
| Trade union membership | `union_member`, `union_name` |
| Genetic data | Genomic, SNP, or genetic variant fields |
| Biometric data (for identification) | Facial recognition vectors, fingerprint hashes, voice prints |
| Health data | Medical conditions, diagnoses, treatment records, health metrics |
| Sex life or sexual orientation | `sexual_orientation`, sensitive relationship status fields |
| Criminal convictions and offences | `criminal_record`, `conviction`, `arrest_record` |

**Minimum flag trigger:** Any dataset with a GDPR special category field AND any identifiable
or quasi-identifiable subject reference (even a pseudonymous ID) triggers ⚠️.

**GDPR lawful basis note:** Processing special category data requires both a lawful basis
under Article 6 and an explicit condition under Article 9(2). Sharing such data with an AI
service may trigger Article 9(2)(a) (explicit consent) or Article 9(2)(j) (scientific
research) requirements.

---

## Part 3 — PCI DSS Cardholder Data

### Primary Account Numbers (PANs)

Flag ⚠️ if pasted data contains patterns matching payment card formats, even if masked.

**PAN format signals:**
- 16-digit numbers starting with 4 (Visa), 51–55 (Mastercard), or with spacing/dashes
  consistent with card number formatting
- 15-digit numbers starting with 34 or 37 (American Express)
- Partially masked PANs (`4111 **** **** 1111`) — these still indicate PCI DSS scope

**Cardholder data elements:**

| Element | PCI DSS classification |
|---|---|
| Full PAN | Cardholder Data — must be protected at all times |
| Cardholder name + PAN | Cardholder Data |
| Expiration date + PAN | Cardholder Data |
| CVV / CVC / CVV2 / CID | Sensitive Authentication Data (SAD) — must never be stored post-auth |
| PIN / PIN block | SAD — must never be stored post-auth |
| Full magnetic stripe data | SAD — must never be stored post-auth |

**Sensitive Authentication Data (SAD) = ❌ Hard Block:**

CVV, PIN, and full magnetic stripe data must NEVER be stored under PCI DSS, even in encrypted
form. If these appear in pasted data, issue a hard block. The data's presence in any system
post-authorization is already a PCI DSS finding independent of what the user does with it in
Claude.

### PCI DSS Context Signals (flag even without actual card numbers)

If pasted code or data contains these in a financial processing context:
- `cvv`, `cvc`, `cvv2`, `card_verification`
- `track_data`, `track1`, `track2` (magnetic stripe tracks)
- `pin_block`, `encrypted_pin`
- References to PCI DSS compliance levels, cardholder data environments (CDE), or
  merchant category codes in a data-handling context

---

## Part 4 — Financial Regulated Data

### GLBA / FCRA Signals (ℹ️ Informational)

Flag ℹ️ when pasted data includes:
- `credit_score`, `FICO`, `VantageScore`
- `loan_application`, `mortgage_data`, `income_verification`
- SSN combined with financial account data
- `consumer_report`, `credit_report` data

### SOX-Relevant Financial Data (ℹ️ Informational)

Flag ℹ️ when pasted data or code includes:
- Internal financial controls documentation marked as audit-relevant
- General ledger entries, financial statement data, internal audit findings
- Code for financial reporting systems with references to material accounts

---

## Part 5 — Behavioral and Inferred Data

These data types may not be directly regulated but carry significant re-identification and
sensitivity risk. Flag ⚠️ when present in combination with quasi-identifiers.

**Location-behavioral combinations:**
- GPS trace data (even anonymized `user_id` + lat/lon + timestamp is highly re-identifiable)
- `home_location` + `work_location` derived fields
- Mobility patterns with temporal granularity finer than daily

**Health-inferred behavioral data:**
- Fitness tracker exports: `steps`, `heart_rate`, `sleep_stage`, `SpO2` with timestamps
  (wearable health data is HIPAA-adjacent for covered entities)
- Mental health app data: mood tracking, therapy session metadata, crisis intervention logs

**Financial behavioral patterns:**
- Transaction records with merchant category codes (MCCs can reveal health conditions,
  political views, or religious affiliation from spending patterns)

---

## Part 6 — De-identification Verification Checklist

When a user asserts their data is already de-identified, suggest they verify:

**HIPAA Safe Harbor path:**
- [ ] All 18 Safe Harbor identifiers removed
- [ ] ZIP codes reduced to 3-digit prefix (and population > 20,000 for those prefixes)
- [ ] All dates reduced to year only (individuals over 89 must be aggregated to "90+")
- [ ] No residual unique identifying characteristics

**Expert Determination path:**
- [ ] A qualified statistical expert has assessed re-identification risk
- [ ] The expert's opinion is documented
- [ ] The methodology is defensible under 45 CFR §164.514(b)(1)

**GDPR Anonymization path (stricter than HIPAA):**
- [ ] Data cannot be re-identified by the controller or any third party
- [ ] Pseudonymized data (where a re-identification key exists) is NOT anonymous under GDPR
- [ ] Aggregation thresholds applied (typically k-anonymity ≥ 5)

---

## When in Doubt

If a dataset is ambiguous after consulting this reference:
1. Flag at ⚠️ and describe what was detected
2. Ask the user: "Can you confirm this data has been de-identified and does not link to
   real individuals?"
3. Add to the Disclosure Risk Summary under "Items Requiring Follow-Up"
4. For HIPAA questions: refer to HHS Office for Civil Rights
5. For GDPR questions: refer to the relevant supervisory authority or the European Data
   Protection Board
6. For PCI DSS questions: refer to the PCI Security Standards Council

This reference supports risk detection, not legal analysis. For regulated data handling in
production systems, consult a qualified compliance specialist.
