## Hardware Configuration Notes

Here are some notes on the hardware parameters included in the `hw_config.py` file.

### gFactor Setting

The `gFactor` is a list of three float numbers that allows MaRGE to convert from T/m to the Ocra1/FHDO required amplitude.
These factors depend on the gradient board used, the gradient power amplifier, and the gradient coils.
Calibration is required before running gradients for the first time.
Here is a step-by-step configuration method, although other methods can also be used.

1. Introduce a well-known phantom into your scanner. I use a cylinder with a 10 cm diameter and 10 cm length filled with water and copper sulfate.
2. Set the `gFactor` to `[1.0, 1.0, 1.0]`. This indicates that 1 mT/m will be translated to an amplitude of 1 for Ocra1/FHDO.
3. Find the Larmor frequency by running the `Larmor` sequence.
4. Find the coil efficiency by running the `RabiFlops` sequence.
5. Select the `RARE` sequence and configure it to get a projection image with 40x40 pixels.
6. Select a large field of view (fov), one order of magnitude larger than your scanner fov, and run the sequence. Your image should be much smaller than your selected fov.
7. Reduce the fov iteratively until your phantom fully fits into your image.
8. The gFactor can be calculated as: $gFactor = fov/size$
9. Once you have the gFactor for the two axes of the image, repeat the process for the remaining axis.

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