# Workspace Rental Price Tier Prediction

A machine learning project developed as part of the **Machine Learning Practice (MLP)** course under the IIT Madras BS in Data Science and Applications programme.

## Project Overview

The objective of this project is to predict workspace rental price tiers using structured datasets and supervised machine learning techniques.

The task involves a four-class classification problem, with `price_tier` as the target variable.

## Project Highlights

- Exploratory Data Analysis (EDA) and data quality assessment.
- Data preprocessing and feature engineering.
- Feature selection and model experimentation.
- Implementation and evaluation of multiple classification algorithms.
- Model comparison using Macro F1-score.
- Kaggle competition submissions across four milestones.

## Technologies & Libraries

- Python
- Pandas and NumPy
- Scikit-learn
- CatBoost
- XGBoost
- LightGBM
- Random Forest

## Model Experiments and Evaluation

The project explored multiple classification algorithms and feature-engineering approaches, evaluated using Macro F1-score on a validation dataset.

| Model | Validation Macro F1 |
|---|---:|
| Logistic Regression | 0.323179 |
| Random Forest | 0.507615 |
| CatBoost | 0.736317 |
| LightGBM | 0.726340 |
| Feature-engineered CatBoost | 0.732901 |
| Hyperparameter-tuned CatBoost | 0.694606 |

### Validation Model Comparison

The following chart compares the validation Macro F1 scores of the three baseline models.

![Model Comparison](results/model_comparison.png)

### Key Findings
- CatBoost achieved the highest validation Macro F1-score of 0.736317 among the evaluated experiments.
- LightGBM achieved a validation Macro F1-score of 0.726340.
- Feature-engineered CatBoost achieved 0.732901.
- Hyperparameter tuning did not improve upon the original CatBoost validation performance.

### Competition Result

**Final Kaggle leaderboard Macro F1-score: 0.70021**

The leaderboard score and validation scores represent different evaluation datasets and should be interpreted separately.

The project involved iterative experimentation and model evaluation across four milestones.

## Project Structure

- `workspace_rental_price_prediction.ipynb` – Main project notebook.
- `requirements.txt` – Python dependencies.
- `results/` – Selected visualisations and analysis outputs.

## Author

**Arpit Mishra**

B.Sc. Statistics, The Maharaja Sayajirao University of Baroda

IIT Madras – BS in Data Science and Applications

[LinkedIn](https://www.linkedin.com/in/arpitkmishra)
