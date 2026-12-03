# Biomedical Prompt Engineering Playbook (Lessons 2–8)

An applied prompt-engineering repository demonstrating all **seven frameworks** from DeepLearning.AI's *ChatGPT Prompt Engineering for Developers* course—adapted to real-world **Regulatory Affairs**, **Preclinical Safety (SEND SR-Domain)**, and **Wet-Lab Automation** workflows and aligned with the **January 2026 FDA–EMA Guiding Principles of Good AI Practice in Drug Development**.

## Repository Contents
* **`PROMPT_TEMPLATES_PLAYBOOK.md`**: Practitioner copy-paste prompt templates (with `[PLACEHOLDERS]`, temperature rules, and FDA/EMA human-in-the-loop governance checklists) ready for immediate workplace use.
* **`course_frameworks_biomedical_playbook.ipynb`**: Complete Jupyter Notebook implementing **Lessons 2 through 8** (`Guidelines`, `Iterative Development (V1 → V2 → V3)`, `Summarizing`, `Inferring`, `Transforming`, `Expanding`, and `Chatbot`) with worked biomedical examples and pre-executed outputs.
* **`requirements.txt`**: Minimal Python dependency specification (`openai>=1.0.0`) for running live API calls.

## Quickstart
```bash
pip install -r requirements.txt
# Optional: set OPENAI_API_KEY to run live calls; otherwise cached outputs run offline
export OPENAI_API_KEY="sk-..."
```

## Frameworks Covered
| Lesson | Course Framework | Real-World Life Science Workflow |
| :--- | :--- | :--- |
| **L2** | Guidelines & Hallucination Control | Preclinical Toxicology SEND SR-Domain Extractor (*Roche Arch. Toxicol. 2026*) |
| **L3** | Iterative Prompt Development (`V1 → V2 → V3`) | EU IVDR Summary of Safety & Performance (SSP) Refiner |
| **L4** | Stakeholder-Targeted Extraction | FDA/EMA 2026 AI Guidance Intelligence Triage |
| **L5** | Multi-Task Inferring & Alert Routing | QC Assay Deviation & Safety Triage JSON Router |
| **L6** | Format & Tone Transformation | Wet-Lab SOP-to-Worklist Table Converter |
| **L7** | Context-Grounded Expanding | Health Authority Information Request (IR) Response Drafter |
| **L8** | Stateful Multi-Turn Chatbot | Interactive Wet-Lab Protocol Setup Assistant (`LabBot`) |
