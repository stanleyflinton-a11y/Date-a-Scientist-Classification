# Date a Scientist: Machine Learning Classification

## Project Overview

This project explores whether demographic and lifestyle characteristics from online dating profiles can be used to predict an individual's zodiac sign.

Using a dataset of approximately 60,000 OkCupid profiles, I performed exploratory data analysis, cleaned and prepared the data, and trained three supervised machine learning classification models:

- Random Forest
- Decision Tree
- K-Nearest Neighbours (KNN)

The objective was to compare the performance of these models and investigate whether the available features contained meaningful predictive information.

The models achieved relatively low classification accuracy, suggesting that the selected characteristics have limited predictive value for determining zodiac signs.

## Technologies Used

- **Python** – Data analysis and machine learning
- **Jupyter Notebook** – Development and documentation
- **pandas and NumPy** – Data manipulation and preparation
- **Matplotlib and Seaborn** – Data visualisation
- **scikit-learn** – Classification models, train-test splitting and model evaluation

## Dataset and Data Preparation

The dataset contains 59,946 OkCupid user profiles, with 31 original variables covering demographic information, lifestyle choices and personal preferences.

I began by examining the available variables, checking data types and missing values, and exploring distributions using Seaborn and Matplotlib.

To prepare the data for modelling, I:

- Selected a subset of demographic and lifestyle variables that could potentially be useful for predicting zodiac signs.
- Simplified the zodiac sign and religion categories by removing additional descriptive information.
- Removed records containing missing values in the selected columns.
- Converted categorical variables into numerical features using one-hot encoding.
- Split the prepared data into training (75%) and testing (25%) sets.

This produced a dataset suitable for training and evaluating classification models.

## Models and Results

I trained three classification models using scikit-learn and evaluated their performance on the test dataset using accuracy, precision, recall and F1-score.

| Model | Test Accuracy |
|---|---|
| Random Forest | 8% |
| K-Nearest Neighbours | 7% |
| Decision Tree | 6% |

Random Forest achieved the highest accuracy, although all three models performed poorly.

With 12 possible zodiac signs, random guessing would achieve approximately 8.3% accuracy on average if the classes were equally likely. The results therefore suggest that the selected demographic and lifestyle variables contain little useful information for predicting zodiac signs.

## Limitations and Future Improvements

Several limitations may have affected the results:

- Removing records with missing values reduced the amount of data available for training.
- The selected features may have little meaningful relationship with zodiac signs.
- The models were trained using their default hyperparameters, without further optimisation.

Future improvements could include experimenting with different feature selections, tuning model hyperparameters and comparing performance against a simple baseline classifier.

However, given the nature of the prediction target, substantial improvements may be unlikely without including information directly related to a person's date of birth.

## Conclusion

Although none of the models achieved useful predictive accuracy, the project provided practical experience in exploratory data analysis, data preprocessing, training classification models and evaluating their performance.

It also demonstrated the importance of assessing whether the available features contain meaningful predictive information before attempting to improve model performance.