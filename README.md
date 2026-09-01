# project-17

# Disney Movies Data Analysis and Machine Learning Project

## Project Overview

This project analyzes a Disney movies dataset using exploratory data analysis, supervised machine learning, and unsupervised learning.

The project investigates five research questions covering commercial success, box office performance, critic-audience agreement, streaming engagement, and movie archetypes. Multiple machine learning models are compared using cross-validation, and the best-performing models are evaluated on separate test sets.

---

## Dataset

The dataset contains 1,000 Disney-related movies with financial, production, rating, popularity, streaming, and movie-characteristic variables.

Examples of variables include:

- Movie type and genre
- Budget and marketing cost
- Box office revenue and ROI
- IMDb, Rotten Tomatoes, Metacritic, and audience scores
- Awards
- Global and search popularity
- Social media mentions
- Streaming platform and streaming hours
- Merchandise sales
- Cultural impact and rewatchability

The dataset is used for educational machine learning analysis. Results should therefore be interpreted as patterns within this dataset rather than causal conclusions about the real-world movie industry.

---

## Research Questions

### RQ1 — Can Pre-Release Information Predict Commercial Success?

This question uses multiclass classification to predict a movie's commercial success category using information that could reasonably be available before its commercial outcome is known.

Models compared:

- Logistic Regression
- Random Forest
- Extra Trees
- Gradient Boosting


---

### RQ2 — Does Larger Investment Necessarily Lead to Higher Box Office Revenue?

This question examines whether financial investment predicts box office revenue and whether adding movie characteristics improves prediction.

Models compared:

- Linear Regression
- Ridge Regression
- Random Forest
- Extra Trees
- Gradient Boosting


---

### RQ3 — Do Critics and Audiences Agree?

This question examines critic-audience agreement using correlation analysis, score differences, and regression modeling.

---

### RQ4 — Does Theatrical Success Translate into Streaming Engagement?

This question examines whether theatrical performance is associated with later streaming engagement.

Models compared:

- Linear Regression
- Ridge Regression
- Random Forest
- Extra Trees
- Gradient Boosting


---

### RQ5 — Are There Movie Archetypes Beyond Existing Success Labels?

K-Means clustering is used to identify strategic and performance profiles without using `success_category` or `profit_category` as clustering features.

Both the Elbow Method and Silhouette Score were examined.

---

## Machine Learning Methods

The project uses:

- Exploratory Data Analysis
- Correlation Analysis
- Logistic Regression
- Linear Regression
- Ridge Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- K-Means Clustering
- Elbow Method
- Silhouette Analysis
- Principal Component Analysis (PCA)
- Permutation Feature Importance
- Cross-Validation
- Train/Test Evaluation

---

## Model Evaluation

Classification models are primarily compared using:

- Weighted F1 Score
- Accuracy
- Precision
- Recall
- Confusion Matrix

Regression models are compared using:

- R²
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Cross-validation mean performance is used to compare candidate models, while cross-validation standard deviation is used to evaluate performance stability across folds.

Clustering is evaluated using:

- Inertia / WCSS
- Elbow Method
- Silhouette Score
- Cluster Profiles
- PCA Visualization


---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter
- Quarto

---
