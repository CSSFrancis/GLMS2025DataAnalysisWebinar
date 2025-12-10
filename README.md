# 2025-2026 GLMS Data Analysis Workshop Series

Training material used during the 2025-2026 HyperSpy Data Analysis Series. 
## ✨ Try it in your browser ✨

While we recommend downloading this repository and running the code locally (since that will be how you use
HyperSpy on your own data), you can use the following link to interactively run these tutorial files
in your web browser during the course.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/hyperspy/MM2025_HyperSpy_Workshop/HEAD)

Otherwise, follow the [Software Installation](#software-installation) section to download the files and install HyperSpy.

## Agenda

- **Day 1: Introduction to HyperSpy  (1:30) 12/12/2025**
  - Short introduction to HyperSpy, history and people (15 min)
  - Exploring Data Structures in HyperSpy Basics of Class, metadata (15 min)
  - Loading and visualizing data (30 min)

The numbered activities correspond to the tutorials in the folders of this repository.

## Instructors

- Carter Francis (Direct Electron)

## Software installation

To use the Jupyter Notebooks in this repository, you need to install some software packages first. Installation instructions for beginners and advanced users can be found below.


### Simple installation instructions (best for Python beginners)

The easiest way to install all the software required to run the Jupyter Notebooks in this repository is to [install the HyperSpy Bundle](https://hyperspy.org/hyperspy-bundle/install.html), which can be downloaded from [here](https://github.com/hyperspy/hyperspy-bundle/releases/latest).


### Advanced installation instructions (for advanced users)

If you prefer to customize your installation, we suggest installing a conda distribution (we suggest [MiniForge](https://github.com/conda-forge/miniforge)) and install all the required Python packages in a dedicated environment executing the following commands in a terminal (the conda prompt in Windows):


```bash
conda install nb_conda_kernels jupyterlab start_jupyter_cm ipympl -c conda-forge
conda create -n hyperspy_MM2025 python=3.11 hyperspy pyxem ipympl exspy lumispy ipykernel -c conda-forge
```

To use HyperSpy in JupyterLab, start Jupyter Lab and choose the `Python [conda env:hyperspy_MM2025]` kernel. Alternatively, start JupyterLab from the `hyperspy_MM2025` environment as follows:

```bash
conda activate hyperspy_MM2025
jupyter lab
```
