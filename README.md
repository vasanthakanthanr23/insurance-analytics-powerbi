# 🛡️ Insurance Analytics & Customer Sentiment – Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Sentiment%20Analysis-blueviolet?style=for-the-badge)

## Dashboard Link
🔗 [View Dashboard](https://app.powerbi.com/reportEmbed?reportId=e1a76199-7f5a-441c-a420-52e019fc75f8&autoAuth=true&ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&actionBarEnabled=true)

---

## Problem Statement

This dashboard helps an insurance company understand its customers better — both through structured policy & claims data and through unstructured customer feedback. It lets the business know:

- How many claims are **Settled, Pending, or Rejected**, and why
- Which **policy types** (Auto, Health, Home, Life, Travel) generate the most claims
- The **demographic profile** of customers by age and gender
- How customers **feel** about the service, derived from real feedback using Python-based **Sentiment Analysis (NLP)**

Since a significant portion of customer feedback carries negative or neutral sentiment, the business must identify service gaps and improve areas like claim processing time, policy clarity, and customer support responsiveness.

---

## Steps Followed

- **Step 1** – Loaded two datasets into Power BI Desktop:
  - `InsuranceData.csv` — 10,004 records of policy and claims data
  - `Insurance_Customer_Feedback.xlsx` — 100 open-ended customer feedback entries

- **Step 2** – Opened Power Query Editor. In the View tab, enabled **Column Distribution**, **Column Quality**, and **Column Profile** options.

- **Step 3** – Changed column profiling to **"entire dataset"** to get accurate quality stats beyond the default 1,000 rows.

- **Step 4** – Observed that `ClaimDate` contained **NULL values** for customers who had not yet filed a claim — these were retained as-is since NULL claim dates are valid for Rejected status records.

- **Step 5** – **Python Script (Sentiment Analysis)** was run inside Power BI (via Python visual / Transform Data) on the `Insurance_Customer_Feedback.xlsx` file:
  - Used the **`TextBlob`** library to calculate a **Sentiment Polarity Score** for each feedback entry
  - Classified each entry as **Positive**, **Neutral**, or **Negative**
  - The sentiment output was joined back to the feedback table as a new calculated column

- **Step 6** – A theme was applied from the View tab in Report View for consistent visual styling.

- **Step 7** – Visual filters (Slicers) were added for:
  - **Policy Type** (Auto, Health, Home, Life, Travel)
  - **Gender**
  - **Claim Status** (Settled, Pending, Rejected)
  - **Age Group**

- **Step 8** – Card visuals were added for key KPIs:
  - Total Customers
  - Total Premium Amount
  - Total Claim Amount
  - Average Premium per Policy

- **Step 9** – A **DAX calculated column** was created to group customers by age:

  ```DAX
  Age Group =
  IF(InsuranceData[Age] <= 25, "0-25",
  IF(InsuranceData[Age] <= 45, "26-45",
  IF(InsuranceData[Age] <= 65, "46-65",
  "65+")))
  ```

- **Step 10** – New DAX measures were created:

  ```DAX
  Total Customers = COUNT(InsuranceData[CustomerID])
  
  Settled Claims % = 
  DIVIDE(
      COUNTROWS(FILTER(InsuranceData, InsuranceData[ClaimStatus] = "Settled")),
      COUNT(InsuranceData[ClaimNumber])
  ) * 100
  
  Total Premium = SUM(InsuranceData[PremiumAmount])
  
  Total Claim Amount = SUM(InsuranceData[ClaimAmount])
  ```

- **Step 11** – Visuals added to the report canvas:
  - **Donut Chart** – Claim Status distribution (Settled / Pending / Rejected)
  - **Bar Chart** – Policy Type vs Number of Claims
  - **Bar Chart** – Sentiment distribution (Positive / Neutral / Negative) from Python output
  - **Line Chart** – Premium trend over Policy Start Date
  - **Table Visual** – Customer feedback with Sentiment label and polarity score
  - **Clustered Column Chart** – Age Group vs Claim Amount

- **Step 12** – Text boxes added for the company name and tagline. Shapes and a logo image were inserted via the Insert tab.

- **Step 13** – Report was published to Power BI Service.

---

## 🗃️ Dataset Details

### InsuranceData.csv (10,004 records)

| Column | Description |
|---|---|
| PolicyNumber | Unique policy identifier |
| CustomerID | Unique customer identifier |
| Gender | Male / Female |
| Age | Customer age |
| PolicyType | Auto, Health, Home, Life, Travel |
| PolicyStartDate | Policy start date |
| PolicyEndDate | Policy end date |
| PremiumAmount | Monthly/annual premium paid |
| CoverageAmount | Total coverage value |
| ClaimNumber | Claim reference number |
| ClaimDate | Date of claim (NULL if no claim) |
| ClaimAmount | Amount claimed |
| ClaimStatus | Settled / Pending / Rejected |

### Insurance_Customer_Feedback.xlsx (100 records)

| Column | Description |
|---|---|
| Customer Name | Customer's full name |
| Feedback | Open-ended text feedback |
| Sentiment *(derived)* | Positive / Neutral / Negative — added via Python |
| Polarity Score *(derived)* | Float score from -1.0 (negative) to +1.0 (positive) |

---

## 🐍 Python – Sentiment Analysis Script

The following Python script was used inside Power BI's **Python scripting** feature to perform sentiment analysis on customer feedback:

```python
import pandas as pd
from textblob import TextBlob

# 'dataset' is the default dataframe passed by Power BI
dataset['Polarity'] = dataset['Feedback'].apply(
    lambda x: TextBlob(str(x)).sentiment.polarity
)

dataset['Sentiment'] = dataset['Polarity'].apply(
    lambda score: 'Positive' if score > 0.1
                  else ('Negative' if score < -0.1
                  else 'Neutral')
)
```

> **Libraries used:** `pandas`, `textblob`  
> To run locally: `pip install textblob` and `python -m textblob.download_corpora`

---

## 📊 Insights

### [1] Total Records
- **Total Policies:** 10,004
- **Total Customers in Feedback Dataset:** 100

### [2] Claim Status Distribution

| Status | Count | Share |
|---|---|---|
| Rejected | 4,355 | ~43.5% |
| Settled | 3,386 | ~33.8% |
| Pending | 2,263 | ~22.6% |

> The high rejection rate suggests the company should improve claim eligibility communication to customers.

### [3] Policy Type Distribution

| Policy Type | Count |
|---|---|
| Travel | 4,148 |
| Health | 2,000 |
| Auto | 1,595 |
| Life | 1,248 |
| Home | 1,013 |

> Travel policies dominate the portfolio — claims from this segment should be closely monitored.

### [4] Sentiment Analysis Results *(from Python NLP)*

Common positive themes: fast claims, helpful staff, easy renewals, good mobile app  
Common negative themes: long wait times, confusing policy terms, rate increases without notice, slow claim approvals

> Since a notable portion of feedback is negative or neutral, the company must focus on claim processing speed, policy transparency, and customer support training.

### [5] Average Delay / Performance Gaps
- Multiple customers reported **waiting too long** for claim approval and inquiry responses
- **Online portal accessibility** issues flagged by several customers

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Power BI Desktop | Data modelling, DAX, dashboard design |
| Python (TextBlob) | NLP-based Sentiment Analysis on customer feedback |
| Microsoft Excel | Customer feedback source data |
| CSV | Structured policy & claims data |
| DAX | Custom KPI measures and calculated columns |

---

## 📂 Repository Structure

```
insurance-analytics-powerbi/
│
├── Power_BI_Project_2.pbix              # Power BI project file
├── InsuranceData.csv                    # Policy & claims dataset (10,004 rows)
├── Insurance_Customer_Feedback.xlsx     # Customer feedback dataset (100 rows)
└── README.md                            # Project documentation
```

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/vasanthakanthanr23/insurance-analytics-powerbi.git
   ```

2. **Install Python dependencies** *(for the sentiment analysis script)*
   ```bash
   pip install textblob pandas
   python -m textblob.download_corpora
   ```

3. **Open the dashboard**
   - Launch Power BI Desktop
   - Open `Power_BI_Project_2.pbix`

4. **Refresh data sources** *(if needed)*
   - Go to **Home → Transform Data → Data Source Settings**
   - Update file paths to your local folder
   - Click **Refresh**

5. **Enable Python in Power BI** *(first time only)*
   - Go to **File → Options → Python scripting**
   - Set the Python home directory to your Python installation path

---

## 👤 Author

**Vasanthakanthan**  
Senior Process Executive → Aspiring Data Analyst  
📍 Sivakasi, Tamil Nadu, India  
🔗 [LinkedIn](https://www.linkedin.com/in/vasanthakanthan-r-252666216) | [GitHub](https://github.com/vasanthakanthanr23)

---

## 📄 License

This project is licensed for **personal and portfolio use**. The dataset is synthetic and created for learning purposes only.

---

> ⭐ If you found this project helpful, feel free to star the repository!
