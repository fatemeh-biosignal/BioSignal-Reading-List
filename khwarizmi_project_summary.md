# Khwarizmi Award Project Summary

**Project Title:** BioSignal: A Low-Power Wearable ECG Monitoring System using Compressive Sensing and TinyML
**Inventor:** Fatemeh Karimi (Electrical Engineer)
**Target Award:** Khwarizmi International Award (2027)

## 1. Project Overview
BioSignal is an innovative, low-cost wearable ECG patch designed for continuous cardiac monitoring and early detection of arrhythmias (like Atrial Fibrillation). By combining **Compressive Sensing (CS)** for extreme data reduction and **TinyML** for on-device AI inference, the device operates with minimal power consumption while preserving patient privacy.

## 2. Innovation & Novelty
- **Integrated CS-TinyML Pipeline:** Unlike commercial wearables that use proprietary black-box algorithms, BioSignal provides a transparent, open-source pipeline that reduces data size by 70% and classifies heartbeats locally on an STM32 microcontroller.
- **Privacy-Preserving Edge AI:** Raw patient data never leaves the device; only anonymized alerts are transmitted via BLE.

## 3. Scientific & Technical Merit
- **Signal Processing:** Implementation of a Butterworth bandpass filter and the Orthogonal Matching Pursuit (OMP) algorithm for accurate signal reconstruction.
- **Hardware Design:** Designed for low-power operation using the AD8232 AFE and STM32 MCU, with a target prototype cost of just ~$33.
- **AI Model:** A lightweight Random Forest model optimized for deployment on resource-constrained microcontrollers.

## 4. Socio-Economic Impact
- **Affordability:** The ultra-low cost makes advanced cardiac care accessible to patients in developing countries and rural areas.
- **Healthcare Burden:** Early detection of arrhythmias can prevent strokes, significantly reducing long-term hospitalization costs for the healthcare system.

## 5. Commercialization Plan
- **Target Market:** Hospitals, elderly care facilities, and high-risk patients.
- **Revenue Model:** Sale of the reusable core device and disposable patches, alongside a subscription for the AI cloud analytics dashboard (for doctors).
- **Roadmap:** Prototype validation (2027), clinical trials (2028), followed by mass production and regulatory approval (IRC/CE).

## 6. Conclusion
BioSignal represents a significant step forward in accessible, privacy-first digital health. It empowers patients and doctors with continuous, medical-grade cardiac monitoring at a fraction of the cost of traditional Holter monitors.
