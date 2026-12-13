# Mortality Data Analysis and Visualization in R

**Academic project | Data Science | UNIR**

## Overview

This project analyzes mortality statistics in Spain using R. It covers the full workflow: data import, cleaning, transformation, exploratory analysis and visualization. The goal is to identify mortality patterns by age group and sex for three causes of death: **leukemia**, **meningitis** and **Alzheimer's disease**.

📄 **[View the full HTML report]("https://isaacmyj93.github.io/data-science-portfolio/estadistica/actividad-1_Visualizacion_datos_en_R/Limpieza_analisis_visualizacion.html")**

## Key findings

- Alzheimer's disease accounts for **79.4%** of deaths among the three causes studied (**6,636 of 8,355**).
- Women account for **72%** of Alzheimer's deaths (4,781 vs. 1,855), while men account for **58%** of leukemia deaths (964 vs. 694).
- **84.5%** of Alzheimer's deaths occur at age 80 or older.
- The age group with the most deaths is **85–89 years** (2,233 deaths).
- Meningitis records too few deaths (**61**) to identify reliable trends by age or sex.

> These are absolute counts for a single year, not population-adjusted rates. They describe the distribution of deaths but do not measure risk.

## Visualizations

![Deaths by cause and sex](img/deaths_by_cause_sex.png)

![Deaths by age group and sex for each cause](img/deaths_by_age_sex.png)

## Data quality issue solved

The `Total` column uses `.` as a thousands separator. When read as numeric, R interpreted it as a decimal point, so values such as `"1.420"` became `1.42` and then `142` after cleaning. **1,278 deaths were silently lost** and two of the analysis results were wrong.

**Fix:** the column is read as text (`colClasses = c(Total = "character")`), the separator is removed with `gsub()` and the values are then converted to numbers. The result was validated by checking the filtered total (8,355 deaths).

## Workflow

1. **Import** the CSV (`;` separator, Latin-1 encoding).
2. **Inspect** the structure, data types, missing values and duplicates.
3. **Clean**: convert `Total` to numeric and turn categorical variables into ordered factors.
4. **Filter**: men and women separately, three causes, ages 1 and over.
5. **Analyze**: aggregate deaths by age group, cause and sex.
6. **Visualize** with `ggplot2` and interpret the results.

## Dataset

**File:** `Defunciones_causa_edad_sexo.csv`
**Source:** INE (Spanish National Statistics Institute), deaths by cause, sex and age group.

| Variable | Description |
|---|---|
| `Edad` | Age group |
| `Causas (lista reducida)` | Cause of death (short list) |
| `Sexo` | Sex |
| `Total` | Number of deaths |

## Technologies

- **R** and **RStudio**
- **R Markdown** for reproducible reporting
- **Packages:** `tidyverse` (`dplyr`, `ggplot2`, `stringr`), `knitr`

## Project structure

```text
├── Defunciones_causa_edad_sexo.csv
├── Limpieza_analisis_visualizacion.Rmd
├── Limpieza_analisis_visualizacion.html
├── img/
│   ├── deaths_by_cause_sex.png
│   └── deaths_by_age_sex.png
└── README.md
```

## How to run

1. Clone the repository.
2. Open `Limpieza_analisis_visualizacion.Rmd` in RStudio.
3. Install the packages if needed: `install.packages(c("tidyverse", "knitr"))`
4. Click **Knit** to generate the report.

## Limitations

- Single-year data: no trends over time.
- Absolute counts, not rates per inhabitant.
- Only three causes of death are analyzed, and infants under 1 year are excluded.
- The analysis is descriptive and does not establish causes.

## Author

**Isaac Montero Jiménez**, Data Science student at UNIR, with a background in Multiplatform Application Development.

**GitHub:** [IsaacMyJ93](https://github.com/IsaacMyJ93)

---

*Academic project developed for learning and portfolio purposes.*