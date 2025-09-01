🎬 Movie Rating Prediction

## 📌 Project Overview

This project focuses on **predicting movie ratings** for users based on synthetic data. The goal is to build a simple recommendation-style system that can estimate how a user might rate a movie they haven’t seen yet.

Instead of using a large real-world dataset, a **synthetic dataset** was generated containing:

* **User information** (user ID, age)
* **Movie information** (movie ID, genre)
* **Ratings** (1–5 scale)

The project demonstrates **data preprocessing, model training, and evaluation** using machine learning techniques.

---

## ⚙️ Steps Performed

### 1. Dataset Creation

* Generated synthetic data with `numpy` and `pandas`
* Features include:

  * `userId` (user identifier)
  * `movieId` (movie identifier)
  * `age` (age of the user)
  * `genre` (0 = Action, 1 = Comedy, 2 = Drama)
  * `rating` (target variable, 1–5 scale)

### 2. Data Preprocessing

* Selected features (`userId`, `movieId`, `age`, `genre`) as predictors.
* Split data into **training (75%)** and **testing (25%)** sets.

### 3. Model Training

* Used **Linear Regression** from `scikit-learn`.
* Trained on the synthetic dataset.

### 4. Model Evaluation

Metrics used:

* **RMSE (Root Mean Squared Error)**
* **MAE (Mean Absolute Error)**

These metrics measure how close the predicted ratings are to actual ratings.

### 5. Making Predictions

The model predicts ratings for new (unseen) user–movie pairs.
For example:

> Predicted rating for User 1 on Movie 15 ≈ **4.2**

---

## 📊 Results

* The model achieves reasonable performance on the synthetic dataset.
* Demonstrates how a **basic recommender system** can be built using regression.

---

## 🚀 Future Improvements

* Use **Collaborative Filtering (Matrix Factorization, SVD, ALS)** for more accurate recommendations.
* Incorporate **content-based features** (actors, directors, movie descriptions).
* Try **deep learning models** for better personalization.

---

## 🛠️ Tech Stack

* **Python**
* **Pandas, NumPy** – Data manipulation
* **Scikit-learn** – Model building & evaluation

