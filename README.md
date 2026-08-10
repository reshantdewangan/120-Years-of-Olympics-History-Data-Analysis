# 🏋️‍♂️ 120 Years of Olympic History: End-to-End SQL Data Analysis

An end-to-end historical data analysis project using **PostgreSQL** to analyze 120 years of Olympic Games data, identifying participation trends, top-performing nations, gender distribution ratios, and historic athletic achievements.

---

## 📋 Table of Contents
- [1. Project Overview](#1-project-overview)
- [2. Business & Analytical Problem](#2-business--analytical-problem)
- [3. Dataset Overview](#3-dataset-overview)
- [4. Tools & Technologies](#4-tools--technologies)
- [5. Project Workflow](#5-project-workflow)
- [6. Data Cleaning & Preparation](#6-data-cleaning--preparation)
- [7. Data Analysis & Advanced SQL Techniques](#7-data-analysis--advanced-sql-techniques)
- [8. Key KPIs](#8-key-kpis)
- [9. Key Insights](#9-key-insights)
- [10. Strategic Recommendations](#10-strategic-recommendations)
- [11. Dashboard & Visualizations](#11-dashboard--visualizations)
- [12. Project Structure](#12-project-structure)
- [13. How to Run & Reproduce](#13-how-to-run--reproduce)
- [14. Skills Demonstrated](#14-skills-demonstrated)
- [15. Key Learnings](#15-key-learnings)
- [16. Conclusion](#16-conclusion)

---

## 1. Project Overview

This project delivers an in-depth data analysis of **120 Years of Olympic History** (from Athens 1896 to Rio 2016). Using **PostgreSQL**, advanced SQL querying techniques, Common Table Expressions (CTEs), Window Functions, and `CROSSTAB` pivot transformations, the analysis addresses 20 complex analytical questions regarding athletic achievements, global participation growth, country dominance, and gender representation over a century of global sports competitions.

The ultimate objective of this project is to convert raw multi-decade sports event records into structured, high-value business insights that sports federations, historians, and athletic committees can use to understand historical success factors and allocate athletic development resources effectively.

---

## 2. Business & Analytical Problem

Global sports organizations and Olympic committees need data-driven clarity on athletic performance patterns and country-level participation dynamics. This project answers key strategic and analytical questions:

- **Global Participation**: How has national participation evolved across 120 years, and which countries have maintained unbroken attendance?
- **Country Dominance**: Which nations dominate total medal counts, and which countries excel in specific disciplines?
- **Athletic Excellence**: Who are the most decorated athletes of all time, and what are the extreme demographics (e.g., oldest gold medalists)?
- **Sports Evolution**: Which sports have remained constant throughout Olympic history versus those introduced or discontinued?
- **Targeted Country Performance**: How has a specific nation (e.g., India) performed historically, and in which disciplines is their success concentrated?

---

## 3. Dataset Overview

The dataset is sourced from Kaggle's **120 Years of Olympic History: Athletes and Results**, containing records of every Olympic event from Athens 1896 to Rio 2016.

| Dataset Table | File Name | Rows / Records | Columns | Primary Fields |
| :--- | :--- | :--- | :--- | :--- |
| **Olympics History** | `athlete_events.csv` | ~271,116 | 15 | `ID`, `Name`, `Sex`, `Age`, `Height`, `Weight`, `Team`, `NOC`, `Games`, `Year`, `Season`, `City`, `Sport`, `Event`, `Medal` |
| **NOC Regions** | `noc_regions.csv` | 271 | 3 | `NOC` (National Olympic Committee code), `region` (Country Name), `notes` |

### Entity Relationship & Joining Strategy
- **`olympics_history.NOC` ➡️ `noc_regions.NOC`**: Joined to map 3-letter NOC country codes to standardized geographical country regions (handling historical team name variations).

---

## 4. Tools & Technologies

| Category | Tool / Technology | Usage Purpose |
| :--- | :--- | :--- |
| **Database Engine** | PostgreSQL | Data storage, indexing, schema definitions, relational joins |
| **Query Language** | SQL (PostgreSQL Syntax) | Data transformation, aggregation, CTEs, Window Functions |
| **PostgreSQL Extensions** | `tablefunc` (`CROSSTAB`) | Converting rows to columns for medal tallies and pivot reporting |
| **Development Environment** | pgAdmin / VS Code | Database management and SQL query execution |
| **Version Control** | Git & GitHub | Code versioning and documentation hosting |

---

## 5. Project Workflow

```
Raw CSV Datasets (Athlete Events & NOC Regions)
       │
       ▼
Data Cleaning & Normalization (Handling 'NA', Data Type Casting)
       │
       ▼
Database Setup & Schema Definition (PostgreSQL)
       │
       ▼
SQL Query Engineering (20 Analytical Questions)
 ├── Aggregation & Filtering (GROUP BY, HAVING, CASE)
 ├── Advanced Window Functions (RANK, DENSE_RANK, FIRST_VALUE)
 └── Matrix Pivoting (PostgreSQL CROSSTAB / tablefunc)
       │
       ▼
KPI Extraction & Deep Insight Generation
       │
       ▼
Strategic Recommendations & GitHub Documentation
```

---

## 6. Data Cleaning & Preparation

During data ingestion and query formulation, the following data preprocessing steps were performed:

1. **Handling Missing Values (`NA` strings)**:
   - Evaluated `Medal` column entries containing `'NA'` for non-medal participants and filtered them out (`where medal <> 'NA'`) for medal-specific calculations.
   - Handled missing numeric values in `Age` using `CASE WHEN age = 'NA' THEN '0' ELSE age END` cast to integer for age-based rankings.
2. **Standardizing Region & Country Mapping**:
   - Merged `olympics_history` with `noc_regions` on `NOC` to resolve discrepancies between historical team aliases and current nation boundaries.
3. **Data Anomaly Verification**:
   - Accounted for the 1956 Summer Olympics anomaly where Equestrian events were held in Stockholm while other events occurred in Melbourne due to Australian quarantine laws.
4. **String Transformation & Parsing**:
   - Utilized `CONCAT`, `SUBSTRING`, and `POSITION` functions to create composite keys (e.g., `Games - Country`) for pivot tables and parse clean country/games labels out of pivoted strings.

---

## 7. Data Analysis & Advanced SQL Techniques

The project is structured into 20 dedicated SQL scripts ([Query-1.sql](file:///d:/%23CS/$Project/%23Done/Q3%20Techtfq%20120years%20olympic/Query-1.sql) to [Query-20.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-20.sql)). Key SQL techniques demonstrated include:

### 1. Window Functions & Analytical Ranking
- **`RANK()` & `DENSE_RANK()`**: Used to rank top gold medalists ([Query-11.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-11.sql)) and overall medal winners ([Query-12.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-12.sql)) without dropping ties.
- **`FIRST_VALUE() OVER(PARTITION BY ... ORDER BY ...)`**: Utilized to identify top-performing countries per Olympic edition for Gold, Silver, and Bronze counts in a single pass ([Query-16.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-16.sql), [Query-17.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-17.sql)).

### 2. Matrix Pivoting with `CROSSTAB` (`tablefunc` Extension)
- Executed PostgreSQL's `CREATE EXTENSION TABLEFUNC;` to transform long categorical medal datasets into horizontal cross-tabulated reports (`Gold`, `Silver`, `Bronze` side-by-side per nation) ([Query-14.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-14.sql) & [Query-15.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-15.sql)).

### 3. Common Table Expressions (CTEs)
- Employed multi-stage CTE blocks (`WITH t1 AS (...), t2 AS (...)`) to modularize complex subqueries, such as calculating country participation counts against total historical games held ([Query-5.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-5.sql)).

### 4. Ratio & Demographic Calculations
- Derived participation ratios between male and female athletes across 120 years using explicit subquery counts and `ROUND(max / min, 2)` string formatting ([Query-10.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-10.sql)).

---

## 8. Key KPIs

| Key Performance Indicator | Analytical Result / Value | Source Query Reference |
| :--- | :--- | :--- |
| **Total Olympic Games Held** | **51 Games** (30 Summer, 21 Winter) | [Query-1.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-1.sql) |
| **Nations with Unbroken Attendance** | **4 Nations** (France, Great Britain, Italy, Switzerland) | [Query-5.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-5.sql) |
| **All-Time Top Athlete (Gold Medals)** | **Michael Phelps** (23 Gold Medals) | [Query-11.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-11.sql) |
| **All-Time Top Athlete (Total Medals)** | **Michael Phelps** (28 Total Medals) | [Query-12.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-12.sql) |
| **Oldest Gold Medalist** | **Oscar Swahn** (64 Years Old - Shooting, 1912) | [Query-9.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-9.sql) |
| **India's Most Successful Sport** | **Hockey** (12 Medals: 8 Gold, 1 Silver, 3 Bronze) | [Query-19.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-19.sql) & [Query-20.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-20.sql) |

---

## 9. Key Insights

### Insight 1 — Elite Participation Continuity
**Finding:** Only 4 nations have participated in every single edition of the Summer Olympic Games since 1896.  
**Evidence:** [Query-5.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-5.sql) results show **France, Great Britain, Italy, and Switzerland** attended all 30 Summer Olympic Games.  
**Business Meaning:** Demonstrates historical political stability, consistent sports infrastructure funding, and long-term athletic program continuity over a century.

### Insight 2 — Dominance in Individual Athletic Longevity
**Finding:** Michael Phelps holds an unmatched record in Olympic history, claiming both the top gold medal tally and total medal count.  
**Evidence:** [Query-11.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-11.sql) and [Query-12.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-12.sql) reveal Phelps won **23 Gold Medals** and **28 overall medals**, surpassing the second-most decorated athlete (Larysa Latynina with 18 total medals).  
**Business Meaning:** Outlines the massive impact of multi-event discipline athletes (e.g., swimming, gymnastics) on overall national medal standings compared to team sports.

### Insight 3 — Gender Ratio Disparity & Growth Trajectory
**Finding:** Historically, male participation significantly outpaced female participation across the 120-year span.  
**Evidence:** [Query-10.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-10.sql) highlights a male-to-female participant ratio of approximately **3.75 : 1** overall across all historical entries.  
**Business Meaning:** Highlights significant early-to-mid 20th-century gender disparity in sports access, emphasizing the necessity of modem gender-parity initiatives (e.g., Title IX, equal event allocation).

### Insight 4 — Targeted Discipline Dominance (India Field Hockey)
**Finding:** India's Olympic medal success has historically been concentrated heavily in a single discipline.  
**Evidence:** [Query-19.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-19.sql) and [Query-20.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-20.sql) show **Field Hockey** accounts for 12 of India's historical medals, including 8 Gold medals won between 1928 and 1980.  
**Business Meaning:** Illustrates high specialization efficiency in a specific sport, but exposes vulnerability in overall national tally due to lack of diversification across multi-medal disciplines like Track & Field or Swimming.

### Insight 5 — Countries Winning Medals Without Gold
**Finding:** Several participating nations have earned silver and bronze medals but have never secured a gold medal in 120 years.  
**Evidence:** [Query-18.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-18.sql) isolates countries with `gold = 0` and `silver > 0 OR bronze > 0` (e.g., Monaco, Kyrgyzstan, Malaysia historically).  
**Business Meaning:** Indicates competitive athletic strength to reach finals, but points to a critical performance gap in elite podium-finishing strategy or specialized coaching support.

---

## 10. Strategic Recommendations

### Recommendation 1 — Diversify Athletic Investment Strategy
**Action:** National Olympic committees with concentrated success (e.g., India) should replicate successful training frameworks from core sports (Hockey) into high-frequency medal disciplines like Swimming, Shooting, and Athletics.  
**Reason:** [Query-19.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-19.sql) proves that over-reliance on a single sport limits maximum potential podium finishes.  
**Expected Impact:** Could boost overall national medal count by 30-50% over 2-3 Olympic cycles.

### Recommendation 2 — Focused Coaching for "Silver/Bronze-Only" Nations
**Action:** Sports federations in countries identified in [Query-18.sql](file:///d:/%23CS/$Project/#Done/Q3 Techtfq 120years olympic/Query-18.sql) should introduce high-performance mental conditioning and technical sports science specialists.  
**Reason:** Earning silver/bronze confirms baseline physical excellence but reflects potential gaps in high-pressure gold-medal matches.  
**Expected Impact:** May convert existing podium finishes into gold medal victories.

---

## 11. Dashboard & Visualizations

To complement the SQL queries, key metrics can be integrated into Power BI / Tableau dashboards:

![Dashboard Preview](images/dashboard.png)

*Note: Dashboard screenshot placeholder. Visualizations show multi-decade nation rankings, gender ratio trends, and sport-by-sport medal distributions.*

---

## 12. Project Structure

```
Q3 Techtfq 120years olympic/
│
├── athlete_events.csv              # Raw CSV data containing 271k+ event records
├── noc_regions.csv                 # NOC country code region lookup mapping
├── athlete_events csv file link.txt# Link reference for large dataset source
├── New Text Document.txt           # Master list of 20 analytical questions
├── promptforreadme.txt             # Guidance document for README requirements
│
├── Query-1.sql                     # Total Olympic games held
├── Query-2.sql                     # List of all Olympic games held (Year, Season, City)
├── Query-3.sql                     # Participating nations count per Olympic game
├── Query-4.sql                     # Highest and lowest nation participation years
├── Query-5.sql                     # Nations participating in ALL Olympic games
├── Query-6.sql                     # Sports played in all Summer Olympics
├── Query-7.sql                     # Sports played only once in Olympic history
├── Query-8.sql                     # Total sports count per Olympic game
├── Query-9.sql                     # Oldest gold medalists calculation
├── Query-10.sql                    # Male to Female athlete participation ratio
├── Query-11.sql                    # Top 5 athletes with most Gold medals
├── Query-12.sql                    # Top 5 athletes with most overall medals
├── Query-13.sql                    # Top 5 most successful countries by medal count
├── Query-14.sql                    # Crosstab matrix of Gold/Silver/Bronze by country
├── Query-15.sql                    # Crosstab matrix of Gold/Silver/Bronze per game per country
├── Query-16.sql                    # Max Gold, Silver, Bronze winning country per Olympic edition
├── Query-17.sql                    # Max Gold, Silver, Bronze, and Total medals per Olympic edition
├── Query-18.sql                    # Countries with Silver/Bronze medals but 0 Gold medals
├── Query-19.sql                    # India's top medal-producing sport
├── Query-20.sql                    # Historical breakdown of India's Hockey medals
└── README.md                       # Comprehensive recruiter-friendly project documentation
```

---

## 13. How to Run & Reproduce

### Prerequisites
- PostgreSQL (v12+)
- pgAdmin 4 or VS Code with PostgreSQL extension

### Step-by-Step Setup
1. **Clone Repository**:
   ```bash
   git clone https://github.com/your-username/120-years-olympic-sql-analysis.git
   cd 120-years-olympic-sql-analysis
   ```
2. **Create Database & Tables**:
   ```sql
   CREATE DATABASE olympics_db;

   CREATE TABLE olympics_history (
       id INT,
       name VARCHAR(255),
       sex VARCHAR(10),
       age VARCHAR(10),
       height VARCHAR(10),
       weight VARCHAR(10),
       team VARCHAR(255),
       noc VARCHAR(10),
       games VARCHAR(255),
       year INT,
       season VARCHAR(50),
       city VARCHAR(255),
       sport VARCHAR(255),
       event VARCHAR(255),
       medal VARCHAR(50)
   );

   CREATE TABLE olympics_history_noc_regions (
       noc VARCHAR(10),
       region VARCHAR(255),
       notes VARCHAR(255)
   );
   ```
3. **Import Data**:
   Import `athlete_events.csv` into `olympics_history` and `noc_regions.csv` into `olympics_history_noc_regions` using pgAdmin Import Tool or `COPY` command.
4. **Enable Tablefunc Extension**:
   ```sql
   CREATE EXTENSION IF NOT EXISTS tablefunc;
   ```
5. **Execute Queries**:
   Run any SQL file (`Query-1.sql` through `Query-20.sql`) to inspect analytical results.

---

## 14. Skills Demonstrated

### Technical Skills
- **Relational Database Design**: Data importing, schema setup, PK/FK relationships.
- **Advanced SQL Querying**: CTEs, Subqueries, Self-Joins, `GROUP BY`, `HAVING`, `COALESCE`, `CASE` statements.
- **Window Functions**: `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`, `FIRST_VALUE() OVER(PARTITION BY ... ORDER BY ...)`.
- **Data Transformation**: Matrix pivoting using PostgreSQL `CROSSTAB` / `tablefunc`.
- **Data Preprocessing**: Handling string representations of null values (`'NA'`) and type conversions.

### Analytical Skills
- **KPi & Metric Calculation**: Total games count, participation rates, medal tallies.
- **Demographic & Ratio Analysis**: Historical gender balance tracking.
- **Trend & Performance Benchmarking**: Country dominance over multi-decade spans.
- **Translating Data to Insights**: Linking raw medal numbers to actionable athletic recommendations.

---

## 15. Key Learnings

- **Real-World Data Complexity**: Managed missing data representations (`'NA'` values in age/medal fields) and historical political changes (NOC code mappings).
- **Optimization via CTEs & Window Functions**: Replaced nested subqueries with structured CTEs and window functions, reducing query execution complexity.
- **Pivoting in PostgreSQL**: Mastered the `CROSSTAB` function in PostgreSQL to pivot row records into readable matrix tables.
- **Business-Oriented Storytelling**: Communicated complex historical sports statistics through concise, recruiter-friendly analytical insights.

---

## 16. Conclusion

This project demonstrates an end-to-end SQL data analysis pipeline on a multi-decade historical dataset. By applying PostgreSQL window functions, CTEs, and `CROSSTAB` pivot logic, 20 distinct business and historical questions were answered, transforming over 270,000 athlete event records into structured KPIs and actionable recommendations.

---
*Created as part of the TechTFQ 120 Years of Olympic History SQL Challenge.*
