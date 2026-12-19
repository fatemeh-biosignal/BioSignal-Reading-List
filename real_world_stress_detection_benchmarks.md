# Wearable Stress Detection Benchmarks: From Lab to Real-World Deployment

Inspired by an empirical review of wearable stress detection across public datasets (WESAD, Stress-Predict, Nurse Stress Dataset) and 13 representative studies, this document summarizes key methodological lessons and their implications for BioSignal's TinyML and multimodal architecture.

## 1. Generalizability Gap
Models evaluated on unseen individuals (subject-independent) showed an accuracy drop of roughly 11–14 percentage points compared to subject-dependent evaluation. Cross-dataset evaluation caused even larger drops (22–44 points). This highlights the gap between controlled lab benchmarks and deployment on new users.

## 2. Model Complexity vs. Generalization
Larger neural networks increased overfitting without improving validation accuracy, whereas a medium-capacity hybrid model achieved the best performance. This supports lightweight, capacity-appropriate architectures for resource-constrained wearable hardware.

## 3. Numerical Precision Trade-offs in Deployment
Simulated reduced-precision inputs reduced accuracy by ~4.5 percentage points with float16 and ~11.8 points with int8. Deployment-aware evaluation of quantization (critical for microcontroller TinyML) is therefore essential before clinical claims.

## 4. Evaluation Methodology Sensitivity
Window overlap settings alone changed subject-independent accuracy by up to 18 percentage points, showing that preprocessing and evaluation protocol choices can strongly influence reported results.

## 5. Implications for BioSignal
- **Separate Reporting:** Clearly distinguish subject-dependent (personal N-of-1 baseline) vs. subject-independent (generalizable screening) evaluation.
- **Quantization-Aware Validation:** Evaluate INT8 quantized models explicitly and report accuracy/latency trade-offs for STM32 deployment.
- **Physiologically Valid Preprocessing:** Standardize filtering, windowing, and overlap to ensure reproducible benchmarks.
- **Multimodal Context:** Combine ECG/HRV with ACC, EDA, and EMA context to improve robustness without excessive model complexity.

## 6. Conclusion
High accuracy in controlled settings does not automatically translate into reliable real-world performance. Rigorous evaluation, physiologically grounded preprocessing, quantization-aware testing, and realistic generalizability reporting are essential for trustworthy wearable cardiac and stress monitoring.
