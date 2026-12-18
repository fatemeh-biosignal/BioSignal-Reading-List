# PPG Anatomy, Wavelength Selection & Contact Quality

Inspired by recent technical discussions on photoplethysmography (PPG) signal origin, anatomy, and contact stability, this document summarizes key physiological and engineering considerations for future optical sensing in BioSignal.

## 1. Origin of the PPG Signal
PPG measures light returning from skin after interacting with blood and tissue. The waveform contains:
- **AC component:** pulsatile absorption from blood volume changes with each heartbeat.
- **DC component:** static absorption from tissue, bone, and steady blood.

The relative strength of the AC component depends heavily on the anatomy beneath the optical sensor.

## 2. Wrist vs. Finger Anatomy
- **Wrist:** Sparse superficial capillary bed over bone/tendons; larger vessels lie deeper and off to the side. Tendon sliding during finger movement increases motion artifacts.
- **Finger Base:** Two digital arteries, dense small-vessel network, and minimal tissue between skin and blood, producing a stronger pulsatile signal for red/near-infrared wavelengths.

## 3. Wavelength Selection & Tissue Depth
- **Green light:** Strongly absorbed near the surface; suitable for continuous heart rate and activity tracking on the wrist.
- **Red & Near-Infrared (NIR):** Penetrate deeper to probe blood-related information, but require a strong pulsatile vascular bed to yield reliable waveforms.

## 4. Perfusion Confounders & Personal Baseline
Finger and peripheral perfusion are continuously modulated by temperature, stress, sleep, and autonomic tone. A single optical reading has limited meaning and should be interpreted against:
- Skin temperature and local perfusion context.
- Activity/stress context (ACC/EMA).
- The individual's own historical baseline (N-of-1).

## 5. Contact Stability Before Algorithms
Loose straps, rings, or poorly adhered patches alter contact pressure, which can affect the signal more strongly than the underlying physiology. Therefore:
- Stable sensor-skin coupling must be verified before trusting any optical measurement.
- Signal quality assessment (SQI) and contact-pressure/optical-coupling verification should gate downstream AI inference.

## 6. Implications for BioSignal
Future optical integration (PPG/SpO2/ODA) in the BioSignal chest patch or companion wearable must prioritize:
- Multi-wavelength validation and raw-signal stability checks.
- Context-aware interpretation using personal baselines.
- Integration with our predictive-coding and multi-stage gatekeeping framework to prevent false alerts from poor contact or perfusion drift.
