# Automated Build-Time Clinical Consistency & Blinding-Leak Lint Checklist

Every synthetic cohort build script should assert **100% pass** on these deterministic checks before any human specialist sees the cases:

## 1. Chronology & Demographics
- [ ] `age == exact_age(dob, ENCOUNTER_DATE)` for 100% of cases.
- [ ] All prior clinic note dates, plan effective dates, and lab draw timestamps strictly precede `ENCOUNTER_DATE`.
- [ ] All routine outpatient blood draws fall on **weekdays (Mon–Fri) between `07:30` and `15:30`**.
- [ ] Zero real patient names, MRNs, phone numbers, or addresses (100% zero-PHI).

## 2. Longitudinal Physiology & Adherence
- [ ] Zero flat-line baselines (`SD == 0` over >5 consecutive days) and zero exact ruler-straight linear ramps.
- [ ] Realistic adherence gaps present across the cohort (not 100% of patients submitting 30/30 consecutive days).
- [ ] Rhythm-appropriate HR variability (higher day-to-day HR SD in atrial fibrillation than sinus rhythm).
- [ ] Device-appropriate hemodynamics (e.g., continuous-flow LVAD displays Doppler opening pressure / MAP, not fabricated wide pulsatile cuff BP).
- [ ] `SBP > DBP` on all pulsatile cuff readings; plausible pulse pressure.

## 3. Jurisdiction, Units & Formulary Hygiene
- [ ] 100% unit consistency (e.g., Canadian SI `kg`, `mmol/L`, `µmol/L`, `g/L`, `ng/L` — zero `lbs`, `mg/dL`, `mEq/L`).
- [ ] Zero contraindicated duplicate drug classes (e.g., ACEi + ARNI prescribed simultaneously).
- [ ] Realistic chart depth: 4–7 active problems and 6–10 medications for complex older chronic-disease patients.
- [ ] eGFR mathematically consistent with creatinine, age, and sex (CKD-EPI 2021).

## 4. Single-Source-of-Truth & Blinding Integrity
- [ ] Every vital, weight, lab, and target range rendered in the clinician UI matches the AI engine's canonical input packet to the decimal.
- [ ] Zero forbidden tokens in `cohort_blinded.json` (no `category`, `expected_level`, `ground_truth`, `sota`, `crc_score`, `gate_open`, `trap`, `false_alarm`, or internal rule IDs).
- [ ] Randomized blinded IDs (`CASE-xxx`) stored in a separate unblind key file (`cohort_unblind_key.json`).
- [ ] Zero "board-exam" telegraphing in clinic notes; lay patient comments written in authentic everyday voice.
