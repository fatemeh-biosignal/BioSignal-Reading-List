# Medical Device Software Lifecycle (IEC 62304)

This document outlines the software development lifecycle for BioSignal, ensuring compliance with the international standard **IEC 62304** (Medical Device Software - Software Lifecycle Processes).

## 1. Software Safety Classification
- **Classification:** **Class B** (Non-serious injury is possible).
- **Rationale:** While BioSignal provides critical alerts, it is a screening tool and the final diagnosis always rests with a human cardiologist. A software failure would not directly cause immediate death (which would be Class C), but could delay necessary medical care.

## 2. Software Development Process
The BioSignal software (Python simulation, Embedded C, and TinyML) follows a strict V-Model lifecycle:
1. **Software Requirements Analysis:** Defined in `srs.md`.
2. **Software Architectural Design:** Defined in `software_design.md` and `system_architecture.md`.
3. **Software Detailed Design:** Defined in `api_specification.md` and `tinyml_optimization.md`.
4. **Software Unit Implementation:** The Python scripts and C code in this repository.
5. **Software Integration and Testing:** Defined in `test_plan.md` and `system_integration_testing.md`.

## 3. Software Risk Management (ISO 14971)
Every software bug is a potential patient risk. We perform FMEA (Failure Mode and Effects Analysis) specifically for software:
- **Hazard:** AI fails to detect an arrhythmia (False Negative).
  - *Mitigation:* Human-in-the-loop, continuous model monitoring (`mlops_monitoring_plan.md`), and Adversarial ML Defense.
- **Hazard:** BLE transmission drops a critical alert.
  - *Mitigation:* Local alarm on the device as a backup.

## 4. Configuration Management
- **Version Control:** All software is tracked using Git/GitHub. Every change is logged with a commit message.
- **Release Strategy:** Semantic versioning (e.g., v1.0.0) is managed as documented in `release_strategy.md`.

## 5. Problem Resolution
- **Bug Tracking:** If a software anomaly is detected by a user or developer, an Issue is created on GitHub.
- **Resolution:** The bug is investigated, fixed, tested, and closed with a documented root-cause analysis.

## 6. Conclusion
Writing code for a medical device requires a higher standard of care. By following the IEC 62304 lifecycle, BioSignal proves that its software is developed with safety, traceability, and patient well-being as the top priorities.
