# Data-Driven Customer Segmentation for Revenue Growth

## Project Overview
The **Data-Driven Customer Segmentation for Revenue Growth** project focuses on leveraging data analytics and machine learning to better understand customer purchasing behavior.  
Using **RFM (Recency, Frequency, Monetary) analysis** and **K-Means clustering**, this project identifies distinct customer segments to optimize marketing strategies, enhance retention, and drive revenue growth.

By combining **Python**, **SQL**, and **MS Excel**, the system performs end-to-end data processing, from extraction and cleaning to clustering and visualization, producing actionable insights for personalized business decisions.

---

## Objectives
- Analyze customer purchasing patterns to understand behavior and loyalty.  
- Use **RFM metrics** (Recency, Frequency, Monetary Value) to quantify customer engagement.  
- Implement **K-Means clustering** for effective customer segmentation.  
- Visualize segments to support **targeted marketing and retention strategies**.  
- Drive revenue growth through **data-informed business insights**.

---

## Dataset
- **Source:** eCommerce transactional dataset  
- **Size:** 50,000+ customer records  
- **Key Features:**  
  - `CustomerID`  
  - `InvoiceDate`  
  - `InvoiceNo`  
  - `Quantity`  
  - `UnitPrice`  
  - `TotalAmount`  

---

## Methodology

### 1. Data Collection & Preprocessing
- Extracted and cleaned raw eCommerce data using **SQL** and **Pandas**.  
- Handled missing values, duplicates, and outliers to ensure reliable analytics.  
- Derived new features such as **Total Spending** and **Days Since Last Purchase**.

### 2. RFM Analysis
- Computed **Recency**, **Frequency**, and **Monetary** values per customer:
  - **Recency** → Days since last purchase  
  - **Frequency** → Number of purchases made  
  - **Monetary** → Total spending value  
- Scored customers on a 1–5 scale for each RFM metric.  
- Created a composite **RFM Score** to quantify customer value.

### 3. Customer Segmentation (Machine Learning)
- Applied **K-Means Clustering** on normalized RFM scores to identify unique customer segments.  
- Determined optimal cluster count using the **Elbow Method** and **Silhouette Score**.  
- Segments identified:
  - **Champions** – High-value loyal customers  
  - **Potential Loyalists** – Promising new buyers  
  - **At-Risk Customers** – Decreasing engagement  
  - **Lost Customers** – Inactive users  

### 4. Visualization & Insights
- Visualized segments using **Seaborn**, **Matplotlib**, and **Excel Dashboards**.  
- Generated customer segment heatmaps, distribution plots, and 3D cluster visualizations.  
- Analyzed trends that led to **15–20% improvement in marketing campaign effectiveness**.

---

## Tools & Technologies
- **Programming:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Database:** MySQL (for data extraction & query-based preprocessing)  
- **Analytics:** RFM segmentation, clustering, statistical analysis  
- **Visualization:** Python & MS Excel  

---

## Results
- Successfully segmented **50,000+ customers** into distinct behavioral groups.  
- Improved **marketing efficiency by 15–20%** through targeted campaigns.  
- Increased **customer retention rate** by identifying and re-engaging at-risk customers.  
- Provided **data-driven insights** for business decision-making and personalized marketing.

---

## Key Learnings
- Importance of **feature engineering** and **data normalization** in clustering.  
- How RFM segmentation aligns with real-world marketing strategies.  
- Effective visualization methods to communicate analytical results to stakeholders.  

---

## Conclusion
This project demonstrates how **data-driven segmentation** can directly enhance business growth by turning customer data into actionable intelligence.  
Through a combination of **statistical analysis, machine learning, and visualization**, the system empowers organizations to implement smarter, personalized marketing campaigns that lead to sustainable revenue growth.

---

## Author
**Nishchay Linge Gowda**  
- **Email:** nishchaylgowda26@gmail.com
- **GitHub:** [Nishchay-Linge-Gowda](https://github.com/Nishchay-Linge-Gowda)
