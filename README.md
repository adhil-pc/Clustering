# Unsupervised Learning & Clustering Algorithms

A collection of Jupyter Notebooks, datasets, sample images, and study notes exploring core **Clustering Algorithms** in Unsupervised Machine Learning, including **K-Means**, **Hierarchical Clustering**, **DBSCAN**, and practical applications like **Image Compression**.

---

## 📂 Repository Structure

### 1️⃣ Notebooks & Implementations

| File | Description |
| :--- | :--- |
| **`k-mean.ipynb`** | Implementation of K-Means clustering, including the Elbow Method and Silhouette Score for optimal cluster selection. |
| **`Hierarchical.ipynb`** | Agglomerative/Divisive Hierarchical clustering with dendrogram visualization and linkage criteria analysis. |
| **`DBSCAN.ipynb`** | Density-Based Spatial Clustering of Applications with Noise (`DBSCAN`) for discovering arbitrary-shaped clusters and handling outliers. |
| **`image_compression.ipynb`** | Practical application of K-Means clustering to reduce image color palettes and compress images. |
| **`model.ipynb`** | Core clustering workflow covering data preprocessing, scaling, model training, and cluster evaluation. |

### 2️⃣ Datasets & Sample Media

| File | Description |
| :--- | :--- |
| **`Mall_Customers.csv`** | Customer segmentation dataset (Age, Annual Income, Spending Score) used for clustering analysis. |
| **`heirarchy.csv`** | Dataset tailored for demonstrating hierarchical clustering and dendrogram generation. |
| **`student_cluster.csv`** | Student performance/behavior dataset used for grouping and pattern discovery. |
| **`LMP.jpg`**, **`Luffy.jpg`**, **`yo.jpg`** | Sample images used for testing color quantization and compression in `image_compression.ipynb`. |

### 3️⃣ Reference Materials

| File | Description |
| :--- | :--- |
| **`Clustering.pdf`** | Comprehensive theory notes covering distance metrics, centroid-based, hierarchical, and density-based clustering algorithms. |

---

## 🛠️ Technologies & Libraries Used

* **Language:** Python 3.x
* **Environment:** Jupyter Notebook
* **Core Libraries:**
  * `pandas` & `numpy` (Data manipulation and numerical operations)
  * `scikit-learn` (KMeans, AgglomerativeClustering, DBSCAN, StandardScaler, evaluation metrics)
  * `scipy` (Hierarchical clustering linkage and dendrograms)
  * `matplotlib` & `seaborn` (Cluster scatter plots and dendrogram visualizations)
  * `Pillow` / `OpenCV` (Image loading and array manipulation for image compression)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com<your-repo-name>.git](https://github.com/adhil-pc/Clustering)
cd Clustering
```

### 2. Set Up Virtual Environment & Install Dependencies
```bash
python -m venv venv
# Activate on Windows (PowerShell):
.\venv\Scripts\Activate.ps1

pip install pandas numpy scikit-learn scipy matplotlib seaborn pillow jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```
Open any `.ipynb` file from the directory to explore the implementations, visualizations, and results.

---

## 📊 Key Concepts Covered

* **Centroid-Based Clustering:** Partitioning data into $k$ clusters using Euclidean distance and inertia minimization (`K-Means`).
* **Connectivity-Based Clustering:** Building nested cluster hierarchies and interpreting dendrograms (`Hierarchical`).
* **Density-Based Clustering:** Identifying dense regions and isolating noise points without pre-specifying cluster counts (`DBSCAN`).
* **Real-World Application:** Reducing RGB color spaces via K-Means for lossy image compression.
