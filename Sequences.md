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
