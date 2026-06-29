# Power BI Sales Performance Dashboard

A comprehensive, interactive Power BI business intelligence solution designed to analyze retail sales performance, customer demographics, and shipping logistics. This project provides key stakeholders with actionable insights to optimize sales strategies, target customer segments effectively, and streamline shipping operations.

---

## 📊 Dashboard Previews

The dashboard consists of three core pages, each focusing on a distinct operational area:

### 1. Sales Dashboard
*Focuses on overall sales performance, temporal trends, regional distributions, and product category analysis.*
![Sales Dashboard](Screenshots/Sales_Dashboard.png)

### 2. Customer Dashboard
*Analyzes customer demographics, purchasing behavior, top customers, and segment-wise revenue contributions.*
![Customer Dashboard](Screenshots/Customer_Dashboard.png)

### 3. Shipping Dashboard
*Examines shipping efficiency, delivery lag times, shipping mode distributions, and regional logistics performance.*
![Shipping Dashboard](Screenshots/Shipping_Dashboard.png)

---

## 📁 Repository Structure

```text
├── .github/
│   └── workflows/
│       └── security.yml               # GitHub Actions CI Secret Scanning Workflow
├── Screenshots/
│   ├── Sales_Dashboard.png            # Sales Performance View
│   ├── Customer_Dashboard.png         # Customer Segmentation View
│   └── Shipping_Dashboard.png         # Shipping & Logistics View
├── .gitignore                         # Project-specific Git ignore configurations
├── Dataset.xlsx                       # Raw sales, customer, and shipping Excel dataset
├── README.md                          # Main project documentation
├── SECURITY.md                        # Project security policy and guidelines
└── Sales_Performance_Dashboard.pbix  # Main Power BI Desktop file
```

---

## 🗃️ Data Schema

The dashboard is powered by the `Dataset.xlsx` file (sheet `SalesData`), which contains **18 columns** representing transaction-level records:

| Field Name | Data Type | Description |
| :--- | :--- | :--- |
| **Row ID** | Integer | Unique identifier for each row. |
| **Order ID** | String | Unique identifier for each order. |
| **Order Date** | Date | The date the order was placed. |
| **Ship Date** | Date | The date the order was shipped. |
| **Ship Mode** | String | Shipment method (e.g., Standard Class, Second Class, First Class, Same Day). |
| **Customer ID** | String | Unique customer identifier. |
| **Customer Name**| String | Name of the customer. |
| **Segment** | String | Customer market segment (Consumer, Corporate, Home Office). |
| **Country** | String | Customer country of residence. |
| **City** | String | Customer city. |
| **State** | String | Customer state. |
| **Postal Code** | Integer | Customer postal zip code. |
| **Region** | String | Geographic region (e.g., East, West, Central, South). |
| **Product ID** | String | Unique identifier for each product. |
| **Category** | String | Broad product category (e.g., Technology, Furniture, Office Supplies). |
| **Sub-Category** | String | Detailed product category (e.g., Chairs, Phones, Paper, Art). |
| **Product Name** | String | Complete descriptive name of the product. |
| **Sales** | Decimal | Monetary value of the transaction. |

---

## 🚀 Getting Started & Configuration

### Prerequisites
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download).
- Microsoft Excel (to view or edit the underlying raw dataset).

### Opening the Project
1. Clone this repository locally.
2. Open `Sales_Performance_Dashboard.pbix` in Power BI Desktop.
3. If the data connection is broken due to a path mismatch, update the file path in Power BI:
   - Click on **Home** -> **Transform data** -> **Data source settings**.
   - Click **Change Source...** and select the path to your local `Dataset.xlsx`.
   - Click **Close** and then **Apply Changes** to refresh the dataset.

---

## 🔒 Security & Git Protection Commands

We take data security seriously. Below are configurations and commands to protect this repository from accidental leaks of credentials, paths, or proprietary data.

### 1. local Git Integrity Configuration
Run the following commands in your local repository terminal to ensure Git validates all objects during syncs and operations:

```bash
# Enable rigorous object checking on transfer, fetching, and receiving
git config --local transfer.fsckObjects true
git config --local fetch.fsckObjects true
git config --local receive.fsckObjects true
```

### 2. Preventing Secret Leaks (Recommended)
Before pushing any code, configure a local secret scanner to block commits containing sensitive strings (e.g. database credentials, API tokens).

#### Using Gitleaks (Local Scan)
1. Install [Gitleaks](https://github.com/gitleaks/gitleaks).
2. Scan your local history before pushing:
   ```bash
   gitleaks detect --source=. -v
   ```

#### Using Git Secrets (AWS & Custom Patterns)
If you have AWS keys or custom patterns to scan:
```bash
# Install and register standard patterns
git secrets --install
git secrets --register-aws
# Run a quick check
git secrets --scan
```

### 3. Automated CI Security Scanning
This repository is configured with a GitHub Actions workflow (`.github/workflows/security.yml`) that automatically runs a **Gitleaks Secret Scan** on every `push` and `pull_request` to the main branches. If a credential or secret is committed, the workflow run will fail, alerting the maintainers.

Refer to [SECURITY.md](SECURITY.md) for more details on handling credentials and reporting vulnerabilities.
