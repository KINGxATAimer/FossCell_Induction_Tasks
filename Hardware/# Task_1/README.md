# Task 1: Audio low-pass filter
## Calculation:
##### R = 1.6 Kohm, C = 1nF                                                      
##### The cutoff frequency of an RC low-pass filter is:                            
##### f = 1/(2πRC) Hz                                                                  
##### f = 1/(2π*(1600)*(10)^(-9)) = 994.718 Hz                                                  

###### Vout = 0.707 * Vin                                                                  
###### Power consumed by resistive element = ((Voltage)^2) / Resistance  
###### P = k(V^2)
###### Power Gain: 10*[log(Pout/Pin)] dB                                                                                                                             
###### Power Gain = 10 * [log((Vout/Vin)^2)] = 20 * log(0.707) = -3.01 dB                                                  

## Screenshot:
#### Qucs:
<img width="1920" height="1069" alt="Task 1 0" src="https://github.com/user-attachments/assets/2743d97e-1604-4f0c-85b4-79f960216084" />

##### f = 1.000 kHz at -3.03 dB

#### LTSpice:
<img width="1920" height="1069" alt="Task 1 1" src="https://github.com/user-attachments/assets/6044ac47-c06b-477c-833b-21e13b27d8d1" />
<img width="1920" height="1069" alt="Task 1 2" src="https://github.com/user-attachments/assets/919b518c-027c-4c28-ba03-1e7b57481bbf" />

##### f = 992.300 Hz at -3.000 dB
##### f = 1000.000 Hz at -3.033 dB

##### Therefore,
##### f = 994.718 Hz at -3.010 dB

