---
name: medical-qa-research
description: Educational health Q&A, symptom & lab reference, 60 clinical calculators, and 52 health quiz methodologies across 8 languages (vi, en, zh, th, id, lo, km, my) via Health Vietnam's zero-auth Remote MCP, with canonical citations and red-flag safety screening.
---

# Evidence-Based Medical Q&A & Symptom Research

Use this skill whenever a user asks about a medical condition, symptom, diagnostic test, medication mechanism/safety, or preventive care topic — especially across English and Southeast Asian languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).

Upstream source: [`healthvietnam/healthvietnam.com` (`v1.2.0`)](https://github.com/healthvietnam/healthvietnam.com) — 5 clinical/nutrition `SKILL.md` skills, 60 free validated clinical calculators, 52 interactive health quizzes, 134,700+ Vietnam medical facilities, and 15-locale methodology portals.

## Prerequisites

Connect the zero-auth Health Vietnam Remote MCP server (`https://healthvietnam.com/mcp`, 12 read-only tools) or pass a descriptive `User-Agent` header when querying over HTTP. See [`mcp/README.md`](https://github.com/healthvietnam/healthvietnam.com/tree/main/mcp) for client setup in Claude Code, Cursor, VS Code, Windsurf, or Antigravity.

## Research Process

1. **Detect language & screen for urgent red flags first**
   - Identify the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`; default `en`).
   - If the prompt mentions acute emergency signs (chest pain/pressure, FAST stroke signs, severe difficulty breathing, uncontrolled bleeding, anaphylaxis, suicidal crisis, or hypertensive emergency >= 180/120 mmHg with symptoms), **lead immediately with urgent local emergency care guidance** (`115` in Vietnam, `911` in US, `1669` in Thailand, or local emergency services) before educational context.

2. **Retrieve evidence-based guides via `search_medical_guides`**
   - Query `search_medical_guides` with concise clinical terms, matching `lang`, and `limit: 6`. Use non-identifying/synthetic inputs only (never transmit patient PHI).

3. **Expand clinical context via `get_medical_knowledge_graph` & `search_medical_hubs`**
   - Follow up using the returned article, ICD-10 condition, WHO ATC drug, or specialty `slug` to connect related conditions, medications, diet plans, and calculators.

4. **Link verified interactive calculators & health quizzes when relevant**
   - Use `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, or `get_health_quiz_methodology` across the 60 validated clinical calculators (WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, FIB-4, HbA1c eAG, etc.) and 52 health quizzes, and link to `https://healthvietnam.com/en/tools` or `https://healthvietnam.com/en/quizzes`.

5. **Structure the response (BLUF + Cited Evidence)**
   - **Direct Answer (30-60 words):** State the core takeaway upfront.
   - **Key Clinical Points:** Scannable bullets covering mechanism, warning signs, evidence-based options, and clinician questions.
   - **Canonical Citations:** Link directly to canonical `https://healthvietnam.com/...` URLs returned by the MCP tools; never invent URLs.
   - **Medical Disclaimer:** Remind the user that educational health information does not replace licensed clinical evaluation.

## Examples

- *"What are target HbA1c ranges for type 2 diabetes and how does HbA1c translate to eAG?"*
- *"Compare WHO Asia-Pacific BMI cutoffs vs standard global cutoffs for metabolic risk."*

## Guardrails

- Educational health information only — never diagnose a specific patient, prescribe drugs, invent dosages, or advise stopping prescribed medication.
- Never transmit identifiable patient PHI to the hosted MCP endpoint.
- Never fabricate citations or URLs not returned by `search_medical_guides` / `get_medical_knowledge_graph`.
