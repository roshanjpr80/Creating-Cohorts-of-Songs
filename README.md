# Spotify Song Cohort & Popularity Prediction

## Overview

This project focuses on analyzing Spotify song data to:

- Group similar songs into cohorts using clustering techniques
- Predict song popularity using machine learning models

It combines **Exploratory Data Analysis (EDA)**, **Feature Engineering**, **Clustering**, and **Regression Modeling** to build a complete ML pipeline for music analytics.

## Dataset

- Spotify Rolling Stones dataset (via Spotify API)
- Contains audio features and metadata such as:
  - energy, danceability, tempo, valence, loudness
  - album, track details, release information

## Project Workflow

### 1. Data Analysis

- Data inspection
- Handling missing values and duplicates
- Correlation analysis
- Visualization of feature distributions

### 2. Feature Engineering

- Duration conversion (ms → seconds/minutes)
- Mood and energy-based interaction features
- Song age calculation
- Album-level statistics
- Tempo categorization

### 3. Clustering (Song Cohorts)

- Feature scaling using StandardScaler
- Dimensionality reduction using PCA
- Optimal cluster selection (Elbow + Silhouette method)
- K-Means clustering
- Agglomerative clustering
- Cluster interpretation

### 4. Machine Learning (Popularity Prediction)

- Models used:
  - Random Forest Regressor
  - Extra Trees Regressor
  - Gradient Boosting Regressor
  - XGBoost Regressor (Best Model)

- Evaluation metrics:
  - MAE
  - RMSE
  - R² Score

## Features Used

### Audio Features

- acousticness
- danceability
- energy
- instrumentalness
- liveness
- loudness
- speechiness
- tempo
- valence
- duration

### Engineered Features

- energy_danceability
- mood_score
- live_score
- acoustic_energy_ratio
- song_age
- album_song_count
- tempo_category_encoded

## Results

- Best Model: **XGBoost Regressor**
- Strong clustering performance using PCA + KMeans
- Clear segmentation of songs into meaningful cohorts
- Feature importance analysis reveals key music attributes affecting popularity
