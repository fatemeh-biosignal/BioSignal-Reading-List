# ECG-Based Cardiometabolic Screening & Mitigating "Future Health Anxiety"

Inspired by recent research demonstrating that wearable ECG signals can be used by AI models (e.g., DiaCardia) to screen for signs of prediabetes and untreated diabetes, this document outlines BioSignal's approach to responsible predictive screening and the psychological concept of "future health anxiety."

## 1. The Opportunity: ECG as a Window Beyond Arrhythmia
Wearable ECG captures autonomic and morphological patterns that may correlate with broader cardiometabolic status. AI-driven screening on ECG alone can prompt confirmatory blood testing in individuals who might otherwise remain untested.

## 2. The Psychological Challenge: Future Health Anxiety
Continuous wearable AI creates a new phenomenon: receiving alerts about a potential future disease while feeling perfectly healthy. Without careful design, this can lead to:
- Anxiety and unnecessary panic.
- Alarm fatigue and eventual device abandonment.
- Misinterpretation of a screening signal as a confirmed diagnosis.

## 3. BioSignal's Responsible Screening Principles
- **Screening, Not Diagnosis:** Alerts are framed strictly as prompts for clinical follow-up or confirmatory testing (e.g., blood glucose/HbA1c), never as standalone diagnoses.
- **Tiered & Silent Logging:** Low-confidence deviations are logged silently for longitudinal trends; only high-specificity, context-validated events trigger immediate patient alerts.
- **Context & Personal Baseline:** Interpretation uses activity (ACC), EMA context, signal quality (SQI), and the patient's own N-of-1 baseline rather than population averages alone.
- **Explainable AI (XAI):** Patients and doctors can see which signal features contributed to an alert, improving trust and reducing ambiguity.
- **Human-in-the-Loop:** Final clinical decisions remain with healthcare professionals.

## 4. Conclusion
Predictive ECG screening has the potential to shift medicine from reactive to preventive, but its success depends on balancing early detection with psychological safety. By combining privacy-preserving edge AI with responsible alert governance, BioSignal aims to deliver actionable insights without inducing future health anxiety.
