### Sequences
descripcion... algo asi como
a continuacion se detalla como se guarda la raw data de cada sequencia con sus respectivas variables en un archivo matlab

#### RARE
- **acqTime**: Acquisition time (ms), val=2.0
- **addRdPoints**: Initial rd points to avoid artifact at the begining of rd, val=10  
- **angle**: Angle (º), val=0.0               
- **axesEnable**: Axes enable. Use 0 for directions with matrix size 1, use 1 otherwise, val=[1, 1, 0],
- **axesOrientation**: Axes[rd,ph,sl], val=[0, 1, 2], 0=x, 1=y, 2=z
- **bw**: Acquisition bandwidth (kHz)
- **dataFull**:
- **dfov**: Position of the gradient isocenter (mm), dFOV[x,y,z], val=[0.0, 0.0, 0.0]
- **dummyData**:
- **dummyPulses**: Dummy pulses. Last dummy pulse is used to calibrate k = 0, val=1
- **echo_shift**: Echo time shift, Shift the gradient echo time respect to the spin echo time, val=0.0
- **echoSpacing**: Echo spacing (ms), val=20.0
- **etl**: Echo train length, val=5                          
- **fileName**: File name (.mat).
- **fov**: Field of View [x,y,z] (cm), val=[15.0, 15.0, 15.0]
- **freqCal**: Calibrate frequency (0 or 1)
- **freqOffset**: Larmor frequency offset (kHz), val=0.0
- **gradRiseTime**: Gradient Rise Time (us)
- **gradSteps**: Gradient steps 
- **image3D**: Image
- **imgFull**:
- **inversionTime**: Inversion time (ms), val=0.0
- **kMax**: np.array(self.nPoints)/(2*np.array(self.fov)) * np.array(self.axesEnable)
- **kSpace3D**:
- **larmorFreq**: Larmor frequency (MHz)
- **noiseData**:
- **nPoints**: Number of points, nPoints[rd, ph, sl], val=[40, 40, 1]
- **nScans**: Number of scans, val=1
- **overData**:
- **parFourierFraction**: Partial fourier fraction. Fraction of k planes aquired in slice direction, val=1      
- **partialAcquisition**:
- **phGradAmplitude**:
- **phGradTime**: Ph gradient time (ms), val=1.0
- **phGradients**:
- **preExTime**: Preexitation time (ms), val=0.0
- **randFactor**: Random amplitude to add to the phase gradients (0e-3)
- **rdDephAmplitude**:
- **rdDephTime**: Rd dephasing time (ms), val=1.0                     
- **rdGradAmplitude**:
- **rdGradTime**: Rd gradient time (ms), val=2.5                     
- **rdPreemphasis**: Rd preemphasis, val=1.0
- **repetitionTime**: Repetition time (ms), val=300
- **resolution**: Resolution fov/nPoints [x,y,z] (m)
- **rfExAmp**: rfExFA / (rfExTime * hw.b1Efficiency), where b1Efficiency = np.pi/(0.3*70) (rads)
- **rfExFA**: Excitation flip angle (º), value = 90º
- **rfExTime**: RF excitation time (us), val = 35.0
- **rfReAmp**: rfReFA / (rfReTime * hw.b1Efficiency)
- **rfReFA**: Refocusing flip angle (º), value = 180º
- **rfReTime**: RF refocusing time (us), val = 70.0
- **sampled**:
- **sampledCartesian**: 
- **scanTime**: Scan time
- **seqName**: Sequence name. In this case: *RARE* which stands for Rapid Acquisition with Relaxation Enhancement.                
- **shimming**: Shimming (*1e4), val=[0.0, 0.0, 0.0]
- **slGradAmplitude**:                 
- **slGradients**:              
- **sweepMode**: Sweep mode, 0: sweep from -kmax to kmax. 1: sweep from 0 to kmax. 2: sweep from kmax to 0, val=1
- **sweepOrder**:




#### LARMOR
This sequence runs a single spin echo to find larmor
- **acqTime**: Acquisition time (ms)
- **bw**: Bandwidth (kHz), val=50, nPoints / acqTime
- **bw_true**: bw * 1e6
- **data**:
- **data_full**:
- **dataOver**:
- **dF**: Frequency resolution (Hz), val=100
- **echoTime**: 2 * acqTime
- **fileName**: File name (.mat).         
- **larmorFreq**: Larmor frequency (MHz)
- **name_string**:
- **nPoints**: Number of points, nPoints[rd, ph, sl]
- **nScans**: Number of scans 
- **repetitionTime**: Repetition time (ms)
- **rfExFA**: Excitation flip angle (º), val=90.0
- **rfExTime**: RF excitation time (us), val=30.0
- **rfReFA**: Refocusing flip angle (º), val=180.0
- **rfReTime**: RF refocusing time (us), val=60.0 
- **sampledPoint**:        
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *Larmor*
- **shimming**: Shimming, val=[-12.5, -12.5, 7.5]
- **signalVStime**: [tVector, signal]
- **spectrum**: [fVector, spectrum]


#### SHIMMING
This sequence sweep the shimming in the three axis
- **acqTime**: Acquisition time (ms), val=4.0
- **amplitudeVSshimming**:  
- **bw**:  Bandwidth (kHz), nPoints/acqTime
- **data**:
- **dShimming**: Shiming step, val=[2.5, 2.5, 2.5]
- **dummyPulses**: Dummy pulses, val=0
- **echoTime**: Echo time (ms), val=10             
- **fileName**: File name (.mat)                 
- **freqOffset**: Larmor frequency offset (kHz), val=0.0  
- **name_string**:            
- **nPoints**: Number of points, val=60              
- **nShimming**: n Shimming steps, val=10            
- **repetitionTime**: Repetition time (ms), val=1000            
- **rfExFA**: Excitation flip angle (º)', val=90.0               
- **rfExTime**: RF excitation time (us), val=30.0                  
- **rfReFA**: Refocusing flip angle (º)', val=180.0               
- **rfReTime**: RF refocusing time (us)', val=60.0                  
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *Shimming*
- **shimming0**: Shimming, val=[-12.5, -12.5, 7.5]
- **sxVector**:
- **syVector**:            
- **szVector**:


#### NOISE
- **bw**: Acquisition bandwidth (kHz), val=50.0
- **dataOver**:
- **fileName**: File name (.mat)
- **freqOffset**: RF frequency offset (kHz), val=0.0
- **name_string**:
- **nPoints**: Number of points, val=2500
- **rxChannel**: Rx channel, val=0
- **sampledPoint**: for sweep method: noiserms=np.std(self.dataTime[1]), where self.dataTime = [tVector, data]
- **seqName**: Sequence name. In this case: *Noise*


#### RABI FLOPS
Rabi Flops with different methods
Set RF refocusing amplitude to 0.0 to get single excitation behavior
Set RF refocusing time to 0.0 to auto set the RF refocusing time:
-If Rephasing method = 0, refocusing amplitude is twice the excitation amplitude
-If Rephasing method = 1, refocusing time is twice the excitation time

- **acqTime**: Acquisition time (ms), val=4.0
- **bw**: nPoints / acqTime * hw.oversamplingFactor (MHz), where is defined in hw_config as oversamplingFactor = 6
- **cal_method**: Calibration method, val='FID'. It can be either FID or ECHO.
- **dataEcho**: dataFull[:, :, 1, :]
- **dataEchoAvg**: np.mean(dataEcho, axis=0)
- **dataFID**: dataFull[:, :, 0, :]
- **dataFIDAvg**: np.mean(dataFID, axis=0)      
- **dataFull**: sig.decimate(dataOversampled, hw.oversamplingFactor, ftype='fir', zero_phase=True)
- **dataOversampled**: 
- **deadTime**: Dead time (us), val=60
- **dummyPulses**: Dummy pulses, val=0
- **echoTime**: Echo time (ms), val=10.0
- **fileName**: File name (.mat)
- **freqOffset**: Larmor frequency offset (kHz), val=0.0
- **method**: Rephasing method: 0->Amp, 1->Time, val=0
- **nPoints**: Number of points, val=60
- **nScans**: Number of scans, val=1
- **nSteps**: Number of steps, val=20
- **name_string**:      
- **piHalfTime**: timeVector[n - 2] * 1e6, where timeVector = self.mapVals['rfTime']   
- **rabiEcho**: dataEchoAvg[:, int(nPoints / 2)]
- **rabiFID**: dataFIDAvg[:, 10]
- **repetitionTime**: Repetition time (ms), val=500
- **rfExAmp**: RF excitation amplitude (a.u.), val=0.3
- **rfExTime0**: RF pulse time, Start (us), val=5.0
- **rfExTime1**: RF pulse time, End (us), val=100.0
- **rfReAmp**: RF refocusing amplitude (a.u.), val=0.3
- **rfReTime**: RF refocusing time (us), val=0.0         
- **rfRefPhase**: Refocusing phase (degrees), val=0.0
- **rfTime**: np.linspace(rfExTime0, rfExTime1, num=nSteps, endpoint=True)  (us)
- **samplingPeriod**: 1 / bw
- **seqName**: Sequence name. In this case: *RabiFlops*
- **shimming**: Shimming (*1e-4), val=[-12.5, -12.5, 7.5]