# Installation

To run MaRGE, you will need to have Python 3 installed on your computer. If you don't have it installed, you can download it from [python.org](https://www.python.org/downloads/).

Next, follow these steps to set up MaRGE:

1. **Clone the following repositories into the same folder on your computer**:

   - [marcos_client](https://github.com/vnegnev/marcos_client)
   - [marcos_server](https://github.com/vnegnev/marcos_server)
   - [marcos_extras](https://github.com/vnegnev/marcos_extras)
   - [MaRGE](https://github.com/mriLab-i3M/MaRGE)

    Your folder structure should resemble the following: 
    ```plaintext
    parent_folder/
    ├── marcos_client/
    ├── marcos_server/
    ├── marcos_extras/
    └── MaRGE/
    ```


2. **Create and modify the following configuration files as needed**:

   - `local_config.py` in the `marcos_client` folder: This file contains information about the version of the Red Pitaya, its IP address (use assigned static IP), and the GPA board used in conjunction with the Red Pitaya.
   - `hw_config.py` in the `MaRGE/configs` folder: This file contains information about the scanner hardware. Also the IP address (use assigned static IP).
   - `sys_config.py` in the `MaRGE/configs` folder: This file contains settings for displaying the session windows in the GUI.
   - `units.py` int the `MaRGE/configs` folder: This file does not need to be modified.

    **NOTE 1**: These files may not initially exist in the cloned repositories, but you can find copies of them in their corresponding folder.
    
    **NOTE 2**: Currently, MaRGE requires a Red Pitaya configured with a fixed IP in the range 192.168.1.101/132. Dynamic IP address has been successfully tested under Linux, and under Windows with some bugs.

    
3. **Set up bash**: To do communication with server from the GUI, you need to set up the `bash_path` variable in the `hw_config.py` file.
   1. If running under Windows OS, you will need to install git_bash, and then set `bash_path = "directory/git_bash.exe"` in `hw_config.py`.
   2. If running under Ubuntu OS, set `bash_path = "gnome-terminal"`.
    
   4. **Install all the required modules to run MaRGE**, listed in the `requirements.txt` file:
   ```bash
   pip install -r requirements.txt

5. **Run MaRGE**: After making the necessary modifications to the configuration files, you can run the `main.py` file to launch MaRGE
   ```bash
   python main.py
   ```
   That's it! You should now have MaRGE up and running on your computer. Enjoy using it for your MRI research.

If you encounter any issues or have questions, please refer to the documentation or feel free to open an issue on the respective GitHub repositories for assistance.

# Issues

I found some issues when runing under linux. Here are some of them

**1. ERROR**

Error: qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, xcb.

**SOLUTION**

Install `libxcb-xinerama0` with `sudo apt install libxcb-xinerama0`.

**2. WARNING**

Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway

**SOLUTION**

Disabled Wayland by uncommenting `WaylandEnable=false` in the `/etc/gdm3/custom.conf`

Add `QT_QPA_PLATFORM=xcb` in `/etc/environment`