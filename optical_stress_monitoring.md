# Optical Stress Monitoring (ODA Integration)

Inspired by a recent breakthrough published in *Science Magazine* (regarding an AI-powered smart ring), this document outlines the roadmap for integrating electrode-free optical stress monitoring into the BioSignal platform.

## 1. The Shift: From EDA to ODA
- **Conventional EDA (Electrodermal Activity):** Measures sweat gland activity using skin electrodes. However, it is prone to motion artifacts and skin irritation.
- **Optical Dermal Activity (ODA):** Uses light (LEDs and Photodiodes) to track changes in sweat glands and blood vessels beneath the skin. 
- **Advantage:** No electrodes needed. High accuracy (92.3% vs. 77.95% for conventional EDA).

## 2. Why BioSignal Needs Optical Stress Sensing
Stress is a major trigger for cardiac arrhythmias (e.g., stress-induced AFib). By integrating ODA into the BioSignal patch:
- **Multimodal Context:** We can distinguish between a high heart rate caused by exercise (movement data) vs. a high heart rate caused by psychological stress (ODA data).
- **Comfort:** Eliminates the need for sticky, irritating gel electrodes for stress tracking.

## 3. Hardware Integration
- The BioSignal patch will integrate a **multi-wavelength LED and Photodiode (PD) array**.
- The same optical sensor can be used for both **PPG (Heart Rate/SpO2)** and **ODA (Stress)**.
- **Edge AI:** Just like the smart ring achieved 87.53% accuracy running AI directly on the device, BioSignal's TinyML will process the optical signals locally to protect patient privacy.

## 4. Data Fusion for Cardiac Care
The ultimate goal is to fuse:
1. **ECG (Electrical):** Heart rhythm.
2. **PPG/ODA (Optical):** Vascular dynamics and stress.
3. **ACC (Motion):** Activity level.
This holistic view will allow the AI to predict stress-induced cardiac events before they occur.

## 5. Conclusion
The future of wearable health is multimodal and electrode-free. By incorporating optical stress monitoring, BioSignal becomes not just a cardiac monitor, but a comprehensive psychophysiological health companion.
