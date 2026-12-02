**By Kaitlin Tu**

## Introduction
Food.com is an online platform for users to discover, share, and review online recipes. There are a wide variety of recipes that range from simple to complex dishes. The datasets used in this analysis come from Food.com and contain information about the recipes including user interactions, preparation times, ingredient counts, and ratings.

When picking a recipe, most users first consider the amount of preparation time it would take above all. This also takes into account how many ingredients would be required for a specific recipe because this helps us understand the relationship between preparation time and the amount of ingredients needed. This relationship can help us explore whether more time-consuming recipes and ingredient-heavy recipes are generally better received by users. 

For this project, we will analyze a dataset of recipes and user reviews from Food.com. The dataset contains key features about the recipes such as preparation times, ingredients, cooking instructions, nutritional information, and user ratings. By analyzing all these aspects, we can determine how different recipe characteristics can relate to overall user satisfaction.

## Central Question

**What is the relationship between the number of ingredients, preparation time, and average recipe ratings?**

This question is relevant to home cooks and food bloggers who want to understand want makes a recipe more appealing to users. Many people have limited time and resources when preparing meals, making the balance between quality and convenience a priority when choosing a recipe. By analyzing the number of ingredients, preparation time, and average ratings, I hope to discover whether more complex recipes tend to receive higher ratings or whether simpler recipes are rated just as highly.

## Dataset Overview

The datasets used in this project are from Food.com and contain information about recipes and user interactions. The recipes dataset contains information about individual recipes and the interactions dataset contains user reviews and ratings with each recipe.

The recipe-level dataset used in this analysis contains **83,782** rows and **21** columns, where each row represents an individual recipe.

| Column | Description |
| --- | --- |
| `id` | Unique identifier for each recipe. |
| `name` | Name of the recipe. |
| `minutes` | Time required to prepare the recipe in minutes. |
| `n_ingredients` | Number of ingredients required. |
| `n_steps` | Number of steps required to complete the recipe. |
| `average_rating` | Average user rating for each recipe. |
| `time_category` | Category assigned to a recipe based on its preparation time. |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning
The data cleaning process involved several key steps:

1. **Merging the datasets:** Performed a left merge between recipes and interactions datasets using their corresponding recipe IDs to preserve all recipes in the original dataset.

2. **Handling zero ratings:** Replaced any ratings of 0 with NaN because these values are missing rather than actual user ratings.

3. **Calculating average ratings:** Calculated the average rating for each recipe and stored it in a column called `average_rating`.

4. **Creating a recipe-level dataset:** Combined average ratings with the original recipe information so each row is an individual recipe.

5. **Handling invalid values:** Replace nonpositive values in `minutes` and `n_ingredients` columns with NaN because these values do not represent realistic recipe characteristics.

6. **Categorizing preparation times:** Created a new column called 'time_category' to group recipes based on their preparation time.

7. **Extracting nutritional information:** Separated the `nutrition` column into seven different columns representing calories, total fat, sugar, sodium, protein, saturated fat, and carbohydrates.

After completing these steps, our resulting dataset contains 
**83,782 rows and 21 columns**.

Below is a sample of the cleaned dataset. For readability purposes, I removed columns containing lengthy text and lists have been excluded from the displayed table. These columns are not relevant to the central question where I chose to primarily focus on preparation time, number of ingredients, and average recipe ratings. The displayed dataset contains **16** columns out of the reported **21**.

<style>
.scroll-table {
    width: 100%;
    overflow-x: auto;
}

.scroll-table table {
    width: max-content;
    white-space: nowrap;
}

.scroll-table th,
.scroll-table td {
    vertical-align: top;
    padding: 8px 12px;
}
</style>

<div class="scroll-table" markdown="1">

| name                                 |     id |   minutes |   contributor_id | submitted   |   n_steps |   n_ingredients |   average_rating | time_category   |   calories |   total_fat |   sugar |   sodium |   protein |   saturated_fat |   carbohydrates |
|:-------------------------------------|-------:|----------:|-----------------:|:------------|----------:|----------------:|-----------------:|:----------------|-----------:|------------:|--------:|---------:|----------:|----------------:|----------------:|
| 1 brownies in the world    best ever | 333281 |        40 |           985201 | 2008-10-27  |        10 |               9 |                4 | 30-60 min       |      138.4 |          10 |      50 |        3 |         3 |              19 |               6 |
| 1 in canada chocolate chip cookies   | 453467 |        45 |          1848091 | 2011-04-11  |        12 |              11 |                5 | 30-60 min       |      595.1 |          46 |     211 |       22 |        13 |              51 |              26 |
| 412 broccoli casserole               | 306168 |        40 |            50969 | 2008-05-30  |         6 |               9 |                5 | 30-60 min       |      194.8 |          20 |       6 |       32 |        22 |              36 |               3 |
| millionaire pound cake               | 286009 |       120 |           461724 | 2008-02-12  |         7 |               7 |                5 | 60-120 min      |      878.3 |          63 |     326 |       13 |        20 |             123 |              39 |
| 2000 meatloaf                        | 475785 |        90 |          2202916 | 2012-03-06  |        17 |              13 |                5 | 60-120 min      |      267   |          30 |      12 |       12 |        29 |              48 |               2 |

</div>

### Univariate Analysis

<iframe
    src="assets/ingredients_distribution.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

Based on the histogram examining the number of ingredients required for recipes in the dataset, I noticed that the distribution is unimodal and right-skewed. This indicates that most recipes require between 4-14 ingredients, however, the most common range of ingredients is 8-9 with approximately 17,000 recipes. As the number of ingredients increases, the frequency of the recipes gradually decrease. Overall, this distribution suggests that most recipes on Food.com require a moderate number of ingredients and recipes with a high number of ingredients required are less common. 

### Bivariate Analysis

<iframe
    src="assets/ingredients_vs_rating.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

The scatterplot illustrates the relationship between the number of ingredients required for a recipe and its average rating. The color intensity also represents the number of recipes that share the same ingredient count and average rating with a darker shade of purple indicating higher frequencies. 

Recipes with approximately 5-15 ingredients are more concentrated around ratings of 4-5. As the number of ingredients increases beyond 20, the frequency of recipes notably decrease. 

Overall, there does not appear to be a strong linear relationship between the number of ingredients and average recipe ratings. Recipes with both fewer or more ingredients are both capable of receiving high ratings.

<iframe
    src="assets/time_vs_rating.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

From the box plot, all four preparation time categories have a median rating of approximately 5. Recipes requiring 0-30 minutes and 60-120 minutes appear to have slightly smaller interquartile ranges, indicating more consistent ratings within the middle 50% of their distributions. All four categories also contain lower-rated outliers, with some recipes receiving average ratings as low as 1. Overall, all four preparation times show similar distributions which does not indicate that longer preparation times lead to higher average ratings.

### Interesting Aggregates

The following grouped table summarizes the number of recipes,
mean rating, and mean number of ingredients across different
preparation time categories.

<div style="overflow-x: auto;" markdown="1">

| time_category   |   number_of_recipes |   mean_rating |   mean_ingredients |
|:----------------|--------------------:|--------------:|-------------------:|
| 0-30 min        |               37311 |         4.645 |              7.807 |
| 30-60 min       |               25416 |         4.607 |             10.091 |
| 60-120 min      |               12328 |         4.627 |             10.973 |
| 120+ min        |                8726 |         4.594 |             10.194 |

</div>

The preparation-time categories include 83,781 recipes, one fewer than the total dataset. This is because one recipe has a missing preparation-time value after cleaning and therefore cannot be assigned to a time category.

The table shows that recipes with longer preparation times generally require more ingredients, however, despite the increase in ingredients, the mean ratings remain relatively consistent across all four categories.  Recipes requiring 0–30 minutes have the highest mean rating of 4.645, while recipes requiring 120+ minutes have the lowest mean rating of 4.594. This suggests that spending more time and using more ingredients does not necessarily result in higher recipe ratings.

## Assessment of Missingness

### NMAR Analysis

The `average_rating` column could potentially be NMAR (Not Missing At Random). Users who have negative experiences with a recipe might be less likely to leave a rating. If the likelihood of a rating being missing depends on the unobserved rating itself, the missingness would be NMAR.

However, we cannot confirm that the data are NMAR based on the observed dataset alone. Additional information about whether users prepared a recipe, their reviewing habits, and their reasons for not submitting ratings could help explain the missingness. If these observed variables sufficiently explained the missingness, it might instead be considered MAR (Missing At Random).

### Missingness Dependency

I conducted permutation tests to determine whether the missingness of `average_rating` depends on other columns.

**Test 1: Missingness vs. Ingredients**

**Null Hypothesis:** The missingness of `average_rating` does not depend on `n_ingredients`.


**Alternate Hypothesis:** The missingness of `average_rating` depends on `n_ingredients`.
**Test Statistic:** Absolute difference in means between recipes with missing ratings and recipes with non-missing ratings.

<iframe
    src="assets/ingredient_missingness.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

**Result:** After performing 1,000 permutations, I obtained a p-value of approximately **0.000999**. As shown in the histogram, the observed test statistic lies at the extreme right of the empirical distribution. Since the p-value is less than the significance level of 0.05, we **reject the null hypothesis**. 

This shows that there is evidence that the missingness of `average_rating` depends on the number of ingredients required for a recipe. It is possible that recipes that require different levels of effort may influence a user's willingness to prepare the recipe and leave a rating.

**Test 2: Missingness vs. Sodium**

**Null Hypothesis:** The missingness of `average_rating` does not depend on `sodium`.

**Alternate Hypothesis:** The missingness of `average_rating` depends on `sodium`.

**Test Statistic:** Absolute difference in means between recipes with missing ratings and recipes with non-missing ratings.

<iframe
    src="assets/sodium_missingness.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

**Result:** After performing 1,000 permutations, I obtained a p-value of approximately **0.8951**. The above histogram shows that the line lies towards the left of distribution. Our p-value is greater than the significance level of 0.05 which means that I **fail to reject the null hypothesis**. There is not enough evidence to suggest that missingness of 'average_rating' depends on 'sodium'.

## Hypothesis Testing
I conducted a permutation test to determine whether ingredient counts affect the average rating.

**Null Hypothesis (H<sub>0</sub>):** Recipes with more ingredients and recipes with fewer ingredients have the same mean average rating.

**Alternative Hypothesis (H<sub>1</sub>):** Recipes with more ingredients have a higher mean average rating than recipes with fewer ingredients.

**Test Statistic:** Difference in mean average recipe ratings

**Significance:** α = 0.05

<iframe
    src="assets/hypothesis_test.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

### Conclusion
After performing 1,000 permutations, I got an observed test statistic of **-0.0040** and a p-value of **0.8022**. Since our p-value is greater than our significance level of 0.05, we **fail to reject the null hypothesis**.

The histogram shows the difference in mean recipe ratings under the null hypothesis. The red line represents our observed test statistic which falls within the main portion of the distribution. 

These results indicate that there is **not enough evidence to conclude** that recipes requiring more ingredients receive higher average ratings. Increasing the number of ingredients does not necessarily lead to greater user satisfaction. Simpler recipes may receive the same ratings as more complex recipes.

## Framing a Prediction Problem

**Prediction Problem:** Given the characteristics of a Food.com
recipe, predict the average rating it will receive from users.

**Type:** Regression

**Target Variable:** `average_rating` (average user rating on a
scale of 1 to 5)

**Evaluation Metric:** Root Mean Squared Error (RMSE)

**Why RMSE?** RMSE measures the difference between predicted
and actual recipe ratings. I chose RMSE over Mean Absolute
Error (MAE) because it penalizes larger prediction errors more
heavily. Additionally, RMSE is measured in the same units as
our response variable, making the model's prediction errors
easier to interpret.

**Features Available at Time of Prediction** (all known before
a recipe receives user ratings):

- `n_ingredients`: Number of ingredients required
- `minutes`: Total preparation time
- `n_steps`: Number of cooking instructions
- `calories`: Calorie content
- `total_fat`: Total fat content (% daily value)
- `sugar`: Sugar content (% daily value)
- `sodium`: Sodium content (% daily value)
- `protein`: Protein content (% daily value)
- `saturated_fat`: Saturated fat content (% daily value)
- `carbohydrates`: Carbohydrate content (% daily value)

All of these characteristics are available when a recipe is
published, before users submit their ratings. Therefore, using
these features allows us to make predictions.

## Baseline Model

### Model Description
The baseline model uses a **Linear Regression Model** to predict the average rating of a recipe based on its number of ingredients and preparation time.

**Features (2 total):** 
- `n_ingredients` (quantitative): Number of ingredients 
  required for a recipe.
- `minutes` (quantitative): Total preparation time of a 
  recipe in minutes.

**Feature Encoding:**
Both features are quantitative. I used `SimpleImputer` with a median strategy to handle any potential missing values in our predictive features.

The preprocessing and Linear Regression model were implemented 
together in a single `sklearn` Pipeline.

**Training and Testing:**
I split the dataset into 80% training data and 20% testing data using a random state of 42. The model was trained on the training set and was measured based on the testing set to test its ability to generalize to unseen recipes. 

### Performance

| Metric   |   Training Set |   Test Set |   Mean-Only Benchmark |
|:---------|---------------:|-----------:|----------------------:|
| MAE      |         0.4663 |     0.4652 |                0.4651 |
| RMSE     |         0.642  |     0.6359 |                0.6359 |

### Assessment
The baseline Linear Regression model achieves a test RMSE of 0.6359 and a test MAE of 0.4652. The training and testing errors are relatively similar. 

When comparing the baseline model to the naive benchmark that predicts the mean rating of the training dataset for every recipe, there is nearly identical performance. Both models achieve an RMSE of 0.6359 when rounded to four decimal places, while the benchmark achieves a slightly lower MAE of 0.4651.

In other words, the baseline model is not considered good because it does not meaningfully outperform the naive benchmark.

## Final Model
### Features Added

For the final model, we expanded our original feature set to include additional information about recipe complexity, preparation time, and nutritional characteristics.

Our baseline model used two quantitative features: `n_ingredients` and `minutes`.

Our final model uses **12 quantitative features,** including two engineered features.

**Original Features:**
- `n_ingredients`: Number of ingredients
- `minutes`: Total recipe preparation and cooking time
- `n_steps`: Number of preparation steps
- `calories`: Calorie content
- `total_fat`: Total fat content
- `sugar`: Sugar content
- `sodium`: Sodium content
- `protein`: Protein content
- `saturated_fat`: Saturated Fat content
- `carbohydrates`: Carbohydrate content

**Engineered Features:**
- `log_minutes`: A logarithmic transformation of preparation time using np.log1p(minutes)
- `steps_per_ingredient`: Number of preparation steps divided by the number of ingredients.

### Why These Features May Improve Performance
We engineered two new features to capture additional characteristics of recipe complexity.

**Log Preparation Time:** Some recipes have unusually long preparation times so applying a logarithmic transformation compresses the range of extreme values, potentially helping the model identify relationships across different preparation times. 

**Steps per Ingredient:** This feature measures preparation complexity relative to ingredient count. Two recipes may require the same number of ingredients but have very different numbers of preparation steps, which could affect user satisfaction.

### Model Algorithm and Hyperparameter Tuning
For the final model, I decided to use the **Random Forest Regressor**. Random Forest can capture nonlinear relationships and interactions between features that Linear Regression may not identify.

I used **GridSearchCV** with three-fold cross-validation to tune the following parameters:

| Hyperparameter | Values Tested | Best Value |
|---|---|---|
| `n_estimators` | 50, 100 | 100 |
| `max_depth` | 5, 10, 15 | 10 |
| `min_samples_leaf` | 10, 30 | 30 |

The best cross-validation RMSE was 0.6404.

### Performance Comparison

| Model | Test MAE | Test RMSE |
|---|---:|---:|
| Baseline (Linear Regression) | 0.4652 | 0.6359 |
| Final (Random Forest) | **0.4627** | **0.6345** |
| **Improvement** | **0.0025** | **0.0014** |

### Training vs. Testing Performance

| Metric | Training Set | Test Set |
|---|---:|---:|
| MAE | 0.4533 | 0.4627 |
| RMSE | 0.6271 | 0.6345 |

The training and testing errors are relatively similar, suggesting that our final model does not exhibit severe overfitting.

### Interpreting the Results
The final Random Forest model achieved a test MAE of **0.4627** and RMSE of **0.6345**, compared to the baseline model's MAE of 0.4652 and RMSE of 0.6359.

This represents a **0.22% improvement in RMSE**.

The final model shows a small improvement over the baseline model. The additional features and Random Forest algorithm may help capture relationships that were not represented by the original Linear Regression model.

However, the small improvement suggests that recipe ratings may be influenced by other factors that are not directly represented in our dataset.

### Conclusion
The final model successfully improved upon the baseline by incorporating additional nutritional information, engineered features, and hyperparameter tuning.

While the improvement in predictive accuracy was modest, the results demonstrate that more complex models can capture additional patterns in recipe characteristics. However, predicting subjective user ratings remains challenging.

## Fairness Analysis
We want to determine whether our Final Random Forest model performs differently for recipes with fewer ingredients compared to recipes with more ingredients.

We will divide recipes into two groups based on the median number of ingredients in the training data:

### Groups
- **Group X:** Recipes with more than the median number of ingredients
- **Group Y:** Recipes with the median number of ingredients or fewer

### Evaluation Metric
Root Mean Squared Error (RMSE) will be used to evaluate our model's performance for each group. RMSE measures prediction error and penalizes large errors more heavily. A lower RMSE indicates better model performance.

### Hypotheses
**Null Hypothesis (H<sub>0</sub>):** Our model performs equally well for recipes with more ingredients and recipes with fewer ingredients. Any observed difference in RMSE is due to random chance.

**Alternative Hypothesis (H<sub>1</sub>):** Our model performs worse for recipes with more ingredients than for recipes with fewer ingredients, resulting in higher RMSE.

### Test Statistic
The difference in RMSE between two groups:

**RMSE (More Ingredients) - RMSE (Fewer Ingredients)**

A positive difference indicates that the model produces larger prediction errors for recipes with more ingredients.

I also performed a one-sided permutation test with **1,000 permutations** and used a significance level of **0.05**.

### Results

<iframe
    src="assets/fairness_analysis.html"
    width="100%"
    height="500"
    frameborder="0"
></iframe>

| Ingredient Group | RMSE |
|---|---:|
| Fewer Ingredients | 0.64 |
| More Ingredients | 0.62 |

| Test Statistic | Value |
|---|---:|
| Observed RMSE Difference | -0.0197 |
| P-value | 0.9011 |
| Significance Level | 0.05 |
| Decision | Fail to Reject H₀ |

The observed test statistic was approximately -0.0197, indicating that the model had a slightly lower RMSE for recipes with more ingredients.

However, the permutation test produced a p-value of approximately 0.9011, which is greater than our significance level of 0.05 so we therefore, fail to reject the null hypothesis. 

There is not evidence to conclude that our model performs worse for recipes with more ingredients compared to recipes with fewer ingredients.

### Conclusion
Although our model had slightly different prediction errors between the two groups, our one-sided permutation test did not find statistically significant evidence that the model performs worse for recipes with more ingredients.

This result does not prove that our model performs equally well for both groups. It only indicates that we did not find sufficient evidence of worse performance for Group X under our chosen test.