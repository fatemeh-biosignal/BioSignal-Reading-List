# Multi-Session Movement Variability & EMG/IMU Biomarkers in Neurorehabilitation

Inspired by a recent open-access *Scientific Data* (Nature Portfolio) multi-session dataset combining gait biomechanics and neuromuscular activity in children and adolescents with cerebral palsy (CP), this document outlines BioSignal's high-level direction for longitudinal movement variability and neurorehabilitation biomarkers.

## 1. Dataset Highlights: Capturing Movement Complexity
The open dataset captures the same patients across repeated sessions (approximately 8.4 weeks apart) and integrates:
- **3D Motion Capture:** Marker-based gait biomechanics and gait-cycle analysis.
- **Surface EMG:** Bilateral recordings targeting eight lower-extremity muscles (e.g., rectus femoris, vastus lateralis, hamstrings, tibialis anterior, gastrocnemius, soleus).
- **Wearable IMU:** Inertial measurement data for a subset of participant records.
- **Kinetic Data:** Joint moments and ground reaction forces for selected records.
- **Normalization:** Both time-series and gait-cycle-normalized representations.

## 2. Key Insight: Variability Is Not Just Noise
In pediatric rehabilitation and neurorehabilitation, movement fluctuations across sessions are essential for distinguishing normal day-to-day variability from meaningful clinical change. Intra-individual gait variability should be treated as a physiological dimension to model, not merely as noise to eliminate.

## 3. Relevance to BioSignal's Multimodal Architecture
- **Dry-Electrode EMG + IMU Synergy:** Aligns with future integrated IMU + vAFE sensing for muscle activity and motion context, using adaptive motion-artifact suppression.
- **Longitudinal N-of-1 Baselines:** Multi-session variability supports BioSignal's personal-baseline and predictive-error framework to distinguish normal variability from clinical deviation.
- **Assistive & Rehab Context:** Complements future motor-imagery/neurorehabilitation HMI and cardiac rehabilitation monitoring by combining physiological, muscular, and kinematic context.
- **Digital Biomarkers:** Multi-session, gait-cycle-normalized features can inform robust wearable digital biomarkers and personalized musculoskeletal modeling.

## 4. Engineering & Clinical Considerations
- **Signal Quality & Synchronization:** Time-aligned multimodal streams require careful synchronization, impedance/SQI checks, and motion-aware gating.
- **Subject-Specific Modeling:** Models must account for individual variability across sessions rather than relying only on population averages.
- **Human-in-the-Loop:** Movement and EMG-derived metrics support clinical assessment and rehabilitation planning, not autonomous diagnosis.

## 5. Conclusion
Multi-session neurorehabilitation datasets demonstrate the value of capturing human movement variability across repeated assessments. By combining dry-electrode EMG, IMU context, and personalized N-of-1 baselines with BioSignal's low-power edge AI core, future versions can move toward robust, adaptive, and personalized multimodal rehabilitation monitoring.
