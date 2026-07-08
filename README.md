# Hotel Booking Cancellation Analysis

A quantitative analysis of hotel booking cancellations, built to identify the
key drivers of cancellations and support data-driven revenue management
decisions in the hospitality industry.

## Business Problem

Unpredictable booking cancellations create major challenges for hotel revenue
management, leading to overbooking, underused capacity, and lost income. This
project applies quantitative methods to the problem:

> **What are the key drivers of hotel booking cancellations, and how can
> hotels use this insight to set dynamic pricing and reduce revenue
> uncertainty?**

## Dataset

- **Source:** [Kaggle - Hotel Booking Demand dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) (Jesse, 2020)
- **Size:** 119,390 original records → **87,396 unique records** after removing
  31,994 duplicates; 32 variables
- **Coverage:** City Hotel and Resort Hotel bookings, including guest
  demographics, lead time, meal type, special requests, room status, and
  cancellation outcome

## Methodology

| Stage | Description |
|---|---|
| **1. Business problem & dataset rationale** | Defined the research problem and evaluated dataset suitability |
| **2. Data wrangling & EDA** | Cleaned the dataset in Excel/Power Query - removed duplicates, imputed missing `children` values with 0, normalised inconsistent `meal` categories (e.g. "SC", "Undefined" → "No Meal") |
| **3. Statistical inference** | Calculated 95% confidence intervals for lead time; ran t-tests on lead time and ADR (cancelled vs. non-cancelled), and a Chi-Squared test on room status |
| **4. Predictive modelling & time series** | Built a logistic regression model (lead time, ADR, special requests, guest type, room status) in Excel Solver; evaluated with a confusion matrix, ROC curve, and AUC; analysed cancellation trends over time |
| **5. Dashboard** | Built an interactive Excel dashboard with KPI cards, slicers, and charts to let hotel managers explore cancellations by guest type, room status, geography, and booking channel |

## Key Findings

- **Lead time matters:** a t-test found a statistically significant
  difference (p = 0.001) between mean lead time for cancelled vs.
  non-cancelled bookings — the confidence intervals showed non-cancelled
  bookings average ~69.5-70.7 days lead time, vs. ~104.6-106.9 days for
  cancelled bookings
- **Price matters:** ADR was also significantly different between the two
  groups (p = 0.00045) — cancelled bookings tend to have a higher average
  daily rate, suggesting higher-priced rooms are more likely to be cancelled
- **Room assignment matters:** a Chi-Squared test confirmed room status
  significantly affects cancellation likelihood (p < 0.05), supporting a
  preferred-room-allocation strategy to reduce cancellations
- **Predictive model:** a logistic regression model reached 62% accuracy,
  58.97% precision, 79.92% recall, and an F1 score of 67.86%, but only 0.53
  AUC — indicating the model is only marginally better than random at
  discriminating cancellations from non-cancellations, with clear room for
  future improvement (e.g. more features, non-linear models)
- **Dashboard overview:** 87,396 total bookings with 24,025 cancellations
  overall; City Hotel accounts for 61% of bookings vs. 39% for Resort Hotel;
  Online TA is the dominant booking channel (51,618 bookings); Portugal,
  the UK, and France are the top three countries by cancellation volume

## Repository Structure

```
hotel-booking-cancellation-analysis/
├── README.md
├── data/
│   └── Hotel_Booking_Cleaned_Final.xlsx      # Cleaned dataset after wrangling
├── reports/
│   ├── 01_business_problem_and_dataset_rationale.docx
│   ├── 02_data_wrangling_and_eda.docx
│   ├── 03_statistical_inference.docx
│   ├── 04_predictive_modeling_and_time_series.docx
│   └── 05_dashboard_specification.docx
└── dashboard/
    ├── Hotel_Booking_Dashboard.xlsx            # Interactive Excel dashboard
    └── Dashboard_Screenshot.png                 # Preview image
```

## Dashboard Preview

![Hotel Booking Performance Overview Dashboard](dashboard/Dashboard_Screenshot.png)

## Tools & Technologies

- **Microsoft Excel & Power Query** - data cleaning, transformation, and
  dashboard visualisation
- **Statistical methods** - confidence intervals, t-tests, Chi-Squared test,
  logistic regression, confusion matrix, ROC/AUC analysis
- **Excel Solver** - coefficient estimation for logistic regression

## Note on Viewing the Dashboard

GitHub cannot render interactive Excel dashboards in the browser. Use the
`Dashboard_Screenshot.png` for a quick preview, or download
`dashboard/Hotel_Booking_Dashboard.xlsx` and open it in Excel to interact with
the slicers and filters directly.

## Author

Savith Rangana Dissanayakage
[LinkedIn](https://www.linkedin.com/in/savithdissanayake/) | [GitHub](https://github.com/saviya98)
