# Wavelet Transform & Feature Engineering for ECG

This document outlines the mathematical framework for extracting meaningful features from raw ECG signals using Wavelet Transform, which will be fed into the TinyML model.

## 1. The Problem: Why Raw Data is Not Enough
Feeding raw 250 Hz ECG time-series directly into a Random Forest or a small Neural Network is inefficient. The raw signal contains too much redundant data and is highly sensitive to noise. We need to extract *features* that represent the true physiological state of the heart.

## 2. Why Wavelets?
- **Fourier Transform** is great for stationary signals, but ECG is non-stationary (sudden spikes of QRS complexes).
- **Wavelet Transform** provides **Time-Frequency Localization**. It can tell us *what* frequency occurred at *what* time. This is perfect for detecting the sharp QRS complex and the slower T-waves.

## 3. Mathematical Implementation (Discrete Wavelet Transform - DWT)
We use the **Daubechies 4 (db4)** wavelet, as it closely resembles the shape of an ECG heartbeat.
- The signal is decomposed into Approximation (low-frequency) and Detail (high-frequency) coefficients across multiple levels.
- **Level 4 Decomposition:** By decomposing the signal 4 times, we isolate the specific frequency bands corresponding to P-waves, QRS complexes, and T-waves.

## 4. Feature Extraction from Wavelet Coefficients
Once the signal is decomposed, we extract statistical features from the coefficients:
1. **Energy:** \( E = \sum |c_i|^2 \) (Detects the strength of the heartbeat).
2. **Mean & Variance:** Captures the baseline wander and amplitude variations.
3. **Entropy:** Measures the complexity of the signal (high entropy can indicate fibrillation).
4. **Max/Min Amplitude:** For detecting the sharp R-peaks.

## 5. Benefits for TinyML
- **Dimensionality Reduction:** Instead of 250 raw data points per second, we extract only 15-20 highly meaningful features.
- **Computational Efficiency:** The Random Forest model becomes extremely fast and lightweight, fitting easily on the STM32.
- **Noise Robustness:** Wavelet features are mathematically designed to filter out high-frequency noise.

## 6. Conclusion
Mathematics is the language of nature. By using Wavelet Transform, BioSignal translates the chaotic electrical signals of the heart into a structured, mathematical language that the AI can easily understand, ensuring high accuracy with minimal computational cost.
