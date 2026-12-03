---
title: HERMES_Δ How To Configure
---
HERMES\_Δ is configured using two main files:

1. [**Configuration file (INI)**](#configuration-file-ini): This file defines the global settings for a specific emission scenario. It includes general arguments such as the temporal period, input/output directories, and paths to required data.

   ```
   Configuration file (INI)
   ├── [GENERAL]
   │   ├── input_dir, output_dir, start_date, ...
   ├── [DOMAIN](#domain)
   │   ├── domain_type, projection settings (lat/lon, nx/ny, ...)
   ├── [SECTOR_CONFIGURATION]
   │   └── sector_information → 📄 YAML file (see below)
   └── [COMMON DATA]
       └── individual_speciation_file, nuts2_shapefile, nuts2_info
   ```

   > **Note:** All arguments defined in the INI file can also be passed as command-line arguments to the `hermes_delta` executable using the double-dash syntax (e.g., `--start_date "2023/01/01 00:00:00"`). Arguments configured through command line overwrites the INI ones.
2. [**Sector description file (YAML)**](#sector-description-file-yaml):This file contains a detailed configuration for each emission sector, including activity data, temporal and spatial proxies, and specific processing options.

   ```
   Sector description file (YAML)
   └── SECTORS:
       ├── <SECTOR_A>:
       │   ├── Data:
       │   │   ├── SEIE (CSV) ← proxies, pollutants...
       │   │   └── Point_Sources (CSV, optional)
       │   ├── Proxies: 
       │   │   ├── shapefile_point / _line / _polygon (SHP/GeoJSON)
       │   │   ├── population (raster numerical)
       │   │   └── land_use / crop_map / urbanisation (raster categorical)
       │   ├── Profiles:
       │   │   ├── Hourly / Weekly / Monthly / Daily (CSV)
       │   │   ├── Speciation (CSV)
       │   │   └── Vertical (YAML)
       │   └── Pollutants: [NOx, PM10, SO2, ...] (optional)
       └── <SECTOR_B>, <SECTOR_C>, ...
   ```

## Configuration file (INI)

The INI file defines the global configuration for a given emission scenario. It is structured in sections, each grouping logically related parameters.

Each parameter is described below along with its expected data type, whether it is required, allowed choices (if any), and the default value. The parameters in the INI file are grouped into the following categories:

- [**GENERAL**](#general): Basic simulation settings such as start date, output format, and paths.
- [**DOMAIN**](#domain): Grid and projection configuration for the simulation domain.
- [**SECTOR_CONFIGURATION**](#sector_configuration): Points to the YAML file(s) defining sector-specific data sources.
- [**COMMON DATA**](#common-data): Paths to shared resources used across multiple sectors.

> **Note:** The categories listed above are used to logically group parameters based on their purpose (e.g., general settings, domain configuration, etc.).\
> These categories are only for documentation purposes — in practice, parameters can appear in any section of the INI file as long as their names are correctly defined.

---

#### \[GENERAL\]

| Parameter                                                       | Description                                                                                                                                          | Data Type | Required           | Choices                                 | Default      |
|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|--------------------|-----------------------------------------|--------------|
| `log_level`                                                     | Level of detail in the log files. <br>`1`: Basic info <br>`2`: Extended info <br>`3`: Deep info                                                      | int       | :x:                | `1`;`2`;`3`                             | `1`          |
| :file_folder: `input_dir`                                       | Path to the input directory of the model.                                                                                                            | str       | :white_check_mark: |                                         |              |
| :file_folder: `data_path`                                       | Path to the data necessary for the model.                                                                                                            | str       | :white_check_mark: |                                         |              |
| :file_folder: `output_dir`                                      | Path to the output directory of the model.                                                                                                           | str       | :white_check_mark: |                                         |              |
| `output_name`                                                   | Name of the output file. `<YYYYMMDD>` will be replaced by the current date.                                                                          | str       | :white_check_mark: |                                         |              |
| `start_date`                                                    | Start date of the simulation. Format: `YYYY/MM/DD HH:MM:SS`                                                                                          | str       | :white_check_mark: |                                         |              |
| `end_date`                                                      | End date of the simulation. Format: `YYYY/MM/DD HH:MM:SS`. If not specified, it will default to the same value as `start_date`.                      | str       | :x:                |                                         | `start_date` |
| `output_timestep_type`                                          | Output time resolution. Only hourly is supported; non-hourly values raise `NotImplementedError` during configuration.                                | str       | :white_check_mark: | `hourly`                                |              |
| `output_timestep_num`                                           | Number of timesteps per file.                                                                                                                        | int       | :white_check_mark: |                                         |              |
| `output_timestep_freq`                                          | Interval (in time steps) between consecutive outputs.                                                                                                | int       | :white_check_mark: |                                         |              |
| `first_time`                                                    | Whether this is the first execution. If `True`, it will create auxiliaries only.                                                                     | bool      | :x:                | `True`;`False`                          | `False`      |
| `erase_auxiliary_files`                                         | If `True`, it will remove auxiliary files created in previous runs.                                                                                  | bool      | :x:                | `True`;`False`                          | `False`      |
| `compression_level`                                             | Compression level of the NetCDF output. From 0 (no compression) to 9 (maximum compression).                                                          | int       | :x:                | `0` to `9`                              | `0`          |
| `only_horizontal`                                               | If `True`, only horizontal distribution is performed. This disables vertical and temporal distribution.                                              | bool      | :x:                | `True`;`False`                          | `False`      |
| `holidays`                                                      | Whether to treat NUTS2 holidays as Sundays during temporal allocation.                                                                               | bool      | :x:                | `True`;`False`                          | `False`      |
| `consistency_SEI`                                               | If `True`, scale PRTR to reconcile with SEIE while preserving LPS. If LPS alone exceeds SEIE, PRTR is set to zero and a warning is reported.          | bool      | :x:                | `True`;`False`                          | `True`       |
| `daily_consistency`                                             | Whether the number of days in the daily profiles must match the number of days in the target year (365 or 366).                                      | bool      | :x:                | `True`;`False`                          | `True`       |
| `serial_write`                                                  | Whether to write output files in serial mode. Increases memory usage but speeds up the writing process.                                              | bool      | :x:                | `True`;`False`                          | `True`       |
| [:page_facing_up:](HERMES_Delta_InputFiles) `output_attributes` | Path to the file containing global NetCDF attributes to apply to the output. [Format specifications here](HERMES_Delta_InputFiles#global-attributes) | str       | :x:                |                                         |              |

---

#### \[DOMAIN\]

| Parameter                            | Description                                                                                                                      | Data Type      | Required           | Choices                                                                    | Default   |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------|--------------------|----------------------------------------------------------------------------|-----------|
| `output_model`                       | This defines the format of the output files and grid alignment.                                                                  | str            | :x:                | `MONARCH`;`CMAQ`;<br>`WRF_CHEM`;`MOCAGE`;<br>;`CHIMERE`,`DEFAULT`          | `DEFAULT` |
| `vertical_description`               | List of vertical layer upper limits (comma-separated values).                                                                    | list of floats | :white_check_mark: |                                                                            |           |
| `domain_name`                        | Name of the domain. Used for organizing outputs and logs.                                                                        | str            | :x:                |                                                                            |           |
| :file_folder: `auxiliary_files_path` | Path to the folder where required auxiliary files will be generated or read from.                                                | str            | :white_check_mark: |                                                                            |           |
| :page_facing_up: `clipping`          | Optional clipping geometry. Can be a geostrucure path, a polygon defined by a list of points, or empty to use the domain extent. | str            | :x:                |                                                                            |           |
| `domain_type`                        | Specifies the projection and grid structure of the domain.                                                                       | str            | :white_check_mark: | `global`;`regular`;<br>`lcc`;`mercator`;<br>`rotated`;<br>`rotated_nested` |           |

##### List of parameters depending on the `domain_type`:

###### Global domain

| Parameter | Description                          | Data Type | `domain_type` |
|-----------|--------------------------------------|-----------|---------------|
| `inc_lat` | Grid spacing in latitude (degrees).  | float     | **global**    |
| `inc_lon` | Grid spacing in longitude (degrees). | float     | **global**    |

###### Regular Latitude Longitude domain

| Parameter  | Description                                     | Data Type | `domain_type` |
|------------|-------------------------------------------------|-----------|---------------|
| `lat_orig` | Latitude origin (degrees). (Lower-left corner)  | float     | **regular**   |
| `lon_orig` | Longitude origin (degrees). (Lower-left corner) | float     | **regular**   |
| `inc_lat`  | Grid spacing in latitude (degrees).             | float     | **regular**   |
| `inc_lon`  | Grid spacing in longitude (degrees).            | float     | **regular**   |
| `n_lat`    | Number of latitude points.                      | int       | **regular**   |
| `n_lon`    | Number of longitude points.                     | int       | **regular**   |

###### Rotated domain

| Parameter        | Description                                          | Data Type | `domain_type` |
|------------------|------------------------------------------------------|-----------|---------------|
| `centre_lat`     | Latitude of rotated grid centre (degrees).           | float     | **rotated**   |
| `centre_lon`     | Longitude of rotated grid centre (degrees).          | float     | **rotated**   |
| `west_boundary`  | Western boundary of rotated grid (degrees).          | float     | **rotated**   |
| `south_boundary` | Southern boundary of rotated grid (degrees).         | float     | **rotated**   |
| `inc_rlat`       | Grid spacing in rotated latitude (rotated degrees).  | float     | **rotated**   |
| `inc_rlon`       | Grid spacing in rotated longitude (rotated degrees). | float     | **rotated**   |

###### Rotated nested domain

| Parameter                           | Description                                           | Data Type | `domain_type`      |
|-------------------------------------|-------------------------------------------------------|-----------|--------------------|
| :page_facing_up: `parent_grid_path` | Path to the netCDF that contains the grid definition. | str       | **rotated_nested** |
| `parent_ratio`                      | Ratio between the parent and the nested domain.       | int       | **rotated_nested** |
| `i_parent_start`                    | Location of the I index to start the nested domain.   | int       | **rotated_nested** |
| `j_parent_start`                    | Location of the J index to start the nested domain.   | int       | **rotated_nested** |
| `n_rlat`                            | Number of rotated latitude points.                    | int       | **rotated_nested** |
| `n_rlon`                            | Number of rotated longitude points.                   | int       | **rotated_nested** |

###### Lambert Conformal Conic domain

| Parameter | Description                                                                                              | Data Type | `domain_type` |
|-----------|----------------------------------------------------------------------------------------------------------|-----------|---------------|
| `lat_1`   | Standard parallel 1 (degrees). Corresponds to the `P_ALP` parameter in the GRIDDESC file.                | float     | **lcc**       |
| `lat_2`   | Standard parallel 2 (degrees). Corresponds to the `P_BET` parameter in the GRIDDESC file.                | float     | **lcc**       |
| `lon_0`   | Longitude of the central meridian (degrees). Corresponds to the `P_GAM` parameter in the GRIDDESC file.  | float     | **lcc**       |
| `lat_0`   | Latitude of the projection origin (degrees). Corresponds to the `Y_CENT` parameter in the GRIDDESC file. | float     | **lcc**       |
| `nx`      | Number of grid columns. Corresponds to the `NCOLS` parameter in the GRIDDESC file.                       | int       | **lcc**       |
| `ny`      | Number of grid rows. Corresponds to the `NROWS` parameter in the GRIDDESC file.                          | int       | **lcc**       |
| `inc_x`   | X-coordinate cell size (meters). Corresponds to the `XCELL` parameter in the GRIDDESC file.              | float     | **lcc**       |
| `inc_y`   | Y-coordinate cell size (meters). Corresponds to the `YCELL` parameter in the GRIDDESC file.              | float     | **lcc**       |
| `x_0`     | X-coordinate origin of grid (meters). Corresponds to the `XORIG` parameter in the GRIDDESC file.         | float     | **lcc**       |
| `y_0`     | Y-coordinate origin of grid (meters). Corresponds to the `YORIG` parameter in the GRIDDESC file.         | float     | **lcc**       |

###### Mercator domain

| Parameter | Description                                                                                    | Data Type | `domain_type` |
|-----------|------------------------------------------------------------------------------------------------|-----------|---------------|
| `lat_ts`  | Latitude of true scale (degrees). Defines where scale is preserved in the Mercator projection. | float     | **mercator**  |
| `lon_0`   | Longitude of the central meridian (degrees).                                                   | float     | **mercator**  |
| `nx`      | Number of grid columns.                                                                        | int       | **mercator**  |
| `ny`      | Number of grid rows.                                                                           | int       | **mercator**  |
| `inc_x`   | X-coordinate cell size (meters).                                                               | float     | **mercator**  |
| `inc_y`   | Y-coordinate cell size (meters).                                                               | float     | **mercator**  |
| `x_0`     | X-coordinate origin of grid (meters).                                                          | float     | **mercator**  |
| `y_0`     | Y-coordinate origin of grid (meters).                                                          | float     | **mercator**  |

---

#### \[SECTOR_CONFIGURATION\]

| Parameter                                                        | Description                                                                                                                            | Data Type | Required           |
|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|-----------|--------------------|
| [:page_facing_up:](HERMES_Delta_InputFiles) `sector_information` | Path to the YAML file that contains the information of the datasets to use. [Detailed explanation here](#sector-description-file-yaml) | str       | :white_check_mark: |

---

#### \[COMMON DATA\]

| Parameter                                                                | Description                                                                                                                          | Data Type | Required           | Choices | Default               |
|--------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------|--------------------|---------|-----------------------|
| [:page_facing_up:](HERMES_Delta_InputFiles) `individual_speciation_file` | Path to a file with individual speciation mappings. [Format specifications here](HERMES_Delta_InputFiles#individual-speciation-file) | str       | :x:                |         | `None`: No speciation |
| [:page_facing_up:](HERMES_Delta_InputFiles) `nuts2_shapefile`            | Path to a shapefile of NUTS2 regions. [Format specifications here](HERMES_Delta_InputFiles#regions)                                  | str       | :white_check_mark: |         |                       |
| [:page_facing_up:](HERMES_Delta_InputFiles) `nuts2_info`                 | Path to file containing info about each NUTS2 region. [Format specifications here](HERMES_Delta_InputFiles#region-information)       | str       | :white_check_mark: |         |                       |

## Sector description file (YAML)

This file contains the configuration for each emission sector to be processed. It is organized under a `SECTORS` key, where each child key corresponds to a sector code (e.g., `SNAP01`, `GNFR_B`, etc.).

Each sector entry typically includes the following components:

- **Type**: Indicates the processing type. Currently only `"default"` is supported.
- **Data**: Paths to the emissions input data. The structure of these files is described in the [Input File Formats guide](HERMES_Delta_InputFiles).
- **Proxies**: Paths to spatial distribution files (shapefiles or rasters).
- **Profiles**: Paths to temporal, vertical and speciation profile definitions.
- **Pollutants**: List of pollutants to be processed by this sector (optional).

> **About this document:** This User Guide explains how to configure and run HERMES\_Δ using the INI and YAML files.\
> For detailed descriptions of the file formats used (CSV, GeoJSON, raster, etc.), see the companion document: [HERMES_Δ Input File Formats](HERMES_Delta_InputFiles).

### YAML structure

```yaml
SECTORS:
  <EMISSION_SECTOR>:
    Type: "default"
    Data:
      SEIE: <path_to_seie_file>
      Point_Sources: <path_to_lps_prtr_file>             # Optional
    Proxies:
      shapefile_point: <path_to_point_shapefile>         # Optional
      shapefile_polygon: <path_to_polygon_shapefile>     # Optional
      shapefile_line: <path_to_line_shapefile>           # Optional
      population: <path_to_population_raster>            # Optional
      population_type: <path_to_population_type_raster>  # Optional
      land_use: <path_to_land_use_raster>                # Optional
    Profiles:
      Hourly_profiles: <path_to_hourly_profile_csv>
      Weekly_profiles: <path_to_weekly_profile_csv>
      Monthly_profiles: <path_to_monthly_profile_csv>
      Speciation_profiles: <path_to_speciation_profile_csv>
      Vertical_profiles: <path_to_vertical_profile_yaml>
    Pollutants: <coma_separated_values_pollutant_list>   # Optional
```

#### Dynamic spatial proxy selection

In the `Data.SEIE` file, there is a column named `spatial_proxy` that must match one of the keys defined under the `Proxies` section.

The model supports both generic and specific spatial proxies. The generic keys are:

- `shapefile_point`
- `shapefile_polygon`
- `shapefile_line`

To use sector-specific proxies, additional custom keys can be defined under `Proxies` as long as they follow the correct naming prefix:

- `shapefile_point_*`
- `shapefile_polygon_*`
- `shapefile_line_*`

##### Dynamic spatial proxy selection Example

```yaml
Data:
  SEIE: <path_to_my_seie_file>
Proxies:
  shapefile_line_A: /path/to/line_A.shp
  shapefile_line_B: /path/to/line_B.shp
  shapefile_polygon_gas: /path/to/gas_area.shp
```

Each row in the `SEIE` file will use the proxy specified in its `spatial_proxy` column. The model determines the geometry type based on the prefix of the proxy key (`shapefile_point`, `shapefile_line`, or `shapefile_polygon`).

The following example shows how a `SEIE` CSV entry would select a specific spatial proxy:

```csv
SNAP_activity,NUTS2_code,CONS,spatial_proxy,proxy_code,...
070101,ES51,True,shapefile_line_A,road_urban,...
070102,ES21,True,shapefile_line_B,road_interurban,...
060504,ES11,True,shapefile_polygon_gas,natural_gas,...
```

`CONS=True` enables the activity-region pair for both SEIE and matching point-source records. The legacy `is_point_source` column is not required and is ignored if present.

In this case, the record will use the geometry from the proxy named `shapefile_line_A`, and filter only those geometries with `proxy_code = road_urban`.

See the [SEIE format specification](HERMES_Delta_InputFiles#seie-file) for all expected columns and types.

### Required vs Optional keys

| Section      | Key                                                               | Required           | Description                                                                                                               |
|--------------|-------------------------------------------------------------------|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| `Data`       | [:page_facing_up:](HERMES_Delta_InputFiles) `SEIE`                | :white_check_mark: | Emissions in tabular format from SEIE [Format specifications here](HERMES_Delta_InputFiles#seie-file)                     |
| `Data`       | [:page_facing_up:](HERMES_Delta_InputFiles) `Point_Sources`       | :x:                | Optional emissions from point sources (LPS/PRTR) [Format specifications here](HERMES_Delta_InputFiles#point-sources-file) |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `shapefile_point`     | :x:                | Point-level spatial proxy [Format specifications here](HERMES_Delta_InputFiles#proxies)                                   |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `shapefile_polygon`   | :x:                | Polygonal spatial proxy [Format specifications here](HERMES_Delta_InputFiles#proxies)                                     |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `shapefile_line`      | :x:                | Line-based spatial proxy [Format specifications here](HERMES_Delta_InputFiles#proxies)                                    |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `population`          | :x:                | Population raster [Format specifications here](HERMES_Delta_InputFiles#population-raster)                                 |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `population_type`     | :x:                | Urbanisation class raster [Format specifications here](HERMES_Delta_InputFiles#urbanisation-type-raster)                  |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `land_use`            | :x:                | Land use raster [Format specifications here](HERMES_Delta_InputFiles#land-use-raster)                                     |
| `Proxies`    | [:page_facing_up:](HERMES_Delta_InputFiles) `crop_map`            | :x:                | Crop map raster [Format specifications here](HERMES_Delta_InputFiles#crop-maps)                                           |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Hourly_profiles`     | :x:                | Day to hour temporal profiles [Format specifications here](HERMES_Delta_InputFiles#hourly-profiles)                       |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Weekly_profiles`     | :x:                | Month to weekday temporal profiles [Format specifications here](HERMES_Delta_InputFiles#weekly-profiles)                  |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Monthly_profiles`    | :x:                | Year to month temporal profiles [Format specifications here](HERMES_Delta_InputFiles#monthly-profiles)                    |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Daily_profiles`      | :x:                | Year to day temporal profiles [Format specifications here](HERMES_Delta_InputFiles#daily-profiles)                        |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Speciation_profiles` | :x:                | Pollutant speciation profiles [Format specifications here](HERMES_Delta_InputFiles#speciation-profiles)                   |
| `Profiles`   | [:page_facing_up:](HERMES_Delta_InputFiles) `Vertical_profiles`   | :x:                | Vertical profile definition in YAML format [Format specifications here](HERMES_Delta_InputFiles#vertical-profiles)        |
| `Pollutants` |                                                                   | :x:                | Comma-separated list of pollutant names to process for this sector (e.g. `nox_no2,nmvoc,sox,co`).                         |

