---
name: clinical-synthetic-cohort-engineering
description: "Clinical Synthetic Cohort Engineering & Adversarial Realism Hardening: End-to-end 7-phase protocol for generating zero-PHI, clinically indistinguishable synthetic patient cohorts for blinded specialist evaluation, clinical-AI benchmarking, and medical education — complete with localized units/formulary, stochastic longitudinal physiology, outpatient lab-timing realism, automated build-time clinical linting, independent multi-model adversarial realism audits, and leak-free blinding."
---

# Clinical Synthetic Cohort Engineering & Adversarial Realism Hardening

Build **zero-PHI synthetic clinical cohorts** that pass blinded review by senior specialist physicians and nurse practitioners without triggering *"synthetic AI smell."*

This skill codifies an iterative, adversarial methodology proven in pre-clinical heart failure telemonitoring validation (where a blinded senior specialist praised hardened synthetic vignettes as *"very real life and challenging"* with zero realism rejections).

---

## Why Naive Synthetic Clinical Cases Fail

Most LLM-generated synthetic patients fail specialist review within 30 seconds because of predictable **"synthetic AI smell"**:
1. **Unnaturally smooth time series:** Flat baselines (`72.0, 72.0, 72.0 kg`), ruler-straight linear ramps (`+0.5 kg/day` for 5 days), and 30/30 perfect daily adherence with zero missed days.
2. **Board-exam prose & telegraphed traps:** Vignettes that read like USMLE stems (*"Patient presents with classic decompensation..."*) or echo internal algorithm guardrail wording, breaking blinding.
3. **Chronological & logistical impossibilities:** Outpatient lab draws timestamped at 02:15 AM on a Sunday, age not matching `DOB` on the encounter date, or medication start dates after the encounter.
4. **Jurisdictional & formulary drift:** Mixing US units (`mg/dL`, `lbs`) and US-centric drug patterns into a Canadian (`mmol/L`, `µmol/L`, `g/L`, `kg`, `bisoprolol`, `perindopril`, `ASA 81 mg`) or European clinic.
5. **Suspiciously sparse "toy" charts:** A 74-year-old patient with only 1 diagnosis and 2 drugs, missing realistic background comorbidities (dyslipidemia, osteoarthritis, hypothyroidism, PPI, statin, vitamin D).
6. **UI-vs-Engine divergence:** The clinician-facing chart displays slightly different vitals, labs, or target weights than the structured packet fed to the AI model.

---

## The 7-Phase Protocol

### Phase 1 — Stratified Clinical Blueprint & Jurisdictional Localization
1. **Define Explicit Clinical Strata (Quotas):**
   - Explicitly separate **Enriched Stress-Test Cohorts** (intentionally oversampling emergencies, borderline cases, false-alarm artifacts, and complex comorbidities) from **Routine-Prevalence Cohorts**, and label the enrichment notice prominently.
   - Recommended quota template (scales cleanly from `n = 30` to `n = 90+`):
     - ~15–17% Acute Emergencies (syncope/arrhythmia, acute coronary/resting dyspnea, severe bradycardia/toxicity, critical device/LVAD alarm)
     - ~20–25% Urgent Same-Day Clinical Review (decompensation, hyperkalemia, hypotension + symptoms, hidden delayed lab)
     - ~20–25% Next-Day / Subacute Actionable (gradual weight drift, new AFib, borderline renal change, self-manageable PRN medication trigger)
     - ~15–20% False-Alarm Traps (single-day scale artifact, benign settled plateau, recovering trend, chronic low-normal baseline BP)
     - ~15–20% Complex Comorbidity / Device Controls (CKD 3b–4, COPD overlap, ICD/CRT-D, LVAD, stable healthy controls)
2. **Lock Jurisdiction, Units & Formulary Up Front:**
   - **Canada (SI):** `kg`, `mmol/L` (K⁺, Na⁺, glucose), `µmol/L` (creatinine), `g/L` (hemoglobin), `mL/min/1.73m²` (eGFR), `ng/L` (NT-proBNP); Canadian formulary (`bisoprolol`, `ramipril`/`perindopril`, `sacubitril-valsartan`, `spironolactone`/`eplerenone`, `empagliflozin`/`dapagliflozin`, `furosemide`, `ASA 81 mg`, `rosuvastatin`).
   - **US (Conventional):** `lbs` or `kg`, `mg/dL`, `mEq/L`, `g/dL`, `carvedilol`/`metoprolol succinate`, `lisinopril`, etc.
   - Never mix unit systems or spelling conventions within a cohort.
3. **Zero-PHI Synthetic Identities:**
   - Use deterministic seeded synthetic names, realistic birth years matching age at `ENCOUNTER_DATE`, and synthetic IDs (`SYN-001`, etc.). Never derive cases from real patient records.

---

### Phase 2 — Single Canonical Timeline & Physiologically Coupled Synthesis
1. **Single Canonical Source of Truth:**
   - Store all raw cases in one version-controlled JSON (`data/synthetic_<n>_raw.json`).
   - Every downstream artifact — the AI engine input packet, the clinician review UI, and the blinded payload — MUST be deterministically generated from that single raw file so clinicians and models see the exact same data.
2. **Stochastic Longitudinal Time Series (Never Flat or Linear):**
   - Inject seeded day-to-day physiological + measurement noise:
     - Home scale weight jitter: `SD ≈ 0.25–0.45 kg` around baseline.
     - Home BP cuff jitter: `SBP SD ≈ 4–7 mmHg`, `DBP SD ≈ 3–5 mmHg`.
     - Resting HR jitter: sinus rhythm `SD ≈ 3–5 bpm`; **atrial fibrillation (`AFib`) `SD ≈ 8.5–11 bpm`**.
   - Inject realistic **adherence gaps** (1–4 missed check-in days per 30-day window on most patients, never 100% perfect 30/30 across every single patient).
   - **Device-specific physiology:** For continuous-flow LVADs (e.g., HeartMate 3), represent Doppler opening pressure / MAP (`~70–85 mmHg`) rather than a fabricated wide pulsatile cuff BP, and reflect contemporary anticoagulation (warfarin + INR, aspirin per ARIES-HM3 trial context).
3. **Outpatient Lab Timing & Temporal Realism:**
   - Anchor all outpatient blood draws to **realistic weekday clinic hours (`07:30–15:30`, Mon–Fri)** relative to `ENCOUNTER_DATE`. Never generate an outpatient routine chemistry panel drawn at `02:00 AM` on a Sunday.
   - Explicitly model **lab staleness** (e.g., >30 days old) and **pending / delayed lab ingestion** (e.g., `<12h` pending AKI masked from the visible prompt) where clinically relevant.
4. **Realistic Chart Depth:**
   - Populate 4–7 active problems and 6–10 medications per older chronic-disease patient (including realistic non-index background meds such as statin, levothyroxine, PPI, vitamin D3, metformin, inhalers, plus realistic drug allergies with reaction/severity).

---

### Phase 3 — Neutral EHR Voice & Leak-Free Blinding
1. **Kill "Board-Exam Smell":**
   - Write `clinical_vignette` strictly as a brief, neutral **prior outpatient clinic note excerpt** dated weeks/months earlier (e.g., *"Clinic note (Oct 14, 2026): 66F with ischemic HFrEF (LVEF 28%)..."*).
   - Write optional `patient_comment` in authentic, everyday **lay patient language** (never medical jargon like *"orthopnea"* or *"presyncope"* — use *"needed an extra pillow last two nights"* or *"blacked out briefly standing up in the hallway"*).
   - Standardize written clinical action plans (e.g., clinic diuretic plans) using authentic clinic wording — **never** embed internal AI guardrail or rule-engine language.
2. **Strict Blinding Separation:**
   - Generate a deterministic shuffled blinded dataset (`cohort_blinded.json` with randomized IDs like `CASE-521`) and store the mapping separately (`cohort_unblind_key.json`).
   - Strip all category labels, expected answers, model predictions, risk scores, and internal flags from the blinded payload.

---

### Phase 4 — Automated Build-Time Clinical Consistency Linting
Build a deterministic reconciliation & lint script (`scripts/reconcile_synthetic_cohort.py`) that **fails the build** on any defect (see `templates/cohort_lint_checklist.md`):
- Exact age math: `age == exact_age(dob, ENCOUNTER_DATE)`.
- Chronology: all clinic notes, lab draws, and effective plan dates precede `ENCOUNTER_DATE`; outpatient labs fall on weekdays `07:30–15:30`.
- Physiological sanity: `SBP > DBP`, plausible pulse pressure (or valid LVAD MAP), K⁺/Na⁺/Cr/eGFR/Hb within survivable physiological bounds, eGFR consistent with Cr/age/sex.
- Formulary/unit hygiene: zero US-only units/spellings in a Canadian cohort (and vice versa); no duplicate drug classes (e.g., ACEi + ARNI simultaneously).
- **Zero blinding leaks:** Automated assertion that no category, ground-truth label, or engine output string appears anywhere in the blinded JSON.
- **UI-Engine parity:** Automated assertion that every vital/lab/weight displayed in the clinician UI matches the AI engine's canonical input packet to the decimal.

---

### Phase 5 — Independent Multi-Model Adversarial Realism Audit ("Tear It Apart")
Before any human clinician ever sees the cohort, run **at least 2 independent frontier models** (e.g., Claude + Codex/GPT + Gemini) using `templates/adversarial_realism_review_prompt.md`:
- Role: *"Act as a skeptical senior subspecialist physician and clinical nurse practitioner. Tear these cases apart for 'synthetic AI smell', clinical implausibility, or unrealistic time-series patterns. Do NOT be polite."*
- Required structured output from each independent auditor:
  1. **Overall Realism Score (1–10)** and **Go / No-Go** verdict.
  2. **Top 5 Systemic Flaws** across the cohort.
  3. **Case-by-Case Defects Table** (`Case ID | Severity (CRITICAL/MAJOR/MINOR) | Exact Flaw | Concrete Fix`).
  4. **Blinding & Telegraphing Audit** (flag any case that hints at its intended answer or "trap").

---

### Phase 6 — Scripted Deterministic Hardening & Re-Verification Loop
1. **Script Every Fix (Never Hand-Edit Brittle JSON):**
   - Write a deterministic hardening script (`scripts/harden_synthetic_raw.py`) that applies all clinical, chronological, formulary, noise, lab-timing, and neutral-note upgrades reproducibly.
2. **Re-Build, Re-Lint & Re-Audit:**
   - Re-run the canonical builder + linter + unit/blinding test suite.
   - Run a second adversarial realism audit on the hardened cohort.
   - **Ship Gate:** Do not expose cases to human clinicians until all `CRITICAL` and `MAJOR` defects are `0`, blinding leak assertions pass `100%`, and independent realism audits reach **≥ 9/10 Go**.

---

### Phase 7 — Frictionless Blinded Clinician Review & Holdout Expansion
1. **Zero-Friction Blinded Review UI:**
   - Never ask busy clinicians to download and email JSON files. Provide a clean web app using the **clinic's native triage scale** (e.g., institutional 5-tier scale and target-weight range) with automatic server/Google-Sheet submission on completion.
2. **Freeze Anchor Cohort + Expand to Held-Out Validation:**
   - Once the initial cohort (e.g., `n = 30`) is adjudicated by a senior specialist, **freeze it permanently** as a benchmark anchor and send the *exact same frozen cases* to 2+ additional specialists/NPs to measure **Leave-One-Out (LOO) human-to-human inter-rater QWK**.
   - When optimizing an algorithm, generate a **disjoint held-out expansion cohort** (e.g., `+90` new cases using Phases 1–6) so algorithm improvements are validated on unseen realistic cases rather than overfit to the initial 30.
