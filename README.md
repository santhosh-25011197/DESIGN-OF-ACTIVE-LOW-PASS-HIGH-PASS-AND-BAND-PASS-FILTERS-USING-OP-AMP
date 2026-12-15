# DESIGN-OF-ACTIVE-LOW-PASS-HIGH-PASS-AND-BAND-PASS-FILTERS-USING-OP-AMP
# AIM:
To design and obtain the frequency response of
i)	First order Low Pass Filter (LPF)
ii)	First order High Pass Filter (HPF)
iii)	Band pass filter

# APPARATUS REQUIRED:
| S.No | Name of the Apparatus        | Range        | Quantity        |
|------|-----------------------------|-------------|-----------------|
| 1    | Function Generator          | 3 MHz       | 1               |
| 2    | DSO                         | 30 MHz      | 1               |
| 3    | Dual RPS                    | (0 – 30) V  | 2               |
| 4    | Op-Amp (µA741)              | —           | 2               |
| 5    | Bread Board                 | —           | 1               |
| 6    | Resistors (1.6K, 10K, 5.86K, 38.8K, 7.9K) | — | — |
| 7    | Connecting wires and probes | As required | —               |

# THEORY:
# LOW PASS FILTER
A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.

# CIRCUIT DIAGRAM: 
# LOW PASSFILTER
<img width="836" height="455" alt="image" src="https://github.com/user-attachments/assets/3a6330b3-ff28-4790-b944-50914694b1aa" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/fece105f-2055-4ee2-badd-dd9660be11a7" />

# TABULATION:
| S.No | Frequency (Hz) | Output Voltage (Volts) | Gain = 20 log (Vo/Vi) (dB) |
|------|----------------|------------------------|----------------------------|
| 1    |   75Hz         |      1.7V              |         4.91dB             |
| 2    |   100Hz        |      1.7V              |         4.91dB             |
| 3    |   200Hz        |      1.7V              |         4.91dB             |
| 4    |   300Hz        |      1.78V             |         5.01dB             |
| 5    |   400Hz        |      1.80V             |         5.11dB             |
| 6    |   500Hz        |      1.80V             |         5.30dB             |
| 7    |   750Hz        |      1.80V             |         5.11dB             |
| 8    |   900Hz        |      1.84V             |         5.1dB              |
| 9    |   1KHz         |      1.8V              |         5.11dB             |
| 10   |   1.5kHz       |      1.48V             |         3.14dB             |
| 11   |   2kHz         |      92.01mV           |         0.72dB             |
| 12   |   3kHz         |      520mV             |         -5.68dB            |

# MODEL GRAPH :
<img width="1005" height="488" alt="image" src="https://github.com/user-attachments/assets/04b8a789-725b-498c-909a-24f3d535bdb1" />

# PRACTICAL GRPAH:
<img width="1600" height="1261" alt="image" src="https://github.com/user-attachments/assets/3f442481-ef1b-4f75-b6eb-2913defb95ea" />


# THEORY 
# HIGH PASS FILTER
The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op- amp.
# CIRCUIT DIAGRAM:
# HIGH PASSFILTER
<img width="888" height="474" alt="image" src="https://github.com/user-attachments/assets/6d46ac56-0e63-434c-b670-627d5ae6b61a" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/647b698f-d182-4463-a1fa-bec4d18c7e9f" />

# TABULATION:
| S.No | Frequency (Hz) | Output Voltage (Volts) | Gain = 20 log (Vo/Vi) (dB) |
|------|----------------|------------------------|----------------------------|
| 1    |   75Hz         |      22mV              |         -33.15dB           |
| 2    |   100Hz        |      24mV              |         -32.40dB           |
| 3    |   200Hz        |      28mV              |         -31.06dB           |
| 4    |   300Hz        |      66mV              |         -23.61dB           |
| 5    |   400Hz        |      130mV             |         -17.72dB           |
| 6    |   500Hz        |      194mV             |         -14.24dB           |
| 7    |   750Hz        |      416mV             |         -7.62dB            |
| 8    |   900Hz        |      560mV             |         -5.04dB            |
| 9    |   1KHz         |      688mV             |         -3.2dB             |
| 10   |   1.5kHz       |      1.09mV            |         0.75dB             |
| 11   |   3kHz         |      1.56mV            |         3.80dB             |

# MODEL GRAPH :
<img width="913" height="559" alt="image" src="https://github.com/user-attachments/assets/e5dd4a94-c844-4c4c-889b-7631e30407e6" />


# PRACTICAL GRPAH:
<img width="1600" height="1266" alt="image" src="https://github.com/user-attachments/assets/6588eafb-e3c5-4099-8984-f86cb03140cc" />


# THEORY 
# BAND PASS FILTER
A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

# CIRCUIT DIAGRAM:
# BAND PASS FILTER
<img width="1068" height="446" alt="image" src="https://github.com/user-attachments/assets/69fd757e-29c8-44c2-abf1-9dda78f9ce09" />

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/c48f5cec-8da3-4cd8-a2cd-7923426554e0" />

# TABULATION:
| S.No | Frequency (Hz) | Output Voltage (Volts) | Gain = 20 log (Vo/Vi) (dB) |
|------|----------------|------------------------|----------------------------|
| 1    |   75Hz         |      460mV             |         -6.744dB           |
| 2    |   100Hz        |      360mV             |         -8.873dB           |
| 3    |   200Hz        |      740mV             |         -2.615dB           |
| 4    |   400Hz        |      1.16mV            |         -2.009dB           |
| 5    |   500Hz        |      1.26mV            |          3.411dB           |
| 6    |   750Hz        |      1.32mV            |          3.405dB           |
| 7    |   900Hz        |      1.48mV            |          3.411dB           |
| 8    |   1.5kHz       |      1.24mV            |          1.868dB           |
| 9    |   2KHz         |      1.08mV            |          0.68dB            |
| 10   |   3kHz         |      20mV              |         -1.728dB           |

# MODEL GRAPH :
<img width="1055" height="537" alt="image" src="https://github.com/user-attachments/assets/1b24ba4f-6fd5-4e79-96c7-5a913eff0217" />

# PRACTICAL GRPAH:
<img width="1600" height="1275" alt="image" src="https://github.com/user-attachments/assets/07359a31-7d9f-45bf-8eee-4c96a06944be" />

# PROCEDURE - (LPF & HPF):
1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.

# PROCEDURE:BAND PASS FILTER
1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.

# RESULT:
Thus an Active Low pass, High pass and Band Pass Filters are designed and
tested using op-amp IC 741.
