# Audit Brief: Self-Hosted Family Medical Records System

**Version:** 0.1 (pre-implementation)
**Status:** Architecture proposed, nothing built. Seeking independent review before writing code.
**Language note:** This document is in English so that any reviewing model or human can work with it. The target UI and analyte dictionary are Russian-language.

---

## 0. What this document is for

We want an adversarial review of a proposed architecture **before** implementation begins. We are explicitly asking reviewers to:

1. Find design flaws we have missed
2. Find open-source projects we have missed on GitHub
3. Challenge decisions we have made, especially the ones we flag as uncertain
4. Tell us if the whole approach is wrong and something simpler would do

**We are not looking for validation.** If the honest answer is "this is over-engineered, use a spreadsheet," say that and defend it.

---

## 1. Problem statement

A family of four accumulates paper lab results from Kazakhstani laboratories, in Russian, over multiple years. Currently these exist as loose paper and phone photos. There is no way to answer questions like "how has our daughter's hemoglobin moved over the last three years" or "what were her ferritin values before and after we started the iron supplement."

### Functional requirements

| # | Requirement |
|---|---|
| R1 | Ingest photographed lab results via a low-friction channel (phone camera → send) |
| R2 | Extract individual analyte values, units, and printed reference ranges into structured storage |
| R3 | Attribute each document to the correct family member |
| R4 | Track longitudinal trends per analyte per person across years and across different laboratories |
| R5 | Ingest supplement/vitamin packaging photos; record who takes what, dose, and date range |
| R6 | Expose the data for viewing (dashboard first, custom web/mobile app later) |
| R7 | Never write unverified extracted data to the database |

### Non-functional requirements

| # | Requirement |
|---|---|
| N1 | Data concerns minors and is medically sensitive; privacy is a hard constraint, not a preference |
| N2 | Must be maintainable by one person part-time |
| N3 | Must survive the operator losing interest for six months and coming back |
| N4 | The system must not interpret results or offer medical guidance |

### Explicit non-goals

- Diagnosis, interpretation, or clinical decision support
- FHIR interoperability or integration with any healthcare provider
- Multi-tenant use, other families, or any form of public deployment

---

## 2. Existing infrastructure

- HP MicroServer Gen8, Docker, Tailscale, on a home network
- Operator is technical, comfortable with Docker, SQL, and n8n; not a full-time software engineer
- Prior experience with a `parse → echo → confirm` bot workflow pattern

---

## 3. Proposed architecture

```
Telegram Bot  ──webhook──►  n8n  ──►  Vision LLM (JSON schema output)
                             │
                             ├──►  analyte normalization layer
                             │
                             ├──►  CONFIRMATION STEP (human in the loop)
                             │
                             ├──►  PostgreSQL
                             └──►  object/file store (original images)
                                        │
                             PostgreSQL ─┴─►  Metabase/Grafana  ──►  browser
```

### Component choices and rationale

| Component | Choice | Rationale |
|---|---|---|
| Ingest | Telegram Bot API | Zero install, works from any phone, free, trivially scriptable |
| Orchestration | n8n (self-hosted) | Visual workflow, existing Telegram/Postgres/LLM nodes, low maintenance burden for a part-time operator |
| Extraction | Vision LLM with strict JSON schema | Classical OCR (Tesseract) performs poorly on Russian-language lab forms with tabular layouts |
| Storage | PostgreSQL | Relational queries over time series per analyte; JSONB available where needed |
| Presentation | Metabase or Grafana initially | Dashboards in hours, no frontend code; defer Next.js until data volume justifies it |
| Hosting | Home server + Tailscale | No public endpoint for PHI concerning minors |

### Data model (proposed)

```
persons(id, name, birth_date, sex)

documents(id, person_id, lab_name, collected_at, reported_at,
          image_path, raw_llm_json, confirmed_at, confirmed_by)

observations(id, document_id, person_id, analyte_code,
             value_num, value_text, unit,
             ref_low, ref_high, ref_text,     -- as printed on THIS document
             collected_at)

analytes(code, name_ru, name_en, synonyms[], canonical_unit,
         value_type)                          -- numeric | categorical | titer

unit_conversions(from_unit, to_unit, analyte_code, multiplier)

supplements(id, brand, product_name, composition_jsonb, image_path)

intakes(id, person_id, supplement_id, dose, unit, frequency,
        started_at, ended_at)

quarantine(id, document_id, raw_name, raw_value, raw_unit, resolved_at)
```

**Design decisions we consider load-bearing:**

- **One row per analyte, not one row per document.** This is the single most important decision. It is what makes R4 possible.
- **Reference ranges stored per observation, copied verbatim from the document.** Lab-specific, age-specific, sex-specific ranges vary. A global reference table applied to a child produces false abnormality flags.
- **Unrecognized analytes go to `quarantine`, never to `observations`.** Silent best-guess mapping is how longitudinal data quietly rots.
- **`confirmed_at` is NOT NULL-checked before any read path uses a document.** Unconfirmed extractions are inert.
- **Original images are the source of truth; the database is derived.** Any extraction can be re-run.

---

## 4. Prior art review (already completed — please do not repeat, but do challenge)

We searched GitHub and examined source, not just READMEs.

| Repository | Stars | Verdict | Evidence |
|---|---|---|---|
| [`fastenhealth/fasten-onprem`](https://github.com/fastenhealth/fasten-onprem) | 2794 | **Rejected** — archived/abandoned | Repository archived; also FHIR-provider-aggregation oriented, not photo ingest |
| [`OpenHealthForAll/open-health`](https://github.com/OpenHealthForAll/open-health) | 3934 | **Partially reusable** | `prisma/schema.prisma` stores everything in `HealthData { type String, data Json }` — no relational model, longitudinal queries impractical. **However**, `src/lib/health-data/parser/schema.ts` (2514 lines) defines **312 analytes** as canonical snake_case keys with synonyms embedded in Zod `.describe()` strings, e.g. `alt → "ALT (SGPT), Alanine Aminotransferase"`. `parser/prompt.ts` contains three extraction prompts with explicit image/text cross-validation rules and an explicit instruction not to mistake reference ranges for results (Korean-specific: `참고기준치`) |
| [`health-assistant-io/health-assistant`](https://github.com/health-assistant-io/health-assistant) | 3 | **Best schema reference** | `backend/app/models/biomarker_model.py`: `Unit(symbol, base_unit_id, conversion_multiplier)`, `BiomarkerDefinition(slug, coding_system, code, aliases JSONB, preferred_unit_id)`, `BiomarkerReferenceRange(biomarker_id, sex, age_min, age_max, unit_id, low, high, text)`, `Laboratory`. Also `integration_proposal.py` — the "AI proposes, never writes" claim is reflected in the data model, not just the README. Beta, 3 stars, heavy stack — reference only |
| [`Logulokesh/KinAI-CareVault`](https://github.com/Logulokesh/KinAI-CareVault) | 5 | **Workflow structure only** | Closest stack match (Telegram + n8n + PostgreSQL + Ollama). `CareVault.sql` stores lab results as `test_results TEXT` and `abnormal_values TEXT` — free text, one row per document. **This breaks R4 entirely.** `n8nConfig/KinAICarVaultDocument.json` (18 nodes) writes LLM output directly to Postgres with **no confirmation step**; the Telegram message afterward is a notification, not a gate. Models: MedGemma + Mistral via Ollama |
| [`giovi321/asclepius`](https://github.com/giovi321/asclepius) | 1 | Not examined in depth | OCR + LLM + RAG + DICOM, TypeScript |
| [`sriraam-balaji/medical-history-rag`](https://github.com/sriraam-balaji/medical-history-rag) | 0 | Not examined in depth | Supabase + Gemini family archive |
| [`LifeValue/HealthWallet.me`](https://github.com/LifeValue/HealthWallet.me) | 69 | Not examined in depth | Flutter, FHIR R4, on-device AI, provider aggregation |

**Search methodology used** (so reviewers can find gaps in it): GitHub repository search with `in:name,description` plus star thresholds; `topic:` searches (`personal-health-record`, `medical-records` + `self-hosted`); targeted code search within identified repos; direct `raw.githubusercontent.com` fetches for large files.

**Notable negative result:** searches for LOINC mapping / lab test name normalization libraries returned nothing usable. If a maintained open-source analyte synonym dictionary exists — especially one with Russian-language coverage — we have not found it, and finding one would be the single highest-value contribution a reviewer could make.

---

## 5. Known weaknesses — we are aware of these, tell us if we are wrong about them

### W1. The analyte normalization layer is the whole ballgame and we are hand-rolling it

Mapping `Гемоглобин` / `HGB` / `Hb` / `Гемоглобин (HGB)` to one canonical code, with unit conversion (cholesterol mg/dL vs mmol/L differs by 38.67×), is where comparable projects fail. Our plan is to seed from OpenHealth's 312 analytes, translate to Russian, and extend manually against real Kazakhstani lab forms.

**Open question:** Is there a better seed source? LOINC has official Russian translations of questionable coverage. Is mapping to LOINC codes worth the effort for a four-person family system, or is it premature standardization?

### W2. Cloud LLM vs local model is unresolved and it is a privacy-vs-accuracy trade

Sending photographed lab results of a minor to a third-party API conflicts with N1. Running MedGemma or a similar model locally on a MicroServer Gen8 conflicts with extraction quality on Russian-language forms, and possibly with the hardware.

**Open question:** Has anyone benchmarked local vision models on Russian/Cyrillic tabular lab forms? Is a hybrid viable — local model first, cloud only for low-confidence extractions, with explicit per-document consent? Does redacting the patient name before upload meaningfully change the privacy calculus, or is that self-deception given the medical content itself is the sensitive part?

### W3. The confirmation step may not survive contact with reality

Confirming 15–20 values per document via Telegram buttons is tedious. Our concern is that after ten documents the operator will start tapping "✅ correct" without reading, at which point the safety property is theatre.

**Open question:** Is there a better interaction design? Options considered: confirm only values the model flags as low-confidence; confirm only out-of-range values; batch confirmation with a web form instead of chat buttons. Each weakens the guarantee differently. Which trade is right?

### W4. Reference range storage — we may be contradicting ourselves

We store ranges per observation, verbatim from the document (Section 3). But `health-assistant` models them as a separate table keyed by sex and age. These are not the same thing, and we have not fully reconciled them.

Our current thinking: per-observation is correct as the primary record, and a global table is only a fallback for documents where the lab printed no range. **Open question:** is that right, or does it create a two-source-of-truth problem?

### W5. Supplement packaging extraction is harder than lab extraction and we have hand-waved it

Supplement labels are multilingual, use inconsistent units (IU vs µg vs mg), list actives and excipients together, and often put the composition table in 5pt type on a curved surface.

**Open question:** Is barcode/GTIN lookup against an open product database a better primary path, with photo extraction only as fallback? Do usable open supplement databases exist outside the US?

### W6. n8n may be the wrong orchestrator

n8n is fast to build in and easy to break silently. Workflow JSON is awkward to version-control and diff. A 200-line Python script with `python-telegram-bot` might be more maintainable over N3 (six-month absence, coming back cold).

**Open question:** For a system this size, does n8n's visual advantage outweigh the maintainability cost? Reviewers who have maintained n8n workflows for more than a year — we want to hear from you specifically.

### W7. No plan for correcting historical errors

If we discover in month eight that a unit conversion factor was wrong, hundreds of observations are silently wrong. We store `raw_llm_json` and original images, so reprocessing is theoretically possible, but we have designed no migration or re-extraction path.

### W8. Multi-page and multi-document photos

A single lab report can span pages; a user will photograph several at once. We have no design for grouping pages into one document, or splitting a photo containing two documents.

### W9. Person attribution is fragile

Matching the printed patient name to a family member will fail on transliteration variants, name changes, and forms where the name is handwritten or absent. Silent misattribution puts one person's values on another person's chart — arguably the worst failure mode in the entire system, and worse than not recording the data at all.

### W10. No threat model has been written

"Tailscale plus a chat_id allowlist" is a posture, not a threat model. We have not enumerated: compromised Telegram account, stolen phone with an active session, backup exfiltration, or the LLM provider's data retention terms.

---

## 6. Specific questions for reviewers

**On prior art**

1. Is there an open-source project we missed that actually covers photo-ingest → structured longitudinal lab data with human confirmation? We believe there is not, and would like to be wrong.
2. Does a maintained open analyte/biomarker synonym dictionary exist with Russian coverage?
3. Is there prior art on Kazakhstani or Russian lab form extraction specifically?

**On architecture**

4. Is the `documents` → `observations` split correct, or should observations reference `persons` directly with `document_id` as metadata? (We currently denormalize `person_id` onto observations for query convenience — is that a mistake?)
5. Should we adopt LOINC codes now, later, or never?
6. Is n8n defensible here (W6)?
7. Is Postgres overkill? Would SQLite plus a Python script meet all requirements with less operational surface?

**On the extraction pipeline**

8. What is the correct confidence signal from a vision LLM to drive selective confirmation (W3)? Self-reported confidence from an LLM is not reliable — is dual extraction with disagreement detection worth double the cost?
9. Should extraction be two-pass (extract → separately validate against the image) rather than single-pass?

**On what we may have wrong at a more basic level**

10. Is this whole system worth building versus a disciplined Google Sheet plus a folder of photos? What is the actual break-even in family size and document volume?
11. Is there a failure mode that would make this actively harmful rather than merely useless? We consider W9 (misattribution) the leading candidate. What else?

---

## 7. Requested review format

Please structure findings as:

```
FINDING [severity: critical | major | minor | question]
Section/decision affected:
What is wrong:
Evidence (link to source, file path, or line where applicable):
Proposed alternative:
Cost of the alternative:
```

We especially want:
- Findings that contradict each other between reviewers, so we can see where the genuine trade-offs are
- Concrete GitHub links with a note on **which file** to look at and why, not just repository names
- Explicit disagreement with our stated rationale where you think it is wrong

Reviewers should assume good faith but zero authority on our part. Nothing in Section 3 is settled.

---

## 8. Constraints on reviewers

- **No real patient data exists in this repository and none will be added.** All examples are synthetic. Do not request real samples.
- Do not propose solutions requiring a cloud account we would need to pay for monthly.
- Do not propose diagnostic or interpretive features; they are out of scope by N4 and that is not negotiable.
- Assume the operator has limited time. A technically superior design that takes three months to build loses to an adequate one that takes three weekends.

---

*Prepared for external review. Nothing has been implemented. All decisions reversible.*
