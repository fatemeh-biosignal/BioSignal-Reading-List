# Remote Patient Monitoring & EMA Strategy

Inspired by large-scale remote health studies (like Apple's Health AI Usage Study), this document outlines how BioSignal integrates continuous passive sensing with Ecological Momentary Assessment (EMA).

## 1. What is EMA?
Ecological Momentary Assessment (EMA) is a research method where patients report their symptoms, feelings, or behaviors in real-time within their natural environment, rather than recalling them later at a clinic.

## 2. BioSignal's Dual-Layer Monitoring
### Layer 1: Passive Sensing (Continuous)
- The BioSignal ECG patch continuously monitors the heart's electrical activity and uses TinyML to detect arrhythmias (e.g., AFib).
- It also tracks activity levels via an accelerometer (if integrated).

### Layer 2: Active EMA (Event-Contingent)
- **Event-Triggered:** If the device detects an arrhythmia, the mobile app immediately prompts the patient with an EMA survey: *"We noticed an irregular heartbeat. How are you feeling right now? (Asymptomatic / Palpitations / Dizziness / Chest Pain)."*
- **Time-Triggered:** Random prompts during the day asking the patient to rate their stress or fatigue levels on a scale of 1-10.

## 3. The Power of Data Fusion
By combining passive ECG data with active EMA reports, the TinyML model can be trained to distinguish between:
- **True Positives with Symptoms:** Arrhythmia + Patient feels dizzy -> High-priority alert to the doctor.
- **True Positives without Symptoms:** Arrhythmia + Patient feels fine -> Logged for routine review.
- **False Positives:** ECG anomaly + Patient feels fine + High motion detected -> Filtered out by the AI.

## 4. Addressing Retention and Accessibility
- **Retention:** To keep patients engaged (avoiding the drop-off seen in remote studies), the app will use gamification and educational notifications.
- **Accessibility:** Unlike Apple's study (which requires an iPhone 15 Pro), BioSignal is designed to be low-cost and compatible with budget Android smartphones, ensuring equitable access.

## 5. Clinician Dashboard Integration
- The EMA data will be summarized in a "Visit Prep Summary" (similar to the Apple concept) so that the cardiologist can see a timeline of the patient's symptoms alongside the ECG waveforms.
