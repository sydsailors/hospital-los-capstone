# Analyzing Factors Associated with Hospital Length of Stay in the U.S.

## Project Description

Hospital length of stay is an important healthcare measure that can 
benefit healthcare organizations by supporting staffing decisions, 
discharge planning, and resource allocation.

This project examined the factors associated with hospitalization 
duration in the United States and evaluated whether patient and 
hospitalization characteristics could accurately predict length of stay.

This project was completed as part of the Master of Science in Data 
Analytics program at Northwest Missouri State University. 

## Project Objectives

- Examine the distribution of hospital length of stay.
- Identify relationship between patient characteristics and hospitalization duration.
- Evaluate differences in length of stay across demographic groups, health conditions, and hospitalization characteristics.
- Develop machine learning models to predict hospital length of stay. 
- Compare model performance and identify limitations and opportunities for future research.

## Data Sources

Data used for this project was obtained from the Agency for Healthcare Research and Quality's 
(AHRQ) Medical Expenditure Panel Survey (MEPS). 

- [MEPS HC-254D: 2024 Hospital Inpatient Stays](https://meps.ahrq.gov/data_stats/download_data_files_detail.jsp?cboPufNumber=HC-254D)
- [MEPS HC-256: 2024 Full Year Consolidated Data](https://meps.ahrq.gov/data_stats/download_data_files_detail.jsp?cboPufNumber=HC-256)

| Dataset | Records | Attributes |
|---|---:|---:|
| Hospital Inpatient Stays | 1,912 | 50 |
| Full Year Consolidated Data | 19,140 | 1,615 |
| Final Cleaned Dataset | 1,912 | 20 |

The datasets were merged using the common person identifier (`DUPERSID`) to incorporate both patient 
level and hospitalization level information.

## Tools and Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebooks
- Visual Studio Code 
- Git and GitHub
- uv
- LaTeX and Overleaf

## Project Methodology

- Topic selection
- Data collection
- Data preparation
- Exploratory data analysis
- Analysis and visualization
- Interpretation
- Final report

## Data Preparation

The data preparation step included:

- Selecting relevant attributes from both MEPS datasets.
- Identifying and replacing special numerical missing value codes. 
- Examining multiple patient identifiers.
- Merging the datasets using left join. 
- Retaining multiple hospitalizations associated with the same patient.
- Exporting the cleaned dataset. 

## Exploratory Data Analysis

Exploratory data analysis was performed using descriptive statistics, performing group comparisons, 
and creating visualizations such as box plots, histograms, and bar charts to examine the distribution 
of hospital length of stay and identify relationships between variables. 

### Length of Stay Summary 
| Statistic | Length of Stay |
|---|---:|
| Number of hospital stays | 1,912 |
| Mean | 4.88 nights |
| Median | 3 nights |
| Minimum | 1 night |
| Maximum | 155 nights |
| Potential outliers | 156 stays |

The distribution was positively skewed, or right skewed, which indicates that most hospitalizations were relatively short.

