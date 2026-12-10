# Acoustic Sensing & Sonar Integration (EchoMotion)

Inspired by breakthrough research at Cornell University (EchoMotion), this document outlines the roadmap for integrating low-power acoustic (sonar) sensing into the BioSignal platform.

## 1. The Technology: Smartwatch Sonar
- **Mechanism:** Using the device's built-in speaker to emit inaudible ultrasonic signals and the microphone to capture the echoes.
- **Advantage:** Tracks whole-body movement (skeleton tracking) without the need for a camera. It draws only 12 milliwatts of power (40x less than a wearable camera) and preserves patient privacy.
- **Accuracy:** Mean error of ~2.4 inches per joint after a 12-minute calibration.

## 2. Why BioSignal Needs Acoustic Sensing
Currently, BioSignal monitors electrical signals (ECG) and plans to use accelerometers (ACC) for basic movement. Acoustic sensing adds a layer of **spatial context**:
- **Cardiac Rehabilitation:** Monitoring if a patient is performing their rehab exercises correctly (e.g., arm raises) while simultaneously tracking their heart rate.
- **Fall Detection:** Unlike accelerometers which only detect the sudden impact of a fall, sonar can track the *trajectory* of the fall.
- **Sleep Posture:** Tracking body position during sleep to correlate with sleep apnea or arrhythmias.

## 3. The Ultimate Multi-Modal Patch (BioSignal 5.0)
- **Electrical (ECG):** Heart rhythm.
- **Optical (PPG):** SpO2 and pulse.
- **Acoustic (Sonar):** Body movement and respiratory rate (breathing causes chest wall movement detectable by sonar).
- **AI (TinyML):** Fuses all data to provide a 360-degree view of the patient's health.

## 4. Engineering Challenges
- **Noise:** The acoustic sensor must filter out environmental noise (like a TV or traffic) to isolate the patient's body echoes.
- **Power:** While 12 mW is low, it still requires optimization for a tiny wearable patch. 
- **Miniaturization:** Integrating a MEMS microphone and speaker into an ECG patch requires careful mechanical design.

## 5. Conclusion
The future of wearables is not just about sensing the body, but about understanding the context of the body's actions. Acoustic sensing offers a private, low-power way to achieve this, making BioSignal not just a heart monitor, but a comprehensive rehabilitation companion.
