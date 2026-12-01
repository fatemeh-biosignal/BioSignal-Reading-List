# Defense Preparation: Anticipated Questions & Answers

This document prepares the founder for the Khwarizmi Award defense by anticipating tough questions from the judges and providing structured, scientific answers.

## Q1: Why do we need BioSignal when smartwatches (like Apple Watch) already do ECG?
**Answer:** Smartwatches are great for consumer wellness, but they have two major limitations for clinical use:
1. **Battery & Continuity:** They need daily charging, so they cannot monitor a patient 24/7 for a week. BioSignal uses Compressive Sensing to extend battery life.
2. **Clinical Accuracy:** Smartwatches use a single-lead ECG only when the user touches the crown. BioSignal is a continuous chest patch (closer to the heart), providing medical-grade signal quality similar to a Holter monitor.

## Q2: You are using AI. How do we know your AI won't make a deadly mistake (False Negative)?
**Answer:** We follow a "Human-in-the-Loop" philosophy. BioSignal is a **Screening Tool**, not a replacement for a doctor. If the AI detects an anomaly, it alerts the patient and sends the data to a cardiologist for final diagnosis. Furthermore, our Random Forest model allows us to extract "Feature Importances," meaning we can explain *why* the AI made a decision (no black box).

## Q3: How do you handle motion artifacts and patient movement?
**Answer:** We have a two-layer defense:
1. **Hardware:** We apply a 4th-order Butterworth bandpass filter to remove low-frequency (breathing) and high-frequency (muscle) noise.
2. **Software/Design:** We are researching a "Smart Electrode Array" that automatically selects the best electrode pair, and an AI-based inversion algorithm to correct misplaced patches.

## Q4: Is the patient's data secure?
**Answer:** Yes. We use an **Edge AI (TinyML)** architecture. The raw ECG data is processed on the STM32 microcontroller inside the patch. No sensitive raw data is ever sent to the cloud, completely eliminating the risk of a massive data breach.

## Q5: What is your business model? How will you make money?
**Answer:** A razor-and-blades model. We sell the reusable core device at a low margin (~$25) to encourage adoption, and the disposable patches (which patients need every week) at a higher margin. We also offer a premium subscription for doctors to access advanced cloud analytics and patient management.
