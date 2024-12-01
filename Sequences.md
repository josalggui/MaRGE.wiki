# Sequences
This section shows a description of the different input parameters for sequences available in MaRGE.

## Index

### [SPDS](https://github.com/josalggui/MaRGE/wiki/SPDS)

## Larmor
* `Larmor frequency (MHz)`: expected Larmor frequency in MHz
* `Exictation flip angle (º)`: excitation flip angle in degrees.
* `Refocusing flip angle (º)`: refocusing flip angle in degrees.
* `RF excitation time (us)`: excitation RF pulse time in microseconds.
* `RF refocusing time (us)`: refocusing RF pulse time in microseconds.
* `Bandwidth (kHz)`: acquisition bandwidth in kHz.
* `Frequency resolution (Hz)`: frequency resolution of the acquisition in Hz.
* `Number of scans`: number of scans to average.
* `Repetition time (ms)`: repetition time between repetitions in ms.
* `Shimming`: offset applied along the three gradient axes in arbitrary units.

**Note**: Radiofrequency coil efficiency should be previously calibrated using `RabiFlops` sequence.
If `RabiFlops` was not launched, the efficiency is obtained from the `hw_config.py` file.

**Note**: The shimming values are later multiplied by the `sh` parameter from `configs/units.py`

## RARE
Sequence to get 3d images. A schematics can be seen in the picture. Before each excitation, a noise measurement is done.

![RARE](images/RARE_1.png)

* `Number of scans`: number of scans to average.
* `FOV[x,y,z] (cm)`: field of view along x, y and z axis of the scanner in cm.
* `dFOV[x,y,z] (mm)`: field of view displacement from the center of previously selected image in mm.
* `nPoints[rd,ph,sl]`: matrix size along readout, phase and slice directions. Must be even numbers.
* `Angle(º)`: rotation angle respect to selected `Rotation axis` in degrees.
* `Rotation axis`: rotation axis as (x, y, z)
* `Axis[rd,ph,sl]`: axes for readout, phase and slice where: 0->x, 1->y, 2->z.
So [2, 1, 0] means that z is for readout, y for phase, and x for slice.
* `Larmor frequency offset (kHz)`: frequency offset in kHz respect to the calibrated larmor frequency, contained in `larmorFreq` in `configs/hw_config.py`
* `Exictation flip angle (º)`: excitation flip angle in degrees.
* `Refocusing flip angle (º)`: refocusing flip angle in degrees.
* `RF excitation time (us)`: excitation RF pulse time in microseconds.
* `RF refocusing time (us)`: refocusing RF pulse time in microseconds.
* `Echo spacing (ms)`: time between echoes in ms.
* `Pre-excitation time (ms)`: time between a 90º pulse and excitation pulse in ms. Use 0 to avoid this RF pulse.
* `Inversion time (ms)`: time between a 180º pulse and excitation pulse in ms. Use 0 to avoid this RF pulse.
* `Repetition time (ms)`: time between excitations in ms.
* `Echo train length`: number of echoes per repetition.
* `Acquisition time (ms)`: acquisition windows in ms.
* `Sweep mode`: select phase acquisition order: 0 -> from -kmax to kmax; 1 -> from 0 to kmax; 2 -> from kmax to 0.
* `Dummy pulses`: number of dummy pulses to reach steady state.
* `Rd gradient time (ms)`: readout gradient duration in ms. It is recommended to set up this time a little bit longer than the acquisition time.
* `Rd dephasing time (ms)`: readout de-phasing gradient duration in ms.
* `Ph gradient time (ms)`: phase and slice gradient duration for de-phasing and re-phasing.
* `Rd preemphasis`: de-phasing readout gradient is multiplied by this factor to center the echoes.
* `RF phase (º)`: phase of the excitation RF pulse.
* `Shimming`: offset applied along the three gradient axes in arbitrary units.
* `Partial fourier fraction`: number between 0.5 and 1 to select the fraction of slices to be acquired.
* `Echo time shift`: shift in the acquisition window in ms.
* `Unlock image orientation`: 1 -> show images in raw orientation. 0 -> show images according to Physio V1.0 scanner orientation.

**NOTE**: nPoints must be even numbers.

**NOTE**: the echo train length (etl) must be selected in such a way that number of phases over the etl is an even number.
An exception is etl equals to number of phases.

**NOTE**: An sketch of the sweep modes along the phase direction can be found at the picture.

**TODO**: Include proper spoilers and crushers.

## Noise
This sequence simply opens the Rx gate to measure noise with a specified bandwidth and resolution.

- `RF frequency offset (kHz)`: Frequency offset in kHz relative to the calibrated Larmor frequency, which is found in `larmorFreq` in `configs/hw_config.py`.
- `Number of points`: Number of points to be acquired.
- `Acquisition bandwidth (kHz)`: Bandwidth of the acquired signal.
- `Rx channel`: Selected channel for noise measurement.
- `Repetition time (ms)`: Time delay between measurements.

After execution, the console displays the obtained RMS noise value and the expected value. To ensure the correct expected noise is shown, the user should configure the `lnaGain` in the `configs/hw_config.py` file.

**NOTE**: No information about the coil is required to estimate the expected noise, as the noise is coil-independent after tuning and matching.

## Shimming

This sequence sweeps the offset on the gradient to determine the optimal shimming by evaluating the spectrum amplitude and Full Width at Half Maximum (FWHM).

Parameters:
- `nPoints`: Number of points to be acquired in each acquisition window.
- `Larmor frequency offset (kHz)`: Frequency offset in kHz relative to the calibrated Larmor frequency found in `larmorFreq` in `configs/hw_config.py`.
- `Excitation flip angle (º)`: RF excitation pulse flip angle in degrees.
- `Refocusing flip angle (º)`: RF refocusing pulse flip angle in degrees.
- `RF excitation time (us)`: RF excitation pulse duration in microseconds.
- `RF refocusing time (us)`: RF refocusing pulse duration in microseconds.
- `Echo time (ms)`: Time from the excitation to the echo in milliseconds.
- `Repetition time (ms)`: Time between excitations in milliseconds.
- `Acquisition time (ms)`: Duration of the acquisition window.
- `Dummy pulses`: Number of dummy pulses.
- `Shimming`: Center values for the shimming sweep.
- `n Shimming steps`: Number of shimming values to sweep per channel.
- `Shimming step`: Step values for the sweep.

After running the sequence, the optimal shimming values are displayed in the console and applied to all subsequent sequences.

## RabiFlops

This sequence performs a series of excitations with varying durations to determine B1 efficiency. Each repetition includes two RF pulses and two acquisition windows. The first acquisition occurs right after the first RF pulse, following a user-defined dead time, while the second acquisition is centered at the echo time after the second RF pulse.

![RabiFlops](images/RabiFlops.png)

The sequence plots the amplitude of the spectrum from both acquisitions as a function of the first RF pulse duration. The first maximum is used to calibrate the B1 efficiency of the selected RF coil, which is then displayed in the console of the GUI.

![RabiFlopsResult](images/RabiFlopsResult.png)

Parameters:
- `nPoints`: Number of points acquired per repetition.
- `Larmor frequency offset (kHz)`: Frequency offset in kHz relative to the calibrated Larmor frequency in `larmorFreq` in `configs/hw_config.py`.
- `RF excitation amplitude (a.u.)`: Amplitude of the first RF pulse (0 to 1).
- `RF refocusing amplitude (a.u.)`: Amplitude of the second RF pulse (0 to 1).
- `RF refocusing time (us)`: Duration of the second RF pulse in microseconds. Use 0 to set it to twice the duration of the first pulse.
- `RF pulse time, start (us)`: Initial duration of the first RF pulse in microseconds.
- `RF pulse time, end (us)`: Final duration of the first RF pulse in microseconds.
- `Number of steps`: Number of pulse durations.
- `Refocusing phase (º)`: Phase of the first RF pulse in degrees.
- `Rephasing method`: 0 (1) -> second RF pulse has double the amplitude (duration) of the first RF pulse.
- `Number of scans`: Number of averages.
- `Echo time (ms)`: Echo time in milliseconds.
- `Repetition time (ms)`: Repetition time in milliseconds.
- `Acquisition time (ms)`: Duration of the acquisition window in milliseconds.
- `Dead time (us)`: Delay between the end of the first RF pulse and the first acquisition window to avoid measuring the ring-down signal from the RF coil.
- `Dummy pulses`: Number of dummy pulses to reach a steady state.
- `Shimming`: Offset applied along the three gradient axes in arbitrary units.
- `Calibration method`: FID -> Uses the acquisition after the first RF pulse to calibrate B1 efficiency. ECHO -> Uses the acquisition after the second RF pulse to calibrate B1 efficiency.

## Autotuning
This sequence runs the automatic tuning/matching of the RF coil to the frequency saved in the `larmorFreq` parameter of 
`hw_config.py`. It requires extra hardware ([RFAutoMaTE](https://github.com/mriLab-i3M/RFAutoMaTE)).

- `Frequency offset (kHz)`: frequency offset from the `larmorFreq` value. This is the target tuning frequency.
- `Series capacitor`: a binary number of five digits representing the active capacitors for series capacitance.
- `Tuning capacitor`: a binary number of five digits representing the active capacitors for tuning capacitance.
- `Matching capacitor`: a binary number of five digits representing the active capacitors for matching capacitance.
- `Test`: can be `auto`for automatic finding of the best configuration or `manual`to just run the values used in the
input.

## SWEEP

This is a specialized tool that enables users to sweep up to two parameters within a sequence.

- `Sequence`: A string representing the name of the sequence where the parameters will be swept.
- `Parameter 0 X-axis`: The key for the first parameter to be swept.
- `Start point 0`: The initial value of the first parameter.
- `End point 0`: The final value of the first parameter.
- `Log scale`: Set to 1 (or 0) to (not) apply a logarithmic scale to first parameter.
- `Number of steps 0`: The number of steps to use for sweeping first parameter.
- `Parameter 1 Y-axis`: The key for the second parameter to be swept.
- `Start point 1`: The initial value of the second parameter.
- `End point 1`: The final value of the second parameter.
- `Number of steps 1`: The number of steps to use for sweeping second parameter.

Non-imaging sequences saves a number in the `mapVals` dictionary with name `sampledPoint`. This value is shown in a map
according to the swept parameters. On the other side, sequence dedicated to imaging save `sampledCartesian` in the
`mapVals` dictionary. Sequences that do not conatain `sampledPoint` or `sequenceCartesian` parameter into the `mapVals`
dictionary do not work with SWEEP.

**Note**: Parameter keys can be retrieved from the sequence's source code via the `addParameter` method in the sequence constructor.

**Note**: To do a sweep of just one parameter, the user can select any other parameter as second parameter, then sset the number
of steps for second parameter to 1.

## FixGain

This is a specialized tool developed to adjust the gain of the RF chain.
This class inherits from `Larmor`, then it contains all the input parameters from this sequence.
In addition, it contains two additional parameters.

- `Gain (dB)`: desired gain in case the mode is set to `MANUAL`
- `Mode`: set to `MANUAL` to adjust the gain to the value given in the previous parameter or `AUTO` to automatically
adjust the RF gain.
If `AUTO` is selected, a spin echo is executed and the gain is calculated according to the echo amplitude.


## SPDS

# SPDS Sequence Documentation

## Overview
The **Single Point Double Shot (SPDS)** sequence is designed to estimate the B₀ map by acquiring data from two closely timed acquisitions (shots) with identical spatial encoding. This method captures phase differences that correlate to local field inhomogeneities, enabling the reconstruction of the B₀ map.

---

## Data Acquisition
The SPDS sequence generates two datasets:
- **`data_a`**: First shot data.
- **`data_b`**: Second shot data.

These datasets are decimated and include additional hardware-specific readout points (`addRdPoints`). The SPDS method extracts and processes the central portion of these datasets for k-space reconstruction.

---

## Analysis Workflow
The analysis of SPDS data involves the following steps:

### 1. **Preprocessing**
- **Reshape Data**: The acquired datasets are reshaped to account for hardware-specific readout points.
- **Trim Data**: The central readout points are extracted for further processing.

### 2. **k-Space Reconstruction**
- A predefined **k-space mask** determines valid k-space points.
- Data from `data_a` and `data_b` are mapped into their respective k-space arrays:
  - `k_data_a`
  - `k_data_b`

### 3. **Image Reconstruction**
- k-space data is reshaped into 3D arrays corresponding to the specified imaging dimensions.
- **Inverse FFT** is applied to generate spatial domain images:
  - `i_data_a`: Magnitude image from `data_a`.
  - `i_data_b`: Magnitude image from `data_b`.

### 4. **Generate Mask**
- A signal intensity mask is created to exclude low-intensity regions, defined as those below **1/3 of the maximum intensity** in `i_data_a`.

### 5. **Compute B₀ Map**
- The **phase difference** between `i_data_a` and `i_data_b` is calculated.
- The B₀ field is derived using:
  \[
  B_0 = \frac{\Delta \phi}{2 \pi \gamma (t_2 - t_1)}
  \]
  where:
  - \( \Delta \phi \): Phase difference between images.
  - \( \gamma \): Gyromagnetic ratio.
  - \( t_2 - t_1 \): Time difference between the two shots.
- Regions below the signal threshold are masked out.

### 6. **Fix Image Orientation**
- Spatial and k-space images are adjusted based on scanner axis orientation to align with the physical axes:
  - **Readout Direction**: \( x \), \( y \), or \( z \)
  - **Phase Encoding Direction**: \( x \), \( y \), or \( z \)
  - **Slice Direction**: \( x \), \( y \), or \( z \)

---

## Outputs
The analysis generates the following outputs:

### Spatial Domain Images
1. **Magnitude Image A**: \( |i\_data\_a| \)
2. **Magnitude Image B**: \( |i\_data\_b| \)
3. **B₀ Field Map**: Computed from the phase difference.

### k-Space Images
4. **k-Space Magnitude A**: \( |k\_data\_a| \)
5. **k-Space Magnitude B**: \( |k\_data\_b| \)

### Visualization
The results are prepared for plotting using structured dictionaries, including:
- **Image Widget**: Displays spatial or k-space data.
- **Labels**: Annotates axes with physical directions (readout, phase, slice).
- **Titles**: Identifies the data type (e.g., "k-space A").

---

## Code Integration
To analyze SPDS data:
```python
analysis_results = sequenceAnalysis(mode='Standalone')
```

### Key Attributes
- **mode**: Defines the execution context.
  - `Standalone`: Plots results automatically.

---

## Notes
- The k-space mask and orientation settings must be configured before running the sequence.
- This sequence is optimized for low-field MRI systems but can be adapted for other applications.

---

## Example Visualization
| Plot Type            | Description                       |
|----------------------|-----------------------------------|
| **Spatial Magnitude A** | Reconstructed magnitude image from `data_a`. |
| **Spatial Magnitude B** | Reconstructed magnitude image from `data_b`. |
| **B₀ Map**            | Field map based on phase differences. |
| **k-Space A**         | Magnitude k-space data for `data_a`. |
| **k-Space B**         | Magnitude k-space data for `data_b`. |

The outputs can be visualized in a grid-like layout for easy comparison and analysis.