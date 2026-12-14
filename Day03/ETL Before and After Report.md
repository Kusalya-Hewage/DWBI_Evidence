\# Day 3 – ETL Before and After Report



\## 1. Before Cleaning



The original enrollment dataset contained:



\- Total records: 78

\- Duplicate records based on enrollment grain: 5

\- Missing student emails: 6

\- Missing nationalities: 4

\- Missing instructor names: 3

\- Missing grades: 18

\- Invalid enrollment dates: 1

\- Inconsistent semester formats.

\- Different text formats and data inconsistencies.



The student registry dataset contained 22 records, including duplicate student records.



\## 2. After Cleaning and Transformation



After performing the ETL process:



\- Duplicate enrollment records were removed.

\- Total enrollment records were reduced from 78 to 73.

\- Student names and email addresses were standardized.

\- Semester formats were standardized.

\- Academic year formats were corrected.

\- Invalid enrollment date was repaired.

\- Student registry duplicate records were removed (22 to 21).

\- Student registry data was integrated using a LEFT JOIN.

\- Missing registry information was labelled as "Unknown" where applicable.

\- Grade and credit values were checked for invalid entries.



\## 3. Before and After Summary



| Description | Before | After |

|---|---:|---:|

| Enrollment records | 78 | 73 |

| Duplicate enrollment records | 5 | 0 |

| Registry records | 22 | 21 |

| Invalid enrollment dates | 1 | 0 |

| Final dataset columns | 15 | 24 |



\## 4. Final Output



\- Output file: enrollments\_conformed.csv

\- Total rows: 73

\- Total columns: 24

\- Unknown campus records: 11



\## 5. Conclusion



The ETL process improved the quality, consistency, and structure of the enrollment data. Duplicate records were removed, inconsistent values were standardized, and student registry information was integrated. The final conformed dataset is ready for further data warehouse processing.

