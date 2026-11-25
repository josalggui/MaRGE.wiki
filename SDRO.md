# SDRO Software

The SDRO software translates a desired receive gain, or a target echo amplitude, into an attenuation value sent to the Arduino, and reports the resulting gain back to the user through the MaRGE GUI.

## 1. Architecture

![Software architecture](images/fig07_software_architecture.png)

*Figure 1. SDRO software layers. Each layer names the file that implements it.*

| Layer | Component | File | Role |
|---|---|---|---|
| GUI | MaRGE "SDRO" sequence panel | n/a | User-facing parameters |
| Sequence | class `SDROSeq` | `sdro_seq.py` | Sequence invoked by MaRGE at run time |
| Controller | class `SDRO` | `controller_sdro.py` | Gain logic; owns the Arduino connection |
| Communication | class `Arduino` | `marge.autotuning.autotuning` | Serial handling shared with the autotuning system |
| Hardware | Arduino + attenuator/amplifier | [hardware repository](https://github.com/mriLab-i3M/SDRO) | Applies the attenuation |
| Reconstruction / output | function `SDRO(raw_data_path)` | `SDRO.py` | Reads the stored gain and plots it in MaRGE |

## 2. Sequence layer: `sdro_seq.py`

SDRO is exposed as a MaRGE sequence named `SDRO`, a subclass of `blankSeq.MRIBLANKSEQ`. It does not open the serial port: the controller object is created by MaRGE and handed to the sequence as `sequence.sdro` (Section 4).

| Parameter | Default | Purpose |
|---|---:|---|
| `targetAmplitude` | 90.0 mV | Target echo amplitude for automatic mode |
| `gainTolerance` | 10.0 mV | Accuracy band around the target (±); see the limitation in the [replication guide](replication_guide.md#10-known-limitations-of-the-current-code) |
| `mode` | `auto` | `auto` or `manual` |
| `manualGain` | 0 dB | Gain used when `mode = manual` |

The 90 mV target and ±10 mV tolerance were chosen from a measured ACR phantom signal of roughly 25 mV unattenuated, which saturated at 136 mV when SDRO was set to zero attenuation. The 90 mV target corresponds to 36 % of the ±250 mV ADC full-scale amplitude.

On `sequenceRun()` the sequence:

1. pushes `targetAmplitude` and `gainTolerance` into the shared hardware-config module (`hw.targetAmplitude`, `hw.gainTolerance`);
2. returns with a warning if no Arduino was found (`self.sdro.arduino.device is None`);
3. sets an initial gain of 0 dB if the controller has no current gain;
4. calls `suggest_gain()` when an echo amplitude is available, so the operator always sees which manual gain would center the signal, even in automatic mode;
5. dispatches to `adjust_gain()` in manual or automatic mode, according to the GUI selection (automatic mode without an echo amplitude stops with a warning);
6. reads back the resulting gain, stores it in `mapVals['current_gain']` (saved in the run's `.mat` file) and in `hw.sdrolnaGain`.

## 3. Controller layer: `controller_sdro.py`

The `SDRO` class implements the gain logic and owns the Arduino connection:

```text
connect()   set_gain()   adjust_gain()   suggest_gain()   get_gain()   disconnect()
```

It reuses the `Arduino` class from `marge.autotuning.autotuning` instead of defining a second serial-handling class, so Arduino discovery, connection and serial I/O share one previously debugged code path. `connect()` finds the board by its serial number (`hw.ard_sn_sdro`) and applies the start-up gain `hw.sdrolnaGain`.

### Gain-to-attenuation mapping

```python
def set_gain(self, gain: int):
    attenuation = 26 - gain
    if not (0 <= attenuation <= 31):
        raise ValueError(f"Gain {gain} dB out of range. Valid range is -5 to 26 dB.")
    response = self._send(str(attenuation))
    self.current_gain = gain
    print(f"Gain={gain} dB -> Attenuation={attenuation} dB | Arduino: {response}")
    return response
```

### Automatic mode

Automatic mode computes a one-shot, deterministic correction from the most recent Larmor echo amplitude `hw.echoAmplitude`:

```text
G_new = G_current + 20 · log10(A_target / A_echo)
```

- `G_new` is rounded to an integer and limited to the hardware range [−5, 26] dB before `set_gain()` is called.
- If `A_echo > 136 mV` (the amplitude at which the ADC saturated in the reference measurement), a warning recommends switching to manual mode.

```python
correction = 20 * np.log10(target / echo)
new_gain = int(np.round(self.current_gain + correction))
new_gain = max(-5, min(26, new_gain))
self.set_gain(new_gain)
```

`hw.echoAmplitude` is a global in `hw_config.py`, which decouples the Larmor reconstruction function from the SDRO controller.

### Manual mode

Manual mode applies a gain supplied by the operator, with no calculation. It is used when the signal is already saturated (the echo amplitude is then not a reliable measure of the true signal level) or before the first Larmor run, when no echo amplitude exists. `suggest_gain()` evaluates the same correction formula (rounded down) without applying it, to help choose a sensible manual value.

## 4. How the sequence receives the controller

MaRGE creates one `SDRO` object (`main.arduino_sdro`) and the sequence controller passes it to each SDRO run:

```python
if seq_name == "SDRO":
    sequence.sdro = self.main.arduino_sdro
```

This line appears in `runToList()` and in `autocalibration()` of `controller_toolbar_sequences.py`. The autocalibration list ends with `Larmor → SDRO → Larmor`.

## 5. Communication layer

Serial communication uses the shared `Arduino` class (115200 baud, port discovery by serial number so the correct device is found even if its OS port name changes). `SDRO._send()` adapts the shared class to the SDRO protocol: it flushes the input and output buffers, writes the attenuation value terminated by a newline, and collects response lines until a line containing `Ready` arrives or a 3 s timeout elapses.

| Item | Value |
|---|---|
| Command | Integer attenuation `0`–`31` (dB) plus newline |
| Response | `Ready` |
| Baud rate | 115200 |

The firmware that answers these commands is described in the [hardware repository](https://github.com/mriLab-i3M/SDRO). Three issues were resolved during development: Arduino auto-reset on connection, `readStringUntil` versus `readString` on the firmware side, and port conflicts when several processes opened the same serial device.

## 6. Configuration: `hw_config.py`

SDRO-related entries of `marge/configs/hw_config.py`:

```python
lnaGain = 45            # dB, low-noise preamplifier
sdrolnaGain = 0         # dB, SDRO gain at start-up; updated after each SDRO run

ard_sn_sdro = '<Arduino serial number>'   # device-specific
ard_br_sdro = 115200                      # baud rate defined here; the controller uses 115200 directly

echoAmplitude = 0.0     # mV, last Larmor echo amplitude
targetAmplitude = 90.0  # mV
```

`Noise.py` uses `hw.sdrolnaGain` together with `hw.lnaGain` when it computes the thermal-noise limit, so the noise reference accounts for the SDRO gain in use.

## 7. Reconstruction and output: `SDRO.py`

SDRO produces no image. After `sequenceRun()` MaRGE calls the reconstruction function with the path of the saved `.mat` file:

```python
def SDRO(raw_data_path=None):
    if raw_data_path is None:
        return None

    mat_data = sp.io.loadmat(raw_data_path)
    output_dict = {}
    dicom_meta_data = {}
    outputs = []

    gain_value = float(np.squeeze(mat_data['current_gain']))

    result1 = {'widget': 'curve',
               'xData': np.array([0, 1]),
               'yData': [np.array([gain_value, gain_value])],
               'xLabel': '',
               'yLabel': 'Gain (dB)',
               'title': 'SDRO - Selected Gain',
               'legend': ['Gain'],
               'row': 0,
               'col': 0}

    outputs.append(result1)
    return output_dict, outputs, dicom_meta_data
```

The selected gain is plotted as a flat line in the MaRGE GUI.

## 8. Operating sequence

**Automatic mode**

1. Run a Larmor acquisition; `hw.echoAmplitude` is updated.
2. Run the `SDRO` sequence with `mode = auto`.
3. `SDROSeq.sequenceRun()` pushes the parameters into the hardware config and calls `adjust_gain(mode='auto')` on the controller it received.
4. `adjust_gain()` computes the correction and calls `set_gain()`, which writes the new attenuation to the Arduino.
5. The resulting gain is stored in `mapVals` and `hw.sdrolnaGain`, and saved to the `.mat` file.
6. MaRGE calls the reconstruction function, which plots the selected gain.

**Manual mode**

The operator sets `manualGain` directly (typically guided by `suggest_gain()` from a previous saturated run). No Larmor acquisition or calculation is required.
