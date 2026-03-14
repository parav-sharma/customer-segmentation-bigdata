# 🛍️ Customer Segmentation with Big Data

## 📌 Project Overview
Big data customer segmentation pipeline processing 500,000+ retail transactions 
using PySpark and RFM analysis. Customers are grouped into 4 actionable segments 
using KMeans clustering.

## 📊 Interactive Dashboard
🔗 [View Live Tableau Dashboard](https://public.tableau.com/app/profile/parav.sharma3848/viz/CustomerSegmentationwithBigData/CustomerSegmentationDashboard)

## 🔍 Key Findings
- **Champions (405 customers)** → Average spend of £5,779 — highest value segment
- **Loyal Customers (969 customers)** → Regular buyers, strong retention candidates
- **At Risk (1,946 customers)** → Recent drop in activity, needs re-engagement
- **Lost Customers (1,505 customers)** → Inactive for 400+ days, win-back campaigns needed

## 🧠 Methodology
- **RFM Analysis** — Recency, Frequency, Monetary scoring per customer
- **Outlier Removal** — IQR-based filtering to ensure clean clustering
- **KMeans Clustering** — 4 segments identified via PySpark MLlib
- **Tableau Dashboard** — Interactive visualisation for business stakeholders

## 🛠️ Tech Stack
- **Big Data:** PySpark, Hadoop
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **Visualisation:** Tableau Public
- **Dataset:** [Online Retail II — UCI/Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)

## 📁 Project Structure
```
customer-segmentation-bigdata/
│
├── customer_segmentation.ipynb      # Main PySpark notebook
├── customer_segments_tableau.csv    # Enriched data for Tableau
├── segmentation_charts.png          # Segment visualisations
├── requirements.txt                 # Dependencies
└── README.md                        # This file
```

## 🚀 How to Run
1. Open notebook in Google Colab
2. Upload `online_retail_II.csv` when prompted
3. Run all cells in order
4. Download output CSV and load into Tableau

## 👤 Author
**Parav Sharma**

📧 sparav35@gmail.com | [LinkedIn](https://linkedin.com/in/paravsharma)
```

---

## Step 4 — Push to GitHub

Once repo is created, run in terminal:
```
cd C:\Users\HP\Desktop\customer-segmentation-bigdata
```
```
git init
```
```
echo online_retail_II.csv > .gitignore
```
```
git add .
```
```
git commit -m "Initial commit: Customer Segmentation with PySpark and KMeans"
```
```
git branch -M main
```
```
git remote add origin https://github.com/parav-sharma/customer-segmentation-bigdata.git
```
```
git push -u origin main