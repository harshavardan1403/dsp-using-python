# Miniproject 02: Sampling and Aliasing

**Folder**: `01_fundamentals/02_sampling_and_aliasing`  
**Simulator**: Python

---

## What this simulation is about
#### Sampling and Aliasing
A continuous time signal is sampled using various frequencies. With the use of **Nyquist-Shannon sampling theorem**, a reference signal is properly sampled and undersampled. The Alias frequency generated due to undersampling is visulaised. Simulating sampling is critical as it is the first step in all DSP systems.  The aliasing phenomenon is utilised in wideband scenarios for processing higer frequencies using a lower sampling rate.

#### Nyquist Zones
Based on the sampling frequency of an ADC, the input bandwidth of the ADC can be divided into Nyquist zones based on `Nyquist Frequency`. Understanding nyquist zones are vital in ADC operations and digital down conversions in wideband reception scenario. 

---
## Output

#### Outputs of Sampling
![Sampled outputs of a reference signal](outputs/sampling_comparison.png)  
**Fig 1.2.1.** Sampled outputs of reference signal
![Sampling of a reference signal and appearance of alias frequency](outputs/sampled_signal_with_alias_frequency.png)  
**Fig 1.2.2.** Refernce signal, Sampled signal at fs>nyquist rate, Sampled signal with alias frequency

#### Outputs of Sampling
![Alias frequencies araised by sampling using a constant fs](outputs/aliasing_frequencies.png)  
**Fig 1.2.3.** Alias frequency ariased by sampling 1Hz to 100Hz @ 50 Samples/sec
![Nyquist zones of an ADC sampling @ 50 samples/sec](outputs/magnitude_and_phase_of_alias_frequency.png)  
**Fig 1.2.4.** Nyquist zones of an ADC sampling @ 50 samples/sec
