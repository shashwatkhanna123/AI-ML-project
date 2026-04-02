Campus Navigation: The "Maze Solver" Agent
Introduction

Imagine you are at the Hostel (S) and need to reach the AI Lab (G) for your class. The campus is not empty—there are buildings, walls, and restricted areas (#) blocking the way.

To solve this, I created a Python-based Problem-Solving Agent that finds the best path on a 7×7 grid. It uses two different approaches: BFS (Breadth-First Search) and A Search Algorithm*.

How the Agent Works
BFS (Breadth-First Search)

This method works like a blind explorer. It checks all possible directions equally without knowing where the goal is.

It always finds the shortest path.
But it wastes time checking unnecessary paths.
A* Search Algorithm

This method is smarter. It uses a concept called heuristic (Manhattan Distance) to estimate how far the goal is.

It focuses more on the correct direction.
It is faster and more efficient than BFS.
Results

When I ran the program on the campus grid:

A path was successfully found in 19 steps.
BFS checked around 24 positions.
A* checked only about 21 positions, making it more efficient.

The A* algorithm uses this formula:
f(n) = g(n) + h(n)
where

g(n) = cost to reach current node
h(n) = estimated cost to reach goal
Project Structure
src/solver.py → Contains the main logic for BFS and A*
.gitignore → Prevents unnecessary files from being uploaded
How to Run
Open terminal

Run the command:

python src/solver.py
Symbols Used
S = Start (Hostel)
G = Goal (AI Lab)
= Obstacles
= Path found by the algorithm
Details

Created by: Shashwat Khanna
Registration Number: 25BAI10977
Course: B.Tech in Artificial Intelligence & Machine Learning
