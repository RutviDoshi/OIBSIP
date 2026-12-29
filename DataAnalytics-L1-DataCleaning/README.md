Cafe Sales Data Cleaning Using Python

**Oasis Infobyte | Data Analytics Internship | Level 1 - Task 3**

## About the Project

For my first project as a Data Analytics Intern at Oasis Infobyte, I worked on a cafe sales dataset containing 10,000 transactions and 8 columns.

The main objective was to clean the dataset and make it more reliable for further analysis. While exploring the data, I found several issues, including missing values, incorrect data types and invalid entries such as `ERROR` and `UNKNOWN`.

Rather than simply deleting incomplete records, I wanted to understand whether the missing information could be recovered using the existing data.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

## About the Dataset

The dataset contains cafe sales transactions from January to December 2023.

It includes the following columns:

- Transaction ID
- Item
- Quantity
- Price Per Unit
- Total Spent
- Payment Method
- Location
- Transaction Date

## How I Approached the Cleaning Process

### 1. Understanding the data

I started by exploring the dataset, checking its structure, identifying missing values and examining the data types of each column. I also checked for duplicate rows and duplicate transaction IDs.

Before making any changes, I created a separate copy of the dataset to preserve the original data.

### 2. Handling invalid entries and data types

The dataset contained values such as `ERROR` and `UNKNOWN`, which were not initially recognized as missing values by Pandas.

I converted these entries into missing values and changed the numerical and date columns to their appropriate data types.

### 3. Recovering missing numerical values

Instead of replacing missing numerical values with averages, I used the relationship between Quantity, Price Per Unit and Total Spent.

The calculations used were:

- Total Spent = Quantity × Price Per Unit
- Quantity = Total Spent / Price Per Unit
- Price Per Unit = Total Spent / Quantity

This helped recover missing information without introducing arbitrary estimates.

### 4. Recovering missing product information

While examining the relationship between products and their prices, I noticed that each known product had a consistent unit price in the dataset.

However, some products shared the same price. For example, both Cake and Juice were priced at 3.0, while Sandwich and Smoothie were priced at 4.0.

I recovered missing product names only when the price uniquely identified the product. Where multiple possibilities existed, I avoided guessing.

### 5. Handling unresolved missing values

Missing information in Item, Payment Method and Location was labelled as `unspecified` when it could not be recovered reliably.

Some numerical values and transaction dates were left missing because there was not enough information to reconstruct them.

### 6. Investigating outliers

I used the Interquartile Range (IQR) method to identify potential outliers.

The Total Spent column contained 269 statistically unusual transactions. Most of these represented purchases of five salads at a unit price of 5.0, resulting in a total of 25.0.

This helped me understand that a statistical outlier is not necessarily an incorrect value. I retained these transactions rather than removing potentially valid sales records.

### 7. Validating the cleaned data

After cleaning, I performed several checks to ensure that:

- All 10,000 transactions were retained.
- Original valid, parseable values were preserved.
- No duplicate transaction IDs were introduced.
- Quantities contained no fractional values.
- Complete transactions followed the correct sales calculation.
- Known product prices remained consistent.

I also created a before-and-after comparison and visualization to measure the results of the cleaning process.

## Final Results

| Metric | Result |
|---|---:|
| Total transactions processed | 10,000 |
| Transactions retained | 10,000 |
| Missing and invalid values before cleaning | 10,082 |
| Remaining null values | 512 |
| Values reconstructed using business logic | 1,951 |
| Values labelled as unspecified | 7,619 |
| Reduction in null values | 94.92% |
| Total Spent outliers investigated | 269 |
| Duplicate transaction IDs | 0 |
| Calculation mismatches in complete records | 0 |

The 94.92% reduction represents a decrease in null values, not the recovery of all missing information. Values labelled as unspecified still represent unavailable information.

## Business Relevance

Reliable data is important for businesses to understand their sales performance and make informed decisions.

Incorrect quantities, prices or transaction amounts can affect revenue calculations, while missing product information can affect product performance and inventory analysis.

This project helped improve the reliability of the dataset while preserving transaction records and acknowledging the limitations of the available information.
## Before and After Cleaning

![Data Quality Comparison](before_after_chart.png)

## What I Learned

One of my biggest takeaways from this project was that data cleaning is not just about removing missing values or correcting errors.

It also involves understanding the data, identifying relationships between columns and deciding which information can be recovered without making unsupported assumptions.

Through this project, I gained hands-on experience with Python, Pandas, data validation, missing-value treatment, outlier detection and data visualization.

## Project Files

- Google Colab notebook
- Cleaned cafe sales dataset
- Data quality comparison report
- Final validation summary

## Dataset Source and License

The original dataset used in this project is [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training), published by Ahmed Mohamed on Kaggle.

The dataset contains 10,000 transactions and 8 columns and is licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

The original data was modified as part of my data cleaning project. These modifications include standardizing invalid entries, handling missing values, correcting data types, reconstructing recoverable transaction values and validating data consistency.

The cleaned dataset is distributed under the same CC BY-SA 4.0 license. Credit for the original dataset remains with its creator.

The original dataset was used for practising data cleaning,
preprocessing and data quality validation using Python.

## Author

Rutvi Doshi

Data Analytics Intern at Oasis Infobyte
