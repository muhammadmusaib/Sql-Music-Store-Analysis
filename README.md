# 🎵 Music Store Analysis using PostgreSQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-FF6F00?style=for-the-badge&logo=databricks&logoColor=white)

> **A comprehensive SQL-based data analysis project exploring business insights from a relational music store database using advanced PostgreSQL techniques.**

---

## 📌 Project Objective

The goal of this project is to analyze a **Music Store database** using **PostgreSQL** to uncover meaningful business insights — such as top-performing customers, best-selling genres, highest-revenue cities, and popular artists. This project simulates real-world data analyst tasks by solving business problems across three difficulty levels using structured SQL queries.

---

## 🗄️ Database Overview

The database consists of **11 interconnected relational tables** that together represent the complete ecosystem of a digital music store:

| Table | Description |
|---|---|
| `customer` | Customer personal and contact details |
| `invoice` | Sales transaction headers |
| `invoice_line` | Line-item details for each invoice |
| `track` | Individual music tracks |
| `album` | Albums grouping multiple tracks |
| `artist` | Music artists and bands |
| `genre` | Music genre classifications |
| `playlist` | User-created playlists |
| `playlist_track` | Many-to-many relationship between playlists and tracks |
| `employee` | Store employee records and hierarchy |
| `media_type` | Audio format types (e.g., MP3, AAC) |

> Understanding the **relationships between entities** — such as customers → invoices → tracks → albums → artists — is fundamental to writing efficient, meaningful queries and extracting accurate business intelligence.

---

## 🛠️ Technologies Used

- **PostgreSQL** — Relational database management system used for storing and querying data
- **SQL** — Primary language for data extraction, transformation, and analysis
- **pgAdmin** — GUI tool used for database restoration, schema visualization, and query execution

---

## 💡 Skills Demonstrated

- ✅ **Joins** — INNER, LEFT joins across multiple related tables
- ✅ **Aggregate Functions** — `SUM()`, `COUNT()`, `AVG()`, `MAX()`
- ✅ **GROUP BY** — Grouping data for category-level analysis
- ✅ **ORDER BY** — Sorting results for ranking and prioritization
- ✅ **Subqueries** — Nested queries for filtering and derived logic
- ✅ **Common Table Expressions (CTEs)** — Modular, readable query structures using `WITH` clauses
- ✅ **Window Functions** — `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()` for advanced analytics
- ✅ **Ranking Functions** — Identifying top performers within partitions
- ✅ **Business Problem Solving** — Translating business questions into structured SQL queries
- ✅ **Data Analysis** — Deriving actionable insights from raw relational data

---

## 🎓 Key Learning Outcomes

By completing this project, the following skills were strengthened and applied in a real-world analytical context:

- 📊 **Translating business questions into SQL logic** — breaking down vague requirements into precise, structured queries
- 🔗 **Multi-table joins** — navigating complex relational schemas to extract joined insights
- 🪟 **Window functions** — applying `ROW_NUMBER()` and `RANK()` to handle ties and perform partition-level analysis
- 🧩 **CTEs for modular query design** — improving query readability and maintainability
- 📈 **Aggregation and grouping strategies** — summarizing transactional data into meaningful KPIs
- 🌍 **Country-level segmentation** — identifying geographic patterns in customer behavior and revenue
- 🏆 **Ranking and top-N analysis** — surfacing top customers, genres, artists, and cities efficiently

---

## ⚠️ Important Note — PostgreSQL Compatibility

> **This database dump is specifically designed for PostgreSQL.**

The database file begins with the header `PGDMP`, which indicates it is a **PostgreSQL custom dump file**. Attempting to import it into **MySQL** or **MySQL Workbench** will result in errors due to format incompatibility.

---

## ✅ Conclusion

This **Music Store Analysis** project demonstrates the ability to work with real-world relational databases and solve business problems using structured SQL. From basic filtering to advanced window functions and CTEs, this project covers a wide spectrum of SQL capabilities relevant to a **Data Analyst** role.

The project reinforced:
- 🔍 **SQL querying skills** — writing clean, optimized, and readable queries
- 🧠 **Analytical thinking** — approaching business problems with a data-driven mindset
- 🗃️ **Database management** — understanding schema design, entity relationships, and data integrity
- 📋 **Reporting & insights** — translating query outputs into actionable business intelligence

---
---

<div align="center">

⭐ **If you found this project helpful, please consider giving it a star!** ⭐

</div>
