### Sequences
A detailed explanation of the raw data stored for each sequence, including the respective variables and their initial values, can be found here.

#### RARE
- **acqTime**: Acquisition time (s)
- **addRdPoints**: Initial rd points to avoid artifact at the begining of rd
- **angle**: Angle (º)            
- **axesEnable**: Axes enable. Use 0 for directions with matrix size 1, use 1 otherwise
- **axesOrientation**: Axes[rd,ph,sl]
- **bw**: Acquisition bandwidth (Hz)
- **dataFull**:
- **dfov**: Position of the gradient isocenter (m), dFOV[x,y,z]
- **dummyData**:
- **dummyPulses**: Dummy pulses. Last dummy pulse is used to calibrate k = 0
- **echo_shift**: Echo time shift, Shift the gradient echo time respect to the spin echo time
- **echoSpacing**: Echo spacing (s)
- **etl**: Echo train length                       
- **fileName**: File name (.mat).
- **fov**: Field of View [x,y,z] (cm)
- **freqCal**: Calibrate frequency (0 or 1)
- **freqOffset**: Larmor frequency offset (Hz)
- **gradRiseTime**: Gradient Rise Time (s)
- **gradSteps**: Gradient steps 
- **image3D**: Image
- **imgFull**:
- **inversionTime**: Inversion time (s)
- **kMax**: np.array(self.nPoints)/(2*np.array(self.fov)) * np.array(self.axesEnable)
- **kSpace3D**:
- **larmorFreq**: Larmor frequency (Hz)
- **noiseData**:
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans
- **overData**:
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes aquired in slice direction
- **partialAcquisition**:
- **phGradAmplitude**:
- **phGradTime**: Ph gradient time (s)
- **phGradients**:
- **preExTime**: Preexitation time (s)
- **randFactor**: Random amplitude to add to the phase gradients (0e-3)
- **rdDephAmplitude**:
- **rdDephTime**: Rd dephasing time (s)                  
- **rdGradAmplitude**:
- **rdGradTime**: Rd gradient time (s)                 
- **rdPreemphasis**: Rd preemphasis
- **repetitionTime**: Repetition time (s)
- **resolution**: Resolution fov/nPoints [x,y,z] (m)
- **rfExAmp**: rfExFA / (rfExTime * hw.b1Efficiency), where b1Efficiency = np.pi/(0.3*70) (rads)
- **rfExFA**: Excitation flip angle (º)
- **rfExTime**: RF excitation time (s)
- **rfReAmp**: rfReFA / (rfReTime * hw.b1Efficiency)
- **rfReFA**: Refocusing flip angle (º)
- **rfReTime**: RF refocusing time (s)
- **sampled**:
- **sampledCartesian**: 
- **scanTime**: Scan time
- **seqName**: Sequence name. In this case: *RARE* which stands for Rapid Acquisition with Relaxation Enhancement.                
- **shimming**: Shimming (*1e4)
- **slGradAmplitude**:                 
- **slGradients**:              
- **sweepMode**: Sweep mode, 0: sweep from -kmax to kmax. 1: sweep from 0 to kmax. 2: sweep from kmax to 0
- **sweepOrder**:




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