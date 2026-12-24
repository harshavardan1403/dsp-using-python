# DSP using Python - Portfolio

**Python simulations of digital signal processing components, built ground-up from sampling to receiver chains.**

[![Python](https://img.shields.io/badge/Python-3.12-green)](https://www.python.org/)
[![Topic](https://img.shields.io/badge/Topic-Digital_Signal_Processing-blue)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## What This Repository Is

This is a structured, documented portfolio of digital signal processing (DSP) simulations using the python. Every simulation is self-contained — a runnable Python script, output visualizations, and a README that explains the physics, the parameters, and what the result means in real-world signal processing terms.

The curriculum runs from absolute fundamentals (sampling, aliasing and quantization) through to practical components (Convolution codes and Viterbi decoder) and eventually advanced signal processing architectures relevant to transceiver chains, satcom, sigint and elint systems.

This repository is designed to be useful to:
- Engineers and students learning DSP simulation from scratch
- Researchers wanting documented DSP examples with physical interpretation
- Anyone exploring the Python for signal processing

---

## Repository Structure

```
dsp_using_python/
│
└── 01_fundamentals/          # Sampling · Nyquist Zones · Quantization · FIR Filters · IIR Filters
```

Each numbered folder builds on the one before it. The progression mirrors how DSP is taught and practiced.

---

## Simulations Index

### `01_fundamentals` — DSP Foundations

Core ADC, Fixed point arithmetics, FIR and IIR Filter design in python before any core communication and dsp is introduced. 

| # | Simulation | Physics Demonstrated | Status |
|---|-----------|---------------------|--------|
| 01 | [Sine Wave Generation](01_fundamentals/01_sine_wave_generation/) | Generating sine wave in python | ✅ Complete |
| 02 | [Sampling and Aliasing](01_fundamentals/02_sampling_and_aliasing/) | Sampling · Aliasing · Nyquist Zones | ✅ Complete |


---

## Quickstart

### Prerequisites

- Python (Numpy, Scipy, Matplotlib)
- Miniconda or Anaconda
- Git

Open Terminal and perform the following

### Install MEEP via Conda

```bash
conda create -n dsp -c conda-forge numpy python=3.12
conda activate dsp
pip install matplotlib scipy
```

Output plots are saved as `.png` in the simulation directory. No GUI or notebook required.

---

## Tools and Environment

| Tool | Role in This Workflow |
|------|-----------------------|
| Python 3.12 | Simulation scripting, post-processing, visualization |
| NumPy | Numerical array operations, Fourier analysis |
| Matplotlib | plots and visualisation |
| Conda (Miniconda) | Reproducible environment management |
| VS Code | Script editing and WSL terminal integration |

---

## Key DSP Concepts Covered

`Sampling` · `Quantization` · `FIR Filters` · `IIR FIlters` · `Fixed Point Arithmatics` · `PSK` · `FSK` · `BER` · `SNR` · `SQNR` · `Constellation` · `Eye Diagram` · `Fourier Analysis` · `Fourier Synthesis` · `FFT` · `Encoders/Decoders` · `Modulators/ Demodulators` · `Error Detection Codes` · `Convolution Codes` · `Equalization` · `Synchronisation` · `Signal Detection` · `Multiple Accesss Techniques` · `Viterbi Decoder` · `Block Codes` · `Turbo Codes`  · `Scramblers`

---

## About

**K. S. Harshavardan** — Digital Communication Engineer, Bharat Electronics Limited, India.

Transitioning into digital signal processing for research and industry. 

Long-term direction: photonic signal processing, DSP for neuromorphic computing.

[LinkedIn](https://linkedin.com/in/harshavardan1403) · [GitHub](https://github.com/harshavardan1403)

---

## License

MIT License. All simulation scripts are free to use, adapt, and redistribute with attribution.  
See [LICENSE](./LICENSE) for full terms.