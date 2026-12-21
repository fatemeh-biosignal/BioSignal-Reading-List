# Smart Textile Garments & Adhesive-Free Multimodal Monitoring

Inspired by recent CES 2027 advances in smart medical textiles (e.g., garment-integrated systems combining three-lead ECG, respiratory monitoring, temperature, and motion sensing directly into fabric without adhesive pads or loose wires), this document outlines BioSignal's high-level direction toward textile-based and adhesive-free multimodal monitoring.

## 1. The Shift: From Adhesive Patch to Everyday Garment
Conventional ECG patches require skin adhesives, which can cause irritation and motion artifacts over multi-day wear. Smart textiles integrate conductive textile electrodes and sensors into breathable fabric, offering:
- Comfortable, long-term wear without sticky adhesives.
- Stable sensor positioning relative to the torso during daily activities.
- Multimodal sensing (ECG, respiration, temperature, movement) in a single garment.

## 2. BioSignal's Complementary Role
- **Low-Power CS-TinyML Core:** Compressive Sensing for data reduction and TinyML for privacy-preserving on-device arrhythmia screening remain central regardless of whether the sensor form factor is an adhesive patch or a smart garment.
- **Signal Quality & Contact Stability:** Textile electrodes introduce contact-impedance and motion challenges; BioSignal's signal quality assessment (SQI), context-aware gating, and personal baseline modeling can help ensure reliable inference.
- **Multimodal Context:** Combining electrical ECG with respiratory, temperature, and activity streams supports richer cardiopulmonary and behavioral context.

## 3. Engineering & Clinical Considerations
- **Clinical Validation:** Any textile-based ECG must be validated against standard clinical ECG references.
- **Regulatory Compliance & Data Privacy:** Medical-grade certification, data encryption, and patient consent remain essential.
- **Affordability & Scalability:** Textile manufacturing ecosystems could enable low-cost, scalable production in the future.

## 4. Conclusion
Smart garments represent an important future frontier for continuous, adhesive-free monitoring. By maintaining a modular low-power CS-TinyML core compatible with both patch and textile form factors, BioSignal aims to adapt to next-generation multimodal wearable ecosystems.
