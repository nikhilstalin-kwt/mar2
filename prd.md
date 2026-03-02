Product Requirements Document (PRD)
Project Title: CSE Internship Scraper & Export Tool (Google Colab Version)
1. Overview

The CSE Internship Scraper is a Python-based automation tool built to run in Google Colab that extracts relevant internship listings from:

https://infopark.in/companies/job-search

The system filters internships suitable for BTech CSE students using predefined technical keywords and exports structured results into a CSV file for further review and manual application.

This tool does not auto-apply, but focuses on intelligent filtering and data extraction.

2. Objectives
Primary Objective

Automatically collect and export relevant CSE internships into a structured CSV file.

Secondary Objectives

Reduce manual searching time

Improve internship discovery efficiency

Extract contact details (email + phone if available)

Create a reusable scraping workflow in Colab

3. Target Users

BTech CSE students

Students searching for technical internships

Entry-level developers seeking opportunities

4. Problem Statement

Students currently:

Manually browse job listings

Open each listing individually

Check relevance manually

Copy details manually into spreadsheets

This process is:

Time-consuming

Error-prone

Inefficient

The tool automates discovery and filtering.

5. Scope
In Scope

Scrape internship listings

Filter based on:

“Intern” keyword

CSE technical keywords

Extract:

Company Name

Job Title

Location (if available)

Email (if available)

Phone Number (if available)

Job Link

Export results into:

internships.csv
Out of Scope

Automatic job applications

Auto-email sending

Resume uploads

Account login automation

6. Functional Requirements
FR1: Website Scraping

The system shall fetch job listings from the target URL.

Must handle dynamic content if present.

FR2: Internship Filtering

A listing must:

Contain the word “intern” (case insensitive)

Contain at least one of the predefined CSE keywords

FR3: Keyword Matching

The system must filter based on:

Python
Java
C++
Web Development
React
Node.js
AI / ML
Machine Learning
Data Science
Software Developer
Backend
Frontend
DevOps
Cloud
FR4: Data Extraction

For each relevant internship, extract:

Field	Description
Company Name	Hiring organization
Job Title	Internship title
Location	Job location (if available)
Email	Extract via regex
Phone	Extract via regex
Job Link	Direct link to posting
FR5: CSV Export

Save results into internships.csv

Include column headers

Overwrite file on new run

Display number of records saved

7. Non-Functional Requirements
NFR1: Environment

Must run in Google Colab

No local Chrome dependency required

NFR2: Performance

Should complete execution within 1–2 minutes

Handle at least 100 listings

NFR3: Reliability

Should not crash if:

Email not found

Phone not found

Location missing

NFR4: Maintainability

Code must be modular:

fetch_data()

filter_jobs()

extract_contact_info()

export_csv()

8. Technical Architecture
Tech Stack
Component	Technology
Language	Python
Environment	Google Colab
Scraping	requests / BeautifulSoup
Dynamic Content (if needed)	Selenium (headless)
Data Handling	pandas
Regex Extraction	re module
Export	CSV via pandas
9. High-Level Workflow
Start
   ↓
Fetch Job Page
   ↓
Parse HTML
   ↓
Identify Job Listings
   ↓
Filter "Intern" + CSE Keywords
   ↓
Extract Email & Phone via Regex
   ↓
Store Data in List
   ↓
Convert to DataFrame
   ↓
Export internships.csv
   ↓
End
10. Regex Patterns
Email Pattern
[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+
Phone Pattern
(\+?\d[\d\s-]{8,}\d)
11. Risks & Mitigation
Risk	Mitigation
Website structure changes	Make selectors flexible
Dynamic JS rendering	Use Selenium if required
Missing contact info	Store “Not Found”
Pagination not handled	Add loop support
12. Future Enhancements

Add pagination handling

Add duplicate detection

Add scheduling (daily scraping)

Add keyword customization input

Add email draft generation

Add dashboard view in Colab

13. Success Metrics

≥ 90% accurate filtering of relevant internships

CSV generated successfully

Correct extraction of contact details where available

No runtime crashes

14. Deliverables

Google Colab notebook

Python scraping script

Generated internships.csv

Documentation comments in code

🎯 Final Product Outcome

A reusable internship discovery tool that:

Automatically finds relevant CSE internships

Extracts structured data

Saves time

Improves application efficiency