thara=# SELECT 'dim_student' AS table_name, COUNT(*) AS row_count FROM dim_student
thara-# UNION ALL SELECT 'dim_course', COUNT(*) FROM dim_course
thara-# UNION ALL SELECT 'dim_date', COUNT(*) FROM dim_date
thara-# UNION ALL SELECT 'fact_enrollment', COUNT(*) FROM fact_enrollment;
   table_name    | row_count
-----------------+-----------
 dim_student     |        20
 dim_course      |         7
 dim_date        |         4
 fact_enrollment |        73
(4 rows)


thara=# SELECT COUNT(*) AS facts_without_a_dimension_row
thara-# FROM fact_enrollment fe
thara-# LEFT JOIN dim_student ds ON ds.student_key = fe.student_key
thara-# LEFT JOIN dim_course dc ON dc.course_key = fe.course_key
thara-# LEFT JOIN dim_date dd ON dd.date_key = fe.date_key
thara-# WHERE ds.student_key IS NULL
thara-# OR dc.course_key IS NULL
thara-# OR dd.date_key IS NULL;
 facts_without_a_dimension_row
-------------------------------
                             0
(1 row)


