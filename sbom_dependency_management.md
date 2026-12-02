# Software Bill of Materials (SBOM) & Dependency Management

In alignment with FDA cybersecurity guidelines and modern software engineering standards, this document tracks all third-party software components, their versions, and their security status.

## 1. Python Dependencies (Data Science & AI)
All Python dependencies are tracked in `requirements.txt`.
| Library | Version | Purpose | License |
| :--- | :--- | :--- | :--- |
| NumPy | >=1.21.0 | Matrix operations & signal arrays | BSD |
| SciPy | >=1.7.0 | Butterworth filtering & OMP math | BSD |
| Scikit-Learn | >=1.0.0 | Random Forest & SVM models | BSD |
| PyWavelets | >=1.1.1 | Wavelet Transform | MIT |
| Matplotlib | >=3.5.0 | Data Visualization | PSF |
| WFDB | >=4.1.0 | MIT-BIH Database reading | MIT |

## 2. Embedded C Dependencies (STM32)
- **STM32Cube HAL:** Hardware Abstraction Layer for STM32F4.
- **CMSIS (Cortex Microcontroller Software Interface Standard):** For DSP and neural network kernels on ARM Cortex-M.
- **License:** All embedded dependencies are under BSD or Apache 2.0 licenses, allowing for commercial and medical use.

## 3. Vulnerability Management (CVE Scanning)
- **Dependabot:** We utilize GitHub Dependabot to automatically scan `requirements.txt` for known Common Vulnerabilities and Exposures (CVEs).
- **Action:** If a vulnerability is found, an automated Pull Request (PR) is generated to upgrade the library to a secure version.

## 4. License Compliance
- It is critical that we do not use "Copyleft" licenses (like GPL) in a medical device if we plan to commercialize it.
- All current dependencies use "Permissive" licenses (MIT, BSD, Apache) which allow us to keep our proprietary hardware algorithms closed-source if necessary, while maintaining compliance.

## 5. Conclusion
A secure medical device starts with secure software. By maintaining a strict SBOM and automating vulnerability scanning, BioSignal ensures that our patients are protected not only from physiological risks but also from cyber threats.
