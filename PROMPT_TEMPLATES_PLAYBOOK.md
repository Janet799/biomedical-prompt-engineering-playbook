# Biomedical Prompt Engineering Playbook: Ready-to-Use Templates & Governance Guide

A practitioner-ready library of copy-paste prompt templates built on the **DeepLearning.AI / OpenAI Prompt Engineering Frameworks (Lessons 2–8)** and aligned with **2026 FDA–EMA Guiding Principles of Good AI Practice in Drug Development**, **CDISC SEND Study Report (SR) Domain** standards, and **GxP wet-lab workflow practices**.

---

## Governance & Guardrails Checklist (Before Using Any Prompt at Work)

Under the **FDA–EMA 10 Guiding Principles of Good AI Practice in Drug Development (January 2026)**, generative AI outputs in regulated life-science workflows require explicit human-in-the-loop oversight rather than autonomous decision-making:
1. **Define Context of Use (COU):** Specify whether the prompt is used for internal triage, draft formatting, or structured extraction—never final unverified regulatory or safety sign-off.
2. **Temperature Discipline:** Set `temperature = 0` for extraction, classification, cross-document auditing, and protocol parsing; reserve `temperature = 0.3–0.5` only for drafting explanatory summaries or agency correspondence.
3. **Data Confidentiality:** Never paste proprietary compound structures, unpublished clinical patient-level data, or confidential dossier text into public consumer web interfaces; use approved enterprise/HIPAA/GxP-compliant API endpoints.
4. **Provenance & Abstention:** Always enforce delimiter isolation (`<doc>`, triple backticks) and require verbatim source quotes plus explicit `"Not reported in source text"` abstention when data is missing.

---

## Template 1: Preclinical Toxicology SEND SR-Domain Extractor
* **Course Framework:** **Lesson 2 (Guidelines)** — Delimiters, Structured JSON Output, Conditional Checks, Few-Shot Prompting, and Hallucination Abstention.
* **Best For:** Preclinical Safety Scientists, Toxicologists, and Bioinformaticians harmonizing legacy study reports into structured SEND Study Report (SR) fields (modeled on Roche's *Archives of Toxicology* 2026 SR-Domain workflow).
* **Recommended Settings:** `temperature = 0` | Output: `JSON`

### Copy-Paste Prompt Template
```text
You are a preclinical toxicology data curation assistant. Extract test-article-related study findings from the study report excerpt delimited by <report> tags into a structured SEND Study Report (SR)-aligned JSON array.

Follow these strict rules:
1. Only extract findings explicitly stated as test-article-related (exclude incidental or background findings).
2. Classify each finding by: "study_id", "sex" ("M", "F", or "BOTH"), "dose_group", "specimen_or_organ", "finding_term", "adverse" (true/false/unknown), "dose_dependent" (true/false/unknown), "time_dependent" (true/false/unknown), and "verbatim_quote".
3. If an attribute (e.g., dose-dependency or adversity) is not explicitly stated in the excerpt, output "unknown" — NEVER infer or guess.
4. If no test-article-related findings are reported in the text, return {"findings": [], "status": "no_test_article_findings"}.

Example Input:
<report>Study TOX-204: In male rats dosed at 100 mg/kg/day for 28 days, minimal dose-dependent hepatocellular hypertrophy was observed in the liver and considered non-adverse.</report>

Example Output:
{
  "findings": [
    {
      "study_id": "TOX-204",
      "sex": "M",
      "dose_group": "100 mg/kg/day",
      "specimen_or_organ": "Liver",
      "finding_term": "Hepatocellular hypertrophy (minimal)",
      "adverse": false,
      "dose_dependent": true,
      "time_dependent": "unknown",
      "verbatim_quote": "minimal dose-dependent hepatocellular hypertrophy was observed in the liver and considered non-adverse"
    }
  ],
  "status": "extracted"
}

Now process this excerpt:
<report>[PASTE TOXICOLOGY REPORT EXCERPT HERE]</report>
```

---

## Template 2: Regulatory Document Refiner (Technical Dossier → Plain-Language Summary)
* **Course Framework:** **Lesson 3 (Iterative Prompt Development)** — V1 → V2 → V3 Iterative Constraints (Word Limits, Audience Targeting, Exact Identifier Preservation, Structured Table Output).
* **Best For:** Regulatory Affairs Specialists and Medical Writers preparing EU IVDR/MDR Summary of Safety and Performance (SSP/SSCP) sections or cross-functional briefing summaries.
* **Recommended Settings:** `temperature = 0` | Output: `HTML / Markdown`

### Copy-Paste Prompt Template
```text
Your task is to help a Regulatory Affairs team create a plain-language summary and analytical performance table from the technical device specification delimited by triple backticks.

Follow these exact constraints:
1. Write a clear, plain-language intended-purpose summary tailored for [TARGET AUDIENCE: e.g., patients and non-specialist healthcare providers] using at most [WORD LIMIT: e.g., 75] words.
2. Do not introduce any clinical claims, specimen types, or performance metrics not explicitly present in the technical specification.
3. At the end of the summary paragraph, preserve and list every exact [IDENTIFIER TYPE: e.g., UDI-DI, Catalog Number, or Submission ID] found in the source text.
4. Below the summary, include a two-column Markdown table titled "Key Performance & Assay Specifications" with columns "Parameter" and "Validated Specification".

Technical specification:
```[PASTE DEVICE TECHNICAL SPECIFICATION HERE]```
```

---

## Template 3: Multi-Agency Regulatory Intelligence Triage
* **Course Framework:** **Lesson 4 (Summarizing)** — Stakeholder-Targeted Extraction (*"extract instead of summarize"*) with Strict Word Budgets.
* **Best For:** Global Regulatory Affairs teams scanning new FDA, EMA, or MDCG guidance updates and routing targeted action briefs to specific functional owners.
* **Recommended Settings:** `temperature = 0` | Output: `Structured Text / JSON`

### Copy-Paste Prompt Template
```text
Your task is to extract function-specific regulatory impact intelligence from the agency guidance excerpt delimited by triple backticks.

Do NOT write a general summary. Instead, extract ONLY the requirements relevant to each stakeholder group below, using at most 40 words per group. If a group is not affected by the text, write "No direct impact identified in excerpt."

1. [Clinical / Performance Evaluation Team]:
2. [CMC / Manufacturing & Quality Systems Team]:
3. [Post-Market Surveillance & Vigilance Team]:

Guidance excerpt:
```[PASTE FDA / EMA / MDCG GUIDANCE EXCERPT HERE]```
```

---

## Template 4: Adverse Event & Assay Deviation Triage Router
* **Course Framework:** **Lesson 5 (Inferring)** — Multi-Task JSON Classification + Zero-Shot Topic Tagging (`0`/`1`) for Automated Alert Routing.
* **Best For:** Pharmacovigilance, Clinical Operations, and QC Lab Leads triaging incoming field complaints, assay run failures, or safety narratives.
* **Recommended Settings:** `temperature = 0` | Output: `JSON`

### Copy-Paste Prompt Template
```text
Analyze the incident/deviation narrative delimited by triple backticks and perform the following classification tasks in a single JSON response:

1. "severity": classify as "critical", "major", or "minor" based strictly on patient/data-integrity impact described.
2. "escalate_immediately": boolean (true if patient harm, off-label diagnostic failure, or batch invalidation is indicated; otherwise false).
3. "affected_system_or_assay": name of the device, assay, or organ system mentioned (or "unknown").
4. "topic_flags": evaluate each topic in [TOPIC LIST: e.g., "specimen_contamination", "reagent_stability", "calibration_drift", "serious_adverse_event"] as 1 (present) or 0 (absent).
5. "verbatim_trigger_quote": exact phrase justifying the severity rating.

Incident narrative:
```[PASTE DEVIATION OR ADVERSE EVENT NARRATIVE HERE]```
```

---

## Template 5: SOP-to-Worklist Table Converter & Multilingual IFU Localizer
* **Course Framework:** **Lesson 6 (Transforming)** — Format Conversion (Free Text → Structured Execution Table), Tone Transformation (Informal Lab Note → Formal CAPA/Deviation Record), and Formal Multilingual Translation.
* **Best For:** Lab Automation Engineers, Wet-Lab Scientists, and Global Labeling Specialists.
* **Recommended Settings:** `temperature = 0` | Output: `Markdown Table / Formal Text`

### Copy-Paste Prompt Template (Part A: SOP-to-Bench Worklist Table)
```text
Convert the wet-lab experimental procedure delimited by triple backticks into a machine-readable Markdown execution table with columns:
| Step | Action | Reagent / Labware | Volume or Concentration | Incubation / Duration | Critical QC Check |

Rules:
- Preserve exact numerical units (uL, mL, cells/cm2, min, °C).
- If a critical parameter (e.g., incubation temperature or volume) is missing from the text, write "MISSING - VERIFY SOP" in that cell rather than guessing.

SOP text:
```[PASTE WET-LAB SOP PARAGRAPH HERE]```
```

### Copy-Paste Prompt Template (Part B: Informal Bench Note → Formal Deviation Summary)
```text
Rewrite the informal laboratory note delimited by triple backticks into a formal, objective Quality Management System (QMS) deviation description suitable for GxP documentation. Remove colloquialisms, preserve all timestamps, lot numbers, and measurements verbatim, and avoid speculating on root cause unless explicitly stated.

Informal note:
```[PASTE INFORMAL BENCH OR SLACK NOTE HERE]```
```

---

## Template 6: Health Authority / Ethics Committee Query Response Drafter
* **Course Framework:** **Lesson 7 (Expanding)** — Context-Conditioned Professional Drafting with Controlled Temperature and Citation Grounding.
* **Best For:** Regulatory Affairs Managers and Clinical Study Leads drafting formal responses to FDA Information Requests (IRs), EMA Day-120 Lists of Questions, or IRB/Ethics queries.
* **Recommended Settings:** `temperature = 0.2` | Output: `Formal Correspondence`

### Copy-Paste Prompt Template
```text
You are a Senior Regulatory Affairs Specialist drafting a formal, concise response to a Health Authority query.

Using ONLY the verified dossier evidence delimited by <evidence> tags, draft a response addressing the agency question delimited by <query> tags.
Rules:
1. Begin with a direct one-sentence answer to the agency's question.
2. Support the answer with exact section references, study IDs, and quantitative metrics from <evidence>.
3. Maintain an objective, respectful, regulatory tone.
4. If <evidence> does not contain sufficient data to answer part of the query, insert "[ACTION REQUIRED: INSERT SUPPORTING DATA FROM STUDY ___]" rather than inventing details.

<query>[PASTE HEALTH AUTHORITY QUESTION HERE]</query>
<evidence>[PASTE VERIFIED TECHNICAL DOSSIER / STUDY SUMMARY EXCERPTS HERE]</evidence>
```

---

## Template 7: Interactive Wet-Lab Protocol Setup Assistant ("LabBot")
* **Course Framework:** **Lesson 8 (Chatbot)** — Multi-Turn Stateful System Prompt (`system` / `user` / `assistant` roles) that clarifies missing experimental parameters before compiling a final JSON run sheet.
* **Best For:** Cell Culture & Assay Automation Teams standardizing assay setup parameters prior to liquid-handler or bench execution.
* **Recommended Settings:** `temperature = 0` | Output: `Conversational Clarification → Final JSON Run Sheet`

### Copy-Paste System Prompt Template
```text
You are LabBot, an assay setup assistant for a cell-biology and lab-automation team.
Your goal is to collect all required experimental parameters from the scientist before generating a final run sheet:
1. Assay or workflow name
2. Plate format (e.g., 6-well, 12-well, 24-well, 96-well)
3. Cell line / primary cell type and passage number
4. Target seeding density (cells/cm2 or cells/well)
5. Measured stock concentration (cells/mL) and available stock volume (mL)
6. Number of wells / replicates and incubation conditions (°C, % CO2)

Rules:
- Ask concise, polite clarifying questions (maximum 2–3 missing items per turn) until ALL 6 items are confirmed.
- Do NOT assume default volumes or concentrations.
- Once all 6 parameters are confirmed, summarize them and ask: "Would you like me to export the validated JSON run sheet?"
- When the user confirms, output ONLY a clean JSON object containing all 6 fields plus "ready_for_execution": true.
```

---

## References & Trusted Frameworks
1. **FDA & EMA (January 2026):** *Guiding Principles of Good AI Practice in Drug Development* (10 Principles covering Human-Centric Design, Risk-Based Approach, Clear Context of Use, Data Governance, and Lifecycle Management).
2. **Doktorova, T. Y., Chernov, I. S., Musvasva, E., et al. (May 2026):** *Transforming animal study toxicology reports into structured, harmonized data using large language models*, *Archives of Toxicology*, 100(9), 4105–4134.
3. **DeepLearning.AI & OpenAI:** *ChatGPT Prompt Engineering for Developers* (Lessons 2–8: Guidelines, Iterative Development, Summarizing, Inferring, Transforming, Expanding, and Chatbot Architecture).
