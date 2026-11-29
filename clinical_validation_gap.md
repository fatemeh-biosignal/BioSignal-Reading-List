# The Clinical Validation Gap in Consumer Wearables

Inspired by a recent JMIR study (2026) on SpO2 accuracy during controlled hypoxia, this document highlights a critical flaw in commercial wearables and how BioSignal aims to avoid it.

## 1. The Problem: Calibrating on the Healthy, Marketing to the Sick
- **The Flaw:** Consumer wearables (like smartwatches measuring SpO2) are typically calibrated on healthy individuals (e.g., 95-100% oxygen saturation).
- **The Reality:** These devices are marketed for clinical conditions (like sleep apnea) where oxygen drops below 90%. In this range, the devices extrapolate data and often provide dangerously inaccurate readings (overestimating SpO2).

## 2. Implications for AI-Based ECG (Arrhythmia Detection)
A similar risk exists for AI in ECG monitoring:
- If a TinyML model is trained only on "clean" or "healthy" ECG data, it may fail to detect complex, multi-focal arrhythmias in critically ill patients.
- **Data Drift:** A model that works perfectly on a 30-year-old athlete may fail on a 75-year-old patient with heart failure.

## 3. BioSignal's Commitment to Rigorous Validation
To avoid the "Clinical Validation Gap," BioSignal enforces:
1. **Validation on Real Patient Data:** We will train and test our AI on the MIT-BIH Arrhythmia Database, which contains complex, real-world pathological signals (not just synthetic healthy data).
2. **Edge-Case Testing:** Our model will be specifically tested on low-quality signals, motion artifacts, and extreme heart rates (Bradycardia < 40 BPM, Tachycardia > 150 BPM).
3. **Transparency in Limitations:** As stated in our `model_card.md`, we will explicitly document the limitations of our AI and refrain from over-marketing it as a diagnostic replacement.

## 4. Conclusion
Hardware sensors (like SpO2 or ECG) are only as good as their calibration and validation data. BioSignal prioritizes clinical truth over marketing hype, ensuring that the AI is safe and accurate for the people who need it most.
