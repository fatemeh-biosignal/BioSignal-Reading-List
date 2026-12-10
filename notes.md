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

### October 15, 2026
- Created `project-idea.md` to define the core problem and solution for the BioSignal project.
- Created `ecg_simulation.py` to generate synthetic ECG signals and add Gaussian noise.
### October 16, 2026
- Created `papers.md` to keep track of relevant scientific papers on CS, ECG, and TinyML.
- Created `reading-log.md` and added the first paper (PhysioEdge) with its summary and abstract.
### October 18, 2026
- Created `python-basics.md` to document my first steps learning Python for signal processing.
### October 20, 2026
- Created `compressed_sensing_demo.py` and added matplotlib plotting to visualize the difference between original and compressed signals.
### October 22, 2026
- Created `reconstruction_demo.py` to demonstrate how to recover a signal from compressed samples.
- Learned how `np.interp` works in Python (Linear interpolation for missing points).
- Note: Linear interpolation is just a temporary placeholder. In the next phase, I will implement the OMP algorithm for more accurate reconstruction.
### October 24, 2026
- Created `omp_reconstruction.py` to implement the Orthogonal Matching Pursuit (OMP) algorithm.
- This is a major upgrade from linear interpolation, using least squares optimization to recover the signal.
- Learned how to use `np.linalg.lstsq` in Python for solving matrix equations.
### October 26, 2026
- Created `math_model.md` documenting the core mathematical equations of Compressive Sensing (y = Phi * x, L1-minimization).
- This document will be the theoretical foundation for the OMP algorithm implementation.
- Created `load_real_data.py` to simulate loading a real MIT-BIH ECG record.
- The script accounts for the 360 Hz sampling rate used in standard medical datasets.
- Note: Next step is to integrate the `wfdb` library to read actual PhysioNet data.
### October 27, 2026
- Created `wavelet_analysis.py` to apply Discrete Wavelet Transform (DWT) using PyWavelets.
- Learned how wavelets (like 'db4') make the ECG signal sparse, which is a crucial step before applying Compressive Sensing.
### October 28, 2026
- Created `tinyml_classifier.py`, my first Machine Learning model for ECG analysis.
- Used `scikit-learn` (Random Forest) to classify between Normal and Arrhythmia heartbeats.
- Note: This is the foundational step for implementing TinyML on a low-power microcontroller.
- Created `tinyml_results.md` to document the ML model's performance, feature importance, and next steps.
### October 29, 2026
- Created `ecg_processor.py` to refactor the ECG processing into an Object-Oriented class.
- This makes the code modular and reusable for future AI and GUI integrations.
### October 30, 2026
- Created `main.py`, a central dashboard script that runs the entire pipeline.
- Integrated the `ECGProcessor` class, signal filtering, and the TinyML Random Forest model into one execution file.
- Created `architecture.md` to visualize the data flow from the ECG sensor to the TinyML classifier.
- Used Mermaid syntax in Markdown to generate a professional system architecture diagram.
- Created `hardware_specs.md` outlining the required components for the physical prototype.
- Selected the AD8232 for the Analog Front-End and STM32 for the core processing unit.
- Created `graphical_abstract.md` to provide a quick visual overview of the system's data flow.
- This is a standard requirement for scientific papers and presentations.
### November 1, 2026
- Created `future_roadmap.md` outlining the path from software simulation to hardware prototyping and commercialization.
- This document is crucial for the Khwarizmi Award, showing the practical and commercial potential of the project.
### November 2, 2026
- Created `glossary.md` with comprehensive technical and medical terms for better project documentation.
- Created `documentation.md` to provide a technical overview of all project modules.
- Created `embedded_c_code.c` to demonstrate how the filtering logic can be implemented in C for microcontrollers.
- Created `r_peak_detection.py` to identify heartbeats using `scipy.signal.find_peaks`.
- This allows the system to calculate the Heart Rate (BPM) from the ECG signal.
- Created `heart_rate_alert.py` to define the medical alert logic (Bradycardia < 60 BPM, Tachycardia > 100 BPM).
- Created `comparison_table.md` to mathematically compare the accuracy and computational cost of Linear Interpolation vs. OMP.
- Created `limitations_future_work.md` to document the current boundaries of the project and plan the next steps.
- This shows scientific honesty and a clear vision for the future of the research.
- Created `performance_evaluation.py` to numerically compare OMP and Linear Interpolation.
- This provides quantitative proof (MSE) that OMP is superior for signal reconstruction.
- Created `problem_statement.md` with global statistics (WHO) to highlight the importance of the project.
### November 3, 2026
- Created `market_analysis.md` to define the target audience and value proposition of the device.
- Created `clinical_safety.md` to document the required medical standards for the device.
- This ensures the project is aligned with international safety and privacy regulations.
### November 4, 2026
- Created `requirements.txt` listing all necessary Python libraries for signal processing and AI.
- Created `advanced_filtering.py` using Butterworth bandpass filter for real-world ECG noise reduction.
### November 5, 2026
- Created `CONTRIBUTING.md` to establish open-source guidelines for future collaborators.
- This aligns the project with international software engineering standards.
### November 6, 2026
- Created `srs.md` to define functional and non-functional requirements (battery life, latency, privacy).
- Created `test_plan.md` to define testing strategies from unit tests to clinical validation.
### November 7, 2026
- Created `hardware_wiring.md` to visualize the connections between the ECG sensor, MCU, and BLE module.
- Created `hardware_pinout.md` to define the electrical connections for the prototype.
- Created `pcb_design_plan.md` based on my past experience with Altium Designer.
### November 9, 2026
- Created `setup_guide.md` to ensure the project is reproducible for other developers.
- Created `real_ecg_analysis.py` to simulate real-world ECG data and apply noise filtering.
- Learned how `np.convolve` works in Python (Moving average filter for noise reduction).
### November 10, 2026
- Created `business_model_canvas.md` using Mermaid to visualize the startup model.
### November 14, 2026
- Created `system_architecture.md` to provide a unified view of the hardware, software, and AI layers.
- Created `hardware_security.md` to document Secure Boot and hardware encryption.
### November 26, 2026
- Created `wearable_tech_comparison.md` to compare BioSignal with emerging wearables like smart rings.
- Created `sleep_and_ppg_integration.md` to outline future expansions into sleep and stress monitoring.
- Created `multimodal_sensing_strategy.md` to outline the integration of PPG and accelerometer data for advanced screening.
### December 11, 2026
- Added core repository management files: `LICENSE`, `CHANGELOG.md`, `CITATION.cff`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `START_HERE.md`, and `.gitignore`.
- Finalized the Persian and English README files with updated navigation links.
- Documented future roadmaps for multi-modal sensing: `acoustic_sensing_integration.md` (Sonar) and `advanced_diagnostics_roadmap.md` (Medical Imaging).
- All files in this batch are verified as safe for the public repository.
