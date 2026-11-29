# netflix-tv-clustering-unsupervised-learning
"An unsupervised machine learning project to segment Netflix TV Shows into natural catalogue groups using K-Means and Ward Hierarchical Clustering for personalized content recommendations."
# Netflix-Style Intelligence Grouping: Clustering TV Shows Using Unsupervised Learning

An end-to-end unsupervised learning project designed to segment an unsorted catalog of over 2,400 TV shows into natural, structured content groups. This analysis simulates a catalogue optimization scenario for a major streaming platform, providing data-driven recommendations to help editorial teams curate home-screen content rows.

## 📋 Project Overview

This project addresses three primary business and technical objectives:
1. **Natural Segmentation**: Grouping TV shows using only metadata statistics (no manual genre tags, labels, or descriptions).
2. **Optimal Cluster Selection**: Selecting, defending, and profiling the optimal number of groups ($k=4$).
3. **Method Comparison**: Cross-tabulating and evaluating the stability, agreement, and boundaries of different clustering methodologies.

## 🛠️ Tech Stack & Methods
- **Environment**: Google Colab / Jupyter Notebook
- **Languages**: Python
- **Libraries**: `pandas`, `NumPy`, `scikit-learn`, `SciPy`, `Matplotlib`, `Seaborn`
- **Algorithms Used**:
  - **K-Means Clustering**: Built profile structures and verified optimal clusters using Elbow Inertia analysis.
  - **Hierarchical Clustering (Ward's Linkage)**: Generated a complete dendrogram over sampled titles to examine top-down linkages.
  - **Feature Scaling**: Applied `StandardScaler` to resolve feature magnitude biases (e.g., preventing `release_year` from skewing distances).

## 📊 Features Extracted & Used
Groups were built entirely using five numerical features:
* **`seasons`**: Number of seasons extracted from duration.
* **`release_year`**: Year the show was released.
* **`maturity`**: Mapped maturity level based on age ratings (categorized 0 to 3 from Kids to Adult content).
* **`n_genres`**: Cardinality of genres listed.
* **`n_countries`**: Number of production countries involved.

## 🔍 Cluster Profiles ($k=4$)
* **Group 0: Modern Adult Shows (Mainstream)**: Single-season adult-rated shows (high maturity score of 2.52, release year ~2017).
* **Group 1: Modern Kids & Family Shows**: Tailored for young audiences (59% kids content, very low maturity rating 0.48).
* **Group 2: Classic Multi-Season Shows**: Long-running nostalgic shows (average seasons = 6.34, release year ~2010).
* **Group 3: Multi-National Productions**: Co-produced globally (average countries = 3.47, high genre count).

## 📂 File Directory
* `netflix_titles.csv` - Raw Netflix dataset.
* `completed_tv_groups_project.ipynb` - Complete, fully executed Google Colab notebook containing all analytical steps, outputs, visualizations, and written conclusions.
