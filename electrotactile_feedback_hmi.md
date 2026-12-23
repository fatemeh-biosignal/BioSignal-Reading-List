# Electrotactile Stimulation & Discreet Haptic HMI for Cardiac Alerts

Inspired by the IEEE TBME featured review on electrotactile stimulation for non-invasive machine-to-human communication and the "etacon" (electrotactile icon) framework across texture, location, and sequence dimensions, this document outlines BioSignal's high-level direction for discreet haptic/electrotactile human-machine interfaces.

## 1. The Problem: Visual and Auditory Overload
As wearable monitors collect increasingly complex information, relying solely on screens, sounds, or vibration motors can cause sensory overload or alarm fatigue—especially for elderly or hearing-impaired patients. Touch provides a discreet, high-bandwidth alternative channel.

## 2. Electrotactile Feedback & Etacons
- **Mechanism:** Controlled electrical stimulation of tactile nerve fibers through skin electrodes to convey discrete messages without visual or auditory distraction.
- **Etacon Dimensions:** Organizing electrotactile icons across three dimensions:
  - *Texture:* frequency and intensity of stimulation.
  - *Location:* spatial position on the skin using multi-electrode arrays.
  - *Sequence:* temporal patterns over time.
- **Potential Use in BioSignal:** Conveying simple, actionable cues (e.g., "Arrhythmia alert — sit down", "Patch contact check", or "Confirmation received") via patterned tactile cues rather than loud alarms.

## 3. Key Engineering & Safety Barriers
- **Inconsistent Perception:** Individual differences in skin physiology, electrode-skin-axon interface, and tactile thresholds.
- **High-Voltage Requirements:** Electrotactile stimulation can require higher voltage than standard biopotential sensing, demanding strict safety isolation and current limiting.
- **Standardization:** Lack of standardized communication frameworks for wearable tactile icons.

## 4. Differentiation from Other Modalities
- **TENS:** Targets sensory/pain pathways (e.g., Aβ fibers) for therapeutic pain relief.
- **tVNS:** Targets vagal afferents for autonomic/cardiac neuromodulation.
- **Electrotactile HMI:** Primarily encodes information to the user through tactile patterns; requires strict separation from therapeutic stimulation modes.

## 5. Conclusion
Electrotactile stimulation offers a promising path toward silent, private, and accessible human-machine interfaces for future cardiac wearables. By tracking electrode-skin interface science, safety limits, and standardized icon patterns, BioSignal can explore discreet tactile alerts in future multimodal HMI versions.
