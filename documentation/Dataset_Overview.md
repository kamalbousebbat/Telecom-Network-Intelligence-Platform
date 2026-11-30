# Performance Management Counters from Live 5G, 4G and 2G Radio Access Network

This repository contains an anonymised dataset of Radio Access Network (RAN)
Performance Management (PM) counters collected from live commercial 2G, 4G and
5G base stations. Measurements are aggregated at 15-minute intervals and include
utilisation, CQI, RRC users, active users, data volume, MIMO rank, and energy
consumption indicators.

Dataset DOI: https://doi.org/10.5281/zenodo.17815388  
Version: v1

The dataset is described in detail in the accompanying Data Descriptor.

## Files

The dataset is provided as three independent ZIP archives:

- `Dataset_01.zip`: LTE 2100 MHz, NR 1800 MHz
- `Dataset_02.zip`: LTE 1800 MHz, NR 2100 MHz
- `Dataset_03.zip`: GSM 900 MHz, LTE 700/800/1800 MHz, NR 2100/3500 MHz

Each archive is self-contained, organised by baseband, and contains one CSV file
per radio technology/frequency configuration.

Each CSV file contains the mandatory columns:

- `Base station`: anonymised base-station identifier
- `Sector`: sector number within the radio unit
- `Timestamp`: measurement timestamp in UTC

The remaining columns are technology-specific PM counters. See the Data
Descriptor for the full field dictionary.

## Notes for reuse

- RB utilisation should be interpreted together with the configured channel
  bandwidths described in the Data Descriptor.
- CQI values are UE-reported CQI index values; the active CQI table
  configuration is not included.
- Energy consumption is reported at radio-unit and baseband level, not as direct
  per-cell energy consumption.
- Missing and zero values are preserved to reflect the original operational
  PM-counter exports and should be handled according to the intended analysis.

## Licence

The dataset is released under the Creative Commons Attribution 4.0 International
licence (CC BY 4.0).

## Citation

For reuse and reproducibility, users of the dataset should cite both the Data
Descriptor and the version-specific Zenodo DOI corresponding to the dataset
version used.

Dataset record:

Peter Lehoczký, Matúš Turcsány, Laura Krajčovičová, Filip Zatroch, Marcel Kajan,
and Marek Galinski. *Performance Management Counters from Live 5G, 4G and 2G
Radio Access Network* [Dataset]. Zenodo.
https://doi.org/10.5281/zenodo.17815388 (2026).



# Dataset Description

## 1. Overview

The dataset contains **telecommunication network performance data** collected from different base stations and radio sectors.

It covers three generations of mobile network technologies:

- **2G (GSM):** Global System for Mobile Communications.
- **4G (LTE):** Long-Term Evolution.
- **5G (NR):** New Radio.

The dataset provides information about network performance, resource utilization, user activity, data traffic, signal quality indicators, and energy consumption.

Each record represents measurements associated with a specific base station, sector, and timestamp.

## 2. Dataset Structure

The dataset is organized into six CSV files covering different frequency bands.

| Technology | Frequency Band | Dataset File | Directory |
|---|---|---|---|
| 2G | 900 MHz | `Dataset_03_GSM_900.csv` | `Baseband_01` |
| 4G | 700 MHz | `Dataset_03_LTE_700.csv` | `Baseband_02` |
| 4G | 800 MHz | `Dataset_03_LTE_800.csv` | `Baseband_02` |
| 4G | 1800 MHz | `Dataset_03_LTE_1800.csv` | `Baseband_02` |
| 5G | 2100 MHz | `Dataset_03_NR_2100.csv` | `Baseband_02` |
| 5G | 3500 MHz | `Dataset_03_NR_3500.csv` | `Baseband_03` |

## 3. Common Columns

The following columns are available across the three network technologies.

| Column | Description |
|---|---|
| `Base station` | Identifier of the network base station. |
| `Sector` | Identifier of the sector associated with the base station. |
| `Timestamp` | Date and time when the measurements were recorded. |
| `Radio unit energy consumption` | Energy consumption measurement of the radio unit. |
| `Baseband energy consumption` | Energy consumption measurement of the baseband unit. |

## 4. 2G Dataset (GSM)

The 2G dataset contains performance indicators related to GSM network resource allocation and utilization.

### 2G-specific columns

| Column | Description |
|---|---|
| `2G TS available` | Number of available Time Slots (TS) in the GSM network. |
| `2G TS used` | Number of Time Slots currently used. |
| `2G TS utilization` | Percentage of available Time Slots being utilized. |

## 5. 4G Dataset (LTE)

The 4G datasets contain performance indicators related to LTE network traffic, connected users, radio resource utilization, channel quality, and MIMO transmission.

### 4G-specific columns

| Column | Description |
|---|---|
| `4G max active users DL` | Maximum number of active users in the Downlink direction. |
| `4G max active users UL` | Maximum number of active users in the Uplink direction. |
| `4G data volume DL` | Volume of data transmitted in the Downlink direction. |
| `4G data volume UL` | Volume of data transmitted in the Uplink direction. |
| `4G max RRC users` | Maximum number of users with an RRC connection. |
| `4G RB utilization` | Utilization of LTE Resource Blocks (RBs). |
| `4G CQI rank 1` | Channel Quality Indicator measurement for rank 1. |
| `4G CQI rank 2` | Channel Quality Indicator measurement for rank 2. |
| `4G CQI rank 3` | Channel Quality Indicator measurement for rank 3. |
| `4G CQI rank 4` | Channel Quality Indicator measurement for rank 4. |
| `4G RRC users` | Number of users with an active Radio Resource Control (RRC) connection. |
| `4G active users UL` | Number of active users in the Uplink direction. |
| `4G active users DL` | Number of active users in the Downlink direction. |
| `4G MIMO rank DL` | MIMO rank measurement in the Downlink direction. |

## 6. 5G Dataset (NR)

The 5G datasets contain performance indicators related to NR network traffic, connected users, radio resource utilization, channel quality, and MIMO transmission.

### 5G-specific columns

| Column | Description |
|---|---|
| `5G max active users DL` | Maximum number of active users in the Downlink direction. |
| `5G max active users UL` | Maximum number of active users in the Uplink direction. |
| `5G data volume DL` | Volume of data transmitted in the Downlink direction. |
| `5G data volume UL` | Volume of data transmitted in the Uplink direction. |
| `5G max RRC users` | Maximum number of users with an RRC connection. |
| `5G RB utilization` | Utilization of 5G Resource Blocks (RBs). |
| `5G CQI rank 1` | Channel Quality Indicator measurement for rank 1. |
| `5G CQI rank 2` | Channel Quality Indicator measurement for rank 2. |
| `5G CQI rank 3` | Channel Quality Indicator measurement for rank 3. |
| `5G CQI rank 4` | Channel Quality Indicator measurement for rank 4. |
| `5G RRC users` | Number of users with an active Radio Resource Control (RRC) connection. |
| `5G active users UL` | Number of active users in the Uplink direction. |
| `5G active users DL` | Number of active users in the Downlink direction. |
| `5G MIMO rank DL` | MIMO rank measurement in the Downlink direction. |

## 7. Terminology

| Term | Description |
|---|---|
| GSM | Global System for Mobile Communications (2G). |
| LTE | Long-Term Evolution (4G). |
| NR | New Radio (5G). |
| DL | Downlink: data transmission from the base station to the user. |
| UL | Uplink: data transmission from the user to the base station. |
| RRC | Radio Resource Control: protocol responsible for controlling radio connections. |
| RB | Resource Block: basic unit of radio resource allocation in LTE and NR. |
| CQI | Channel Quality Indicator: indicator of radio channel quality. |
| MIMO | Multiple Input Multiple Output: technology using multiple antennas for data transmission. |
| TS | Time Slot: time resource used in GSM communication. |

## 8. Notes

- The dataset covers three network generations: 2G, 4G, and 5G.
- The 4G and 5G datasets share a similar structure, making performance comparisons possible.
- Different frequency bands are represented by separate CSV files.
- Some columns may contain missing values (`NaN`).
- The exact measurement units for energy consumption and data volume should be confirmed using the original dataset documentation.
- CQI rank columns are documented as separate rank measurements; their precise interpretation should be verified against the dataset's original technical documentation.

## Data quality

check profiling notebooks 




