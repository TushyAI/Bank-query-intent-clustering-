# Bank-query-intent-clustering-

Bank Query-Intent Clustering

An NLP-based unsupervised learning project for discovering hidden intent patterns in banking customer queries using BERT embeddings and clustering techniques.

📌 Project Overview

Banking platforms receive large volumes of customer queries covering intents such as transactions, account issues, card services, payments, and other banking-related requests. Manually categorizing these queries can be time-consuming.

This project applies NLP preprocessing, transformer-based embeddings, dimensionality reduction, and unsupervised clustering to group semantically similar banking queries and uncover underlying query intents.

🎯 Objectives
Preprocess and normalize 5K+ banking queries
Reduce morphological variations using lemmatization
Generate semantic representations using BERT embeddings
Identify query-intent clusters using K-Means and Hierarchical Clustering
Visualize high-dimensional embeddings using t-SNE and UMAP
Optimize clustering through hyperparameter tuning
Evaluate cluster quality using Silhouette Score and Davies–Bouldin Index
🔄 Methodology
1. Data Preprocessing
Cleaned and normalized raw banking queries
Applied standardization and lemmatization
Reduced morphological variations to improve semantic consistency
2. Text Embedding

Converted queries into dense semantic vectors using BERT embeddings, allowing semantically similar queries to be represented closely in the embedding space.

3. Dimensionality Reduction

Applied:

t-SNE for nonlinear visualization
UMAP for preserving local and global structure while reducing dimensionality
4. Clustering

Implemented and compared:

K-Means Clustering
Hierarchical Clustering

Hyperparameters were tuned to identify well-separated and internally cohesive clusters.

5. Evaluation

The clustering performance was evaluated using:

Metric	Score
Silhouette Score	0.73
Davies–Bouldin Index	0.56

The results indicate well-defined and relatively compact clusters of semantically related banking queries.

🛠️ Tech Stack

Python | NLP | BERT | Scikit-learn | Sentence Transformers | Pandas | NumPy | Matplotlib | Seaborn | t-SNE | UMAP | K-Means | Hierarchical Clustering

📂 Project Structure
Bank-Query-Intent-Clustering/
│
├── data/
│   └── banking_queries.csv
│
├── notebooks/
│   └── bank_query_clustering.ipynb
│
├── README.md
└── requirements.txt
📊 Key Results
Processed 5K+ banking customer queries
Generated contextual BERT-based semantic embeddings
Compared K-Means and Hierarchical Clustering
Used t-SNE/UMAP to visualize query clusters
Achieved a Silhouette Score of 0.73
Achieved a Davies–Bouldin Index of 0.56
🚀 Future Improvements
Experiment with Sentence-BERT and other domain-specific transformer models
Automatically assign meaningful labels to discovered clusters
Compare additional clustering algorithms such as DBSCAN and HDBSCAN
Build an interactive dashboard for exploring query-intent clusters
Deploy the clustering pipeline as an API for real-time banking query analysis
