# Clinical Synthetic Cohort Engineering Skill

An end-to-end, 7-phase AI coding skill for generating **zero-PHI, clinically indistinguishable synthetic patient cohorts** for blinded specialist evaluation, clinical-AI benchmarking, and medical education.

> **Why this skill exists:** Naive LLM-generated synthetic cases almost always fail senior clinician review within seconds due to *"synthetic AI smell"* — flat vital-sign baselines, 30/30 perfect adherence, 02:00 AM Sunday outpatient blood draws, mixed US/Canadian units, sparse 2-drug charts, and board-exam prose that telegraphs the answer. This protocol was forged through iterative multi-model adversarial hardening for heart failure telemonitoring validation, where a blinded senior specialist praised the resulting cases as *"very real life and challenging"* with zero realism rejections.

## The 7-Phase Workflow

1. **Stratified Clinical Blueprint & Jurisdictional Localization** — Explicit quotas (emergencies, same-day, next-day, false-alarm traps, complex comorbidities) + locked SI/conventional units and local formulary.
2. **Single Canonical Source of Truth & Stochastic Physiology** — Seeded day-to-day jitter (including AFib HR variability & LVAD Doppler MAP), realistic adherence gaps, weekday outpatient lab draws (`07:30–15:30`), and realistic 6–10 drug background charts.
3. **Neutral EHR Voice & Leak-Free Blinding** — Authentic prior clinic-note excerpts, lay patient language, standardized clinic action plans, and shuffled blinded payloads with separate unblind keys.
4. **Automated Build-Time Clinical Consistency Linting** — Deterministic CI checks for age-vs-DOB math, chronology, physiological sanity, formulary hygiene, zero blinding leaks, and UI-to-engine decimal parity.
5. **Independent Multi-Model Adversarial Realism Audit** — 2+ independent frontier models acting as skeptical senior subspecialists scoring 1–10 with Go/No-Go verdicts and case-by-case `CRITICAL/MAJOR/MINOR` defect tables.
6. **Scripted Deterministic Hardening Loop** — Reproducible Python hardening scripts (never brittle hand-edits) iterated until `0 CRITICAL / 0 MAJOR` defects and `≥ 9/10 Go`.
7. **Frictionless Blinded Clinician Review & Holdout Expansion** — Native clinic triage scales with automatic submission, freezing the initial anchor cohort for Leave-One-Out multi-clinician human-ceiling benchmarking, and generating disjoint held-out expansion cohorts (`+90` cases) to prevent overfitting.

## Contents

- [`SKILL.md`](SKILL.md) — Complete 7-phase agent skill instructions (compatible with Antigravity, Claude Code, Codex, and OpenSkills).
- [`templates/adversarial_realism_review_prompt.md`](templates/adversarial_realism_review_prompt.md) — Copy-pasteable multi-model adversarial clinical audit prompt.
- [`templates/cohort_lint_checklist.md`](templates/cohort_lint_checklist.md) — Automated build-time clinical consistency & blinding-leak verification checklist.

## Installation

### Claude Code / Codex / Antigravity
Copy `SKILL.md` into your agent skills directory (e.g., `~/.claude/skills/clinical-synthetic-cohort-engineering/SKILL.md` or `.agents/skills/clinical-synthetic-cohort-engineering/SKILL.md`), or reference this repository directly when asking your coding agent to build a synthetic clinical evaluation cohort.

## License

MIT — see [`LICENSE`](LICENSE).
