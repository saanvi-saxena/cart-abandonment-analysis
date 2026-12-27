# Cart Abandonment Analysis

An end-to-end analysis of e-commerce cart abandonment patterns using **Python, SQL, and Power BI**.

## Project Overview

This project analyzes customer shopping behavior to understand why users abandon their shopping carts before completing a purchase.

The analysis covers conversion funnel performance, device-wise abandonment, product category trends, payment failures, and time-based patterns.

The dataset is synthetic and contains 10,000 e-commerce sessions and 30,913 events generated for October 2026.

## Tools & Technologies

- **Python:** Data analysis, processing, and visualization.
- **SQL (MySQL):** Data querying and analysis.
- **Power BI:** Interactive dashboard and data visualization.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Sessions | 10,000 |
| Cart Sessions | 6,969 |
| Purchase Sessions | 4,054 |
| Cart Abandonment Rate | 41.83% |
| View-to-Purchase Conversion | 40.54% |

## Key Findings

### 1. Conversion Funnel

| Funnel Stage | Sessions |
|---|---:|
| Product View | 10,000 |
| Add to Cart | 6,969 |
| Checkout Initiated | 5,490 |
| Payment Initiated | 4,400 |
| Purchase Completed | 4,054 |

### 2. Device-wise Cart Abandonment

| Device | Abandonment Rate |
|---|---:|
| Desktop | 36.80% |
| Mobile | 45.38% |
| Tablet | 36.59% |

Mobile recorded the highest cart abandonment rate.

### 3. Category-wise Cart Abandonment

| Product Category | Abandonment Rate |
|---|---:|
| Beauty | 42.15% |
| Electronics | 43.91% |
| Fashion | 39.63% |
| Home & Kitchen | 41.72% |
| Sports | 43.16% |

Electronics recorded the highest abandonment rate among the analyzed categories.

### 4. Payment Failure Analysis

| Payment Failure Reason | Share |
|---|---:|
| Bank Declined Transaction | 28.90% |
| Authentication Failed | 25.72% |
| Payment Timeout | 22.83% |
| Insufficient Funds | 22.54% |

Bank-declined transactions accounted for the largest share of payment failures.

### 5. Time-based Analysis

- Highest observed abandonment rate: 46.76% at 00:00.
- Lowest observed abandonment rate: 35.98% at 16:00.

*Note: Time-based analysis uses session start hour.*

## Power BI Dashboard

The interactive Power BI dashboard contains two pages:

- **Page 1 – Executive Overview:** Key performance indicators and overall project summary.
- **Page 2 – Cart Abandonment Analysis:** Conversion funnel, device analysis, category analysis, payment failure analysis, and hourly trends, with interactive slicers.

Dashboard file: [Cart_Abandonment_Dashboard.pbix](powerbi/Cart_Abandonment_Dashboard.pbix)

## Project Structure

```text
cart-abandonment-analysis/
│
├── Cart_Abandonment_Dashboard.pbix
├── sql/
│   ├── schema.sql
│   ├── funnel_analysis.sql
│   ├── device_analysis.sql
│   ├── category_analysis.sql
│   ├── payment_analysis.sql
│   └── time_analysis.sql
│
└── README.md
```

## Conclusion

The analysis highlights differences in cart abandonment across devices, product categories, payment failures, and session start times.

The findings can help identify areas that may benefit from further investigation and improvements in the e-commerce checkout experience.

*All findings are based on a synthetic dataset and should not be interpreted as actual retailer performance.*

---

**Developed using Python, MySQL, and Power BI.**