### Sequences
A detailed explanation of the raw data stored for each sequence, including the respective variables and their initial values, can be found here.

#### RARE
- **acqTime**: Acquisition time (ms)
- **addRdPoints**: Initial rd points to avoid artifact at the begining of rd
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
- **kMax**: Maximum value of aquired k coordinate [kMax_readout, kMax_phase, kMax_slice] (1/m)
- **kSpace3D**: numpy array with the aquired k-space with dimensions [nSlices, nPhases, nReadouts]
- **larmorFreq**: Larmor frequency (MHz)
- **noiseData**: noise measurement obtained before the first acquisition, saved without decimation. The number of elements is nReadouts * nScans * nBatches * oversampling
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans
- **overData**: All measurements except noise and dummpy pulses measurements prior to decimation. It contains the added readout points before and after the desired acquisition window (config/hw_config.addRdPoints)
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes aquired in slice direction
- **partialAcquisition**: While doing partial acquisition, this is the number of extra slices acquired next to half nSlices / 2
- **phGradAmplitude**: Máximum applied gradient along phase direction in T/m
- **phGradTime**: Ph gradient time (ms)
- **phGradients**: List of applied phase gradient along the sequence in T/m
- **preExTime**: Preexitation time (ms)
- **randFactor**: Random amplitude to add to the phase gradients (0e-3)
- **rdDephAmplitude**: Amplitude of the dephasing gradient applied along readout direction in T/m
- **rdDephTime**: Rd dephasing time (ms)                  
- **rdGradAmplitude**: Amplitude of the readout gradient in T/m
- **rdGradTime**: Rd gradient time (ms)                 
- **rdPreemphasis**: Rd preemphasis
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

#### LARMOR
This sequence runs a single spin echo to find larmor.
- **acqTime**: Acquisition time (s)
- **bw**: Bandwidth (Hz), nPoints / acqTime
- **bw_true**: bw * 1e6
- **data**:
- **data_full**:
- **dataOver**:
- **dF**: Frequency resolution (Hz)
- **echoTime**: 2 * acqTime
- **fileName**: File name (.mat).         
- **larmorFreq**: Larmor frequency (Hz)
- **name_string**:
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans 
- **repetitionTime**: Repetition time (s)
- **rfExFA**: Excitation flip angle (º)
- **rfExTime**: RF excitation time (s)
- **rfReFA**: Refocusing flip angle (º)
- **rfReTime**: RF refocusing time (s)
- **sampledPoint**:        
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *Larmor*
- **shimming**: Shimming
- **signalVStime**: [tVector, signal]
- **spectrum**: [fVector, spectrum]


#### SHIMMING
This sequence sweep the shimming in the three axis.
- **acqTime**: Acquisition time (s)
- **amplitudeVSshimming**:  
- **bw**:  Bandwidth (Hz), nPoints/acqTime
- **data**:
- **dShimming**: Shiming step
- **dummyPulses**: Dummy pulses
- **echoTime**: Echo time (s)           
- **fileName**: File name (.mat)                 
- **freqOffset**: Larmor frequency offset (Hz)
- **name_string**:            
- **nPoints**: Number of points, val=60              
- **nShimming**: n Shimming steps, val=10            
- **repetitionTime**: Repetition time (s)          
- **rfExFA**: Excitation flip angle (º)'            
- **rfExTime**: RF excitation time (s)              
- **rfReFA**: Refocusing flip angle (º)'           
- **rfReTime**: RF refocusing time (s)'                
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *Shimming*
- **shimming0**: Shimming
- **sxVector**:
- **syVector**:            
- **szVector**:


#### NOISE
- **bw**: Acquisition bandwidth (Hz)
- **dataOver**:
- **fileName**: File name (.mat)
- **freqOffset**: RF frequency offset (Hz)
- **name_string**:
- **nPoints**: Number of points
- **rxChannel**: Rx channel
- **sampledPoint**: for sweep method: noiserms=np.std(self.dataTime[1]), where self.dataTime = [tVector, data]
- **seqName**: Sequence name. In this case: *Noise*


#### RABI FLOPS
Rabi Flops with different methods.
Set RF refocusing amplitude to 0.0 to get single excitation behavior
Set RF refocusing time to 0.0 to auto set the RF refocusing time:
- If Rephasing method = 0, refocusing amplitude is twice the excitation amplitude
- If Rephasing method = 1, refocusing time is twice the excitation time

- **acqTime**: Acquisition time (s)
- **bw**: nPoints / acqTime * hw.oversamplingFactor (MHz), where is defined in hw_config as oversamplingFactor = 6
- **cal_method**: Calibration method, val='FID'. It can be either FID or ECHO.
- **dataEcho**: dataFull[:, :, 1, :]
- **dataEchoAvg**: np.mean(dataEcho, axis=0)
- **dataFID**: dataFull[:, :, 0, :]
- **dataFIDAvg**: np.mean(dataFID, axis=0)      
- **dataFull**: sig.decimate(dataOversampled, hw.oversamplingFactor, ftype='fir', zero_phase=True)
- **dataOversampled**: 
- **deadTime**: Dead time (s)
- **dummyPulses**: Dummy pulses
- **echoTime**: Echo time (s)
- **fileName**: File name (.mat)
- **freqOffset**: Larmor frequency offset (Hz)
- **method**: Rephasing method: 0->Amp, 1->Time
- **nPoints**: Number of points
- **nScans**: Number of scans
- **nSteps**: Number of steps
- **name_string**:      
- **piHalfTime**: timeVector[n - 2] * 1e6, where timeVector = self.mapVals['rfTime']   
- **rabiEcho**: dataEchoAvg[:, int(nPoints / 2)]
- **rabiFID**: dataFIDAvg[:, 10]
- **repetitionTime**: Repetition time (s)
- **rfExAmp**: RF excitation amplitude (a.u.)
- **rfExTime0**: RF pulse time, Start (s)
- **rfExTime1**: RF pulse time, End (s)
- **rfReAmp**: RF refocusing amplitude (a.u.)
- **rfReTime**: RF refocusing time (s)      
- **rfRefPhase**: Refocusing phase (degrees)
- **rfTime**: np.linspace(rfExTime0, rfExTime1, num=nSteps, endpoint=True) (s)
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *RabiFlops*
- **shimming**: Shimming (*1e-4)