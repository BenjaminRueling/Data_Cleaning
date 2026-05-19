# Data_Cleaning

## Description

This project focuses on data cleaning and preprocessing  
workflows using pandas, and machine learning techniques to  
handle missing values, transform raw datasets, correct inconsistent  
data, and prepare structured data for analytics and predictive  
modeling applications.

## Features
- Handling Missing Values
- Scaling and Normalization
- Parsing Dates
- Character Encodings
- Inconsistent Data Entry

## Installation

Clone the repository:

```bash
git clone https://github.com/BenjaminRueling/Data_Cleaning.git
```

Enter the directory:

```bash
cd Data_Cleaning 
```

### Install dependencies

Install dependencies using Poetry:
```bash
poetry install --no-root
```
Or use pip:
```bash
pip install -r requirements.txt
```
_ _ _

## Notes

Additional notes or important information.

## Author

Benjamin Rüling

## Created On

Tue May 19 21:19:47 CEST 2026

## Project Structure

``` text
Data_Cleaning
├── 1. Handling_missing_values.ipynb
├── 2. Scaling_and_normalization.ipynb
├── 3. Parsing Dates.ipynb
├── 4. Character_encodings.ipynb
├── 5. Inconsistent_data_entry.ipynb
├── Datasets
│   ├── Building_Permits.csv
│   ├── PoliceKillingsUS.csv
│   ├── df_utf-8.csv
│   ├── eq_database.csv
│   ├── ks-projects-201612.csv
│   ├── ks-projects-201801.csv
│   ├── pakistan_intellectual_capital.csv
│   └── ve_database.csv
├── LICENSE
├── README.md
├── poetry.lock
├── pyproject.toml
└── requirements.txt

1 directory, 18 files
```

## Dependencies

- python==3.13.13
- chardet==5.2.0
- fuzzywuzzy==0.18.0
- matplotlib==3.10.9
- numpy==2.4.4
- pandas==3.0.2
- seaborn==0.13.2

## Data

Data is stored inside the Datasets directory:

```text
Datasets
├── Building_Permits.csv
├── PoliceKillingsUS.csv
├── df_utf-8.csv
├── eq_database.csv
├── ks-projects-201612.csv
├── ks-projects-201801.csv
├── pakistan_intellectual_capital.csv
└── ve_database.csv

0 directories, 8 files
```

## License 

MIT