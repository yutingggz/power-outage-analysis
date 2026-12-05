
# Understanding Major Power Outages in the United States

An analysis of power outage causes, durations, and regional patterns.

DSC 80 Final Project — UC San Diego

## Introduction

### Introduction to Dataset

Power outages can disrupt daily life, affect businesses, and impact essential services such as healthcare and transportation. Understanding the factors associated with power outages can help us better understand their impacts on communities, the challenges involved in restoring electricity to find solutions in dealing with power outages in the future.

The Power Outage dataset contains information about major power outage events in the continental United States from January 2000 to July 2016, and each row represents a single power outage event. The columns contain information about outage causes, durations, locations, climate conditions, and regional characteristics. There are a total of **1534 rows and 55 columns** in the dataset.

### Research Question

We are particularly interested in whether the causes of power outages are associated with how long electricity remains unavailable. Specifically, we investigate:

**How does outage duration differ between major power outages caused by severe weather and equipment failure?**

We chose this question because outage duration is an important measure of the impact of power outages on affected communities. Comparing severe weather outages with equipment failure outages can help us understand whether different causes (especially external and internal reasons) are associated with different outage durations and their potential impacts on affected communities.
We chose this dataset because we are interested in understanding how factors like weather and geographic characteristics may contribute to power outages. Understanding whether these two causes are associated with different outage durations is important because identifying patterns in restoration times gives insights on resource allocation and preparedness planning and decisions about backup electricity and essential services. The dataset can reveal meaningful associations and historical outage patterns. By comparing outage durations between severe weather and equipment failure, we want to determine whether there is a statistically significant difference between these two categories. 

### Key Variables

Our analysis focuses on the following two columns:

| Column | Description |
|:---|:---|
| `CAUSE.CATEGORY` | The category of primary causes of power outage. This column includes information of whether the power outage is caused by severe-weather or equipment-failure. There are seven categories, and about half of the data is severe-weather while about 4% is equipment-failure. |
| `OUTAGE.DURATION` | The duration of the power outage, measured in minutes. We use this column to compare how long outages last across the two cause categories. Outage duration hours have a mean of around 44, median of 12, minimum of 0, and maximum of 1811. |
| `CLIMATE.REGION` | 9 observed regions and 6 missing values. It's used as the cause–duration relationship could vary across regions |

The relationship between outage causes and durations helps us identify differences in outage patterns and gives insights into the potential impact of different causes on electricity restoration.

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

We imported the Excel workbook with the sixth row as its header, discarded the units row and the non-observation `variables` column, and used `OBS` as the observation identifier. This produced **1,534 outage observations** and **55 original data columns**, with `OBS` used as the observation index. The removed row and column contained metadata rather than actual outage events.

During import, pandas recognized default missing-value markers such as `NA` as `NaN`. We also checked the relevant cause, region, date, time, and duration columns for other possible literal placeholders (`?`, `-`, `--`, `NA`, `N/A`, and similar tokens) and found no additional markers. We retained missing values rather than dropping incomplete rows, which allows us to preserve observations that could be useful for other analyses.

We combined `OUTAGE.START.DATE` with `OUTAGE.START.TIME` into `OUTAGE.START`, and combined the two restoration fields into `OUTAGE.RESTORATION`; we then removed the four original date and time columns. We converted `OUTAGE.DURATION` to numeric and created an hours version for interpretation.

We also checked recorded durations against differences between the constructed timestamps. Among the records with all three values available, the few records with non-zero differences between the reported duration and the timestamp-derived duration has discrepancies of either +60 or -60 minutes. This is consistent with possible daylight-saving-time effects, but the data along do not establish the cause. Therefore, we retain the original recorded `OUTAGE.DURATION` for the following analyses.

`CLIMATE.REGION` is a nominal feature with **nine observed climate regions** and **six missing values**. We leave those missing values in the dataset; for plots and the region-by-cause table only, they appear under the explicit category “Missing.” 

The first few rows of the cleaned dataframe:
<iframe src="assets/cleaned_df_head.html"
        width="100%"
        height="400"
        frameborder="0"></iframe>

plot1
<iframe
  src="plots/univariate_bar.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

### What We are Predicting

Our goal is to predict the duration (in hours) of a major U.S. outage after the incident has been detected and an initial cause category assigned, but before restoration. The response variable is `OUTAGE.DURATION` / 60, which will be named as `DURATION.HOURS`. We choose this variable because estimating the outage duration can help us anticipate the impacts of power outage when it happens.

### How to Evaluate Our Prediction

We choose `root mean squared error (RMSE)` as our primary metric, measured in hours.  We choose RMSE because it will penalize heavily, or enlarge large errors of estimates.

We also report `mean absolute error (MAE)` as a supplementary metric, because this distribution is highly right-skewed, so RMSE can be dominated by a handful of extreme events.

For both metrics, lower values represents better prediction performance.

### What is the Prediction Made

We have already assumed that the predictions are made after the incident has been detected and an initial cause category assigned, but before restoration.

Under the assumption, the following information is available at the time of prediction:

`CAUSE.CATEGORY`: the initially assigned category of the outage.

`CLIMATE.REGION`: the geographical climate region, which is a fixed regional attribute.

`MONTH` and `YEAR`: the month and year when the outage begins.

By using these features, we will be able to predict the `OUTAGE.DURATION`.

We have excluded information that may not be available at prediction time, including restoration timestamps, the number of affected customers etc. We will also exclude the actual outage duration as a predictor, since it is out response variable.

We train and evaluate our models using outages with recorded durations, splitting the data into 75% training and 25% testing. This will help to ensure a fail comparison.

The results represent performance on similarly sampled historical events and do not necessarily guarantee accuracy for future outages.

## Baseline Model

## Final Model

## Fairness Analysis
