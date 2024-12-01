# Sequences
This section shows a description of the different input parameters for sequences available in MaRGE.

## Index

### [SPDS](https://github.com/josalggui/MaRGE/wiki/SPDS)
### [Larmor](https://github.com/josalggui/MaRGE/wiki/Larmor)
### [RARE](https://github.com/josalggui/MaRGE/wiki/RARE)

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
