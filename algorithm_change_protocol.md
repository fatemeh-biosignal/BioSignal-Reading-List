# Algorithm Change Protocol (ACP)

This document outlines the Predetermined Change Control Plan (PCCP) for BioSignal, ensuring that any updates to the TinyML model are performed safely and remain compliant with regulatory standards (e.g., FDA).

## 1. The Challenge: Regulating Evolving AI
Traditional medical software is "locked" at a specific version. However, AI models need to evolve as new data becomes available (e.g., discovering a new arrhythmia pattern). The FDA allows AI updates only if the manufacturer has a pre-approved **Algorithm Change Protocol (ACP)**.

## 2. Scope of Changes (What we are allowed to modify)
The ACP defines what can be changed *without* requiring a new regulatory submission:
- **Allowed Modifications:**
  - Retraining the model with new, annotated data from the same population (e.g., improving accuracy from 90% to 95%).
  - Optimizing the code for faster inference on the STM32 (e.g., reducing latency).
  - Adjusting the threshold for alerts (e.g., changing Tachycardia threshold from 100 to 105 BPM based on clinical feedback).
- **Prohibited Modifications (Requires New Submission):**
  - Expanding the intended use (e.g., changing from cardiac monitoring to detecting brain seizures).
  - Changing the input modality (e.g., using PPG instead of ECG).

## 3. The Modification Protocol (Step-by-Step)
Every time a new model is trained, the following steps must be executed:
1. **Data Collection & Labeling:** New data must be labeled by a cardiologist (as per our `data_annotation_strategy.md`).
2. **Offline Validation:** The new model is tested on a held-out test set. It must achieve a sensitivity and specificity equal to or greater than the current deployed model.
3. **Shadow Mode Testing:** The new model runs silently on the doctor's dashboard alongside the old model for 2 weeks. If they disagree, the case is reviewed manually.
4. **Clinical Approval:** The medical advisory board reviews the shadow mode results and signs off.
5. **Deployment:** The model is quantized to INT8 and deployed via secure OTA update (as per our `mlops_monitoring_plan.md`).

## 4. Performance Metrics for Change
- **Non-Inferiority:** The new model must not drop in accuracy by more than 1% on the original baseline dataset.
- **Safety:** The False Negative Rate (missing a true arrhythmia) must never increase.

## 5. Conclusion
AI in healthcare is a living system, not a static product. By defining a strict Algorithm Change Protocol, BioSignal ensures that as our AI gets smarter, it also remains perfectly safe for patients.
