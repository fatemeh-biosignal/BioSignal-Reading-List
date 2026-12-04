# Mathematical Modeling of Smart Electrode Arrays

This document outlines the mathematical framework for the Smart Electrode Array, designed to automatically correct misplacement and optimize signal quality using linear algebra and optimization techniques.

## 1. The Problem: Signal Degradation
If a 3x3 electrode array is placed on the chest, the signal quality \( S(t) \) varies across different electrode pairs due to skin impedance, muscle noise, and misplacement. We need a mathematical way to instantly find the optimal pair.

## 2. Mathematical Formulation
Let \( X \) be a matrix of size \( M \times N \) representing the raw ECG signals from \( M \) electrode pairs over \( N \) time samples.
Let \( W \) be a weighting matrix representing the Signal Quality Index (SQI) for each pair.

### 2.1. Signal Quality Index (SQI)
The SQI for each pair \( i \) can be calculated using the variance of the signal and the high-frequency noise level:
\[ SQI_i = \frac{Var(X_i)}{Var(\text{Noise}_i)} \]
Where noise is extracted using a high-pass filter.

### 2.2. Optimization Objective
Our goal is to find the optimal weighting vector \( w \) that maximizes the Signal-to-Noise Ratio (SNR) of the fused signal \( Y \):
\[ Y = \sum_{i=1}^{M} w_i X_i \]
Subject to the constraint that \( \sum w_i = 1 \) and \( w_i \ge 0 \).

This is a classic **Quadratic Programming** problem. The optimal solution selects the single pair with the highest SQI, or linearly combines the top pairs to cancel out noise (Spatial Filtering).

## 3. Real-Time Implementation on STM32
- The STM32 microcontroller cannot solve complex matrix inversions in real-time.
- **Solution:** We use the **Power Iteration Method** or **Gradient Descent** to find the optimal \( w \) iteratively with minimal computational overhead.
- **Auto-Inversion Correction:** If the selected pair yields an inverted QRS complex (downward spike), the algorithm automatically multiplies the signal by -1, correcting the user's misplacement without physical adjustment.

## 4. Conclusion
This mathematical framework transforms a hardware limitation (misplacement) into an algorithmic advantage (adaptive spatial filtering), ensuring clinical-grade reliability.
