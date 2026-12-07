# Retail RFM Clustering with PCA

Customer segmentation project using the [Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail). The analysis cleans transaction data, builds RFM (Recency, Frequency, Monetary) customer features, applies PCA for dimensionality reduction, and compares K-Means and hierarchical clustering.

## Project Overview

The notebook follows this workflow:

1. Load and clean the Online Retail transaction data.
2. Remove canceled transactions and records without a `CustomerID`.
3. Create RFM features for each customer.
4. Standardize features and apply PCA.
5. Determine the optimal number of K-Means clusters using the elbow and silhouette methods.
6. Compare K-Means with Ward-linkage agglomerative clustering.
7. Profile and visualize the resulting customer segments.

## Repository Structure

- `Dimensionality Reduction and Clustering_Capstone.ipynb` — complete data analysis and clustering workflow.
- `README.md` — project documentation.

The notebook may generate CSV data files and image visualizations during execution, including cleaned transactions, RFM features, PCA coordinates, and cluster plots.

## Dataset

The source dataset contains transaction records with fields such as:

- `InvoiceNo`
- `StockCode`
- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

Download `Online Retail.xlsx` from the UCI Machine Learning Repository and place it in the notebook's working directory.

## RFM Metrics

- **Recency:** Days since the customer's most recent purchase.
- **Frequency:** Number of unique invoices associated with the customer.
- **Monetary:** Total transaction value calculated from `Quantity × UnitPrice`.

A snapshot date is set to one day after the latest transaction date in the dataset.

## Methods

### Data preprocessing

- Remove canceled invoices and negative quantities.
- Remove transactions with missing `CustomerID` values.
- Convert invoice dates to datetime values.
- Remove duplicate records.

### Dimensionality reduction

- Standardize RFM features with `StandardScaler`.
- Apply PCA to the standardized features.
- Use the first two principal components for visualization. The notebook's PCA analysis reports approximately 55.5% and 30.2% variance explained by PC1 and PC2, respectively.

### Clustering

- Run K-Means for 2–10 clusters.
- Use inertia and silhouette scores to evaluate cluster counts.
- Fit a final four-cluster K-Means model on standardized RFM data.
- Fit Ward-linkage agglomerative clustering with four clusters.
- Compare cluster assignments using cross-tabulation, adjusted Rand index, and normalized mutual information.

## Results

The notebook found meaningful segments ranging from recent, frequent, high-value customers to less active or dormant customers. Its four-cluster K-Means profiles identify:

- A large majority active customer group.
- A high-Monetary, lower-activity segment.
- A very small group of high-frequency, high-spending customers.
- A small group of recent customers with comparatively high purchasing frequency and value.

K-Means and hierarchical clustering showed strong agreement, with an adjusted Rand index of approximately 0.83 and matching agreement of approximately 94% after cluster labels were aligned.

## Requirements

The notebook uses Python packages such as:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `scipy`
- `openpyxl`

Install them with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/altinarife/retail-rfm-clustering-pca.git
   cd retail-rfm-clustering-pca
   ```

2. Install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl
   ```

3. Place `Online Retail.xlsx` in the repository directory.

4. Open and run the notebook:

   ```bash
   jupyter notebook "Dimensionality Reduction and Clustering_Capstone.ipynb"
   ```

## License

No license is currently specified for this repository.
