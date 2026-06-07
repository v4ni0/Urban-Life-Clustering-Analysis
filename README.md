# Urban Life Clustering Analysis

This project performs a clustering analysis on the "lifestyle in different towns" dataset to identify distinct urban life clusters. The analysis involves data preprocessing, exploratory data analysis (EDA), feature engineering, and application of various clustering algorithms to uncover patterns in the data.

## Project Structure

```
.
├── DATA/
│   └── lifestyle_in_different_towns.csv
├── EDA/
├── images/
├── Model Reports/
├── data_audit.py
├── urban_life.ipynb
└── README.md
```

- **DATA/**: Contains the raw dataset.
- **EDA/**: Intended for storing exploratory data analysis artifacts, like the data audit report.
- **images/**: Contains saved plots and visualizations.
- **Model Reports/**: Contains reports generated for each clustering model.
- **data_audit.py**: A script to generate a data audit report from a pandas DataFrame.
- **urban_life.ipynb**: The main Jupyter notebook containing the entire analysis, from data loading to modeling and conclusion.
- **README.md**: This file.

## Analysis Overview

The analysis in `urban_life.ipynb` follows these steps:

1.  **Data Loading and Initial Exploration**: The dataset is loaded, and an initial assessment of data types and structure is performed.
2.  **Exploratory Data Analysis (EDA)**:
    - A data audit is created using the `DataAudit` class.
    - Visualizations such as pair plots, t-SNE, Truncated SVD, and correlation heatmaps are generated to understand the data distribution and relationships between features.
3.  **Data Preprocessing and Feature Engineering**:
    - Categorical features (like 'country') are one-hot encoded.
    - Numerical features are scaled using `StandardScaler` and `MinMaxScaler`.
    - Dimensionality reduction techniques like PCA and NMF are applied.
4.  **Determining the Optimal Number of Clusters**:
    - The elbow method (using KMeans inertia) and dendrograms (hierarchical clustering) are used to estimate the optimal number of clusters.
5.  **Clustering Models**:
    - Several clustering algorithms are implemented and evaluated:
        - KMeans
        - DBSCAN
        - HDBSCAN
        - Agglomerative Clustering
    - The performance of these models is evaluated using the silhouette score.
6.  **Results and Conclusion**:
    - The analysis concludes that KMeans with 6 clusters on the t-SNE-transformed and normalized data provides the best separation and clustering.
    - An "urban life index" is proposed based on the average happiness score of each cluster.
7.  **Final Pipeline**: A scikit-learn pipeline is created to encapsulate the entire workflow from preprocessing to clustering.

## Usage

To run this analysis, you will need Python and the libraries listed in `urban_life.ipynb`. You can execute the cells in the notebook sequentially to reproduce the results.

1.  Ensure you have Jupyter Notebook or JupyterLab installed.
2.  Install the required Python packages:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```
3.  Open and run the `urban_life.ipynb` notebook.

## Key Findings

The analysis suggests that the urban population in the dataset can be grouped into 6 distinct lifestyle clusters. The best model for this task was found to be KMeans applied to data that has been normalized and then transformed using t-SNE. The clusters are then ordered based on the average happiness score to create a simple "urban life index".
