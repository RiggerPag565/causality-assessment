# Task 3: Causality Assessment in Clinical Trials

**Author:** Samuel Enrique C. Patoc, Pharmacovigilance Associate in Training
**Program:** VirtualWorks Pharmacovigilance Internship

> ⚠️ **SIMULATED CASE FOR TRAINING.** The subject, site, sponsor, protocol and investigational drug (CRD-205) are fictional. Nothing here is real patient data.

## Overview

This repository assesses whether an investigational drug caused an adverse event (a *causality* or *relatedness* assessment). It uses one clinical trial case in which the answer is not obvious: an acute kidney injury and hyperkalaemia in a subject on an investigational mineralocorticoid receptor antagonist (MRA) who also had several other plausible causes.

The answer file classifies the case as **Possible** and then shows what would have to change in the facts for the same case to become **Probable** or **Certain**.

## Files

| File | Contents |
| :--- | :--- |
| `README.md` | Concepts, scales and thresholds, and trial-specific rules (this file) |
| [`patient_case.md`](patient_case.md) | The subject, study context, medications, lab and drug-level trend, timeline, rechallenge, discharge summary and outcome |
| [`causality_assessment.md`](causality_assessment.md) | The assessment: temporal relationship, dechallenge, alternative causes, rechallenge, Naranjo, WHO-UMC and sensitivity analysis |

## Core Concepts

### AE vs. ADR

- **Adverse event (AE):** any untoward medical occurrence in a subject given a drug, with no causal link assumed. While the relationship is unclear, it stays an AE.
- **Adverse drug reaction (ADR):** an AE for which a causal relationship with the drug is at least a reasonable possibility.
- In an investigational trial, a serious, unexpected suspected reaction is a **SUSAR** (ICH E2A). The word *reaction* means causality has already been assessed as a reasonable possibility.

### Four factors to review

| Factor | What to look at |
| :--- | :--- |
| **Drug** | Mechanism, known class effects, whether the event is listed in the Investigator's Brochure (IB), half-life, dose, drug levels, concomitant medicines |
| **Event** | Exact clinical picture, objective confirmation (labs, imaging), how specific the event is to the drug |
| **Patient** | Comorbidities, organ function, predisposing factors, past reactions to similar drugs, genetics |
| **Clinical course** | Timing, dechallenge, rechallenge, response to corrective treatment |

### The criteria the answer must cover

1. **Temporal relationship:** did the event start *after* the drug, in a biologically plausible time?
2. **Dechallenge:** did the event improve when the drug was stopped or reduced? Check whether other things changed at the same time.
3. **Alternative causes:** can the underlying disease, another drug or an environmental trigger explain the event?
4. **Rechallenge:** did the event come back when the drug was restarted? It is often unethical or not done, and when it is done the conditions must match the original event to be informative.
5. **Response to corrective treatment:** does the response to treatment point to the drug or to another mechanism?

## Scales

### WHO-UMC system

| Category | Key features | Typical regulatory handling |
| :--- | :--- | :--- |
| **Certain** | Plausible timing; cannot be explained by disease or other drugs; positive dechallenge; recognised pharmacological phenomenon; rechallenge satisfactory if done | Related |
| **Probable / Likely** | Reasonable timing; unlikely to be due to disease or other drugs; clinically reasonable dechallenge; rechallenge not needed | Related |
| **Possible** | Reasonable timing; **could also be explained** by disease or other drugs; dechallenge unclear or lacking | Related (reasonable possibility) |
| **Unlikely** | Timing makes a relationship improbable; other explanations are plausible | Not related |
| **Conditional / Unclassified** | More data needed | Pending |
| **Unassessable / Unclassifiable** | Information insufficient or contradictory and cannot be supplemented | Pending |

### Naranjo scale

Ten questions. Each answer scores between −1 and +2. Total score:

| Total | Category |
| :---: | :--- |
| **≥ 9** | Definite |
| **5 to 8** | Probable |
| **1 to 4** | Possible |
| **≤ 0** | Doubtful |

WHO-UMC is the most widely used method in industry. Naranjo is used as a cross-check. Reviewers can reasonably differ by one category, so the reasoning matters more than the label.

## Rules Specific to Clinical Trials

- **The investigator assesses causality first,** usually while still blinded. The sponsor then assesses it separately.
- **The sponsor does not downgrade the investigator's causality.** It may record a disagreement or upgrade it. Confirm the local rule with Regulatory Affairs.
- **Blinded cases are unblinded at sponsor level** when needed to assess expedited reporting. The investigator usually stays blinded unless there is an emergency.
- **"Possible" and above count as a reasonable possibility** in most SOPs, so the event is treated as a suspected adverse reaction and goes through expectedness and seriousness review.
- **Naranjo Q6 (placebo)** cannot be scored in a blinded trial until the treatment is unblinded.
- **Spontaneous reports** (marketed products) carry *implied causality*: the fact that someone reported the event means a causal relationship is at least considered possible. This does not apply to investigator-assessed trial events.

## Case Summary

| Item | Detail |
| :--- | :--- |
| Drug | CRD-205 (investigational nonsteroidal MRA), Phase III, double-blind, placebo-controlled |
| Subject | R.D.G., 68 M, HFpEF and CKD G3a, on losartan and furosemide |
| Events | Hyperkalaemia (K⁺ 5.6 mEq/L) and acute kidney injury (creatinine 1.4 to 2.5 mg/dL) on Day 18 |
| Confounders | Acute gastroenteritis, OTC ibuprofen, losartan, furosemide |
| Dechallenge | Confounded (four agents stopped at once, IV fluids given) |
| Rechallenge | **Done, negative** (restarted 12-Nov at 10 mg, no recurrence at 15 days; conditions not identical) |
| **Classification** | **Possible** (WHO-UMC), Naranjo **+3** |

## References

1. Naranjo CA, Busto U, Sellers EM, et al. A method for estimating the probability of adverse drug reactions. *Clin Pharmacol Ther.* 1981;30(2):239–245.
2. World Health Organization, Uppsala Monitoring Centre. *The use of the WHO-UMC system for standardised case causality assessment.*
3. ICH E2A. *Clinical Safety Data Management: Definitions and Standards for Expedited Reporting.*
4. KDIGO. *Clinical Practice Guideline for Acute Kidney Injury* (2012), for AKI staging.
5. Inker LA, et al. New creatinine- and cystatin C-based equations to estimate GFR without race (CKD-EPI 2021). *N Engl J Med.* 2021;385:1737–1749.
6. Wachter RM, Gupta K. *Understanding Patient Safety.* 3rd ed. McGraw-Hill; 2018. Used for general medication-safety and polypharmacy context. Confirm chapter references against your copy.

## Version Notes

This version replaces an earlier three-case draft (VX-402, IMX-710, CRD-205) with a single, improved case, and it completes the information the assessment needs:

- Creatinine and eGFR values corrected to match CKD-EPI 2021
- Starting dose set by renal function, with pre-event monitoring labs added to show the trend before the illness
- Investigator kept blinded, with sponsor-level unblinding
- Rechallenge result, the reasons it was not done earlier, drug levels, Week 4 labs, ibuprofen and stool details, discharge summary and protocol-deviation follow-up all added to the case
- Naranjo updated to +3 (Q4 scored "No" after the negative rechallenge), with scoring notes, a sensitivity table, and an information completeness check
