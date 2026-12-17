# Wearables & Digital Biomarkers at Scale: Detection, Validation, Intervention

Inspired by the PMWC 2027 session on *Wearables & Digital Biomarkers at Scale* and the Apple Heart Study (419,000+ participants; 34% of irregular pulse alerts confirmed as atrial fibrillation during follow-up), this document outlines BioSignal's approach to turning continuous physiological data into clinically meaningful outcomes.

## 1. The Three Challenges of Digital Biomarkers
1. **Detection:** Can wearables identify meaningful anomalies before symptoms appear?
2. **Validation:** How do we separate clinically meaningful changes from normal day-to-day physiological fluctuations?
3. **Intervention:** When should a digital biomarker trigger a clinical decision, and who remains responsible?

## 2. BioSignal's Alignment
- **Detection (CS + TinyML):** Compressive Sensing reduces data volume while preserving diagnostic morphology; an on-device TinyML classifier performs continuous arrhythmia screening without cloud dependency.
- **Validation (Clinical Context + SQI + XAI):** We combine signal quality indices, patient-specific baselines, and explainable feature importance so that alerts reflect true anomalies rather than motion artifacts or normal variability.
- **Intervention (Human-in-the-Loop):** BioSignal is positioned as a high-specificity screening tool. Critical alerts are tiered, and final diagnosis or intervention always requires clinical confirmation.

## 3. From Data Collection to Clinical Outcome
Collecting more raw data is not the final goal. The goal is to transform continuous monitoring into actionable, validated, and safe clinical pathways — reducing alarm fatigue and enabling timely cardiology review.

## 4. Conclusion
By addressing detection, validation, and intervention together, BioSignal aims to move beyond simple data collection toward scalable, trustworthy digital biomarkers for cardiac care.
