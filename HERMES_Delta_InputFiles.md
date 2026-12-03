---
title: HERMES_Δ Input Files
---
This document defines the expected structure, required columns, and data types of the input files used by HERMES\_Δ.\
Files are grouped by type to facilitate validation and consistency across sectors.

> **About this document:** This file documents the structure and format of input files used in HERMES\_Δ (CSV, YAML, GeoJSON, raster, etc.).\
> For explanations on how these inputs are used in the model configuration, see the [How to configure](HERMES_Delta_HowToConfigure) section. Each section describes the required and optional fields, along with format-specific notes and constraints.

---

## Table of Contents

- [CSV Files](#csv-files)
  - **Emission input data**:
    - [SEIE File](#seie-file)
    - [Point Sources File](#point-sources-file)
  - **Temporal distribution**:
    - [Hourly Profiles](#hourly-profiles)
    - [Weekly Profiles](#weekly-profiles)
    - [Monthly Profiles](#monthly-profiles)
    - [Daily Profiles](#daily-profiles)
  - **Speciation**:
    - [Individual Speciation File](#individual-speciation-file)
    - [Speciation Profiles](#speciation-profiles)
  - **Output global attributes (WRF_CHEM, CMAQ & CHIMERE)**
    - [Global Attributes](#global-attributes)
- [YAML Files](#yaml-files)
  - **Configuration**:
    - [Sector Configuration](#sector-configuration)
  - **Vertical distribution**:
    - [Vertical Profiles](#vertical-profiles)
  - **Geographical information**:
    - [Region Information](#region-information)
- [Geostructures (Shapefiles & GeoJSON)](#geostructures)
  - **Horizontal distribution**:
    - [Proxies](#proxies)
  - **Geographical information**:
    - [Regions](#regions)
- [Raster Files](#raster-files)
  - **Horizontal distribution**:
    - [Population Raster](#population-raster)
    - [Land Use Raster](#land-use-raster)
    - [Urbanisation Type Raster](#urbanisation-type-raster)
    - [Crop Maps](#crop-maps)

---

## CSV Files

> **Note:** To convert annual emissions to hourly resolution, HERMES\_Δ uses either:
>
> - A combination of `Monthly` + `Weekly` + `Hourly` profiles, or
> - A `Daily` + `Hourly` profile.
>
> Only one of the two approaches can be used per emission record.

### SEIE File

**Format:** CSV\
**Required:** Yes\
**Description:**\
Annual emissions data provided in CSV format.\
Each row corresponds to a unique combination of emission category (`SNAP_activity`) and region (`NUTS2_code`), including all required metadata to allocate the emissions spatially, temporally, and chemically.\
The file must contain at least one pollutant column with annual values, and can optionally include references to custom temporal, vertical, and speciation profiles.

**Expected columns:**

| Column Name        | Type    | Description                                                                                                                                                                                                                                                        | Required           |
|--------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| `SNAP`             | str     | Emission sector in SNAP nomenclature (2-digit code)                                                                                                                                                                                                                | :x:                |
| `SNAP_activity`    | str     | Emission subsector in SNAP nomenclature (6-digit code)                                                                                                                                                                                                             | :white_check_mark: |
| `SNAP_description` | str     | Description of the emission subsector (SNAP nomenclature)                                                                                                                                                                                                          | :x:                |
| `GNFR`             | str     | Emission sector in GNFR nomenclature                                                                                                                                                                                                                               | :x:                |
| `NFR`              | str     | Emission subsector in NFR nomenclature                                                                                                                                                                                                                             | :x:                |
| `NFR_description`  | str     | Description of the emission subsector (NFR nomenclature)                                                                                                                                                                                                           | :x:                |
| `NUTS2`            | str     | Region name                                                                                                                                                                                                                                                        | :x:                |
| `NUTS2_code`       | str     | Region code in [NUTS2](https://en.wikipedia.org/wiki/NUTS_statistical_regions_of_Spain) format                                                                                                                                                                     | :white_check_mark: |
| `CONS`             | bool    | Whether emissions are considered or not (`True` or `False` / `1` or `0`)                                                                                                                                                                                           | :white_check_mark: |
| `spatial_proxy`    | str     | Name of the spatial proxy to use (must match a key in the [YAML Proxies](#sector-configuration))                                                                                                                                                                   | :white_check_mark: |
| `proxy_code`       | str     | Code used within the selected proxy to locate the geometry                                                                                                                                                                                                         | :white_check_mark: |
| `P_month`          | str     | Monthly profile ID                                                                                                                                                                                                                                                 | :white_check_mark: |
| `P_week`           | str     | Weekly profile ID                                                                                                                                                                                                                                                  | :white_check_mark: |
| `P_hour`           | str     | Hourly profile ID                                                                                                                                                                                                                                                  | :white_check_mark: |
| `P_day`            | str     | Daily profile ID (optional; mutually exclusive with `P_month` + `P_week`)                                                                                                                                                                                          | :white_check_mark: |
| `P_spec`           | str     | Speciation profile ID                                                                                                                                                                                                                                              | :white_check_mark: |
| `P_vert`           | str     | Vertical profile ID                                                                                                                                                                                                                                                | :white_check_mark: |
| `<pollutant>`      | float64 | One or more columns, each representing the annual emissions associated to a specific air pollutant or greenhouse gas (e.g. `nox_no2`, `pm10`, `co2`) in t/year. Note that for NO<sub>x</sub> the naming should indicate if it is expressed as NO or NO<sub>2</sub> | :white_check_mark: |

> **Notes:**
>
> - The `<pollutant>` columns are dynamically named and vary depending on the pollutants being simulated. The pollutant columns correspond to the list defined in the [sector configuration YAML file](#sector-configuration).
> - Each row in SEIE selects a proxy using `spatial_proxy`.
> - This must match a key in the YAML `Proxies` block.
> - Proxy geometries are filtered by `proxy_code`.
> - Geometry type is inferred from proxy key name: `shapefile_point_*`, `shapefile_line_*`, etc.
> - You can define as many specific proxies as needed, per sector or activity.

`CONS=True` enables the SEIE activity-region pair. Point-source records are selected only when their `SNAP_activity` and `NUTS2_code` match an enabled SEIE pair. The `is_point_source` column is no longer required; if present in older files, it is ignored.

### Point Sources File

**Format:** CSV\
**Required:** Optional (only for sectors using LPS/PRTR data)\
**Description:**\
This file contains emissions from large point sources, such as industrial facilities or power plants.\
Each row represents an individual emission source, including its location, plume characteristics, and emission values for one or more pollutants.

**Expected columns:**

| Column Name         | Type    | Description                                                                                                                                                                                                                                                        | Required           |
|---------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| `Code`              | str     | Unique identifier in `LPS-<ID>` or `PRTR-<ID>` format. The ID must be nonempty and contain no whitespace.                                                                                                                                                          | :white_check_mark: |
| `Name`              | str     | Name of the large point source                                                                                                                                                                                                                                     | :x:                |
| `Latitude`          | float64 | Latitude of the emission point in WGS84                                                                                                                                                                                                                            | :white_check_mark: |
| `Longitude`         | float64 | Longitude of the emission point in WGS84                                                                                                                                                                                                                           | :white_check_mark: |
| `SNAP`              | str     | Emission sector in SNAP nomenclature (2-digit code)                                                                                                                                                                                                                | :x:                |
| `SNAP_activity`     | str     | Emission subsector in SNAP nomenclature (6-digit code)                                                                                                                                                                                                             | :white_check_mark: |
| `SNAP_description`  | str     | Description of the emission subsector (SNAP nomenclature)                                                                                                                                                                                                          | :x:                |
| `GNFR`              | str     | Emission sector in GNFR nomenclature                                                                                                                                                                                                                               | :x:                |
| `NFR`               | str     | Emission subsector in NFR nomenclature                                                                                                                                                                                                                             | :x:                |
| `NFR_description`   | str     | Description of the emission subsector (NFR nomenclature)                                                                                                                                                                                                           | :x:                |
| `NUTS2_code`        | str     | Region code in [NUTS2](https://en.wikipedia.org/wiki/NUTS_statistical_regions_of_Spain) format                                                                                                                                                                     | :white_check_mark: |
| `NUTS2`             | str     | Region name                                                                                                                                                                                                                                                        | :x:                |
| `CONS`              | bool    | Whether emissions are considered or not (`True` or `False` / `1` or `0`)                                                                                                                                                                                           | :white_check_mark: |
| `<pollutant>`       | float64 | One or more columns, each representing the annual emissions associated to a specific air pollutant or greenhouse gas (e.g. `nox_no2`, `pm10`, `co2`) in t/year. Note that for NO<sub>x</sub> the naming should indicate if it is expressed as NO or NO<sub>2</sub> | :white_check_mark: |
| `height`            | float64 | Stack height in meters                                                                                                                                                                                                                                             | :white_check_mark: |
| `plume_rise_factor` | float64 | Factor to account for the vertical rise of the industrial plume. This factor multiplies the stack height value provided under `height` to estimate an effective emission height                                                                                    | :white_check_mark: |
| `P_spec`            | str     | Speciation profile ID                                                                                                                                                                                                                                              | :white_check_mark: |
| `P_month`           | str     | Monthly profile ID                                                                                                                                                                                                                                                 | :white_check_mark: |
| `P_week`            | str     | Weekly profile ID                                                                                                                                                                                                                                                  | :white_check_mark: |
| `P_hour`            | str     | Hourly profile ID                                                                                                                                                                                                                                                  | :white_check_mark: |
| `P_day`             | str     | Daily profile ID (mutually exclusive with `P_month` + `P_week`)                                                                                                                                                                                                    | :white_check_mark: |

> **Notes:**
>
> - The pollutant columns correspond to the list defined in the [sector configuration YAML file](#sector-configuration).
> - Location must be expressed in decimal degrees (WGS84).
> - If both point-source and SEIE records are provided, reconciliation is performed for matching enabled activity-region pairs. When `consistency_SEI=True`, LPS emissions are preserved and only PRTR emissions are scaled to fit the SEIE total. If LPS alone exceeds SEIE, PRTR is set to zero and a warning is reported. When `consistency_SEI=False`, point-source emissions are not scaled. If no eligible point-source record matches a pair, its SEIE emissions remain regional.
> - Point sources whose effective height (`height * plume_rise_factor`) is below zero, undefined, or at/above the domain top are excluded with a warning. Their emissions are omitted, not redistributed.

### Hourly Profiles

**Format:** CSV\
**Required:** Required unless `only_horizontal` is True. **Description:**\
Each row defines a 24-hour profile (one value per hour), representing the intraday distribution of emissions.\
The sum of each row must be exactly **24.0**.

**Expected format:**

- The first column is the profile ID (e.g. `H_default`, `H_weekday`, `H_weekend`).
- The remaining columns report the temporal weight factors associated to each hour of the day, from `0` to `23`.

| P_hour    | 0   | 1   | ... | 23  |
|-----------|-----|-----|-----|-----|
| H_default | 0.8 | 0.7 | ... | 1.2 |

> **Notes:**
>
> - Values must be a float.
> - Each row must sum to 24.

---

### Weekly Profiles

**Format:** CSV\
**Required:** Required unless `only_horizontal` is True or `P_day` is used\
**Description:**\
Defines how emissions are distributed across the 7 days of the week. Each row is a weekly profile whose values must sum to **7.0**.

**Expected format:**

- The first column is the profile ID (e.g. `W_default`, `W_0101`).
- The remaining columns report the temporal weight factors associated to each day of the week, from `Monday` to `Sunday`.

| P_week    | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday |
|-----------|--------|---------|-----------|----------|--------|----------|--------|
| W_default | 0.95   | 0.95    | 0.95      | 0.95     | 0.95   | 1.15     | 1.10   |

> **Notes:**
>
> - Values must be a float.
> - All row values must sum to 7.

---

### Monthly Profiles

**Format:** CSV\
**Required:** Required unless `only_horizontal` is True or `P_day` is used\
**Description:**\
Describes emission distribution across the 12 months. Each row must sum to **12.0**.

**Expected format:**

- The first column is the profile ID (e.g. `M_default`, `M_0101`).
- The remaining columns report the temporal weight factors associated to each month of the year, from `Jan` to `Dec`.

| P_month   | Jan | Feb | Mar | ... | Dec |
|-----------|-----|-----|-----|-----|-----|
| M_default | 0.9 | 0.8 | 1.1 | ... | 1.0 |

> **Notes:**
>
> - Month names can be abbreviated or numeric (1–12).
> - Each row must sum to 12.

---

### Daily Profiles

**Format:** CSV\
**Required:** Required only if `P_day` is used and `only_horizontal` is False\
**Description:**\
Each row defines a full-year daily profile with either 365 or 366 values (depending on leap year). The total sum must be **365.0** or **366.0** respectively.

**Expected format:**

- The first column is the profile ID (e.g. `D_2021`, `D_default`).
- The remaining columns report the temporal weight factors associated to each day of the year, from `1` to `365` or `366`, depending on the year type (leap or non-leap).

| P_day  | 1    | 2    | ... | 365  |
|--------|------|------|-----|------|
| D_2021 | 0.95 | 1.05 | ... | 1.00 |

> **Notes:**
>
> - Columns must be numbered from 1 to 365 or 366.
> - If `daily_consistency` is `True`: The profile must match the number of days in the target year.
> - If `daily_consistency` is `False`: HERMES automatically handles mismatches between the number of days in the profile and number of days in the target year.
> - This format is incompatible with the use of `P_month` and `P_week`.

---

### Speciation Profiles

**Format:** CSV\
**Required:** Yes, when speciation is enabled\
**Description:**\
This file provides a description of the chemical speciation profiles (`P_spec`) used to split the original emission species (e.g., `NOx`, `NMVOC`, `PM2.5`) into individual chemical substances.

**Expected columns:**

| Column Name         | Type    | Description                                                                                                                                         | Required           |
|---------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| `P_spec`            | str     | Speciation profile ID (referenced in SEIE or Point Sources)                                                                                         | :white_check_mark: |
| `CAS`               | str     | Unique identifier assigned to each individual chemical substance described in the open scientific literature                                        | :white_check_mark: |
| `Species_name`      | str     | Name of the individual chemical substance                                                                                                           | :white_check_mark: |
| `Profile_code`      | str     | Code that allows to track the source of information of each profile                                                                                 | :x:                |
| `SNAP_activity`     | str     | Emission subsector in SNAP nomenclature (6-digit code)                                                                                              | :x:                |
| `TOG_to_VOC_ratio`  | float64 | Ratio between Total Organic Gases and VOC                                                                                                           | :white_check_mark: |
| `Weight_percentual` | float64 | Share of the total original emission species (e.g., `nox_no2`, `nmvoc`, `pm25`) associated to each individual chemical substance. Expressed in mass | :white_check_mark: |
| `MWt`               | float64 | Molecular weight of each individual chemical substance in g/mol                                                                                     | :white_check_mark: |
| `Specie_ori`        | str     | Name of the original emission species (e.g., `nox_no2`, `nmvoc`)                                                                                    | :white_check_mark: |

> **Notes:**
>
> - Each combination of `P_spec` and `Specie_ori` must sum to 100% across its CAS entries.
> - CAS codes must exist in the corresponding [Individual Speciation File](#individual-speciation-file).
> - These profiles allow multiple original pollutants to share speciation patterns.

---

### Individual Speciation File

**Format:** CSV\
**Required:** Yes, when speciation is enabled\
**Description:**\
This file defines the mapping between intermediate pollutants (identified by CAS numbers) and the chemical species used by a given chemical mechanism (e.g. CB05, RACM).\
Each row corresponds to one individual compound, including its molecular weight, and how it maps to species in the target mechanism.

**Expected columns:**

| Column Name    | Type    | Description                                  | Required           |
|----------------|---------|----------------------------------------------|--------------------|
| `CAS`          | str     | CAS number of the intermediate pollutant     | :white_check_mark: |
| `Species_name` | str     | Name of the compound                         | :white_check_mark: |
| `<Species_1>`  | float64 | Relative contribution to mechanism species 1 | :white_check_mark: |
| `<Species_2>`  | float64 | ...                                          | :white_check_mark: |

> **Notes:**
>
> - The species columns vary depending on the chemical mechanism (e.g. `CB05`, `RACM`, `WRF_GHG`).
> - Each CAS can distribute to multiple mechanism species.
> - This file is combined with the speciation profile file to build full speciation mappings.
> - The first row from this file, `units`, specifies the units expected in the output file, which vary depending on the output model.
> - The second row from this file, `short_description`, provides a brief description for each chemical species.

---

### Global attributes

**Format:** CSV\
**Required:** Only if `output_model` is `CMAQ`, `WRF_CHEM` or `CHIMERE`\
**Description:**\
This file defines global attributes to be written into the NetCDF output file.\
It is required when generating output for `CMAQ`, `WRF_CHEM` or `CHIMERE` models and must provide all mandatory fields for the respective model.

**Expected columns:**

| Column Name | Type | Description                     | Required           |
|-------------|------|---------------------------------|--------------------|
| `attribute` | str  | Name of the global attribute    | :white_check_mark: |
| `value`     | str  | Value assigned to the attribute | :white_check_mark: |

**Model-specific required attributes:**

- For `output_model = CMAQ`, these attributes are required: `EXEC_ID`, `FTYPE`, `NTHIK`, `VGTYP`, `VGTOP`, `VGLVLS`, `GDNAM`
- For `output_model = WRF_CHEM`, these attributes are required: `DAMPCOEF`, `KHDIF`, `KVDIF`, `CEN_LAT`, `CEN_LON`, `DT`, `BOTTOM-TOP_GRID_DIMENSION`, `DIFF_OPT`, `KM_OPT`, `DAMP_OPT`, `MP_PHYSICS`, `RA_LW_PHYSICS`, `RA_SW_PHYSICS`, `SF_SFCLAY_PHYSICS`, `SF_SURFACE_PHYSICS`, `BL_PBL_PHYSICS`, `CU_PHYSICS`, `SF_LAKE_PHYSICS`, `SURFACE_INPUT_SOURCE`, `SST_UPDATE`, `GRID_FDDA`, `GFDDA_INTERVAL_M`, `GFDDA_END_H`, `GRID_SFDDA`, `SGFDDA_INTERVAL_M`, `SGFDDA_END_H`, `BOTTOM-TOP_PATCH_START_UNSTAG`, `BOTTOM-TOP_PATCH_END_UNSTAG`, `BOTTOM-TOP_PATCH_START_STAG`, `BOTTOM-TOP_PATCH_END_STAG`, `GRID_ID`, `PARENT_ID`, `I_PARENT_START`, `J_PARENT_START`, `PARENT_GRID_RATIO`, `NUM_LAND_CAT`, `ISWATER`, `ISLAKE`, `ISICE`, `ISURBAN`, `ISOILWATER`, `GRIDTYPE`, `MMINLU` 
- For `output_model = CHIMERE`, these attributes are required: `Title`, `Sub-title`, `Generating_process`, `Conventions`, `Domain` 

> **Notes:**
>
> - The `value` field must be written as a string, even if the value represents a number or a list.
> - Missing any required attribute will raise an error during NetCDF generation.

---

## YAML Files

### Sector Configuration

**Format:** YAML\
**Required:** Yes\
**Description:**\
This file defines the configuration for each emission sector to be processed. It includes input data paths, spatial proxies, profile references, and optionally a list of pollutants.

Each sector is defined under the `SECTORS` key and is identified by a unique code (e.g. `SNAP01`, `SNAP05`, etc.).\
The full structure and detailed behavior of this file are described in the [User Guide](HERMES_Delta_HowToConfigure#sector-description-file-yaml).

**Expected structure:**

- `Type`: Type of processing (currently always `"default"`).
- `Data`: Path to SEIE and optional point source files.
- `Proxies`: Spatial data sources (shapefiles or rasters).
- `Profiles`: Temporal, vertical, and speciation profile paths.
- `Pollutants`: Optional list of pollutants to process for the sector.

> **Note:**\
> The `spatial_proxy` column in the SEIE file must match one of the keys defined under the `Proxies` section.\
> Keys can be generic (e.g. `shapefile_point`) or custom (e.g. `shapefile_line_A`), and the model infers the geometry type from the key prefix.

See [User Guide - Sector Description File](HERMES_Delta_HowToConfigure#sector-description-file-yaml) for a complete specification and examples.

### Vertical Profiles

**Format:** YAML\
**Required:** Yes **Description:**\
This file defines the vertical distribution of emissions for each vertical profile ID.\
Each profile specifies the fraction of emissions to allocate at different altitudes (in meters).\
The values must be floats between `0` and `1`, and the sum of each profile must be **exactly 1.0**.

**Expected structure:**

```yaml
Vertical_profiles:
  <Vertical_Profile_ID_1>:
    <height_1>: <fraction>
    <height_2>: <fraction>
    ...
  <Vertical_Profile_ID_2>:
    0: 1.0  # Example: All emissions at surface level
```

**Example:**

```yaml
Vertical_profiles:
  V_050501_ES11:
    0: 0.6
    100: 0.3
    500: 0.1
  V_default:
    0: 1.0
```

> **Notes:**
>
> - The keys represent the height of the emission layer in meters.
> - The values are the fraction of total emissions allocated to that height.
> - Profiles are referenced from the `P_vert` column in the SEIE or Point Sources file.
> - Each profile must sum to 1.0. Profiles with incorrect totals will trigger an error.

### Region information

**Format:** YAML\
**Required:** Yes\
**Description:**\
This file maps each NUTS2 region code to its corresponding timezone and holiday region.\
It is used to correctly apply time-based transformations and holiday adjustments during temporal allocation.

**Expected structure:**

```yaml
<Region_Code>:
  Timezone: <timezone_string>
  Holidays_Region: <region_code_for_holidays>
```

**Example:**

```yaml
ES13:
  Timezone: Europe/Madrid
  Holidays_Region: CB
ES63:
  Timezone: Africa/Ceuta
  Holidays_Region: CE
ES70:
  Timezone: Atlantic/Canary
  Holidays_Region: CN
```

> **Notes:**
>
> - The `Timezone` field must be a valid tz-database name (e.g. `Europe/Madrid`, `Atlantic/Canary`).
> - The `Holidays_Region` should correspond to a region key supported by the holiday calendar system.
> - Every region in the `SEIE` file must have an entry in this file.

---

## Geostructures

Geostructure files define the geometries used for spatial allocation of emissions. These files can be provided in either **Shapefile** or **GeoJSON** format.

- If using a **GeoJSON**, all geometry and attribute data must be included in a single `.geojson` file.
- If using a **Shapefile**, the path must point to the `.shp` file, but the following companion files **must** be present in the same directory:
  - `.shx`: shape index file
  - `.dbf`: attribute table
  - `.prj`: projection information
  - (Optionally) `.cpg`: character encoding file, depending on platform and language settings

These files are typically referenced in the `Proxies` section of the sector YAML configuration.

### Proxies

**Format:** Shapefile or GeoJSON\
**Required:** Optional (used if spatial disaggregation is performed)\
**Description:**\
Proxies define the spatial distribution of emissions and are referenced by the `spatial_proxy` field in the [SEIE file](#seie-file).\
Each proxy must contain geometries and attributes that allow matching with SEIE data and controlling spatial allocation.

**Expected attributes:**

| Attribute Name | Type    | Required           | Description                                                                                                  |
|----------------|---------|--------------------|--------------------------------------------------------------------------------------------------------------|
| `proxy_code`   | str     | :white_check_mark: | Unique identifier used to match records in the [SEIE file](#seie-file).                                      |
| `weight`       | float64 | :white_check_mark: | Weight factor used when multiple geometries share the same `proxy_code`. Values are normalized per SEIE row. |
| `geometry`     | geom    | :white_check_mark: | Geometric representation (point, line, or polygon) of the emission area                                      |

> **Notes:**
>
> - The attribute column used as `proxy_code` must be present in the geometry file and match the value in the [SEIE file](#seie-file).
> - For each row in the [SEIE file](#seie-file), the model filters geometries in the proxy file whose `proxy_code` matches the one declared in the SEIE. If multiple geometries share the same code, their `weight` values are used to compute relative contributions, and are automatically normalized to sum to 1.
> - The geometry type is inferred from the YAML key (e.g., `shapefile_point_*` for point-based proxies).

### Regions

**Format:** Shapefile or GeoJSON\
**Required:** Yes \
**Description:**\
Region geometry files define administrative or custom boundaries, such as NUTS2 regions.\
They are used to intersect or clip emission sources and assign them to regional codes such as `NUTS2_code`.

**Expected attributes:**

| Attribute Name | Type | Required           | Description                                     |
|----------------|------|--------------------|-------------------------------------------------|
| `NUTS_ID`      | str  | :white_check_mark: | Region identifier code (e.g. `ES11`, `ITC4`)    |
| `geometry`     | geom | :white_check_mark: | Polygon or multipolygon representing the region |

> **Notes:**
>
> - The shapefile or GeoJSON must contain one polygon (or multipolygon) per region.
> - The `NUTS_ID` is used to match with the `NUTS2_code` column in the [SEIE file](#seie-file).
> - The coordinate reference system should be WGS84 (EPSG:4326) or another projection compatible with model requirements.

---

## Raster Files

Raster inputs are used to support spatial disaggregation of emissions based on auxiliary data such as population, land use, or urban classification.

There are two types of rasters supported:

- **Numerical rasters** (e.g., population): their values are continuous and are used to distribute emissions proportionally. The contribution to each output grid cell is computed as the sum of the raster values overlapping the destination cell, weighted by the area of overlap.
- **Categorical rasters** (e.g., land use, urbanisation types): only specific categories listed in `proxy_code` are used. The weight assigned to each output cell is the fraction of the total relevant area (i.e., area of the category within the input raster) that overlaps the destination cell. Only areas matching the specified categories are included in the normalization.

Each raster must be aligned with the domain spatial reference and resolution, or be reprojectable to the model domain.

### Population Raster

**Format:** GeoTIFF\
**Required:** Optional\
**Description:**\
Population data raster used to distribute emissions based on population density. Values are continuous and summed over each destination grid cell, weighted by the area of overlap with the input raster.\
Population and urbanisation rasters must share the **same projection and resolution**.

**Default raster used:**

- **Filename**: `GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0.tif`
- **Source**: [Global Human Settlement Layer (GHSL) – Copernicus](https://ghsl.jrc.ec.europa.eu/download.php?ds=pop)
- **Projection**: Mollweide (EPSG:54009)
- **Resolution**: 1 km
- **Tested download date**: April 11, 2025

---

### Land Use Raster

**Format:** GeoTIFF\
**Required:** Optional\
**Description:**\
Categorical raster describing land cover types. Only categories listed in the `proxy_code` column are used, and the weight of each destination cell is based on the share of matching land use category area in the source grid.

**Default raster used:**

- **Filename**: `U2018_CLC2018_V2020_20u1.tif`
- **Source**: [CORINE Land Cover 2018 – Copernicus](https://land.copernicus.eu/en/products/corine-land-cover/clc2018)
- **Projection**: ETRS89 / LAEA Europe (EPSG:3035)
- **Resolution**: 100 m
- **Tested download date**: April 11, 2025

> **Notes:**
>
> - This is a categorical raster with up to 44 thematic classes (e.g., urban fabric, agricultural areas, forests).
> - Only areas matching the selected `proxy_code` categories are considered.

---

### Urbanisation Type Raster

**Format:** GeoTIFF\
**Required:** Optional\
**Description:**\
Categorical raster indicating the level of urbanisation (e.g., urban center, dense suburb, rural).\
Only categories referenced in the `proxy_code` column are used for spatial disaggregation.\
Urbanisation and population rasters must share the **same projection and resolution**.

**Default raster used:**

- **Filename**: `GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_V1_0.tif`
- **Source**: [Global Human Settlement Layer (GHSL) – Copernicus](https://ghsl.jrc.ec.europa.eu/download.php?ds=smod)
- **Projection**: Mollweide (EPSG:54009)
- **Resolution**: 1 km
- **Tested download date**: April 11, 2025

---

### Crop maps

**Format:** GeoTIFF\
**Required:** Optional\
**Description:**\
Categorical raster containing agricultural land use data. Categories represent types of crops (e.g., cereals, orchards, vineyards).\
Used to spatially disaggregate emissions based on agricultural practices.

**Default raster used:**

- **Filename**: `EU_CropMap_22_v1_stratum_EU27-HR.tif`
- **Source**: [EU Crop Map 2022 – JRC](https://data.jrc.ec.europa.eu/dataset/555e5d1d-1aae-4320-a716-2e6d18aa1e7c)
- **Projection**: Common EU projection (TBC)
- **Resolution**: 10 m
- **Tested download date**: April 11, 2025
- **How to cite**: European Commission, Joint Research Centre (JRC) (2022): EUCROPMAP 2022. European Commission, Joint Research Centre (JRC) \[Dataset\] doi: 10.2905/555e5d1d-1aae-4320-a716-2e6d18aa1e7c PID: http://data.europa.eu/89h/555e5d1d-1aae-4320-a716-2e6d18aa1e7c

> **Note:** For categorical rasters (land use, urbanisation, crop types), only values listed in `proxy_code` will be used in spatial disaggregation.
