# Smart Textile & Acoustic Sensing Integration

Inspired by recent breakthroughs from the National University of Singapore (NUS) in smart clothing (wireless stethoscope) and advanced ring-based wearables, this document outlines the roadmap for BioSignal to integrate acoustic sensing and textile-based electrodes.

## 1. The Evolution: From Electrical to Acoustic
- **Current State (ECG):** Measures the electrical activity of the heart. Excellent for rhythm and arrhythmias.
- **Future State (PCG + ECG):** Integrating **Phonocardiography (PCG)** to capture the mechanical sounds of the heart (valves opening/closing) and lungs (breathing).
- **Why?** Acoustic sensing can detect structural issues (e.g., heart murmurs, valve diseases) and lung congestion (heart failure) that an electrical ECG might miss.

## 2. Hardware: Smart Textile Sensors
Instead of a single adhesive patch, future BioSignal versions could utilize a **chest band or smart t-shirt** woven with hair-thin acoustic fibers.
- **Comfort:** No skin irritation from adhesives.
- **Continuous Monitoring:** The patient wears it like a normal piece of clothing.
- **Sensor Fusion:** The textile integrates dry ECG electrodes and acoustic micro-sensors simultaneously.

## 3. AI & Signal Processing
- **Noise Cancellation:** Acoustic signals are highly susceptible to ambient noise (e.g., talking, traffic). The TinyML model must filter out environmental noise to isolate heart/lung sounds.
- **Feature Extraction:** Using mathematical transforms (like Wavelet Transform or STFT) to convert the sound waves into spectrograms (visual representations of sound) for the AI to analyze.
- **Classification:** Detecting murmurs, crackles (pneumonia), or wheezing.

## 4. Clinical Application for BioSignal
- **Heart Failure Monitoring:** Detecting fluid buildup in the lungs (crackles) before the patient feels short of breath.
- **Sleep Apnea:** Combining ECG (heart rate variability) with acoustic sensing (snoring/breathing patterns) to diagnose sleep apnea at home, similar to the Belun Ring but on a chest garment.

## 5. Conclusion
The future of wearables is not just about measuring electrical pulses; it is about listening to the body. By integrating smart textiles and acoustic sensing, BioSignal will evolve from a cardiac monitor to a comprehensive cardiopulmonary (heart and lung) health companion.
