# cross-coupled-level-shifter-Post-Layout-Simulation-Layout-Analysis
Post layout simulation of cross coupled level shifter was done in gpdk90, riseTime, fallTime, delay and Power consumption were compared before and after layout. Further layout was optimized to improve those parameters and reduce the area occupied 

Cross coupled level shifters are used in SOCs when there is a need to interface interface a low voltage logic block with high voltage I/O pad or analog block, which could be working on a higher power supply. Regenerative cross coupled PMOS latch in the circuit uses positive feedback to snap the signal into higher rail ensuring robust transition with zero static power overhead

Workflow: 
1. corss coupled level shifter schematic was designed using cadence virtuoso
2. Layout was designed for the same
3. risetime, falltime, delay and power were compared
4. Layout was optimized for lower area and parameters
5. Routing length was optimized to make sure both risetime and falltime match

Project Specifications:
1. Technology Node: 90nm gpdk,
2. Low voltage supply: 1.2v,
3. High voltage supply: 3.3v
4. Load : 70fF
5. operating frequency: 100MHz

# Schematic

<img width="635" height="366" alt="Screenshot 2026-06-25 025454" src="https://github.com/user-attachments/assets/b1cb7831-5a29-4adb-b909-d57661998022" />

# Test circuit

<img width="513" height="363" alt="Screenshot 2026-06-25 025519" src="https://github.com/user-attachments/assets/5d126717-3e6c-4ca1-8bbc-08a6fae0e4ec" />

# Layout

<img width="615" height="349" alt="Screenshot 2026-06-25 025418" src="https://github.com/user-attachments/assets/4efb381d-25e0-4e3a-b872-fd703f2f4ff9" />

# Optimized layout

<img width="767" height="363" alt="Screenshot 2026-06-25 025401" src="https://github.com/user-attachments/assets/1ae5a578-3081-44d6-b569-94994e2afcd2" />

# Outputs

RiseTime calculation: 

<img width="1344" height="365" alt="Screenshot 2026-06-25 024728" src="https://github.com/user-attachments/assets/9bb6cee2-7cc4-410a-a7ef-4b2044a243b5" />

av_extracted:

<img width="738" height="374" alt="Screenshot 2026-06-25 024949" src="https://github.com/user-attachments/assets/fc66bfbf-de41-4600-9650-575d1518b2f0" />

# Results: 

| Type | Rise Time | Delay | Average Power | Area |
| :--- | :---: | :---: | :---: | :---: |
| **Schematic** | 33.33 ps | 37.98 ps | 5.034 uw | — |
| **Layout** | 54.18 ps | 62.46 ps | 6.553 uW | 7.94 um $\times$ 4.88 um |
| **Optimized Layout** | 49.77 ps | 56.86 ps | 6.003 uW | 4.52 um $\times$ 2.24 um |





