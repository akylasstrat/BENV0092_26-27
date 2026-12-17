# Week 1 | UCL smart meter data

We study **Robin_education_Margarito** in **2017**, a college laboratory at the Robin site (University College London). The pseudonym is the dataset identifier, not the building's public name. Metadata report a floor area of 8,468 m² and the Europe/London timezone.

## Sources and references

Miller, C., Kathirgamanathan, A., Picchetti, B. et al. (2020), [‘The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition’](https://doi.org/10.1038/s41597-020-00712-x), *Scientific Data*, 7, 368.

- [BDG2 dataset and documentation](https://github.com/buds-lab/building-data-genome-project-2)
- [Archived dataset release](https://zenodo.org/records/3887306)
- [Meter units and source cleaning](https://github.com/buds-lab/building-data-genome-project-2/wiki/Meters-data-features)

The extract retains the CC BY-SA 4.0 source licence and attribution. [CC BY-SA 4.0 licence](https://creativecommons.org/licenses/by-sa/4.0/).

## Selected building

`robin_education_margarito_2017.csv` contains 8,760 hourly rows, 1 January–31 December 2017. Columns:

| Column | Meaning |
|---|---|
| `timestamp` | Recorded building timestamp; supplied hourly index retained |
| `electricity_kwh` | Electricity energy per hourly interval, kWh |
| `hotwater_kwh` | Thermal energy delivered through hot water per hourly interval, kWh; not water volume |
| `air_temperature_c` | Observed Robin-site air temperature, °C |

The energy columns come from the **cleaned**, full-precision electricity and hot-water tables, not the Kaggle or memory-efficient tables. Source cleaning has already removed selected anomalous readings; the tutorial does not infer their cause. Weather is measured, not forecast. The extract has no missing electricity readings, 24 missing hot-water readings and seven missing temperatures. Source values, including heat-meter zeros, are retained. There are no duplicate or absent hourly timestamps. No timezone conversion or imputation is applied to this extract.

## Comparing buildings

The extracts come from the BENV0169 Robin case study. The three electricity columns in `robin_group_electricity_2017_week.csv` contain hourly energy (kWh) for a laboratory, residence and office from 6 to 12 February 2017. We use them as a hypothetical group.

The usage profiles give mean hourly electricity use by building and day type for 8 January to 30 September. Each building's retained maximum is one. The quality file records exclusions for missing readings and constant runs of at least 24 hours. Use the profiles to compare daily patterns and the meter readings to calculate demand in kW.
