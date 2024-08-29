## News

### 29/08/2024 - v0.4.1 Release
**Bug Fixes**
- **FixGain Sequence**: added some error management
- **ConsoleController**: fixed text management

### 28/08/2024 - v0.4.0 Release
**New Features:**
- **FixGain Sequence:** Introduced a sequence for adjusting the gain of the RF chain.
- **LarmorPyPulseq Sequence:** Added a sequence using PyPulseq to find the Larmor frequency with a spin echo.
- **`hw_config.py` Updates:** Now includes three new parameters:
  - `rf_min_gain`: Specifies the minimum gain for the receiving RF chain.
  - `rf_max_gain`: Specifies the maximum gain for the receiving RF chain.
  - `rp_max_input_voltage`: Sets the maximum voltage for the Red Pitaya's RX channel, with a 225 mV amplitude.

**Bug Fixes:**
- Modified the Larmor sequence to address issues with FixGain.
- Updated the RARE sequence to ensure standalone operation.
- Fixed a bug in the `rxGateSync` method of `mriBlankseq` related to the calculation of `samplingRate` in demo mode.
- Adjusted the `fixParameter` method in `mriBlankSeq`.

28/08/2024 - v0.3.1 Release
**Bug Fixes:**
- Resolved several issues related to PyPulseq.
- Added the missing spin echo sequence for determining the Larmor frequency, coded with PyPulseq, to the sequence list.

### 27/08/2024 - v0.3.0 release
New features:
- GRE and RARE saves data in ISMRMRD format
- Postprocessing toolbox is able to open ISMRMRD files

Bugs:
- Torch module removed.
- Sequence PETRAphysio removed
- Sequence MRID removed

05/08/2024 - v0.2.1 release
- Fixed bug in rfSincPulse
- Added repetition time to Noise.py
- Fixed missing of error checks in demo mode
- Error exception management for SequenceRun and SequenceAnalysis
- Added reference_time to hw_config.py to fix rabi flops time while autocalibration

### 23/07/2024 - v0.2.0 release
New features:
- Now in the postprocessing toolbox, specific scans can be selected for processing

Bugs:
- Bugs in GRE3D and PetraPhysio
- Screenshot folder moved to session folder
- Removed axesEnable input from RARE and GRE3D

### 18/07/2024 - v0.1.0 release
New features:
- Added trial mode button.

Bugs:
- Small bugs fixed in larmor_raw.py sequence.

12/07/2024 - v0.0.7 release
- Fixed a bug related to the shimming when using protocols. Protocols were using the shimming saved in the .csv file instead of the one obtained from the autocalibration.

10/07/2024 - v0.0.6 release
- Numpy version set to 1.26.4 in the requirements.txt, as new 2.0 version is incompatible with MaRCoS
- Bugs related to larmor frequency fixed
- Added new parameters to hw_config.py

13/06/2024 - v0.0.5 release
- Fixed a bug in pypulseq management
- Fixed a bug in fov management
- FID sequence now picks-up larmor frequency and set it to hw_config.larmorFreq
- Sequences in protocols are now sorted by creation date

10/06/2024 - v0.0.4 release
- Added compatibility with pypulseq
- User can write sequences using pypulseq inside the `sequenceRun` method
- It is possible to load pusleq (*.seq) files as input to MaRGE, and run it.

05/06/2024 - v0.0.3 release
- Added mT/m in the configs/units.py.copy file
- Added documentation for seq/mriBlankSeq.py
- Fixed a bug in seq/mriBlankSeq.rfSyncPulse
- Fixed a bug in fov management in the gui and seq/rare.py