# 2025-2026 GLMS Data Analysis Workshop Series

Training material used during the 2025-2026 HyperSpy Data Analysis Series. 

## Pre-course instructions

Prior to arriving at the short course, please do the following:

1. Install HyperSpy (see the [software installation](#software-installation) section)
2. Download the example notebooks by clicking the button below and extract the Zip file to a folder on your system

> [![Download Course Files](https://img.shields.io/badge/Download_Course_Files-347d39?style=for-the-badge&logoColor=white&logo=data:image/svg%2bxml;base64,PHN2ZyB2ZXJzaW9uPSIxIiB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHBhdGggZD0iTTExLjIgMGEuOC44IDAgMCAwLS44Ljh2MTEuNEw3LjI2IDkuNDRhLjgwMy44MDMgMCAwIDAtMS4xMy4wNzRsLTEuMDUgMS4yYS44LjggMCAwIDAgLjA3MyAxLjEzbDYuMzMgNS41NGEuNzk1Ljc5NSAwIDAgMCAxLjA1IDBsNi4zMi01LjU0YS44LjggMCAwIDAgLjA3NC0xLjEzbC0xLjA1LTEuMmEuODA0LjgwNCAwIDAgMC0xLjEzLS4wNzRsLTMuMTQgMi43NlYuOGEuOC44IDAgMCAwLS44LS44em0tOCAyMC44YS44LjggMCAwIDAtLjguOHYxLjZhLjguOCAwIDAgMCAuOC44aDE3LjZhLjguOCAwIDAgMCAuOC0uOHYtMS42YS44LjggMCAwIDAtLjgtLjh6IiBmaWxsPSIiIHN0eWxlPSJmaWxsOiNmZmZmZmY7ZmlsbC1vcGFjaXR5OjEiIC8+PC9zdmc+)](https://github.com/CSSFrancis/GLMS2025DataAnalysisWebinar/archive/refs/heads/main.zip)

### Getting started

To run the demo notebooks in this tutorial, you will need to use the "Jupyter Lab" application, which will allow you to evaluate the Python code and follow along with the instructors.

Depending on how you installed HyperSpy, how you start Jupyter Lab will look different:

- If you used the HyperSpy bundle:
    - (on Windows): you will find the "HyperSpy-bundle prompt" in your Start Menu. Open this application, and change to the directory where you unzipped the files via the [`cd` command](https://www.geeksforgeeks.org/operating-systems/cd-cmd-command/). Once in the right directory, execute the `jupyter lab` command to start Jupyter
    - (on MacOS or Linux): from a terminal window, change to the directory where you unzipped the files, and execute the `jupyter` command from the `bin/` directory of the bundle installation. This will look something like: 
        - `cd /Users/username/Downloads/hyperspy_tutorial/`
        - `/Users/username/hyperspy-bundle/bin/jupyter lab`
- If you used the manual `conda` method:
    - Either open an "Anaconda Prompt" window, or activate the base `conda` environment in a regular terminal
    - Activate the conda environment you created for the tutorial with `conda activate hyperspy_MM2025`
    - Change to the directory where you unzipped the files
    - Start Jupyter by running `jupyter lab`

Assuming this was successful, you should see the Jupyter Lab application open in your default web browser. The application runs in the background, and you access it via a regular browser window. If you can see the tutorial files, you're good to go! If not, please come to the short course a little early, and the instructors will help you get your installation set up correctly.

## ✨ Try it in your browser ✨

While we recommend downloading this repository and running the code locally (since that will be how you use
HyperSpy on your own data), you can use the following link to interactively run these tutorial files
in your web browser during the course.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/CSSFrancis/GLMS2025DataAnalysisWebinar/HEAD)

Otherwise, follow the instructions in the previous section to get started.

## Agenda

- **Day 1: Introduction to HyperSpy  (1:30) 12/12/2025**
  - Short introduction to HyperSpy, history and people (15 min)
  - Exploring Data Structures in HyperSpy Basics of Class, metadata (15 min)
  - Loading and visualizing data (30 min)
 
- **Day 2: Curve Fitting EELS and EDS in HyperSpy  (1:30) 1/29/2025**
  - Curve Fitting in Hyperspy (30 min)
  - EDS (30 min)
  - EELS Fitting(30 min)

The numbered activities correspond to the tutorials in the folders of this repository.

## Instructors

- Carter Francis (Direct Electron)

## Software installation

To use the Jupyter Notebooks in this repository, you need to install some software packages first. Installation instructions for beginners and advanced users can be found below.


### Simple installation instructions (best for Python beginners)

The easiest (and recommended) way to install the software required to run the Jupyter Notebooks in this repository is to [install the HyperSpy Bundle](https://hyperspy.org/hyperspy-bundle/install.html), which can be downloaded from [here](https://github.com/hyperspy/hyperspy-bundle/releases/latest).


### Advanced installation instructions (for advanced users)

If you prefer to customize your installation, we suggest installing a conda distribution (we suggest [MiniForge](https://github.com/conda-forge/miniforge)) and install all the required Python packages in a dedicated environment executing the following commands in a terminal (the conda prompt in Windows):


```bash
conda install nb_conda_kernels jupyterlab start_jupyter_cm ipympl -c conda-forge
conda create -n hyperspy_GLMS2025 python=3.11 hyperspy pyxem ipympl exspy lumispy ipykernel -c conda-forge
```

To use HyperSpy in JupyterLab, start Jupyter Lab and choose the `Python [conda env:hyperspy_GLMS2025]` kernel. Alternatively, start JupyterLab from the `hyperspy_GLMS2025` environment as follows:

```bash
conda activate hyperspy_GLMS2025
jupyter lab
```
