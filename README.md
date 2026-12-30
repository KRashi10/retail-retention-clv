# 🛍️ Retail Retention & CLV Analytics

An end-to-end retail analytics and data science project built on the **UCI Online Retail dataset** (**541,909 raw transactions**, **397,884 cleaned transactions** across **3,789 customers** from Dec 2010 to Dec 2011). The project spans data cleaning, cohort retention analysis, RFM & K-Means clustering, probabilistic CLV and churn modeling, Market Basket Analysis, a matched-pair A/B win-back experiment, and a 3-page interactive **Power BI** executive dashboard.

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow & Methodology](#-project-workflow--methodology)
- [Key Business Insights](#-key-business-insights)
- [Customer Segments & Strategic Playbook](#-customer-segments--strategic-playbook)
- [Dashboard Previews](#-dashboard-previews)
- [Key Business Recommendations](#-key-business-recommendations)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)

---

## 📖 Project Overview

E-commerce businesses generate vast transaction logs, but raw records rarely show who their most valuable customers are, who is about to churn, or which products drive cross-sell growth. This project turns messy transactional data into actionable marketing and retention decisions across four stages:

1. **Data Cleaning, EDA & Cohort Retention:** Resolving cancelled orders, negative unit prices, missing customer IDs, duplicates, and formatting inconsistencies; analyzing seasonality and monthly retention.
2. **RFM Segmentation, K-Means Clustering & Market Basket Analysis:** Classifying buyers into behavioral tiers and discovering high-lift cross-sell product association rules.
3. **Probabilistic CLV/Churn Modeling & A/B Win-Back Experiment:** Predicting 12-month customer lifetime value and churn risk, then validating a win-back campaign with matched-pair randomization.
4. **Star Schema Data Modeling & Power BI Executive Dashboard:** Delivering a 3-page interactive report for executive monitoring, churn prioritization, and experimentation review.

---

## 📊 Dataset

- **Source:** [UCI Machine Learning Repository - Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Timeframe:** December 1, 2010 – December 9, 2011 (~1 year)
- **Scale:** 541,909 raw rows across 8 features (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`), cleaned to **397,884 valid transactions** across **3,789 unique customers**.

---

## 🧰 Tech Stack

- **Python:** `pandas`, `NumPy`, `matplotlib`, `seaborn`, `openpyxl`, `scikit-learn` (K-Means, Elbow & Silhouette validation), `lifetimes` (BG/NBD & Gamma-Gamma), `mlxtend` (Market Basket Analysis), `statsmodels` (Two-Proportion Z-test)
- **Business Intelligence:** Power BI Desktop, Power Query, Star Schema Data Modeling, DAX

---

## 🔬 Project Workflow & Methodology

### Phase 1: Data Cleaning, EDA & Cohort Retention
- Cleaned raw e-commerce transaction records (handling missing `CustomerID`s, cancellations/returns, negative unit prices, duplicates, and formatting errors) down to **397,884 valid transactions** across **3,789 unique customers**.
- Identified strong **Q4 seasonality** (Oct–Dec 2011 peak) and peak hourly/country purchasing trends.
- Built a **Monthly Customer Retention Heatmap**, revealing a sharp drop-off after Month 1 before retention stabilizes across later periods.

### Phase 2: RFM Segmentation, K-Means Clustering & Market Basket Analysis
- Engineered **Recency, Frequency, and Monetary (RFM)** features and validated optimal cluster count (`k = 4`) using the **Elbow Method** and **Silhouette Score**.
- Segmented customers into actionable tiers (`Champions`, `Loyal Customers`, `Big Spenders`, `At-Risk`, and `Others`), showing that **`At-Risk`** represents the largest share of customers while **`Champions`** drive the largest share of total revenue.
- Applied **Market Basket Analysis** (`mlxtend`) to extract **94 cross-sell product association rules** ranked by support, confidence, and lift.

### Phase 3: Probabilistic CLV/Churn Modeling & A/B Win-Back Experiment
- Fitted **BG/NBD** and **Gamma-Gamma** models (`lifetimes`) to estimate individual `prob_alive`, `churn_risk` (**38.7%** overall average), and **12-month predicted CLV**.
- Designed a **simulated 30-day A/B win-back campaign** targeting **1,569 `At-Risk` customers** (`785 Control` vs. `784 Treatment`):
  - **Diagnostic Pivot:** A post-split check on an initial `Monetary`-stratified split uncovered a 2.3x skew in forward `predicted_clv_12m`.
  - **Matched-Pair Randomization:** Re-randomized using matched-pair assignment on `predicted_clv_12m`, cleanly balancing historical spend (**£53.77 vs. £54.85** mean), churn risk (**54.61% vs. 54.47%**), and **median 12M CLV (£36.65 vs. £40.22)**. *(Note: Mean CLV remained £456.44 vs. £1,051.15 due to a single ~£465K wholesale outlier in the At-Risk pool, which does not affect binary conversion testing.)*
  - **Statistical Result:** Treatment conversion reached **9.82% (77/784)** vs. **5.73% (45/785)** in Control—a **+71.3% relative lift** (`Z = 3.024, p = 0.0025`, statistically significant).

### Phase 4: Power BI Star Schema & Executive Dashboard
- Modeled the exported datasets (`clean_sales.csv`, `customer_rfm_clv_segments.csv`, `ab_test_at_risk.csv`, `market_basket_rules.csv`) into a **Star Schema** with a custom `DimDate` calendar table and dedicated `_Measures` DAX table (including **Median CLV** alongside Mean CLV to control for outliers).
- Built a 3-page interactive report:
  1. **Executive Sales & RFM Overview:** Revenue, Orders, Active Customers, AOV, monthly trend, segment breakdown, and Top 10 Countries & Products.
  2. **Churn Risk & 12-Month CLV Deep Dive:** Portfolio-wide CLV at stake, churn risk vs. CLV scatter plot, segment risk profile, and a prioritized At-Risk export table.
  3. **At-Risk Win-Back A/B Test & Product Bundles:** Control vs. Treatment conversion lift, covariate balance check table, and top cross-sell bundles.

---

## 🔍 Key Business Insights

1. **The 80/20 Rule in Action (Value Inversion):**
   - **Champions** represent only **10.1%** of the customer base (383 accounts) but generate **41.8%** of total revenue.
   - Combined, the top 3 tiers (**Champions**, **Loyal Customers**, and **Big Spenders**) account for **32.7% of customers** yet drive **83.6% of total revenue**.

2. **The Churn Threat (At-Risk Segment):**
   - **41.4%** of all registered customers (1,569 accounts) sit in the **At-Risk** tier, with an average recency of **~185 days**.
   - These buyers have demonstrated prior interest but are on the verge of permanent churn without targeted win-back campaigns.

3. **Seasonality & Product Concentration:**
   - Sales exhibit extreme Q4 seasonality with a major revenue surge in October and November ahead of the holiday season.
   - Volume drivers (e.g., novelty party items) do not always correlate with revenue drivers (e.g., premium home decor like cake stands and storage jars).

---

## 🎯 Customer Segments & Strategic Playbook

![Customer Count and Revenue Share by Segment](Images/customer_count_revenue_segmentation.png)

| Segment | % Customers | % Revenue | Average Recency | Recommended Marketing Strategy |
| :--- | :---: | :---: | :---: | :--- |
| **Champions** | 10.1% | 41.8% | ~14 days | VIP loyalty tiers, early access to new collections, exclusive recognition (no heavy discounts). |
| **Loyal Customers** | 12.3% | 23.4% | ~35 days | Cross-selling complementary categories, value bundles, and referral reward programs. |
| **Big Spenders** | 10.3% | 18.4% | ~75 days | High-threshold incentives, bulk/wholesale offers, and premium shipping perks. |
| **At-Risk** | 41.4% | 9.3% | ~185 days | Automated 60/90/120-day win-back sequences, category-specific replenishment reminders, and targeted re-engagement offers. |
| **Others** | 25.9% | 7.1% | ~120 days | Low-cost automated email onboarding and seasonal promotional blasts. |

---

## 📈 Dashboard Previews

### Page 1: Executive Sales & RFM Overview
![Executive Sales & RFM Overview](Images/RR&CA_1.png)

### Page 2: Churn Risk & 12-Month CLV Deep Dive
![Churn Risk & 12-Month CLV Deep Dive](Images/RR&CA_2.png)

### Page 3: At-Risk Win-Back A/B Test & Product Bundles
![At-Risk Win-Back A/B Test & Product Bundles](Images/RR&CA_3.png)

---

## 💡 Key Business Recommendations

1. **Prioritize High-CLV `At-Risk` Retention:** Focus immediate win-back outreach on the top-CLV `At-Risk` accounts (54.5% average churn risk) using targeted incentives—validated by the **+71.3% conversion lift** in the simulated A/B test.
2. **Protect `Champions` Without Margin Erosion:** Reward `Champions` and `Loyal Customers` with VIP perks, early access, and loyalty recognition rather than heavy discounting.
3. **Pair Win-Back Offers with High-Lift Bundles:** Use the **94 Market Basket rules** to attach relevant cross-sell product bundles to retention emails and post-purchase flows.

---

## 📁 Repository Structure

```text
retail-retention-clv/
├── Notebooks/
│   └── Retail_Retention_&_CLV_Analytics.ipynb
├── Power BI/
│   └── Retail_Retention_&_CLV_Analytics_Dashboard.pbix
├── Data/
│   ├── clean_sales.zip              # Compressed (>25 MB); unzip for clean_sales.csv
│   ├── customer_rfm_clv_segments.csv
│   ├── ab_test_at_risk.csv
│   └── market_basket_rules.csv
├── Images/
│   ├── RR&CA_1.png
│   ├── RR&CA_2.png
│   ├── RR&CA_3.png
│   ├── optimal_k.png
│   ├── recency_vs_monetary_value.png
│   ├── customer_count_revenue_segmentation.png
│   └── monthly_customer_retention_rates.png
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

### 1. Python Analysis & Modeling (`.ipynb`)

#### Option 1: Google Colab (Recommended)

1. Click the Notebooks/Retail_Retention_&_CLV_Analytics.ipynb file in this repository.
   
2. Click the Open in Colab badge at the top of the notebook (or download and upload the .ipynb file to Google Colab).

3. Run all cells sequentially via Runtime > Run all. (Download the dataset from the link given in Dataset section, you will have to upload it when you run the first cell)

#### Option 2: Run Locally

Run the following commands in your terminal (Command Prompt `cmd` or PowerShell on Windows, or Terminal on Mac/Linux)

1. **Download the project from GitHub to your computer**:

```
git clone https://github.com/KRashi10/retail-retention-clv.git

```

2. **Move inside the newly downloaded project folder**:

```
cd retail-retention-clv

```

3. **Create an isolated virtual environment** (so project packages don't mess up your computer's global Python):

```
python -m venv venv

```

4. **Activate the virtual environment**:
  * On **Windows (** **cmd** **)**:

```
venv\Scripts\activate

```

* On **Windows (PowerShell)**:

```
.\venv\Scripts\Activate.ps1

```

* On **Mac / Linux**:

```
source venv/bin/activate

```

*(Once activated, you will see* *(venv)* *appear at the beginning of your terminal prompt line).*

5. **Install the required libraries** (`pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `lifetimes`, `mlxtend`, `statsmodels`, etc.) using your `requirements.txt`:

```
pip install -r requirements.txt

```

6. **Launch Jupyter Notebook**:

```
jupyter notebook

```

*(This automatically opens a tab in your web browser where you can open and run your* *.ipynb* *file locally).*

---

### 2. Interactive Dashboard (.pbix)

1. Download Power BI/Retail_Retention_&_CLV_Analytics_Dashboard.pbix from this repository.
   
2. Open it in Power BI Desktop (Windows) to interact with all 3 report pages, slicers, and DAX measures.
