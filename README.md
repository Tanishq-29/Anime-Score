# Anime Score Prediction

A machine learning project that explores and predicts anime scores using metadata such as genres, age ratings, and popularity.

## Project Overview

The objective of this project is to build a regression model that predicts an anime's score based on selected features from an AniList anime dataset.

The project covers data exploration, preprocessing, categorical encoding, model training, and evaluation.

## Dataset

- **Source:** [AniList Anime Dataset on Kaggle](https://www.kaggle.com/datasets/calebmwelsh/anilist-anime-dataset)
- **File used:** `anime.csv`
- **Target variable:** Score

The dataset contains anime metadata, from which the following features were selected:

| Feature | Description |
|---|---|
| Genres | Genres associated with an anime |
| Rating | Age/content rating |
| Popularity | Anime popularity rank |
| Score | Numerical anime score (target) |

## Methodology

### 1. Data Exploration
- Examined data types, missing values and duplicate records.
- Analysed distributions of numerical features.
- Explored relationships between anime scores, popularity and ratings.
- Investigated genre frequencies and average scores.

### 2. Data Preprocessing
- Removed records with unknown target scores and ratings.
- Converted scores into numerical values.
- Processed genre strings into individual genre labels.
- Used Multi-Hot Encoding for genres.
- Used One-Hot Encoding for ratings.
- Retained popularity as a numerical feature.

### 3. Model Training
- Algorithm: Linear Regression
- Training data: 85%
- Testing data: 15%

### 4. Model Evaluation

The model was evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² score.

| Metric | Result |
|---|---:|
| MAE | 0.4353 |
| MSE | 0.3449 |
| R² Score | 0.5934 |

A baseline model using the mean training score was also evaluated.

| Metric | Baseline | Linear Regression |
|---|---:|---:|
| MAE | 0.7272 | 0.4353 |
| R² Score | -0.0006 | 0.5934 |

The Linear Regression model achieved lower prediction error and explained approximately 59.34% of the variation in anime scores on the test set.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Project Structure

```
Anime-Review/
│
├── anime_recommendation_dataset/
│   |── README.md
|   └── anime.csv
│
├── Anime_Review_Project.ipynb
│
├── README.md
└── requirements.txt
```

## Limitations and Future Improvements

- Linear Regression may not capture complex non-linear relationships.
- Popularity is a post-release feature, so this model is not intended for pre-release score prediction.
- Experiment with Decision Tree and Random Forest regression models.
- Compare different models and evaluate their performance.
- Investigate feature importance and prediction errors.

## Note

This is an introductory machine learning project developed to understand the end-to-end regression workflow, from data exploration and preprocessing to model evaluation.