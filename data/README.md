# Dataset Information

## About the Dataset

This project uses the **Anime Recommendation Database 2020**, published by Hernan4444 on Kaggle.

- **Dataset:** Anime Recommendation Database 2020
- **Source:** [Kaggle - Anime Recommendation Database 2020](https://www.kaggle.com/datasets/hernan4444/anime-recommendation-database-2020)
- **Dataset file used:** `anime.csv`

The original dataset contains anime-related information, including titles, genres, ratings, popularity, scores, and other attributes.

Only `anime.csv` was used in this project. It was loaded into a Pandas DataFrame and subsequently explored, cleaned, and processed for regression modelling.

## Download Instructions (Google Colab)

The dataset was obtained using the Kaggle API through the Kaggle command-line interface (CLI).

### 1. Install the Kaggle CLI

Run the following command in a Google Colab cell:

```python
!pip install --upgrade kaggle
```

You can verify the installation using:

```python
!kaggle --version
```

### 2. Authenticate using your Kaggle API token

- Log in to your Kaggle account.
- Open your account settings and generate an API token.
- Copy the generated token.

Use the following code in Google Colab:

```python
import os
from getpass import getpass

os.environ["KAGGLE_API_TOKEN"] = getpass("Enter Kaggle API token: ")
```

This stores the token in an environment variable for the current Colab runtime without displaying it directly in the notebook output.

### 3. Download the dataset

Execute the following command:

```python
!kaggle datasets download -d hernan4444/anime-recommendation-database-2020
```

This downloads the dataset as a ZIP archive.

### 4. Extract the dataset

Extract the downloaded ZIP archive using Python's `zipfile` module.

```python
import zipfile

with zipfile.ZipFile(
    "anime-recommendation-database-2020.zip", "r"
) as zip_ref:
    zip_ref.extractall("anime_recommendation_dataset")
```

### 5. Load the required CSV file

Locate `anime.csv` in the extracted dataset and load it using Pandas:

```python
import pandas as pd

anime_list = pd.read_csv("anime_recommendation_dataset/anime.csv")
```

The dataset is now ready for exploration and preprocessing.

## Important Notes

- The complete Kaggle dataset is not included in this GitHub repository.
- Only `anime.csv` was used for this project.
- The Kaggle API token is required to download the dataset and should never be uploaded to GitHub.
- Kaggle API authentication and dataset download were performed in Google Colab. The authentication environment variable is temporary and does not persist across separate Colab runtimes.