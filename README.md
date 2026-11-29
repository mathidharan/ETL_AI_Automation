# ETL AI Automation – Student Data Processing

## 1. Project Overview

ETL AI Automation is an n8n-based workflow that automates the extraction, transformation, cleaning, and validation of student enrollment data using AI.

Users can upload a CSV file containing student records. The workflow extracts the data, processes each record using OpenAI GPT-4o-mini, validates the cleaned data using JavaScript, and converts the results into a file.

### Key Objectives

- Automate student data processing.
- Clean inconsistent student information using AI.
- Standardize data formats.
- Validate student records.
- Identify invalid or incomplete records.
- Generate a processed output file.

## 2. Workflow Architecture

```text
          CSV Upload
               |
               v
       Extract from File
               |
               v
        Basic LLM Chain
               |
         OpenAI Model
         (GPT-4o-mini)
               |
               v
      Code in JavaScript
               |
               v
         Convert to File
               |
               v
       Processed Output
```

## 3. Technology Stack

| Technology         | Purpose                     |
| ------------------ | --------------------------- |
| n8n                | Workflow automation         |
| OpenAI GPT-4o-mini | AI-powered data cleaning    |
| JavaScript         | Data parsing and validation |
| CSV                | Input data format           |
| JSON               | Intermediate data format    |

## 4. Workflow Nodes

### 4.1 CSV Upload

**Node:** CSV Upload  
**Type:** Form Trigger

Provides a form interface for uploading student enrollment data.

Configuration:

- Form Title: File Upload
- Form Description: Upload the student data
- Field Type: File

### 4.2 Extract from File

**Node:** Extract from File

Extracts structured records from the uploaded CSV file.

Configuration:

- Binary Property Name: `File_Upload`

Output: JSON student records.

### 4.3 Basic LLM Chain

**Node:** Basic LLM Chain

Uses AI to clean and standardize student information.

AI processing
