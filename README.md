# Customer Data Cleaning Using Excel Power Query

## 📌 Project Overview

This project focuses on cleaning and transforming a raw customer dataset using **Microsoft Excel Power Query**.

The original dataset, named `customers_raw`, contained 10,000 rows and 12 columns. It included customer information such as names, contact details, location, signup dates, customer segments, order information, and additional notes.

The objective of this project was to improve data quality, standardize inconsistent values, and prepare the dataset for further analysis.

To preserve the original dataset, I created a reference query named `customers_cleaned` and performed all cleaning and transformation operations within this new query.

## 📊 Dataset Information

- **Dataset Name:** `customers_raw`
- **Total Records:** 10,000 rows
- **Total Columns:** 12
- **Tool Used:** Microsoft Excel – Power Query

### Dataset Columns

| Column | Description |
|---|---|
| customer_id | Unique customer identifier |
| first_name | Customer's first name |
| last_name | Customer's last name |
| email | Customer's email address |
| phone | Customer's phone number |
| city | Customer's city |
| state | Customer's state |
| signup_date | Date the customer registered |
| segment | Customer segment |
| total_orders | Total number of orders |
| total_spent | Total amount spent by the customer |
| notes | Additional customer information |

## 🛠️ Data Cleaning & Transformation Process

I used Power Query to perform the following cleaning operations:

### 1. Created a Reference Query

Instead of modifying the original dataset, I created a reference of `customers_raw` and renamed the new query to `customers_cleaned`.

This approach preserved the original raw data while allowing me to perform transformations independently.

### 2. Standardized Email Addresses

**Issue Identified:**

The email column contained inconsistent capitalization, with some email addresses written in uppercase or mixed case.

**Action Taken:**

- Converted all email addresses to lowercase.
- Standardized the formatting across the entire column.

**Result:**

All email addresses followed a consistent lowercase format.

![Email Standardization](Screenshots/email_standardization.png)



### 3. Standardized Phone Numbers

**Issue Identified:**

The phone column contained inconsistent formatting. Some phone numbers included country codes in parentheses, while others did not. This resulted in multiple formats within the same column.

**Action Taken:**

- Reviewed the inconsistent phone number formats.
- Standardized the phone numbers into one consistent format.
- Ensured that the formatting was uniform across the column.

**Result:**

Phone numbers were transformed into a consistent format, improving data consistency and readability.

![Phone Number Standardization](Screenshots/phone_standardization.png)

### 4. Standardized State Names

**Issue Identified:**

The state column contained full state names, which resulted in inconsistent formatting compared to the standard two-letter state abbreviations commonly used in location datasets.

Action Taken:

Created a Conditional Column in Power Query to convert full state names into their corresponding two-letter abbreviations.

Used conditional if-else statements to map state names to their standardized abbreviations.

Standardized values such as Florida to FL, California to CA, New York to NY, and Texas to TX.

Retained the original values for any states not included in the specified conditions.

Result:

State names were converted into a consistent two-letter abbreviation format, improving location data consistency and making the dataset easier to analyze.



### 5. Cleaned and Standardized City Names

**Issue Identified:**

The city column contained improperly formatted and inconsistent city names.

**Action Taken:**

- Identified incorrectly formatted city names.
- Corrected inconsistent city name entries.
- Standardized city names to ensure consistency.

**Result:**

The city column contained cleaner and more consistent location information.

![City Name Cleaning](Screenshots/city_cleaning.png)

## 🧰 Tools & Skills Demonstrated

**Tools:**
- Microsoft Excel
- Power Query Editor

**Technical Skills:**
- Data Cleaning
- Data Transformation
- Query Referencing
- Data Standardization
- Text Transformation
- Data Quality Improvement

## 📁 Project Structure

```text
Advanced-Excel-Power-Query-Lab/
│
├── Advanced_Excel_Lab.xlsx
│
├── Screenshots/
│   ├── email_standardization.png
│   ├── phone_standardization.png
│   └── city_cleaning.png
│
└── README.md
```

## 🎯 Project Outcome

Successfully created a cleaned customer dataset (`customers_cleaned`) from the original raw dataset using Excel Power Query.

The project demonstrates how Power Query can be used to identify inconsistencies, standardize customer information, and improve overall data quality while preserving the original source data.

## 👨‍💻 Author

Data Analyst in Training

**Tools:** Microsoft Excel | Power Query

