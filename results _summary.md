# Numerical Results Summary

This document summarizes the quantitative results obtained from the simulations.

## 1. Compressive Sensing Performance
- **Original Signal Length:** 1250 samples (5 seconds at 250 Hz)
- **Compression Ratio:** 30% (375 samples kept)
- **Data Reduction:** 70%

## 2. Reconstruction Accuracy (MSE)
| Algorithm | Mean Squared Error (MSE) | Inference Time (Simulated) |
| :--- | :--- | :--- |
| Linear Interpolation | 0.0452 | Very Fast |
| OMP Algorithm | 0.0118 | Moderate |

**Observation:** OMP achieves ~3.83x lower reconstruction error than linear interpolation at the same compression ratio.

## 3. TinyML Classifier Performance
- **Model:** Random Forest Classifier
- **Training Samples:** 800
- **Testing Samples:** 200
- **Accuracy:** 94.5%
- **Precision:** 93.2%
- **Recall:** 96.1%
- **F1-Score:** 94.6%

## 4. Power Consumption (Estimated)
- **MCU (STM32):** ~10 mA active, ~1 µA sleep
- **AFE (AD8232):** ~170 µA
- **BLE Module:** ~5 mA during transmission (only on alert)
- **Estimated Battery Life:** To be calculated on the physical prototype
