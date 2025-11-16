# EXP-6-E-.Simulation-of-Optical-Communication-System-v-Receiver-Sensitivity
## Objective
Download and install OptiPerformer software on your computer and run a sample file.

---

## Overview

Optiwave introduces OptiPerformer, a free photonic design automation tool that harnesses the full power of OptiSystem and creates specific dynamic design scenarios for student use.

In this exercise, you will:
- Download and install OptiPerformer on your PC/laptop.
- Use your license to load and run OptiSystem simulations prepared for this course.

The first simulation file (Introduction_OptiPerformer.osp) models a basic fiber optic system consisting of:
- A transmitter
- A fiber
- A receiver

The system includes:
- An optical power meter at the receiver input (fiber output)
- A Bit Error Rate (BER) analyzer

---

## Instructions

1. Download and install OptiPerformer from [optiwave.com](https://optiwave.com).  
2. Copy the Introduction_OptiPerformer.osp file to your PC.  
3. Launch OptiPerformer.  
4. Use the File menu or Open File button to open the fiber optic system file.  
5. Study the layout:
   - Transmitter section includes:
     - Binary source (PRBS generator)
     - Electrical pulse generator
     - Laser diode
     - External modulator  
   - Receiver section includes:
     - Photodiode
     - Low-pass filter
     - Decision circuit with BER analyzer  
6. Run the simulation using the Start button.  
   - Progress will be displayed.
   - Message “Calculation Finished!” appears upon completion.  
7. Double-click the optical power meter and BER analyzer windows.  
   - Check “Show Eye Diagram” in the BER window.  
   - Optical power meter shows power in watts and dBm.  
   - BER window displays:
     - Eye diagram
     - Max Q Factor
     - Min BER  
8. The simulation runs 5 iterations with fiber length varying from 50 to 150 km.  
   - Use forward/reverse buttons to step through iterations.  
   - Observe changes in received power, BER, Q factor, and eye diagram.

---
## Diagram 

![WhatsApp Image 2025-11-16 at 16 42 24_e72bd3f2](https://github.com/user-attachments/assets/9a9d1420-d3e6-4d3b-8089-535ebac0de45)

## Output

![WhatsApp Image 2025-11-16 at 16 42 56_dceb11f6](https://github.com/user-attachments/assets/bc63063f-c2c0-4e78-abc0-305cf03b1535)

## Result

Thus the Simulation of Optical Communication System of Receiver Sensitivity has been verified sucessfully
