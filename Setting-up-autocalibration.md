To adjust the size of the icon, you can use HTML to specify the dimensions directly within your markdown file. Here's how you can do it:

### Autocalibration

The `Autocalibration` feature is a crucial component of the GUI, designed to execute a series of five sequences to provide essential calibration information to the system. These sequences are:

- `Larmor`
- `Autotuning`
- `Noise`
- `Rabi flops`
- `Shimming`

To ensure the proper functionality of `Autocalibration` button <img src="images/autocalibration_button.png" alt="Autocalibration" width="15" height="15">, specific configuration steps must be followed for each sequence utilized by `Autocalibration`:

1. **Select Sequence**: Choose one of the five sequences listed above from the sequence list in the `Custom` tab.
2. **Configure Parameters**: Set the desired input parameters for the selected sequence.
3. **Save Configuration**: Click the `Save for Calibration` button <img src="images/save_for_calibration.png" alt="Save for Calibration Button" width="15" height="15"> in the Sequence toolbar (3) to save the configuration.

The `Save for Calibration` button <img src="images/save_for_calibration.png" alt="Save for Calibration Button" width="15" height="15"> creates a .csv file in the `calibration` folder for each sequence. After completing these steps for all five sequences, there should be five .csv files available in the folder, enabling the proper execution of `Autocalibration`.

#### Important Notes:
- If these parameters are not configured, the GUI will use the last-used parameters for each calibration sequence, stored in the `experiments\parameterization` folder. 
- If the `experiments\parameterization` folder is empty (e.g., for first-time users), the GUI will default to parameters defined in the API.
- It is strongly recommended to configure the autocalibration sequences manually to avoid relying on default parameters.

By following these steps, you ensure that `Autocalibration` is accurately tailored to your system's needs, leading to more precise and reliable calibration results.
