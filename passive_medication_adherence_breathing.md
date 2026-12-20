# Passive Medication Adherence Monitoring via Nocturnal Breathing & Sleep Physiology

Inspired by recent *Nature Biomedical Engineering* research on using nocturnal breathing signals and AI models to detect antidepressant exposure and adherence without head electrodes, this document outlines BioSignal's high-level direction for passive adherence monitoring and behavioral context.

## 1. The Problem: Unmeasured Adherence in Clinical Care
Medication non-adherence is a major blind spot in decentralized clinical trials and remote care. Self-report and prescription records often do not reflect actual intake, timing, or tapering patterns.

## 2. Physiological Basis: Sleep, Breathing, and Medication Effects
Many psychotropic medications reshape sleep physiology (e.g., REM timing/duration, slow-oscillation and beta activity), which in turn alters nocturnal respiratory patterns. Passive sensing of breathing and movement during sleep can therefore provide physiological signatures associated with medication exposure or withdrawal.

## 3. BioSignal's Passive Context Vision
- **Multimodal Nocturnal Sensing:** Combining ECG/HRV, accelerometer-based activity/movement, and future respiratory/impedance or acoustic sensing to capture sleep-stage and breathing patterns.
- **Passive Adherence Context:** Exploring non-invasive physiological trends that can complement EMA and clinical records, supporting decentralized studies and remote care.
- **Personalized Baseline:** Interpreting respiratory and cardiac patterns relative to the individual's own baseline (N-of-1) rather than population averages alone.
- **Transparent & Ethical Design:** Explicit user consent, local/edge processing where possible, and strict data governance.

## 4. Clinical Use & Safeguards
- **Support, Not Replacement:** Passive physiological markers should support—not replace—clinical judgment and conversations with treating physicians.
- **Human-in-the-Loop:** Any inferred adherence or medication pattern is presented as contextual information for clinicians, not as an automated diagnosis or enforcement tool.
- **Privacy & Safeguards:** High sensitivity of medication-related inference requires robust consent, access controls, and clear limits on use.

## 5. Conclusion
Passive physiological monitoring of sleep and breathing opens new possibilities for making adherence measurable in real-world care and decentralized research. By integrating multimodal nocturnal sensing with privacy-preserving edge AI and clinical workflows, BioSignal aims to support safer, more personalized long-term monitoring.
