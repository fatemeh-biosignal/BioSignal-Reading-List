# Neuromorphic Edge AI: Spiking Neural Networks & Low-Power FPGA for ECG

Inspired by recent IEEE Sensors research on all-spiking ECG analysis (e.g., delta-modulated ECG spikes with a Spiking Neural Network on a low-power Lattice iCE40 UltraPlus FPGA achieving ~98.4% accuracy at ~36.86 µJ/beat), this document outlines BioSignal's future direction toward event-driven and neuromorphic edge processing.

## 1. From Frame-Based Compression to Event-Driven Sensing
While BioSignal currently relies on Compressive Sensing (CS) and frame-based TinyML (Random Forest) on an STM32 microcontroller, neuromorphic architectures convert ECG waveforms into sparse event spikes via delta-modulated encoding. This enables:
- Low-power spike-based peak detection and arrhythmia classification.
- Reduced reliance on heavy front-end filtering stages.
- Ultra-low energy per heartbeat (microjoule range) suitable for long-term wearables.

## 2. Hardware Directions (Future Exploration)
- **Low-Power FPGA / Neuromorphic Co-Processor:** Exploring small FPGAs (e.g., Lattice iCE40 class) or open neuromorphic processors (e.g., SYNtzulu-style logic reuse) alongside the main MCU.
- **Hybrid CS + Event-Driven Pipeline:** Investigating whether delta-spiking front-ends can complement or partially replace conventional CS/OMP pipelines for ultra-low-power modes.
- **Hardware–Software Co-Design:** Maintaining awareness of quantization, memory footprint, latency, and energy per inference when mapping spiking or lightweight neural models to constrained edge hardware.

## 3. Clinical & Deployment Value
- **Ultra-Long Battery Life:** Event-driven sparsity may enable multi-week continuous monitoring in future BioSignal versions.
- **Real-Time Screening:** On-device peak detection and arrhythmia flagging without cloud dependency, preserving patient privacy.
- **Benchmarking Reference:** Comparing conventional CS + Random Forest with event-driven SNN approaches helps guide future hardware selection and algorithmic trade-offs.

## 4. Conclusion
Neuromorphic and event-driven edge AI represents a promising frontier for wearable cardiac monitoring. By tracking spiking neural networks and low-power FPGA architectures alongside our current CS-TinyML core, BioSignal aims to remain at the forefront of energy-efficient, privacy-preserving medical wearables.
