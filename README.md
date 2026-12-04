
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

The relationship between outage causes and durations helps us identify differences in outage patterns and gives insights into the potential impact of different causes on electricity restoration.

## Data Cleaning and Exploratory Data Analysis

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

## Baseline Model

## Final Model

## Fairness Analysis
