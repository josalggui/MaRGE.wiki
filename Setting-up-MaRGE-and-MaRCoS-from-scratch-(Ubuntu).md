# MaRGE and MaRCoS installation from scratch (Ubuntu)

## Index
1. Requirements
   1. Software requirements
   2. Hardware and Network requirements
2. Set up MaRGE
   1. Install MaRGE from PyPI
   2. Install MaRGE from source
   3. Minimal Hardware Configuration
3. Guided set up of MaRCoS Server, MaRCoS Client, and Tyger (Only for Ubuntu)
4. Set up MarCoS Server
5. Set up Client
   1. Configure a static IP address
   2. Set up Tyger

## 1. Requirements

### i. Software Requirements

| Component | Requirement Level | Tested Version(s)                                    | Notes |
|-----------|------------------|------------------------------------------------------|-------|
| Operating System | Required | Ubuntu 22.04 LTS, Ubuntu 24.04 LTS, Ubuntu 26.04 LTS | Officially tested platforms |
| Python | Required | 3.12, 3.13, 3.14                                     | Other Python 3 versions may work but have not been tested |
| pip | Required | The one corresponding to the Python version          | Required for installing Python packages |
| venv | Required | The one corresponding to the Python version          | Required for creating virtual environments |
| git | Required | Any recent version                                   | Required for cloning repositories and installing some dependencies |
| Qt Runtime Libraries | Required | Ubuntu packages                                      | Required for the graphical user interface |
| GNOME Terminal | Recommended (Ubuntu 26.04) | Any recent version                                   | Recommended instead of Ptyxis due to connection issues observed during testing |

Install the required packages on Ubuntu:

```bash
sudo apt install git python3-pip python3-venv
```

Install the required Qt runtime libraries:
```bash
sudo apt update
sudo apt install -y \
    libxcb-cursor0 \
    libxcb-xinerama0 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-render-util0 \
    libxkbcommon-x11-0 \
    libxcb-randr0 \
    libxcb-shape0 \
    libxcb-xfixes0 \
    libgl1 \
    libegl1
```

Recommended (Ubuntu 26.04):

```bash
sudo apt install gnome-terminal
```
---

### ii. Hardware and Network Requirements

| Component | Status | Notes |
|-----------|---------|-------|
| Red Pitaya board | Required | Target hardware for MaRGE |
| MicroSD card | Required | Used to flash and boot the Red Pitaya image |
| Ethernet port | Required | Available Ethernet port on the host computer |
| Internet connection | Required during installation | Needed to download dependencies and complete the setup process |

## 2. Set up MaRGE
### i. Install MaRGE from PyPI

MaRGE is available on PyPI, making it easy to install with `pip`.
This option is ideal for users who want to use the existing sequences and toolkits.
If you plan to customize or add sequences, modify the GUI, or develop new features, proceed to the next section.
 
1. Go to your project folder and create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install marge-mri
   ```bash
   pip install marge-mri==1.0.0b2
   ```

3. Launch the GUI from terminal:
   ```bash
   marge-mri
   ```
   
4. Go to **Minimal Hardware Configuration** section


### ii. Install MaRGE from Source
Installing MaRGE from source is recommended for users who want full control over the codebase.  
This option allows you to modify existing sequences, extend the GUI, contribute new features, or adapt MaRGE to your specific workflows.
Note that the commands indicated here for Windows run on **GitBash**, not in PowerShell.

1. Go to the folder where you want to create the project and clone the repo
   ```bash
   git clone https://github.com/josalggui/MaRGE.git
   ```

2. Go into the created `MaRGE` folder. Create and activate a virtual environment.
Then, add the current folder (MaRGE) to Python's module search path:
   ```bash
   cd MaRGE
   python3 -m venv venv
   source venv/bin/activate
   export PYTHONPATH=$(pwd)
   ```

3. Install requirements
   ```bash
   pip install -r requirements.txt
   ```
4. Go into `MaRGE/marge` folder and run the `main.py`.
   ```bash
   cd marge
   python3 main.py
   ```

5. Go to **Minimal Hardware Configuration** section

### iii. Minimal Hardware Configuration
After running MaRGe by the first time, you have to do a minimal configuration of the session and hardware
to access the main window. This implies:

1. Go to `Session` tab and create a `Project` and a `Study`.
![](images/conf_01_session.png)
2. Go to `Console` tab and add the IP address in the available text box for the Red Pitaya, then click `Save`.
![](images/conf_02_console.png)
3. Go to `Gradients` tab and click `Save`.
![](images/conf_03_gradients.png)
4. Go to `RF` tab and add a new RF coil using the text boxes available, then click `Save`.
![](images/conf_04_rf.png)
5. Go to `Others` tab and write the name of your terminal on the Bash path. You can also configure your Tyger credentials if you want.
![](images/conf_05_others.png)

For tyger configuration:

| Parameter | Example 1                               | Example 2                 |
|-----------|-----------------------------------------|---------------------------|
| Tyger server | `ssh://user@<IP>:22/opt/tyger/api.sock` | `https://i3m.tyger.cloud` |
| Tyger batch size | `200`                                   | `1000` |
| SNRAware version | `Local`                                 | `TEP` |
| Docker for distortion correction | `ghcr.io/mrilab-i3m/rare-recon:v1`      | `ghcr.io/teresaguallartnaval/dist_corr_tyger:v1`|

Replace `<IP>` with the IP address of the server running Tyger.

> For detailed information about Tyger installation, server configuration, reconstruction workflows, and advanced usage, see the [Advanced Reconstruction with Tyger](https://github.com/josalggui/MaRGE/wiki/Advance-reconstruction-with-Tyger) guide.

> More details here: [Hardware Configuration Guide](https://github.com/josalggui/MaRGE/wiki/Hardware-configuration-new).

> The default terminal for Ubuntu 26.04 is `Ptyxis`, it is recommended to install and use `gnome-terminal` 

## 3. Guided set up of MaRCoS Server, MaRCoS Client, and Tyger (Only for Ubuntu)

This is the recommended setup method for Ubuntu users installing MaRCoS from scratch.
The `marcos_install.sh` script guides the complete installation and configuration process, including the Red Pitaya SD card, the MaRCoS server, the host computer network configuration, the MaRCoS client, and Tyger. 
This procedure is intended for new Red Pitaya setups and new MaRCoS installations on Ubuntu. 
The procedure described here has been developed and tested on Ubuntu systems. Other Linux distributions may not be compatible. Windows and macOS are not supported by this guided setup.
After completing this section, Sections 4 and 5 do not need to be followed manually. Those sections are provided for manual setup procedures or for troubleshooting specific parts of the installation.


The script performs the following steps:

1. Downloads the Red Pitaya OS image, when it is not already present.
2. Extracts the image archive, when needed.
3. Writes the image to the SD card.
4. Mounts the SD card root partition.
5. Sets a static IP address for the Red Pitaya.
6. Optionally configures the host computer Ethernet interface.
7. Updates the Ethernet configuration of the client computer.
8. Removes old SSH keys associated with the Red Pitaya and adds the new one.
9. Installs and configures the MaRCoS server on the Red Pitaya.
10. Installs Tyger on the host computer.

### i. Run the guided installer

There are three ways to access the `marcos_install.sh` script:

1. When MaRGE is already installed on the computer, the script can be located inside the `marge` folder.

2. The script can be downloaded from this  
   [link](https://upvedues-my.sharepoint.com/:x:/g/personal/joalgui2_upv_edu_es/ERXa7bjXsyZBsiSNB4lOBPkBLwz1MPl9lsJeQ6DPvqkGaQ?download=1).

3. The installer can be launched from the MaRGE GUI by clicking the <img src="images/icons/redpitaya.png" width="15" height="15"> button located in the MaRCoS toolbar.  
   This option is available only when the hardware has already been configured in MaRGE.

For options 1 and 2, a terminal must be opened in the folder containing the script. The script must be executed with administrator permissions:

```bash
sudo ./marcos_install.sh
```

### ii. Follow the terminal instructions

The installer guides the full process, from inserting the SD card into the computer to installing the MaRCoS server on the Red Pitaya.

The terminal instructions cover the configuration of:

1. The Red Pitaya SD card.
2. The Red Pitaya static IP address.
3. The host computer Ethernet interface.
4. The SSH connection.
5. The MaRCoS server.
6. The MaRCoS client configuration.
7. Tyger on the host computer.

![button](images/marcos_install_2.png)

### iii. Important warnings

Before running the script, the following points must be considered:

1. The script modifies the Ethernet configuration of the host computer.  
   A backup of the previous configuration is created in `/etc/netplan`.

2. The script updates the SSH configuration associated with the Red Pitaya.  
   The ownership of `.ssh/known_hosts` changes after running the script with `sudo`.

3. The script writes an operating system image to the selected SD card.  
   The correct storage device must be selected, because its contents will be overwritten.

This script must be run under the user’s own responsibility.

## 4. Set up MaRCoS Server

This section describes the manual setup of the MaRCoS server on the Red Pitaya.
It includes preparing the SD card, flashing the Red Pitaya image, and assigning a static IP address to the Red Pitaya Ethernet interface. 
This manual procedure is only required when the guided installer described in Section 3 is not used. 
At the end of this section, the Red Pitaya server IP address should be fixed to `192.168.1.101`.

### i. Prepare the SD card image

1. Insert the SD card into the computer SD card slot.

2. Download the compressed SD image from this
[link](https://upvedues-my.sharepoint.com/:x:/g/personal/joalgui2_upv_edu_es/ER5En2Nm7YpAnkEvSG87J98BL1wH4LZHpa4ZUyKQED5-xA?download=1).

3. Extract the SD image:

   ```bash
   tar -xvf sdimage-bootpart-202004030120-mmcblk0.direct.tar.bz2
   ```

4. Flash the SD image into the SD card:

   ```bash
   sudo dd if=./sdimage-bootpart-202004030120-mmcblk0.direct of=/dev/mmcblk0 bs=1M && sync
   ```

   In this command, `/dev/mmcblk0` corresponds to the SD card device.
This device name may be different depending on the computer. 
Before running the command, the correct SD card device must be identified carefully, because the selected device will be overwritten.

### ii. Configure the Red Pitaya static IP address

1. Mount the SD card and access the `/etc/network` folder inside the SD card root partition.

2. Open the `interfaces` file:

   ```bash
   sudo nano interfaces
   ```

3. Replace the `# Wired or wireless interfaces` section with the following content:

   ```yaml
   # Wired or wireless interfaces
   auto eth0
   iface eth0 inet static
      address 192.168.1.101
      netmask 255.255.255.0
      gateway 192.168.1.1
   ```

4. Save the file and exit the editor.

5. Safely remove the SD card from the computer.

6. Insert the SD card into the Red Pitaya.

After completing these steps, the Red Pitaya MaRCoS server will use the static IP address `192.168.1.101`.

## 5. Set Up the Client Computer

The client computer must be configured with a static IP address on the Ethernet interface connected to the Red Pitaya. This can be done either through the Ubuntu graphical interface or from the terminal.

### i. Configure a Static IP Address

#### Option 1: Using the Ubuntu Graphical Interface

Recent Ubuntu releases allow network interfaces to be configured directly from the graphical settings application.

1. Connect the Red Pitaya to the computer using an Ethernet cable.
2. Open **Settings → Network** and locate the Ethernet interface.

   ![](images/ethernet_Ubuntu_26_04_LTS/2026-06-07%2007-44-50.png)

3. Click the configuration button corresponding to the Ethernet interface.

   ![](images/ethernet_Ubuntu_26_04_LTS/2026-06-07%2007-47-33.png)

4. Open the **IPv4** tab and select **Manual** configuration.
5. Configure the interface as follows:

   | Parameter | Value |
   |-----------|--------|
   | Address | 192.168.1.100 |
   | Netmask | 255.255.255.0 |
   | Gateway | 192.168.1.1 |

   ![](images/ethernet_Ubuntu_26_04_LTS/2026-06-07%2007-48-02.png)

   > The IP address shown above is only an example. Any static IP address within the same subnet as the Red Pitaya can be used.

---

#### Option 2: Using Netplan

1. Open the Netplan configuration directory:

   ```bash
   cd /etc/netplan
   sudo nano 01-network-manager-all.yaml
   ```

2. Edit the file and replace `your_ethernet_interface` with the name of the Ethernet interface connected to the Red Pitaya.

   ```yaml
   network:
     version: 2
     renderer: NetworkManager
     ethernets:
       your_ethernet_interface:
         dhcp4: no
         addresses: [192.168.1.100/24]
         gateway4: 192.168.1.1
         nameservers:
           addresses: [8.8.8.8, 8.8.4.4]
   ```

3. Apply the configuration:

   ```bash
   sudo netplan try
   ```

4. Confirm the changes when prompted.

5. Verify the configuration:

   ```bash
   ip addr
   ```

   The Ethernet interface should be assigned the configured static IP address.

---

### ii. Install Tyger

Download the latest Linux release of Tyger:

```bash
wget -q https://github.com/microsoft/tyger/releases/latest/download/tyger_linux_x86_64.tar.gz
```

Extract the archive and install the executable:

```bash
tar -xvzf tyger_linux_x86_64.tar.gz
sudo cp tyger /usr/local/bin
```

Verify the installation:

```bash
tyger --version
```

---

### Configure Tyger in MaRGE

Open the session configuration window and configure Tyger as follows:

| Parameter | Example 1                               | Example 2                 |
|-----------|-----------------------------------------|---------------------------|
| Tyger server | `ssh://user@<IP>:22/opt/tyger/api.sock` | `https://i3m.tyger.cloud` |
| Tyger batch size | `200`                                   | `1000` |
| SNRAware version | `Local`                                 | `TEP` |
| Docker for distortion correction | `ghcr.io/mrilab-i3m/rare-recon:v1`      | `ghcr.io/teresaguallartnaval/dist_corr_tyger:v1`|

Replace `<IP>` with the IP address of the server running Tyger.

> For detailed information about Tyger installation, server configuration, reconstruction workflows, and advanced usage, see the [Advanced Reconstruction with Tyger](https://github.com/josalggui/MaRGE/wiki/Advance-reconstruction-with-Tyger) guide.