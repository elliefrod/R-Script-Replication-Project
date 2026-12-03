# **Marriage and Remarriage Patterns in the United States | R**

## **Project Overview**

This project was completed as part of a Human Development coding course at Brigham Young University in May 2024. The project involved replicating an existing research study examining marriage and remarriage patterns in the United States.

Using individual-level American Community Survey (ACS) microdata, I used R to explore relationships between marital history and demographic and socioeconomic characteristics. The project focused on the process of obtaining, cleaning, transforming, and statistically analyzing large-scale survey data.

## **Research Objectives**

The analysis explored how demographic and socioeconomic characteristics relate to marriage and remarriage patterns in the United States.

### Factors examined included:

Age

Sex

Race and ethnicity

Educational attainment

Personal income

Citizenship and nativity

Disability status

An additional objective was to examine the likelihood of having been married multiple times based on these individual characteristics.

### Data Source

American Community Survey (ACS) individual-level microdata, accessed through IPUMS USA.

The original R script references a Stata dataset named multi_marriage (3).dta. The exact original extract and its documentation have not yet been recovered.

The project documentation identifies the following survey and demographic variables:

Marital history and marital status

Demographic characteristics

Educational attainment

Income

Disability indicators

Household and individual survey weights

### Tools and Technologies

R — Data processing and statistical analysis

haven — Importing Stata datasets

dplyr — Data manipulation and variable recoding

miceadds — Clustered regression modeling

IPUMS USA / American Community Survey — Microdata source

## **Methodology**

1. Data Import and Exploration

Imported individual-level survey data from a Stata .dta file.

Examined the dataset structure and variable distributions.

Identified relevant demographic and socioeconomic variables.

2. Sample Selection

Restricted the sample to individuals aged 21 and older.

Prepared the sample for analysis of marital history.

3. Data Cleaning and Transformation

Recoded marital history into analytical categories.

Created binary indicator variables for demographic characteristics.

Grouped race and ethnicity into categories.

Categorized age into six groups.

Recoded citizenship and nativity.

Created disability indicators using multiple survey variables.

Grouped personal income into income brackets.

Categorized educational attainment.

4. Statistical Analysis

Performed regression analysis to investigate relationships between demographic and socioeconomic factors and marital history.

Statistical methods included:

Linear regression using lm().

Clustered logistic regression using glm.cluster().

Exponentiation of regression coefficients to calculate odds ratios.

Review of regression summaries and coefficient tables.

5. Results and Interpretation

Generated regression output and odds ratios to examine associations between demographic and socioeconomic characteristics and the likelihood of multiple marriages.

Skills Demonstrated

R programming

Data acquisition and importation

Data cleaning and preprocessing

Variable transformation and recoding

Dummy variable creation

## **Exploratory data analysis**

Linear regression

Logistic regression

Clustered statistical modeling

Odds ratio calculations

Survey microdata analysis

Research replication

## **Project Files**

replication.R — Original R script containing the data cleaning, variable transformation, and statistical modeling process.

multi_marriage (3).dta — Original Stata dataset referenced in the script; not currently recovered. It was through 2023 ACS survey from IPUMS.

Project Context

This project provided practical experience applying statistical programming to human development research. It demonstrated how raw population survey data can be transformed into meaningful analytical variables and used to investigate relationships between demographic and socioeconomic characteristics.
