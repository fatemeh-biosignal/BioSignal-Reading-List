# BioSignal Product Data Sheet (Overview)

**Product Name:** BioSignal Wearable ECG Patch
**Version:** 1.0 (Prototype)
**Developer:** Fatemeh Karimi (Electrical Engineer)

## 1. Product Overview
A low-power, single-lead wearable ECG patch designed for continuous cardiac monitoring and on-device AI-based arrhythmia detection.

## 2. Technical Specifications
- **Form Factor:** Compact, lightweight, ergonomic patch (< 15 grams)
- **Sensor:** AD8232 Analog Front-End (ECG)
- **Microcontroller:** STM32F407 (ARM Cortex-M4)
- **Wireless Connectivity:** Bluetooth Low Energy (BLE 5.0)
- **Power:** Rechargeable Li-Po battery (extended multi-day operation)
- **Sampling Rate:** 250 Hz
- **Resolution:** 12-bit

## 3. AI & Software Features
- **Compressive Sensing:** 70% data reduction (saves battery).
- **On-Device AI:** Random Forest classifier running locally on the MCU.
- **Privacy:** No raw ECG data is transmitted to the cloud.
- **Alerts:** Bradycardia (<60 BPM) and Tachycardia (>100 BPM).

## 4. Environmental & Safety Standards
- **Water Resistance:** Splash and sweat resistant.
- **Electrical Safety:** Designed in compliance with IEC 60601-1 principles.
- **Biocompatibility:** Medical-grade hypoallergenic silicone adhesive (ISO 10993 compliant).

## 5. Intended Use
For continuous monitoring of high-risk patients at home or in clinical settings. This device is a screening tool and does not replace professional medical diagnosis.
