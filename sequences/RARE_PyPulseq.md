# MRI Sequence Documentation: 3D Imaging with RARE

## Overview
This sequence is designed to acquire 3D images using the Rapid Acquisition with Relaxation Enhancement (RARE) technique.
The sequence involves multiple echo trains.
The acquisition process includes noise measurement before each excitation to ensure optimal signal-to-noise ratio (SNR). 

![RARE](../images/RARE_1.png)

## Sequence Description

The sequence generates 3D images by acquiring data in the k-space for all three spatial dimensions (x, y, z).
The scan is repeated multiple times and averaged to improve image quality.
The acquisition involves both a pre-excitation and inversion recovery pulse, with refocusing pulses interleaved in each repetition.

### Key Components of the Sequence:
1. **Noise Measurement**: A noise measurement is performed before each excitation to estimate the baseline noise level.
2**Matrix Size**: The matrix size must be even for all directions (readout, phase, slice).
3**Rotation and Axis Configuration**: The sequence provides flexibility in selecting the rotation axis and defining the direction of readout, phase, and slice axes (TODO).

### Sequence Steps:
1. **Excitation and Refocusing**: Each scan starts with an excitation RF pulse, followed by one or more refocusing pulses to generate echoes.
The angle of excitation and refocusing pulses can be adjusted to optimize image contrast.
2. **Echo Train Acquisition**: The sequence acquires multiple echoes per repetition, and the length of the echo train is user-configurable.
3. **Phase Encoding and Readout**: The sequence uses phase encoding for spatial localization in the phase direction,
while the readout gradient determines the k-space sampling along the readout direction.

## Parameters

The following parameters control the behavior of the MRI sequence. Adjusting these settings affects the quality and speed of the imaging process.

- **Sequence name**: Name of the sequence. Default is `RAREInfo`.  
- **To MaRGE**: Set to `True` to send the acquired data to MaRGE.  
- **PyPulseq**: Set to `True` to generate the sequence using PyPulseq.  
- **Number of scans**: The number of scans to average for improving image quality. More scans lead to a higher SNR.  
- **Larmor frequency offset (kHz)**: Frequency offset in kHz from the calibrated Larmor frequency (stored in `configs/hw_config.py`).  
- **Excitation flip angle (º)**: The flip angle for the excitation pulse.  
- **Refocusing flip angle (º)**: The flip angle for the refocusing pulse.  
- **RF excitation time (us)**: Duration of the excitation RF pulse in microseconds.  
- **RF refocusing time (us)**: Duration of the refocusing RF pulse in microseconds.  
- **Echo spacing (ms)**: Time between echoes in milliseconds.  
- **Echoes mode**: Select which echoes to acquire (`All`, `Odd`, `Even`).  
- **Pre-excitation time (ms)**: Time between a 90º pulse and the excitation pulse in milliseconds. Set to 0 to skip this RF pulse.  
- **Inversion time (ms)**: Time between the 180º pulse and the excitation pulse in milliseconds. Set to 0 to skip this RF pulse.  
- **Repetition time (ms)**: Time between excitations in milliseconds.  
- **FOV[x, y, z] (cm)**: Defines the field of view along the x, y, and z axes of the scanner in centimeters.  
- **dFOV[x, y, z] (mm)**: Displacement of the field of view from the center of the previously selected image in millimeters.  
- **nPoints[rd, ph, sl]**: Matrix size along readout (rd), phase (ph), and slice (sl) directions. These must be even numbers.  
- **Echo train length**: The number of echoes acquired per repetition.  
- **Acquisition time (ms)**: The total acquisition window duration in milliseconds.  
- **Axes [rd, ph, sl]**: Defines the axis for readout, phase, and slice directions. For example, `[2, 1, 0]` means z is for readout, y for phase, and x for slice.  
- **Axes enable**: Enable flags for each axis. Use `0` for dimensions with size 1, and `1` otherwise.  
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
- **Echo time shift (µs)**: A shift of the acquisition window relative to the spin echo time in microseconds.  
- **Unlock image orientation**: Set to `1` to show images in their raw orientation or `0` for the standard scanner orientation.  
- **Full plot**: Set to `True` to plot odd and even images separately.  
- **Filling method**: Select reconstruction filling method (`ZP`: Zero Padding, `POCS`: Projection Onto Convex Sets).  
- **Tyger reconstruction**: Enable Tyger reconstruction (`0`: Disabled, `1`: Enabled).  
- **Tyger denoising**: Enable Tyger denoising (`0`: Disabled, `1`: Enabled).  
- **Reconstruction type**: Type of reconstruction to perform (`cp` or `artpk`).  
- **Bo Fit file**: Path to the Bo Fit file inside the `[b0_maps]` folder.  
- **Rd direction**: Set the readout direction to positive (`1`) or negative (`-1`).  
- **Oversampling factor**: Factor applied during readout to oversample the signal.  
- **Decimation factor**: Factor applied to decimate acquired data.  
- **Add RD points**: Number of additional readout points to avoid CIC and FIR filter artifacts.  


### Important Notes:
- **nPoints** must always be even numbers for consistency in the Fourier transform process.
- The **echo train length (etl)** should be chosen such that the number of phases divided by etl is an even number.
- An exception occurs when the etl equals the number of phases.
- A schematic of the **sweep modes** along the phase direction can be seen in the image above.

## SequenceRun and SequenceAnalysis

### sequenceRun:
The `sequenceRun` function is responsible for executing the MRI sequence.
The function controls the flow of data collection, managing the timing and
synchronization of RF pulses, gradients, and acquisitions. The run is repeated based on the user-defined number of
scans and other parameters like repetition time and echo train length.

### sequenceAnalysis

Once the data is acquired, `sequenceAnalysis` processes the raw data. The primary steps in the analysis include:

1. **Fourier Transform**: The k-space data is transformed into the image domain via a Fourier transform.  

2. **Reconstruction**: After the FFT, the image is reconstructed. If Tyger reconstruction is applied, additional processing steps such as distortion correction, filtering, or denoising are performed automatically. This ensures that the final image has improved quality and reduced artifacts.  

3. **Post-processing**: Optional steps may include intensity normalization, cropping, or generating plots for visualization, depending on the selected sequence parameters and Standalone mode settings.


## Output and Results

The final output consists of 3D images that represent the scanned object. These images are saved in standard formats
like DICOM, which include detailed metadata such as slice thickness, field of view, and other scanning parameters.
Additionally, intermediate data like k-space matrices and reconstruction logs may be stored for further analysis.

## Raw Data
- **acqTime**: Acquisition time (ms)
- **addRdPoints**: Initial rd points to avoid artifact at the beginning of rd
- **angle**: Rotation angle (º)            
- **axesEnable**: Axes enable. Use 0 for directions with matrix size 1, use 1 otherwise
- **axesOrientation**: Axes[rd,ph,sl]
- **bw**: Acquisition bandwidth (MHz)
- **dataFull**: numpy array with dimensions [nScans, nSlices * partialFourierFraction, nPhases, nReadouts]. It contains acquired data.
- **dfov**: Position of the gradient isocenter (mm), dFOV[x,y,z]
- **dummyData**: Datas acquired along one echo train after first dummy pulse [number of batches, number of acquired points]
- **dummyPulses**: Number of dummy pulses.
- **echo_shift**: Echo time shift (us), Shift the gradient echo time respect to the spin echo time
- **echoSpacing**: Echo spacing (ms)
- **etl**: Echo train length                       
- **fileName**: File name (.mat).
- **fov**: Field of View [x,y,z] (cm)
- **freqCal**: Calibrate frequency, 0 or 1 (useless, to be deleted)
- **freqOffset**: Larmor frequency offset (kHz)
- **gradRiseTime**: Gradient Rise Time (s)
- **gradSteps**: Gradient steps 
- **image3D**: numpy array with the resulting image with dimensions [nSlices, nPhases, nReadouts]
- **inversionTime**: Inversion time (ms)
- **kMax**: Maximum value of acquired k coordinate [kMax_readout, kMax_phase, kMax_slice] (1/m)
- **kSpace3D**: numpy array with the acquired k-space with dimensions [nSlices, nPhases, nReadouts]
- **larmorFreq**: Larmor frequency (MHz)
- **noiseData**: noise measurement obtained before the first acquisition, saved without decimation. The number of elements is nReadouts * nScans * nBatches * oversampling
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans
- **overData**: All measurements except noise and dummpy pulses measurements prior to decimation. It contains the added readout points before and after the desired acquisition window (config/hw_config.addRdPoints)
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes acquired in slice direction
- **partialAcquisition**: While doing partial acquisition, this is the number of extra slices acquired next to half nSlices / 2
- **phGradAmplitude**: Máximum applied gradient along phase direction in T/m
- **phGradTime**: Ph gradient time (ms)
- **phGradients**: List of applied phase gradient along the sequence in T/m
- **preExTime**: Pre-excitation time (ms)
- **randFactor**: Random amplitude to add to the phase gradients (0e-3)
- **rdDephAmplitude**: Amplitude of the de-phasing gradient applied along readout direction in T/m
- **rdDephTime**: Rd de-phasing time (ms)                  
- **rdGradAmplitude**: Amplitude of the readout gradient in T/m
- **rdGradTime**: Rd gradient time (ms)                 
- **rdPreemphasis**: Rd pre-emphasis
- **repetitionTime**: Repetition time (ms)
- **resolution**: Nominal pixel size along readout, phase and slice direction
- **rfExAmp**: Amplitude of the excitation rf pulse in a.u. of red pitaya.
- **rfExFA**: Excitation flip angle (º)
- **rfExTime**: RF excitation time (us)
- **rfReAmp**: Amplitude of the rf refocusing pulse in a.u. of red pitaya.
- **rfReFA**: Refocusing flip angle (º)
- **rfReTime**: RF refocusing time (us)
- **sampled** numpy array with four columns for [k_readout, k_phase, k_slices, data] (1/m, 1/m, 1/m, mV).
- **sampledCartesian**: numpy array with four columns resampled to cartesian grid.
- **scanTime**: Approximate value of the total sequence scan time in seconds.
- **seqName**: Sequence name. In this case: *RARE* which stands for Rapid Acquisition with Relaxation Enhancement.                
- **shimming**: Shimming values used along the sequence to homogenize magnetic field, val=[0.0, 0.0, 0.0]
- **slGradAmplitude**: Máximum applied gradient along slice direction in T/m
- **slGradients**: List of applied slice gradient along the sequence in T/m           
- **sweepMode**: Sweep mode, 0: sweep from -kmax to kmax. 1: sweep from 0 to kmax. 2: sweep from kmax to 0, val=1
- **sweepOrder**: Array with the index representing the order of acquired phase lines.
