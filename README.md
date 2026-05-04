Project Overview
This project focuses on the development of a predictive model designed to estimate individual medical insurance charges. By analyzing a variety of health and demographic factors, the project identifies which variables—such as lifestyle choices or physical characteristics—have the most significant impact on insurance premiums. This type of analysis is essential for insurance providers to set competitive rates and for consumers to understand their healthcare costs.  


Dataset Attributes
The analysis is performed on a dataset containing 1,338 records, focusing on the following specific features:  
Age: The age of the primary beneficiary.  
Sex: The gender of the insurance contractor (male or female).  
BMI (Body Mass Index): A measure of body fat based on height and weight (kg/m, with the dataset's average being 30.66.  
Children: The number of dependents covered by the health insurance.  
Smoker: A categorical variable indicating whether the individual smokes.  
Region: The residential area of the beneficiary within the US (Northeast, Southeast, Southwest, Northwest).  
Charges: The target variable representing the actual medical costs billed by the insurance company.  


Technical Implementation
The project follows a standard data science pipeline implemented in Python:  
Exploratory Data Analysis (EDA): Includes domain analysis to understand the business context and statistical analysis to find correlations between features.  
Data Visualization: Utilizing Seaborn and Matplotlib to generate insights, such as the distribution of BMI and the disparity in charges between smokers and non-smokers.  
Data Preprocessing: Converting categorical variables (like Sex, Smoker, and Region) into a numerical format suitable for machine learning algorithms.  
Statistical Profiling: Identifying key data trends, such as the fact that the dataset is nearly evenly split by gender (676 males) and that the majority of beneficiaries are non-smokers (1,064).  



Key Insights & Statistics
Cost Variance: The medical charges in the dataset range from a minimum of $1,121.87 to a maximum of $63,770.43, with a mean value of $13,270.42.  
Age Distribution: The average age of the individuals in the study is approximately 39 years.  
Health Status: The average BMI of 30.66 indicates that the average individual in this dataset falls within the "obese" category, which likely influences the insurance cost predictions.  


Tools & Libraries
Pandas: For data manipulation and structured analysis.  
NumPy: For numerical computations.  

Matplotlib & Seaborn: For creating comprehensive statistical graphics.  

Jupyter Notebook: Used as the primary development environment for documenting the workflow.
