# Data Science Workflow Report

## Introduction

This project demonstrates a complete data science workflow on the Titanic dataset.

## Dataset

Titanic passenger dataset.

## Data Profiling

The dataset was explored using shape, columns, data types, summary statistics, and missing value analysis.

## Missing Value Treatment

Missing values in Age were replaced using the median.

Missing values in Embarked were replaced using the mode.

The Cabin column was removed because it contained too many missing values.

## Outlier Detection

Outliers were identified using box plots and removed using the Interquartile Range (IQR) method.

## Correlation Analysis

A correlation heatmap was created.

### Key Findings

- Passenger class and fare are negatively correlated.
- Fare has a slight positive relationship with survival.
- Age has only a weak relationship with survival.

## Conclusion

The dataset was successfully cleaned and analyzed, and a final cleaned dataset was exported.