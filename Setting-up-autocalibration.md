# Step-by-Step Tutorial for Configuring Autocalibration

The `Autocalibration` feature is essential for the GUI, running a sequence of five calibration routines:

- `Larmor`
- `Autotuning`
- `Noise`
- `Rabi flops`
- `Shimming`

To enable the proper functioning of the `Autocalibration` button <img src="images/icons/calibration-light.png" alt="Autocalibration" width="15" height="15">, follow the configuration steps below for each sequence.

---

## Step 1: Select the Sequence

1. Go to the **Custom** tab in the main window.  
2. From the sequence list, select one of the following: `Larmor`, `Autotuning`, `Noise`, `Rabi flops`, or `Shimming`.

---

## Step 2: Configure Parameters

1. Set the parameters required for the selected sequence according to your hardware and system setup.

---

## Step 3: Save the Configuration

1. In the Sequence toolbar, click **Save for Calibration** <img src="images/icons/favouriteParameters.png" alt="Save for Calibration Button" width="15" height="15"> to store the configuration. A `.csv` file will be created in the `calibration` folder for the selected sequence.

---

Repeat Steps 1–3 for all five sequences.  
When finished, the `calibration` folder should contain **five `.csv` files**, one for each calibration routine.

## Important Notes

- If no calibration parameters are defined, the GUI will use the **most recently used** parameters stored in the `experiments\parameterization` folder.  
- If this folder is empty (e.g., on first use), the GUI will fall back to **default API-defined parameters**.  
- It is **highly recommended** to manually configure all autocalibration sequences to avoid relying on defaults.

---

By completing these steps, you ensure that `Autocalibration` is correctly tailored to your system, resulting in more accurate and reliable calibration performance.
