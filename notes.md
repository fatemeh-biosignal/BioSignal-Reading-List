# BioSignal Project Notes

This file contains public progress notes, general ideas, and reading summaries related to the BioSignal project.

## General Progress
- [x] Setup public repository structure.
- [x] Migrate safe public files from the archive.
- [ ] Review recent literature on Compressive Sensing for ECG.

## Ideas for Future Work
- Exploring different low-power SAR ADC architectures.
- Investigating edge-AI model optimization techniques (e.g., Quantization).

## Research Notes

Short notes and observations from my daily reading on biomedical signal processing.

### October 15, 2026
- Started my GitHub research journal today.
- Focus areas: Compressive Sensing, ECG, TinyML, SAR ADC.
- Next: reading about FISTA vs OMP for on-device ECG reconstruction.

### October 16, 2026
- Reviewed README structure and added a "Files in this repo" navigation section.
- Next: reading about Compressive Sensing matrices for ECG.

### October 20, 2026
- Successfully added plotting code to `compressed_sensing_demo.py`.
- Learned how to use `plt.subplot` to show two graphs side-by-side.
- The red dots represent the 30% of samples kept, while the blue line is the original signal.

### October 22, 2026
- Created `reconstruction_demo.py` to demonstrate how to recover a signal from compressed samples.
- Learned how `np.interp` works in Python (linear interpolation for missing points).
- Note: Linear interpolation is a temporary baseline. The next step is implementing the OMP algorithm for more accurate reconstruction.

### October 23, 2026
- Created `real_ecg_analysis.py` to simulate real-world ECG data and apply noise filtering.
- Learned how `np.convolve` works in Python (moving average filter for noise reduction).
- Note: Filtering is a necessary step before applying Compressive Sensing to ensure data quality.

### October 24, 2026
- Created `result_report.md` to summarize the simulations and algorithms implemented so far.
- Created `math_model.md` documenting the core mathematical equations of Compressive Sensing (`y = Phi * x`, L1-minimization).
- This document provides the theoretical foundation for the OMP algorithm implementation.

### October 25, 2026
- Created `omp_reconstruction.py` to implement the Orthogonal Matching Pursuit (OMP) algorithm.
- This is a major upgrade from linear interpolation, using least-squares optimization to recover the signal.
- Learned how to use `np.linalg.lstsq` in Python for solving matrix equations.

### October 26, 2026
- Created `load_real_data.py` to simulate loading a real MIT-BIH ECG record.
- The script accounts for the 360 Hz sampling rate used in standard medical datasets.
- Note: The next step is integrating the `wfdb` library to read actual PhysioNet data.

### October 27, 2026
- Created `wavelet_analysis.py` to apply Discrete Wavelet Transform (DWT) using PyWavelets.
- Learned how wavelets (like `db4`) make the ECG signal sparse, which is a crucial step before applying Compressive Sensing.
- Updated `requirements.txt` to include PyWavelets.

### October 28, 2026
- Created `tinyml_classifier.py`, the first Machine Learning model for ECG analysis.
- Used `scikit-learn` (Random Forest) to classify between Normal and Arrhythmia heartbeats.
- Note: This is the foundational step for implementing TinyML on a low-power microcontroller.
- Added feature importance visualization to the TinyML classifier.
- Learned how to extract and plot `model.feature_importances_` in scikit-learn.

### October 29, 2026
- Created `main.py`, a central dashboard script that runs the entire pipeline.
- Integrated the `ECGProcessor` class, signal filtering, and the TinyML Random Forest model into one execution file.
- This script generates a 4-panel visualization showing raw, filtered, compressed signals, and AI feature importance.

### October 30, 2026
- Created `documentation.md` to provide a technical overview of all project modules.
- Created `architecture.md` to visualize the data flow from the ECG sensor to the TinyML classifier.
- Used Mermaid syntax in Markdown to generate a professional system architecture diagram.
- Created `hardware_specs.md` outlining the required components for the physical prototype.
- Selected the AD8232 for the Analog Front-End and STM32 for the core processing unit.
- Created `executive_summary.md` to provide a high-level overview of the project for reviewers and award committees.

### October 31, 2026
- Added `ai_competitions.md` to track future AI competitions and medical datasets.
- This will help plan future research and portfolio development.

### November 1, 2026
- Created `future_roadmap.md` outlining the path from software simulation to hardware prototyping and commercialization.
- This document is important for showing the practical and long-term potential of the project.

### November 2, 2026
- Created `control_system.md` to define the state machine and power management strategy for the wearable device.
- Created `embedded_c_code.c` to demonstrate how the filtering logic can be implemented in C for microcontrollers.
- Created `r_peak_detection.py` to identify heartbeats using `scipy.signal.find_peaks`.
- Created `heart_rate_alert.py` to define the medical alert logic (Bradycardia < 60 BPM, Tachycardia > 100 BPM).
- Created `limitations_future_work.md` to document current boundaries and plan next steps.

### November 3, 2026
- Created `market_analysis.md` to define the target audience and value proposition.
- Created `gui_dashboard.py` using Tkinter to provide a visual interface for the project.
- Created `clinical_safety.md` to document the required medical standards for the device.
- Created `conclusion.md` to summarize the project's key achievements and impact.
- Created `faq.md` to answer common questions from researchers and reviewers.
- Created `pitch_summary.md` as a quick overview of the project.

### November 4, 2026
- Created `problem_statement.md` with global statistics (WHO) to highlight the importance of the project.
- Created `advanced_filtering.py` using a Butterworth bandpass filter for real-world ECG noise reduction.

### November 5, 2026
- Created `CONTRIBUTING.md` to establish open-source guidelines for future collaborators.
- Created `results_Summary.md` to document the quantitative results (CS, MSE, TinyML).
- Created `vision.md` to outline the long-term goals of the project.

### November 6, 2026
- Created `CITATION.cff` to allow other researchers to properly cite this project.
- Created `CHANGELOG.md` to track project versions and planned updates.
- Created `literature_review.md` to summarize related works and define the research gap.
- Created `srs.md` to define functional and non-functional requirements.
- Created `test_plan.md` to define testing strategies from unit tests to clinical validation.

### November 7, 2026
- Created `user_manual.md` to provide clear instructions and troubleshooting for end-users.
- Created `project_timeline.md` using Mermaid to visualize the project schedule.
- Created `hardware_wiring.md` to visualize the connections between the ECG sensor, MCU, and BLE module.
- Created `hardware_pinout.md` to define the electrical connections for the prototype.
- Created `pcb_design_plan.md` to document the PCB design process.
- Created `medical_data_standard.md` to ensure compliance with HL7 FHIR standards for hospital integration.

### November 8, 2026
- Created `SECURITY.md` to define data encryption (AES-128) and privacy policies.
- Created `model_card.md` to document the machine learning model's architecture and limitations.
- Created `data_management_plan.md` to define data storage and patient privacy policies.
- Created `CODE_OF_CONDUCT.md` to establish community and ethical guidelines.

### November 9, 2026
- Created `software_design.md` to document the OOP architecture and data flow of the Python modules.
- Created `setup_guide.md` to ensure the project is reproducible for other developers.
- Created `README.fa.md` (Persian version) and linked it to the main README for bilingual accessibility.
- Created `data_availability.md` to comply with IEEE/Nature publishing standards.

### November 10, 2026
- Created `risk_Analysis.md` to document FMEA and patient safety strategies.
- Updated `glossary.md` with comprehensive technical and medical terms.

### November 11, 2026
- Created `methodology.md` to document the complete data processing pipeline.
- Created `references.md` with IEEE-formatted citations.
- Created `presentation_outline.md` to structure the final project pitch.
- Created `patient_journey.md` to visualize the user experience for patients and doctors.

### November 12, 2026
- Created `competitive_analysis.md` to compare the device with Holter monitors and smartwatches.
- Created `regulatory_pathway.md` to outline the FDA/CE/IRC approval process.
- Created `innovation_statement.md` to highlight the unique technical and clinical novelties.
- Created `scalability_plan.md` to outline strategies for scaling to mass production.

### November 13, 2026
- Created `CONTRIBUTORS.md` to establish coding standards and Git workflow.
- Created `future_features.md` to outline the roadmap for future hardware and AI enhancements.
- Created `social_impact.md` to highlight the societal and economic benefits.
- Created `threats_to_validity.md` to acknowledge research limitations.
- Created `contributions.md` to highlight academic and engineering novelties.

### November 14, 2026
- Created `system_architecture.md` to provide a unified view of the hardware, software, and AI layers.
- Created `hardware_security.md` to document Secure Boot and hardware encryption.
- Created `scientific_poster.md` to plan the visual presentation for ICEE.
- Created `board_test_plan.md` to document hardware testing procedures.
- Created `reliability_maintenance.md` to address hardware longevity and end-user maintenance.
- Created `packaging_design.md` to plan the physical product packaging and user experience.

### November 15, 2026
- Created `value_proposition.md` to define the unique benefits for patients and hospitals.

### November 17, 2026
- Created `khwarizmi_checklist.md` to ensure all project aspects are ready for submission.
- Created `future_work.md` to outline the next steps for the project.
- Created `publication_guide.md` to ensure compliance with IEEE standards for ICEE.
- Created `ethical_framework.md` to outline the ethical principles for AI in medicine.

### November 18, 2026
- Created `journal_submission_guide.md` to plan future journal publications.
- Created `emerging_tech_integration.md` to explore future tech integrations.

### November 19, 2026
- Created `authorship_guidelines.md` to define ethical authorship criteria for future publications.
- Created `experimental_setup.md` to document the research environment and evaluation metrics.
- Created `user_feedback_plan.md` to outline the strategy for user testing and Agile iteration.

### November 20, 2026
- Created `demo_script.md` to plan the visual presentation of the project.
- Created `swot_Analysis.md` to evaluate the project's strategic position.
- Created `technology_readiness_level.md` to assess the project's maturity using the TRL scale.
- Created `fact_sheet.md` to provide a quick, one-page summary of the project.

### November 21, 2026
- Created `tinyml_optimization.md` to document quantization and fixed-point arithmetic for the STM32.

### November 22, 2026
- Updated `README.fa.md` to match the new categorized structure of the English README.
- Created `next_gen_biosensors.md` to outline future expansions (flexible electronics, energy harvesting, and biomarker detection).
- Created `eeg_integration.md` to outline the expansion to brain signal (EEG) monitoring.
- Created `assembly_guide.md` to document the physical PCB assembly and testing process.

### November 23, 2026
- Created `todo_list.md` to track immediate procurement and validation tasks.
- Created `hardware_validation_metrics.md` to define SNR, BLE reliability, and thermal safety tests.
- Created `mobile_app_ui_design.md` to define the UI/UX for the patient and doctor applications.
- Created `qms_plan.md` to establish a Quality Management System (ISO 13485) for regulatory compliance.

### November 24, 2026
- Created `data_flow_sequence.md` to visualize the real-time interaction between the sensor, MCU, and mobile app.
- Created `project_mindmap.md` using Mermaid to visualize the entire ecosystem of the project.
- Created `hardware_debugging_guide.md` to document solutions for common hardware issues.
- Created `cardiovascular_tech_landscape.md` to map out monitoring, VAD, and artificial heart technologies.
- Created `usability_engineering_plan.md` to ensure the device is safe for elderly patients.

### November 25, 2026
- Created `post_market_surveillance.md` to outline the vigilance and CAPA process for the commercial phase.
- Created `training_support_plan.md` to outline the onboarding and support strategy for hospitals.
- Created `cybersecurity_threat_model.md` to address FDA cybersecurity requirements and STRIDE threats.
- Created `environmental_impact_plan.md` to address e-waste and sustainable design.

### November 26, 2026
- Created `data_dictionary.md` to standardize data types for the software and database.
- Created `api_specification.md` to define the backend API architecture and endpoints.
- Created `wearable_tech_comparison.md` to compare BioSignal with emerging wearables like smart rings.
- Created `sleep_and_ppg_integration.md` to outline future expansions into sleep and stress monitoring.

### December 17, 2026
- Explored future multimodal directions inspired by recent Nature Portfolio research on PPG + IPG and PMWC 2027 discussions on digital biomarkers at scale.
- Added high-level public documentation for bioimpedance-ECG synergy, assistive sEMG/AR HMI concepts, and the Detection–Validation–Intervention framework.

### December 18, 2026
- Explored real-world multimodal research directions (brain–body coupling and high-frequency remote monitoring).
- Added public documentation for brain–body multimodal research platform concepts.
- Explored epidermal nanomesh interfaces and optical PPG anatomy/contact-quality considerations for future multimodal sensing.

### December 19, 2026
- Reviewed recent findings on connected multimodal sensor ecosystems (PCG/auscultation), AI-based ECG screening for cardiometabolic risk, real-world stress detection benchmarks, and representation-level evaluation of EEG models.
- Added high-level public documentation on multimodal ecosystem integration, responsible predictive screening, and real-world deployment evaluation.

### December 20, 2026
- Reviewed recent advances in neuromorphic spiking ECG analysis, reconfigurable multimodal bioelectronic SoCs, and passive nocturnal breathing analysis for medication adherence context.
- Added public high-level documentation on event-driven edge AI, multimodal SoC directions, and passive sleep/breathing context.

### December 21, 2026
- Explored smart textile garments (adhesive-free ECG, respiration, temperature, and motion sensing) and their integration with BioSignal's modular CS-TinyML architecture.
- Added public high-level documentation on smart textile garment monitoring.
چ
### December 22, 2026
- Explored multimodal sleep staging, brain–body–behavior cross-frequency coupling, and adjacent neuromodulation modalities (TENS vs. tVNS) for future BioSignal directions.
- Added public high-level documentation on multimodal rhythm analysis and neuromodulation differentiation.

### December 23, 2026
- Explored electrotactile feedback (etacons), biofluid biomarker validation principles, and integrated IMU + vAFE dry-electrode EMG sensing with adaptive motion-artifact suppression.
- Updated multimodal sensing strategy with motion-aware adaptive artifact cancellation concepts.

### December 24, 2026
- Reviewed neural network backpropagation fundamentals (MLP, sigmoid, XOR/majority) and translated them into BioSignal's roadmap for lightweight quantized neural ECG models.
- Explored motor imagery and brain–muscle coupling for future neurorehabilitation HMI, and localized electric-field bioelectronic horizons.
- Added public documentation for neural TinyML roadmap and assistive neurorehabilitation directions.

### December 25, 2026
- Explored multichannel EEG–tES platforms with impedance-gated stimulation/recording, clinical triage workflows to reduce hospital burden, multi-session EMG/IMU movement variability in neurorehabilitation, and pressure-sensing smart bandages for offloading adherence.
- Added public high-level documentation on closed-loop neurotechnology, eHealth triage, longitudinal movement biomarkers, and contact-quality/adherence gating.

### December 26, 2026
- Explored cuffless blood pressure (PPG-based continuous hemodynamics) and indirect sensory feedback / supernumerary robotic digit neuroplasticity for future multimodal and assistive HMI directions.
- Added public high-level documentation on continuous hemodynamics and assistive neuroplasticity HMI.
