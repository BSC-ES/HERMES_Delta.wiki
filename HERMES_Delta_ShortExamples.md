---
title: HERMES_Δ Short examples
---

This section of the wiki describes how to execute HERMES_Δ using a reproducible benchmark and how to validate the generated output.

---

## Table of Contents

- [Benchmark scenario](#benchmark-scenario)
  - [Pre-requirements](#pre-requirements)
  - [Download benchmark](#download-benchmark)
    - [Benchmark data description](#benchmark-data-description)
  - [Configuration](#configuration)
  - [Execution](#execution)
  - [Validation](#validation)

---

## Benchmark scenario

This benchmark aims to test and validate the main functionalities of the HERMES_Δ software.

The scenario reproduces the generation of **SNAP03 emissions** over the **Iberian Peninsula**, at a spatial resolution of **0.1° × 0.1°**, for **January 1, 2023**.

The benchmark uses the following officially reported emission inventories as input:

- `seie_emis_snap03_ccaa_year2023_edition2025.csv`
- `lps_prtr_emis_snap03_ps_year2023_edition2025.csv`

For the spatial distribution, different types of proxies are considered to provide a representative example:

- A **land-use raster** used for continuous spatial allocation of emissions.
- **Manually generated vector geostructures**, consisting of points with different assigned weights, used for discrete spatial allocation.

In addition, several **chemical speciation**, **temporal**, and **vertical** profiles are applied to perform the corresponding distribution of SNAP03 emissions.

### Pre-requirements

It is assumed that HERMES_Δ has been properly installed before running this benchmark.

Please refer to the installation guide available in the wiki:

- [How to install](HERMES_Delta_Installation_Makefile)

That page also describes how to verify the installation by querying the HERMES_Δ version and the CLI help.

### Download benchmark

The benchmark dataset is distributed through the **BSC Dataverse** repository:

- https://dataverse.bsc.es/dataset.xhtml?persistentId=perma:BSC/3ST00L

To download the benchmark dataset:

1. Open the link above.
2. Download the compressed benchmark file (ZIP).
3. Extract its contents to a working directory, for example:

```bash
mkdir -p /path/to/benchmarks
cd /path/to/benchmarks
unzip HERMES_Delta_Benchmark_*.zip -d HERMES_Delta_Benchmark
```

> **Note:** Keep the benchmark directory in a stable location. Running the benchmark only requires updating four paths in the configuration file.

#### Benchmark data description

Once the benchmark has been downloaded and extracted, the directory structure should look as follows:

```
HERMES_Delta_Benchmark/
|-- README.txt
|-- THIRD_PARTY_LICENSES.txt
|-- data_path
|   `-- proxies
|       `-- land_uses
|           |-- README.txt
|           `-- U2018_CLC2018_V2020_20u1.tif
|-- input_dir
|   |-- conf
|   |   |-- HERMESv3_D_IP.ini
|   |   `-- HERMESv3_D_SNAPs.yaml
|   |-- data
|   |   `-- miterd
|   |       |-- lps_prtr
|   |       |   `-- yearly
|   |       |       `-- lps_prtr_emis_snap03_ps_year2023_edition2025.csv
|   |       `-- seie
|   |           `-- yearly
|   |               `-- seie_emis_snap_03_ccaa_year2023_edition2025.csv
|   |-- profiles
|   |   |-- speciation
|   |   |   |-- SNAP03_speciation.csv
|   |   |   `-- individual_species_CB05_AERO5sindhant_MONARCH.csv
|   |   |-- temporal
|   |   |   |-- NUTS2_info.yaml
|   |   |   |-- SNAP03_hourly_factors.csv
|   |   |   |-- SNAP03_monthly_factors.csv
|   |   |   `-- SNAP03_weekly_factors.csv
|   |   `-- vertical
|   |       `-- SNAP03_vertical_profile.yaml
|   |-- proxies
|   |   `-- snap03
|   |       `-- SNAP03_point.geojson
|   `-- shapefiles
|       |-- NUTS2.geojson
|       `-- spain_union.geojson
`-- output
    `-- HERMES_Delta_Benchmark_2023010100.nc
```

As shown above, the downloaded data are organized into three main directories:

- `data_path`: location of binary or heavy data required by HERMES_Δ (e.g. raster proxies).
- `input_dir`: location of configuration files and text-based inputs (CSV, GeoJSON, YAML, …) required to run the benchmark.
  - `conf`: configuration files.
  - `data`: annual emissions by region (SEIE) and by point source (LPS/PRTR).
  - `profiles`: temporal, vertical and speciation profile definitions.
  - `proxies`: manually generated spatial proxies used for emission distribution.
  - `shapefiles`: common geospatial definitions such as administrative regions.
- `output`: reference NetCDF output included with the benchmark, used for validation.

### Configuration

Once the benchmark has been downloaded, the `.ini` configuration file must be updated before execution.

This only requires **uncommenting and editing** the paths from which input data are read and where outputs are written.

The four parameters that must be reviewed are:

| Parameter                            | Description                                                                       | Data Type | Required           |
|--------------------------------------|-----------------------------------------------------------------------------------|-----------|--------------------|
| :file_folder: `input_dir`            | Path to the input directory of the model.                                         | str       | :white_check_mark: |
| :file_folder: `data_path`            | Path to the data necessary for the model.                                         | str       | :white_check_mark: |
| :file_folder: `output_dir`           | Path to the output directory of the model.                                        | str       | :white_check_mark: |
| :file_folder: `auxiliary_files_path` | Path to the folder where required auxiliary files will be generated or read from. | str       | :white_check_mark: |

In the configuration file, these parameters appear at the beginning of the file with the following content:

```
# input_dir = /path/to/the/downloaded/benchmark/input_dir
# data_path = /path/to/the/downloaded/benchmark/data_path
# output_dir = /path/to/the/output/directory/for/HERMES_Delta/<version>/Benchmark
# auxiliary_files_path = /path/to/create/or/read/the/auxiliary/files/HERMES_Delta_Benchmark_<domain_type>_<resolution>
```

- `input_dir`: path to the `input_dir` directory of the benchmark.
- `data_path`: path to the `data_path` directory of the benchmark.
- `output_dir`: path to a **new or empty directory** with write permissions (the reference output included in the benchmark must not be overwritten).
- `auxiliary_files_path`: path to the directory where auxiliary files will be generated or reused.

Auxiliary files depend on the domain definition and the selected proxies but do not change in time. Therefore, they can be reused across simulations as long as the domain and proxies remain unchanged.

### Execution

To run HERMES_Δ, use the Command Line Interface (CLI) `hermes_delta` followed by the `--my-config` option pointing to the modified `.ini` file.

```bash
hermes_delta --my-config /path/to /my/configuration/file/HERMESv3_D_IP.ini
```

For a parallel run, use mpirun specifying the number of processes:

```bash
mpirun -np 16 hermes_delta --my-config /path/to /my/configuration/file/HERMESv3_D_IP.ini
```

This benchmark has been tested on MareNostrum 5, and running with 16 processes takes less than 1 minute (~48 s).

### Validation

Once the execution has finished, the generated output can be compared with the reference NetCDF file provided in the `output` directory of the benchmark.

Any standard NetCDF inspection or comparison tool (e.g. `ncdump`, `ncdiff`, `cdo`, `nco`) can be used to verify that the results are consistent with the reference output.
