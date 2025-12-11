# Installation for Users

**Prerequisites:**

1. **Ubuntu:** The full process was tested in Ubuntu 22.04.5 LTS.
Windows users still can install MaRGE, but not set up the marcos server or client following this method.
Server and client installation on Windows still follows old method.
2. **Python 3:** Ensure you have Python 3 installed on your system.
   - Python 3.10 tested under Ubuntu
   - Python 3.13 tested under Windows
3. **Empty SD card**
4. **Red Pitaya**
5. **Internet connection**

## Install MaRGE from PyPI
MaRGE is available on PyPI, so you can easily install it using pip. 

### Installation

Open a terminal and create a virtual environment in the desired folder.
Make sure you have `pip` installed.
Then, run:

```bash
  pip install marge-mri==0.0.12b2
````

### Running the GUI

Once installed, you can launch the MaRGE graphical interface from Python:

```python
# Import marge
from marge import main

# Call MaRCoS Graphical Environment (MaRGE)
main.MaRGE()
```

## Install MaRGE from source
1. Clone MaRGE repository into the desired folder:
   ```sh
   git clone --branch pypi_integration --single-branch https://github.com/josalggui/MaRGE.git
   ```
2. Open the folder and create a virtual environment following your preferred method.
3. Install all required modules:
   ```sh
   pip install -r requirements.txt
   ```
4. Run MaRGE executing the `main.py` file located in `marge` folder.
5. Configure your session and hardware following this [link](https://github.com/josalggui/MaRGE/wiki/Hardware-configuration-new).

## Set-up the Red Pitaya and the Host computer.
1. Execute the `marcos_install.sh` file as sudo user. There are three alternatives to access the file:
   1. If MaRGE is already in the computer, find it in the `marge` folder.
   2. Download the file from this [link](https://upvedues-my.sharepoint.com/:x:/g/personal/joalgui2_upv_edu_es/ERXa7bjXsyZBsiSNB4lOBPkBLwz1MPl9lsJeQ6DPvqkGaQ?download=1).
   3. Run the main GUI and call it from <img src="images/icons/redpitaya.png" width="15" height="15"> button located in the MaRCoS toolbar (only if hardware is already configured).

   For options i. and ii., execute the file as sudo user:
   ```sh
   sudo ./marcos_install.sh
   ```
2. Follow the instructions indicated in the terminal.

The `marcos_install.sh` script will guide the user through the full process from inserting the SD card into your computer
up to installing marcos server into the red pitaya.
The steps followed by the script are:
1) Download the OS image (if not already present).
2) Extract the image archive (if needed).
3) Write the image to the SD card.
4) Mount the SD card’s root partition.
5) Set a static IP for the Red Pitaya.
6) (Optional) Configure the host PC Ethernet interface.
7) Modify client computer Ethernet configuration.
8) Remove old SSH keys for the Red Pitaya and add the new one.
9) Install and configure the MaRCoS server on the Red Pitaya.

Just follow the instructions to configure your SD card, Ethernet port, server, and client.

![button](images/marcos_install_2.png)

**Warning**
1) This script will modify your Ethernet configuration, a backup will be created in /etc/netplan
2) .ssh/known_hosts ownership will pass from user to sudo user
3) Run this script under your own risk.