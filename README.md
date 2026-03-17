# FSS3D – Spectral Feature Subset Selection 3D
**A MATLAB GUI for 3D Geophysical Predictive Modeling by Spectral Feature Subset Selection**

### What is this repository for?
FSS3D is a MATLAB GUI for **3D geophysical predictive modeling** in mineral exploration. It implements **Spectral Feature Subset Selection (SFSS)**—an integrated workflow that combines 3D geophysical inversion, multivariate feature extraction (PCA/ICA), wavelet-based spectral decomposition, and genetic-algorithm optimization to select predictive spectral features and reconstruct 3D geological targets from multiple geophysical images. The methodology adds predictive value in areas without drill information compared to conventional 3D interpolation (e.g. kriging, direct 3D gridding).

This distribution is intended for **geologists and non-developer geophysics researchers**. **FSS3D is not free software:** it requires a valid **license file** tied to your computer’s MAC address. The application is provided as **P-code** (encrypted MATLAB) with **node-locked licensing**—one license per machine; the app will not run without a valid `FSS3D_license.lic` in the application folder.

**Please cite the software as:**
> Abbassi, B. (2024). FSS3D: Spectral Feature Subset Selection 3D – 3D Geophysical Predictive Modeling by Spectral Feature Subset Selection. GitHub. https://github.com/bahmanabbassi/FSS3D

**Scientific basis — please also cite when using FSS3D in research:**
- **PhD thesis:** Abbassi, B. (2018). *Integrated imaging through 3D geophysical inversion, multivariate feature extraction and spectral feature selection.* Thèse de doctorat, Université du Québec en Abitibi-Témiscamingue. https://depositum.uqat.ca/id/eprint/782/
- **Paper:** Abbassi, B., Cheng, L.-Z., Jébrak, M., and Lemire, D. (2022). 3D Geophysical Predictive Modeling by Spectral Feature Subset Selection in Mineral Exploration. *Minerals*, 12, 1296. https://doi.org/10.3390/min12101296

---

### System Requirements and Setup
* **Hardware:** Windows-based PC with at least **8 GB RAM**. More RAM allows larger 3D models. Fast storage (e.g. NVMe SSD) is recommended for large matrix operations.
* **Software:** FSS3D is distributed as **P-code** (`.p` files) and requires **MATLAB R2024a (24.1) or later** (fully optimized for R2025b).

**Required MATLAB Toolboxes:**
* Statistics and Machine Learning Toolbox  
* Optimization Toolbox  
* (Wavelet-related functionality uses the Yet Another Wavelet Toolbox — see Dependencies)

**Installation and license:**
1. Download or clone this repository to your preferred directory.
2. Obtain a **license file** (see [License file](#license-file) below). Save `FSS3D_license.lic` in the **same folder** as the FSS3D application (the folder containing the FSS3D program files).
3. In MATLAB, set that folder as the **Current Folder**.
4. Launch the GUI by typing `FSS3D` in the MATLAB Command Window.

**License file**  
FSS3D uses a **node-locked license** tied to your computer’s MAC address. At first run, if no valid license is found, a dialog will show your MAC address and instructions.  
- **Research use (free license):** The free license is intended **only for research**. Send your MAC address and a short description of your research to **bahman.abbassi@uqat.ca**. You will receive a free license; use in publications requires citation of the thesis and paper above.  
- **Commercial / industry use:** For commercial licensing, contact **Dr. Li-Zhen Cheng** at **li_zhen.cheng@uqat.ca**. Terms are set by UQAT.  
After you receive `FSS3D_license.lic`, place it in the application folder and restart FSS3D.

---

### Dependencies and Acknowledgments
FSS3D uses the following third-party components; please cite them when using the corresponding functionality.

* **Yet Another Wavelet Toolbox (YAWTB)**  
  Copyright (C) 2001–2002 by the YAWTB team. Original license headers are preserved in the relevant files. [YAWTB GitHub](https://github.com/jacquesdurden/yawtb).

* **PCA and ICA Package (MATLAB Central)**  
  Brian Moore (2026). PCA and ICA Package, MATLAB Central File Exchange. Retrieved March 16, 2026. [Link](https://www.mathworks.com/matlabcentral/fileexchange/38300-pca-and-ica-package)

---

### Quick User Manual
This section summarizes a typical workflow for using FSS3D for 3D geophysical predictive modeling. It is written for geologists and geophysicists who may not wish to modify the code. For detailed scientific background, see the thesis and paper cited above.

1. **Prepare your data**
   - **3D property models:** Invert your geophysical datasets (e.g. DC resistivity, IP chargeability, magnetic data, gravity) to obtain 3D property models on a common grid (same X, Y, Z). Save these models as MATLAB `.mat` files or other formats that you can easily load into MATLAB.
   - **Borehole / drillhole targets:** Prepare a table or file containing drillhole information with at least X, Y, Z and a target value (e.g. ore grade, mineralization indicator, or lithology code). These can be stored as MATLAB variables or as delimited text/CSV that you import into MATLAB before launching FSS3D.
   - **Coordinate system:** Ensure that the borehole coordinates are expressed in the same coordinate system and units as the 3D property models so they can be correctly interpolated to the grid.

2. **Start FSS3D**
   - **License:** Make sure the file `FSS3D_license.lic` is present in the application folder (the folder that contains the FSS3D P-code files). If it is missing or invalid, FSS3D will display a dialog with your MAC address and instructions for obtaining a license.
   - **Launch:** Start MATLAB, set the FSS3D folder as the **Current Folder**, and type `FSS3D` in the Command Window. The main interface will open if the license is valid.

3. **Load 3D property models and targets**
   - In the data/target section of the GUI, load your 3D property grids (e.g. resistivity, chargeability, susceptibility). Each model should correspond to one physical property on the same grid.
   - Load borehole targets (XYZ + target value). FSS3D will interpolate these points onto the 3D grid to create a target volume that is used for training and validation of the predictive model.
   - Check visually that the target volume and the property models align correctly in space.

4. **Configure spectral feature extraction**
   - Go to the **Spectral Feature Extraction** tab. Choose which property models to use as inputs and configure the PCA/ICA options (e.g. whether to apply PCA first, the number of independent components, maximum iterations, convergence threshold).
   - Set the number of continuous wavelet transform (CWT) features and other wavelet parameters to control the spectral decomposition of the property models.
   - Run the spectral decomposition. FSS3D will build a large library of spectral features (spectral images) that encode the multiscale response of the input geophysical models.

5. **Run feature subset selection (SFSS)**
   - Open the **Feature Subset Selection** tab. Here, you configure the genetic algorithm used to pick a small subset of spectral features that best predicts the target volume.
   - Specify key GA parameters (e.g. population size, number of generations, crossover/mutation settings) according to the complexity of the problem and the size of the feature library.
   - Start the optimization. The algorithm evaluates many candidate subsets and returns an optimal or near‑optimal set of features that provides the highest predictive performance while keeping the model compact.

6. **Inspect predictive models and export results**
   - Use the 3D visualization tools to inspect the selected spectral features, the predicted target volume, and the original property models together with borehole traces.
   - Examine how the predicted mineralization or geological domains extend away from drilled areas and compare them with known geology.
   - Save MATLAB figures or export the relevant variables (e.g. selected feature indices, predicted 3D target model) for further analysis, mapping, or integration with other modeling and decision‑making workflows.

### Using the Interface
The FSS3D interface is organized into tabs for data loading, feature extraction, and feature selection.

#### Data and targets
* Load your 3D geophysical property models (e.g. from cooperative inversion: resistivity, chargeability, susceptibility) and define the 3D grid (X, Y, Z).
* **Target data:** Use the Target panel to load borehole or drill data (e.g. XYZ + grade or lithology). You can add targets as point data; the app supports natural-neighbor interpolation and smoothing to build 3D target volumes for training and validation.

#### Spectral feature extraction
* **Spectral Feature Extraction** uses PCA/ICA (from the Brian Moore package) and wavelet-based decomposition (YAWTB) to build spectral features from the 3D property models.
* Configure the number of CWT features, ICA iterations, and convergence settings. Options include merging inputs and choosing PCA and/or ICA (nICA, kICA) for dimensionality reduction and source separation.

#### Spatial feature extraction
* Set the **number of features** for spatial feature extraction used in the predictive pipeline.

#### Feature subset selection
* **Feature Subset Selection with Genetic Algorithm Optimization** selects a small subset of spectral features that best predict the geological target. Configure the genetic algorithm (population, generations, etc.) and run the optimization. Results support 3D predictive modeling in areas without drill data.

#### Outputs and visualization
* The app supports 3D visualization of voxel models, borehole traces, and predicted targets. Export and save results as needed for interpretation and reporting.

---

### Input / Output Formats
* **Input:** 3D geophysical property grids and point data (e.g. XYZ borehole data). Common formats include MATLAB `.mat` and delimited text/CSV. Coordinate and spacing conventions follow the 3D grid defined in the app.
* **Output:** 3D predicted targets, selected feature subsets, and visualizations (e.g. MATLAB figures and saved 3D views) for use in mineral exploration workflows.

---

### Contact & License
**Lead Developer:** Bahman Abbassi (bahman.abbassi@uqat.ca)  
**Principal Investigator:** Li-Zhen Cheng  
**Affiliation:** Institut de Recherche en Mines et en Environnement (IRME), Université du Québec en Abitibi-Témiscamingue (UQAT)

**FSS3D is not free software.** Use of the application requires a valid, node-locked license (MAC address). The free license is intended **only for research**; request it from the lead developer. For **commercial licensing**, users must contact **Dr. Li-Zhen Cheng** (UQAT). Redistribution or modification of the distributed P-code is not permitted. This program is provided **without any warranty**.

This repository contains the **licensed P-code distribution** for end users. Developers who wish to work on the pipeline use the full source (including `.mlapp`) from the separate **Program - Dev** repository or folder.
