# Smart City Delivery System

![C++11](https://img.shields.io/badge/C%2B%2B-11-blue)
![CMake](https://img.shields.io/badge/build-CMake-green)

A console-based C++ application that helps a delivery company optimize travel,
infrastructure, task ordering and vehicle loading across a city. It was built
for the **SCS315 Algorithms Analysis & Design** group assignment (2026-2027).

Everything is driven by user input from a simple menu. Nothing is hard-coded.

## Modules

| # | Module | Algorithms | Time complexity |
| --- | --- | --- | --- |
| 1 | Shortest path optimization | Dijkstra (single source) and Floyd-Warshall (all pairs) | Dijkstra `O((V + E) log V)`, Floyd-Warshall `O(V^3)` |
| 2 | Minimum-cost infrastructure | Kruskal's MST with a disjoint set (union-find) | `O(E log E)` |
| 3 | Task scheduling | Kahn's topological sort with cycle detection | `O(V + E)` |
| 4 | Delivery truck optimization | 0/1 Knapsack (dynamic programming) | `O(n * W)` |

Where `V` is the number of locations or tasks, `E` the number of roads, links
or dependencies, `n` the number of orders and `W` the truck capacity.

### When to use what

- **Dijkstra vs Floyd-Warshall:** use Dijkstra when routes start from one
  warehouse. It is faster and can rebuild the path. Use Floyd-Warshall when you
  need the distance between every pair of locations on a small graph.
- **MST vs shortest-path tree:** an MST connects all locations with the lowest
  total cost. A shortest-path tree gives the cheapest route from one source to
  each location, and its total cost can be higher.
- **Knapsack vs greedy by ratio:** picking orders by profit-to-weight ratio is
  not always optimal. With capacity 5 and orders A(3, 5), B(2, 3), C(4, 7),
  the greedy choice C gives profit 7, while the DP picks A and B for profit 8.

## Project structure

```
.
├── SmartCityDeliverySystem/
│   ├── main.cpp              # menu loop
│   ├── shortest_path.*       # Dijkstra and Floyd-Warshall
│   ├── mst.*                 # Kruskal's MST
│   ├── task_scheduling.*     # topological sort and cycle detection
│   ├── knapsack.*            # 0/1 Knapsack
│   └── CMakeLists.txt
├── tests/
│   └── all_tests.txt         # sample and original test cases, ready to pipe in
├── SCS315_Assignment_Smart_City_Delivery_System.pdf   # assignment brief
└── Smart_City_Delivery_System_Report.docx             # project report
```

## Build and run

Requires a C++11 compiler and CMake 3.10 or newer.

```bash
cd SmartCityDeliverySystem
cmake -S . -B build
cmake --build build
./build/SmartCityDeliverySystem
```

Or compile directly without CMake:

```bash
cd SmartCityDeliverySystem
g++ -std=c++11 -O2 *.cpp -o SmartCityDeliverySystem
./SmartCityDeliverySystem
```

Choose a module from the menu (`1` to `4`, or `0` to exit), then enter the
input for that module.

## Input formats and examples

### 1. Shortest path

Input: number of locations and roads, location names, one road per line
(`from to cost`, undirected, non-negative), then the warehouse and destination.

```
4 5
W A B C
W A 2
W B 6
A B 1
A C 7
B C 3
W C
```

```
Dijkstra from W:
W: 0  A: 2  B: 3  C: 6
Path to C: W -> A -> B -> C
Total cost: 6

Floyd-Warshall matrix:
         W    A    B    C
W        0    2    3    6
A        2    0    1    4
B        3    1    0    3
C        6    4    3    0
```

Unreachable locations are shown as `INF`, and the path is reported as `No path`.

### 2. Minimum-cost infrastructure

Input: number of locations and candidate links, location names, then each link
(`from to installation_cost`).

```
4 5
W A B C
W A 4
W B 2
A B 1
A C 5
B C 3
```

```
Selected MST edges:
A - B : 1
W - B : 2
B - C : 3
Total installation cost: 6
```

If the network is disconnected, the program reports that no spanning tree
exists.

### 3. Task scheduling

Input: number of tasks and dependencies, task names (single tokens), then each
dependency `U V`, meaning `U` must finish before `V`.

```
5 5
Confirm Pack Prepare Load Deliver
Confirm Pack
Confirm Prepare
Pack Load
Prepare Load
Load Deliver
```

```
Valid execution order:
Confirm -> Pack -> Prepare -> Load -> Deliver
```

A circular dependency prints `Cycle detected.` and `No valid execution order exists.`

### 4. Delivery truck optimization

Input: number of orders and truck capacity, then each order
(`ID weight profit`, with a positive integer weight and a non-negative integer profit).

```
3 5
A 3 5
B 2 3
C 4 7
```

```
Selected orders: A B
Total weight: 5
Maximum profit: 8
```

If no order fits, the output is `Selected orders: None`.

## Testing

`tests/all_tests.txt` holds every test case, each starting with its menu choice
and ending with `0` to exit. It covers the assignment samples, edge cases
(unreachable node, disconnected graph, cycle, no order fits) and original cases.
Run all of them in one go:

```bash
./build/SmartCityDeliverySystem < ../tests/all_tests.txt
```

## Team

Add group member names and IDs here.

## License

Developed as coursework for SCS315. See the assignment brief for details.
