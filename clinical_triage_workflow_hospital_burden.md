# Clinical Triage Workflow & Reducing Unnecessary Hospital Burden

Inspired by recent real-world wearable studies and clinical commentary on alert burden (e.g., the need to evaluate multiple patients per actionable cardiovascular diagnosis, and randomized trials in older high-risk adults where remote eHealth review within 24 hours improved AFib detection versus standard care), this document outlines BioSignal's high-level clinical workflow and triage strategy.

## 1. The Alert Burden Challenge
Wearable ECG screening can detect intermittent arrhythmias earlier, but raw or uncontextualized alerts risk:
- **Unnecessary hospital visits and anxiety** for patients.
- **Alarm fatigue** and increased workload for clinicians.
- **System-level overload**, especially if every alert requires immediate in-person evaluation.

## 2. The Importance of Remote eHealth Review & Triage
Recent clinical trials highlight the value of structured remote review:
- **Pre-screening at the Edge:** On-device TinyML flags high-confidence anomalies locally, preserving privacy and reducing raw data transmission.
- **Structured Escalation Queue:** Summaries (compressed ECG window, XAI feature importance, signal quality flags, symptom/EMA context) are routed to an eHealth review team or clinician dashboard.
- **Timely Review Window:** High-confidence or high-risk alerts are reviewed remotely within a defined window (e.g., 24 hours), prioritizing urgent cases for immediate escalation.
- **Actionable Diagnosis Focus:** The goal is not to send more patients to hospitals, but to ensure that escalated alerts are clinically meaningful and actionable.

## 3. Patient–Clinician Alignment
Effective digital health requires shared understanding of:
1. **What to Measure:** ECG/HRV, activity context, symptoms (EMA), and signal quality indicators.
2. **When to Measure:** Continuous passive monitoring vs. event-triggered windows and routine check-ins.
3. **What to Do with Results:** Clear pathways for silent logging, patient advisory, remote clinician review, and emergency escalation.

## 4. Relevance to BioSignal
- **Tiered Alerts & Context Gating:** Combine personal N-of-1 baselines, signal quality indices, and activity/EMA context to suppress false alarms.
- **Clinician-in-the-Loop Dashboard:** Provide triage color-coding, reconstructed ECG on demand, and explainable AI summaries.
- **Human-in-the-Loop Safety:** Final diagnosis and treatment remain with healthcare professionals; BioSignal is a screening and decision-support tool.

## 5. Conclusion
Digital health is not just a sensing problem; it is a workflow and cultural transformation. By combining low-power edge screening with structured remote triage and clear patient–clinician alignment, BioSignal aims to improve early arrhythmia detection while reducing unnecessary hospital burden.
