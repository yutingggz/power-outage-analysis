
# Major Power Outages Analysis in the United States

An analysis of power outage causes, durations, and regional patterns.

DSC 80 Final Project — UC San Diego

By Yunjia Xing and Yuting Zhu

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

Our analysis focuses on the causes and durations of major power outages in the United States. We also examine geographic, climate, and time-related variables to better understand outage patterns and predict how long outages may last.

The following variables are used throughout our project.

| Variable | Description |
|:---|:---|
| `CAUSE.CATEGORY` | The category of primary causes of power outage. This column includes information of whether the power outage is caused by severe-weather or equipment-failure. There are seven categories, and about half of the data is severe-weather while about 4% is equipment-failure. |
| `OUTAGE.DURATION` | The duration of the power outage in minutes. We use this to compare how long outages last across the two cause categories. Outage duration hours have a mean of around 44, median of 12, minimum of 0, and maximum of 1811. |
| `CLIMATE.REGION` | The climate region where an outage occurred. There are nine observed regions, with six missing values. We use this to examine geographic patterns. |
| `YEAR` | The year when an outage occurred. We use this to investigate whether missing outage durations are related to the year. |
| `MONTH` | The month when an outage occurred, from 1 to 12. We use this in our final model because outage patterns may change throughout the year. |
| `ANOMALY.LEVEL` | A numerical value describing temperature anomalies. We use this to investigate whether missing outage durations are related to climate conditions. |
| `CLIMATE.CATEGORY` | The climate condition associated with an outage, such as El Niño, La Niña, or normal conditions. We use this as an additional feature in our final prediction model. |
| `OUTAGE.START.DATE` | The date when an outage began. We combine it with `OUTAGE.START.TIME` during data cleaning. |
| `OUTAGE.START.TIME` | The time when an outage began. We combine it with `OUTAGE.START.DATE` to create a single timestamp. |
| `OUTAGE.RESTORATION.DATE` | The date when electricity was restored. We combine it with `OUTAGE.RESTORATION.TIME` during data cleaning. |
| `OUTAGE.RESTORATION.TIME` | The time when electricity was restored. We use it to create a restoration timestamp and check outage durations. |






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

### Univariate Analysis

#### Number of power outages by cause category

<iframe
  src="assets/plot1_unibar_category.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

All 1,534 observations have a recorded `CAUSE.CATEGORY`, so every outage is represented in the chart. The bar chart shows how common each cause are, which the most common cause of power outage is severe weather of 763 events, followed by intentional attacks with 418 observations. The remaining five categories have substantially fewer recorded outages, with equipment failure accounting for only 60 observations.

#### Distribution of power outage duration

<iframe
  src="assets/plot2_unihist_duration.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The histogram shows a strongly right-skewed distribution of outage duration, with most recorded outages concentrated at relatively short durations and a small amount of outages last much longer. The mean duration is about 43.76 hours, much higher than the median of about 11.68 hours, because of a few extremly long outages.

#### Climate-region distribution

<iframe
  src="assets/plot3_unibar_region.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The dataset contains outages from 9 observed climate regions and 6 outages with an unrecorded region. It shows that the power outages are distributed unevenly across the climate regions. The Northeast has the highest number of recorded outages (350), followed by the South (229) and West (217), while the least one West North Central has only 17 observations. 

### Bivariate Analysis

#### Log-transformed duration by cause

<iframe
  src="assets/plot4_bibox_log.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The box plot compares severe-weather and equipment-failure outage durations using a log transformation, `ln(1 + duration in hours)`, which compresses extreme values and makes the central portions of the distributions easier to compare. Severe-weather outages have a higher median duration (41 hours) than equipment-failure outages (3.68 hours), although this difference does not mean that every severe-weather outage lasts longer.

#### Median outage duration by climate region

<iframe
  src="assets/plot5_bibar_region_duration.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The bar chart shows substantial differences in median outage duration across climate regions. East North Central has the highest median duration at 3,120 minutes (52 hours), while West North Central has the lowest at only 59.5 minutes.


### Interesting Aggregates

Since our research question and hypothesis test focus on severe weather and equipment failure, we emphasize these two cause categories in the aggregate summaries.

#### Outage Summary by Cause Category

<iframe src="assets/agg_table1.html"
        width="100%"
        height="400"
        frameborder="0"></iframe>

We grouped records by `CAUSE.CATEGORY`, distinguishing the number of recorded outages from the number with nonmissing durations. The mean and median are calculated using available durations only. 

From the table, we can see that severe weather accounts for 763 recorded outages, with 744 valid duration records, while equipment failure accounts for 60 outages, with 55 valid duration records. The mean duration of severe-weather outages is 64.73 hours, compared with 30.28 hours for equipment-failure outages. Their median durations also differ substantially: 41 hours for severe weather and 3.68 hours for equipment failure. This descriptive comparison provides context for our permutation test in the hypothesis testing, which examines whether severe-weather outages have a greater mean duration than equipment-failure outages. The table also illustrates that outage frequency and duration do not necessarily follow the same pattern: intentional attacks are the second most frequent cause (418 outages), but have a median duration of only 0.93 hours.

#### Outage Counts by Climate Region and Cause Category

<iframe src="assets/agg_table2.html"
        width="100%"
        height="400"
        frameborder="0"></iframe>

We also created a region-by-cause pivot table that counts records in each combination. This helps show that the types of outages recorded vary across regions. Missing climate regions are explicitly counted instead of silently excluded.

The pivot table provides geographic context for the comparison between severe weather and equipment failure. Severe-weather outages are more numerous than equipment-failure outages in every climate region with recorded region information. They are particularly frequent in the Northeast (176), Central (135), Southeast (118), South (113), and East North Central (104). In comparison, equipment-failure outages are less common across all regions, with the highest count in the West (21), followed by the South (10). This geographic distribution helps describe where these two types of outages are recorded, while our Step 4 hypothesis test focuses specifically on differences in their durations. However, these values are raw counts rather than rates, so they should not be interpreted as evidence that certain regions have a higher risk of experiencing either type of outage.





## Assessment of Missingness

### NMAR Analysis

`OUTAGE.DURATION` could be **NMAR (Not Missing At Random)** if outages that last particularly long are more likely to have incomplete duration records, so the chance that duration is absent depends on the unobserved duration itself. Another explanation is that some outages may still be ongoing when the dataset is compiled, making their final durations unavailable. This is a plausible explanation based on the data collection process, rather than mechanisms we can establish from the observed records alone.

Additional information—such as whether an outage was still ongoing when the dataset was compiled, the availability of restoration records, and the utility's reporting practices—could help explain missing durations. If these observed details fully explained missingness, a MAR (Missing At Random) explanation could be more appropriate.

### Missingness Dependency

`OUTAGE.DURATION` is missing for **58 of 1,534** outages. We used **two-sided permutation tests** (10,000 shuffles, significance level **0.05**) to investigate whether missingness is associated with observed numerical variables. For each test, the statistic is the **absolute difference in the variable’s mean** between outages with missing and recorded durations.

#### Test A — `ANOMALY.LEVEL`

**Null Hypothesis:** The mean `anomaly level` is the same for outages with missing and recorded `OUTAGE.DURATION`.

**Alternative Hypothesis:** the means `anomaly level` differ between outages with missing and recorded `OUTAGE.DURATION`.

We excluded rows with missing anomaly values only from this test, leaving 1,525 observations with 49 outages with missing durations.

The mean anomaly level was **0.592** when duration was missing versus **-0.120** when it was recorded; the observed absolute mean difference was **0.712**, with permutation **p = 0.0001**. At α = 0.05, we reject the null hypothesis. This provide statistically significant evidence that the missingness of `OUTAGE.DURATION` is associated with `ANOMALY.LEVEL`.

<iframe
  src="assets/step3_1.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

<iframe
  src="assets/step3_2.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>


#### Test B — `YEAR`

**Null Hypothesis:** The mean `YEAR` is the same for outages with missing and recorded `OUTAGE.DURATION`.

**Alternative Hypothesis:** the means `YEAR` differ between outages with missing and recorded `OUTAGE.DURATION`.

All **1,534 records**, including **58** missing durations, were eligible for this test.

The mean year was **2009.879** for missing durations and **2010.129** for recorded durations, an absolute difference of **0.249 years**. The permutation test gave **p = 0.6401**, so we fail to reject the null at α = 0.05. This does **not** prove missingness is independent of year; our test did not detect a difference in mean year.

Taken together, the tests provide evidence of an association between duration missingness and the observed `ANOMALY.LEVEL`, but do not detect a statistically significant difference in mean `YEAR` between the two groups. These results do not identify the complete missing-data mechanism or prove whether the data are MAR, MCAR, or NMAR.






## Hypothesis Testing

**Research question:** Do major power outages attributed to severe weather have a greater mean duration than those attributed to equipment failure?

**Null hypothesis:** Severe-weather and equipment-failure outages have the same mean duration.

**Alternative hypothesis:** Severe-weather outages have a greater mean duration than equipment-failure outages. 

**Test statistic:** Difference in means. Specifically, the mean duration for severe weather minus mean duration for equipment failure, in hours.

**Significance level:** α = 0.05.

We used a **one-sided permutation test** with **10,000** random shuffles of the group labels. In each shuffle, outage durations remained fixed and the test statistic was recalculated. Rows missing duration were excluded from this analysis. We chose a permutation test because we are comparing the mean outage durations between two independent groups. By shuffling the group labels while keeping the observed durations fixed, we can evaluate whether the observed difference in means is larger than what would be expected under the null hypothesis.

Among outages with reported durations, severe-weather outages (n = 744) had mean **64.73 hours** and equipment-failure outages (n = 55) had mean **30.28 hours**. The observed difference was **34.45 hours**, with the severe-weather group having higher mean.

<iframe
  src="assets/step4.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The permutation-test p-value was 0.0002. At α = 0.05, we reject the null hypothesis and find statistically significant evidence that severe-weather outages have a greater mean duration than equipment-failure outages. Since these data are observational, this result indicates an association between recorded outage cause and mean duration, but it doesn't establish a causal relationship between severe weather and the duration of outages.






## Framing a Prediction Problem

### What We are Predicting

Our goal is to predict the duration (in hours) of a major U.S. outage after the incident has been detected and an initial cause category assigned, but before restoration. The response variable is `OUTAGE.DURATION` / 60, which will be named as `DURATION.HOURS`. We choose this variable because estimating the outage duration can help us anticipate the impacts of power outage when it happens.

This is a regression problem because we are predicting a numerical value: the duration of a power outage in hours.

### How to Evaluate Our Prediction

We choose `root mean squared error (RMSE)` as our primary metric, measured in hours.  We choose RMSE because it will penalize heavily, or enlarge large errors of estimates.

We also report `mean absolute error (MAE)` as a supplementary metric, because this distribution is highly right-skewed, so RMSE can be dominated by a handful of extreme events.

For both metrics, lower values represents better prediction performance.

### What is the Prediction Made

We have already assumed that the predictions are made after the incident has been detected and an initial cause category assigned, but before restoration.

Under the assumption, the following information is available at the time of prediction:

`CAUSE.CATEGORY`: the initially assigned category of the outage.

`CLIMATE.REGION`: the geographical climate region, which is a fixed regional attribute.

`MONTH` and `CLIMATE.CATEGORY`: the month and climate category when the outage begins. We assume that climate information was available when the outage began because NOAA regularly monitors El Niño and La Niña conditions.

By using these features, we will be able to predict the `OUTAGE.DURATION`.

We have excluded information that may not be available at prediction time, including restoration timestamps, the number of affected customers etc. We will also exclude the actual outage duration as a predictor, since it is out response variable.

We train and evaluate our models using outages with recorded durations, splitting the data into 75% training and 25% testing. This will help to ensure a fail comparison.

The results represent performance on similarly sampled historical events and do not necessarily guarantee accuracy for future outages.






## Baseline Model

### Baseline Model: Decision Tree Regressor

We choose a `Decision Tree Regressor` as our baseline model. We use two nominal categorical features: `CAUSE.CATEGORY` and `CLIMATE.REGION`, to predict `DURATION.HOURS`. Neither feature is quantitative or ordinal.

We apply `OneHotEncoder` to both variables using a `ColumnTransformer` within a `Pipeline` that includes `DecisionTreeRegressor`.

`OneHotEncoder` treats the missing values as a seperate category in the training data, and unseen categories in the test set are ignored. We do not impute climate regions because we don't know the region and we don't want it to be an incorrect value. Preprocessing and tree fitting happens only on the training data to prevent data leakage.

We set `max_depth=4` and `min_samples_split=10` to keep the baseline decision tree relatively simple and reduce overfitting. We evaluate the model on the test set using RMSE and MAE.

### Baseline Model Performance and Evaluation

Our Decision Tree Regressor has a Root Mean Squared Error (RMSE) of 118.53 hours and a Mean Absolute Error (MAE) of 42.38 hours on the test set.

The current model isn't very good because its prediction errors are relatively large. Our model has an MAE of 42.38, meaning that the predicted outage duration differs from the actual duration by around 42.38 hours on average in absolute terms. RMSE is even higher, suggesting that the model makes some especially large prediction errors, which may be related to the highly right-skewed distribution of outage durations as observed in the EDA process.

One possible explanation is that our model uses only two features, `CAUSE.CATEGORY` and `CLIMATE.REGION`. Even if these features are associated, they are not enough to make precise predictions. Other potentially important factors could be seasonal conditions and climate anomaly levels. We believe there is room for improvement through additional feature engineering, model selection, and hyperparameter tuning, which we will explore in our final model.





## Final Model

### Feature engineering

In order to improve our baseline model, we add four new features into the original predictors: `MONTH`,`CLIMATE.CATEGORY`, and two engineered features `WEEKEND` and `START.HOUR`. These additional features allow the model to account for seasonal patterns, climate category, and the time an outage starts. We use the same 75% training and 25% testing split, and the same RMSE and MAE evaluation metrics.

These six features provide different types of information:

**outage cause and location** from the baseline features `CAUSE.CATEGORY` and `CLIMATE.REGION`, **climate and seasonal conditions** from `MONTH` and `CLIMATE.CATEGORY` that account for seasonal patterns and climate conditions, and **temporal patterns** from the engineered features `WEEKEND` and `START.HOUR`.

For preprocessing, `WEEKEND` and `START.HOUR` are extracted from the cleaned `OUTAGE.START` created during data cleaning. `OneHotEncoder` encodes the three categorical columns `CAUSE.CATEGORY`, `CLIMATE.REGION`, and `CLIMATE.CATEGORY`. The three numeric features pass through unchanged. All modeled outages have nonmissing month, climate category, and start timestamps. Missing values in `CLIMATE.REGION` are handled by the encoder.

### Model and hyperparameter selection

We selected `RandomForestRegressor` with 100 trees as our final model. By performing hyperparameter tuning, we find a model that makes more accurate predictions.

We focused on two hyperparameters: `max_depth`, which controls the maximum depth of each decision tree, and `min_samples_split`, which determines the minimum number of samples required to split a tree node. By testing different values for these two parameters, we find a balance between model complexity and prediction accuracy.

We use four-fold cross-validation on the training data to compare different hyperparameter combinations and select the one with the lowest RMSE. The best model is then trained on the full training set and evaluated on the original test set, which is kept separate during model selection.

The best combination uses no maximum limit on tree depth and requires at least 20 samples to split a node. This combination achieved a cross-validation RMSE of approximately 80.70 hours.

### Final Model Performance

The baseline decision tree has an RMSE of **118.53 hours** and MAE of **42.38 hours**. In contrast, our newly tuned six-feature random forest has an RMSE of **111.86 hours** and MAE of **40.59 hours**.

The new model improves the test RMSE by **6.67 hours** and MAE by **1.79 hours**. 

Although the Random Forest model performs better than our baseline model, prediction errors are still relatively large, especially for unusually long outages. The additional features `WEEKEND` and `START.HOUR` provides more information than simply `MONTH`, and may capture differences in operational response conditions. However, the improvement is modest, suggesting that the outage duration may be affected by other factors.





## Fairness Analysis

### Fairness Question and Hypotheses

**Question:** Does our final model predict outage durations with different levels of accuracy for severe-weather outages compared to outages caused by other reasons?

We want to see whether the model makes different-sized prediction errors for these two groups.

- **Group X:** Outages caused by severe weather.
- **Group Y:** Outages caused by other reasons.
- **Metric:** RMSE, measured in hours. We use RMSE because our prediction task is a regression problem, and RMSE is used to measure the typical size of prediction errors while giving more weights to larger errors.
- **Null hypothesis:** The model's RMSE is the same for both groups, and any difference we observe is due to random chance.
- **Alternative hypothesis:** The model's RMSE is different between the two groups.
- **Test statistic:** The absolute difference between the two groups' RMSE values.
- **Significance level:** α = 0.05.

We use a two-sided permutation test with 10,000 repetitions. In each repetition, we shuffle the group labels and calculate the difference in RMSE between the two shuffled groups while keeping the group sizes fixed. We then compare these differences with the observed difference to calculate the p-value. We use the predictions from our final model on the test set, without retraining the model.

### Fairness Test Results

Our test set has 181 severe-weather outages and 188 outages caused by other reasons. The RMSE for severe-weather outages is **97.77 hours**, while the RMSE for other outages is **123.93 hours**. This means our model has a lower prediction error for severe-weather outages, with an absolute difference of about **26.16 hours**. 

After running 10,000 permutations, we get a **p-value of 1.0000**. Since the p-value is greater than our significance level of 0.05, we **fail to reject the null hypothesis**. We do not have enough statistical evidence to conclude that the model performs differently for the two groups. However, this does not mean the model is equally accurate for both groups, since the actual RMSE values are different, and a few unusually long outages may have a large effect on RMSE.

### Interpretation of the Permutation Test

The p-value of 1.0000 may seem unusual, especially because the two groups have different RMSE values. However, it's not calculated incorrectly within our permutation test results. All 10,000 shuffled differences were larger than the actual difference of 26.16 hours, which will result in a p-value of 1.0000.

One possible explanation is that outage durations vary substantially, with some outages lasting much longer than others. Since RMSE assign more weights on larger prediction errors, a few usually large errors can stronly affect the metric.

Here is a histogram showing the absolute differences of shuffled groups, and the red dashed line shows the actual difference. The red line is left of all the shuffled differences. 

<iframe
  src="assets/step8.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Overall, our test does not show a statistically significant difference in model performance between the two groups. However, failing to reject the null hypothesis does not mean that we can conclude that the model is completely fair.
