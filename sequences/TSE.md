# MRI Sequence Documentation: Turbo Spin Echo (TSE)

## Overview
The Turbo Spin Echo (TSE) sequence is designed to acquire a train of spin echoes following a single excitation pulse.
It is primarily used for **T2 relaxation measurements**, where signal decay across the echo train is analyzed to estimate T2 values.

The sequence repeatedly applies refocusing RF pulses after excitation, generating multiple echoes at increasing echo times.

![RARE](../images/tse.png)

## Sequence Description

The TSE sequence acquires a one-dimensional signal or low-dimensional dataset by sampling multiple echoes within a single repetition.
The signal intensity decay along the echo train reflects T2 relaxation effects.

### Key Components of the Sequence:
1. **Excitation and Refocusing Pulses**: A single excitation pulse is followed by a train of refocusing pulses.
2. **Echo Train Acquisition**: Each refocusing pulse generates an echo, sampled at a fixed echo spacing.
3. **Phase Cycling**: Multiple phase modes are supported to stabilize echo amplitudes and reduce artifacts.

### Sequence Steps:
1. **Excitation**: An RF excitation pulse flips the magnetization into the transverse plane.
2. **Refocusing Train**: A series of refocusing pulses generates echoes at regular time intervals.
3. **Echo Sampling**: Each echo is sampled and stored to analyze signal decay.
4. **Repetition**: The sequence is repeated according to the repetition time and number of scans.

## Parameters

The following parameters control the behavior of the TSE sequence:

- **Sequence name**: Name of the sequence. Default is `TSE`.  
- **To MaRGE**: Set to `True` to send the acquired data to MaRGE.  
- **Number of scans**: Number of repetitions to average for improved SNR.  
- **Larmor frequency (MHz)**: Operating Larmor frequency of the scanner.  
- **RF excitation amplitude (a.u.)**: Amplitude of the excitation RF pulse.  
- **RF refocusing amplitude (a.u.)**: Amplitude of the refocusing RF pulses.  
- **RF excitation time (µs)**: Duration of the excitation RF pulse.  
- **RF refocusing time (µs)**: Duration of the refocusing RF pulses.  
- **Echo spacing (ms)**: Time interval between consecutive echoes.  
- **Repetition time (ms)**: Time between successive excitations.  
- **Number of acquired points**: Number of readout samples acquired per echo.  
- **Echo train length**: Number of echoes acquired after a single excitation.  
- **Acquisition time (ms)**: Duration of the acquisition window for each echo.  
- **Shimming**: Static field correction applied along the three gradient axes.  
- **Echo observation**: Index of the echo to observe or emphasize during acquisition.  
- **Phase mode**: Phase cycling scheme used during refocusing. Available options:
  - `CP`
  - `CPMG`
  - `APCP`
  - `APCPMG`

### Important Notes:
- The **echo train length (etl)** and **echo spacing** define the maximum echo time and directly impact T2 sensitivity.
- Phase mode selection (e.g., **CPMG**) is critical for stable echo amplitudes and reliable T2 estimation.
- Long repetition times are recommended to minimize T1 weighting.

## SequenceRun and SequenceAnalysis

### sequenceRun:
The `sequenceRun` method executes the excitation and refocusing pulse train, acquiring one echo per refocusing pulse.
The acquisition is repeated based on the selected number of scans and repetition time.

### sequenceAnalysis

Once the data is acquired, `sequenceAnalysis` processes the echo train:

1. **Echo Extraction**: Individual echoes are separated based on acquisition timing.
2. **Signal Analysis**: Echo amplitudes are analyzed as a function of echo time.
3. **T2 Estimation**: Optional fitting of the signal decay to an exponential model to estimate T2 relaxation times.
4. **Visualization**: Echo trains and decay curves may be plotted for inspection.

## Output and Results

The TSE sequence produces time-domain echo train data used to characterize transverse relaxation (T2).
Instead of reconstructed images, the final output consists of echo amplitudes measured at different echo times,
along with fitted relaxation parameters.

The sequence outputs:
- The full acquired echo train signal  
- Echo amplitude evolution versus echo time  
- Monoexponential T2 fitting results  
- Diagnostic plots for signal quality and fitting accuracy  

All relevant acquisition parameters, raw signals, and analysis results are stored in the `mapVals` dictionary
and saved to disk for offline inspection and post-processing.

---

## Raw Data

- **acqTime**: Acquisition window duration for each echo (ms)

- **bw**: Acquisition bandwidth (MHz)

- **dataFull**:  
  Complex-valued raw acquired signal before decimation and averaging.  
  Includes all scans, echoes, and oversampled readout points.

- **data**:  
  Complex-valued signal after:
  - FIR decimation  
  - Zero-phase filtering  
  - Averaging across scans  
  Stored as a 1D array corresponding to the concatenated echo train.

- **echoSpacing**: Echo spacing (ms)

- **etl**: Echo train length (number of echoes per repetition)

- **fileName**: Saved raw data file name (`.mat`)

- **larmorFreq**: Larmor frequency (MHz)

- **nPoints**: Number of acquired points per echo (before oversampling)

- **nScans**: Number of scans averaged

- **repetitionTime**: Repetition time (ms)

- **rfExAmp**: Amplitude of the excitation RF pulse (a.u.)

- **rfExTime**: RF excitation pulse duration (µs)

- **rfReAmp**: Amplitude of the refocusing RF pulse (a.u.)

- **rfReTime**: RF refocusing pulse duration (µs)

- **phase_mode**:  
  Phase cycling mode used during the echo train.  
  Options: `CP`, `CPMG`, `APCP`, `APCPMG`

- **shimming**:  
  Shimming offsets applied along the three gradient axes to improve field homogeneity

- **scanTime**:  
  Approximate total scan duration (minutes), computed as `repetitionTime x nScans / 60`

- **signal_vs_time**:  
  Full echo train signal as a function of time.  
  `example`: `[time (ms), |signal|]` with shape `[etl × nPoints, 2]`

- **echo_amplitude_vs_time**:  
  Echo amplitude sampled at the center of each echo versus echo time.  
  `example`: `[echo_time (ms), |signal|]` with shape `[etl, 2]`

- **sampledPoint**:  
  Complex signal value at the center of the first echo.  
  Used by the sweep framework for parameter optimization.

- **T21**:  
  Estimated transverse relaxation time T2 (ms) obtained from monoexponential fitting:  
  `example`: `M(TE) = M0 · exp(-TE / T2)`

- **M1**:  
  Estimated initial magnetization amplitude (M₀) from the T2 fit

## **output**:  
  List of plotting widgets generated during `sequenceAnalysis`, including:
  - Echo amplitude vs echo time with monoexponential fit  
  - Full echo train visualization  
  Used for interactive and iterative execution modes.