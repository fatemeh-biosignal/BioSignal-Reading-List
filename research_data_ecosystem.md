# Research Data Ecosystem & Platform Integration

Inspired by collaborations in the wearable industry (e.g., Virgobit's Spica platform integrating Polar devices), this document outlines how BioSignal will function within a broader multimodal research ecosystem.

## 1. The Limitation of Isolated Data
- A heartbeat (ECG) tells us about cardiac rhythm.
- A movement sensor (ACC) tells us about physical activity.
- An EMA (patient questionnaire) tells us about subjective feelings.
- **The Gap:** If these signals are siloed in different devices, researchers cannot understand the full story (e.g., *Why* did the heart rate spike? Stress? Exercise? Caffeine?).

## 2. BioSignal's Open Ecosystem Approach
Unlike commercial wearables that lock data in proprietary apps, BioSignal is built on **Open Science** principles:
- **Raw Data Export:** Researchers can export time-synchronized raw ECG and accelerometer data in standard CSV/JSON formats.
- **Open API:** We provide a RESTful API (as documented in `api_specification.md`) that allows third-party platforms to integrate BioSignal data with other wearables (like Polar chest straps, Oura rings, or EEG headsets).

## 3. Time Synchronization
To accurately fuse data from multiple devices, BioSignal uses:
- **NTP (Network Time Protocol):** To keep the smartphone app synchronized with atomic time.
- **Timestamps:** Every ECG sample is tagged with a high-resolution timestamp, allowing researchers to perfectly align a cardiac event with a behavioral EMA response or a movement spike.

## 4. The Future: A Researcher's Dashboard
We envision a web-based dashboard (similar to Virgobit's Spica) where researchers can:
- View the reconstructed ECG waveform.
- Overlay sleep data from a third-party device.
- Correlate arrhythmia alerts with the patient's daily EMA logs.
- Download the entire multimodal dataset for offline AI training.

## 5. Conclusion
BioSignal is not an isolated gadget; it is a gateway to a deeper understanding of human health. By integrating with global research ecosystems, we empower scientists to ask bigger questions and find better answers.
