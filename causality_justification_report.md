# Causality Justification Report
## Naranjo assessment with WHO-UMC cross-check

**Repository:** adr-causality-assessment
**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Cases assessed:** 20 (SYN-PV-011 to SYN-PV-030)
**Disclaimer:** All cases and identifiers are fictional. This is educational
analysis, not clinical care or a regulatory submission. No causality is inferred
from reporting frequency.

---

## 1. Objective

Grade drug–event causality probability using the Naranjo algorithm, assign each
case to a category, and provide a clinical rationale for every classification.
Cross-check against the WHO-UMC scale and document agreement, disagreement and
limitations.

## 2. Method

1. Applied the 10-question Naranjo scale using the operational rules in the
   scoring worksheet.
2. Scored Q1 from `ExpectednessReference`, Q2 from the narrative timeline, Q3
   from `Dechallenge` and Q4 from `Rechallenge`.
3. Scored Q5–Q10 as 0 (unknown) in every case, because the required information
   is absent. No question was scored "No" without positive evidence for No.
4. Totaled the scores and assigned the category band (Definite ≥ 9, Probable 5–8,
   Possible 1–4, Unlikely ≤ 0).
5. Cross-checked each case against WHO-UMC criteria.
6. Ran a sensitivity analysis using the narrative outcome instead of the coded
   dechallenge field for the four cases where the two disagree.

## 3. Results at a glance

| Category | Cases | Case IDs |
|---|---|---|
| **Definite (≥9)** | 0 | — (structurally unreachable) |
| **Probable (5–8)** | 13 | 011, 012, 013, 015, 017, 018, 022, 024, 025, 026, 027, 029, 030 |
| **Possible (1–4)** | 7 | 014, 016, 019, 020, 021, 023, 028 |
| **Unlikely (≤0)** | 0 | — (structurally unreachable) |

- Score range: **2 to 6**. Median **5**.
- Highest: **SYN-PV-030 (6)** — positive dechallenge and positive rechallenge.
- Lowest: **SYN-PV-014, 016, 023, 028 (2 each)** — negative rechallenge.
- The ceiling and floor arise from the data, not from the cases (see worksheet
  Section 5).

## 4. Per-case rationale

### Probable (score 5–8)

**SYN-PV-011 — Metformin / nausea — 5, Probable.**
Nausea is a well-recognised metformin effect (Q1 +1). Onset at 19 days is within
the plausible window for gastrointestinal intolerance, though later than the
typical early pattern. Positive rechallenge (+2) is the dominant contributor.
Dechallenge is coded Unknown and the narrative's "recovering" is consistent with
improvement but was not coded as such. No medical history to assess alternatives
(Q5 = 0). Probable on arithmetic; the dechallenge gap is material.

**SYN-PV-012 — Amlodipine / peripheral oedema — 5, Probable.**
Amlodipine-associated peripheral oedema is a classic, dose-related, well-recognised
effect (Q1 +1). Onset at 4 days is plausible. Positive rechallenge (+2) drives the
score. Dechallenge is Unknown and the narrative states the patient was not
recovered at follow-up — unusual for amlodipine oedema, which typically resolves
over weeks after withdrawal. This inconsistency lowers confidence but does not
change the arithmetic category.

**SYN-PV-013 — Ciprofloxacin / tendon pain — 5, Probable.**
Fluoroquinolone-associated tendinopathy is well recognised (Q1 +1). Onset at 5
days is plausible. Positive rechallenge (+2) is strong supporting evidence.
Dechallenge is coded Negative and the narrative agrees (not recovered) — consistent
with established tendon damage that does not reverse on withdrawal. Probable.

**SYN-PV-015 — Omeprazole / headache — 5, Probable.**
Headache is a recognised omeprazole effect (Q1 +1). Onset at 16 days is plausible.
Positive rechallenge (+2) drives the score. Dechallenge Unknown; narrative
"recovered" is consistent. Probable.

**SYN-PV-017 — Amoxicillin / rash — 5, Probable.**
Amoxicillin rash is well recognised (Q1 +1). Onset at 21 days fits a delayed
maculopapular drug eruption rather than immediate hypersensitivity. Positive
rechallenge (+2) is strong. Dechallenge Unknown; narrative "recovering" is
consistent. Probable.

**SYN-PV-018 — Atorvastatin / myalgia — 5, Probable.**
Statin-associated myalgia is well recognised (Q1 +1). Onset at 17 days is
plausible. Positive rechallenge (+2) drives the score. Dechallenge Unknown;
narrative "not recovered" is notable because statin myalgia usually resolves on
withdrawal — possible slow resolution or another cause. Probable.

**SYN-PV-022 — Sertraline / dizziness — 5, Probable.**
Dizziness is recognised with sertraline (Q1 +1). Onset at 21 days is later than
the typical early pattern but still plausible. Negative dechallenge (0) and
narrative "not recovered" are consistent. Positive rechallenge (+2) drives the
score. Probable on arithmetic, with the negative dechallenge as a caution.

**SYN-PV-024 — Losartan / fatigue — 5, Probable.**
Fatigue is not a labelled losartan effect (Unexpected, Q1 = 0). Onset at 3 days is
plausible. This case has one of the strongest coded evidence combinations in the
set: positive dechallenge (+1) and positive rechallenge (+2), with the narrative
"recovering" consistent with the dechallenge. Score 5 → Probable despite the
unexpectedness. Clearest example in the set of temporal evidence outweighing label
status. Would be a candidate for separate signal review; this assessment does not
perform one.

**SYN-PV-025 — Amoxicillin / rash — 5, Probable.**
Amoxicillin rash is recognised (Q1 +1). Onset at 21 days fits a delayed eruption.
Positive rechallenge (+2) drives the score. Dechallenge is coded Negative but the
narrative says "recovered" — conflict addressed in the sensitivity analysis; using
the narrative would give 6, still Probable. Probable either way.

**SYN-PV-026 — Atorvastatin / myalgia — 5, Probable.**
Statin myalgia is recognised (Q1 +1). Onset at 12 days is plausible. Positive
rechallenge (+2) drives the score. Dechallenge Unknown; narrative "not recovered"
is notable for the same reason as SYN-PV-018. Probable.

**SYN-PV-027 — Metformin / nausea — 5, Probable.**
Nausea is recognised with metformin (Q1 +1). Onset at 14 days is plausible.
Positive rechallenge (+2) drives the score. Dechallenge Unknown; narrative
"recovered" is consistent. Probable.

**SYN-PV-029 — Ciprofloxacin / tendon pain — 5, Probable.**
Fluoroquinolone tendinopathy is recognised (Q1 +1). Onset at 13 days is plausible.
Positive rechallenge (+2) drives the score. Dechallenge Unknown; narrative
"recovered" is consistent. Probable.

**SYN-PV-030 — Sertraline / dizziness — 6, Probable (highest).**
Dizziness is recognised with sertraline (Q1 +1). Onset at 17 days is plausible.
Strongest combination in the set: positive dechallenge (+1) and positive
rechallenge (+2), with the narrative "recovering" consistent with the dechallenge.
Score 6 is the maximum achievable in this dataset. Would approach Definite only
with objective evidence or confirmation that no alternative cause exists — neither
available.

### Possible (score 1–4)

**SYN-PV-014 — Sertraline / dizziness — 2, Possible.**
Dizziness is a recognised SSRI effect, particularly early (Q1 +1). Onset at 9 days
is plausible. Negative rechallenge (−1) argues against. Dechallenge coded Negative
but the narrative says "recovering" — direct conflict; if the narrative were used
for Q3 the score would be 3, still Possible. Weak overall.

**SYN-PV-016 — Losartan / fatigue — 2, Possible.**
Fatigue is not a labelled losartan effect (Unexpected, Q1 = 0). Onset at 10 days
is plausible. Positive dechallenge (+1) conflicts with the narrative's "not
recovered" — data-quality flag. Negative rechallenge (−1). Score 2 → Possible; if
the narrative were used for Q3 the score would fall to 1, still Possible.

**SYN-PV-019 — Metformin / nausea — 3, Possible.**
Nausea is recognised with metformin (Q1 +1). Onset at 9 days is plausible.
Positive dechallenge (+1) is consistent with the narrative ("recovering").
Negative rechallenge (−1) argues against. Score 3 → Possible, just below the
Probable threshold.

**SYN-PV-020 — Amlodipine / peripheral oedema — 3, Possible.**
Amlodipine oedema is recognised (Q1 +1). Onset at 7 days is plausible. No
dechallenge or rechallenge data (Unknown / Not done), so the score rests on Q1 and
Q2 only. Narrative "recovering" is consistent with improvement but not coded.
Possible; would benefit from dechallenge follow-up.

**SYN-PV-021 — Ciprofloxacin / tendon pain — 4, Possible.**
Fluoroquinolone tendinopathy is recognised (Q1 +1). Onset at 9 days is plausible.
Positive dechallenge (+1) is consistent with the narrative ("recovered").
Rechallenge not done (appropriate). Score 4 → Possible, one point below Probable.
Would cross the threshold with a positive rechallenge or confirmation that no
alternative cause exists.

**SYN-PV-023 — Omeprazole / headache — 2, Possible.**
Headache is recognised with omeprazole (Q1 +1). Onset at 4 days is plausible.
Negative rechallenge (−1) argues against. Dechallenge coded Negative but the
narrative says "recovering" — conflict; using the narrative would give 3, still
Possible. Weak.

**SYN-PV-028 — Amlodipine / peripheral oedema — 2, Possible.**
Amlodipine oedema is recognised (Q1 +1). Onset at 18 days is early for amlodipine
oedema (often 2–8 weeks) but plausible. Negative rechallenge (−1) argues against.
Dechallenge Unknown; narrative "recovered" is consistent with improvement but not
coded. Possible.

## 5. WHO-UMC cross-check

**Criteria applied.** WHO-UMC assigns a category by holistic judgement: Certain /
Probable-Likely / Possible / Unlikely / Conditional / Unassessable.
"Probable-Likely" requires a reasonable time relationship, that the event is
**unlikely to be attributable to disease or other drugs**, and a reasonable
response to withdrawal. "Possible" requires a reasonable time relationship but
allows that the event **could also be explained by disease or other drugs**, with
withdrawal information lacking or unclear.

**Result: Possible for all 20 cases.** Every case has a reasonable time
relationship (2–21 days), so "Unlikely" does not apply. But the dataset contains
**no medical history**, so no case can satisfy the requirement that disease or
other drugs are an unlikely explanation — which is what "Probable-Likely"
requires. Strict but correct application.

| Case | WHO-UMC | Basis | Would upgrade with history excluding alternatives? |
|---|---|---|---|
| SYN-PV-011 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-012 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-013 | Possible | Reasonable time; positive rechallenge; negative dechallenge; alternatives cannot be excluded | Yes |
| SYN-PV-014 | Possible | Reasonable time; negative rechallenge; narrative/coded conflict; alternatives cannot be excluded | No — remains Possible |
| SYN-PV-015 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-016 | Possible | Reasonable time; positive dechallenge but narrative conflict; negative rechallenge; alternatives cannot be excluded | No — remains Possible |
| SYN-PV-017 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-018 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-019 | Possible | Reasonable time; positive dechallenge; negative rechallenge; alternatives cannot be excluded | Yes |
| SYN-PV-020 | Possible | Reasonable time; no dechallenge or rechallenge data; alternatives cannot be excluded | No — remains Possible |
| SYN-PV-021 | Possible | Reasonable time; positive dechallenge; rechallenge not done; alternatives cannot be excluded | Yes |
| SYN-PV-022 | Possible | Reasonable time; positive rechallenge; negative dechallenge; alternatives cannot be excluded | Yes |
| SYN-PV-023 | Possible | Reasonable time; negative rechallenge; narrative/coded conflict; alternatives cannot be excluded | No — remains Possible |
| SYN-PV-024 | Possible | Reasonable time; positive dechallenge and positive rechallenge; **unexpected**; alternatives cannot be excluded | Yes |
| SYN-PV-025 | Possible | Reasonable time; positive rechallenge; narrative/coded conflict; alternatives cannot be excluded | Yes |
| SYN-PV-026 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-027 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-028 | Possible | Reasonable time; negative rechallenge; dechallenge unknown; alternatives cannot be excluded | No — remains Possible |
| SYN-PV-029 | Possible | Reasonable time; positive rechallenge; dechallenge unknown; alternatives cannot be excluded | Yes |
| SYN-PV-030 | Possible | Reasonable time; positive dechallenge and positive rechallenge; alternatives cannot be excluded | Yes |

**16 of 20 cases would upgrade to Probable-Likely** if medical history were
available and excluded alternative causes. Five (014, 016, 020, 023, 028) would
not upgrade on the current evidence.

## 6. Naranjo vs WHO-UMC: why they disagree

| | Naranjo | WHO-UMC |
|---|---|---|
| **Probable / Probable-Likely** | 13 cases | 0 cases (16 would upgrade with history) |
| **Possible** | 7 cases | 20 cases |
| **Definite / Certain** | 0 | 0 |
| **Unlikely** | 0 | 0 |

**Why Naranjo is more permissive here:**
- Naranjo gives **+2 for any positive rechallenge**, which 13 cases have. That
  single item pushes most of them to 5 and into Probable.
- Naranjo treats unknowns as **0 with no penalty**. Six unscoreable questions
  simply contribute nothing.
- Naranjo does not require you to actively exclude alternative causes — it only
  asks Q5, which scores 0 when unknown.

**Why WHO-UMC is stricter:**
- WHO-UMC's "Probable-Likely" **requires** that disease and other drugs are an
  unlikely explanation. That is an affirmative requirement, and absent medical
  history it cannot be met.
- WHO-UMC is holistic; a positive rechallenge supports causality but does not by
  itself satisfy the alternative-cause criterion.

**Which is "right"?** Neither is wrong; they answer different questions. Naranjo
asks "how much supporting evidence is present?" WHO-UMC asks "can we exclude the
alternatives?" With complete data the two converge. With incomplete data — as
here — Naranjo reads higher because it rewards what evidence exists, while
WHO-UMC is held back by what evidence is missing.

**Practical implication:** report both, and state the reason for the divergence.
Presenting only the Naranjo "Probable" for 13 cases without the WHO-UMC caveat
would overstate confidence.

## 7. Sensitivity analysis: coded dechallenge vs narrative outcome

Four cases have a coded `Dechallenge` value that contradicts the narrative:

| Case | Coded Dechallenge | Narrative outcome | Q3 if narrative used | Original score | Adjusted score | Category change? |
|---|---|---|---|---|---|---|
| SYN-PV-014 | Negative | Recovering | +1 | 2 | 3 | No — Possible |
| SYN-PV-016 | Positive | Not recovered | 0 | 2 | 1 | No — Possible |
| SYN-PV-023 | Negative | Recovering | +1 | 2 | 3 | No — Possible |
| SYN-PV-025 | Negative | Recovered | +1 | 5 | 6 | No — Probable |

**No category changes.** The classifications are robust to this choice. The coded
field is retained as the primary input because it is the designated instrument
field, but the conflict is documented rather than resolved silently.

## 8. Limitations

1. **Six of ten questions are unscoreable.** Q5–Q10 are 0 in every case because
   medical history, placebo data, drug levels, dose variation, prior exposure
   history and objective findings are all absent. The resulting totals are a
   floor, not a full assessment.
2. **No case can be Definite or Unlikely.** Q2 contributes +2 universally and Q4
   never falls below −1, so totals are confined to 1–6 (8 if Q5 could be scored
   favourably). Both extreme categories are structurally unreachable.
3. **Q5 is the largest single gap.** Answering it would change three categories
   and add +2 to nearly every score. Its absence is the main reason the WHO-UMC
   assessment stays at Possible throughout.
4. **Coded dechallenge conflicts with narrative in 4 cases** (014, 016, 023, 025).
   Sensitivity analysis shows no category change, but the conflict is a
   data-quality issue in its own right.
5. **No severity grading, no reaction detail.** The reaction is a single term with
   no severity, duration, laboratory value or clinical course.
6. **Unknown sex in 8 of 20 cases**, limiting any demographic analysis.
7. **No denominator.** Reporting counts cannot be converted into incidence or
   comparative risk. Reporting frequency is not evidence of causation.
8. **Synthetic data.** Nothing here generalises to real clinical practice.
9. **No signal detection performed.** SYN-PV-024 (unexpected reaction with
   positive dechallenge and rechallenge) would be a natural candidate for a
   separate signal-evaluation exercise, but that is out of scope here.

## 9. Conclusion

All 20 cases were scored with the Naranjo algorithm. **13 are Probable (score
5–8) and 7 are Possible (score 1–4). No case is Definite or Unlikely, and this is
a structural property of the dataset rather than a judgement about the cases:**
six questions are unscoreable and the remaining four cap the total at 6.

The dominant driver of the Probable classifications is **positive rechallenge**
(+2), present in 13 cases. The dominant weakness is the **absent medical history**,
which leaves Q5 at zero throughout and prevents any case from being assessed for
alternative causes. On WHO-UMC, which requires alternatives to be excluded, all
20 cases are **Possible** — a divergence from Naranjo that should be reported
alongside the Naranjo result rather than in place of it.

The classifications are robust to the four cases where coded dechallenge
contradicts the narrative. The highest-confidence case is **SYN-PV-030** (score 6,
positive dechallenge and rechallenge); the weakest are **SYN-PV-014, 016, 023 and
028** (score 2, negative rechallenge). Medical history is the single follow-up
that would most improve confidence across the set.
