# Gut–Brain Axis, Circadian HRV & Wearable Sleep Phenotyping in IBS

Inspired by recent real-world wearable research in *Clinical Gastroenterology and Hepatology* (evaluating sleep and circadian heart rate variability patterns in irritable bowel syndrome, IBS, versus healthy controls over 4 weeks), this document outlines BioSignal's high-level direction for cross-disease autonomic and circadian digital phenotyping.

## 1. Study Highlights: Wearable-Derived Sleep & Circadian HRV in IBS
Using multi-week wearable data (e.g., sleep staging and HRV), recent findings indicate:
- **REM Sleep & Symptoms:** A higher proportion of REM sleep was associated with lower abdominal pain and reduced IBS symptom severity.
- **Autonomic Differences in IBS Subtypes:** Patients with diarrhea-predominant IBS (IBS-D) showed lower mean HRV and reduced circadian HRV amplitude compared with healthy controls.
- **Sex-Specific & Subtype-Specific Rhythms:** Significant differences were observed across bowel habit subtypes (e.g., IBS-C, IBS-D, IBS-M vs. healthy controls) and between sexes in circadian HRV parameters such as MESOR, amplitude, and peak time (acrophase).

## 2. Relevance to BioSignal's Multimodal Platform
- **Beyond Arrhythmia Screening:** Continuous ECG/HRV monitoring can be extended from arrhythmia detection to broader autonomic and circadian phenotyping across chronic conditions involving the gut–brain and heart–brain axes.
- **Circadian HRV Biomarkers:** Tracking circadian parameters (MESOR, amplitude, peak/acrophase) alongside sleep architecture provides context-rich longitudinal biomarkers.
- **Personalized Baselines (N-of-1):** Interpreting circadian and sleep patterns relative to an individual's own baseline helps distinguish normal variability from clinically meaningful autonomic dysregulation.
- **Equity & Subgroup Analysis:** Reporting results by sex and disease subtype highlights the importance of inclusive, subgroup-aware AI evaluation.

## 3. Multimodal Context & Edge AI Direction
- **Data Fusion:** Combining ECG/HRV, sleep/activity context (accelerometry), and patient-reported outcomes (EMA) supports real-world phenotyping.
- **Privacy-Preserving Processing:** Edge AI (TinyML) and local signal quality gating help protect sensitive physiological data while generating clinically useful summaries.
- **Human-in-the-Loop:** Wearable-derived autonomic signatures serve as screening or monitoring context and do not replace clinical diagnosis.

## 4. Conclusion
Real-world wearable studies in IBS illustrate the broader potential of continuous cardiac and sleep monitoring for understanding gut–brain–body interactions. By integrating circadian HRV, sleep context, and personalized baselines into its low-power multimodal architecture, BioSignal aims to support scalable, equitable digital phenotyping beyond cardiac arrhythmias.
