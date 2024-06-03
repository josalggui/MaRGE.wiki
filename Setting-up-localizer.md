### Step-by-Step Tutorial for Configuring the Localizer Sequence

The Localizer sequence is a crucial step in imaging, designed to provide a quick overview of the field of view (FOV) with low resolution. Follow these steps to set up and use the Localizer sequence effectively:

#### Step 1: Select the Localizer Sequence
1. Open main window of MaRGE and navigate to the `Custom` tab.
2. From the sequence list, select `Localizer`.

#### Step 2: Configure the Localizer Sequence
1. Adjust the parameters of the Localizer sequence to match your requirements. Ensure you consider the specific needs of your imaging study when setting these parameters.

#### Step 3: Set the Orientation Inputs
1. Go to the `Others` tab.
2. Locate the `Planes` inputs section. This parameter consists of a list of three elements, each representing a different orientation (sagittal, coronal, and axial).
3. Set each element to either 0 or 1:
   - 1 indicates you want to acquire that orientation.
   - 0 indicates you do not want to acquire that orientation.
   - For example, setting `Planes` to [1, 1, 0] means you will acquire only the sagittal and coronal orientation.

#### Step 4: Save the Localizer Sequence Configuration
1. In the Sequence toolbar, find and click the `Save for Calibration` button <img src="images/save_for_calibration.png" alt="Save for Calibration Button" width="15" height="15">.

#### Step 5: Use the Localizer Sequence
1. After saving the configuration, click the `Localizer` button <img src="images/localizer_button.png" alt="Save for Calibration Button" width="15" height="15">.
2. This action will place one Localizer sequence into the history list for each selected orientation (as set in the `Others` tab).
3. The system will then efficiently acquire the required Localizer data based on your specifications.

By following these steps, you can ensure that the Localizer sequence is properly configured and utilized, allowing you to obtain the necessary preliminary imaging data efficiently.