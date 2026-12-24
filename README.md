# Student Performance Analysis

## Goal
Explore which factors are linked to final maths grades (G3, scored 0 to 20).

## Data
Student Performance dataset (P. Cortez), UCI Machine Learning Repository,
CC BY 4.0. File used: student-mat.csv (395 students, 33 columns).

## Tools
Excel: data import, pivot tables, pivot charts. GitHub.

## Findings

### 1. Study time
Students studying over 5 hours a week scored about 1.2 points higher
than those studying 5 hours or less. The higher study groups are smaller.

![Study time chart](studytime.png)

### 2. Absences
With zero grades excluded, average grades fell from 12.0 (0-4 absences)
to 9.2 (15-19 absences). All students with a zero grade had no recorded
absences, so I compared results with and without them.
Groups with 20+ absences are omitted from the chart because they are very
small and showed no clear pattern.

![Absences chart](absences.png)

### 3. Past failures
Students with no past failures averaged 11.3, compared with 8.1 for one
failure and 5.7 for three. The groups with two or three failures are small.

![Failures chart](failures.png)

## Recommendation
Schools could check in early with students who have past failures or
rising absences.

## Limitations
These are links, not proof of cause. The data comes from two Portuguese
schools (maths course), and the reason for zero grades is not stated.
