# Data Provenance & Transformations

## 1. Source Data Origin
The dataset is derived from the **World Bank's Human Capital Project (HCP)**, which aggregates health metrics from the **World Health Organization (WHO) Global Health Observatory (GHO)**.

- **Original Dataset Name**: Prevalence of hypertension (%), ages 30-79
- **Source ID**: `WB_HCP_HYPERTENSION`
- **Primary Source**: World Health Organization (WHO)
- **Data Period**: 1990 - 2019
- **Access Date**: January 2026

## 2. Data Collection Methodology
The original data was collected through a combination of population-based surveys and surveillance systems in 192 economies. The data represents the age-standardized prevalence of hypertension among adults aged 30-79 years.

**Hypertension Definition used in Source:**
- Systolic Blood Pressure (SBP) ≥ 140 mmHg
- OR Diastolic Blood Pressure (DBP) ≥ 90 mmHg
- OR Currently taking medication for hypertension.

## 3. Data Transformations (ETL Process)
To make this dataset user-friendly for Kaggle, the following cleaning and transformation steps were applied to the raw file (`WB_HCP_HYPERTENSION.csv`):

### Step 1: Column Selection
The raw file contained SDMX-JSON style structure with many metadata columns. We extracted only the core analytical variables:
- **`REF_AREA`** → Renamed to **`Country Code`**
- **`REF_AREA_LABEL`** → Renamed to **`Country`**
- **`TIME_PERIOD`** → Renamed to **`Year`**
- **`SEX_LABEL`** → Renamed to **`Gender`**
- **`OBS_VALUE`** → Renamed to **`Hypertension Prevalence (%)`**

### Step 2: Structuring & Cleaning
- **Header Correction**: The raw CSV required parsing to correctly identify the header row containing standard SDMX codes.
- **Type Conversion**: 
  - `Year` converted to integer.
  - `Hypertension Prevalence (%)` converted to float.
- **Missing Values**: removed rows where critical data (Country, Year, or Value) was missing.

### Step 3: Sorting
- The data was sorted by `Country`, `Year` (Ascending), and `Gender` to ensure a logical time-series structure.

### Step 4: Final Output
- The processed data was exported as a clean CSV file: `Hypertension_Prevalence_1990-2019.csv`.

## 4. Intended Use
This dataset is intended for:
- Time-series analysis of global health trends.
- Comparative studies between different geographic regions.
- Educational use in examining public health data.

## 5. Contact
For questions regarding the refinement process, please contact the curator:
- **Name**: Tabarak Allah Khan
- **Profile**: [Kaggle Profile](https://www.kaggle.com/tabarakalizai) | [GitHub Profile](https://github.com/TabarakAllahKhan)
