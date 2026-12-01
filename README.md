<div align="center">
  <h1>🛍️ E-Commerce Customer Segmentation (DBSCAN)</h1>
  <p>An unsupervised Machine Learning clustering model built with <b>Scikit-Learn</b> using <b>DBSCAN (Density-Based Spatial Clustering of Applications with Noise)</b> to segment e-commerce customers based on purchasing behavior and identify outliers.</p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Algorithm-DBSCAN-8B5CF6?style=for-the-badge" />
</div>

---

## 🎯 Problem Statement

An e-commerce marketing team wants to target customers more effectively by grouping them based on their purchasing behavior. Traditional centroid-based clustering methods struggle with irregular shapes and outliers, so **DBSCAN** is used to discover density-based customer segments and automatically isolate noise points.

---

## ⚙️ How It Works

1. **Synthetic Data Generation:** Generates 100 2D customer behavior data points (`Feature-1`, `Feature-2`) using `np.random.seed(42)`.
2. **Feature Scaling:** Standardizes features using `StandardScaler` so distance calculations (`eps`) remain consistent across dimensions.
3. **DBSCAN Clustering:** Applies `DBSCAN(eps=0.3, min_samples=5)` to group dense regions into clusters and label sparse outliers as `-1` (noise).
4. **Visualization & Analysis:** Plots a color-coded scatter plot using `matplotlib` and prints the total number of clusters along with the size of each cluster (`value_counts()`).
5. **New Data Point Check:** Scales a sample input (`[0.6, 0.7]`) and evaluates its cluster assignment.

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** `numpy`, `pandas`, `matplotlib`, `scikit-learn` (`DBSCAN`, `StandardScaler`)

---

## 🚀 Installation & Usage

```bash
git clone [https://github.com/KiafAhmadKhan/segments-Based-on-there-purchasing-behaiviour.git](https://github.com/KiafAhmadKhan/segments-Based-on-there-purchasing-behaiviour.git)
cd segments-Based-on-there-purchasing-behaiviour
pip install numpy pandas matplotlib scikit-learn
python main.py

(Replace main.py with your actual .py filename.)

👨‍💻 Author
Kaif Ahmad Khan
