# CS 4365 Artificial Intelligence — Final Project

**Due:** Sunday, April 26, 2026
**Submission:** eLearning (individual or group of two)

## Overview

Extend the Pacman search agent (built in Assignment 1) to solve two advanced search problems: eating all food efficiently using A* with a custom heuristic, and greedily finding the closest dot.

## Files to Edit

| File | Purpose |
|------|---------|
| [search.py](final_project/search.py) | Search algorithm implementations |
| [searchAgents.py](final_project/searchAgents.py) | Search-based agent implementations |

## Tasks

### Question 7 — Eating All The Dots (50 points)

Implement `foodHeuristic` in `searchAgents.py` for the `FoodSearchProblem`.

- The heuristic must be **consistent** (inconsistent = no credit)
- Must return `0` at every goal state
- Must never return a negative value

**Test your agent:**
```bash
python pacman.py -l trickySearch -p AStarFoodSearchAgent
```

**Grading based on nodes expanded:**

| Nodes Expanded | Points |
|----------------|--------|
| > 15,000 | 4/16 |
| ≤ 15,000 | 8/16 |
| ≤ 12,000 | 12/16 |
| ≤ 9,000 | 16/16 (full credit) |
| ≤ 7,000 | 20/16 (extra credit) |

---

### Question 8 — Suboptimal Search (50 points)

Implement `findPathToClosestDot` in `searchAgents.py`.

- Fill in the goal test for `AnyFoodSearchProblem`
- Use an appropriate search function to find the path to the nearest food dot
- The `ClosestDotSearchAgent` uses this to greedily eat the closest dot each step

**Test your agent:**
```bash
python pacman.py -l bigSearch -p ClosestDotSearchAgent -z .5
```

Expected: path cost of 350, solved in under a second.

---

## Running the Autograder

```bash
# Run all questions
python autograder.py

# Run a specific question
python autograder.py -q q7
python autograder.py -q q8
```

> Note: The autograder also grades q1–q6 (from Assignment 1), but only q7 and q8 count for this project.

## Submission

Submit **only** these two files directly on eLearning (no zip, no renaming):
- `search.py`
- `searchAgents.py`

If working in a group, add your partner when submitting. Only one submission per group.
