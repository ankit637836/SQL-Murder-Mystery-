# 🔍 SQL Murder Mystery — Full Investigation Walkthrough

<div align="center">

![SQL](https://img.shields.io/badge/Language-SQL-58a6ff?style=for-the-badge&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Case-Solved-39d353?style=for-the-badge)
![Challenge](https://img.shields.io/badge/Source-Knight%20Lab-bc8cff?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-e3b341?style=for-the-badge)

**A complete SQL detective investigation — from a cold crime scene report to unmasking the true villain.**

[📄 View Full Walkthrough (HTML)](https://ankit637836.github.io/SQL-Murder-Mystery/sql_mystery.html) · [🔗 Original Challenge](https://mystery.knightlab.com/) · [💼 My LinkedIn](https://www.linkedin.com/in/ankit-80062b1b9/) · [🐙 My GitHub](https://github.com/ankit637836/)

</div>

---

## 📖 About the Challenge

> *"A crime has taken place and the detective needs your help."*

The **SQL Murder Mystery** is an interactive puzzle created by **Northwestern University Knight Lab** that teaches SQL through a noir detective story. You're given a city, a crime type, and a date — and must query a relational database to find the killer using nothing but SQL.

🌐 Play it yourself at: [mystery.knightlab.com](https://mystery.knightlab.com/)

---

## 🗂️ Repository Structure

```
sql-murder-mystery/
│
├── sql_mystery.html       # Full styled walkthrough (open in browser)
├── sql_mystery.pdf        # Printable PDF version
└── README.md              # You are here
```

---

## 🧩 The Investigation — Overview

| Step | Goal | Key Table(s) |
|------|------|--------------|
| 01 | Retrieve the crime scene report | `crime_scene_report` |
| 02 | Identify the two witnesses | `person` |
| 03 | Read witness interview transcripts | `interview` |
| 04 | Cross-reference gym, license plate & check-in data | `get_fit_now_member`, `drivers_license`, `get_fit_now_check_in` |
| 05 | Interview the murderer | `interview` |
| 06 | Uncover the mastermind (optimized single query) | `person`, `drivers_license`, `facebook_event_checkin` |

---

## 🔎 Key Clues Uncovered

<details>
<summary><b>Part 1 — Finding the Murderer</b> (click to expand)</summary>

- Crime occurred on **Jan 15, 2018** in **SQL City**
- Two witnesses identified from the crime scene report
- Witness 1 (Morty Schapiro): Saw a man with a **"Get Fit Now Gym"** bag, membership starting with **"48Z"**, **gold member**, car plate containing **"H42W"**
- Witness 2 (Annabel Miller): Recognized the killer from the gym on **January 9th**
- Cross-referencing all clues led to a single suspect

```sql
-- Gold gym members with membership ID starting "48Z" who checked in on Jan 9
SELECT gc.membership_id, gm.person_id, gm.name
FROM   get_fit_now_check_in gc
JOIN   get_fit_now_member gm ON gc.membership_id = gm.id
WHERE  gc.check_in_date = 20180109
  AND  gm.id LIKE "48Z%"
  AND  gm.membership_status = "gold"
```

**🎯 Murderer identified: Jeremy Bowers**

</details>

<details>
<summary><b>Part 2 — The Real Villain</b> (click to expand)</summary>

Jeremy Bowers' interview revealed his employer:
- A **wealthy woman** with **red hair**
- Drives a **Tesla Model S**
- Height **5'5"–5'7"**
- Attended the **SQL Symphony Concert 3 times in December 2017**

```sql
-- Single optimized query to find the mastermind
SELECT  p.name
FROM    person p
JOIN    facebook_event_checkin fc ON p.id = fc.person_id
JOIN    drivers_license dl        ON p.license_id = dl.id
WHERE   dl.gender     = "female"
  AND   dl.hair_color = "red"
  AND   dl.car_make   = "Tesla"
  AND   dl.car_model  = "Model S"
  AND   dl.height BETWEEN 65 AND 67
  AND   fc.event_name = "SQL Symphony Concert"
  AND   fc.date LIKE  "201712%"
GROUP BY fc.person_id
HAVING   COUNT(fc.person_id) = 3
```

**💰 Mastermind identified: Miranda Priestly** (Annual income: $310,000)

</details>

---

## 💡 SQL Concepts Demonstrated

- `SELECT`, `WHERE`, `ORDER BY`, `LIMIT` — basic filtering and sorting
- `LIKE` — pattern matching on strings
- `JOIN` — combining data across multiple related tables
- `GROUP BY` + `HAVING` — aggregation with conditional filtering
- `COUNT()` — aggregate function for frequency analysis
- `BETWEEN` — range filtering
- Multi-table JOIN chaining to answer complex questions in a single query

---

## 🗃️ Database Schema (Simplified)

```
crime_scene_report          person
──────────────────          ──────────────────────────
date                        id
type                        name
description                 license_id ──────────────────────────────────┐
city                        address_number                                │
                            address_street_name                           │
                            ssn ──────┐                                   │
                                      │                          drivers_license
interview                   income    │                          ──────────────
──────────────              ──────────│──                        id  ◄──────────┘
person_id                   ssn  ◄────┘                          age
transcript                  annual_income                        height
                                                                 gender
get_fit_now_member                                               hair_color
──────────────────          get_fit_now_check_in                 car_make
id ◄────────────────────── membership_id                         car_model
person_id                   check_in_date                        plate_number
name                        check_in_time
membership_start_date       check_out_time          facebook_event_checkin
membership_status                                   ──────────────────────
                                                    person_id
                                                    event_id
                                                    event_name
                                                    date
```

---

## 📌 How to View the Walkthrough

**Option 1 — Browser (recommended)**
```
Download sql_mystery.html → Open in any browser
```

**Option 2 — GitHub Pages**

If GitHub Pages is enabled for this repo, the full styled walkthrough is live at:
```
https://ankit637836.github.io/SQL-Murder-Mystery/sql_mystery.html
```

**Option 3 — PDF**
```
Download sql_mystery.pdf → open with any PDF reader
```

---

## 👤 Author

<div align="center">

**Ankit**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankit-80062b1b9/)
[![GitHub](https://img.shields.io/badge/GitHub-bc8cff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ankit637836/)
[![Website](https://img.shields.io/badge/Website-39d353?style=for-the-badge&logo=googlechrome&logoColor=white)](#)

</div>

---

## 🙏 Credits

- Challenge designed by **Northwestern University Knight Lab**
- Play the original puzzle at [mystery.knightlab.com](https://mystery.knightlab.com/)
- Database schema and story © Knight Lab

---

<div align="center">
<sub>⭐ If you found this walkthrough helpful, consider starring the repo!</sub>
</div>
