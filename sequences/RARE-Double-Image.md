# RARE Double Image Documentation

This sequence runs a RARE protocol to get two different images corresponding to odd and even echoes.

## Parameters

- **Sequence name**: Name of the sequence. Default is `RareDoubleImage`.  
- **To MaRGE**: Set to `True` to send the acquired data to MaRGE.  
- **Number of scans**: The number of scans to average for improving image quality. More scans lead to a higher SNR.  
- **Larmor frequency offset (kHz)**: Frequency offset in kHz from the calibrated Larmor frequency (stored in `configs/hw_config.py`).  
- **Excitation flip angle (º)**: The flip angle for the excitation pulse.  
- **Refocusing flip angle (º)**: The flip angle for the refocusing pulse.  
- **RF excitation time (µs)**: Duration of the excitation RF pulse in microseconds.  
- **RF refocusing time (µs)**: Duration of the refocusing RF pulse in microseconds.  
- **Echo spacing (ms)**: Time between echoes in milliseconds.  
- **Pre-excitation time (ms)**: Time between a 90º pulse and the excitation pulse in milliseconds. Set to 0 to skip this RF pulse.  
- **Inversion time (ms)**: Time between the 180º pulse and the excitation pulse in milliseconds. Set to 0 to skip this RF pulse.  
- **Repetition time (ms)**: Time between excitations in milliseconds.  
- **FOV[x, y, z] (cm)**: Defines the field of view along the x, y, and z axes of the scanner in centimeters.  
- **dFOV[x, y, z] (mm)**: Displacement of the field of view from the center of the previously selected image in millimeters.  
- **nPoints[rd, ph, sl]**: Matrix size along readout (rd), phase (ph), and slice (sl) directions.  
- **Echo train length**: The number of echoes acquired per repetition.  
- **Acquisition time (ms)**: The total acquisition window duration in milliseconds.  
- **Axes [rd, ph, sl]**: Defines the axis for readout, phase, and slice directions. For example, `[2, 1, 0]` means z is for readout, y for phase, and x for slice.  
- **Sweep mode**: Select phase acquisition order:
  - `0` -> From -kmax to kmax  
  - `1` -> From 0 to kmax  
  - `2` -> From kmax to 0  
- **Rd gradient time (ms)**: Duration of the readout gradient in milliseconds. Recommended to be slightly longer than the acquisition time.  
- **Rd dephasing time (ms)**: Duration of the dephasing readout gradient in milliseconds.  
- **Ph gradient time (ms)**: Duration of phase and slice gradient pulses for de-phasing and re-phasing.  
- **Rd preemphasis**: Factor by which the de-phasing readout gradient is multiplied to center the echoes.  
- **RF phase (º)**: The phase of the excitation RF pulse in degrees.  
- **Dummy pulses**: The number of dummy pulses used to reach a steady state.  
- **Noise acquisitions**: Number of noise acquisitions for system calibration.  
- **Shimming**: Offset applied to the three gradient axes for field uniformity correction.  
- **Partial Fourier fraction**: A fraction between 0.5 and 1 to select the portion of slices to acquire.  
- **Unlock image orientation**: Set to `1` to show images in their raw orientation or `0` for the standard scanner orientation.  
- **Full plot**: Set to `True` to plot odd and even images separately.  
- **Filling method**: Select the reconstruction filling method:
  - `ZP`: Zero Padding  
  - `POCS`: Projection Onto Convex Sets  
- **Input echoes to Tyger**: Specify which echoes to send for Tyger denoising (`odd`, `even`, or `all`).  
- **Tyger denoising**: Enable Tyger-specific denoising (SNRAware). (`0`: Disabled, `1`: Enabled)  
- **Distortion correction**: Enable distortion correction using a B0 map acquired with SPDS. (`0`: Disabled, `1`: Enabled)  
- **Reconstruction type**: Type of reconstruction to perform (`cp` or `artpk`).  
- **Bo Fit file**: Path to the Bo Fit file inside the `[b0_maps]` folder.  
- **Rd direction**: Set the readout direction to positive (`1`) or negative (`-1`).  
- **Oversampling factor**: Factor applied during readout to oversample the signal.  
- **Decimation factor**: Factor applied to decimate acquired data.  
- **Add RD points**: Number of additional readout points to avoid CIC and FIR filter artifacts.  

### Notes
1. ETL must be and even number.
2. The number of phases over the ETL must be an even number.
  
## Outputs
The analysis generates the following outputs:

### Top row: Odd echoes
1. **Magnitude**
2. **Phase**
3. **k-Space**

### Bottom row: Even echoes
1. **Magnitude**
2. **Phase**
3. **k-Space**

## Raw Data
- **acqTime**: Acquisition time (ms)
- **addRdPoints**: Initial rd points to avoid artifact at the beginning of rd
- **angle**: Rotation angle (º)            
- **axesEnable**: Axes enable. Use 0 for directions with matrix size 1, use 1 otherwise
- **axesOrientation**: Axes[rd,ph,sl]
- **bw_MHz**: Acquisition bandwidth (MHz)
- **data_decimated**: numpy array with dimensions nScans * nSlices * nPhases * nReadouts.
- **data_dummy**: Data from data_decimated acquired along one echo train after first dummy pulse.
- **data_full_even_echoes**: Data corresponding to even echoes.
- **data_full_odd_echoes**: Data corresponding to odd echoes.
- **data_noise**: Data from data_decimated corresponding to noise measurement.
- **data_over**: Full data array comming fom red pitaya before decimation.
- **data_signal**: Data from data_decimated corresponding to k-space
- **dfov**: Position of the gradient isocenter (mm), dFOV[x,y,z]
- **dummyPulses**: Number of dummy pulses.
- **echoSpacing**: Echo spacing (ms)
- **etl**: Echo train length                       
- **fileName**: File name (.mat).
- **fov**: Field of View [x,y,z] (cm)
- **freqOffset**: Larmor frequency offset (kHz)
- **grad_rise_time**: Gradient Rise Time (s)
- **image3D_even_echoes**: Image acquired from even echoes.
- **image3D_odd_echoes**: Image acquired from odd echoes.
- **inversionTime**: Inversion time (ms)
- **kSpace3D_even_echoes**: numpy array with the acquired k-space from even echoes.
- **kSpace3D_odd_echoes**: numpy array with the acquired k-space from odd echoes.
- **larmorFreq**: Larmor frequency (MHz)
- **n_batches**: Number of executed batches for the sequence.
- **n_readouts**: Number of acquired points for each batch.
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes aquired in slice direction
- **partialAcquisition**: While doing partial acquisition, this is the number of extra slices acquired next to half nSlices / 2
- **ph_grad_amplitude**: Máximum applied gradient along phase direction in T/m
- **ph_gradients**: List of applied phase gradient along the sequence in T/m
- **phGradTime**: Ph gradient time (ms)
- **preExTime**: Preexitation time (ms)
- **rd_deph_amplitude**: Amplitude of the dephasing gradient applied along readout direction in T/m
- **rd_grad_amplitude**: Amplitude of the readout gradient in T/m
- **rd_deph_time**: Rd dephasing time (ms)                  
- **rd_grad_time**: Rd gradient time (ms)                 
- **rdPreemphasis**: Rd preemphasis
- **repetitionTime**: Repetition time (ms)
- **resolution**: Nominal pixel size along readout, phase and slice direction
- **rf_ex_amp**: Amplitude of the excitation rf pulse in a.u. of red pitaya.
- **rf_re_amp**: Amplitude of the rf refocusing pulse in a.u. of red pitaya.
- **rfExFA**: Excitation flip angle (º)
- **rfExTime**: RF excitation time (us)
- **rfReFA**: Refocusing flip angle (º)
- **rfReTime**: RF refocusing time (us)
- **rotationAxis**: Axis where the rotation happens for image angulation.
- **sampled_even**: numpy array with four columns for [k_readout, k_phase, k_slices, data] (1/m, 1/m, 1/m, mV) corresponding to even echoes.
- **sampled_odd**: numpy array with four columns for [k_readout, k_phase, k_slices, data] (1/m, 1/m, 1/m, mV) corresponding to odd echoes.
- **sampling_period_us**: sampling period (us).
- **sampling_time_s**: sampling time (s) pero acquisition window.
- **shimming**: Shimming values used along the sequence to homogenize magnetic field, val=[0.0, 0.0, 0.0]
- **seqName**: Sequence name. In this case: *RARE* which stands for Rapid Acquisition with Relaxation Enhancement.                
- **sl_grad_amplitude**: Máximum applied gradient along slice direction in T/m
- **sl_gradients**: List of applied slice gradient along the sequence in T/m           
- **sweepMode**: Sweep mode, 0: sweep from -kmax to kmax. 1: sweep from 0 to kmax. 2: sweep from kmax to 0, val=1
- **sweepOrder**: Array with the index representing the order of acquired phase lines.
