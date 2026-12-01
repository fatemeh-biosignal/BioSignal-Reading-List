# Spatial Signal Propagation & Electrode Optimization

Inspired by recent breakthroughs in 3D EEG propagation modeling for wearables (e.g., Wjesinghe et al., 2026), this document outlines the strategy for optimizing electrode configurations and signal modeling in BioSignal.

## 1. The Challenge: Wearable Constraints vs. Signal Quality
In a clinical setting, a 12-lead ECG uses 10 electrodes to get a full 3D view of the heart's electrical vector. However, a wearable patch cannot have 10 wires. 
- **The Goal:** Achieving clinical-grade accuracy with a minimalist electrode configuration (e.g., 2 or 3 electrodes).
- **The Solution:** Instead of just capturing voltage, we can use mathematical models to map the spatial propagation of the cardiac electrical field.

## 2. Spatial Modeling for BioSignal (ECG)
Just as EEG propagation can be modeled in 3D, the cardiac vector can be modeled as a dipole source in the chest cavity.
- **Planar vs. Spatial:** Moving beyond simple 1D time-series analysis. By knowing the exact geometry of the patch on the chest, we can infer the 3D orientation of the heart's electrical axis.
- **Feature Engineering:** Extracting physiologically informed features (e.g., QRS morphology, T-wave alternans) that are mathematically derived from the spatial model.

## 3. Cross-Dataset Generalization
Like the EEG study evaluated on TUSZ and CHB-MIT, BioSignal's AI must be validated across multiple databases (e.g., MIT-BIH, PTB-XL). 
- **Why?** To ensure the model doesn't just memorize one hospital's equipment but learns the true physiological patterns of arrhythmias.

## 4. Lightweight Machine Learning for Edge Devices
- The spatial model must be computationally efficient to run on an STM32.
- We will use dimensionality reduction techniques (like PCA) to compress the 3D spatial features into a lightweight vector for the TinyML classifier.

## 5. Conclusion
BioSignal is not just a device; it is a mathematical framework. By applying spatial propagation modeling and cross-dataset validation, we can achieve unparalleled accuracy with minimal hardware, making wearable cardiac monitoring truly accessible.
