# Sequences
This section shows a description of the different input parameters for sequences available in MaRGE.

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
* `nPoints[rd,ph,sl]`: matrix size along readout, phase and slice directions.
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

## RabiFlops
This sequence runs a set of excitations with different durations to get the B1 efficiency.
Each repetition has two RF pulses and two acquisition windows.
The first acquisition is right after the first RF pulse, after a dead time defined by the user.
the second acquisition is after the second RF pulse, centered in the echo time.

![RabiFlops](images/RabiFlops.png)

The sequence will plot the amplitude of the spectrum of both acquisition as a function of first RF pulse duration.
The first maximum is used to calibrate the B1 efficiency of the selected RF coil in the session window.
The efficiency will be shown in the console of the GUI.

![RabiFlopsResult](images/RabiFlopsResult.png)

* `nPoints`: number of points acquired per repetition.
* `Larmor frequency offset (kHz)`: frequency offset in kHz respect to the calibrated larmor frequency, contained in `larmorFreq` in `configs/hw_config.py`
* `RF excitation amplitude (a.u.)`: amplitude of the first RF pulse from 0 to 1.
* `RF refocusing amplitude (a.u.)`: amplitude of the second RF pulse from 0 to 1.
* `RF refocusing time (us)`: time of the second RF pulse in microseconds. Use 0 to use twice the duration of the first pulse.
* `RF pulse time, start (us)`: first RF pulse duration in microseconds, first value.
* `RF pulse time, end (us)`: first RF pulse duration in microseconds, last value.
* `Number of steps`: number of pulse durations.
* `Refocusing phase (º)`: phase of the first RF pulse in degrees.
* `Rephasing method`: 0 (1) -> second RF pulse has double amplitude (duration) than first RF pulse.
* `Number of scans`: number of averages
* `Echo time (ms)`: echo time in ms.
* `Repetition time (ms)`: repetition time in ms.
* `Acquisition time (ms)`: acquisition windows in ms.
* `Dead time (us)`: time delay between the end of the first RF pulse and the first acquisition window.
Used to avoid measurement of the ring-down signal from the RF coil.
* `Dummy pulses`: number of dummy pulses to get the steady state.
* `Shimming`: offset applied along the three gradient axes in arbitrary units.
* `Calibration method`: FID -> use the acquisition after the first RF pulse to calibrate the B1 efficiency
ECHO -> use the acquiscition after the second RF pulse to calibrate the B1 efficiency.
