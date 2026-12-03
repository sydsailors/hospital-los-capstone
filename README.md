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

### Key Findings

- Patients who reported excellent physical health averaged 3.16 nights at the hospital, while those who reported poor physical health averaged 7.22 nights at the hospital.
- Patients who reported excellent mental health averaged 3 nights and patients who reported poor mental health averaged 8.34 nights. 
- Patients who reported having diabetes averaged 5.87 nights at the hospital, compared to an average of 4.46 nights for those without diabetes.
- Northeast had the highest average length of stay at 5.37 nights, while the West had the lowest average length of stay at 3.9 nights.

## Predictive Modeling

I used two machine learning algorithms to analyze my data:

- Linear Regression 
- Decision Tree Regression

### Target Variable

`NUMNIGHX` - Number of nights spent in the hospital. 

### Predictor Variables

- `AGE24X` 
- `SEX`
- `RACETHX`
- `RTHLTH53`
- `MNHLTH53`
- `INSCOV24`
- `REGION24`
- `EMERROOM`
- `ANYOPER`
- `RSNINHOS`
- `DIABDX M18`
- `HIBPDX`
- `CHDDX`
- `STRKDX`
- `ASTHDX`

### Training and Testing 

- Training dataset: 1,522 hospital stays.
- Testing dataset: 390 hospital stays. 
- Patient-grouped splitting `GroupShuffleSplit`.
- Five-fold grouped cross-validation using `GroupKFold`.
- Median imputation for missing numerical values. 
- Most-frequent imputation for missing categorical values.
- One-hot encoding for categorical variables. 

## Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² (Coefficient of Determination)

### Cross-Validation Results

| Model | MAE (nights) | RMSE (nights) | R² |
|---|---:|---:|---:|
| Linear Regression | 3.963 | 7.918 | 0.016 |
| Decision Tree Regression | 3.925 | 8.761 | -0.223 |

The Linear Regression model was selected as the preferred model as it showed a lower RMSE and higher R². 

### Linear Regression Test Results 

| Metric | Result |
|---|---:|
| MAE | 4.025 nights |
| RMSE | 7.454 nights |
| R² | 0.007 |

Both models showed limited predictive accuracy. The actual versus predicted and residual plots revealed that the Linear Regression model frequently underestimated longer hospital stays. 

![Actual vs Predicted](./reports/actual_vs_predicted.png)

## Limitations

- Limited availability of detailed clinical variables.
- Potential recall or reporting errors in household reported data. 
- Right skewed distribution of hospital length of stay. 
- Limited predictive performance of selected models. 
- Unweighted analysis, limiting generalizability to the overall U.S. population. 

The observed relationships do not establish causation or statistical significance. 

## Future Improvements 

- Incorporate additional clinical predictor variables. 
- Explore alternative machine learning algorithms. 
- Investigate alternative approaches to modeling right skewed outcomes. 

## Author

Sydney R. Sailors, BSRC, CRT, RRT

- Master of Science in Data Analytics - Northwest Missouri State University
- Bachelor of Science in Respiratory Care - University of Kansas Medical Center
- Respiratory Therapist

## Acknowledgements

- Agency for Healthcare Research and Quality (AHRQ)
- Medical Expenditure Panel Survey (MEPS)
- Northwest Missouri State University