# DecodeLabs-Data-Analytics-Project-1
## Data Cleaning with Python & Pandas

### Project Overview

This project focuses on cleaning a raw e-commerce orders dataset by identifying and handling missing values, removing duplicates, correcting data types, and validating data integrity. The goal is to produce a clean, analysis-ready dataset.

### Dataset Overview

| Property |   Details |
| ---- | ---|
| File  |  Dataset for Data Analytics.xlsx |
|Rows   |  1,200 |
|Columns |  14 |
| Date Range   |  January 2023 – June 2025 |

### Data Cleaning Steps

#### 1. Exploratory Analysis

Used df.head(), df.tail(), df.shape, df.info() to understand the dataset structure

Checked unique values for all categorical columns


#### 2. Fix Data Types

Converted low-cardinality object columns to category dtype for better memory efficiency:

pythoncat_cols = ['OrderStatus', 'PaymentMethod', 'Product', 'ReferralSource']
df[cat_cols] = df[cat_cols].astype('category')

#### 3. Handle Missing Values

Only CouponCode had missing values — 309 out of 1,200 rows (25.75%)

Missing values indicate no coupon was used, so filled with a meaningful label:

pythondf['CouponCode'] = df['CouponCode'].fillna('NO_COUPON')

#### 4. Remove Duplicates

No duplicate rows were found.

#### 5. Validate Dates & Numeric Columns

Date range confirmed valid: 2023-01-01 to 2025-06-30, no future dates

No negative or zero values found in Quantity, UnitPrice, or TotalPrice


#### 6. Cross-validate TotalPrice

Checked consistency between UnitPrice × Quantity and TotalPrice:

107 apparent mismatches found

80 mismatches had coupon codes applied — valid discounts (WINTER15 = 15% off, SAVE10 = 10% off, FREESHIP = free shipping)

27 mismatches showed difference of exactly 0.0 — confirmed as floating point rounding errors, not real data issues


### Project completed as part of the DecodeLabs Data Analytics Program
