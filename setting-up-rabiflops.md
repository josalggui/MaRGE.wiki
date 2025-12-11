# Step-by-Step Guide to Configuring RabiFlops for Autocalibration

## 1. Estimating Antenna Efficiency (Optional)

To get an initial estimate of the antenna efficiency, you can use a **pick-up coil** placed inside your solenoid RF coil.

**Important Notes:**  
- The pick-up loop area and number of turns must be known.  
- In this example, a 2-turn pick-up loop with a diameter of 1.6 cm is used (see illustration below).  

![](images/rabiflops_02.png)

### Measuring S21 with a VNA

1. Tune and match your solenoid RF coil to 50 Ω at the desired frequency. Ensure the coil is inside your scanner.  
2. Connect the solenoid to **Port 1** of the Vector Network Analyzer (VNA).  
3. Connect the pick-up loop to **Port 2** of the VNA.  
4. Measure the **S21** parameter.

The setup is illustrated below:  

![Measurement Setup](images/rabiflops_01.png)

### Estimating RF Solenoid Efficiency

The RF solenoid efficiency ($\varepsilon$) can be estimated as:

$$
\varepsilon = \frac{\sqrt{2} \cdot R_L}{2\pi \cdot f \cdot n \cdot S} \cdot S_{21}
$$

Where:  
- $R_L$ is the load resistance (50 Ω)  
- $n$ is the number of turns of the pick-up loop  
- $S$ is the surface area of the pick-up loop  
- $S_{21}$ is the transmission coefficient (linear scale) 

Once you have your first rough estimation of the RF coil efficiency, add a new coil to the `RF` tab of the session window.

---

## 3. Selecting the RabiFlops Sequence  
In the Main window, select the `RabiFlops` sequence from the sequence list in the `Custom` tab.

If you have a prior estimate of the antenna efficiency, it can help determine appropriate input parameters for the sequence.  

