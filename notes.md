# BioSignal Project Notes

This file contains public progress notes, general ideas, and reading summaries related to the BioSignal project.

## General Progress
- [ ] Setup public repository structure.
- [ ] Migrate safe public files from the archive.
- [ ] Review recent literature on Compressive Sensing for ECG.

## Ideas for Future Work
- Exploring different low-power SAR ADC architectures.
- Investigating edge-AI model optimization techniques (e.g., Quantization).

## Reading List Updates

# Research Notes

Short notes and observations from my daily reading on biomedical signal processing.
---

### October 15, 2026
- Started my GitHub research journal today.
- Focus areas: Compressive Sensing, ECG, TinyML, SAR ADC.
- Next: reading about FISTA vs OMP for on-device ECG reconstruction.
### October 16, 2026
- Reviewed README structure and added "Files in this repo" section.
- Next: reading about Compressive Sensing matrices for ECG.
### October 20, 2026
- Successfully added plotting code to `compressed_sensing_demo.py`.
- Learned how to use `plt.subplot` to show two graphs side-by-side.
- The red dots will represent the 30% of samples we kept, while the blue line is the original.
### October 22, 2026
- Created `reconstruction_demo.py` to demonstrate how to recover a signal from compressed samples.
- Learned how `np.interp` works in Python (Linear interpolation for missing points).
- Note: Linear interpolation is just a temporary placeholder. In the next phase, I will implement the OMP algorithm for more accurate reconstruction.
### October 23, 2026
- Created `real_ecg_analysis.py` to simulate real-world ECG data and apply noise filtering.
- Learned how `np.convolve` works in Python (Moving average filter for noise reduction).
- Note: Filtering is a necessary step before applying Compressive Sensing to ensure data quality.
### October 24, 2026
- Created `results_report.md` to summarize the simulations and algorithms implemented so far.
- This report will be the foundation for the ICEE 2027 paper and the Khwarizmi proposal.
- Created `math_model.md` documenting the core mathematical equations of Compressive Sensing (y = Phi * x, L1-minimization).
- This document will be the theoretical foundation for the OMP algorithm implementation.
### October 25, 2026
- Created `omp_reconstruction.py` to implement the Orthogonal Matching Pursuit (OMP) algorithm.
- This is a major upgrade from linear interpolation, using least squares optimization to recover the signal.
- Learned how to use `np.linalg.lstsq` in Python for solving matrix equations.
### October 26, 2026
- Created `load_real_data.py` to simulate loading a real MIT-BIH ECG record.
- The script accounts for the 360 Hz sampling rate used in standard medical datasets.
- Note: Next step is to integrate the `wfdb` library to read actual PhysioNet data.
### October 27, 2026
- Created `wavelet_analysis.py` to apply Discrete Wavelet Transform (DWT) using PyWavelets.
- Learned how wavelets (like 'db4') make the ECG signal sparse, which is a crucial step before applying Compressive Sensing.
- Updated `requirements.txt` to include `PyWavelets`.
### October 28, 2026
- Created `tinyml_classifier.py`, my first Machine Learning model for ECG analysis.
- Used `scikit-learn` (Random Forest) to classify between Normal and Arrhythmia heartbeats.
- Note: This is the foundational step for implementing TinyML on a low-power microcontroller.
- Added feature importance visualization to the TinyML classifier.
- This helps in understanding which parts of the ECG signal the Random Forest model focuses on for arrhythmia detection.
- Learned how to extract and plot `model.feature_importances_` in scikit-learn.
### October 29, 2026
- Created `main.py`, a central dashboard script that runs the entire pipeline.
- Integrated the `ECGProcessor` class, signal filtering, and the TinyML Random Forest model into one execution file.
- This script generates a 4-panel visualization showing raw, filtered, compressed signals, and AI feature importance.
### October 30, 2026
- Created `documentation.md` to provide a technical overview of all project modules.
- This file will serve as the foundation for the "Methodology" section of the ICEE 2027 paper.
- Created `architecture.md` to visualize the data flow from the ECG sensor to the TinyML classifier.
- Used Mermaid syntax in Markdown to generate a professional system architecture diagram.
- Created `hardware_specs.md` outlining the required components for the physical prototype.
- Selected the AD8232 for the Analog Front-End and STM32 for the core processing unit.
- This bridges the gap between the software simulation and the actual wearable device.
- Created `executive_summary.md` to provide a high-level overview of the project for reviewers and award committees.
- This document will be the first thing judges read for the Khwarizmi Award.
### October 31, 2026
- Added `ai_competitions.md` to track future AI competitions and medical datasets.
- This will help me plan my future research and portfolio after the entrance exam.
### November 1, 2026
- Created `future_roadmap.md` outlining the path from software simulation to hardware prototyping and commercialization.
- This document is crucial for the Khwarizmi Award, showing the practical and commercial potential of the project.
- Created `paper_abstract.md` as a draft for the ICEE 2027 paper.
- The abstract summarizes the entire project (CS, TinyML, OMP) in a professional academic format.
### November 2, 2026
- Created `control_system.md` to define the state machine and power management strategy for the wearable device.
- This ensures the device operates efficiently and maximizes battery life.
- Created `embedded_c_code.c` to demonstrate how the filtering logic can be implemented in C for microcontrollers.
- This bridges the gap between the Python simulation and the actual hardware implementation.
- Created `r_peak_detection.py` to identify heartbeats using `scipy.signal.find_peaks`.
- This allows the system to calculate the Heart Rate (BPM) from the ECG signal.
- Next step: Integrate this with the TinyML classifier to detect if the heart rate is abnormal.
- Created `heart_rate_alert.py` to define the medical alert logic (Bradycardia < 60 BPM, Tachycardia > 100 BPM).
- This brings the system closer to a real-world medical device.
- Created `limitations_future_work.md` to document the current boundaries of the project and plan the next steps.
- This shows scientific honesty and a clear vision for the future of the research.
- Created `performance_evaluation.py` to numerically compare OMP and Linear Interpolation.
- This provides quantitative proof (MSE) that OMP is superior for signal reconstruction.
- Created `graphical_abstract.md` to provide a quick visual overview of the system's data flow.
- This is a standard requirement for scientific papers and presentations.
- Created `test_pipeline.py` to add automated testing for the core algorithms.
- This ensures the reliability of the code and follows professional software engineering practices.
- Created `mobile_app_integration.md` to design the BLE communication between the wearable device and the smartphone app.
- Emphasized data encryption (AES-128) and patient privacy.
- Created `paper_draft.md` to outline the full structure of the ICEE 2027 paper.
- This will serve as the main skeleton for writing the final manuscript.
### November 3, 2026
- Created `market_analysis.md` to define the target audience and value proposition of the device.
- This document will help in the commercialization phase and the Khwarizmi Award presentation.
- Created `gui_dashboard.py` using Tkinter to provide a visual interface for the project.
- This dashboard will be used to demo the system to judges and investors.
- Created `clinical_safety.md` to document the required medical standards for the device.
- This ensures the project is aligned with international safety and privacy regulations.
- Created `conclusion.md` to summarize the project's key achievements and impact.
- This completes the core documentation required for the ICEE 2027 paper.
- Created `faq.md` to answer common questions from judges, investors, and researchers.
- Created `pitch_summary.md` as a quick overview for investors and Khwarizmi judges.
- This wraps up all the necessary documentation for the project.
### November 4, 2026
- Created `problem_statement.md` with global statistics (WHO) to highlight the importance of the project.
- This document clearly defines the problem and our proposed low-power solution.
- Created `business_model.md` to outline the commercial viability of the device.
- Created `clinical_roadmap.md` to outline the validation steps.
- Created `advanced_filtering.py` using Butterworth bandpass filter for noise reduction.
- Created `advanced_filtering.py` to implement a Butterworth bandpass filter for real-world ECG noise.
### November 5, 2026
- Created `CONTRIBUTING.md` to establish open-source guidelines for future collaborators.
- This aligns the project with international software engineering standards.
- Created `results_summary.md` to document the quantitative results (CS, MSE, TinyML).
- This file will form the "Results" section of the ICEE paper.
- Created `vision.md` to outline the long-term goals of the project.
### November 6, 2026
- Created `CITATION.cff` to allow other researchers to properly cite this project in their academic work.
- Created `CHANGELOG.md` to track project versions and document planned hardware updates.
- Created `literature_review.md` to summarize related works (including Safarpour, Charmi, et al.) and define the research gap.
- Created `srs.md` to define functional and non-functional requirements (battery life, latency, privacy).
- Created `test_plan.md` to define testing strategies from unit tests to clinical validation.
### November 7, 2026
- Created `user_manual.md` to provide clear instructions and troubleshooting for end-users.
- Created `project_timeline.md` using Mermaid to visualize the project schedule.
- Created `hardware_wiring.md` to visualize the connections between the ECG sensor, MCU, and BLE module.
- Created `hardware_pinout.md` to define the electrical connections for the prototype.
- Created `pcb_design_plan.md` based on my past experience with Altium Designer.
- Created `bom_estimate.md` to estimate the manufacturing cost for the MVP prototype.
- Created `medical_data_standard.md` to ensure compliance with HL7 FHIR standards for hospital integration.
### November 8, 2026
- Created `SECURITY.md` to define the data encryption (AES-128) and privacy policies.
- Created `model_card.md` to document the machine learning model's architecture and limitations.
- Created `data_management_plan.md` to define data storage and patient privacy policies.
- Created `CODE_OF_CONDUCT.md` to establish community and ethical guidelines.
### November 9, 2026
- Created `software_design.md` to document the OOP architecture and data flow of the Python modules.
- Created `setup_guide.md` to ensure the project is reproducible for other developers.
- Created `README.fa.md` (Persian version) and linked it to the main README for bilingual accessibility.
- Created `data_availability.md` to comply with IEEE/Nature publishing standards.
### November 10, 2026
- Created `risk_analysis.md` to document FMEA and patient safety strategies.
- Updated `glossary.md` with comprehensive technical and medical terms for better project documentation.
- Created `business_model_canvas.md` using Mermaid to visualize the startup model.
### November 11, 2026
- Created `methodology.md` to document the complete data processing pipeline for the ICEE paper.
- Created `references.md` with IEEE formatted citations for the ICEE paper.
- Created `presentation_outline.md` to structure the final project pitch.
- Created `patient_journey.md` to visualize the user experience for patients and doctors.
### November 12, 2026
- Created `competitive_analysis.md` to compare the device with Holter monitors and smartwatches.
- Created `regulatory_pathway.md` to outline the FDA/CE/IRC approval process.
- Created `innovation_statement.md` to highlight the unique technical and clinical novelties.
- Created `intellectual_property.md` to define the patent and open-source strategy.
- Created `scalability_plan.md` to outline strategies for scaling to mass production.
### November 13, 2026
- Created `CONTRIBUTORS.md` to establish coding standards and Git workflow.
- Created `future_features.md` to outline the roadmap for future hardware and AI enhancements.
- Created `social_impact.md` to highlight the societal and economic benefits.
- Created `threats_to_validity.md` to acknowledge research limitations for the ICEE paper.
- Created `contributions.md` to highlight the academic and engineering novelties.
### November 14, 2026
- Created `system_architecture.md` to provide a unified view of the hardware, software, and AI layers.
- Created `hardware_security.md` to document Secure Boot and hardware encryption.
- Created `scientific_poster.md` to plan the visual presentation for ICEE.
- Created `circuit_schematic.md` to visualize the electrical circuit and decoupling capacitors.
- Created `board_test_plan.md` to document hardware testing procedures.
- Created `reliability_maintenance.md` to address hardware longevity and end-user maintenance.
- Created `packaging_design.md` to plan the physical product packaging and user experience.
### November 15, 2026
- Created `value_proposition.md` to define the unique benefits for patients and hospitals.
- Created `go_to_market_strategy.md` to outline the commercialization phases.
- Created `revenue_model.md` to outline the financial strategy and projections.
- Created `fundraising_strategy.md` to outline the investment phases and funding sources.
- Created `risk_management_plan.md` to identify project risks and mitigation strategies.
### November 17, 2026
- Created `khwarizmi_checklist.md` to ensure all project aspects are ready for submission.
- Created `future_work.md` to outline the next steps for the project.
- Created `publication_guide.md` to ensure compliance with IEEE standards for ICEE.
- Created `cost_benefit_analysis.md` to prove the economic value of the project.
- Created `ethical_framework.md` to outline the ethical principles for AI in medicine.
### November 18, 2026
- Created `journal_submission_guide.md` to plan future journal publications.
- Created `patent_strategy.md` to define the steps for filing a patent for the CS-TinyML pipeline.
- Created `emerging_tech_integration.md` to explore future tech integrations.
- Created `team_structure.md` to define future roles and the organizational chart.
- Created `project_execution_plan.md` to outline the actionable steps and budget.
### November 19, 2026
- Created `authorship_guidelines.md` to define ethical authorship criteria for future publications.
- Created `experimental_setup.md` to document the research environment and evaluation metrics.
- Created `results_and_discussion.md` as a structured draft for the ICEE paper.
- Created `paper_introduction_draft.md` to finalize the paper's introduction and contributions.
- Created `paper_related_work.md` to draft the literature review section for ICEE.
- Created `paper_methodology_draft.md` to finalize the methodology section of the paper.
- Created `user_feedback_plan.md` to outline the strategy for user testing and Agile iteration.
### November 20, 2026
- Created `paper_conclusion_draft.md` to complete all 5 sections of the ICEE paper.
- Created `full_paper_manuscript.md` to assemble all sections of the paper.
- Created `demo_script.md` to plan the visual presentation of the project.
- Created `clinical_trial_protocol.md` to outline the human validation study.
- Created `swot_analysis.md` to evaluate the project's strategic position.
- Created `technology_readiness_level.md` to assess the project's maturity using the TRL scale.
- Created `fact_sheet.md` to provide a quick, one-page summary of the project.
### November 21, 2026
- Created `user_personas.md` to define the target users (patients, doctors, and families).
- Created `tinyml_optimization.md` to document quantization and fixed-point arithmetic for the STM32.
- Created `reviewer_rebuttal_plan.md` to anticipate and answer future peer-review questions.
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
- Created `traceability_matrix.md` to ensure all requirements are verified by tests.
### November 24, 2026
- Created `data_flow_sequence.md` to visualize the real-time interaction between the sensor, MCU, and mobile app.
- Created `project_mindmap.md` using Mermaid to visualize the entire ecosystem of the project.
- Created `hardware_debugging_guide.md` to document solutions for common hardware issues.
- Created `cardiovascular_tech_landscape.md` to map out monitoring, VAD, and artificial heart technologies.
- Created `patient_onboarding_sop.md` to standardize the patient enrollment process for clinical trials.
- Created `usability_engineering_plan.md` to ensure the device is safe for elderly patients.
- Created `informed_consent_template.md` to ensure ethical patient enrollment.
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
- Created `mechanical_design.md` to define the physical casing, materials, and IP67 waterproofing.
- Created `multimodal_sensing_strategy.md` to outline the integration of PPG and accelerometer data for advanced screening.
- Created `bci_neuroethics_roadmap.md` to outline future EEG integration and ethical boundaries.
### November 27, 2026
- Created `signal_quality_assessment.md` to highlight the importance of raw data access in clinical research.
- Created `advanced_diagnostics_roadmap.md` to outline future expansions into medical image analysis.
- Created `biocompatibility_testing_plan.md` to ensure the device is safe for long-term skin wear.
- Created `manufacturing_supply_chain.md` to plan for mass production and mitigate supply chain risks.
### November 28, 2026
- Created `release_strategy.md` to define semantic versioning and the release cycle.
- Created `bug_report_template.md` to standardize issue reporting for open-source contributors.
- Created `future_medtech_trends.md` to explore closed-loop healthcare and targeted drug delivery.
- Created `metabolic_wearables_integration.md` to explore combining ECG with biochemical sensors.
- Created `research_integrity_coi.md` to formally declare no conflicts of interest and ensure data authenticity.
- Created `project_kpis.md` to define the objective success metrics for the project.
- Created `mlops_monitoring_plan.md` to address model drift and continuous learning for SaMD.
### November 29, 2026
- Created `screening_vs_diagnosis.md` to align the project with industry standards for wearable screening.
- Created `clinical_validation_gap.md` to ensure BioSignal validates its AI on real pathological data.
- Created `cybersecurity_incident_response.md` to define the protocol for handling security breaches.
- Created `chemo_physical_platform.md` to outline the future fusion of ECG and sweat biosensors.
- Created `khwarizmi_project_summary.md` to align the project with the Khwarizmi Award criteria.
- Created `khwarizmi_pitch_deck.md` to outline the final presentation slides.
- Created `remote_monitoring_ema.md` to integrate patient-reported outcomes with passive sensing.
- Created `startup_conference_strategy.md` to plan for future investor networking and global exposure.
- Created `healthy_ageing_prevention.md` to outline preventive care for the elderly.
### November 30, 2026
- Created `data_privacy_impact_assessment.md` to ensure compliance with GDPR and data protection laws.
- Created `bioelectronic_therapeutics.md` to explore closed-loop drug delivery inspired by transdermal bioelectronics.
- Created `research_data_ecosystem.md` to outline how BioSignal integrates with other wearables for multimodal research.
- Created `data_annotation_strategy.md` to ensure high-quality ground truth for training the AI.
- Created `self_supervised_waveform_analysis.md` to explore advanced AI techniques beyond supervised learning.
- Created `protein_biomarker_monitoring.md` to explore continuous heart attack detection via cTnI.
- Created `wearable_ultrasound_integration.md` to explore the ultimate BioSignal 4.0 patch with MEMS ultrasound.
- Created `project_milestones.md` to define the step-by-step deliverables from software to commercialization.
### December 1, 2026
- Created `grants_and_awards_tracker.md` to filter relevant funding opportunities.
- Created `acoustic_sensing_integration.md` to explore sonar-based movement tracking (inspired by Cornell's EchoMotion).
- Created `electrode_placement_guide.md` to address the clinical challenge of ECG lead misplacement.
- Created `adaptive_signal_correction.md` to solve the misplacement issue via smart electrode arrays and AI inversion.
- Created `female_health_monitoring_strategy.md` to address the impact of hormonal cycles on ECG baselines.
- Created `local_llm_health_reports.md` to explore on-device LLMs for personalized patient reports.
- Created `inclusive_data_strategy.md` to address AI bias and real-world validation challenges.
- Created `spatial_signal_modeling.md` to explore mathematical modeling of cardiac signals for wearable patches.
- Created `defense_prep_qa.md` to prepare for tough questions during the Khwarizmi defense.
### December 2, 2026
- Created `optical_stress_monitoring.md` to explore electrode-free ODA sensing for stress and cardiac care.
- Created `data_synchronization_fusion.md` to address time-alignment and data fusion for multiple sensors.
- Created `patient_adherence_gamification.md` to ensure patients actually wear the device and use the app.
- Created `sbom_dependency_management.md` to ensure software supply chain security and license compliance.
- Created `generative_ai_data_augmentation.md` to explore using diffusion models for synthetic ECG generation.
### December 3, 2026
- Created `circadian_rhythm_integration.md` to explore the impact of lifestyle timing on cardiac health.
- Created `cross_platform_mobile_strategy.md` to ensure the app reaches both iOS and Android users.
- Created `product_data_sheet.md` to provide a quick technical overview for doctors and investors.
- Created `explainable_ai_xai.md` to ensure the AI is not a black box and can be trusted by doctors.
- Created `doctor_web_dashboard_specs.md` to design the clinical interface for cardiologists.
- Created `ai_drug_response_integration.md` to bridge the gap between molecular AI (CellGemma) and wearable ECG.
- Created `time_series_database_architecture.md` to solve the challenge of storing millions of ECG data points.
### December 4, 2026
- Created `neuromodulation_and_intervention_strategy.md` to explore closed-loop tVNS stimulation for arrhythmias.
- Created `product_evolution_roadmap.md` to visualize the long-term tech and clinical milestones.
- Created `smart_electrode_array_math.md` to formalize the math behind spatial filtering (as promised!).
- Created `smart_textile_and_acoustic_sensing.md` to explore acoustic (sound) monitoring and smart clothing.
- Created `haptic_sensing_and_clinical_expertise.md` to explore smart gloves and tactile feedback in healthcare.
- Created `precision_therapeutics_integration.md` to connect BioSignal with advanced targeted drug delivery.
- Created `system_integration_testing.md` to ensure seamless hardware-to-software integration.
### December 5, 2026
- Created `digital_health_landscape.md` to map the 18 wearable categories and position BioSignal.
- Created `clinical_context_integration.md` to ensure AI alerts are contextualized by patient symptoms and activity.
- Created `digital_phenotyping_active_tasks.md` to integrate breath-hold and stand-up tests into the app.
- Created `edge_ai_power_latency_budget.md` to prove the feasibility of 3-day battery life with TinyML.
- Created `hardware_software_codesign.md` to document the optimization loop between analog sensing and digital AI.
- Created `wavelet_feature_engineering.md` to explain the math behind DWT and feature extraction.
- Created `heart_brain_axis_monitoring.md` to connect HRV and ECG with brain health and Alzheimer's research.
### December 6, 2026
- Created `real_world_ai_robustness.md` to address the gap between lab performance and real-world accuracy.md
- Created `adversarial_ml_defense.md` to address the cybersecurity of the AI model itself.
- Created `iec_62304_software_lifecycle.md` to ensure the code meets international medical software standards.
- Created `statistical_analysis_plan.md` to define the math behind the clinical trial validation.
- Created `mcs_lvad_patient_monitoring.md` to address the unique needs of patients with mechanical heart pumps.
- Created `aptamer_biosensor_longevity.md` to solve the 12-hour sensor degradation limit using hydrogels and redundant arrays.
- Created `master_tech_stack.md` to summarize all the technologies used in BioSignal.
### December 7, 2026
- Created `algorithm_change_protocol.md` to ensure AI updates are compliant with medical regulations.
- Created `optical_glucose_sensor_integration.md` to explore NIR glucose sensing and its link to arrhythmias.
- Created `gel_free_ultrasound_patch.md` to integrate MIT's flexible ultrasound breakthrough.
- Created `emg_gesture_control_assistive_tech.md` to explore EMG gesture SOS for cardiac emergencies.
- Created `adaptive_closed_loop_neuromodulation.md` to explore physiology-driven, adaptive neural stimulation.
- Created `biohybrid_implants_cell_therapy.md` to explore cell encapsulation and biological closed-loop systems.
### December 8, 2026
- Created `patent_disclosure.md` to formally draft the claims for the BioSignal patent.
