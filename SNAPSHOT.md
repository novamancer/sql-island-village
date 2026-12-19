# SQL Island: project snapshot

**Next: Amelia's own first-play (FIRST-PLAY.md), then fix what she finds. New eras and SQL topics stay paused.**

Last refreshed: 2026-12-19 (Pacific), after era 10. The top sections below describe the game as it stands now; the dated rounds at the bottom are the history. Live game: https://novamancer.github.io/sql-island-village/
Repo: https://github.com/novamancer/sql-island-village (main branch, deployed by GitHub Pages)

## What's playable
A single-file web game (index.html, SQLite in the browser via sql.js, inlined). Installable as an app (manifest.webmanifest, icon-192/512.png, sw.js offline cache, prefix `sqli-`).

136 quests across 23 village days (eras 0 to 10 built):
- Placement quest (optional): passing skips the worked examples and sets help to Hints only.
- Era 0–1, days 1–2: SELECT, columns, WHERE (feed the hungry, blankets), AND, OR, <>.
- Era 2, The Lighthouse, days 3–5: ORDER BY, DESC, LIMIT (lamp keeper, restock), DISTINCT (a ship's `cargo` table).
- Era 3, The Storehouse, days 6–7: COUNT, SUM, AVG, MIN, MAX (storehouse wing), AS aliases, arithmetic.
- Era 4, Feeding Day, days 8–9: UPDATE ... SET ... WHERE, sums in SET, two columns at once, the UPDATE-without-WHERE lesson (Undo is the right answer), transactions: every change is a preview, then Keep (COMMIT) or Undo (ROLLBACK).
- Era 5, New Arrivals, days 10–12: INSERT, DELETE, CREATE TABLE jobs with PRIMARY KEY, NOT NULL and UNIQUE; two quests where the table's own rules refuse a row. Day 12 also ends with ALTER TABLE ... ADD COLUMN ... DEFAULT (on jobs), CREATE TABLE with DEFAULT (chores), an INSERT that leans on the DEFAULT, and DROP TABLE (every one a Keep/Undo preview).
- Era 6, Many Baskets, days 13–15: IN, NOT IN, BETWEEN, LIKE, LENGTH, UPPER, IS NULL, COUNT(column), COALESCE, and exploring an unknown database (sqlite_master, PRAGMA table_info). Day 15 also teaches dates: date(day, '+7 days'), strftime('%m', day), and counting days with julianday.
- Era 7, Two Tables, One Village, days 16–17: JOIN, nicknames, LEFT JOIN, anti-join, three-table join (foreign keys and normalization explained), self-join.
- Era 8, The Council Counts, days 18–19: GROUP BY (cargo piles per ship and item, piles over a join), MAX and the other aggregates per pile, WHERE before GROUP BY, ranking by COUNT(*), HAVING, all clauses together, COUNT(DISTINCT).
- Era 9, Questions Inside Questions, days 20–21: subqueries (one value, IN (SELECT ...), EXISTS), CASE labels (also with GROUP BY), UNION and UNION ALL; plus written practice: a second IN-subquery quest, NOT EXISTS, SUM over CASE.
- Era 10, The Open Sea, days 22–23: the storm-soaked `ledger` table (16 messy rows). Day 22 starts with written-from-scratch quests (no worked example): look at the ledger, find NULL and negative amounts, find duplicates with GROUP BY and HAVING. Then TRIM, SUBSTR, nested functions, REPLACE, `||` and ABS. Day 23 is the repair capstone, every step a Keep/Undo preview: delete duplicates (NOT IN with MIN(id)), tidy names (UPPER/LOWER/SUBSTR/TRIM), fix spelling (REPLACE and a plain UPDATE), ABS for flipped signs, COALESCE for blanks. Then a check with GROUP BY, CREATE VIEW tidy_ledger (a saved question, previewed and judged by what it shows), and a query on the view.
- Still to build: only what Lia and Amelia decide from the open design calls (and indexes, if a later round wants them explained).

## Tables on the island
villagers (id, name, job, hunger, energy) · stores (id, item, amount) · buildings (id, name, kind, built_day) · cargo (id, item, ship; arrives on day 5) · jobs (id, title, tool; she builds it on day 12) · workplaces (id, job, building; arrives on day 17).
Villagers: Drift (fisher), Marigold (farmer), Towers (builder), Onion (gatherer), Habit (elder), Boogaloo (child, job NULL); two newcomers (Khan, Reloaded) arrive by INSERT on day 10.

## How it teaches
- Real SQL only. Answers are judged by the rows returned (and against a hidden second island), never by wording.
- Two doors: build from tabbed pieces (Clauses / Tables / Columns / Values) or type, switchable anytime.
- Each run plays on the island: FROM lights the table's sign, WHERE greys out left-out villagers, ORDER BY numbers them, LIMIT cuts off, aggregates fold rows into one answer. A step list shows the order.
- Help shrinks by performance, per concept: worked example → last piece missing → shape only → blank. Each clean solve (no hint past the clue, at most one wrong try) removes a piece; asking for the full answer adds one back. Fast lane: "I know this one".
- Five-step hint ladder, only on request. "Help from Habit": Guided / Hints only / Off.
- Habit explains errors and quiet mistakes in plain words; raw engine errors are never shown.
- Notebook: side panel on wide screens, Notes sheet on phones; "Note it" copies any game text; kept separate from the save.
- Title screen: Begin / Continue / Start a new island.
- Correct answers get a clear moment: a "Solved!" stamp on the island and a "✓ Solved!" heading on Habit's card.
- The answer table sits directly under the FROM/WHERE/SELECT steps; Habit's lesson follows it.
- The piece tray opens on the group the current gap needs (and follows each gap); tabs are labelled as groups and the needed one pulses.

## Amelia's rulings so far
Hex-tile art; SELECT results send the helpers; time moves on "Next day" plus the "You've completed the day" prompt; sequel-named villagers; island name SQL Island; eras swapped (Lighthouse is era 2, Storehouse era 3); DISTINCT stays in era 2; both reflection upgrades approved (on-island query runs, performance-based help, placement quest); capstone approved (final era repairs storm-scrambled records); notebook approved; installable like Japanese Village.

## Open questions for Amelia
Game-design or taste calls only (how-to-teach-SQL questions are settled by mainstream education practice, per Lia's standing rule, Dec 19).
1. Notebook on phones: slide-up sheet (current) or always-visible strip under the island?
2. Raw engine errors in the final Open Sea era only, under Habit's explanation?
3. CTEs and window functions: add, or leave to free play?
4. Should Habit's worked examples stay locked when help is Off?
5. Per-concept "I know this" dismissal: build from era 3 on?

## Next
The small follow-ups (ALTER TABLE, DROP TABLE, DEFAULT, dates) are built. Era 10 is built; the `ledger` table (id, who, item, amount) arrives on day 22.

## Files
index.html (the game) · manifest.webmanifest · sw.js · icon-192.png · icon-512.png · README.md · progression-tutorial-research.md (research report) · COVERAGE.md (SQL 101/102 topic map) · SNAPSHOT.md (this file)

## Round: Habit's personality (Dec 19)
- Every solve, wrong answer and error now ends with a short italic aside in Habit's voice (HABIT bank in index.html: 10 for solves, 6 for wrong answers, 4 for errors). The lesson stays in the main line, so the asides carry no teaching. Rotates without repeating back to back.
- A few fixed lines got his voice too (empty Run, changing-query notice, the can't-follow fallback).
- Service worker cache sqli-10.

## Round: SQL 101/102 coverage review (Dec 19)
- Full map in COVERAGE.md. Added 5 quests that the built eras were missing: OR, AND, <> on day 2; AS aliases and arithmetic on day 7 (32 quests in all).
- Quests now play in day order, then list order, so a quest added to an earlier day slots in after that day. Players already past day 2 meet the new ones next.
- Remaining gaps are proposed for existing eras (Amelia to choose). sw cache sqli-11.

## Round: Amelia's phone notes (Dec 19)
- The table a lesson asks about now shows in full, right under the quest card, live (#ref).
- The step-by-step breakdown now lists steps in written order: SELECT (and DISTINCT), FROM, WHERE, ORDER BY, LIMIT (Amelia's call). sw cache sqli-12.

## Round: version 11 playtest fixes (Dec 19)
- Carry on no longer reloads the solved quest at a new help level: level changes now wait until she moves on (S.mNext).
- Next day only works once today's quests are done (Habit says why), and is hidden after the last quest. Days no longer drift from lessons, and hunger stops climbing at the end.
- After Run the page lands on the steps and the answer instead of jumping to the top.
- The WHERE step counts the kept rows correctly for every table (was showing the answer's row count on COUNT puzzles).
- A proper ending card ("The end, for now") recaps what she has learned.
- Habit's asides come from a shuffled bag saved with the game, so every line is used before any repeats; 20 celebration lines. sw cache sqli-13.

## Round: Era 4, Feeding Day (Dec 19)
- Days 8–9, 8 quests (40 in all). UPDATE runs on a preview copy inside a real transaction: the steps show UPDATE, WHERE (rows picked; villagers not picked dim on the map), SET; the preview table highlights changed rows with their old values. Keep runs the change as BEGIN/COMMIT on the island; Undo is a ROLLBACK of the preview. A preview is never saved, so a reload equals Undo.
- Changes are judged by the table they leave behind (and on the hidden island), with village-language messages: without WHERE, extra/missed rows, wrong value.
- UPDATE and SET pieces from day 8. Fed villagers say thank you after Keep. sw cache sqli-14.

## Round: 10-tester sweep fixes (Dec 19)
- Day 2 contradiction: the lesson table used to refresh after the helpers fed the hungry, so it showed fed villagers next to an answer from before feeding. It is now a snapshot from when the quest began, labelled as such once solved.
- Habit's reply sits directly under the answer; the Solved stamp is small, in the map's corner.
- Notes: Note it removed from the query card; each note is labelled with its day; duplicates are refused; both fresh-start dialogs offer "Yes, and clear my notes".
- Builder: ORDER BY / GROUP BY remove as one piece; Undo after Remove, Clear or the fast lane; the fast lane opens the typing box. Trays wrap; tap targets at least 40px.
- Hunger and energy explained under the villagers table; header shows quests left today; Welcome back message on Continue.
- One statement at a time (a second statement after ; is refused, not silently dropped); negative LIMIT explained; same-count wrong answers name the wrong rows.
- Already fixed before this round (testers played older builds): Run scroll jump, Next day skipping, COUNT kept-count, Carry on loop, ending, repeated Habit lines. sw cache sqli-15.

## Round: three-persona playtest bugs (Dec 19)
- Blocker: `--` and `/* */` comments are stripped before running (a comment used to swallow the save step after an UPDATE).
- Keeper and restock quests read the name/item column by name, so reordered columns no longer break them.
- Multi-word chips (ORDER BY, GROUP BY) insert as separate tokens, so the next piece lands after BY.
- Placement counts as passed only if she used no help past a clue and at most one wrong try.
- UPDATE hints name the table correctly; an unquoted word in an UPDATE gets the quote advice, not "add FROM".
- The run animation can be skipped by tapping the island. sw cache sqli-16.

## Round: Era 5, New Arrivals, plus returning-player fixes (Dec 19)
- Days 10–12, 16 new quests (56 in all). INSERT (one row, columns left out become NULL, several rows at once), DELETE (including the no-WHERE wipe, where Keep restores the shelves), CREATE TABLE jobs with PRIMARY KEY, NOT NULL, UNIQUE, and two quests where the table's own rules refuse a row, explained by Habit. All use the same preview, then Keep (COMMIT) or Undo (ROLLBACK). Removed rows show struck through, new rows tagged "new", changed rows show their old value.
- Khan and Reloaded (new villagers) appear on the island; any other name the player inserts gets a colour and a free spot. Unknown jobs get the sprout look.
- Judging works for tables only this island has (the hidden-island check skips them).
- Returning player: the island no longer loses progress when it is open in two tabs (a save counter and a "reload" notice instead of overwriting); "Stay a while" resets on reload; closing after a solve but before Carry on shows "Welcome back! You had just solved this one" and the explanation; Welcome back says how long it has been and what she last finished; the hunger note says it only rises when she starts a new day. Villages stay independent per device (Lia, Dec 19). sw cache sqli-18.

## Round: SQL-professor playtest fixes (Dec 19)
- Changes are no longer rejected when the request names someone only the home island has (UPDATE ... WHERE id = 1 now passes): the hidden-island check is skipped when the request matches nothing there. The hidden island gained yams, wood and onions, so a hardcoded amount no longer slips through.
- The same-count wrong-rows message only says "Check your WHERE" when the request has a WHERE.
- A bare column next to MIN or MAX is explained as allowed on purpose in SQLite (but not portable); other aggregates keep the "happened to pick" note.
- Quiet aggregate mistakes get their real cause: COUNT(column) skips NULLs, and whole-number division cuts off decimals.
- Typing BEGIN, COMMIT or ROLLBACK from day 8 explains that Keep and Undo run them. sw cache sqli-19.

## Round: Lia's three teaching changes (Dec 19)
- The first UPDATE explains once that real databases give no preview and save each statement at once unless wrapped in BEGIN; "SELECT first, then UPDATE" is the stated habit (also in the two no-WHERE lessons).
- `<>` is taught as "not equal to". A new day-2 quest (57 in all, appended so saves carry over) shows the NULL trap: `job <> 'fisher'` returns 4 rows, not 5, because Boogaloo's job is NULL. Any later `<>` over a column with NULLs gets the same note.
- Comma in SET: taught in the yams quest's ending and by the day-9 two-column quest; `SET a = 1 AND b = 2` is caught ("separate the changes with a comma, not AND").
- Syntax errors now name the clause that is out of place (SELECT, FROM, WHERE, ORDER BY, LIMIT order; SET before WHERE in UPDATE; WHERE after the table in DELETE; VALUES after INSERT INTO), or say where the database got stuck, instead of "I lost the thread". sw cache sqli-20.

## Round: Era 6, Many Baskets (Dec 19)
- Days 13–15, 17 new quests (74 in all): IN and NOT IN, BETWEEN (ends included, smaller number first), LIKE with % at the start, end and both ends, LENGTH with AS and ORDER BY, UPPER, IS NULL, IS NOT NULL, COUNT(column), COALESCE, and looking around a database (sqlite_master, then PRAGMA table_info; typed, so the typing door opens on its own).
- New pieces by day (IN/NOT/BETWEEN/LIKE from 13; UPPER/LOWER/LENGTH from 14; IS NULL/IS NOT NULL/COALESCE from 15).
- Warnings for the classic slips: reversed BETWEEN, LIKE with no % or _, NOT IN over a column with blanks, IN without brackets. Error messages point to the last stray comma instead of the first. sw cache sqli-21.
- Per Lia's standing rule (Dec 19), how-to-teach questions are settled by mainstream SQL-education practice, not asked.

## Round: era 7, Two Tables, One Village (Dec 19)
- Days 16-17, 12 new quests (86 in all): JOIN with full table names, nicknames, JOIN + WHERE / ORDER BY, the ambiguous-column refusal (refuse quest), LEFT JOIN, the anti-join (LEFT JOIN ... IS NULL), COUNT over a join, a new `workplaces` table (arrives day 17), a three-table join (normalization explained), and a self-join.
- Run steps list each JOIN with the row count after it; unmatched villagers grey out on the island for an inner JOIN.
- Quests may carry `must` (a regex the query has to match, with `mustSay`) so a join quest cannot be passed without a JOIN.
- Pieces: JOIN, LEFT JOIN, ON, and nickname chips (v j w a b) plus "." live in the Tables and Columns tabs; the tray follows the gap onto them.
- Errors: ambiguous column, unknown nickname, JOIN with no ON (a quiet() warning showing the row explosion).
- The hidden judging island gained jobs and workplaces. sw cache sqli-22.
- Still to come: era 8 GROUP BY/HAVING, era 9 subqueries/CASE/UNION, era 10 free play and the repair-the-island capstone; small follow-ups ALTER/DROP/DEFAULT, SUBSTR/REPLACE/dates/||.

## Round: era 8, The Council Counts (Dec 19)
- Days 18-19, 12 new quests (98 in all): GROUP BY on cargo and on a join, MAX per pile, WHERE then GROUP BY, ORDER BY COUNT(*) DESC, HAVING (> and =, also over a join), all clauses in one query, COUNT(DISTINCT), COUNT(DISTINCT) per pile.
- Run steps show GROUP BY (rows sorted into N piles) and HAVING (K of N piles kept). The SELECT step says "one row for each pile".
- Help: an aggregate in WHERE explains why and points to HAVING; HAVING with no GROUP BY is explained; a column missing from GROUP BY gets a quiet() warning; COUNT/SUM with a plain column and no GROUP BY now suggests GROUP BY from day 18.
- orderNote now finds the real ORDER BY (it used the first BY, which was GROUP BY) and can check sorting by COUNT/SUM/AVG/MIN/MAX and by joined columns.
- Pieces: GROUP BY and HAVING from day 18. sw cache sqli-23.

## Round: era 9, Questions Inside Questions (Dec 19)
- Days 20-21, 9 new quests (107 in all): subquery for one value (average, MAX), IN with a subquery, EXISTS, CASE with AS, CASE with GROUP BY, UNION, UNION ALL.
- Run steps show the bracketed question running first and what it answered ("answers 54", "a list: farmer, gatherer"). CASE gets a "work out a label" step. UNION queries skip the animation.
- Help: UNION column mismatch, a subquery giving two columns, a subquery with several answers after = or > (quiet warning), CASE without END or without ELSE, a missing bracket before SELECT. clauseNote no longer reads clauses inside brackets and understands UNION.
- Pieces: EXISTS from day 20; CASE, WHEN, THEN, ELSE, END, UNION, UNION ALL from day 21; the tray moves on after WHEN/THEN/ELSE. sw cache sqli-24.

## Round: era 9 playtest fixes (Dec 19, sw sqli-25)
From the six-tester playtest (report in /mnt/project-files/sql-island/playtest-era9-2026-12-19/).
- Chips: the name a quest gives its answer (AS state, shout, hungry) and any number it needs (the 5 on day 2) are now on a chip, so the Build door can finish every quest.
- Feedback: CASE + COUNT with no GROUP BY says GROUP BY state; wrong piles say what the piles should be made from; aggregate in WHERE points to a subquery from day 20 (HAVING before that); EXISTS and CASE-without-ELSE slips name the real fix; unquoted words in INSERT/CASE get "add single quotes"; ANY/SOME explained; INSERT with no column list names the id; clause-order message lists GROUP BY and HAVING from day 18; MAX wording no longer contradicts the quest.
- Hints: nudges name the gap's kind (table, column, value, name) or the concept; clues are short and never the whole query (`clue` field, CLUES map); the Hint button hides after the whole answer.
- LEFT OUTER JOIN accepted; column types read by SQLite affinity (VARCHAR(20) = TEXT, INT = INTEGER).
- Three written practice quests: IN with a subquery (Lighthouse), NOT EXISTS, SUM over CASE.
- A returning player whose save is older than the quest list sees "Habit has news: N new quests arrived" (S.seenTotal).
- Not done (design calls for Lia, or later): hunger is a dead meter after day 9; a real ending with credits and stats; signs for workplaces/jobs/buildings on the island; relationships/friends table (storyteller idea); a few lucky answers still slip past the hidden island (`>=` average, `name = 'Towers'` on the LIKE quest, `DELETE ... WHERE amount = 12`).

## Round: era 10, The Open Sea (Dec 19, sw sqli-26)
- Days 22-23, 17 new quests (127 in all). New table `ledger` (not in the hidden check island). New quest field `blank:true` forces help level 3, so the written-from-scratch quests have no worked example.
- New tools: TRIM, SUBSTR, REPLACE, ABS, `||` (one token) and CREATE VIEW. Pieces appear from day 22 (day 23 for CREATE VIEW).
- Views: judged by their columns and rows on copies (judgeView), previewed as the rows a view would show, Keep or Undo like any change. A view whose question refers to a missing table gets the plain table error plus "Nothing has been made yet."
- Quest `must` now also applies to change quests, so the repair steps insist on the tool the lesson is about.
- Ending text now recaps the ledger repair.
- A DELETE or CREATE quest shown a SELECT now says "start with DELETE" (it used to always say UPDATE).

## Round: small follow-ups (Dec 19, sw sqli-27)
- 8 new quests (135 in all), appended and slotted by day: day 12 gets ALTER TABLE ADD COLUMN with DEFAULT, a SELECT on the new column, CREATE TABLE chores with DEFAULT, an INSERT using the DEFAULT, and DROP TABLE chores; day 15 gets date(), strftime() and julianday().
- Engine: ALTER and DROP go through change() as previewed, judged, Keep/Undo schema changes (judgeSchema compares columns, types, DEFAULTs and rows on copies). judgeCreate now compares DEFAULT. tableOf, the verb lists and the preview text understand ALTER and DROP. The INSERT preview says "get their DEFAULT, or NULL".
- Pieces: DEFAULT, ALTER TABLE, ADD COLUMN, DROP TABLE from day 12; DATE, STRFTIME, JULIANDAY from day 15.
- Existing saves keep working: the new quests arrive as "Habit has news".

## Round: era 10 playtest fixes (Dec 19, sw sqli-28)
From the six-tester report in /mnt/project-files/sql-island/playtest-era10-2026-12-19/.
- The "Add WHERE" guard only fires when the model answer has a WHERE (repair quests name the real mistake). Change messages name rows by their old values, with "(row N)" when names repeat, and cut long lists to "and N more".
- Chips: view and new table names, view columns (Tables and Columns tabs). Answers with more than three columns are no longer matched on column names.
- Clues for every era 10 and follow-up quest now describe the idea instead of giving the whole query. The CREATE VIEW, ALTER and DROP nudges name the right thing.
- Accepted now: COUNT(*) AS n, ADD without COLUMN, NOT NULL DEFAULT, CREATE VIEW IF NOT EXISTS, a view column list, VARCHAR/BOOLEAN, COUNT(CASE ...).
- Function mistakes name the functions or the order of the pieces instead of "Check your WHERE"; date mistakes explain 'YYYY-MM-DD' and the format-first rule.
- Returning players are told older lessons come first. Day 22 no longer says there are no worked examples. A Finish-one (tidy three names) comes before the repair. The totals check needs ORDER BY, the date quest a modifier, the LIKE quest LIKE.

## Round: storm, no hunger meter, photo album (Dec 19, sw sqli-29)
- Storm (Amelia's call): from day 22 the island is soaked (grey tint, clouds, drizzle, puddles). It dries out as the nine repair quests are solved. When all are done, sun and a rainbow.
- Hunger meter (Amelia's call): the red bar and its explanations are gone from day 10. Hunger stops rising after day 9. The data column stays.
- Ending (Amelia's call): less content, more heart. After the last quest, Habit finds a photo album: one page for each of the six villagers with a line about how the player helped them, then a group photo. The long recap paragraph is gone. All new lines are for Amelia's review.
- Plan from Amelia: pause new eras and SQL topics; keep the "Next:" line current every session; run the six-persona playtest at milestones with a quick Newbie pass in between. Open question to ask her: judge most quests by whether the result matches, keeping keyword rules for quests that teach a keyword (nothing changes until she answers).

## Round: judge by result (Dec 19, sw sqli-30)
- Amelia's ruling: judge most quests by whether the result matches; keep a keyword rule (`must`) only where the quest teaches that keyword or function.
- Still keyword-ruled: LIKE, JOIN/LEFT JOIN/three-table/self-join, GROUP BY, HAVING, COUNT(DISTINCT), subqueries, EXISTS, CASE, UNION, TRIM/SUBSTR/REPLACE/ABS/|| and COALESCE in their teaching quests, date functions, ADD COLUMN, DEFAULT, DROP TABLE, CREATE VIEW and the query on the view.
- Now judged by result alone: the duplicate finder, the whole repair (dedupe, names, spelling, signs, blanks), the totals check and the tidy-three-names quest.
- Kept as a teaching rule: if the quest asks for a sort, the answer must use ORDER BY, because only ORDER BY promises an order.
- Fixed: GROUP BY 1, 2, 3 no longer triggers "isn't in GROUP BY".

## Round: finishing touches (Dec 19, sw sqli-31)
- Island signs for `buildings`, `jobs` and `workplaces` (jobs after day 12, workplaces after day 17). They light up when a query touches that table (FROM table), and tapping one shows the table. Villagers, stores and cargo had signs already.
- "Look back at finished days": a collapsed section under "Tables on the island" once three quests are done. Every finished quest, grouped by day, with its goal and the query that solves it, and a button that puts the query in the typing box. Read-only: it never changes progress.
- Notebook on phones is settled: the Notes sheet that slides up over the game (button in the header). Wide screens keep it beside the game. No change needed.
- Lucky answers closed by changing the hidden check island: Fig's hunger is now 75, so the average hunger is exactly Bryn's 50 and `>=` average no longer passes; the hidden stores also hold candles (7), net (9) and hooks (4), so `DELETE ... WHERE amount = 12` no longer passes.
- Left as drafts for Amelia: the photo-album lines.

## Round: release playtest fixes (Dec 19, sw sqli-32)
- Album: Towers and Drift lines made accurate (drafts for Amelia), the group photo shows every villager (8), intro says "the first six of us", last page ends in plain "The end." instead of a disabled button.
- Repair feedback names what a wrong row would become ("Drift's hunger would become 0").
- Function quests no longer end with "check your WHERE"; day 22 says the storm is blowing itself out; a ledger sign joins the island signs.
- The storm leaves Boogaloo (85) and Towers (64) hungry from day 20, so the CASE mood quests show 'starving' (back-filled on load for older saves).

## Round: album pages for Khan and Reloaded (Dec 19, sw sqli-33)
- Amelia's call: the album now has 8 pages plus the group photo (9 photos). Khan and Reloaded lines are drafts (from the Storyteller's playtest report) for her to rewrite. Intro says "a page for each of us".
