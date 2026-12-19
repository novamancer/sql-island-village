# SQL coverage map (SQL 101 and 102)

Checked 2026-12-19 against a standard intro curriculum. Status: **Built** = playable now. **Planned** = on Amelia's ladder. **Gap** = not on the ladder yet (proposed home in brackets).

## SQL 101
| Topic | Status | Where |
|---|---|---|
| SELECT, *, choosing columns | Built | Era 0, day 1 |
| WHERE with =, >, < | Built | Era 1, day 2 |
| AND, OR, <>, >=, <= | Built (added Dec 19) | Era 1, day 2 |
| ORDER BY, ASC/DESC, LIMIT | Built | Era 2, days 3–4 |
| DISTINCT | Built | Era 2, day 5 |
| COUNT, SUM, AVG, MIN, MAX | Built | Era 3, days 6–7 |
| Column aliases (AS), arithmetic in SELECT | Built (added Dec 19) | Era 3, day 7 |
| Exploring an unknown table (peek with LIMIT, count rows) | Built, grows each era | Days 4, 5, 6 |
| LIKE, IN, NOT IN, BETWEEN | Built (Dec 19) | Era 6, days 13–14 |
| IS NULL, IS NOT NULL, COUNT(column), COALESCE | Built (Dec 19) | Era 6, day 15 |
| UPPER, LOWER, LENGTH | Built (Dec 19) | Era 6, day 14 |
| Looking around an unknown database (sqlite_master, PRAGMA table_info) | Built (Dec 19) | Era 6, day 15 |
| UPDATE ... WHERE (and without WHERE) | Planned | Era 4 |
| INSERT, DELETE (with preview, Keep or Undo) | Built (Dec 19) | Era 5, days 10–11 |
| LIKE, IN, BETWEEN, IS NULL / IS NOT NULL | Built (Dec 19) | Era 6 |
| NOT, and NULL traps (NULL in <>, COUNT(col) vs COUNT(*)), COALESCE | Folded in | (Era 6) |
| INNER JOIN, table aliases | Built (days 16-17, era 7) | Era 7 |
| LEFT JOIN ("who has no job?"), anti-join | Built (day 16, era 7) | Era 7 |
| GROUP BY, HAVING, COUNT(DISTINCT) | Built (days 18-19, era 8) | Era 8 |

## SQL 102
| Topic | Status | Where |
|---|---|---|
| Subqueries (one value, IN (SELECT ...), EXISTS) | Built (day 20, era 9) | Era 9 |
| CASE (labels, with GROUP BY) | Built (day 21, era 9) | Era 9 |
| Joining three tables; self-join | Built (day 17, era 7) | Era 7 |
| UNION, UNION ALL | Built (day 21, era 9) | Era 9 |
| CREATE TABLE, data types | Built (Dec 19) | Era 5, day 12 |
| PRIMARY KEY, NOT NULL, UNIQUE | Built (Dec 19); DEFAULT still to come | Era 5, day 12 |
| Foreign keys (named), how tables link, normalization (explained) | Built (days 16-17, era 7); FOREIGN KEY syntax not typed | Era 7 |
| ALTER TABLE, DROP TABLE | Folded in, not built yet | (Era 5, a later day) |
| Transactions (BEGIN, COMMIT, ROLLBACK) | Built (Dec 19): every change is Keep (COMMIT) or Undo (ROLLBACK) | Era 4 onward |
| Exploring a schema (sqlite_master, PRAGMA table_info) | Built (day 15, era 6) | Era 6 |
| Views | Built (day 23, era 10): CREATE VIEW tidy_ledger and a query on it | Era 10 |
| Indexes | Explained only if a later round adds it | (Era 10 follow-up) |
| CTEs (WITH), window functions | Open question for Amelia | (Era 10 sandbox suggested) |
| String functions (UPPER, LOWER, LENGTH, TRIM, SUBSTR, REPLACE, ||) and ABS | Built (days 14 and 22) | Eras 6 and 10 |
| Date functions | Folded in, not built yet | (Era 6 follow-up) |
| Data cleaning (duplicates, NULLs, typos, case) | Built (days 22-23, era 10) | Era 10 |

## Decision (Dec 19)
Chosen: fold every gap into the existing eras, no new era.

Fold every gap into the era where the village already needs it, with no new eras, so her ladder and order stay as they are. Era 5 grows a new table (a jobs board) the way real ones are made, era 7 explains the keys that make joins work, and era 10 asks for all of it on an unfamiliar island.
