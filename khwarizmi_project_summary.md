# BioSignal Project Summary

**Project Title:** BioSignal: A Low-Power Wearable ECG Monitoring System using Compressive Sensing and TinyML
**Inventor:** Fatemeh Karimi (Electrical Engineer)

## 1. Project Overview
BioSignal is an innovative, low-cost wearable ECG patch designed for continuous cardiac monitoring and early detection of arrhythmias (like Atrial Fibrillation). By combining **Compressive Sensing (CS)** for extreme data reduction and **TinyML** for on-device AI inference, the device operates with minimal power consumption while preserving patient privacy.

## 2. Innovation & Novelty
- **Integrated CS-TinyML Pipeline:** Unlike commercial wearables that use proprietary black-box algorithms, BioSignal provides a transparent, open-source pipeline that reduces data size by 70% and classifies heartbeats locally on an STM32 microcontroller.
- **Privacy-Preserving Edge AI:** Raw patient data never leaves the device; only anonymized alerts are transmitted via BLE.

## 3. Scientific & Technical Merit
- **Signal Processing:** Implementation of a Butterworth bandpass filter and the Orthogonal Matching Pursuit (OMP) algorithm for accurate signal reconstruction.
- **Hardware Design:** Designed for low-power operation using the AD8232 AFE and STM32 MCU, optimized for cost-effective manufacturing.
- **AI Model:** A lightweight Random Forest model optimized for deployment on resource-constrained microcontrollers.

## 4. Socio-Economic Impact
- **Affordability:** The cost-effective design makes advanced cardiac care accessible to patients in developing countries and rural areas.
- **Healthcare Burden:** Early detection of arrhythmias can prevent strokes, significantly reducing long-term hospitalization costs for the healthcare system.

## 5. Future Development
- Continued hardware prototyping, clinical validation, and regulatory compliance for widespread deployment.
