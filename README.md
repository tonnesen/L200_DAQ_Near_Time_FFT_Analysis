# LEGEND Noise Burst Filter

Python tools for identifying and filtering nonphysical waveform noise bursts in LEGEND L200 near-time waveform data. This repository contains two independent filtering methods:

- **Standard FFT Filter** – the current production algorithm used for near-time monitoring.
- **Adaptive ADC Filter** – a faster adaptive algorithm developed as a replacement for the FFT filter, currently awaiting memory optimization before deployment on the experiment computer.

The code is designed to remove nonphysical waveforms before Fourier analysis, producing cleaner FFT spectra while preserving physical detector events.

---

## Overview

Noise bursts occasionally appear in LEGEND waveform data and introduce large nonphysical features into detector FFT spectra. These artifacts can obscure genuine detector behavior and complicate monitoring of detector health.

This repository provides two methods for identifying and masking these waveforms before FFT analysis.

| Method | Status | Speed | Notes |
|---------|:------:|:----:|------|
| **Standard FFT Filter** | ✅ Production | Slower | Robust and currently used for routine near-time analysis |
| **Adaptive ADC Filter** | ⚠ Development | Faster | Comparable performance with significantly reduced computation time, currently limited by memory usage on the experiment computer |

---

# Features

- Automatic identification of noise burst waveforms
- Two interchangeable filtering algorithms
- Compatible with LEGEND LH5 waveform files
- Detector-by-detector processing
- Configurable filtering parameters
- Optional diagnostic plots and statistics

---

# Requirements

The code requires Python 3.10+ and the standard LEGEND analysis environment.

Required packages include

```
numpy
scipy
matplotlib
awkward
lgdo
pygama
```

Additional dependencies may already be available within the LEGEND software environment.

---

# Installation

Clone the repository

```bash
git clone https://github.com/<username>/<repository>.git

cd <repository>
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

# Repository Structure

```
README.md
noise_burst_filter.py
example.ipynb
requirements.txt
```

(The exact filenames may differ depending on the final organization of the repository.)

---

# Quick Start

Import the filtering function

```python
from noise_burst_filter import filter_noise_bursts
```

Run the Standard FFT filter

```python
filter_noise_bursts(
    files,
    method="std_fft"
)
```

Run the Adaptive ADC filter

```python
filter_noise_bursts(
    files,
    method="adaptive_adc"
)
```

---

# Filtering Methods

## Standard FFT Filter

### Purpose

The Standard FFT filter identifies waveforms whose Fourier spectra deviate significantly from the average detector behavior.

This method is currently the production filtering algorithm used for LEGEND near-time FFT analysis.

---

### Algorithm

For each detector,

1. Read waveform data.
2. Remove the waveform baseline.
3. Compute the FFT power spectrum.
4. Calculate the detector's mean power spectrum.
5. Compute a deviation metric for every waveform.
6. Compare the deviation against a configurable threshold.
7. Mask waveforms exceeding the threshold.

```
Waveforms
     │
     ▼
Baseline Removal
     │
     ▼
FFT
     │
     ▼
Power Spectrum
     │
     ▼
Mean PSD
     │
     ▼
Deviation Metric
     │
     ▼
Threshold
     │
     ▼
Noise Burst Mask
```

---

### Advantages

- Well tested
- Robust
- Excellent separation between normal waveforms and noise bursts
- Current production implementation

---

### Limitations

- FFT must be calculated for every waveform
- Computationally expensive
- Longer processing times for large datasets

---

### Example

```python
filter_noise_bursts(
    files,
    method="std_fft",
    sigma_threshold=25
)
```

---

## Adaptive ADC Filter

### Purpose

The Adaptive ADC filter was developed as a computationally efficient replacement for the Standard FFT filter.

Rather than analyzing Fourier spectra, this method uses the waveform amplitude range to identify nonphysical events.

The filtering threshold is determined automatically for each detector, allowing the algorithm to adapt to changing detector conditions without manually tuning ADC thresholds.

---

### Algorithm

For each detector,

1. Read waveform data.
2. Compute the waveform ADC range

```
max(waveform) - min(waveform)
```

3. Scan possible ADC thresholds.
4. Calculate the percentage of waveforms retained.
5. Identify the stable minimum in the retention curve.
6. Select the corresponding adaptive threshold.
7. Mask waveforms above the threshold.

```
Waveforms
     │
     ▼
ADC Range
(max-min)
     │
     ▼
Threshold Scan
     │
     ▼
Retention Curve
     │
     ▼
Stable Minimum
     │
     ▼
Adaptive Threshold
     │
     ▼
Noise Burst Mask
```

---

### Advantages

- Significantly faster than the FFT filter
- No FFT calculation required
- Automatically adapts to detector response
- Does not require detector-specific ADC thresholds
- Comparable filtering performance

---

### Current Status

> **Note**
>
> The Adaptive ADC filter is the preferred long-term filtering method for this project. Although it has demonstrated comparable filtering performance while requiring substantially less computation, the current implementation experiences memory limitations on the experiment computer. Until these memory issues are resolved, the Standard FFT filter remains the production algorithm for routine near-time analysis.

---

### Example

```python
filter_noise_bursts(
    files,
    method="adaptive_adc"
)
```

---

# Choosing a Filtering Method

| Situation | Recommended Method |
|-----------|--------------------|
| Routine near-time analysis | Standard FFT |
| Development and testing | Adaptive ADC |
| Maximum robustness | Standard FFT |
| Fastest processing | Adaptive ADC |

---

# Input

The filtering routines expect LEGEND LH5 waveform files as input.

Waveforms are processed detector-by-detector and grouped according to the selected configuration.

---

# Output

Depending on the selected options, the filtering routine may produce

- Boolean waveform masks
- Filtered waveform arrays
- FFT spectra
- Diagnostic plots
- Summary statistics
- Console output describing detector thresholds

---

# Design Philosophy

This repository maintains both filtering algorithms intentionally.

The Standard FFT filter represents the stable production implementation currently used for routine detector monitoring.

The Adaptive ADC filter represents the next-generation implementation designed to achieve equivalent filtering performance while significantly reducing computational cost.

Maintaining both methods allows direct comparison between algorithms while ensuring compatibility with the current production workflow.

---

# Citation

If this software contributes to published work, please cite the associated publication describing the development and validation of the filtering algorithms.

---

# Acknowledgements

This work was developed as part of the LEGEND collaboration.

Special thanks to the members of the LEGEND collaboration whose discussions, feedback, and software infrastructure made this work possible.