Customer Sales Data Cleaning
This repository contains a Python-based data cleaning and preprocessing pipeline for raw customer sales records. 
As a Business Analytics project, it focuses on transforming inconsistent, incomplete, and noisy data into a structured format ready for exploratory data analysis (EDA) and machine learning tasks.
Overview
The primary script (Jupyter Notebook) processes a raw dataset to handle missing values, standardize text inputs, remove duplicates, and correct data types.
Files in this Repository
messy_customer_sales_data.csv: 
The raw, uncleaned dataset containing customer information, purchase details, and feedback.  
data_cleaning.ipynb (or your notebook name): The Jupyter Notebook containing the end-to-end data cleaning workflow.  
Dependencies
To run the notebook, you will need the following Python libraries installed:
pandas  
numpy  
re (built-in)  
Data Processing Workflow
The notebook performs the following data wrangling steps:
Initial Cleanup: Loads messy_customer_sales_data.csv and removes all exact duplicate rows.  
Text Formatting: Strips leading and trailing whitespace from all string/text-based columns.  
Handling Missing Identifiers: Drops any records that are missing a Customer_ID to ensure data integrity.  
Categorical Imputation: Fills missing values in the City, Country, and Gender columns with the label "Unknown".  
Numerical Imputation:
Initially fills missing Purchase_Amount values with 0.  
Fills missing Feedback_Score values with the dataset's median score.  
Age Standardization: Strips non-numeric characters (e.g., "years") from the Age column, converts the data to numeric formats, and replaces both missing values and extreme outliers (ages below 18 or above 100) with the median age.  
Gender Standardization: Uses regular expressions to consolidate inconsistent gender entries (e.g., "m", "M", "MALE", "male", "f", "FEMALE", "feMale") into standard "Male" and "Female" categories.  
Location Standardization:Formats standard Indian city names (Kolkata, Hyderabad, Delhi, Chennai, Mumbai, Bangalore) with proper capitalization.  
Standardizes various country representations (e.g., "InDia", "india", "IND") strictly to "India".  
Date Handling: Converts Signup_Date and Last_Purchase_Date to standard Pandas datetime objects, and uses forward-filling (ffill) to populate missing Last_Purchase_Date values.  
Type Conversion: Converts the Phone_Number column to a string data type to prevent unintended mathematical operations on the identifiers.  
Usage
Clone this repository to your local machine.Ensure messy_customer_sales_data.csv is in the same directory as the Jupyter Notebook.Run all cells in the notebook to execute the cleaning pipeline.The final output is a clean pandas DataFrame (df3), which can be exported to a new CSV or connected directly to visualization tools like Power BI or Tableau.
Author: Birut Guchhait
