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
2. **Matrix Size**: The matrix size must be even for all directions (readout, phase, slice).

### Sequence Steps:
1. **Excitation and Refocusing**: Each scan starts with an excitation RF pulse, followed by one or more refocusing pulses to generate echoes.
The angle of excitation and refocusing pulses can be adjusted to optimize image contrast.
2. **Echo Train Acquisition**: The sequence acquires multiple echoes per repetition, and the length of the echo train is user-configurable.
3. **Phase Encoding and Readout**: The sequence uses phase encoding for spatial localization in the phase direction,
while the readout gradient determines the k-space sampling along the readout direction.

## Input Parameters

The following parameters are defined by the user before running the **3D RARE (Rapid Acquisition with Relaxation Enhancement)** sequence. They control RF pulses, timing, k-space traversal, geometry, and reconstruction options.

- **Number of scans (`nScans`)**: Number of signal averages.  
  - example: `1`

- **Larmor frequency offset (`freqOffset`, kHz)**: Frequency offset applied to the RF carrier relative to the system Larmor frequency.  
  - example: `0.0`

- **Excitation flip angle (`rfExFA`, º)**: Flip angle of the excitation RF pulse.  
  - example: `90`

- **Refocusing flip angle (`rfReFA`, º)**: Flip angle of the refocusing RF pulses.  
  - example: `180`

- **RF excitation time (`rfExTime`, µs)**: Duration of the excitation RF pulse.  
  - example: `50.0`

- **RF refocusing time (`rfReTime`, µs)**: Duration of the refocusing RF pulses.  
  - example: `100.0`

- **Echo spacing (`echoSpacing`, ms)**: Time between consecutive echoes in the echo train.  
  - example: `10.0`

- **Repetition time (`repetitionTime`, ms)**: Time between consecutive repetitions.
  - example: `300.0`

- **Pre-excitation time (`preExTime`, ms)**. Delay before excitation to apply an optional preparation pulse. Use `0` to omit the preparation pulse.
  - example: `0.0`

- **Inversion time (`inversionTime`, ms)**: Time between inversion and excitation pulses. Use `0` to omit the inversion pulse.  
  - example: `0.0`

- **Echo train length (`etl`)**: Number of echoes acquired per excitation.  
  - example: `4`

- **Echo mode (`echoMode`)**: Echoes used for k-space filling. Options: `'All'`, `'Odd'`, `'Even'`  
  - example: `"All"`

- **Sweep mode (`sweepMode`)**: Phase-encoding traversal order.  
  - `0`: from −kmax to +kmax  
  - `1`: from 0 to +kmax  
  - `2`: from +kmax to 0  
  - example: `1`

- **Partial Fourier fraction (`parFourierFraction`)**: Fraction of k-space acquired along the slice direction.  
  - example: `0.7`

- **Acquisition time (`acqTime`, ms)**: Readout duration for each echo.  
  - example: `4.0`

- **Matrix size (`nPoints`)**: Number of points in readout, phase, and slice directions. It must be even numbers.
  - example: `[40, 40, 10]`

- **Field of view (`fov`, cm)**. Spatial field of view in `x`, `y`, and `z` directions.
  - example: `[12.0, 12.0, 12.0]`

- **FOV offset (`dfov`, mm)**: Displacement of the fov along `x`, `y`, and `z` directions.
  - example: `[0.0, 0.0, 0.0]`

- **Axes orientation (`axesOrientation`)**: Mapping of readout, phase, and slice axes.  
  - `0 = x`
  - `1 = y`
  - `2 = z`  
  - example: `[2, 1, 0]` indicates readout along `z`, phase along `y`, and slice along `x`

- **Readout gradient time (`rdGradTime`, ms)**: Duration of the readout gradient plateau.
  - example: `5.0`

- **Readout dephasing time (`rdDephTime`, ms)**: Duration of the readout dephasing gradient.  
  - example: `1.0`

- **Phase gradient time (`phGradTime`, ms)**: Duration of phase and slice gradient lobes.  
  - example: `1.0`

- **Readout direction (`rd_direction`)**: Direction of readout gradient polarity.  
  - `1`: positive  
  - `-1`: negative  
  - example: `1`

- **Dummy pulses (`dummyPulses`)**: Number of dummy excitations before data acquisition.  
  - example: `1`

- **Noise acquisitions (`nNoise`)**: Number of noise-only ADC acquisitions.
  - example: `1`

- **Shimming (`shimming`)**: Shim offsets applied to gradient axes along `x`, `y`, and `z` in arbitrary units.
  - example: `[0.0, 0.0, 0.0]`

- **Oversampling factor (`oversampling_factor`)**: Oversampling applied during readout.  
  - example: `6`

- **Decimation factor (`decimation_factor`)**: Decimation applied after acquisition.  
  - example: `3`

- **Additional readout points (`add_rd_points`)**: Extra points added to avoid CIC and FIR filter artifacts.  
  - example: `10`

- **Unlock image orientation (`unlock_orientation`)**: Controls image orientation in reconstruction.  
  - `0`: standard orientation  
  - `1`: raw orientation  
  - example: `0`

- **Filling method (`k_fill`)**: Method used to fill missing k-space lines.  
  - `'ZP'`: Zero Padding
  - `'POCS'`: Projection Onto Convect Sets  
  - example: `"ZP"`

- **Tyger reconstruction (`tyger_recon`)**: Enable Tyger-based reconstruction.  
  - `0`: disabled  
  - `1`: enabled  
  - example: `0`

- **Tyger denoising (`tyger_denoising`)**: Enable SNR-aware denoising.  
  - `0`: disabled  
  - `1`: enabled  
  - example: `0`

- **Reconstruction type (`recon_type`)**: Tyger reconstruction algorithm.  
  Options: `'cp'`, `'artpk'`  
  - example: `"cp"`

- **B₀ fit file (`boFit_file`)**: B₀ field map used for Tyger reconstruction. It must be acquired with `SPDS`. 
  - example: `"boFit_default.txt"`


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
- **seqName**: Sequence name
- **dfov**: Displacement of the fov
- **fov**: Field of View [x,y,z] (cm)
- **pypulseq**: Boolean parameter
- **toMaRGE**: Boolean parameter
- **nScans**: Number of scans
- **freqOffset**: Larmor frequency offset (kHz)
- **rfExFA**: Excitation flip angle (º)
- **rfReFA**: Refocusing flip angle (º)
- **rfExTime**: RF excitation time (us)
- **rfReTime**: RF refocusing time (us)
- **echoSpacing**: Echo spacing (ms)
- **echoMode**: Echoes used for k-space filling. Options: `'All'`, `'Odd'`, `'Even'`
- **preExTime**: Pre-excitation time (ms)
- **inversionTime**: Inversion time (ms)
- **repetitionTime**: Repetition time (ms)
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **etl**: Echo train length
- **acqTime**: Acquisition time (ms)
- **axesOrientation**: Axes[rd,ph,sl]
- **axes_enable**: Axes enable. Use 0 for directions with matrix size 1, use 1 otherwise
- **sweepMode**: Sweep mode, 0: sweep from -kmax to kmax. 1: sweep from 0 to kmax. 2: sweep from kmax to 0, val=1
- **rdGradTime**: Rd gradient time (ms)                 
- **rdDephTime**: Rd de-phasing time (ms)                  
- **phGradTime**: Ph gradient time (ms)
- **rdPreemphasis**: Rd pre-emphasis
- **rfPhase**: Phase of the 
- **dummyPulses**: Number of dummy pulses.
- **nNoise**: Number of noise readouts acquired in the first batch.
- **shimming**: Shimming values used along the sequence to homogenize magnetic field, val=[0.0, 0.0, 0.0]
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes acquired in slice direction
- **echo_shift**: Echo time shift (us), Shift the gradient echo time respect to the spin echo time 
- **unlock_orientation**: `0` or `1` that indicates how to display image. 0: Native `xyz` display; 1: radiological convention.
- **full_plot**: Show the image withing the fov determined by the decimation and oversamplnig factors.
- **k_fill**: Parameter indicating how the missing k-space is filled.
- **tyger_recon**: Boolean parameter indicating if reconstruction is done through Tyger.
- **tyger_denoising**: Boolean parameter indicating if denoising is done through Tyger TEP.
- **recon_type**: Indicates the type of reconstruction run in Tyger
- **boFit_file**: Path indicating where the b0 map is located.
- **rd_direction**: Polarity of the gradient readout.
- **oversampling_factor**: Oversampling factor used during readout.
- **decimation_factor**: Decimation factor used during decimation.
- **add_rd_points**: Additional readout points in each acquisition windows.
- **input_keys**: keys indicating the input fileds.
- **input_strings**: list of input strings.
- **rf_ex_amp**: Amplitude of the excitation rf pulse in a.u. of red pitaya.
- **rf_re_amp**: Amplitude of the rf refocusing pulse in a.u. of red pitaya.
- **resolution**: Nominal pixel size along readout, phase and slice direction
- **grad_rise_time**: Gradient Rise Time (s)
- **larmorFreq**: Larmor frequency (MHz)
- **partialAcquisition**: While doing partial acquisition, this is the number of extra slices acquired next to half nSlices / 2
- **rd_grad_amplitude**: Amplitude of the readout gradient in T/m
- **ph_grad_amplitude**: Máximum applied gradient along phase direction in T/m
- **sl_grad_amplitude**: Máximum applied gradient along slice direction in T/m
- **rd_deph_amplitude**: Amplitude of the de-phasing gradient applied along readout direction in T/m
- **sweepOrder**: Array with the index representing the order of acquired phase lines.
- **ph_gradients**: List of applied phase gradient along the sequence in T/m
- **sl_gradients**: List of applied slice gradient along the sequence in T/m           
- **bw_MHz**: Acquisition bandwidth (MHz)
- **sampling_period_us**: Sampling period (us)
- **sampling_time_s**: Sampling time (s)
- **n_readouts**: list containing the number of readout windows for each batch.
- **n_batches**: number of batches.
- **data_over**: oversampled data as acquired from the red pitaya according to the decimation factor.
- **data_decimated**: decimated data according to the decimation factor.
- **data_noise**: noise acquisitions.
- **data_dummy**: Datas acquired along one echo train after first dummy pulse.
- **data_signal**: data acquired withing the pulse sequence. without noise or dummy acquisitions with dimension
- **data_full**: numpy array with dimensions [nScans, nSlices * partialFourierFraction, nPhases, nReadouts]. It contains acquired data properly reorganized.
- **kSpace3D**: numpy array with the acquired k-space with dimensions [nSlices, nPhases, nReadouts]
- **image3D**: numpy array with the resulting image with dimensions [nSlices, nPhases, nReadouts]
- **kMax_1/m**: numpy array with the maximum k value for readout, phase and slice.
- **sampled** numpy array with four columns for [k_readout, k_phase, k_slices, data] (1/m, 1/m, 1/m, mV).
- **sampledCartesian**: numpy array with four columns resampled to cartesian grid.
- **fileName**: File name (.mat).