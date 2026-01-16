# 🩸 Global Hypertension Prevalence (1990-2019)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)

## 📌 Project Overview
This repository contains a refined analysis-ready dataset on the **Prevalence of Hypertension** among adults (ages 30-79) across 192 economies. The data spans a 30-year period (**1990–2019**) and is sourced from the World Health Organization (WHO) and the World Bank.

The project aims to make this critical public health data easily accessible for data scientists, researchers, and epidemiologists to analyze global trends in cardiovascular health.

## 📂 Repository Structure

```
├── Hypertension_Prevalence_1990-2019.csv  # 🧹 Refined, analysis-ready dataset
├── analysis.ipynb                         # 📊 Integrated Jupyter Notebook for EDA
├── dataset_guide.md                       # 📖 Detailed dataset documentation
├── provenance.md                          # 🧬 Data provenance & transformation steps
├── SEO_AEO.md                             # 🔎 SEO/AEO optimized metadata
└── image_prompt.txt                       # 🎨 AI image generation prompt
```

## ⚙️ Data Refinement Process
We performed a rigorous ETL (Extract, Transform, Load) process to ensure data quality and usability:

1.  **Extraction**: Raw data was ingested from the World Bank's Human Capital Project (HCP) archives.
2.  **Cleaning**:
    *   Parsed complex SDMX-JSON structures.
    *   Standardized column names (e.g., changing `REF_AREA` to `Country Code`).
    *   Filtered out missing or corrupted records.
    *   Enforced strict data typing for years and prevalence percentages.
3.  **Refinement**:
    *   Sorted data chronologically and by country for time-series consistency.
    *   Validated gender disaggregation (Male, Female, Total).

## 📊 Dataset Contents
The final processed file, `Hypertension_Prevalence_1990-2019.csv`, includes:
*   **Country**: 192 Economies
*   **Year**: 1990 - 2019
*   **Gender**: Male, Female, Total
*   **Metric**: Age-standardized hypertension prevalence (%)

## 📜 Citation & Source
If you use this dataset in your research or analysis, please cite the original data sources:

> **World Health Organization (WHO) Global Health Observatory**
> & **World Bank Human Capital Project (HCP)**
>
> *Indicator: Prevalence of hypertension among adults aged 30-79 years.*

**Original Source Access**: [WHO GHO Data](https://www.who.int/data/gho)

## 👨‍💻 Author & Curator
**Tabarak Allah Khan**
*   [Kaggle Profile](https://www.kaggle.com/tabarakalizai)
*   [GitHub Profile](https://github.com/TabarakAllahKhan)
*   [LinkedIn Profile](https://www.linkedin.com/in/tabarakallahkhan/)

---
*This refined dataset is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0).*
