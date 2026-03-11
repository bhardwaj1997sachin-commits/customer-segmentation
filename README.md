# Customer Segmentation Using Unsupervised Learning
### Grouping 2,215 customers into behavioural clusters using K-Means and PCA

---

## Business Problem
A retail company wants to understand its customer base better — 
so it can send the right offer to the right customer instead of 
generic mass marketing.

**Why this matters:** Targeted marketing generates 5-8x more 
revenue than generic campaigns.

---

## Dataset
- **Source:** [Kaggle — Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
- **Size:** 2,215 customers | 8 behavioural features
- **Features used:** Income, Age, Total Spent, Total Purchases, 
  Children, Tenure, Recency, Web Visits

---

## Approach
1. **EDA** — Explored income, spending, age distributions
2. **Feature Engineering** — Created Total Spent, Total Purchases, Age, Tenure
3. **Scaling** — StandardScaler to normalise all features
4. **Elbow Method + Silhouette Score** — Found optimal k=4
5. **K-Means Clustering** — Grouped customers into 4 segments
6. **PCA** — Reduced to 2D for visualization

---

## Customer Segments Found

| Segment | Customers | Avg Income | Avg Spend | Strategy |
|---|---|---|---|---|
| **Champion** | 528 | $77,687 | $1,331 | VIP loyalty program |
| **Loyal** | 555 | $59,630 | $892 | Upsell premium products |
| **At Risk** | 547 | $43,975 | $155 | Re-engagement campaigns |
| **Budget** | 585 | $28,965 | $104 | Flash sales and deals |

---

## Key Charts

### Customer Overview
![EDA Overview](outputs/01_eda_overview.png)

### Elbow Method
![Elbow Method](outputs/02_elbow_method.png)

### PCA Cluster Visualization
![PCA Clusters](outputs/03_pca_clusters.png)

### Segment Profiles
![Segment Profiles](outputs/04_segment_profiles.png)

---

## How to Run
```bash
git clone https://github.com/YOUR_USERNAME/customer-segmentation
cd customer-segmentation
pip install -r requirements.txt
jupyter notebook notebooks/customer_segmentation.ipynb
```

---

## Tools Used
| Tool | Purpose |
|---|---|
| Python | Core programming |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | K-Means, PCA, Scaling |
| Matplotlib & Seaborn | Visualization |
| K-Means | Clustering algorithm |
| PCA | Dimensionality reduction |

---

## Project Structure
```
customer_segmentation/
├── data/
│   └── marketing_campaign.csv
├── notebooks/
│   └── customer_segmentation.ipynb
├── outputs/
│   ├── 01_eda_overview.png
│   ├── 02_elbow_method.png
│   ├── 03_pca_clusters.png
│   ├── 04_segment_profiles.png
│   ├── kmeans_model.pkl
│   └── segmented_customers.csv
├── README.md
└── requirements.txt
```

---

*Built by Sachin Bhardwaj | Data Analyst*  
*[LinkedIn](https://www.linkedin.com/in/sachinbhardwaj-392323189)*  
*[GitHub](https://github.com/bhardwaj1997sachin-commits)*


