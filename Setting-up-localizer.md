# Step-by-Step Tutorial for Configuring the Localizer Sequence

The **Localizer** sequence provides a quick, low-resolution overview of the field of view (FOV) and is typically the first imaging step. Follow the instructions below to configure and run the Localizer sequence effectively.

---

## Step 1: Select the Localizer Sequence

1. Open the main window of MaRGE and navigate to the **Custom** tab.  
2. From the sequence list, select **Localizer**.

---

## Step 2: Configure the Localizer Sequence

1. Adjust the Localizer parameters according to your imaging requirements.
2. Be sure to consider the needs of your study when selecting FOV, resolution, and timing parameters.
3. When selecting the FoV, remember it must be at the center. Do not displace the FoV.

---

## Step 3: Set the Orientation Inputs

1. Switch to the **Others** tab.  
2. Locate the **Planes** input. This parameter is a list of three elements corresponding to:  
   - Sagittal  
   - Transversal  
   - Coronal
3. Set each element to **0** or **1**:  
   - **1** = acquire this orientation  
   - **0** = skip this orientation  
4. Example:  
   - Setting `Planes` to **[1, 1, 0]** will acquire sagittal and transversal views only.

---

## Step 4: Set the Readout Direction (Positive or Negative)

1. Go to the **Others** tab.  
2. Find the **RD direction** input. This parameter is a list of three elements corresponding to:  
   - Readout sign for the sagittal image  
   - Readout sign for the transversal image  
   - Readout sign for the coronal image  
3. Set each element to **1** or **-1**:  
   - **1** = use a positive readout gradient  
   - **-1** = use a negative readout gradient  
4. Example:  
   - Setting `RD direction` to **[1, 1, -1]** acquires sagittal and transversal images with a positive readout gradient and coronal with a negative readout gradient.

---

## Step 5: Set the Readout Axis

1. In the **Others** tab, locate the **RD axis** input.  
2. This parameter is also a list of three elements corresponding to:  
   - Readout axis for the sagittal image  
   - Readout axis for the transversal image  
   - Readout axis for the coronal image  
3. Set each element to **0**, **1**, or **2**:  
   - **0** = x-axis  
   - **1** = y-axis  
   - **2** = z-axis  
4. Example:  
   - Setting `RD axis` to **[0, 1, 2]** uses the x-axis for sagittal readout, y-axis for transversal, and z-axis for coronal.

## Step 6: Save the Localizer Configuration

1. In the Sequence toolbar, click the **Save for Calibration** button <img src="images/icons/favouriteParameters.png" alt="Save for Calibration Button" width="15" height="15"> to save your settings.

---

## Step 7: Run the Localizer Sequence

1. Click the **Localizer** button <img src="images/icons/localizer-light.png" alt="Localizer Button" width="15" height="15">.  
2. A Localizer sequence will be added to the history list **for each orientation** selected in the *Planes* parameter.  
3. The system will then acquire the requested Localizer images based on your configuration.

---

By completing these steps, you ensure that the Localizer sequence is properly set up and executed, providing the essential preliminary imaging overview for your study.
