# Electrode Placement & Signal Quality Guide

Inspired by clinical insights on 12-lead ECG placement (e.g., V1-V6), this document highlights the critical importance of electrode placement for the BioSignal wearable patch and outlines our mitigation strategies.

## 1. The Challenge: Misplacement Artifacts
As clinical studies show, moving an ECG electrode just a few centimeters can change the morphology of the waveform, making a healthy heart look sick (false positive) or hiding a real problem (false negative).

## 2. BioSignal's Approach: Simplifying Placement
Unlike a hospital 12-lead ECG (which requires placing 10 electrodes by a trained nurse), BioSignal uses a **single-lead or dual-lead patch**. 
- **Target Placement:** The patch is designed to be placed on the **left upper chest** (similar to Lead I or V2/V3).
- **Visual Guide:** The mobile app will include an augmented reality (AR) guide or clear video tutorial showing the patient exactly where to stick the patch.
- **Anchor Point:** The patch design includes a notch to align with the sternum (breastbone) to ensure consistent placement every time.

## 3. Mitigating Misplacement via AI
Even with the best instructions, human error happens. We will use TinyML to detect potential misplacement:
- **Signal Quality Index (SQI):** If the signal amplitude is too low or the morphology is inverted, the app will alert the user: *"Patch seems to be misplaced. Please check the instruction manual."*
- **Baseline Comparison:** If a new reading looks drastically different from the patient's previous baseline (recorded at the doctor's office), the system flags it as a potential artifact rather than a true arrhythmia.

## 4. Clinical Value
By ensuring correct placement and using AI to filter out artifacts, BioSignal reduces "alarm fatigue" for doctors and ensures that the data collected is clinically actionable.

## 5. Conclusion
A medical device is only as good as the data it collects. By prioritizing electrode placement and signal quality, BioSignal ensures that the AI is analyzing a true cardiac signal, not an artifact of poor placement.
