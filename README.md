# Data Cleaning & Preprocessing Workshop

<p align="center">
  <img src="docs/images/title-slide.jpg" alt="Title slide: Introduction to Data Cleaning and Preprocessing using Python" width="800">
</p>

A hands-on workshop for learning how to turn a messy dataset into model-ready data with Python. It comes with a slide deck, a notebook and a practice dataset, so you can study it on your own.

| File | What it is |
|--|--|
| [Data Cleaning Workshop.pdf](<Data Cleaning Workshop.pdf>) | 23 slides with the theory |
| [Data_Cleaning_Workshop.ipynb](Data_Cleaning_Workshop.ipynb) | The code, step by step |
| [workshop.csv](workshop.csv) | The practice data: 1,020 rows, 13 columns |

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/solxire88/data-cleaning-workshop/blob/main/Data_Cleaning_Workshop.ipynb)

## What you will learn

- Spot common data quality problems: missing values, duplicates, noisy categories, outliers and imbalanced classes
- Explore a DataFrame with `head()`, `info()` and `describe()`
- Decide when to drop or impute missing values
- Scale numbers, encode categories and engineer new features
- Balance a target with SMOTE, then train and test an XGBoost model
- Load and augment image data with TensorFlow (Fashion MNIST)

The deck also introduces the exploration loop you will keep coming back to:

<p align="center">
  <img src="docs/images/eda-workflow.jpg" alt="EDA workflow: understand, summarize, analyze, then clean and preprocess" width="700">
</p>

## The cleaning pipeline

<p align="center">
  <img src="docs/images/pipeline.svg" alt="The twelve steps of the notebook, from loading the CSV to training the model" width="880">
</p>

| Step | Technique | Slides |
|--|--|--|
| Load and explore | `read_csv`, `head`, `info`, `describe` | 8-10 |
| Missing values | Drop or impute | 11-12 |
| Duplicates | `drop_duplicates` | 13 |
| Noise | Map messy spellings to clean values | 14 |
| Outliers | Box plot, interquartile range (IQR) | 15 |
| Scaling | Standardization (z-score) | 16 |
| Encoding | One-hot and ordinal | 17-18 |
| Feature engineering | Features from dates | 19 |
| Images | Loading and augmentation | 20-22 |

## What is wrong with the data

Try to find these problems yourself before reading the notebook.

**Missing values.** The notebook drops `promo_code`, fills `last_purchase_date`, and drops `phone_number` and `comments` together with the other personal or free-text columns.

<p align="center">
  <img src="docs/images/missing-values.svg" alt="Missing values: promo_code 69.0%, phone_number 34.6%, last_purchase_date 15.3%, comments 5.9%" width="880">
</p>

**Noisy categories.** Typos and inconsistent capitals turn 4 products into 19.

<p align="center">
  <img src="docs/images/product-spellings.svg" alt="The 19 spellings of product_pref grouped into laptop, smartphone, tablet and headphones" width="880">
</p>

**Imbalanced target.** After removing duplicates, only 104 of 1,000 customers are `Yes`.

<p align="center">
  <img src="docs/images/class-balance.svg" alt="Class counts: 896 No and 104 Yes before SMOTE, 896 each after" width="880">
</p>

## How to use it

Read the slides for a topic, then run the matching part of the notebook from top to bottom.

### Google Colab

1. Click the **Open in Colab** badge above.
2. Upload `workshop.csv` in the **Files** panel. Opening the notebook from GitHub does not copy the data with it.
3. Run the cells in order.

### On your computer

```bash
git clone https://github.com/solxire88/data-cleaning-workshop.git
cd data-cleaning-workshop
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter pandas numpy matplotlib scikit-learn imbalanced-learn xgboost
pip install tensorflow kagglehub # only for the image section
jupyter notebook Data_Cleaning_Workshop.ipynb
```

### Before the image section

The notebook downloads [Fashion MNIST (PNG)](https://www.kaggle.com/datasets/andhikawb/fashion-mnist-png) with `kagglehub`. The saved code has fixed paths that may not exist on your machine, so:

- Remove the `!sudo apt install tree` line and skip the `!tree` cell if you are not on Linux or Colab.
- Build the file lists from the `path` returned by the download:

```python
list_train_ds = tf.data.Dataset.list_files(f"{path}/train/*/*.png")
list_test_ds = tf.data.Dataset.list_files(f"{path}/test/*/*.png")
```

## Challenges to try

The notebook keeps each technique simple. Improving these points is a good exercise:

1. **Data leakage.** The scaler and SMOTE are applied before the train/test split, so the test score (0.916 in the saved run) is optimistic. Split first, then fit both on the training set only.
2. **Date imputation.** All 156 missing purchase dates are filled with the mode, a date that appears only 4 times in the data. Those rows also have a purchase amount of 0, which suggests they never bought. Try a "never purchased" indicator instead.
3. **Outliers.** `df_cleaned_from_outliers` is created but the later steps still use `df`. Use the filtered data and compare the results.
4. **Reproducibility.** The date features use `datetime.now()` and SMOTE has no `random_state`, so your numbers will differ from the saved ones. Fix both.

## The dataset

`workshop.csv` describes customer purchase behavior for an e-commerce business that sells electronics (smartphones, laptops, tablets, headphones). It is practice data, written as if it came from a real company.

The target is **`will_buy_next_month`**: whether the customer is expected to make a purchase in the next 30 days.

| Column | Type | Description |
|--|--|--|
| customer_id | string | Customer identifier (repeated only in duplicate rows) |
| name | string | Customer full name |
| email | string | Customer email address |
| signup_date | date | Date the customer joined the platform |
| last_purchase_date | date | Most recent purchase date (may be empty) |
| last_purchase_amount | float | Value of the last purchase in USD |
| country | categorical | `Algeria`, `France`, `Morocco`, `Tunisia`, `USA` |
| satisfaction_level | categorical | `Very Low`, `Low`, `Medium`, `High` |
| product_pref | categorical | Preferred product type (contains typos) |
| promo_code | string | Promo code used at last purchase (mostly empty) |
| phone_number | string | Customer phone number (mixed formats, may be empty) |
| comments | string | Free-form feedback (may be empty) |
| will_buy_next_month | `Yes` / `No` (target) | Whether the customer is expected to buy next month |

The CSV also has an unnamed first column holding the row index, which the notebook reads with `index_col=0`.

## License

Released under the [MIT License](LICENSE).
