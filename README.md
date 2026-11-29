# A* Maze Pathfinding Algorithm

A Python implementation of the **A* (A-Star) Search Algorithm**, developed as part of my internship with **Syntecxhub**.

The project uses the Pyamaze library to generate a random maze and visualise the optimal path found by the A* algorithm from the starting cell to the goal.

## Project Overview

A* is an informed search algorithm that finds a path between two points by considering both the cost of reaching a particular position and an estimate of the remaining distance to the goal.

This project explores the practical implementation of heuristic-based search and introduces key concepts in pathfinding and intelligent search algorithms.

## How A* Works

The algorithm evaluates each cell using the following function:

**f(n) = g(n) + h(n)**

Where:

- **g(n):** The actual cost of reaching the current cell from the starting position.
- **h(n):** The estimated cost of travelling from the current cell to the goal.
- **f(n):** The estimated total cost of the path through the current cell.

### Manhattan Distance Heuristic

The project uses Manhattan distance to estimate the distance between two cells:

**h(n) = |x₁ - x₂| + |y₁ - y₂|**

This heuristic is suitable for the maze's four-directional movement, where movement is restricted to horizontal and vertical directions.

## Technologies & Concepts

- **Python** – Main programming language.
- **Pyamaze** – Maze generation and path visualisation.
- **PriorityQueue** – Prioritising cells according to their estimated total path cost.
- **A* Search Algorithm** – Heuristic-based pathfinding.
- **Manhattan Distance** – Estimating the remaining distance to the goal.
- **G-scores and F-scores** – Tracking actual and estimated path costs.
- **Path Reconstruction** – Reconstructing the final route using parent-cell tracking.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/rajamohammadmahad-rgb/A-Maze-Pathfinding-Algorithm.git
```

### 2. Navigate into the project directory

```bash
cd A-Maze-Pathfinding-Algorithm
```

### 3. Install the dependency

```bash
pip install pyamaze
```

### 4. Run the algorithm

```bash
python Astar_Algorithm.py
```

A randomly generated 10×10 maze will appear, with the final path visualised by an agent.

## Project Structure

```text
A-Maze-Pathfinding-Algorithm/
│
├── Astar_Algorithm.py
├── screenshots/
│   └── Maze-Working.png
└── README.md
```

## What I Learned

Developing this project gave me my first practical experience working with pathfinding and intelligent search algorithms.

Key learning outcomes included:

- Understanding how the A* algorithm combines actual path costs with heuristic estimates.
- Learning how heuristic functions guide the search process.
- Exploring the differences between A*, Breadth-First Search (BFS) and Depth-First Search (DFS).
- Implementing priority queues to manage the order in which cells are explored.
- Understanding how parent tracking can be used to reconstruct a path.
- Strengthening my understanding of algorithmic problem-solving and Python data structures.

This project has provided a foundation for exploring more advanced search algorithms and further applications of artificial intelligence.

## Visualisation

The screenshot below demonstrates the generated maze and the final path found by the A* algorithm.

![A* Maze Pathfinding Visualisation](screenshots/Maze-Working.png)

---

**Developed by:** Raja Mohammad Mahad  
**Internship:** Syntecxhub