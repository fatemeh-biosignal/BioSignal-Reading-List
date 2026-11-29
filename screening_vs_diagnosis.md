# Screening vs. Diagnosis (The BioSignal Approach)

Inspired by recent industry developments (e.g., Apple and Google's hypertension screening features), this document clarifies BioSignal's position as a screening tool, not a diagnostic device.

## 1. The Core Philosophy: "Screen, Don't Measure"
As seen with Apple's Hypertension Notification Feature (Sensitivity: 41.2%, Specificity: 92.3%) and Google's Nature study (Sensitivity: 65.8%, Specificity: 90%), smart wearables are designed to **screen** for anomalies to encourage clinical visits, not to replace gold-standard medical equipment.

## 2. BioSignal's Positioning
- **What BioSignal is:** A **Screening Tool**. It uses Compressive Sensing and TinyML to detect early signs of arrhythmias (like AFib) during daily life. 
- **What BioSignal is NOT:** A replacement for a 12-lead ECG, a Holter monitor, or a doctor's diagnosis.

## 3. The Importance of High Specificity
Like Apple and Google, BioSignal prioritizes **high specificity** (reducing false positives). 
- *Why?* "Alarm fatigue" is a major issue in healthcare. If the device sends too many false alerts, patients will ignore it, and doctors will lose trust. 
- *How?* Our TinyML Random Forest model is tuned to only trigger an alert when it is highly confident about the arrhythmia pattern.

## 4. The Clinical Pathway
1. **BioSignal Alert:** "Irregular heartbeat detected."
2. **Patient Action:** The patient is encouraged to visit a cardiologist.
3. **Clinical Diagnosis:** The cardiologist uses a gold-standard 12-lead ECG or Holter monitor to confirm the diagnosis.
