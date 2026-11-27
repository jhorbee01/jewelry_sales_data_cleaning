# jewelry_-sales_data_cleaning
This project is a data cleanup project for Beebahluxxee, an online jewelry store. This project focuses on identifying and correcting data inconsistencies, handling missing values, standardizing data formats, validating records and identifying abnormal entries in preparation for exploratory data analysis. The aim is to improve data quality while preserving the original data. 

## Dataset Screenshots
### Raw Dataset
<img width="1917" height="818" alt="A screenshot of the Beebahluxxee Raw Data" src="https://github.com/user-attachments/assets/915cebbf-6b14-4d26-a6f7-424705269665" />

### Cleaned Dataset
<img width="1917" height="816" alt="A screenshot of the Beebahluxxee Raw Data" src="https://github.com/user-attachments/assets/93cb06ce-117a-49ed-97fb-9972143e32aa" />


## Data Dictionary
The data dictionary describes the fields in the original dataset, their purpose, expected data types, and the issues identified during the initial data inspection.

| Column | Description | Expected Data Type | Cleaning Notes |
|---|---|---|---|
| Order_ID | Unique transaction identifier | Text | Check for duplicate order IDs and duplicate records. |
| Order_Date | Date the customer placed the order | Date | Mixed date formats and one invalid date. |
| Customer_ID | Customer reference | Text | Check consistency against customer records. |
| Customer_Name | Customer full name | Text | Extra spaces, inconsistent case and blanks. |
| Email | Customer email | Text | Missing and malformed email addresses. |
| Phone_Number | Customer phone number | Text | Missing values and formatting checks. |
| City | Customer city | Text | Missing values and inconsistent formatting. |
| Product_ID | Product reference | Text | Check against product catalogue. |
| Product_Name | Name of jewellery item | Text | Check spelling and consistency against product catalogue. |
| Category | Product category | Category | Intentionally inconsistent category labels. |
| Product_Segment | Fashion, fine or luxury jewellery | Category | Inconsistent casing and label variants. |
| Material | Primary jewellery material | Category | Spacing and casing issues; compare with product catalogue. |
| Gemstone | Gemstone or embellishment | Category | Gemstone pieces are a smaller part of the sales mix; blanks may be legitimate for pieces without gemstones. |
| Purity | Metal purity where applicable | Text | Mixed formats such as 18K, 18 k and 925 sterling. |
| Quantity | Number of units ordered | Whole number | Text values, negative values and an outlier. |
| Unit_Price_NGN | Price per item in Nigerian naira | Currency/Number | Mixed numeric and currency text, plus an invalid negative value. |
| Sales_Amount_NGN | Recorded order amount in Nigerian naira | Currency/Number | Compare with Quantity × Unit_Price_NGN; some records do not reconcile. |
| Sales_Channel | Where the order originated | Category | Social and referral channels only: Instagram, WhatsApp, TikTok, Referral |
| Payment_Method | How the customer paid | Category | Payment options include Card, Bank Transfer, Cash and POS |
| Order_Status | Current order status | Category | Inconsistent labels and status variants. |
| Delivery_Method | How the order was fulfilled | Category | Check consistency and missing values. |


> **Note:** Customer identifying information, including customer names, email addresses, and phone numbers, has been excluded from the dataset. Customer IDs are retained to support customer related analysis while protecting personal information.

## Tools and Techniques
- Microsoft Excel
- PivotTables and frequency tables
- TRIM()
- IF()
- IFERROR()
- VALUE()
- SUBSTITUTE()
- XLOOKUP()
- Reference-table validation
- Duplicate checking
- Data-type and formatting standardization
- ChatGPT

## AI Assistance
From the Quantity column onward, I developed some cleaning formulas with assistance from ChatGPT. I described the data table structure, the issues I observed and the cleaning task I wanted to perform, ChatGPT then suggested formulas based on that description. I applied the formulas in Excel, reviewed the outputs, and checked the results as part of the cleaning process.

## Outcome
The dataset was cleaned and prepared for the next phase: exploratory data analysis (EDA). The cleaning process focused on consistency, accuracy where verifiable, traceability, and preserving information when the correct value could not be confidently determined.

## Next Phase
The next step is exploratory data analysis, investigating business trends, and developing visualizations or dashboards to answer questions about sales, products, customers, order patterns, and operational performance.
