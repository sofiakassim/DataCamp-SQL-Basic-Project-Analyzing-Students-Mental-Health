# Project: Analysing Student's Mental Health (SQL Beginner)
https://www.datacamp.com/datalab/w/43eb5905-a0d5-48b7-bb36-038a942086b8/edit
# Does going to university in a different country affect your mental health? 
A Japanese international university surveyed its students in 2018 and published a study the following year that was approved by several ethical and regulatory boards.
The study found that international students have a higher risk of mental health difficulties than the general population, and that social connectedness (belonging to a social group) and acculturative stress (stress associated with joining a new culture) are predictive of depression.
# Explore the `students` data using PostgreSQL 
To find out if you would come to a similar conclusion for international students and see if the length of stay is a contributing factor.
Here is a data description of the columns you may find helpful.

| Field Name    | Description                                      |
| ------------- | ------------------------------------------------ |
| `inter_dom`     | Types of students (international or domestic)   |
| `japanese_cate` | Japanese language proficiency                    |
| `english_cate`  | English language proficiency                     |
| `academic`      | Current academic level (undergraduate or graduate) |
| `age`           | Current age of student                           |
| `stay`          | Current length of stay in years                  |
| `todep`         | Total score of depression (PHQ-9 test)           |
| `tosc`          | Total score of social connectedness (SCS test)   |
| `toas`          | Total score of acculturative stress (ASISS test) |

```
-- Run this code to view the data in students
SELECT * 
FROM students;
```
```text
    inter_dom region  gender  ... alone_bi  others_bi  internet_bi
0       Inter    SEA    Male  ...       No         No           No
1       Inter    SEA    Male  ...       No         No           No
2       Inter    SEA    Male  ...       No         No           No
3       Inter     EA  Female  ...       No         No           No
4       Inter     EA  Female  ...       No         No           No
..        ...    ...     ...  ...      ...        ...          ...
281                           ...                                 
282                           ...                                 
283                           ...                                 
284                           ...                                 
285                           ...                                 

[286 rows x 50 columns]
```


```
-- Start coding here...
SELECT                      stay,
     ROUND(COUNT(*),2)   AS count_int,
     ROUND(AVG(todep),2) AS average_phq,
     ROUND(AVG(tosc),2)  AS average_scs,
     ROUND(AVG(toas),2)  AS average_as
FROM students
	WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC
LIMIT 9;
```

```text
   stay  count_int  average_phq  average_scs  average_as
0    10        1.0        13.00        32.00       50.00
1     8        1.0        10.00        44.00       65.00
2     7        1.0         4.00        48.00       45.00
3     6        3.0         6.00        38.00       58.67
4     5        1.0         0.00        34.00       91.00
5     4       14.0         8.57        33.93       87.71
6     3       46.0         9.09        37.13       78.00
7     2       39.0         8.28        37.08       77.67
8     1       95.0         7.48        38.11       72.80
```
# Personal Summary
1. Getting in tune with the order of sql query SELECT, FROM, WHERE, GROUP BY, ORDER BY, LIMIT.
2. Using Aggregate functions like AVG and COUNT.
3. Using Alias.
4. Using GROUP BY since there are aggregate functions.
5. Filtering for international students.
6. Sorting the entries in descending order and adding LIMIT for only 9 ENTRIES.
7. Running code multiple times to fix issues with misspelling and function.
