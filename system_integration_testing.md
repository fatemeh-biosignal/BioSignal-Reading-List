# System Integration Testing (SIT) Plan

This document outlines the end-to-end testing strategy to ensure that all hardware and software components of BioSignal (Patch -> BLE -> Mobile App -> Cloud -> Doctor Dashboard) work together seamlessly.

## 1. The Scope of Integration
BioSignal is a multi-tier system. Testing individual components is not enough; we must test how they interact:
- **Tier 1:** The Wearable Patch (STM32 + AD8232 + BLE).
- **Tier 2:** The Mobile App (Patient's smartphone).
- **Tier 3:** The Backend Cloud (Database + AI APIs).
- **Tier 4:** The Web Dashboard (Doctor's interface).

## 2. Key Test Scenarios

### 2.1. The "Happy Path" (Normal Operation)
- **Action:** Patient wears the patch. Normal ECG is recorded.
- **Expected Result:** Data flows via BLE to the mobile app (latency < 100ms). The app displays the real-time ECG. The data is synced to the cloud, and the doctor sees a "Green/Stable" status on the dashboard.

### 2.2. The Alert Path (Critical Event)
- **Action:** The AI detects a simulated Tachycardia.
- **Expected Result:** 
  1. The TinyML model triggers an alert.
  2. The mobile app immediately vibrates and sounds an alarm.
  3. A push notification is sent to the doctor's dashboard, turning the patient's status to "Red/Critical" within 3 seconds.

### 2.3. The Disconnection Scenario (Edge Case)
- **Action:** The patient walks out of BLE range (e.g., leaves their phone in another room).
- **Expected Result:** The patch buffers the ECG data in its local memory. When the patient returns near the phone, the app automatically reconnects and syncs the missing data without data loss.

### 2.4. Security & Authentication
- **Action:** An unauthorized smartphone tries to connect to the BioSignal patch.
- **Expected Result:** The BLE connection is rejected. The patch only pairs with the pre-authenticated MAC address of the patient's phone.

## 3. Testing Environment
- **Hardware:** 3 BioSignal prototypes, 3 smartphones (iOS and Android), 1 ST-Link debugger.
- **Software:** Postman for API testing, Wireshark for BLE packet analysis.
- **Simulator:** A Fluke patient simulator to generate standard ECG waveforms for repeatable testing.

## 4. Acceptance Criteria
- **Reliability:** The system must operate for 72 hours continuously without crashing.
- **Data Integrity:** No data packets should be corrupted during BLE transmission.
- **Latency:** The time from ECG acquisition to dashboard display must not exceed 2 seconds.

## 5. Conclusion
A system is only as strong as its weakest link. Through rigorous System Integration Testing, BioSignal ensures that the patient receives a flawless experience and the doctor receives accurate, real-time data, bridging the gap between edge hardware and cloud software.
