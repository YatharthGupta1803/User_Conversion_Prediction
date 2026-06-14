The Logistic Regression model achieved 87.26% training accuracy. Since the competition test labels were hidden, performance on the private test set could not be directly evaluated.

Initial release of a machine learning pipeline for predicting user conversions using demographic and behavioral features.

Highlights
Data preprocessing and cleaning
Context-aware missing value imputation
Feature engineering for user behavior patterns
One-hot encoding and feature scaling
Logistic Regression classifier
Class imbalance handling
Prediction generation for unseen test data

1. Executive Summary
   The primary objective of this project is to predict user conversion (Converted) using a machine learning model. The dataset contains demographic data (Age, Income, City Tier) and behavioral metrics (Time on Site, Pages Viewed, Traffic Source). A Logistic Regression model was successfully trained to predict the likelihood of a user converting, resulting in a finalized submission file for the public test dataset.

2. Data Preprocessing & Cleaning
   To ensure the model receives high-quality data, several preprocessing steps were executed:

Targeted Imputation: Missing values in the Time_On_Site column were logically filled. Instead of using a simple mean, the average time spent per page across the dataset was calculated and multiplied by the specific user's Pages_Viewed.

Median Imputation: Any remaining missing numerical values were filled using the median values from the training dataset.

Categorical Encoding: One-hot encoding (get_dummies) was applied to convert categorical variables (like Device_Type and Traffic_Source) into a machine-readable numerical format.

Feature Scaling: Standard scaling (StandardScaler) was applied to normalize the feature distributions, ensuring that variables with larger scales (like Income) do not disproportionately dominate the model.

3. Feature Engineering
   To improve the model's predictive power, several new, highly contextual features were created from the raw data:

Deal_Hunt: A binary feature (0 or 1) designed to capture bargain-hunting behavior. It flags users who have a history of previous purchases AND have seen a discount.

Purchasing_Power: Created by multiplying a user's Income by their City_Tier. This helps the model understand the relative disposable income of a customer based on their location's cost of living.

Campaign_Success_Rate: Instead of treating Campaign_Code as an arbitrary categorical ID, it was transformed into a numerical feature representing the historical conversion rate (mean conversion) of that specific campaign.

4. Model Architecture & Training

Algorithm: Logistic Regression.

Handling Imbalance: The class_weight='balanced' parameter was utilized, indicating an awareness that actual "conversions" likely make up a smaller minority of the overall website traffic. This ensures the model pays equal attention to both the converted and non-converted classes.

Optimization: The max_iter was set to 1000 to ensure the optimization algorithm had sufficient iterations to converge on a solution.

Testing Alignment: The public and private test sets were carefully reindexed to match the exact column structure of the training set before making predictions.

5. Outputs

The model successfully generated predictions for the unseen public_test.csv data.

The final output was formatted and exported as my_first_submission.csv containing the User_ID and the predicted Converted status.

## Key Insights

The trained Logistic Regression model revealed several strong indicators of user conversion:

| Feature               | Impact                                                 |
| --------------------- | ------------------------------------------------------ |
| Campaign_Success_Rate | Strongest positive predictor                           |
| Pages_Viewed          | Higher engagement increases conversion probability     |
| Discount_Seen         | Promotional offers significantly influence conversions |
| Products_Viewed       | Product exploration correlates with purchase intent    |
| Previous_Purchases    | Existing customers are more likely to convert          |

### Training Performance

- Model: Logistic Regression
- Training Accuracy: **87.26%**
- Class Weighting: Balanced
- Feature Scaling: StandardScaler

Most Influential Features
Feature Coefficient Interpretation
Campaign_Success_Rate +3.18 Strongest predictor of conversion
Pages_Viewed +0.54 More engagement increases conversion likelihood
Discount_Seen +0.54 Users exposed to discounts are more likely to convert
Products_Viewed +0.29 Browsing more products correlates with conversion
Previous_Purchases +0.24 Returning customers tend to convert more
Deal_Hunt -0.25 Bargain-hunting behavior alone may not always result in conversion
