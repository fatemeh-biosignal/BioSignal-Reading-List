# Numerical Results Summary

This document summarizes the quantitative results obtained from the authentic Python simulations.

## 1. Compressive Sensing Performance
- **Signal Window Size:** 100 samples
- **Compression Ratio:** 40% (60% data reduction)
- **Sparsity Level (k):** 8

## 2. Reconstruction Accuracy (MSE)
| Algorithm | Mean Squared Error (MSE) | Inference Time (Simulated) |
| :--- | :--- | :--- |
| Linear Interpolation | 0.069849 | Very Fast |
| OMP Algorithm | 0.011684 | Moderate |

**Observation:** OMP achieves ~5.98x lower reconstruction error than linear interpolation at the same compression ratio.

## 3. TinyML Classifier Performance
- **Model:** Random Forest Classifier (7 trees, max depth 5)
- **Training/Testing Samples:** 240 / 60 (80/20 split of 300 synthetic heartbeats)
- **Accuracy:** 86.67%
- **Precision:** 77.14%
- **Recall:** 100.0%
- **F1-Score:** 87.1%
- **Confusion Matrix:** TN = 25, FP = 8, FN = 0, TP = 27

## 4. Power Consumption (Estimated)
- **MCU (STM32):** ~10 mA active, ~1 µA sleep
- **AFE (AD8232):** ~170 µA
- **BLE Module:** ~5 mA during transmission (only on alert)
- **Estimated Battery Life:** To be calculated on the physical prototype
