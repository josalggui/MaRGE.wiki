## Installing and Running MaRGE

MaRGE is available on PyPI, so you can easily install it using pip. 

### Installation

Open a terminal and create a virtual environment in the desired folder.
Make sure you have `pip` installed.
Then, run:

```bash
pip install marga-mri
````

### Running the GUI

Once installed, you can launch the MaRGE graphical interface from Python:

```python
# Import marge
from marge import main

# Call MaRCoS Graphical Environment (MaRGE)
main.MaRGE()
```

### Project Folder Structure

Once you launch MaRGE for the first time, it automatically creates the required folder structure and configuration files in the current working directory.

Example folder structure:

```
project-folder/
├── .venv/                         ← optional: virtual environment
├── calibration/                   ← protocols for autocalibration
├── configs/                       ← device configuration and hardware settings
├── experiments/                   ← acquired raw data (main output)
├── logs/                          ← runtime logs and debugging info
├── protocols/                     ← protocols defined by the user
├── communicateRP.sh               ← script to interact with Red Pitaya
├── copy_bitstream.sh              ← helper to load FPGA bitstream
├── marcos_fpga_rp-122.bit         ← MaRCoS files
├── marcos_fpga_rp-122.bit.bin     ← MaRCoS files
├── marcos_fpga_rp-122.dtbo        ← MaRCoS files
├── ps_interpreter.log             ← low-level interpreter log
├── readme.org                     ← MaRCoS files documentation
```

📌 Notes:

    The experiments/ folder is the most relevant for users:
    It stores all acquired raw data, organized by timestamp and experiment name.

    Make sure to run MaRGE from the folder where you want this structure to be created.

    You can safely delete or move these folders between sessions; MaRGE will recreate them if needed.