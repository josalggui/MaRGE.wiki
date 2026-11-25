# Using SDRO (Signal Dynamic Range Optimization)

SDRO is an add-on module for the MaRGE low-field MRI scanner that adjusts the gain of the receive chain so the echo signal reaches the Red Pitaya ADC at a chosen target amplitude. It combines a fixed 26 dB amplifier with a digital step attenuator (0–31 dB) controlled by an Arduino, giving a total gain between **−5 dB and +26 dB**. This section describes how to connect SDRO to the scanner and how to operate it from the MaRGE GUI.

SDRO can be operated in two modes:

- **Manual**: the user sets the gain directly.
- **Auto**: SDRO computes the gain from a measured echo amplitude so that the signal lands close to the target amplitude.

## 1. Hardware connection

### i. RF signal path

SDRO is inserted in the receive path, between the receive low-noise amplifier and the Red Pitaya. No other part of the RF chain changes.

> [!WARNING]
> Switch off the scanner electronics before connecting or disconnecting any RF cable.

1. Disconnect the cable that links the **RF out** of the low-noise amplifier to the **RF in** of the Red Pitaya.
2. Connect the **RF out** of the low-noise amplifier to the **RF in** of SDRO.
3. Connect the **RF out** of SDRO to the **RF in** of the Red Pitaya.

```mermaid
flowchart LR
    A["Low-noise amplifier<br/>RF out"] --> B["SDRO<br/>RF in"]
    B --> C["Attenuator + 26 dB amplifier"]
    C --> D["SDRO<br/>RF out"]
    D --> E["Red Pitaya<br/>RF in"]
```

*Figure 1. RF signal path with SDRO inserted between the low-noise amplifier and the Red Pitaya.*

### ii. Power and control

The construction of SDRO (attenuator, amplifier, bias tees and power distribution) is described in the SDRO hardware repository, linked from the [SDRO Software](SDRO) page. Only the connections to the scanner are covered here.

1. Connect SDRO to its power supply. The amplifier and the attenuator are powered from separate DC lines, filtered through bias tees (see the power distribution diagram in the SDRO hardware documentation).
2. Connect the SDRO Arduino to the computer running MaRGE with a USB cable.
3. Make sure no other program (for example the Arduino IDE serial monitor) is using the Arduino serial port, since only one program can open it at a time.

## 2. Before starting

1. Check that MaRGE is installed and that the hardware parameters are set in the configuration (for example the Red Pitaya IP address and the gradient limits).
2. Start MaRGE with the Arduino already plugged in.
3. Confirm the connection after the first SDRO run: the console prints `Arduino: ['Ready']`. If no Arduino is found, SDRO returns a warning instead of running.

## 3. SDRO parameters

Select **SDRO** in the sequence drop-down list of the **Custom** tab. The parameters appear in the **Image** tab.

![SDRO panel in the MaRGE GUI](images/SDROMANUALGAIN.png)

*Figure 2. SDRO sequence panel in MaRGE, running in manual mode with a gain of 10 dB.*

| Parameter | Description | Default |
|---|---|---|
| `Target amplitude (mV)` | Echo amplitude that SDRO tries to reach at the Red Pitaya input. | `90.0` |
| `Accuracy (+/- mV)` | Accepted deviation around the target amplitude. | `10.0` |
| `Mode (auto/manual)` | `manual` applies the gain entered by the user. `auto` computes the gain from the measured echo amplitude. | `manual` |
| `Manual gain (dB)` | Gain applied in manual mode. Valid range: −5 dB to +26 dB. | `0` |

The default target of 90 mV corresponds to 36 % of the ±250 mV full-scale range of the Red Pitaya ADC, which leaves margin before saturation. For the origin of these values and the limits of the accuracy band, see the [SDRO Software](SDRO) page.

## 4. Manual mode

In manual mode, the standard MaRGE calibrations (**Noise**, **Larmor**, **Rabi flops** and **Shimming**) are run exactly as in MaRGE without SDRO. SDRO only adds a user-defined gain.

1. In the **Custom** tab, select **SDRO** from the sequence drop-down list.
2. Set `Mode` to `manual`.
3. Enter the desired gain in `Manual gain (dB)`. The value must lie between `-5` (maximum attenuation) and `+26` (no attenuation, maximum gain).
4. Click **Run**.
5. Check the result:
   - The **SDRO – Selected Gain** plot shows the gain that was applied.
   - The console reports the gain and the corresponding attenuator setting, for example `Gain=10 dB -> Attenuation=16 dB`.

> [!NOTE]
> Total gain is the 26 dB amplifier gain minus the attenuator setting. A gain of `+26` dB therefore corresponds to 0 dB attenuation.

> [!TIP]
> If a Larmor run has been done before, SDRO also prints a suggested gain in the console, even in manual mode. You can enter that value as the manual gain.

> [!TIP]
> Use manual mode as a safe fallback when the signal saturates the ADC: lower the gain and run again.

## 5. Automatic mode

In automatic mode, SDRO calculates the gain in a single step from the echo amplitude measured by the Larmor calibration, so that the signal reaches the target amplitude.

1. Define the calibration sequences (**AutoTuning**, **Larmor**, **Noise**, **Shimming** and **Rabi flops**) with their best-performing parameters.
2. Select **SDRO** in the **Custom** tab, set `Target amplitude (mV)` and `Accuracy (+/- mV)`, and set `Mode` to `auto`.
3. Launch the **Autocalibration**. The calibrations run in this order:
   1. **AutoTuning**
   2. **Larmor**
   3. **AutoTuning**
   4. **Noise**
   5. **Shimming**
   6. **Rabi flops**
   7. **Larmor**: updates the echo amplitude (`hw.echoAmplitude`), which SDRO uses as its reference.
   8. **SDRO**: computes the gain needed to bring the echo close to the target amplitude and applies it to the attenuator.
   9. **Larmor** (final): gives the final Larmor frequency with the optimized gain.
4. Check the result in the **SDRO – Selected Gain** plot and in the console, which reports the suggested gain, for example `Suggested gain: 11 dB (to bring signal to ~90 mV)`.

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| The Arduino is not detected | Check the USB cable and that no other program is using the serial port. Close MaRGE, reconnect the Arduino and start again. |
| Auto mode stops with a warning | No echo amplitude is available. Run a **Larmor** acquisition first (the autocalibration does this automatically). |
| The signal saturates the ADC | Lower the target amplitude, or use manual mode with a lower gain. |
| The echo amplitude does not change with the gain | Check the RF connections in Section 1 and that the power supply is on. |
