# Data Annotation & Ground Truth Strategy

This document outlines the process for labeling ECG data (Ground Truth) to train the TinyML model, ensuring high accuracy and clinical validity.

## 1. The Importance of Ground Truth
A machine learning model is only as good as the data it is trained on. For ECG monitoring, incorrectly labeled data (e.g., marking an artifact as an arrhythmia) can lead to dangerous false alarms or missed diagnoses.

## 2. Annotation Standards
To ensure consistency, we will adhere to the **AAMI (Association for the Advancement of Medical Instrumentation) EC57** standard for ECG beat classification.
- **N (Normal):** Normal sinus rhythm.
- **S (Supraventricular ectopic):** Premature atrial contractions (PAC).
- **V (Ventricular ectopic):** Premature ventricular contractions (PVC).
- **F (Fusion):** Fusion of ventricular and normal beats.
- **Q (Unknown):** Unclassifiable or noisy beats.

## 3. The Annotation Process
1. **Initial Labeling:** Open-source datasets (like MIT-BIH) come with pre-existing annotations. We will use these as the baseline.
2. **Expert Review:** For our own collected data (from future clinical trials), a licensed cardiologist will review and label the waveforms.
3. **Inter-Rater Reliability:** To minimize human error, 20% of the data will be labeled by two different cardiologists. We will calculate the **Cohen's Kappa score** to ensure they agree (Target: Kappa > 0.80).

## 4. Handling Disagreements
If two cardiologists disagree on a specific heartbeat:
- The beat is flagged for a third, senior cardiologist (tie-breaker).
- If it remains ambiguous, the beat is labeled as "Unknown" (Q) and excluded from the training set to avoid confusing the AI model.

## 5. Data Privacy & Anonymization
- All patient identifiers (names, dates) are removed before annotation.
- Annotators only see the raw ECG waveform and the generic patient age/gender (if relevant to the arrhythmia).

## 6. Conclusion
High-quality data annotation is the most expensive yet most critical step in building medical AI. By following strict clinical standards, BioSignal ensures its AI is reliable, safe, and ready for clinical deployment.
