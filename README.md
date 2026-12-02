# SQLinitiation

A beginner-friendly, two-session SQL course for **Club informatique 01**. It uses **SQLite** and **DB Browser for SQLite**, works **fully offline**, and includes hands-on exercises with step-by-step solutions.

> 🇫🇷 The course material itself is written in **French**.

---

## 📖 About

SQLinitiation is a short introduction to SQL for people who have never written a query. It was designed to be **presented live** in a club session, with the presenter projecting the database and the participants answering on paper, in teams.

- No prior knowledge of databases required
- No internet connection needed during the sessions
- Every query comes with its expected result, so it can be displayed on a slide
- Games and team challenges to keep the group engaged

## 🗂️ Course content

### Session 1 — Discovering SQL (≈ 2 h 30)

File: [`cours_sql_seance1.md`](cours_sql_seance1.md)

| Topic | What you learn |
|---|---|
| Databases and SQL | What a database is, what SQL is used for |
| Vocabulary | Table, row, column, primary key, data types |
| `SELECT` | `FROM`, `WHERE`, `AND` / `OR`, `ORDER BY`, `LIMIT` |
| Modifying data | `INSERT`, `UPDATE`, `DELETE` |
| Aggregation | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` |
| Execution order | `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT` |

### Session 2 — Next-level SQL (≈ 2 h 30)

File: [`cours_sql_seance2.md`](cours_sql_seance2.md)

| Topic | What you learn |
|---|---|
| "Spot the error" challenge | Find the bug in 5 queries, including silent ones that run without any error |
| Several tables | Why we split data, foreign keys, link tables |
| Joins | `INNER JOIN`, `LEFT JOIN`, finding rows with no match using `IS NULL` |
| Conditional aggregation | `CASE WHEN` inside `SUM` / `COUNT` |
| Subqueries | In `WHERE`, with `IN` / `NOT IN`, and in `FROM` |
| Views | `CREATE VIEW`, reusing a query, simplifying and restricting what is shown |
| Final challenge | A team "club dashboard" that combines everything |

## 🧱 Sample database

The course uses a small database about a club:

```
 membres                 participations                 ateliers
┌────────────┐        ┌──────────────────┐        ┌───────────────┐
│ id  (PK)   │◄───────│ membre_id  (FK)  │        │ id  (PK)      │
│ prenom     │        │ atelier_id (FK)  │───────►│ titre         │
│ ville ...  │        │ note             │        │ theme, duree  │
└────────────┘        └──────────────────┘        └───────────────┘
```

| Table | Description |
|---|---|
| `membres` | The 10 members of the club (name, age, field of study, city, registration date) |
| `ateliers` | The workshops organized by the club |
| `participations` | Which member attended which workshop, with a satisfaction score from 1 to 5 |

## 🛠️ Requirements

- [DB Browser for SQLite](https://sqlitebrowser.org/dl/) (free)
- Or any SQLite client, such as the `sqlite3` command-line tool

Everything runs locally: once the tools are installed, **no internet connection is needed**.

## 🚀 Getting started

1. **Clone** this repository.
2. Open **DB Browser for SQLite** and create a new database, for example `club.db`.
3. Open the **Execute SQL** tab, then copy and run the creation script of the `membres` table (Session 1, part 3).
4. For Session 2, also run the creation script of the `ateliers` and `participations` tables (Session 2, part 2).
5. Click **Write Changes** (`Ctrl + S`) to save the database.
6. Follow the course files and try the exercises before looking at the solutions.

> 💡 **Optional:** to make SQLite check foreign keys, run `PRAGMA foreign_keys = ON;`. DB Browser for SQLite usually enables it by default.

## 🎤 Tips for presenters

- Test everything at home with the Wi-Fi turned **off** before the session.
- Prepare slides or printed sheets with the tables and expected results as a backup plan.
- Split the audience into **teams** and keep a score on the board during the challenges.
- Let participants **predict the result** before running a query.
- Show errors on purpose and read the messages together: it reassures beginners.

## 📁 Repository structure

```
SQLinitiation/
├── README.md
├── cours_sql_seance1.md    # Session 1: SQL basics
└── cours_sql_seance2.md    # Session 2: joins, subqueries, views
```

## 👩‍💻 Author

Created for **Club informatique 01**.

<!-- Add your name, contact or links here -->

## 📄 License

<!-- Choose a license (for example MIT or CC BY 4.0) and add it here -->
