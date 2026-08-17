AI Data Cleaning Assistant using n8n

\\Project Overview

The **AI Data Cleaning Assistant** is an automated workflow developed using **n8n** that helps identify and resolve common data quality issues in datasets. The workflow leverages **Google Gemini AI** to analyze uploaded CSV or Excel files, detect data errors, and recommend appropriate cleaning actions. After validation and processing, it generates a cleaned dataset ready for analysis or reporting.

This project demonstrates how workflow automation and AI can significantly reduce the manual effort involved in data preprocessing.

---

\\ Problem Statement

Real-world datasets collected from various sources often contain data quality issues such as:

* Missing (Null) Values
* Duplicate Records
* Incorrect Data Types
* Inconsistent Data Formats
* Outliers
* Invalid Data Entries

These issues affect the accuracy of data analysis and machine learning models. Manual data cleaning is time-consuming and prone to human error.

---

\\ Proposed Solution

Develop an AI-powered automated workflow using **n8n** that:

* Accepts CSV or Excel datasets
* Validates data quality
* Detects common data issues
* Uses Google Gemini AI to generate cleaning recommendations
* Cleans the dataset automatically
* Produces a clean dataset for further analysis

---

\\ Features

* Dataset Upload
* Data Validation
* Null Value Detection
* Duplicate Record Identification
* Data Type Validation
* Outlier Detection
* AI-powered Cleaning Recommendations
* Automated Data Cleaning
* Clean Dataset Generation

---

\\ Workflow

```text
Dataset Upload
      │
      ▼
Read CSV / Excel File
      │
      ▼
Validate Dataset
      │
      ▼
Google Gemini AI Analysis
      │
      ▼
Detect Data Quality Issues
      │
      ▼
Generate Cleaning Recommendations
      │
      ▼
JavaScript Data Processing
      │
      ▼
Generate Clean Dataset
      │
      ▼
Download Clean CSV
```

---

\\ Technologies Used

| Category            | Technology          |
| ------------------- | ------------------- |
| Workflow Automation | n8n                 |
| AI Model            | Google Gemini AI    |
| Programming         | JavaScript          |
| File Processing     | CSV, Excel          |
| Data Validation     | n8n Code Node       |
| Development Tool    | n8n Desktop / Cloud |



\\ n8n Workflow Steps

1. Upload the dataset (CSV or Excel).
2. Read and parse the uploaded file.
3. Validate the dataset structure and content.
4. Send the dataset summary to Google Gemini AI.
5. Detect:

   * Missing values
   * Duplicate records
   * Invalid data types
   * Outliers
   * Data inconsistencies
6. Generate AI-based cleaning recommendations.
7. Apply cleaning rules using JavaScript.
8. Export the cleaned dataset.

---

\\ Sample Data Quality Checks

The workflow automatically identifies:

* Missing values in mandatory fields
* Duplicate rows
* Incorrect data types
* Invalid email formats
* Negative or unrealistic values
* Statistical outliers
* Empty records

---

\\ Output

The workflow generates:

* Data validation report
* AI-generated cleaning recommendations
* Cleaned CSV/Excel dataset
* Summary of detected issues

---

\\ Business Benefits

* Reduces manual data cleaning effort
* Improves data quality and consistency
* Accelerates data preprocessing
* Enhances reporting accuracy
* Supports better business decision-making
* Increases productivity through workflow automation

---

\\ Skills Demonstrated

* Workflow Automation using n8n
* AI Integration with Google Gemini
* JavaScript
* Data Validation
* Data Cleaning
* Dataset Handling
* Prompt Engineering
* AI-assisted Analytics

---

\\ Future Enhancements

* Support for SQL databases
* Real-time data validation
* Interactive dashboard for monitoring
* Batch processing of multiple datasets
* Automated email notifications
* Cloud storage integration (Google Drive, OneDrive)


\\ Author

**Muthamilharathi P**

** Data Analyst **

:: Skills ::

* Power BI
* SQL
* Python
* Excel
* n8n
* Google Gemini AI
* JavaScript
* Data Analytics
* Workflow Automation

---

