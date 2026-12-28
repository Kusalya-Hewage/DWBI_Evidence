\# Cube Definition



\## 1. Grain



One row in fact\_enrollment represents one student enrolled in one course during one academic term.



\## 2. Dimensions and Levels



\- \*\*Date Dimension:\*\* Academic Year → Semester

\- \*\*Student Dimension:\*\* Student

\- \*\*Course Dimension:\*\* Course



\## 3. Measure



The measure is `enrollment\_count`. It represents the number of enrollments in each cube cell.



\## 4. Additivity



`enrollment\_count` is an additive measure. It can be summed across the dimensions.



For example, enrollments can be calculated by semester, academic year, student or course.



\## 5. Aggregation



The measure is aggregated using `SUM(enrollment\_count)`.



The SQL `ROLLUP` operation provides semester-level totals, academic-year subtotals and the grand total.

