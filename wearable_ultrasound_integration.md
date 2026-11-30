# Wearable Ultrasound Integration (BioSignal 4.0)

Inspired by a recent breakthrough in *Nature Portfolio - Microsystems & Nanoengineering* (regarding a low-voltage MEMS ultrasound platform), this document outlines the roadmap for integrating continuous ultrasound imaging into the BioSignal patch.

## 1. The Technology: MEMS PMUT Arrays
- **Mechanism:** Piezoelectric Micromachined Ultrasonic Transducers (PMUTs) fabricated on a silicon wafer.
- **Breakthrough:** Using a "frequency-merging" strategy to achieve an ultra-broadband (81.7%) response at a low driving voltage (5V), overcoming the trade-off between voltage and bandwidth.
- **Capability:** It can visualize deep tissues up to 4 cm and measure hemodynamics (blood flow and blood pressure) continuously.

## 2. Why BioSignal Needs Wearable Ultrasound
Currently, BioSignal monitors electrical signals (ECG) and optical signals (PPG). Adding ultrasound provides the "structural and hemodynamic" dimension:
- **True Continuous Blood Pressure:** Unlike cuffs or PPG, ultrasound can directly measure the diameter and pulsatility of the arteries (Carotid, Brachial, Radial) to calculate blood pressure with high accuracy (error ~2.2 mmHg).
- **Heart Failure Monitoring:** Measuring the ejection fraction and heart wall motion.
- **Ischemia Detection:** Visualizing the narrowing of arteries (plaque build-up).

## 3. The Ultimate Multi-Modal Patch (BioSignal 4.0)
- **Layer 1: ECG (Electrical):** Heart rhythm and arrhythmias.
- **Layer 2: PPG (Optical):** SpO2 and peripheral pulse.
- **Layer 3: Ultrasound (Acoustic):** Deep tissue and hemodynamics.
- **AI (TinyML):** Fuses all three streams to predict heart attacks, strokes, and heart failure before clinical symptoms appear.

## 4. Engineering Challenges
- **Power Consumption:** Driving an ultrasound array requires more power than an ECG sensor. Advanced power management (duty cycling, compressive sensing of ultrasound signals) is required.
- **Data Bandwidth:** Raw ultrasound images (M-mode) are data-heavy. Edge AI must process them locally to extract only the vital metrics (e.g., blood pressure value) rather than sending the video feed.
- **Flexibility:** The patch must remain conformal to the skin while holding the rigid silicon PMUT array.

## 5. Conclusion
Wearable ultrasound is the "Holy Grail" of continuous monitoring. While BioSignal starts with ECG and TinyML, the integration of MEMS ultrasound in future iterations will create a true medical tricorder capable of visualizing the heart from the inside, completely redefining preventive cardiology.
