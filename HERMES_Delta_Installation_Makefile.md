---
title: HERMES_Δ Installation Guide
---
This guide provides step-by-step instructions to set up the HERMES_Δ software on MareNostrum5 or locally, using a Makefile. 
It includes cloning the repository and running the Makefile to create the Conda environment using Mamba or Conda, configuring environment variables, and testing the required library imports.

## Table of Contents
- [0. Environment Requirements](#0-environment-requirements)
- [1. Clone Repository](#1-clone-repository)
- [2. Make Installation](#2-make-installation)
  - [2.1. Installation for Users](#21-installation-for-users)
  - [2.2. Installation for Developers](#22-installation-for-developers)
- [3. Verify Installation](#3-verify-installation)

## 0. Environment Requirements

Ensure you have the following tools installed on your system:

- **Git**: Version control system for cloning the repository.
- **Mamba or Conda**: Package management system to create and manage the environment.

### 0.1 MareNostrum5 Setup

For users on MareNostrum5, load the Earth modules and then the required tools:

```bash
module load git
module load Mamba/23.11.0-0
source activate base
```

## 1. Clone Repository

Clone the HERMES_Δ repository with its submodules:

TODO: Change path

```bash
cd ${HERMES_DELTA_PROJECT_PATH}
git clone --recurse-submodules https://earth.bsc.es/gitlab/nextgeneu/internal/PRTR_Accion_1.git HERMES_Delta
```

The `--recurse-submodules` option ensures that all submodules are cloned along with the main repository.

## 2. Make Installation

Navigate to the cloned repository and install HERMES_Δ using the provided `Makefile`.

### 2.1 Installation for Users

To perform a standard installation using Mamba:

```bash
cd HERMES_Delta

make full_installation
```

By default, this will:

- Create a Conda environment in `./HERMES_D_vX.Y.Z`
- Install all required software
- Set up activation scripts
- Test the installation

#### Optional: Custom installation path

You can change the installation directory with the `CONDA_ENV_DIR` argument:

```bash
make full_installation CONDA_ENV_DIR=/my/custom/path
```

This will create the environment in `/my/custom/path/HERMES_D_vX.Y.Z`.

##### MareNostrum5

```bash
make full_installation CONDA_ENV_DIR=/gpfs/projects/bsc32/repository/apps/conda_envs
```

##### CIRRUS

```bash
make full_installation CONDA_ENV_DIR=/lustre/utmp/bsc4/conda_envs
```


### 2.2 Installation for Developers

To install HERMES_Δ in developer mode (editable install):

```bash
make full_installation_for_dev
```

This will create the environment in `./HERMES_D_<your-username>` and install the code in editable mode.

#### Optional: Custom path for development install

```bash
make full_installation_for_dev CONDA_ENV_DIR=/my/dev/path
```

This will install the environment in `/my/dev/path/HERMES_D_<your-username>`.

## 3. Verify Installation

After installation, verify that HERMES_Δ is correctly installed and accessible.

### Check the HERMES_Δ version:

```bash
hermes_delta -V
```

This command should display the current version of HERMES_Δ.

### Access the HERMES_Δ help:

```bash
hermes_delta -h
```

This command should display the help information, confirming that the installation was successful.

## 4. Execution

To execute **HERMES_Δ**, you first need to prepare your own configuration file.  
Refer to the [How to Configure](HERMES_Delta_HowToConfigure) section for detailed instructions.

Once the configuration file is ready, run the model using:

```bash
hermes_delta --my-config /path/to/configuration_file.ini
```

Configuration parameters can be defined either:

- Directly inside the `.ini` configuration file, or  
- Overwritten from the command line when executing the model.

When a parameter is provided in both places, **the command-line argument takes precedence** over the value in the configuration file.
