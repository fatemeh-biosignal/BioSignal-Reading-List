# Explainable AI (XAI) in Medical Diagnostics

This document outlines the strategy for ensuring that BioSignal's TinyML models are transparent and explainable to clinicians, complying with the "Right to Explanation" in medical AI regulations.

## 1. The Problem: The "Black Box" Dilemma
Deep learning models often act as black boxes. If the BioSignal patch detects an arrhythmia, a cardiologist will ask: *"Why? Which part of the ECG waveform triggered this alert?"* Without a clear answer, doctors will not trust the device.

## 2. Our Advantage: Random Forest & Feature Importance
Unlike deep neural networks, Random Forest models (which we use in `tinyml_classifier.py`) are inherently more interpretable.
- **Gini Importance:** We can extract the "Feature Importance" from the model. This tells us exactly which time-steps of the ECG heartbeat (e.g., the QRS complex) were most critical for the AI's decision.
- **Visualization:** The mobile app will highlight the specific part of the ECG wave that the AI flagged, showing the doctor exactly what the algorithm "saw."

## 3. Advanced XAI: SHAP Values (Future Phase)
For more complex models (like 1D-CNNs in the future), we will implement **SHAP (SHapley Additive exPlanations)**.
- **What is SHAP?** Based on cooperative game theory (mathematics), SHAP calculates the contribution of each feature to the final prediction.
- **Benefit:** It provides a mathematically rigorous way to explain *why* the model predicted "Arrhythmia" (e.g., "Feature X increased the risk by 30%, while Feature Y decreased it by 10%").

## 4. Clinical Trust and Legal Compliance
- **FDA & CE Guidelines:** Regulatory bodies require AI-based medical devices to be explainable.
- **Human-in-the-Loop:** By providing visual explanations, the doctor can verify the AI's logic, reducing the risk of misdiagnosis and increasing clinical trust.

## 5. Conclusion
Explainable AI is not just a technical requirement; it is an ethical necessity. By prioritizing transparency, BioSignal ensures that doctors remain in control and that the AI acts as a trusted assistant, not an unpredictable machine.
