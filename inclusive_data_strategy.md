# Inclusive Data Collection & Real-World Validation Strategy

Inspired by the limitations identified in recent wearable AI research (e.g., Cornell's EchoMotion caveats), this document outlines BioSignal's commitment to building an AI that works for everyone, not just a specific demographic in a lab.

## 1. The Problem: AI Bias and "Clean Data" Fallacy
Many AI models are trained on small samples of young, healthy individuals in controlled environments. When deployed in the real world, they fail due to:
- **Diverse Body Types:** Skin tone, body fat percentage, and chest anatomy can affect ECG and PPG signal quality.
- **Messy Environments:** Motion artifacts, heavy clothing, and noise.
- **Demographic Gaps:** Cardiovascular diseases manifest differently in men vs. women (as discussed in our Female Health Strategy).

## 2. BioSignal's Inclusive Data Strategy
To ensure our TinyML model is robust and equitable, we will implement:
- **Demographic Diversity:** Collecting ECG data from diverse age groups (20-80+), both genders, and different body mass indices (BMI).
- **Skin Tone Diversity (for future PPG integration):** Ensuring optical sensors are calibrated across all Fitzpatrick skin types.
- **Real-World Testing:** Moving beyond bench testing. We will conduct "in-the-wild" validation where patients wear the patch during exercise, sleep, and daily chores.

## 3. Data Augmentation for Robustness
- We will use AI-based data augmentation (adding synthetic noise and simulating different body types) to make the model more resilient before it ever touches a real patient.

## 4. Validation Metrics
- **Subgroup Analysis:** We will evaluate the AI's accuracy separately for male vs. female, and young vs. elderly patients. If the AI has a 95% accuracy but only 70% for women, the model is not ready.
- **Real-World Sensitivity:** Measuring how many true arrhythmias are caught when the patient is moving, not just when they are lying perfectly still.

## 5. Conclusion
A medical AI is only as good as the population it was trained on. BioSignal is committed to inclusive data collection, ensuring that our life-saving technology works equally well for a 25-year-old athlete and a 75-year-old grandmother.
