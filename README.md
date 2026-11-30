# StudyPlanGen (C20) - Exam Study Plan Generator
Team TimeLogic | SCSE4041 Mini Project | Faculty: Indrajeet Gupta | Batch 46

## What it does
Takes subjects, exam days and free hours per day, and returns a day-wise study table (Day | Subject | Focus Topics | Hours). It never exceeds the daily hours and never schedules a subject on or after its exam day. Invalid input gets an INVALID INPUT message.

## How to open and run
1. Open the prototype: [PASTE PUBLIC PROTOTYPE LINK]
2. Type for example: `OS exam Day 4, DBMS exam Day 6, 3 hours per day`
3. Read the table and the Rule check line.

## Prompts
Three stages in one Custom GPT: P1 Input Validator, P2 Plan Generator, P3 Rule Checker. See prompts/final/. Older versions are in prompts/v1, v2, v3.

## Test results
11 tests: 9 Pass, 2 Fail (T5 and T7). See test-data/test_table.csv.

## Team
- S24CSEU2366 - Vinayak Kanuri (leader) - prompt design, iteration log
- S24CSEU2372 - Pyla Siva Sai - testing
- S24CSEU2417 - Revanth Pallikonda - GPT build, repository, reel

## Folders
prompts/ | code/ | test-data/ | docs/ | CHANGELOG.md
