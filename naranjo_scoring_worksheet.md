# Naranjo Scoring Worksheet
## 20 cases (SYN-PV-011 to SYN-PV-030)

**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Instrument:** Naranjo adverse drug reaction probability scale (10 questions)
**Disclaimer:** All cases and identifiers are fictional. Educational analysis only.

---

## 1. Question reference and score weights

| Q# | Question | Yes | No | Unknown |
|---|---|---|---|---|
| 1 | Previous conclusive reports? | +1 | 0 | 0 |
| 2 | Event after drug administered? | +2 | −1 | 0 |
| 3 | Improved on withdrawal/antagonist? | +1 | 0 | 0 |
| 4 | Reappeared on re-administration? | +2 | −1 | 0 |
| 5 | Alternative causes? | −1 | **+2** | 0 |
| 6 | Reappeared with placebo? | −1 | +1 | 0 |
| 7 | Drug level in toxic range? | +1 | 0 | 0 |
| 8 | Dose-response relationship? | +1 | 0 | 0 |
| 9 | Similar previous reaction? | +1 | 0 | 0 |
| 10 | Objective evidence? | +1 | 0 | 0 |

**Category bands:** Definite ≥ 9 · Probable 5–8 · Possible 1–4 · Unlikely ≤ 0.

Note the asymmetry on Q5: **No** earns +2 while **Yes** earns −1. Ruling out
alternative causes is strong supporting evidence — that is why it carries the
largest single positive weight after Q2 and Q4.

## 2. Operational rules applied to this dataset

| Q# | Field used | Rule |
|---|---|---|
| 1 | `ExpectednessReference` | Known → **+1** (reaction is in approved product information, i.e. conclusively reported). Unexpected → **0** (not listed; this does not prove no reports exist, so Unknown rather than No). |
| 2 | Narrative + `OnsetDays` | All 20 cases → **+2**. The narrative places the event after first dose in every case. |
| 3 | `Dechallenge` | Positive → **+1**; Negative → **0**; Unknown → **0**. The coded field is the designated instrument input. Narrative used only in sensitivity analysis (Section 6). |
| 4 | `Rechallenge` | Positive → **+2**; Negative → **−1**; Not done → **0**. |
| 5 | Medical history | **0 in all 20 cases.** Medical history is absent throughout, and the listed concomitant medicines are not established as causal alternatives without further information. Scoring this as No (+2) would require asserting the absence of alternative causes — which the data cannot support. |
| 6 | Placebo | **0 in all 20 cases.** No placebo challenge recorded. |
| 7 | Drug levels | **0 in all 20 cases.** No serum level measured or reported. |
| 8 | Dose variation | **0 in all 20 cases.** No rechallenge at a different dose, no dose-response data. |
| 9 | Prior exposure | **0 in all 20 cases.** No history of prior exposure or previous similar reaction recorded. |
| 10 | Objective findings | **0 in all 20 cases.** No laboratory, imaging, or clinician-documented objective finding recorded. Rash and oedema are clinically observable, but the dataset does not state they were clinician-confirmed, so 0 is used rather than +1. |

## 3. Naranjo scoring matrix

| Case | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 | Q9 | Q10 | **Total** | **Category** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SYN-PV-011 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-012 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-013 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-014 | 1 | 2 | 0 | −1 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | Possible |
| SYN-PV-015 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-016 | 0 | 2 | 1 | −1 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | Possible |
| SYN-PV-017 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-018 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-019 | 1 | 2 | 1 | −1 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | Possible |
| SYN-PV-020 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | Possible |
| SYN-PV-021 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **4** | Possible |
| SYN-PV-022 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-023 | 1 | 2 | 0 | −1 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | Possible |
| SYN-PV-024 | 0 | 2 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-025 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-026 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-027 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-028 | 1 | 2 | 0 | −1 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | Possible |
| SYN-PV-029 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **5** | Probable |
| SYN-PV-030 | 1 | 2 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **6** | Probable |

**Distribution:** Probable **13** · Possible **7** · Definite **0** · Unlikely **0**.

## 4. Scoring basis — evidence behind each variable item

Q2 is +2 in every case and Q5–Q10 are 0 in every case, so only Q1, Q3 and Q4
vary. This table shows what drove each variable score.

| Case | Q1 basis | Q3 basis | Q4 basis |
|---|---|---|---|
| SYN-PV-011 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-012 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-013 | Known → +1 | Dechallenge Negative → 0 | Rechallenge Positive → +2 |
| SYN-PV-014 | Known → +1 | Dechallenge Negative → 0 | Rechallenge Negative → −1 |
| SYN-PV-015 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-016 | **Unexpected → 0** | Dechallenge Positive → +1 | Rechallenge Negative → −1 |
| SYN-PV-017 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-018 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-019 | Known → +1 | Dechallenge Positive → +1 | Rechallenge Negative → −1 |
| SYN-PV-020 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Not done → 0 |
| SYN-PV-021 | Known → +1 | Dechallenge Positive → +1 | Rechallenge Not done → 0 |
| SYN-PV-022 | Known → +1 | Dechallenge Negative → 0 | Rechallenge Positive → +2 |
| SYN-PV-023 | Known → +1 | Dechallenge Negative → 0 | Rechallenge Negative → −1 |
| SYN-PV-024 | **Unexpected → 0** | Dechallenge Positive → +1 | Rechallenge Positive → +2 |
| SYN-PV-025 | Known → +1 | Dechallenge Negative → 0 | Rechallenge Positive → +2 |
| SYN-PV-026 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-027 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-028 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Negative → −1 |
| SYN-PV-029 | Known → +1 | Dechallenge Unknown → 0 | Rechallenge Positive → +2 |
| SYN-PV-030 | Known → +1 | Dechallenge Positive → +1 | Rechallenge Positive → +2 |

## 5. Structural constraint: why no case can be Definite or Unlikely

This is the most important finding on the worksheet, and it follows from the
rules in Section 2 rather than from any individual case.

- **Q2 is +2 in all 20 cases.** The event always follows drug administration.
- **Q5–Q10 are 0 in all 20 cases.** Six questions have no scoreable data.
- The variable items are Q1 (0 or +1), Q3 (0 or +1) and Q4 (−1, 0, or +2).

Therefore:

- **Maximum possible total = 2 + 1 + 1 + 2 = 6.** No case can exceed 6, and
  **Definite requires ≥ 9**. A Definite classification is structurally unreachable.
- **Minimum possible total = 2 + 0 + 0 + (−1) = 1.** No case can fall to 0 or
  below, and **Unlikely requires ≤ 0**. An Unlikely classification is also
  structurally unreachable.

**Every case in this dataset must therefore land in Possible or Probable.** Any
submission showing a Definite or an Unlikely result for these cases has either
miscoded a question or invented evidence.

Even if Q5 could be answered No (+2) for all cases — which the absent medical
history does not permit — the maximum would rise only to **8**, still Probable.
Reaching 9 would require at least one point from Q6–Q10, none of which is
available in this dataset.

## 6. Sensitivity analysis: coded dechallenge vs narrative outcome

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

## 7. What would raise confidence, question by question

| Question | What is missing | Effect if available |
|---|---|---|
| Q5 | Medical history, comorbidities, alternative aetiologies | +2 per case if no alternative cause found — the single largest gain |
| Q6 | Placebo challenge | +1 if reaction did not recur (rarely appropriate to perform) |
| Q7 | Serum drug concentration | +1 if in toxic range |
| Q8 | Rechallenge at a different dose | +1 if dose-dependent |
| Q9 | Prior exposure and prior reaction history | +1 if a similar reaction occurred before |
| Q10 | Laboratory or clinician-documented objective finding | +1 if confirmed |

Q5 is the highest-value follow-up: it would move **3 cases** (SYN-PV-019, 020,
021) from Possible to Probable, taking the Probable count from 13 to 16.
