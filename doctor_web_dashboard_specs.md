# Doctor Web Dashboard Specifications

This document outlines the features and User Interface (UI) specifications for the web-based dashboard used by cardiologists and healthcare providers.

## 1. Purpose & Target User
- **Target User:** Cardiologists, nurses, and hospital administrators.
- **Platform:** Web application (accessible via desktop, tablet, or hospital workstations).
- **Goal:** To provide a quick, triage-based view of all patients wearing the BioSignal patch, highlighting only the critical cases that require immediate medical attention.

## 2. Key Features

### 2.1. Triage Dashboard (Home Screen)
- **Visual:** A list of all patients with color-coded status indicators.
  - 🔴 **Critical (Red):** Active arrhythmia detected in the last 24 hours.
  - 🟡 **Warning (Yellow):** Poor signal quality or low battery.
  - 🟢 **Stable (Green):** Normal rhythm, no alerts.
- **Action:** Clicking on a patient opens their detailed ECG view.

### 2.2. Detailed ECG & XAI Viewer
- **Reconstructed ECG:** Shows the full ECG waveform reconstructed using the OMP algorithm.
- **AI Annotations (Explainable AI):** The specific heartbeat that triggered the AI is highlighted. Hovering over it shows the "Feature Importance" (e.g., "QRS complex morphology caused the alert").
- **Confidence Score:** Displays how confident the TinyML model was (e.g., "92% confidence of AFib").

### 2.3. Patient History & EMA Logs
- A timeline view showing past alerts, medication adherence, and the patient's self-reported symptoms (EMA) from the mobile app.
- This helps the doctor correlate physiological data with the patient's daily life.

## 3. Technical Architecture (Future)
- **Frontend:** React.js or Vue.js for a dynamic, single-page application.
- **Backend:** Node.js or Python (Django/FastAPI) connecting to the database.
- **Real-time Updates:** WebSockets to push new alerts to the dashboard instantly.
- **Security:** OAuth 2.0 for secure login and Role-Based Access Control (RBAC).

## 4. Conclusion
While the patient app is for data collection and daily alerts, the doctor's dashboard is for clinical decision-making. By providing a clear, triage-based interface with Explainable AI, BioSignal reduces the doctor's workload and improves patient outcomes.
