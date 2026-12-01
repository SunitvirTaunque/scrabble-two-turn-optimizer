# ISE 3230 Group 17 — Scrabble Move Optimizer

## Project Overview

This project implements a hybrid Python and mixed-integer linear programming model to maximize the combined score across two consecutive Scrabble turns.

The model uses Gurobi to optimize placement combination selection, regular and blank-tile allocation, and tile inventory management. Its performance is compared against a greedy optimization strategy.

## Instructions

1. Download or clone this repository.
2. Install Python and Jupyter Notebook.
3. Install GurobiPy using `pip install gurobipy`.
4. Ensure a suitable Gurobi license is available.
5. Open `scrabble_hybrid.ipynb` in Jupyter Notebook.
6. Run all cells sequentially.

The ENABLE dictionary is included in the repository as `enable.txt`.
