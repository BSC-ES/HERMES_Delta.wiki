# HERMES_Δ Wiki

[![Software DOI](https://img.shields.io/badge/Software_DOI-10.5281%2Fzenodo.21393947-blue)](https://doi.org/10.5281/zenodo.21393947)
[![Publication DOI](https://img.shields.io/badge/Publication_DOI-10.5194%2Fegusphere--2026--4146-blue)](https://doi.org/10.5194/egusphere-2026-4146)
[![Latest release](https://img.shields.io/badge/Latest_release-v1.0.11-brightgreen)](https://github.com/BSC-ES/HERMES_Delta/releases/tag/v1.0.11)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)

The High-Elective Resolution Modelling Emission System version Delta (HERMES_Δ) is a Python-based, open source, parallel and stand-alone emission processing tool to make officially reported inventories fit for air quality and greenhouse gases modelling needs.

## Description

HERMES_Δ is an open-access and Python-based modelling tool intended for the pre-processing of the Spanish officially reported emission inventories to support air quality and GHG modelling efforts.
The system combines the officially reported emission data with a large collection of detailed spatio-temporal proxies and speciation profiles to adapt them to the input modelling requirements.
HERMES_Δ gives the possibility to prepare emission inputs for multiple user-defined grids and chemical mechanisms, as well as a variety of mesoscale air quality and GHG modelling systems.

![HERMES_Delta](HERMES_Delta.png)

## Availability

HERMES_Δ is licensed under the **GNU General Public License (GPL) version 3**.
See the `LICENSE` file for details.

## Disclaimer

Despite intensive work on the development and testing of HERMES_Δ , there may be some issues that may arise when external users start to execute it for different frameworks.
We will be happy if you provide us with feedback, and we will try to provide you maximum support within our limited time resources.

## How to cite

If you use **HERMES_Δ** in your research, please cite the software release:

```text
Tena Medina, C., Gehlen, J., Rizza, L., & Guevara, M. (2026).
HERMES_Δ: High-Elective Resolution Modelling Emission System – Delta
[Computer software]. Zenodo. 
https://doi.org/10.5281/zenodo.21393947
```

and the following scientific paper:

```text
Guevara, M., Tena, C., Camps, P., Oliveira, K., Gehlen, J., Albarracin, A., Castesana, P., Collado, O., Herrero, L., Legarreta, O., Lombardich, I., Piñero-Megías, C., Rizza, L., Slater, J., Viñas, A., Macchia, F., Montane, G., Jorba, O., and Pérez García-Pando, C. (2026)
HERMES_Δ v1.0.1: an open-source emission processor for translating official air pollutant and greenhouse gas inventories into model-ready emissions,
EGUsphere [preprint],
https://doi.org/10.5194/egusphere-2026-4146, 2026.
```

HERMES_Δ uses the NetCDF for Earth Science (NES) library. Please acknowledge NES
when your work relies on its functionality. The badges link to the NES project,
its current PyPI release and its license.

## Acknowledgements

HERMES_Δ was developed as part of the [high-Resolution air Emissions Systems to suPport modellIng and monitoRing Efforts (RESPIRE) national project](https://respire.bsc.es/).
The project is part of the Recovery, Transformation and Resilience Plan (Plan de Recuperación, Transformación y Resiliencia, PRTyR) funded by the European Commission to repair the harm caused by the Covid-19 crisis.

![RESPIRE logos](LogosRESPIRE.png)

## Resources

* NES: <https://github.com/BSC-ES/NES> (Apache-2.0)

  [![Software DOI](https://img.shields.io/badge/Software_DOI-10.5281%2Fzenodo.24716144-blue)](https://doi.org/10.5281/zenodo.24716144)
  [![Latest release](https://img.shields.io/github/v/release/BSC-ES/NES?label=Latest%20release)](https://github.com/BSC-ES/NES/releases)
  [![PyPI version](https://img.shields.io/pypi/v/nes)](https://pypi.org/project/NES/)
  [![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
* Source code: <https://github.com/BSC-ES/HERMES_Delta>
* Documentation: <https://github.com/BSC-ES/HERMES_Delta/wiki>
* Benchmark data: <https://doi.org/10.5281/zenodo.21471814>

## Contact persons

Code developed by [Barcelona Supercomputing Centre](https://www.bsc.es/) (BSC-CNS).

* [carles.tena@bsc.es](https://www.bsc.es/tena-carles)
* [marc.guevara@bsc.es](https://www.bsc.es/guevara-marc)
* [paula.camps@bsc.es](https://www.bsc.es/camps-pla-paula)
* [johanna.gehlen@bsc.es](https://www.bsc.es/gehlen-johanna)

## [How to install](HERMES_Delta_Installation_Makefile)

## [How to configure](HERMES_Delta_HowToConfigure)

## [Input files](HERMES_Delta_InputFiles)

## [Short examples](HERMES_Delta_ShortExamples)

## [Change log](https://github.com/BSC-ES/HERMES_Delta/blob/production/CHANGELOG.rst)
