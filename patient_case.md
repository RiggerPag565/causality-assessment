# Causality Assessment: Answer

**Author:** Samuel Enrique C. Patoc, Pharmacovigilance Associate in Training
**Program:** VirtualWorks Pharmacovigilance Internship
**Case:** [`clinical_trial_case.md`](clinical_trial_case.md), R.D.G., 68 M, on CRD-205 (data cut 27-Nov-2026)

> ⚠️ Simulated training case. All details are fictional.

---

## Bottom line

| Item | Result |
| :--- | :--- |
| Events | Hyperkalaemia (K⁺ 5.6 mEq/L) and acute kidney injury (creatinine 1.4 to 2.5 mg/dL, KDIGO stage 1) |
| **WHO-UMC** | **Possible** |
| **Naranjo** | **+3 (Possible)** |
| Why | The timing fits and the drug class causes this. But gastroenteritis with volume depletion, ibuprofen, losartan and furosemide can each push a CKD G3a patient into pre-renal AKI and hyperkalaemia, the dechallenge cannot separate them, and the event **did not recur on rechallenge**. |

---

## 1. Four-factor review

| Factor | Findings |
| :--- | :--- |
| **Drug** | MRA class effect: hyperkalaemia and an early eGFR dip are listed in the IB. Half-life about 12 h. Dose 10 mg. Drug levels were within the expected IB range (trough 41 ng/mL on Day 8; 74 ng/mL 2.5 h post-dose on Day 18), so no accumulation. |
| **Event** | K⁺ 5.6 with creatinine 1.8× baseline. Pre-renal pattern: BUN:creatinine about 18, fractional excretion of urea 28%, bland sediment, no hydronephrosis, hypotension, 3 kg weight loss. |
| **Patient** | Age 68, CKD G3a, HFpEF. Already on an ARB and a loop diuretic. High baseline risk of both AKI and hyperkalaemia. |
| **Clinical course** | Onset Day 18. Recovery in 5 days after four agents were stopped together. Restarted after 11 days off drug, with no recurrence at 15 days. |

## 2. Core criteria

### Temporal relationship: **plausible**
- Onset on Day 18, within the first 4 weeks when hyperkalaemia from an MRA is typically seen.
- On Day 8, before any illness, K⁺ had already risen from 4.5 to 4.8 and creatinine from 1.4 to 1.5 mg/dL. This is the expected pharmacodynamic effect and gives the drug a real, if small, role.
- The acute rise, however, coincides with ibuprofen (from Day 13) and gastroenteritis (from Day 15). The timing fits every suspect, so it does not single out CRD-205.

### Dechallenge: **confounded**
- Study drug, losartan, furosemide and ibuprofen were all stopped on the same day, and IV fluids were started.
- K⁺ and creatinine recovered within 5 days. Washout of CRD-205 (about 5 half-lives, 2.5 days) fits this time course, but so does recovery of renal perfusion after volume repletion and the end of ibuprofen and the diarrhoea.
- On Day 29, off CRD-205 for 11 days and back on losartan and a halved furosemide dose, K⁺ was 4.5 and creatinine 1.5. The background regimen is stable without the study drug and without precipitants.
- Improvement did occur after the drug was stopped, but it cannot be attributed to stopping CRD-205 alone.

### Alternative causes: **present and strong**
- **Volume depletion** from gastroenteritis on a loop diuretic (weight down 3 kg, hypotension, pre-renal indices).
- **ARB + loop diuretic + NSAID** is the classic "triple whammy" for pre-renal AKI. ARB and NSAID also raise potassium.
- **AKI itself** lowers potassium excretion, so hyperkalaemia can follow from the AKI regardless of the MRA.
- Any of these could plausibly cause both events without the study drug.

### Rechallenge: **done, negative**
- CRD-205 10 mg was restarted on 12-Nov after medical monitor approval. At Day 8 (K⁺ 4.9, creatinine 1.6) and Day 15 (K⁺ 4.8, creatinine 1.6), neither hyperkalaemia nor AKI recurred. Trough levels were normal (44 ng/mL).
- **What it tells us:**
  1. The drug alone at 10 mg, on the usual background, does not cause K⁺ ≥ 5.5 or AKI in this subject.
  2. The small rise on rechallenge (K⁺ 4.5 to 4.9, creatinine 1.5 to 1.6) repeats the expected effect seen on Day 8 (4.5 to 4.8 and 1.4 to 1.5). The drug does act on potassium and creatinine, mildly.
  3. The precipitants (volume depletion, NSAID) were probably needed for the event to occur.
- **What it does not tell us:** this was not an identical rechallenge. Furosemide was at half the earlier dose, and there was no NSAID or gastroenteritis. A negative result therefore does not exclude a contributory role of the drug in the original event.

### Response to corrective treatment: **points away from the drug alone**
- IV fluids and stopping nephrotoxic and potassium-raising co-medications corrected both events, without any potassium-lowering therapy. This fits a pre-renal, hemodynamic mechanism in which potassium follows GFR.

### Blinding
- The investigator assessed the case blinded. Sponsor-level unblinding on 04-Nov showed active CRD-205, so a placebo cause is excluded. Naranjo Q6 (placebo response) is still scored 0, because no placebo exposure occurred.

## 3. Naranjo scale

| # | Question | Answer | Score |
| :-- | :--- | :--- | :--: |
| 1 | Previous conclusive reports of this reaction? | Yes (MRA class effect, listed in the IB) | +1 |
| 2 | Event appeared after the drug was given? | Yes (Day 18) | +2 |
| 3 | Improved when the drug was discontinued? | Yes, though confounded (see note) | +1 |
| 4 | Reappeared on readministration? | **No** (restarted 12-Nov, no recurrence at 15 days) | **−1** |
| 5 | Alternative causes that could on their own explain it? | **Yes** (gastroenteritis with volume depletion, ibuprofen, losartan, furosemide) | **−1** |
| 6 | Reaction with placebo? | Not done | 0 |
| 7 | Toxic drug concentration? | No (levels within the expected range) | 0 |
| 8 | Dose-response relationship? | Not assessable (dose not changed) | 0 |
| 9 | Similar reaction to the same or similar drug before? | No prior MRA exposure | 0 |
| 10 | Confirmed by objective evidence? | Yes (serum K⁺, creatinine, ECG) | +1 |
| | **Total** | | **+3 (Possible, range 1 to 4)** |

**Scoring notes**
- **Q3:** Naranjo asks only whether the event improved after the drug was stopped, and it did. The confounding is already penalised in Q5, so scoring Q3 as 0 as well would count it twice. If your reviewer prefers 0, the total is **+2**, still Possible.
- **Q4:** the mild rise in K⁺ and creatinine on rechallenge is not the event itself, so Q4 is scored "No".

## 4. WHO-UMC: **Possible**

- **Reasonable time relationship** to drug intake. Yes.
- **Could also be explained by disease or other drugs.** Yes, strongly.
- **Withdrawal information unclear.** Yes (four agents withdrawn together).

**Why not Probable:** Probable requires that the event is *unlikely* to be due to other drugs or disease. Here the opposite is true.

**Why not Unlikely:** the timing is reasonable, the class effect is established, and both Day 8 and the rechallenge show the drug mildly raising potassium and creatinine. A contributory role stays reasonable. The negative rechallenge makes Unlikely a defensible alternative, so the reasoning should be written down.

## 5. Event-level note

In the safety database, hyperkalaemia and acute kidney injury are separate terms and are assessed separately.

- **Hyperkalaemia:** Possible. The class effect, the Day 8 rise and the small rise on rechallenge give the drug a contributory role.
- **Acute kidney injury:** Possible at the weak end. It is mainly pre-renal, drug levels were normal, and it did not recur on rechallenge. Unlikely is a reasonable grade for this term.

## 6. What would change the classification

| Scenario | Dechallenge | Rechallenge | Alternative causes | WHO-UMC | Naranjo |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Case as written** (data cut 27-Nov) | Confounded | **Negative** | Present, strong | **Possible** | **+3** |
| Same case before the rechallenge result (data cut 06-Nov) | Confounded | Not done | Present, strong | Possible | +4 |
| **A. Clean dechallenge.** No gastroenteritis or ibuprofen; losartan and furosemide unchanged; only the study drug held; K⁺ and creatinine normalise in about 4 days. | Positive, clean | Not done | None found | **Probable** | +7 |
| **B. Positive rechallenge.** Scenario A, then a restart at 10 mg with K⁺ ≥ 5.5 again within 2 weeks on the same background. | Positive | Positive | None found | **Certain** | +9 (Definite) |

Scoring check: A is +1, +2, +1, 0, +2 (Q5), +1 = +7. B adds +2 for Q4 = +9. The case as written is +1, +2, +1, −1, −1, +1 = +3. Before the rechallenge it was +4.

This shows why a clean dechallenge and a rechallenge matter more than timing alone. Here the negative rechallenge lowered the score by one point and supports the precipitants as the main driver.

## 7. Why the call matters

- **Possible counts as a "reasonable possibility"** in most SOPs. The event is therefore a suspected adverse reaction and goes through seriousness and expectedness review.
- **Seriousness:** serious (hospitalization).
- **Expectedness:** hyperkalaemia and decreased eGFR are listed in IB v4.0. Acute kidney injury is not separately listed, so a reviewer should check whether AKI of this severity is covered by the reference safety information. If not, this could be an unexpected serious suspected reaction.
- **Investigator causality** (blinded) was "possibly related", unchanged after rechallenge. The sponsor does not downgrade it, so our "Possible" agrees with it. Confirm the local rule with Regulatory Affairs.
- **Protocol deviations** (NSAID use, study drug not held during illness) were recorded and the subject was retrained. They explain part of the confounding and do not change the causality call.

## 8. Information completeness check

| Information needed | Where it is in the case | Status |
| :--- | :--- | :--- |
| Restart decision and rechallenge result | Case, Section 8 | Provided (negative at 15 days) |
| Week 4 K⁺ and creatinine | Case, Section 4 (12-Nov) | Provided |
| Ibuprofen doses and dates | Case, Sections 3 and 5 | Provided (400 mg TID, 27 to 31-Oct, about 14 tablets) |
| Stool and fluid details | Case, Section 5 | Provided |
| CRD-205 drug levels | Case, Section 4 | Provided (within expected range) |
| Discharge summary and fluid balance | Case, Section 7 | Provided |
| Protocol deviations and retraining | Case, Sections 8 and 9 | Provided |

Nothing further is needed to classify the case. A later titration to 20 mg, or a recurrence on continued dosing, would be new follow-up information and would require reassessment.

## 9. Key teaching points

1. Timing alone supports many suspects. It does not make a drug the cause.
2. When several agents are stopped together, a positive outcome says little about any one of them.
3. A strong alternative cause lowers the category (Possible instead of Probable), but Possible is still a reportable suspected reaction.
4. A negative rechallenge counts against the drug, but only as strongly as the rechallenge matches the original conditions. Here it did not.
