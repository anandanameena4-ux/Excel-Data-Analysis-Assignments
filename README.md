# Excel-Data-Analysis-Assignments
Data Cleaning and Transformation using Microsoft Excel.
 # Excel Data Analysis – Assignment 2
## Data Cleaning and Transformation

### Project Overview
This project focuses on data cleaning and transformation using Microsoft Excel. The main objective of this assignment was to identify and correct missing values, inconsistencies, formatting issues, and errors in the dataset to improve data quality and prepare it for further analysis.

### 🛠️ Activities Performed

#### 1. Data Organization
- Converted the raw dataset into an Excel Table for better organization and data management.
- Applied filters to the table to make it easier to sort, search, and analyze the data.

#### 2. Handling Missing Values
- **Price Column:** Identified missing values using the `ISBLANK` and `IF` functions and replaced them using the average price.
- **Category Column:** Replaced missing category values with "Unknown".

#### 3. Correcting Text Inconsistencies
- Used the `PROPER` function to standardize text capitalization and maintain consistency.
- Used the `FIND` function to identify spelling or text errors (typos) in the dataset.

#### 4. Date Formatting and Data Extraction
- Used the `LEFT` and `RIGHT` functions to extract information from the Manufacturing Date and Country data.
- Used the `TEXT` function to convert dates into the required `DD/MM/YY` format.

#### 5. Price Formatting
- Applied currency formatting to the Price column by adding the dollar ($) symbol.
- Removed unnecessary decimal places to make the price values easier to read.

#### 6. Combining Product and Brand Names
- Used the `TEXTJOIN` function to combine Product Name and Brand Name into a single Brand Name column.
- Added a space between the two values for proper readability.

#### 7. Conditional Formatting
- Applied **Data Bars** to the Price column to visually compare price values.
- Used conditional formatting to highlight cells containing "Electronics" in the Category column.

### 📊 Excel Functions and Features Used

| Functions / Features | Purpose |
|---|---|
| Excel Table | Organizing the dataset |
| Filter | Filtering and viewing data |
| ISBLANK | Identifying missing values |
| IF | Replacing missing price values |
| AVERAGE | Calculating average price |
| PROPER | Standardizing text capitalization |
| FIND | Locating text and identifying errors |
| LEFT & RIGHT | Extracting specific text |
| TEXT | Formatting dates |
| TEXTJOIN | Combining product and brand names |
| Currency Formatting | Adding the dollar symbol |
| Conditional Formatting | Highlighting important data |

### Conclusion
Through this assignment, I gained practical experience in using Microsoft Excel for data cleaning and transformation. I learned how to handle missing values, correct text inconsistencies, extract and format data, combine columns, and apply conditional formatting. These activities helped improve the accuracy, consistency, and presentation of the dataset.

**Tool Used:** Microsoft Excel
