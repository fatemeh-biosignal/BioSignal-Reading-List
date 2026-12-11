# Data Privacy Impact Assessment (DPIA)

This document assesses the privacy risks associated with the BioSignal device and outlines the measures taken to protect patient data, in compliance with GDPR (Europe) and national data protection regulations.

## 1. Description of Data Processing
- **Data Collected:** Raw ECG signals, heart rate (BPM), arrhythmia alerts, and device location (optional).
- **Data Subjects:** Patients with cardiovascular conditions and their healthcare providers (doctors).
- **Processing Method:** Edge AI (TinyML) processes the ECG data locally on the STM32 microcontroller. Only anonymized alerts are transmitted via BLE to the mobile app.

## 2. Necessity and Proportionality
- **Necessity:** Continuous ECG monitoring is essential for detecting intermittent arrhythmias that a standard 10-second clinic ECG would miss.
- **Proportionality:** We only collect the minimum data required (data minimization). Raw data is NOT sent to the cloud, ensuring the patient's privacy is inherently protected.

## 3. Risk Assessment
| Risk | Likelihood | Severity | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **BLE Interception** | Medium | High | AES-128 encryption for all wireless communication. |
| **Device Theft** | Low | High | Tamper detection and remote wipe capability via the mobile app. |
| **Cloud Breach** | Low | High | No raw data in the cloud; only anonymized alerts are stored with AES-256 encryption. |

## 4. Measures to Address Risks
- **Pseudonymization:** Patient IDs are replaced with random UUIDs.
- **Access Control:** Role-Based Access Control (RBAC) ensures only the assigned doctor can view a patient's data.
- **Privacy by Design:** The entire architecture is built around "On-Device AI," meaning sensitive data never leaves the patient's body.

## 5. Conclusion
The BioSignal system employs a Privacy-by-Design approach. By processing data on the edge (TinyML), the risk of a massive data breach is virtually eliminated. The benefits of early arrhythmia detection significantly outweigh the minimal, well-mitigated privacy risks.
