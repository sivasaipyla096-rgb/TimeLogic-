# Reel script (target about 120 seconds, must be 90-150 s). Screen recording plus voice-over.

1. Problem (about 10 s)
"Students make study plans that go over their free hours or keep studying after an exam. StudyPlanGen fixes that."

2. Prompt experiment (about 35 s)
Show v1 baseline prompt and its output with the DBMS 3 h row on Day 6 (exam day). Then show the v3 prompt and its output with no study on exam days. Say: "v1 broke the exam-day rule in 2 of 3 runs, v3 in 0 of 3, and only v3 rejects invalid input."

3. Working demo (about 50 s)
Real run in the Custom GPT: type OS exam Day 4, DBMS exam Day 6, 3 hours per day. Show Input valid, the table and Rule check: PASSED. Then type OS exam Day 0, 0 hours and show INVALID INPUT.

4. Progress and next steps (about 20 s)
"3 prompts, 11 tests, 9 passed and 2 failed. Next: fix low-hours warning and missing-subject handling, and add an independent rule check."

Record it, then read the exact length from the video file and enter that number in Q14.
