This project replicates portions of the analysis from The Race between Education and Technology using U.S. Census microdata in R. The project focuses on historical patterns in education, occupation, and demographic outcomes across Census samples from 1970–1990.


# Replicating Goldin & Katz (2002) in R

This project replicates portions of the empirical analysis from *The Race Between Education and Technology* by Claudia Goldin and Lawrence Katz using U.S. Census microdata from IPUMS USA.

The analysis was conducted in R and focuses on demographic, educational, and occupational patterns across the 1970, 1980, and 1990 U.S. Census samples.

---

## Project Goals

- Recreate portions of the Goldin & Katz analysis
- Practice working with large-scale Census microdata
- Perform data cleaning and transformation in R
- Estimate regression models using demographic and education variables
- Produce reproducible research workflows

---

## Data Source

Data were obtained from IPUMS USA:
https://usa.ipums.org/usa/

Because the raw Census extract is large (~833 MB) and subject to IPUMS distribution policies, the raw data are not included in this repository.

Download instructions are available in:

```text
data/data_download_instructions.md
```

---

## Variables Used

The project uses the following IPUMS variables:

- YEAR
- SAMPLE
- SERIAL
- HHWT
- CLUSTER
- STRATA
- GQ
- PERNUM
- PERWT
- SEX
- AGE
- MARST
- RACE
- RACED
- BPL
- BPLD
- EDUC
- EDUCD
- OCC1990

---

## Repository Structure

```text
├── data/          # Data documentation and download instructions
├── scripts/       # R scripts for cleaning and analysis
├── output/        # Regression tables, figures, and results
├── paper/         # Final writeup/report
└── README.md
```

---

## Methods

The workflow includes:

1. Downloading Census microdata from IPUMS USA
2. Importing fixed-width data into R
3. Cleaning and recoding demographic variables
4. Constructing analytical samples
5. Running regression models
6. Producing summary statistics and visualizations

---

## Tools Used

- R
- tidyverse
- haven
- dplyr
- ggplot2

---

## Author

[Your Name]

Undergraduate research project in economics/data analysis.