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

![Email Standardization](images/E-mail_Standardized.png)



### 3. Standardized Phone Numbers

**Issue Identified:**

The phone column contained inconsistent formatting. Some phone numbers included country codes in parentheses, while others did not. This resulted in multiple formats within the same column.

**Action Taken:**
- Reviewed the inconsistent phone number formats.
- Standardized the phone numbers into one consistent format.
- Ensured that the formatting was uniform across the column.

Power Query M Code

![Phone Number Standardization](images/Phone_Number_Standardized.png)

**Result:**

Phone numbers were transformed into a consistent format, improving data consistency and readability.



### 4. Standardized State Names

**Issue Identified:**

The state column contained inconsistent values, including full state names and their corresponding two-letter abbreviations. This resulted in 55 distinct values in the column, making the location data inconsistent and difficult to analyze.

Action Taken:

Reviewed the distinct values in the state column and identified inconsistencies.

Created a Custom Column in Power Query to standardize full state names into their corresponding two-letter state abbreviations.

Used conditional if-else statements in Power Query (M language) to map each full state name to its standard abbreviation.

Standardized values such as Arizona to AZ, California to CA, Florida to FL, New York to NY, and Texas to TX.

Retained the original value for entries that did not match any of the specified conditions.

Power Query M Code:

![State Name Standardization](images/State_Name_Standardized.png)

Result:

Reduced the number of distinct state values from 55 to 29.

Standardized full state names into consistent two-letter abbreviations.

Improved location data consistency and reduced unnecessary variations.

Made the state column more suitable for grouping, filtering, and further analysis.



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

