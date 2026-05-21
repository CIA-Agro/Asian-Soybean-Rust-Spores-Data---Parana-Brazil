# Asian-Soybean-Rust-Spores-Data---Parana-Brazil
This repository contains processed monitoring data of Phakopsora pachyrhizi (Asian soybean rust) spores in:

2020–2021
2021–2022
2022–2023

# Preprocessing

To ensure consistency and suitability for machine learning and epidemiological modeling, the following preprocessing steps were applied:

normalization of detection dates;
spatial aggregation of nearby collectors into a regular geographic grid;
removal of inconsistent or incomplete records;
computation of derived temporal attributes.

The processed dataset was used for training and evaluating spatio-temporal prediction models of Asian soybean rust dissemination.

# Dataset Fields  Field	Description
LatitudeDecimal	Latitude of the monitoring collector in decimal degrees
LongitudeDecimal	Longitude of the monitoring collector in decimal degrees
FirstSporeDate	First date on which P. pachyrhizi spores were detected
DetectionStatus	Binary or categorical indication of spore detection
SeasonStart	Initial date of the soybean crop season
DaysAfterSeasonStart	Number of days elapsed since the start of the crop season
Intended Use

--------------------------------------------------------------------------------
This dataset is intended for research involving:

epidemiological analysis;
spatial and temporal modeling;
graph-based learning;
crop disease forecasting;
agricultural monitoring systems.
Data Source

Raw monitoring data were provided by the Alerta Ferrugem program maintained by IDR-Paraná.

License

This dataset is distributed under the CC BY 4.0 license.
