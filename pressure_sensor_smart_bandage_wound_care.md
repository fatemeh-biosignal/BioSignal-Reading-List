# Pressure-Sensing Smart Bandages, Offloading Adherence & Contact-Quality Gating

Inspired by recent wearable sensor and smart-bandage developments for diabetic foot ulcer (DFU) care, this document outlines BioSignal's high-level lessons on continuous pressure/contact monitoring, patient adherence, and real-time feedback.

## 1. Clinical Challenge: Diabetic Foot Ulcers & Offloading
Diabetic foot ulcers are hard-to-heal wounds commonly located on the plantar surface of the foot. Due to decreased protective sensation, patients often fail to maintain adequate offloading. Reported healing times can exceed 78 days, while adherence to offloading recommendations can be extremely low (e.g., ~2.2% in cited clinical contexts).

## 2. Smart Bandage Concept
Pressure-sensor-integrated smart bandages aim to:
- **Continuously Monitor Local Pressure:** Track mechanical load and contact pressure over time.
- **Provide Real-Time Feedback:** Route data through a compact PCB to a patient/clinician dashboard with clear status indicators (e.g., red for inadequate offloading requiring follow-up; green for adequate offloading).
- **Improve Adherence:** Give actionable, visual feedback rather than relying on intermittent clinic visits.

## 3. Engineering & Clinical Lessons for BioSignal
- **Contact/Pressure Quality Before Algorithms:** Stable physical coupling matters; contact-pressure variation can affect physiological signals more than underlying physiology. BioSignal's signal quality index (SQI), impedance/contact pre-checks, and electrode-misplacement correction follow the same principle.
- **Real-Time Feedback & Tiered Triage:** Color-coded or tiered status indicators reduce alarm fatigue and guide timely follow-up.
- **Adherence & Context:** Wearable effectiveness depends on daily patient engagement, behavioral feedback, and clinician-in-the-loop workflows.
- **Cardiometabolic Context:** Diabetic peripheral neuropathy often coexists with autonomic dysfunction and elevated cardiovascular risk; future multimodal monitoring could combine local wound/contact sensing with ECG/HRV context.

## 4. Future Multimodal Patch Directions
- Integrating contact-pressure, temperature, and biopotential/optical sensors for combined cardiometabolic and tissue-health monitoring.
- Edge AI gating to reject artifacts from poor contact before inference or alerting.
- Privacy-preserving local processing with clinician summaries for remote follow-up.

## 5. Conclusion
Smart pressure-sensing bandages highlight a broader principle for wearable health: continuous contact quality and patient adherence are as critical as the sensing algorithm itself. By combining SQI/contact gating, adherence-aware feedback, and multimodal context, BioSignal aims to build reliable and clinically actionable wearable monitoring systems.
