# Project 1: Digital Signal Generator and Spectrum Analyser

## Objective
Develop a virtual signal generator and spectrum analyser to investigate how electronic signals behave in the time and frequency domains.

## Proposed Architecture
Signal Generator | Python/ESP32 | Signal Sampling | FFT Analysis | Spectrum Display

## Required Functionality
1. Generate sine, square, and triangle waves.
2. Create composite signals with controllable noise.
3. Plot signals in the time domain, sample them at configurable frequencies, and display the frequency spectrum via FFT.
4. Investigate aliasing by altering the sampling frequency.

## Engineering Concepts
* Frequency, Amplitude, Phase.
* Sampling frequency and Nyquist sampling principle.
* Aliasing phenomena.
* Fast Fourier Transform (FFT).
* Time and frequency domain representations.

## Engineering Exercise
Using the composite signal x(t) = sin(2*pi*100\*t) + 0\.5*sin(2*pi*500*t), plan to plot the waveform, sample it, perform FFT analysis, identify frequency components, and demonstrate aliasing by changing the sampling rate.

## Recommended Tools

* Python, NumPy, SciPy, Matplotlib.
* GNU Octave.
* ESP-IDF (optional embedded extension).

## Submission Requirements
Ensure your repository includes the signal generator implementation, time-domain and FFT plots, frequency spectrum comparisons, an explanation of aliasing, test results, and your conclusions.
