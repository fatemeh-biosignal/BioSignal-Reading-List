# Digital Phenotyping & Active Task Integration

Inspired by advanced clinical studies in neurology (e.g., Virgobit's DBS monitoring for Parkinson's), this document outlines BioSignal's strategy for combining passive physiological monitoring with active patient tasks to create a comprehensive digital phenotype.

## 1. The Limitation of Passive Monitoring
Passive sensors (ECG, PPG, accelerometer) provide excellent continuous data. However, they cannot capture the full picture of how a patient's body responds to specific controlled stimuli. 

## 2. The Solution: Active Tasks in the BioSignal App
To get a deeper understanding of the patient's cardiac health, we will integrate short, active tasks into the mobile app:
- **The Deep Breath Test:** The app prompts the patient to take a slow, deep breath for 10 seconds. The patch measures the **Respiratory Sinus Arrhythmia (RSA)** (how heart rate changes with breathing). This is a key marker of autonomic nervous system health.
- **The Sit-to-Stand Test:** The app asks the patient to stand up from a chair. The ECG and accelerometer measure how quickly the heart rate recovers after physical exertion.
- **Finger Tapping (For Future Neurology Expansion):** As the platform evolves, a 30-second tapping task can be used to screen for early motor symptoms (bradykinesia), linking cardiac health with neurological health.

## 3. Time-Aligned Data Fusion (The "Golden Dataset")
Just like the Parkinson's study, the true power lies in synchronization:
1. The patient starts an active task in the app.
2. The app sends a precise timestamp to the BioSignal patch.
3. The AI segments the ECG data exactly around that event.
4. The patient's EMA response (how they felt during the task) is linked to that specific data window.

## 4. Clinical Value
- **Unmasking Hidden Symptoms:** Some arrhythmias only appear during exertion or stress. Active tasks safely provoke these responses in a controlled manner.
- **Personalized Baselines:** The doctor can see not just the resting ECG, but how the patient's heart handles real-world physical challenges.

## 5. Conclusion
BioSignal is not just a passive observer; it is an active diagnostic tool. By integrating digital phenotyping and active tasks, we transform a simple heart monitor into a comprehensive autonomic nervous system assessment platform.
