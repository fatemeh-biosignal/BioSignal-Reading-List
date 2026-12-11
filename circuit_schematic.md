# Hardware Block Diagram (High-Level)

This document illustrates the high-level signal flow of the BioSignal hardware components.

```mermaid
graph TD
    %% Power Supply
    Battery[3.7V Li-Po Battery] -->|Power| LDO[LDO Regulator 3.3V]
    LDO -->|3.3V| MCU[STM32 Microcontroller]
    LDO -->|3.3V| AFE[AD8232 AFE]
    LDO -->|3.3V| BLE[BLE Module]
    
    %% ECG Signal Path
    Electrodes[Patient Electrodes] -->|ECG Signal| AFE
    AFE -->|Analog Output| MCU
    MCU <-->|Data| BLE
