📘 CODTECH Machine Learning Internship
Task 4 – Recommendation System using Collaborative Filtering (SVD)
👤 Author: Saravanan
📚 Domain: Machine Learning
📝 Task: Build a Recommendation System using Collaborative Filtering
🛠️ Tools Used: Python, Surprise Library, Pandas, NumPy, Google Colab
📌 Objective

The objective of Task 4 is to build a Recommendation System that predicts user preferences and generates Top-N movie recommendations using Collaborative Filtering with Matrix Factorization (SVD).

This system analyzes user–item rating patterns and provides personalized suggestions.

📂 Dataset

Dataset: MovieLens 100K (Default)
 -100,000 user ratings
 -943 users
 -1,682 movies
 -Rating scale: 1–5
 -Automatically downloaded using the surprise library

You may also use a custom ratings.csv containing:

userId, itemId, rating
1, 10, 4
1, 20, 5
2, 10, 3
...

⚙️ Workflow Steps
1. Import required libraries
 -pandas
 -numpy
 -surprise (Dataset, Reader, SVD)
 -train_test_split
 -Evaluation metrics

2. Load dataset
Option A: Load MovieLens 100K automatically
Option B: Load custom ratings CSV

3. Build the recommendation model

Using SVD (Singular Value Decomposition):
•Learns latent user features
•Learns latent item features
•Predicts missing ratings

4. Train–Test Split
•80% training data
•20% testing data

5. Evaluate Rating Predictions
Metrics used:
•RMSE
•MAE

6. Generate Top-N Recommendations

For each user:
•Identify movies not yet rated
•Predict estimated ratings using SVD
•Rank and select Top-N highest scoring movies

7. Implement Ranking Evaluation Metrics

To measure recommendation quality:
•Precision@K
•Recall@K
•NDCG@K

8. Save Model (Optional)

The trained SVD model can be saved using:
•joblib.dump(model, "svd_model.joblib")

🛠️ Libraries Used

Surprise (SVD, evaluation, dataset handling)
•Pandas
•NumPy
•TQDM (progress bars)
•Joblib (model saving)

🧠 Model Used: SVD (Matrix Factorization)

Key Concepts
•Predicts ratings using user/item latent factors
•Good for sparse rating matrices
•Widely used in real-world recommender systems

Why SVD?
•Handles sparse data efficiently
•Captures user–item relationships
•Achieves high accuracy with low computational cost

📈 Model Evaluation

Your notebook includes:

📊 Rating Prediction Metrics
Metric	Meaning
RMSE	Measures difference between actual & predicted ratings
MAE	Measures absolute error
⭐ Top-N Recommendation Metrics
Metric	Purpose
Precision@K	How many recommended items were relevant
Recall@K	How many relevant items were retrieved
NDCG@K	Measures ranking quality

These metrics confirm how effectively the system recommends items.

📄 Notebook File

The full implementation is available in:

👉 task4_recommender_system.ipynb

This notebook contains:

Dataset loading

SVD training

RMSE & MAE computation

Top-N recommendation generation

Precision/Recall/NDCG evaluation

Example user recommendations