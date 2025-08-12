# CVE Management System - Features Overview

This wiki demonstrates the key features of the **CVE Management System** using screenshots and descriptions.

---

## 1. Listing All CVE Records

Displays a table of all CVE records retrieved from the NVD API and stored in the database.  
![CVE Listed Page](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/CVE%20Listed%20Page.png)

---

## 2. Select Records Per Page (10 / 50 / 100)

Users can choose how many records to view per page via a dropdown selector.  

![Results Per Page](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/ResultsPerPage.png)

---

## 3. Sorting by Published & Last Updated Date

Records can be sorted in ascending/descending order by **Published Date** and **Last Modified Date**.  

![Sorting View 1](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/Sorting%20View.png)  
![Sorting View 2](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/Sorting%20View2.png)

---

## 4. Pagination Controls

Pagination dynamically adjusts based on selected number of records per page.  

![Pagination Page](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/Pagination%20Page.png)

---

## 5. Viewing CVE Details

Each CVE entry has a **Details** button or expandable section to view vulnerability information in detail.  

![Details Page](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/Detailspage.png)

---

## 6. Filtering CVE Records

The system provides **multiple filter options** that can be used individually or combined to refine the CVE search results.  

![Filters](https://github.com/Moulitharann/CVE-Management-System/blob/main/Images/Filters.png)

### 6.1 CVE ID Filter
- Search for a specific CVE record by entering its **CVE ID** (e.g., `CVE-2024-12345`).  
- Ideal for quickly locating a known vulnerability.
![Id filter](https://github.com/Moulitharann/CVE_NVD/blob/main/Images/FilterById.png)
---

### 6.2 Year Filter
- Filter records by **year** of publication.  
- Automatically matches the year from the **Published Date** field.  
- Example: Entering `2023` will only show CVEs published in 2023.
![Year Filter](https://github.com/Moulitharann/CVE_NVD/blob/main/Images/FilterByYear.png)
---

### 6.3 CVE Score Filter
- Filter based on the **CVSS Base Score** (0.0 to 10.0).  
- Useful for focusing on vulnerabilities of specific severity levels (e.g., 7.0+ for high severity).
![CVE Score Filter](https://github.com/Moulitharann/CVE_NVD/blob/main/Images/FilterByMinScore.png)
---

### 6.4 Last Modified (Days) Filter
- Show only CVEs **modified in the last N days**.  
- Example: Entering `30` will display CVEs that have been updated in the past month.
![last Modified](https://github.com/Moulitharann/CVE_NVD/blob/main/Images/FilterByLastNDays.png)
---

### 6.5 Clear Filters
- **Clear Filters** button instantly resets all filter fields.  
- Ensures the full CVE list is displayed again.
![Clear Filters](https://github.com/Moulitharann/CVE_NVD/blob/main/Images/Clear.png)