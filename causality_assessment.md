# Causality Assessment: Answer

**Author:** Samuel Enrique C. Patoc, Pharmacovigilance Associate in Training
**Program:** VirtualWorks Pharmacovigilance Internship
**Case:** [`clinical_trial_case.md`](clinical_trial_case.md), R.D.G., 68 M, on CRD-205

> ⚠️ Simulated training case. All details are fictional.

---

## Bottom line

| Item | Result |
| :--- | :--- |
| Events | Hyperkalaemia (K⁺ 5.6 mEq/L) and acute kidney injury (creatinine 1.4 to 2.5 mg/dL, KDIGO stage 1) |
| **WHO-UMC** | **Possible** |
| **Naranjo** | **+4 (Possible)** |
| Why | The timing fits and the drug class causes this. But gastroenteritis with volume depletion, ibuprofen, losartan and furosemide can each push a CKD G3a patient into pre-renal AKI and hyperkalaemia, and the dechallenge cannot separate them. |

---

## 1. Four-factor review

| Factor | Findings |
| :--- | :--- |
| **Drug** | MRA class effect: hyperkalaemia and an early eGFR dip are listed in the IB. Half-life about 12 h. Dose 10 mg (not yet titrated). |
| **Event** | K⁺ 5.6 with creatinine 1.8× baseline. Pre-renal pattern: BUN:creatinine about 18, fractional excretion of urea 28%, bland sediment, no hydronephrosis, hypotension, 3 kg weight loss. |
| **Patient** | Age 68, CKD G3a, HFpEF. Already on an ARB and a loop diuretic. High baseline risk of both AKI and hyperkalaemia. |
| **Clinical course** | Onset Day 18. Recovery in 5 days after four agents were stopped together. Rechallenge not done. |

## 2. Core criteria

### Temporal relationship: **plausible**
- Onset on Day 18, which is within the first 4 weeks when hyperkalaemia from an MRA is typically seen.
- On Day 8, before any illness, K⁺ had already risen from 4.5 to 4.8 and creatinine from 1.4 to 1.5 mg/dL. This is the expected pharmacodynamic effect and gives the drug a real, if small, role.
- The acute rise, however, coincides with ibuprofen (from Day 13) and gastroenteritis (from Day 15). The timing fits every suspect, so it does not single out CRD-205.

### Dechallenge: **confounded**
- Study drug, losartan, furosemide and ibuprofen were all stopped on the same day, and IV fluids were started.
- K⁺ and creatinine recovered within 5 days. Washout of CRD-205 (about 5 half-lives, 2.5 days) fits this time course, but so does recovery of renal perfusion after volume repletion and the end of ibuprofen and the diarrhoea.
- Improvement did occur after the drug was stopped, but it cannot be attributed to stopping CRD-205 alone.

### Alternative causes: **present and strong**
- **Volume depletion** from gastroenteritis on a loop diuretic (weight down 3 kg, hypotension, pre-renal indices).
- **ARB + loop diuretic + NSAID** is the classic "triple whammy" for pre-renal AKI. ARB and NSAID also raise potassium.
- **AKI itself** lowers potassium excretion, so hyperkalaemia can follow from the AKI regardless of the MRA.
- Any of these could plausibly cause both events without the study drug.

### Rechallenge: **not performed**
- The protocol's restart criteria are already met, and the investigator's decision is pending.
- This is the single most useful missing piece of information (see Section 6).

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
| 4 | Reappeared on readministration? | Not done | 0 |
| 5 | Alternative causes that could on their own explain it? | **Yes** (gastroenteritis with volume depletion, ibuprofen, losartan, furosemide) | **−1** |
| 6 | Reaction with placebo? | Not done | 0 |
| 7 | Toxic drug concentration? | Not available (PK result blinded) | 0 |
| 8 | Dose-response relationship? | Not assessable (dose not changed) | 0 |
| 9 | Similar reaction to the same or similar drug before? | No prior MRA exposure | 0 |
| 10 | Confirmed by objective evidence? | Yes (serum K⁺, creatinine, ECG) | +1 |
| | **Total** | | **+4 (Possible, range 1 to 4)** |

**Scoring note (Q3):** Naranjo asks only whether the event improved after the drug was stopped, and it did. The confounding is already penalised in Q5, so scoring Q3 as 0 as well would count the same problem twice. If your reviewer prefers 0, the total is **+3**, which is still Possible.

## 4. WHO-UMC: **Possible**

- **Reasonable time relationship** to drug intake. Yes.
- **Could also be explained by disease or other drugs.** Yes, strongly.
- **Withdrawal information unclear.** Yes (four agents withdrawn together).

**Why not Probable:** Probable requires that the event is *unlikely* to be due to other drugs or disease. Here the opposite is true.

**Why not Unlikely:** the timing is reasonable, the class effect is established, and the Day 8 trend shows the drug was already acting on potassium and creatinine.

## 5. Event-level note

In the safety database, hyperkalaemia and acute kidney injury are separate terms and are assessed separately.

- **Hyperkalaemia:** Possible. The class effect and the Day 8 rise give the drug a contributory role.
- **Acute kidney injury:** Possible, at the weak end. It is mainly pre-renal, and the MRA contributes only through its expected hemodynamic eGFR effect. A reviewer could reasonably grade it Unlikely. If so, write down the reasoning.

## 6. What would change the classification

The same subject, with different facts:

| Scenario | Dechallenge | Rechallenge | Alternative causes | WHO-UMC | Naranjo |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Case as written** | Confounded | Not done | Present, strong | **Possible** | **+4** |
| **A. Clean dechallenge.** No gastroenteritis or ibuprofen; losartan and furosemide unchanged; only the study drug held; K⁺ and creatinine normalise in about 4 days. | Positive, clean | Not done | None found | **Probable** | +7 |
| **B. Positive rechallenge.** Scenario A, then a protocol-permitted restart at 10 mg with K⁺ ≥ 5.5 again within 2 weeks on the same background. | Positive | Positive | None found | **Certain** | +9 (Definite) |
| **C. Negative rechallenge.** Case as written, then restart at 10 mg with losartan and furosemide resumed, no NSAID, and no recurrence at 4 weeks. | Confounded | Negative | Present | **Possible** (precipitants most likely drove the event; AKI could be argued Unlikely) | +3 |

Scoring check: A is +1, +2, +1, 0, +2 (Q5), +1 = +7. B adds +2 for Q4 = +9. C is the base case with Q4 = −1, giving +3.

This shows why rechallenge and a clean dechallenge matter more than timing alone. The investigator's restart decision is the follow-up most likely to change the classification.

## 7. Why the call matters

- **Possible counts as a "reasonable possibility"** in most SOPs. The event is therefore a suspected adverse reaction and goes through seriousness and expectedness review.
- **Seriousness:** serious (hospitalization).
- **Expectedness:** hyperkalaemia and decreased eGFR are listed in IB v4.0. Acute kidney injury is not separately listed, so a reviewer should check whether AKI of this severity is covered by the reference safety information. If not, this could be an unexpected serious suspected reaction.
- **Investigator causality** (blinded) was "possibly related". The sponsor does not downgrade it, so our "Possible" agrees with it. Confirm the local rule with Regulatory Affairs.

## 8. Follow-up to request

1. The investigator's decision on restarting CRD-205, and the K⁺ and creatinine results afterwards.
2. Week 4 (Day 29) K⁺ and creatinine.
3. Exact ibuprofen doses and dates, and the number and volume of stools.
4. The CRD-205 trough concentration, now that the case is unblinded.
5. The discharge summary and fluid balance.
6. Documentation of the protocol deviations (NSAID use, study drug not held during illness) and subject retraining.

## 9. Key teaching points

1. Timing alone supports many suspects. It does not make a drug the cause.
2. When several agents are stopped together, a positive outcome says little about any one of them.
3. A strong alternative cause lowers the category (Possible instead of Probable), but Possible is still a reportable suspected reaction.
4. Rechallenge, when it is ethical and permitted, is the most informative single piece of evidence.
