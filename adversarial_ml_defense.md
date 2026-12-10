# Adversarial Machine Learning Defense in Medical AI

This document outlines the potential threats of adversarial attacks on BioSignal's TinyML model and the mathematical strategies to defend against them.

## 1. The Threat: Adversarial Attacks in Healthcare
In computer vision, adding a tiny, invisible pixel change can make an AI misclassify a cat as a dog. The same applies to time-series data like ECG.
- **Evasion Attack:** An attacker (or a malicious device) introduces subtle, mathematically crafted noise into the ECG signal. The human eye sees a normal heartbeat, but the AI is tricked into classifying a dangerous arrhythmia as "Normal" (False Negative).
- **Data Poisoning:** Injecting malicious data into the training set to degrade the model's real-world performance.

## 2. Why Medical AI is Vulnerable
- **Gradient-Based Attacks:** If an attacker has access to the model architecture, they can calculate the exact noise needed to flip the prediction.
- **High Stakes:** In healthcare, a single evasion attack can lead to a missed heart attack.

## 3. Defense Strategies for BioSignal
To protect the TinyML model on the STM32, we will implement:
1. **Adversarial Training:** During the training phase, we will intentionally feed the model "attacked" ECG signals (with added noise) and teach it the correct label. This makes the AI mathematically robust against future attacks.
2. **Input Sanitization (Anomaly Detection):** Before feeding the ECG signal to the AI, a simple statistical filter checks if the signal's noise level or high-frequency components are outside the bounds of normal physiological variations.
3. **Model Ensembling:** Using a combination of models (e.g., Random Forest + a simple 1D-CNN) and requiring them to agree on the diagnosis. It is much harder for an attacker to fool two different architectures simultaneously.
4. **Hardware Security:** (As documented in `SECURITY.md`) Encrypting the BLE transmission ensures the attacker cannot inject data mid-air.

## 4. The "Human-in-the-Loop" Final Defense
No matter how robust the AI is, the final diagnosis always rests with the cardiologist. BioSignal provides the Explainable AI (XAI) features (feature importances) so the doctor can visually verify if the AI's decision makes physiological sense.

## 5. Conclusion
A secure medical device requires both secure hardware and secure algorithms. By proactively defending against adversarial attacks, BioSignal ensures that no hacker can manipulate the AI into putting a patient's life at risk.
