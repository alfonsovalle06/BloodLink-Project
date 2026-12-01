# BloodLink

Regional blood-unit sharing planner

CPSC 335 Algorithm Engineering - Final Project (pairs). All data is simulated for learning.

[BloodLink live demo · Group 12](https://bloodlink-cpsc335-group12.streamlit.app/)

## Quick start
```
pip install -r requirements.txt
streamlit run app.py          # the app opens in your browser
python check_project.py       # which parts of core.py pass
python main.py --demo         # every part, printed in the terminal
```
On Mac use `pip3` / `python3`. If `streamlit` is "not found", use `python -m streamlit run app.py`.


## Verify the project

Run the following commands from the project folder after installing the requirements. On Mac, use `python3` if `python` is unavailable.

```bash
python check_project.py
python -m pytest -q
```

The checker should show **8 of 8 parts pass** and **Rules check: OK**. The public test suite should show **9 passed**, including its rules check.

## Live demo walkthrough

1. **Sort & search.** Enter `48` in the expiry search. The app finds **17 units** with at least 48 hours left. Merge sort puts the units in expiry order, and binary search finds the first unit that meets the cutoff.
2. **Greedy vs DP.** Set the cooler to **18 slots** and the candidate pool to **15**. Greedy helps **76** simulated patients and uses **17 slots**. Dynamic programming helps **80** and uses all **18 slots**.
3. **Routes & network.** Choose **Failure check (BFS)** and select the link between Bayfront Medical and Seaside Urgent Care. The app shows **three** places cut off from the blood center.
4. **Route optimizer.** With the default seven stops, the heuristic and brute force both report a **98-minute** tour. Use the exact result to show how the team checked the heuristic on this example.

The [project report](REPORT.md) includes the checker screenshot, timing measurements, and the full cooler comparison.

## What you write
Only **core.py** (the 8 algorithm parts). Every tab of the app shows "Not implemented yet"
until the function it needs works.

| File | What it is | Edit it? |
|---|---|---|
| core.py | The algorithm engine, Parts 1-8 | **Yes, this is your work** |
| app.py | Streamlit app, one tab per part | Optional (improve the look) |
| theme.py | This project's words, priority rule and data mapping | No |
| glue.py | Small helpers that connect the data to core.py | No |
| main.py | Terminal demo | No |
| check_project.py, tests/ | Self-check and public tests | No |
| data/ | Simulated data | No |
| REPORT_TEMPLATE.md | Your report outline | Fill in, export as PDF |

## Suggested split
- Student A: Parts 1, 2, 3, 7  (data and text)
- Student B: Parts 4, 5, 6     (decisions and routes)
- Together: Part 8, the report, deployment and the presentation

Write Part 2 (merge_sort) and Part 3 (MinHeap) early: other parts use them.
