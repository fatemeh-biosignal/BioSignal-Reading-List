# Edge AI Power & Latency Budget

This document provides a quantitative analysis of the power consumption and computational latency for running the TinyML model on the STM32 microcontroller, ensuring that the device meets the 3-day battery life requirement.

## 1. The Hardware Constraints
- **MCU:** STM32F407 (ARM Cortex-M4, 168 MHz, 192 KB RAM).
- **Battery:** 500 mAh Li-Po.
- **Target Battery Life:** 72 hours (3 days) -> Maximum average current draw: **~7 mA** (including sensor and BLE).

## 2. Latency Analysis (Real-Time Requirement)
For real-time arrhythmia detection, the inference must be completed before the next heartbeat arrives (approx. 800 ms for 75 BPM). Our target is < 50 ms.
- **ADC Sampling & Filtering:** ~1 ms.
- **Feature Extraction:** ~2 ms.
- **TinyML Inference (Random Forest):** ~5-15 ms (depending on tree depth and feature count).
- **Total Pipeline Latency:** **< 20 ms**. (Well within the real-time window).

## 3. Power Budgeting (mW & mA)
| Component | Active State | Sleep State | Duty Cycle |
| :--- | :--- | :--- | :--- |
| **AD8232 (AFE)** | ~0.5 mA | 0.1 µA (Shutdown) | 100% |
| **STM32 (Processing)** | ~30 mA (Active) | ~10 µA (Sleep) | 5% Active (Inference only) |
| **BLE Module** | ~5 mA (Tx) | ~1 µA (Sleep) | 1% Active (Sending alerts/CS data) |

**Optimization Strategy:**
- By using **Compressive Sensing**, we reduce the BLE transmission time by 70%, saving massive amounts of power.
- The STM32 remains in Deep Sleep mode 95% of the time and only wakes up for inference.

## 4. Model Optimization for Edge (CMSIS-NN)
- **Quantization:** Converting the Random Forest / Neural Network weights from 32-bit floating-point to 8-bit integer (INT8).
- **Benefit:** Reduces Flash memory usage by 4x and speeds up inference by 2-3x using ARM's CMSIS-NN library.
- **Pruning:** Removing unnecessary decision trees or neurons to reduce model size.

## 5. Conclusion
By strictly budgeting power and latency, BioSignal proves that it is not just a theoretical simulation. The architecture is mathematically and physically capable of running medical-grade AI on a tiny battery for 3 days, making it a highly feasible medical device.
