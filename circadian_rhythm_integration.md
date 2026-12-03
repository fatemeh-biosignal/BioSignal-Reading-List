# Circadian Rhythm & Lifestyle Integration

Inspired by recent studies in *BMC Medicine* (regarding the Lifestyle-Driven Circadian Disruption Index), this document outlines how BioSignal can integrate 24-hour lifestyle rhythms to improve cardiometabolic risk prediction.

## 1. The Shift: From "How Much" to "When"
Traditional health monitoring focuses on total daily metrics (e.g., total hours of sleep, total steps). However, research shows that the *timing* of these behaviors (light exposure, sleep, meals, activity) is equally important for cardiovascular health.

## 2. Integrating Multimodal Rhythms into BioSignal
To create a holistic view, BioSignal will incorporate:
- **Activity & Sleep (via Accelerometer):** Detecting rest-activity cycles.
- **Light Exposure (Future Sensor):** Tracking light exposure on the chest patch to estimate circadian phase.
- **Meal Timing (via EMA App):** Asking the patient to log meal times to assess eating windows.
- **ECG (Core):** Correlating heart rate and arrhythmias with these lifestyle rhythms.

## 3. AI Implementation: Time-Aware TinyML
The TinyML model will be trained to treat time-of-day as a crucial feature:
- **Context-Aware Alerts:** A heart rate of 90 BPM at 8 AM (after waking) is normal. A heart rate of 90 BPM at 3 AM (while sleeping) indicates a potential cardiac event and should trigger an alert.
- **Circadian Disruption Score:** BioSignal will generate a daily score based on how much the patient's lifestyle rhythms deviate from their healthy baseline.

## 4. Clinical Value
- **Early Warning:** Detecting circadian disruption as an early digital biomarker for metabolic syndrome and cardiovascular disease.
- **Actionable Insights:** The app can suggest simple behavioral changes (e.g., "Try to eat breakfast earlier" or "Reduce screen time before bed").

## 5. Conclusion
The future of cardiac monitoring is not just about the heart; it is about the whole body's rhythm. By integrating circadian data, BioSignal moves from a simple heart monitor to a comprehensive lifestyle-driven health companion.
