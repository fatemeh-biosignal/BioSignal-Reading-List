# BioSignal Product Data Sheet

**Product Name:** BioSignal Wearable ECG Patch
**Version:** 1.0 (Prototype)
**Manufacturer:** Independent Researcher (Fatemeh Karimi)

## 1. Product Overview
A low-power, single-lead wearable ECG patch designed for continuous cardiac monitoring and on-device AI-based arrhythmia detection.

## 2. Technical Specifications
- **Dimensions:** 60mm x 40mm x 8mm (approx.)
- **Weight:** < 15 grams
- **Sensor:** AD8232 Analog Front-End (ECG)
- **Microcontroller:** STM32F407 (ARM Cortex-M4)
- **Wireless Connectivity:** Bluetooth Low Energy (BLE 5.0)
- **Battery:** 3.7V Li-Po, 500mAh (Estimated life: 3 days)
- **Sampling Rate:** 250 Hz
- **Resolution:** 12-bit

## 3. AI & Software Features
- **Compressive Sensing:** 70% data reduction (saves battery).
- **On-Device AI:** Random Forest classifier running locally on the MCU.
- **Privacy:** No raw ECG data is transmitted to the cloud.
- **Alerts:** Bradycardia (<60 BPM) and Tachycardia (>100 BPM).

## 4. Environmental & Safety Standards
- **Operating Temperature:** 10°C to 40°C
- **Water Resistance:** IP67 (Sweat and splash-proof)
- **Electrical Safety:** Compliant with IEC 60601-1 (Design phase)
- **Biocompatibility:** Medical-grade silicone adhesive (ISO 10993)

## 5. Intended Use
For continuous monitoring of high-risk patients at home or in clinical settings. This device is a screening tool and does not replace professional medical diagnosis.
