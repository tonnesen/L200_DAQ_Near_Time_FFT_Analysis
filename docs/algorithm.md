# Algorithm Documentation

This document describes the implementation and reasoning behind the two waveform filtering algorithms included in this repository. Both algorithms were developed to identify and remove nonphysical noise burst waveforms from LEGEND L200 near-time waveform data before Fourier analysis. Although the two methods differ significantly in their implementation, they are designed to achieve the same objective: prevent transient noise bursts from contaminating detector FFT spectra while preserving genuine detector events.

---

# Background

Near-time detector monitoring relies heavily on Fourier analysis of detector waveforms. During routine operation, some detectors occasionally produce nonphysical noise bursts that generate large peaks across broad frequency ranges in the power spectrum.

These bursts do not represent physical detector events but instead originate from transient electronic noise. If included in the Fourier analysis, they can dominate the average power spectrum and obscure meaningful detector behavior.

The filtering algorithms implemented in this repository identify these anomalous waveforms before FFT analysis, allowing cleaner detector spectra and more reliable detector monitoring.

---

# Design Goals

The filtering methods were designed around four primary objectives:

* Reliably distinguish nonphysical noise bursts from normal detector waveforms.
* Preserve essentially all physical detector events.
* Operate automatically across many detectors without requiring extensive manual tuning.
* Process large datasets efficiently for routine near-time monitoring.

The project ultimately produced two independent filtering methods.

---

# Standard FFT Filter

## Motivation

The Standard FFT filter was the first successful implementation and remains the production filtering algorithm.

Rather than examining waveform amplitudes directly, it compares the frequency content of every waveform to the average detector response.

Because noise bursts possess dramatically different spectral characteristics than ordinary detector pulses, they naturally separate from normal events in Fourier space.

---

## Processing Pipeline

For each detector, the algorithm performs the following steps.

```
Read waveforms
        │
        ▼
Baseline subtraction
        │
        ▼
Compute FFT
        │
        ▼
Generate power spectrum
        │
        ▼
Compute detector mean spectrum
        │
        ▼
Calculate deviation metric
        │
        ▼
Compare to threshold
        │
        ▼
Create waveform mask
```

Each waveform is transformed into frequency space using the Fast Fourier Transform (FFT). The corresponding power spectral density (PSD) is calculated and compared with the detector's mean PSD.

A statistical deviation metric is then computed for every waveform. Waveforms whose deviation exceeds the user-defined threshold are classified as noise bursts and excluded from further analysis.

---

## Why It Works

Normal detector waveforms exhibit relatively consistent spectral behavior. Although random noise introduces small variations, the overall frequency content remains stable.

Noise bursts, however, contain large high-frequency components and significantly different spectral structure. These differences produce deviation values that are much larger than those observed for ordinary detector events, allowing the algorithm to distinguish the two populations reliably.

---

## Advantages

* Excellent separation between physical events and noise bursts.
* Stable across different runs and detector conditions.
* Well understood and extensively tested.
* Current production implementation used for routine near-time monitoring.

---

## Limitations

The primary disadvantage is computational cost.

Every waveform requires

* baseline subtraction,
* FFT computation,
* power spectrum calculation,
* comparison with the detector mean spectrum.

FFT calculations dominate the runtime, making this approach significantly slower than methods operating directly in the time domain.

---

# Adaptive ADC Filter

## Motivation

Although the FFT filter performs extremely well, it spends most of its execution time calculating Fourier transforms.

Inspection of the waveforms revealed that most noise bursts also possess significantly larger waveform ranges than ordinary detector pulses.

This observation motivated a second algorithm capable of identifying the same waveforms without performing an FFT.

---

## Processing Pipeline

```
Read waveforms
        │
        ▼
Compute waveform range
(maximum - minimum)
        │
        ▼
Scan ADC thresholds
        │
        ▼
Calculate fraction retained
        │
        ▼
Construct retention curve
        │
        ▼
Locate stable minimum
        │
        ▼
Determine adaptive threshold
        │
        ▼
Create waveform mask
```

Instead of analyzing frequency content, the Adaptive ADC algorithm calculates the amplitude range

```
ADC Range = max(waveform) − min(waveform)
```

for every waveform.

A series of possible ADC thresholds is then evaluated. For each threshold, the algorithm calculates the fraction of waveforms that would remain after filtering.

The resulting retention curve typically exhibits a distinct transition as noise bursts are removed. After this transition, the retained fraction becomes approximately constant. The adaptive algorithm identifies this stable region and selects the corresponding threshold automatically.

---

## Why an Adaptive Threshold?

A fixed ADC threshold performs poorly across different detectors because baseline noise, detector gain, and operating conditions vary throughout the experiment.

Instead of selecting one universal ADC value, the algorithm determines the threshold independently for every detector.

This allows the same procedure to operate consistently across multiple runs and detector configurations without requiring manual retuning.

---

## Why It Works

Noise bursts generally exhibit waveform ranges substantially larger than ordinary detector pulses.

As the ADC threshold increases,

* nearly all physical events remain,
* while large-amplitude noise bursts are progressively removed.

The retention curve naturally develops a plateau after the burst population disappears. This plateau provides an objective method for determining the filtering threshold without requiring detector-specific calibration.

---

## Advantages

Compared with the FFT filter, the Adaptive ADC method

* avoids FFT calculations,
* operates entirely in the time domain,
* requires substantially less computation,
* automatically adapts to detector response,
* eliminates detector-specific ADC tuning.

In testing, the Adaptive ADC filter demonstrated filtering performance comparable to the Standard FFT filter while requiring only a small fraction of the computational effort.

---

## Current Status

Although the Adaptive ADC algorithm has become the preferred long-term filtering method, its present implementation encounters memory limitations on the experiment computer when processing production datasets.

Because of this limitation, the Standard FFT filter remains the production implementation for routine near-time monitoring until the memory usage of the Adaptive ADC algorithm is optimized.

Both methods are therefore maintained within this repository.

---

# Comparison of the Two Algorithms

| Feature           | Standard FFT       | Adaptive ADC             |
| ----------------- | ------------------ | ------------------------ |
| Domain            | Frequency          | Time                     |
| Primary metric    | Spectral deviation | Waveform amplitude range |
| Threshold         | User-defined       | Automatically determined |
| FFT required      | Yes                | No                       |
| Runtime           | Slower             | Faster                   |
| Detector tuning   | Minimal            | None                     |
| Production status | Current production | Under development        |

---

# Selecting a Filtering Method

The recommended filtering method depends on the intended application.

### Standard FFT Filter

Use this method when

* reproducing production analyses,
* validating detector performance,
* comparing with historical monitoring results,
* running routine near-time processing.

### Adaptive ADC Filter

Use this method when

* evaluating the next-generation filtering algorithm,
* testing computational improvements,
* comparing filtering performance,
* investigating detector-independent thresholding.

Once the memory limitations are resolved, the Adaptive ADC filter is expected to become the preferred production method.

---

# Future Development

Several improvements remain under active investigation.

These include

* reducing memory usage during Adaptive ADC processing,
* improving parallelization,
* additional optimization for large datasets,
* continued validation across future detector configurations,
* incorporation of additional waveform filtering techniques.

The repository has been structured so that future filtering algorithms can be incorporated alongside the existing implementations while maintaining a common user interface.

---

# Relationship to the Associated Publication

This repository contains the software implementation of the filtering algorithms.

The accompanying publication provides the scientific validation, performance comparisons, detector studies, and benchmarking results that motivated the development of these methods. Users interested in the mathematical development and experimental evaluation of the algorithms are encouraged to consult the associated paper.
