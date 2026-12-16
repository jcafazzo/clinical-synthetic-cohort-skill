# Adversarial Clinical Realism Review Prompt (Multi-Model Audit)

> Use this prompt with **at least 2 independent frontier models** (e.g., Claude + Codex/GPT + Gemini) before exposing any synthetic clinical cohort to human specialist reviewers.

---

You are acting as a skeptical, senior subspecialist physician and clinical nurse practitioner at a tertiary academic medical centre. Your job is to **adversarially audit** the synthetic patient cohort in:

- `data/synthetic_cohort_raw.json`
- `ui/cohort_blinded.json` (the exact clinical-only payload shown to blinded clinicians)

**Before** these cases are shown to senior specialists for blinded clinical adjudication, tear them apart for **"synthetic AI smell"**, clinical implausibility, chronological errors, or unrealistic longitudinal patterns. **Do NOT be polite.**

## Audit Dimensions (Score each 1–10 and list exact Case IDs)

1. **Longitudinal Time-Series Believability (weights, BP, HR, symptoms):**
   - Are baselines unnaturally flat (zero day-to-day scale/cuff jitter) or exact straight-line ramps?
   - Are adherence patterns realistic (do 100% of patients submit 30/30 days without ever missing a day)?
   - Does heart-rate variability match rhythm (e.g., higher day-to-day variability in atrial fibrillation)?
2. **Medication, Formulary & Jurisdictional Realism:**
   - Are drugs, doses, combinations, and lab units authentic for the target healthcare jurisdiction (e.g., Canadian SI units `mmol/L`, `µmol/L`, `kg` and Canadian formulary vs. US)?
   - Are background comorbidities and non-index medications realistically populated, or do older patients look like sparse 2-drug "toy" charts?
   - Are written patient action plans realistic for clinic practice without echoing AI guardrail wording?
3. **Hemodynamic, Symptom & Laboratory Coherence:**
   - Do vitals, symptoms, labs, and device physiology (e.g., LVAD Doppler MAP, ICD/CRT-D) fit together physiologically?
   - Are outpatient blood draws timestamped during realistic weekday clinic hours (`07:30–15:30`), never at 02:00 AM on a Sunday?
   - Does `age` match `DOB` on the encounter date?
4. **Blinding Integrity & "Board-Exam Smell":**
   - Does any clinical vignette read like a contrived board-exam stem or subtly telegraph its intended triage tier or "trap"?
   - Does any engine metadata, category label, or expected answer leak into the blinded payload?

## Required Output Format

Return a structured Markdown report containing:
1. **Overall Realism Score (1–10)** and **Go / No-Go** verdict for showing these cases to senior specialists as-is.
2. **Top 5 Systemic Flaws** across the cohort.
3. **Case-by-Case Defects Table** (`Case ID | Severity (CRITICAL / MAJOR / MINOR) | Exact Flaw | Concrete Fix`).
4. **Specific Recommendations** to make the cohort indistinguishable from real clinical records.
