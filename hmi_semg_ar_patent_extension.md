# Assistive HMI Integration: sEMG Gesture Band & AR Smart Glasses

Inspired by recent consumer advances in AR displays and neural/sEMG wristbands (e.g., Meta Ray-Ban Display ecosystem), this document outlines BioSignal's high-level roadmap for integrating assistive human-machine interfaces (HMI) with wearable cardiac monitoring.

## 1. The Clinical Problem: Emergency Activation During Incapacitation
During severe cardiac events (e.g., acute myocardial infarction, stroke, or severe arrhythmia), a patient may lose motor control or be unable to reach a smartphone to call for help. Every second counts.

## 2. sEMG Gesture Band for Emergency SOS
- A lightweight dry-electrode sEMG wristband can detect simple, deliberate muscle contractions (e.g., double-fist clench) even when gross arm movement is limited.
- Upon detecting the gesture, the band sends a BLE trigger to the BioSignal ECG patch, which relays an emergency alert (location + compressed ECG summary) to family and emergency services.

## 3. AR / Smart-Glass Visual Alerts & Accessibility
- For elderly or hearing-impaired patients, critical alerts (e.g., "Arrhythmia detected — sit down and rest") can be displayed as high-contrast visual/HUD cues on smart glasses.
- Live captions and simple visual instructions reduce alarm fatigue and improve compliance in noisy environments.

## 4. Clinical & Rehabilitation Use
- **Hospital Triage HUD:** Clinicians can view color-coded triage status and reconstructed ECG trends in their field of view during rounds or teleconsultation.
- **Cardiac Rehabilitation:** Real-time visual guidance on exercise posture combined with continuous heart-rate monitoring.

## 5. Design Principle
The AR/sEMG layer acts strictly as an optional assistive HMI and safety trigger; the core medical sensing, privacy-preserving on-device AI, and primary alerting remain within the BioSignal patch architecture.
