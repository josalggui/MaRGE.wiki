## Hardware Configuration Notes

Here are some notes on the hardware parameters included in the `hw_config.py` file.

### adcFactor Setting
The `adcFactor` parameter allows the user to measure the signal from the Red Pitaya in mV.
This is particularly useful for noise measurements.
While a default value is provided in the `hw_config.py` file, this parameter is frequency-dependent and requires proper calibration at the working frequency.
Here is how to correctly set up this parameter:

1. Connect the Tx1 to the Rx1 channel using a coaxial cable.
2. Set the `adcFactor` to 1.
3. Run MaRGE and select the `FID` sequence.
4. Set the working frequency to your desired frequency.
5. Set the excitation amplitude to 1 (225 mV amplitude).
6. Set the excitation time to 1 ms.
7. Set the dead time to -1 ms.
8. Set the acquisition time to 4 ms.
9. Run the sequence.

After running the sequence, you should see a signal where the amplitude is equivalent to 225 mV.
The `adcFactor` can then be determined using the following formula:

```math
\text{adcFactor} = \frac{225}{Y_{\text{out}}}
```
where $Y_{\text{out}}$ is the observed amplitude.

**Note**: Not sure if the output of the Red Pitaya is frequency dependent.
Te user may want to double-check the amplitude by measuring the output signal in a 50 Ohms load with an oscilloscope.