# Advance reconstruction with Tyger
From release v1.0.0, MaRGE have compatibility with [Tyger](https://microsoft.github.io/tyger/).
The open-source toolkit from Microsoft to stream signal data to  and from remote compute for on-demand processing.

The MaRGE–Tyger integration enables seamless execution of remote reconstruction and processing pipelines directly within the MaRGE workflow. Its architecture, illustrated in next figure, is designed to bridge local data acquisition with scalable remote computation, allowing users to leverage containerized processing resources without disrupting the standard scanning procedure.

![](images/tyger2.png)

In this integration, native MaRGE raw data files are first converted locally from the proprietary .mat format into the open MRD (Magnetic Resonance Data) standard. Alongside the converted dataset, MaRGE generates a .yaml configuration file that specifies the selected reconstruction or processing pipeline and defines all required inputs. These parameters are configured directly within the MaRGE graphical environment, ensuring consistency between acquisition settings and remote execution.

The MRD dataset and corresponding configuration file are then streamed to a remote computing resource via Tyger. The requested pipeline is executed inside a Docker container, ensuring reproducibility and environment isolation. When deployed in a cloud environment (e.g., Azure), the required container image can be dynamically retrieved from a public registry; alternatively, it may be pre-deployed on a designated remote node. Upon completion of processing, the reconstructed data are streamed back to the local system and automatically integrated into the MaRGE interface.

## Capabilities

The MaRGE–Tyger integration extends the standard acquisition workflow with advanced remote and model-based processing features. The current implementation supports the following capabilities:

- **Streaming of high-demanding tasks**  
  Computationally intensive reconstruction and processing pipelines can be offloaded to remote computing resources through Tyger. 
  Raw MRD datasets and their associated configuration files are streamed for execution within containerized environments, enabling scalable performance without impacting local scanner operation.

- **SNRAware processing using the local model**  
  The framework supports [SNRAware](https://github.com/microsoft/SNRAware) reconstruction strategies that leverage a locally available noise model. 
  This improves robustness and reconstruction quality under varying noise regimes.

- **Reconstruction with prior knowledge of the magnetic field**  
  Reconstruction pipelines can incorporate prior information about the magnetic field distribution. By integrating field knowledge into the processing stage, the system enables improved correction of field-related distortions and enhanced image fidelity.

## Requirements

The requirements for using tyger reconstruction and tyger denoising with snraware are the following:
- **GPU**. When running tyger in a local computer, a GPU NVidia 5060 has been tested as a good enough GPU for performing both reconstruction and denoising with aproximate time of 2 min. 
- The corresponding nvidia toolkit, drivers and CUDA version for the GPU that will be used. 
- If using it in local, having Docker installed and running is mandatory.
- **SSH** installed and running on the satellite PC for remote access. Not needed if the same PC is used for both acquisition and processing.
- **Ubuntu 20.04 or later** on any PC running Tyger. The installation instructions in this guide are Ubuntu-specific.
- **Network connectivity**: a stable internet connection for TEP cloud use, or a dedicated Ethernet link between the scanner PC and the satellite GPU node for local setups.
- **Minimum 16 GB RAM** recommended for the GPU reconstruction node, particularly when running deep learning models or iterative reconstructions.
- **Python 3.10 or later** up to v1.0.0b3
- **Python 3.12 or later** from v1.0.0b4
 
## Integration
The integration supports both acquisition-time and post-processing workflows. Within the acquisition interface, authenticated access to Tyger services is provided through the graphical interface, and users can select the desired processing pipeline prior to sequence execution. Reconstruction results are returned and displayed automatically as part of the acquisition output, requiring no additional intervention beyond launching the scan. To prevent disruption of scanner operation, MaRGE supports parallel execution: new sequences may be initiated while previously acquired datasets are being transmitted or reconstructed remotely.
 
In addition to real-time acquisition workflows, Tyger functionality is also accessible from the post-processing interface. Users can apply remote pipelines to previously acquired raw datasets through a dedicated Tyger tab, extending the same remote execution capabilities beyond the live scanning context.
 
All features described here are implemented in the current version of the MaRGE repository.
 
<img src="images/tyger3.png" width="700" alt="MaRGE-Tyger post-processing interface">
 
## Configuration
- **Tyger server**: address of the server where processing will take place. It may be a Tyger TEP server URL, a remote satellite PC, or the local computer itself. For local or satellite use, the format is `ssh://user@<IP>:22/opt/tyger/api.sock`.
- **Tyger batch size**: batch size used for image reconstruction with prior knowledge. When using the Docker image for distortion correction (`ghcr.io/teresaguallartnaval/dist_corr_tyger:v1`), the batch size sets the amount of data transferred per iteration. A larger value is faster but may overflow GPU memory depending on the image size to process. For an Nvidia 5060 the range would go between 200 and 500. For Tyger TEP the batch size is usually set to 1000. 
- **SNRAware version**: `None`, `Local`, or `TEP`, according to the SNRAware version to use.
- **Docker for distortion correction**: name of the Docker image to use for distortion correction (e.g. `ghcr.io/teresaguallartnaval/dist_corr_tyger:v1`). This is a Docker image name, not a path to a local Dockerfile.
 
<img src="images/tyger1.png" width="550" alt="Configuration Menu">
 

## Working with tyger TEP
### Running reconstruction in Tyger TEP

Tyger TEP (Technology Evaluation Program) provides access to cloud computing resources hosted on Microsoft Azure. Experiments connect to an NVIDIA GPU rack hosted online.
 
To run a reconstruction through Tyger TEP:
 
1. **Authenticate** with the TEP server using the Tyger login button in the MaRGE graphical interface. Valid TEP credentials provided by Microsoft are required.

<img src="images/tygerLogo.png" width="500" alt="Tyger logo">

2. **Select the desired pipeline** from the Tyger tab in MaRGE. For SNRAware denoising, set the **SNRAware version** to `TEP`. 
3. **Run the sequence** normally, implemented for both Rare_PyPulseq and Rare_DoubleImage. MaRGE will automatically convert the raw data to MRD format, generate the YAML configuration file, and stream both to the TEP server.
4. The reconstructed data will be returned and displayed in the MaRGE interface automatically upon completion.
 
Parallel execution is supported: new sequences can be launched while previous datasets are being transmitted or reconstructed remotely, avoiding idle scanner time.

### Running reconstruction in a local server

A local satellite PC equipped with a GPU can be used as the Tyger compute node instead of cloud infrastructure. The remote PC must have Tyger installed and configured (see [Installation](#installation)).
 
Once the remote PC is set up, connect from the scanner PC via SSH:
 
```bash
tyger login ssh://user@<REMOTE_IP>:22/opt/tyger/api.sock
```
 
For example, if the remote PC has IP `192.168.10.2`:
 
```bash
tyger login ssh://user@192.168.10.2:22/opt/tyger/api.sock
```
 
Verify the connection:
 
```bash
tyger run list
```
 
Empty brackets `[]` indicate a successful connection with no prior runs. Once connected, the workflow within MaRGE is identical to the TEP workflow: select the pipeline from the Tyger tab and execute the sequence normally.

### Running SNRAware open-source or Tyger TEP

SNRAware open-source denoising uses the `large` model from the set of pre-trained models publicly released by Microsoft on their [SNRAware GitHub repository](https://github.com/microsoft/SNRAware). This model was trained exclusively on high-field MRI data using SNR-unit normalization and is directly applicable to low-field acquisitions.
 
The Docker image will be automatically set when choosing between Local or TEP in the configuration Menu for the SNRAware version. The Local option will run the model large, and the TEP option will run the full Microsoft SNRAware model.
If the Local option is selected, the Docker image encapsulating the SNRAware repository together with a MaRGE-compatible interface wrapper is:
 
```
ghcr.io/mrilab-i3m/snraware_local:v1
```

If it's the first time running the model it will take some time to execute. That is because the image will be first downloaded, if not in the local PC, and then executed.

When using TEP, the SNRAware denoising model is provided by Microsoft Research and executed on the TEP cloud infrastructure. The workflow is equivalent to the open-source version described above, with the difference that the model runs on the remote Azure GPU rather than on a local node.
 
In MaRGE, set the **SNRAware version** to `TEP` in the Tyger tab. Authenticated access to the TEP server is required

### Reconstruction with prior-knowledge

Distortion correction through conjugate-phase (CP) reconstruction requires prior knowledge of the B₀ magnetic field distribution of the scanner. This field map is obtained using the **SPDS** (Single-Point Double-Shot) sequence, which is integrated as a dedicated sequence within MaRGE.
The Docker image must be stablished at the Configuration tab for tyger. As for now two options are available:

```
ghcr.io/teresaguallartnaval/dist_corr_tyger:v1
```
```
ghcr.io/mrilab-i3m/rare-recon:v1
```


**Workflow:**
 
1. **Acquire the B₀ field map** using the SPDS sequence in MaRGE. Following acquisition, MaRGE automatically fits the field map with a polynomial model and stores the result in a text file.
2. **Enable distortion correction** in the MaRGE Tyger tab. Select the stored B₀ field map file (`.txt`) in the corresponding field, saved at MaRGE/marge/b0_maps/fits.

![tygerRAREppSettings.png](images/tygerRAREppSettings.png)

3. Run the RARE sequence. MaRGE will include the field map as an additional input in the YAML configuration and stream it to the compute node alongside the MRD dataset.
4. The CP reconstruction is executed remotely and the corrected image is returned to MaRGE.
 
The B₀ field map can be reused across multiple acquisitions as long as scanner conditions remain stable, without needing to repeat the SPDS mapping.
 
Distortion correction can be combined with denoising by enabling both options simultaneously in the Tyger tab. In this case, denoising is always applied first, as it relies on normalization of the input data to SNR units — a step that cannot be accurately performed after the distortion correction transform has modified the noise background.

## Installation 

This section covers the installation of all required software components for running Tyger reconstructions. Two scenarios are addressed: **local execution** (reconstruction performed on the same PC as the scanner) and **remote execution** (reconstruction offloaded to a separate satellite PC connected via Ethernet). For the latest and most up-to-date Tyger installation instructions, refer to the [official Tyger documentation](https://microsoft.github.io/tyger/).
 
### Both PCs (scanner PC and remote reconstruction PC)
 
#### Install Tyger CLI
 
Download the latest release from:
 
```
https://github.com/microsoft/tyger/releases
```
 
Download the `tyger_linux_x86_64.tar.gz` file. In a terminal, navigate to the downloads folder and run:
 
```bash
tar -xvzf tyger_linux_x86_64.tar.gz
sudo cp tyger /usr/local/bin
```
 
Verify the installation:
 
```bash
tyger --version
```
 
---
 
### Remote PC (GPU reconstruction node)
 
#### Install NVIDIA drivers and CUDA toolkit
 
If NVIDIA drivers are not yet installed:
 
```bash
sudo apt install nvidia-cuda-toolkit
sudo apt-get update
sudo apt-get install -y nvidia-driver-570-open
sudo reboot
```
 
> **Note:** A reboot is mandatory to activate the drivers. The commands above install the `570-open` driver, which has been tested with an NVIDIA GeForce RTX 5060 Ti. For a different GPU, first list available drivers with:
> ```bash
> sudo ubuntu-drivers list --gpgpu
> ```
> Then install automatically (letting the system choose the best driver):
> ```bash
> sudo ubuntu-drivers install
> ```
> Or install a specific version (e.g., 570):
> ```bash
> sudo ubuntu-drivers install nvidia:570
> ```
 
#### Install Docker
 
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
apt-cache policy docker-ce
sudo apt install docker-ce
sudo systemctl status docker
```
 
The last command should show Docker with status `running`.
 
Allow running Docker without `sudo`:
 
```bash
sudo usermod -aG docker $USER
newgrp docker
groups
```
 
Verify Docker works correctly:
 
```bash
docker run --rm hello-world
```
 
#### Enable GPU support in Docker
 
**1. Add NVIDIA container repository:**
 
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /etc/apt/keyrings/nvidia-container-toolkit.gpg
sudo chmod a+r /etc/apt/keyrings/nvidia-container-toolkit.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/etc/apt/keyrings/nvidia-container-toolkit.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list > /dev/null
```
 
**2. Install NVIDIA container toolkit:**
 
```bash
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```
 
**3. Restart Docker:**
 
```bash
sudo systemctl restart docker
```
 
**4. Additional configuration (required if the GPU test fails):**
 
```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```
 
**Test GPU access in Docker:**
 
```bash
docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
```
 
#### Pull required Docker images
 
```bash
docker pull ghcr.io/mrilab-i3m/snraware_local:v1
docker pull ghcr.io/mrilab-i3m/rare-recon:v1
```
 
#### Configure Tyger server
 
Create the Tyger working directory:
 
```bash
sudo mkdir -p /opt/tyger
sudo chown -R "$(id -u):$(id -g)" /opt/tyger
```
 
> **Important:** The `chown` step is required to avoid permission conflicts in the following steps, which are incompatible with `sudo`.
 
Create the configuration file:
 
```bash
tyger config create -f /opt/tyger/config.yml
```
 
In the interactive prompt, select **Docker** as the deployment environment (first option) and press Enter to accept the defaults for the remaining options.
 
Install the Tyger API:
 
```bash
cd /opt/tyger
tyger api install -f config.yml
```
 
Verify the installation and login:
 
```bash
export TYGER_SOCKET_PATH=/opt/tyger/api.sock
tyger login --local
tyger run list
```
 
Empty brackets `[]` confirm a successful setup. **For local-only use (reconstruction on the scanner PC itself), configuration ends here.**
 
#### Configure SSH (for access from the scanner PC)
 
Install and enable the SSH server:
 
```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```
 
#### Configure static Ethernet IP
 
Identify the available network interfaces:
 
```bash
ip a
```
 
Select the Ethernet interface to use (e.g., `enp4s0`) and assign a static IP within the same subnet as the scanner PC. For example:
 
```bash
sudo ip addr flush dev enp4s0
sudo ip addr add 192.168.10.2/24 dev enp4s0
sudo ip link set enp4s0 up
```
 
Verify:
 
```bash
ip a show enp4s0
```
 
IP addresses and subnet masks can also be set manually through the Ubuntu network configuration GUI.
 
---
 
### Scanner PC — connecting to the remote reconstruction PC
 
#### Configure Ethernet IP
 
Identify the Ethernet interface on the scanner PC and assign a static IP in the same subnet as the remote PC:
 
```bash
sudo ip addr flush dev <INTERFACE>
sudo ip addr add 192.168.10.1/24 dev <INTERFACE>
sudo ip link set <INTERFACE> up
```
 
#### Verify connectivity between both PCs
 
From the scanner PC:
 
```bash
ping -c 4 192.168.10.2
```
 
From the remote PC:
 
```bash
ping -c 4 192.168.10.1
```
 
#### Set up passwordless SSH
 
Passwordless SSH is required for Tyger to connect to the remote node without user intervention. On the **scanner PC**, generate an SSH key pair and copy the public key to the remote PC:
 
```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id user@192.168.10.2
```
 
Press Enter for all prompts (no passphrase). Verify the connection from the scanner PC:
 
```bash
ssh user@192.168.10.2
```
 
#### Login to the remote Tyger server
 
```bash
tyger login ssh://user@192.168.10.2:22/opt/tyger/api.sock
```
 
Verify:
 
```bash
tyger run list
```
 
The scanner PC is now connected to the remote Tyger server and ready to stream reconstruction jobs.
 
