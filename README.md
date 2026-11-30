# 🎬 Netflix Movies Clustering (Unsupervised Machine Learning)

An end-to-end unsupervised machine learning project that segments Netflix movies into meaningful groups based on duration, maturity rating, movie age, and genre count—without any predefined labels.

## 📌 Project Overview
- **Algorithms Used:** K-Means Clustering & Hierarchical (Agglomerative) Clustering
- **Preprocessing:** Ordinal encoding for maturity ratings, feature extraction (`movie_age`, `duration_min`, `num_genres`), and Z-score normalization (`StandardScaler`).
- **Optimal K Selection:** Determined `K = 3` using the **Elbow Method** and **Dendrogram** visualization.

## 📊 Key Results & Clusters
Both K-Means and Hierarchical clustering achieved **100% agreement** in grouping the movies into three distinct segments:
1. **Cluster 0 (Family & Animated):** Medium-length movies (80–117 mins) with `G` / `PG` ratings (e.g., *Toy Story, Frozen, Finding Nemo*).
2. **Cluster 1 (Adult & Teen Dramas/Thrillers):** Long-duration films (148–209 mins) with `PG-13` / `R` / `TV-MA` ratings (e.g., *Inception, The Godfather, The Irishman*).
3. **Cluster 2 (Toddlers / Short Kids Content):** Short-duration shows/movies (60–65 mins) with `TV-Y` ratings (e.g., *Cocomelon, Peppa Pig Movie*).

## 📈 Cluster Visualization
![Netflix Movies Clusters](clusters_plot.png)

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, SciPy, Matplotlib, Seaborn
