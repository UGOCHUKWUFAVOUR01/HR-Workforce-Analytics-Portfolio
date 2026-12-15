# 03 – Data Cleaning and Preparation

## Overview

This stage involved reviewing and preparing the original HR dataset to improve data quality, consistency and accuracy before analysis.

The cleaning process was carried out using Microsoft Excel.

## Data Cleaning Activities

### 1. Duplicate Identification and Removal
- Checked Employee_ID for duplicate records.
- Identified five duplicate employee records.
- Removed the duplicate records to maintain unique employee entries.

### 2. Text Cleaning
- Used the TRIM function to remove unwanted leading and trailing spaces.
- Standardised text entries, including gender values.

### 3. Date Formatting
- Reviewed the Date_of_Birth column.
- Used Text to Columns to correct date interpretation.
- Applied consistent date formatting.

### 4. Missing Values
- Identified missing values across relevant fields.
- Used Find and Replace to handle selected missing entries.
- Replaced missing salary values using the dataset's calculated median value of 660,000.
- Used the median value of 3 to handle missing performance ratings.

### 5. Data Preparation
- Created additional fields to support analysis, including age, tenure and age-group classifications.
- Prepared experience and tenure categories for workforce segmentation.
- Reviewed the cleaned fields for consistency.

## Cleaning Outcome

- Original records: 6,000
- Duplicate records removed: 5
- Final employee records: 5,995

The resulting dataset was used as the foundation for the project's PivotTables, KPI calculations and interactive dashboards.

## Evidence

Screenshots documenting the original data, cleaning activities and final cleaned dataset will be included in this section.
