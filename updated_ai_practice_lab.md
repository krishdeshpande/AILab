# Updated AI Practice Lab — Complete C Solutions (GitHub Ready)

This repository-ready Markdown document contains the complete, fully compliant, comment-free C solutions for the selected Artificial Intelligence Practice Lab problems: **1–6 (including 6A & 6B), 20–25, 29–33, 45–51, and 56–59** (29 complete programs in total).

* **One-Click Copy on GitHub:** Every C program is placed inside its own fenced `c` code block, providing a one-click **Copy** button on GitHub while preserving all spaces and indentation when pasted into VS Code or any other IDE.
* **Compilation:** Compile any program using GCC with the math library flag enabled:

```bash
gcc main.c -lm -o main && ./main
```

---

## Table of Contents

1. [Problem 1: Emergency Ambulance Dispatch using Heuristic Search (A* Search)](#problem-1-emergency-ambulance-dispatch-using-heuristic-search-a-search)
2. [Problem 2: Connect-3 Game on a 4x4 Grid using Minimax](#problem-2-connect-3-game-on-a-4x4-grid-using-minimax)
3. [Problem 3: University Campus Fire Evacuation Route Finder (BFS and DFS)](#problem-3-university-campus-fire-evacuation-route-finder-bfs-and-dfs)
4. [Problem 4: Hospital Medicine Delivery Robot Route Finder (BFS and DFS)](#problem-4-hospital-medicine-delivery-robot-route-finder-bfs-and-dfs)
5. [Problem 5: Municipal Water Supply Network Connectivity (DFS and BFS)](#problem-5-municipal-water-supply-network-connectivity-dfs-and-bfs)
6. [Problem 6A: Smart City Navigation System using A* Search](#problem-6a-smart-city-navigation-system-using-a-search)
7. [Problem 6B: Autonomous Warehouse Robot Grid Pathfinding using A* Search](#problem-6b-autonomous-warehouse-robot-grid-pathfinding-using-a-search)
8. [Problem 20: Logistics Delivery Vehicle Assignment System (CSP)](#problem-20-logistics-delivery-vehicle-assignment-system-csp)
9. [Problem 21: University Student Project Group Allocation System (CSP)](#problem-21-university-student-project-group-allocation-system-csp)
10. [Problem 22: N-Queens Problem using Constraint Satisfaction (CSP)](#problem-22-n-queens-problem-using-constraint-satisfaction-csp)
11. [Problem 23: Logistics Delivery Route Optimization (TSP) using Genetic Algorithm](#problem-23-logistics-delivery-route-optimization-tsp-using-genetic-algorithm)
12. [Problem 24: IT Employee-Task Assignment Optimization using Genetic Algorithm](#problem-24-it-employee-task-assignment-optimization-using-genetic-algorithm)
13. [Problem 25: Examination Timetable Optimization using Genetic Algorithm](#problem-25-examination-timetable-optimization-using-genetic-algorithm)
14. [Problem 29: Traffic Signal Green Duration Optimization using Genetic Algorithm](#problem-29-traffic-signal-green-duration-optimization-using-genetic-algorithm)
15. [Problem 30: Economic Load Dispatch Optimization using Genetic Algorithm](#problem-30-economic-load-dispatch-optimization-using-genetic-algorithm)
16. [Problem 31: Communication Network Routing Optimization using Genetic Algorithm](#problem-31-communication-network-routing-optimization-using-genetic-algorithm)
17. [Problem 32: Feature Selection for Machine Learning using Genetic Algorithm](#problem-32-feature-selection-for-machine-learning-using-genetic-algorithm)
18. [Problem 33: Neural Network Hyperparameter Optimization using Genetic Algorithm](#problem-33-neural-network-hyperparameter-optimization-using-genetic-algorithm)
19. [Problem 45: Computer Network Routing Optimization using PSO](#problem-45-computer-network-routing-optimization-using-pso)
20. [Problem 46: Medical Image Multi-Threshold Segmentation (Otsu) using PSO](#problem-46-medical-image-multi-threshold-segmentation-otsu-using-pso)
21. [Problem 47: Logistics Delivery Route Optimization (TSP) using ACO](#problem-47-logistics-delivery-route-optimization-tsp-using-aco)
22. [Problem 48: Ambulance Shortest-Time Route Optimization using ACO](#problem-48-ambulance-shortest-time-route-optimization-using-aco)
23. [Problem 49: Communication Network Routing Optimization using ACO](#problem-49-communication-network-routing-optimization-using-aco)
24. [Problem 50: Tourist Attractions Itinerary Optimization using ACO](#problem-50-tourist-attractions-itinerary-optimization-using-aco)
25. [Problem 51: Manufacturing Job Scheduling Optimization using ACO](#problem-51-manufacturing-job-scheduling-optimization-using-aco)
26. [Problem 56: Medical Image Multi-Threshold Segmentation using ACO](#problem-56-medical-image-multi-threshold-segmentation-using-aco)
27. [Problem 57: Telecom Communication Tower Placement Optimization using ACO](#problem-57-telecom-communication-tower-placement-optimization-using-aco)
28. [Problem 58: Examination Timetable Optimization using ACO](#problem-58-examination-timetable-optimization-using-aco)
29. [Problem 59: 6x6 Warehouse Robot Navigation using A* Search](#problem-59-6x6-warehouse-robot-navigation-using-a-search)

---

## Problem 1: Emergency Ambulance Dispatch using Heuristic Search (A* Search)

**Problem Statement:**
A city road network is represented as a weighted, undirected graph $G=(V,E)$, where vertices represent intersections with 2D GPS coordinates $(x_i, y_i)$ and edges represent roads with travel times $w(u,v)$ in minutes. An ambulance stationed at node $S$ must reach an accident site at node $G$ as quickly as possible. Implement $A^*$ Search. Show open and closed Lists after each iteration.

```c
#include <stdio.h>
#include <math.h>
#include <float.h>

#define V 6

const char *names[V] = {"S", "A", "B", "C", "D", "G"};
double coords[V][2] = {
    {0, 0}, {2, 3}, {4, 1}, {6, 4}, {7, 1}, {10, 3}
};
double graph[V][V] = {
    {0, 4, 5, 0, 0, 0},
    {4, 0, 3, 5, 0, 0},
    {5, 3, 0, 4, 4, 0},
    {0, 5, 4, 0, 3, 5},
    {0, 0, 4, 3, 0, 4},
    {0, 0, 0, 5, 4, 0}
};

double heuristic(int u, int goal) {
    double dx = coords[u][0] - coords[goal][0];
    double dy = coords[u][1] - coords[goal][1];
    return sqrt(dx * dx + dy * dy);
}

void printLists(int open[], int closed[], double f[]) {
    int i, first;
    printf("  OPEN   : [");
    first = 1;
    for (i = 0; i < V; i++) {
        if (open[i]) {
            if (!first) printf(", ");
            printf("%s(f=%.2f)", names[i], f[i]);
            first = 0;
        }
    }
    printf("]\n  CLOSED : [");
    first = 1;
    for (i = 0; i < V; i++) {
        if (closed[i]) {
            if (!first) printf(", ");
            printf("%s", names[i]);
            first = 0;
        }
    }
    printf("]\n");
}

void printPath(int parent[], int goal) {
    int path[V], len = 0, curr = goal;
    while (curr != -1) {
        path[len++] = curr;
        curr = parent[curr];
    }
    printf("Optimal Ambulance Route: ");
    for (int i = len - 1; i >= 0; i--) {
        printf("%s%s", names[path[i]], i > 0 ? " -> " : "\n");
    }
}

int main() {
    int start = 0, goal = 5;
    double g[V], f[V];
    int parent[V], open[V] = {0}, closed[V] = {0};

    for (int i = 0; i < V; i++) {
        g[i] = DBL_MAX;
        f[i] = DBL_MAX;
        parent[i] = -1;
    }

    g[start] = 0.0;
    f[start] = heuristic(start, goal);
    open[start] = 1;

    int iter = 1;
    while (1) {
        int curr = -1;
        double minF = DBL_MAX;
        for (int i = 0; i < V; i++) {
            if (open[i] && f[i] < minF) {
                minF = f[i];
                curr = i;
            }
        }
        if (curr == -1) {
            printf("No path found.\n");
            break;
        }

        open[curr] = 0;
        closed[curr] = 1;
        printf("Iteration %d (Expanded %s):\n", iter++, names[curr]);

        if (curr == goal) {
            printLists(open, closed, f);
            printPath(parent, goal);
            printf("Total Travel Time: %.2f minutes\n", g[goal]);
            break;
        }

        for (int v = 0; v < V; v++) {
            if (graph[curr][v] > 0 && !closed[v]) {
                double tentativeG = g[curr] + graph[curr][v];
                if (!open[v] || tentativeG < g[v]) {
                    parent[v] = curr;
                    g[v] = tentativeG;
                    f[v] = g[v] + heuristic(v, goal);
                    open[v] = 1;
                }
            }
        }
        printLists(open, closed, f);
    }
    return 0;
}
```

---

## Problem 2: Connect-3 Game on a 4x4 Grid using Minimax

**Problem Statement:**
Connect-3 is a two-player deterministic, zero-sum, turn-based game played on a $4\times4$ vertical grid. Player 1 (MAX, symbol `'X'`) and Player 2 (MIN, symbol `'O'`) take turns dropping their pieces into one of the 4 columns. A piece falls to the lowest available empty row in the chosen column. The first player to align 3 of their pieces horizontally, vertically, or diagonally wins. If all 16 cells are filled with no winner, the game is a draw.

```c
#include <stdio.h>
#include <limits.h>

#define ROWS 4
#define COLS 4

char board[ROWS][COLS];

void initBoard() {
    for (int r = 0; r < ROWS; r++)
        for (int c = 0; c < COLS; c++)
            board[r][c] = '.';
}

void printBoard() {
    printf("\n 0 1 2 3\n");
    for (int r = 0; r < ROWS; r++) {
        for (int c = 0; c < COLS; c++)
            printf(" %c", board[r][c]);
        printf("\n");
    }
    printf("\n");
}

int dropPiece(int col, char sym) {
    if (col < 0 || col >= COLS) return -1;
    for (int r = ROWS - 1; r >= 0; r--) {
        if (board[r][col] == '.') {
            board[r][col] = sym;
            return r;
        }
    }
    return -1;
}

int checkWin(char s) {
    for (int r = 0; r < ROWS; r++)
        for (int c = 0; c <= COLS - 3; c++)
            if (board[r][c] == s && board[r][c+1] == s && board[r][c+2] == s)
                return 1;
    for (int c = 0; c < COLS; c++)
        for (int r = 0; r <= ROWS - 3; r++)
            if (board[r][c] == s && board[r+1][c] == s && board[r+2][c] == s)
                return 1;
    for (int r = 0; r <= ROWS - 3; r++)
        for (int c = 0; c <= COLS - 3; c++)
            if (board[r][c] == s && board[r+1][c+1] == s && board[r+2][c+2] == s)
                return 1;
    for (int r = 2; r < ROWS; r++)
        for (int c = 0; c <= COLS - 3; c++)
            if (board[r][c] == s && board[r-1][c+1] == s && board[r-2][c+2] == s)
                return 1;
    return 0;
}

int isFull() {
    for (int c = 0; c < COLS; c++)
        if (board[0][c] == '.') return 0;
    return 1;
}

int minimax(int depth, int isMax, int alpha, int beta) {
    if (checkWin('X')) return 100 - depth;
    if (checkWin('O')) return depth - 100;
    if (isFull() || depth == 6) return 0;

    if (isMax) {
        int best = INT_MIN;
        for (int c = 0; c < COLS; c++) {
            int r = dropPiece(c, 'X');
            if (r != -1) {
                int val = minimax(depth + 1, 0, alpha, beta);
                board[r][c] = '.';
                if (val > best) best = val;
                if (best > alpha) alpha = best;
                if (beta <= alpha) break;
            }
        }
        return best;
    } else {
        int best = INT_MAX;
        for (int c = 0; c < COLS; c++) {
            int r = dropPiece(c, 'O');
            if (r != -1) {
                int val = minimax(depth + 1, 1, alpha, beta);
                board[r][c] = '.';
                if (val < best) best = val;
                if (best < beta) beta = best;
                if (beta <= alpha) break;
            }
        }
        return best;
    }
}

int bestMoveAI() {
    int bestVal = INT_MAX, bestCol = -1;
    for (int c = 0; c < COLS; c++) {
        int r = dropPiece(c, 'O');
        if (r != -1) {
            int val = minimax(0, 1, INT_MIN, INT_MAX);
            board[r][c] = '.';
            if (val < bestVal) {
                bestVal = val;
                bestCol = c;
            }
        }
    }
    return bestCol;
}

int main() {
    initBoard();
    int turn = 0;
    printf("Connect-3 (4x4): Human is X (MAX), AI is O (MIN)\n");
    printBoard();

    while (1) {
        if (turn == 0) {
            int col;
            printf("Enter column (0-3) for X: ");
            if (scanf("%d", &col) != 1) break;
            if (dropPiece(col, 'X') == -1) {
                printf("Invalid or full column. Try again.\n");
                continue;
            }
        } else {
            int col = bestMoveAI();
            dropPiece(col, 'O');
            printf("AI (O) drops in column %d\n", col);
        }
        printBoard();
        if (checkWin('X')) { printf("Player 1 (X) Wins!\n"); break; }
        if (checkWin('O')) { printf("Player 2 / AI (O) Wins!\n"); break; }
        if (isFull()) { printf("Game is a Draw!\n"); break; }
        turn = 1 - turn;
    }
    return 0;
}
```

---

## Problem 3: University Campus Fire Evacuation Route Finder (BFS and DFS)

**Problem Statement:**
A university campus has multiple buildings connected through corridors. Due to a fire emergency, students must be evacuated from a particular building to a designated safe assembly point. Develop an AI-based evacuation route finder using BFS and DFS to identify a path from the source building to the destination.

**Requirements:**
- Represent the campus as an undirected graph.
- Implement BFS and DFS to find the evacuation route.
- Display the sequence of buildings visited.
- Compare the paths generated by BFS and DFS.
- Identify which algorithm finds the shortest path in terms of number of edges.

**Expected output:** Evacuation path and traversal sequence.

```c
#include <stdio.h>

#define V 7

const char *bldg[V] = {
    "Library", "Admin", "CS_Block", "Lab_Wing", "Canteen", "Auditorium", "Safe_Zone"
};

int adj[V][V] = {
    {0, 1, 1, 0, 0, 0, 0},
    {1, 0, 0, 1, 1, 0, 0},
    {1, 0, 0, 1, 0, 1, 0},
    {0, 1, 1, 0, 0, 0, 1},
    {0, 1, 0, 0, 0, 1, 0},
    {0, 0, 1, 0, 1, 0, 1},
    {0, 0, 0, 1, 0, 1, 0}
};

int printRoute(int parent[], int dest) {
    int path[V], len = 0, curr = dest;
    while (curr != -1) {
        path[len++] = curr;
        curr = parent[curr];
    }
    for (int i = len - 1; i >= 0; i--) {
        printf("%s%s", bldg[path[i]], i > 0 ? " -> " : "\n");
    }
    return len - 1;
}

int runBFS(int src, int dest) {
    int visited[V] = {0}, parent[V], queue[V];
    int front = 0, rear = 0;
    for (int i = 0; i < V; i++) parent[i] = -1;

    visited[src] = 1;
    queue[rear++] = src;

    printf("BFS Traversal Sequence: ");
    while (front < rear) {
        int u = queue[front++];
        printf("%s ", bldg[u]);
        if (u == dest) break;
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !visited[v]) {
                visited[v] = 1;
                parent[v] = u;
                queue[rear++] = v;
            }
        }
    }
    printf("\nBFS Evacuation Route: ");
    return printRoute(parent, dest);
}

int dfsFound = 0;
void dfsHelper(int u, int dest, int visited[], int parent[]) {
    visited[u] = 1;
    printf("%s ", bldg[u]);
    if (u == dest) {
        dfsFound = 1;
        return;
    }
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !visited[v] && !dfsFound) {
            parent[v] = u;
            dfsHelper(v, dest, visited, parent);
        }
    }
}

int runDFS(int src, int dest) {
    int visited[V] = {0}, parent[V];
    for (int i = 0; i < V; i++) parent[i] = -1;
    dfsFound = 0;
    printf("\nDFS Traversal Sequence: ");
    dfsHelper(src, dest, visited, parent);
    printf("\nDFS Evacuation Route: ");
    return printRoute(parent, dest);
}

int main() {
    int src = 0, dest = 6;
    int bfsEdges = runBFS(src, dest);
    int dfsEdges = runDFS(src, dest);

    printf("\nComparison:\n");
    printf("BFS Path Length (edges): %d\n", bfsEdges);
    printf("DFS Path Length (edges): %d\n", dfsEdges);
    if (bfsEdges <= dfsEdges)
        printf("BFS finds the shortest path in terms of number of edges.\n");
    else
        printf("DFS found a shorter path in this run.\n");
    return 0;
}
```

---

## Problem 4: Hospital Medicine Delivery Robot Route Finder (BFS and DFS)

**Problem Statement:**
A delivery robot operates inside a hospital and must transport medicines from the pharmacy to a patient's room. The hospital consists of interconnected locations such as wards, corridors, lifts and reception areas. Implement BFS and DFS to find a route between the pharmacy and the patient's room.

**Requirements:**
- Model hospital locations as graph nodes.
- Implement BFS and DFS.
- Display the visited locations and final route.
- Compare the number of nodes explored by both algorithms.

```c
#include <stdio.h>

#define V 6

const char *loc[V] = {
    "Pharmacy", "Reception", "Corridor_A", "Lift", "Ward_1", "Patient_Room"
};

int adj[V][V] = {
    {0, 1, 1, 0, 0, 0},
    {1, 0, 1, 1, 0, 0},
    {1, 1, 0, 0, 1, 0},
    {0, 1, 0, 0, 1, 1},
    {0, 0, 1, 1, 0, 1},
    {0, 0, 0, 1, 1, 0}
};

void showRoute(int parent[], int dest) {
    int path[V], len = 0, curr = dest;
    while (curr != -1) {
        path[len++] = curr;
        curr = parent[curr];
    }
    for (int i = len - 1; i >= 0; i--) {
        printf("%s%s", loc[path[i]], i > 0 ? " -> " : "\n");
    }
}

int runBFS(int src, int dest) {
    int visited[V] = {0}, parent[V], queue[V];
    int front = 0, rear = 0, explored = 0;
    for (int i = 0; i < V; i++) parent[i] = -1;

    visited[src] = 1;
    queue[rear++] = src;

    printf("BFS Visited Locations: ");
    while (front < rear) {
        int u = queue[front++];
        explored++;
        printf("%s ", loc[u]);
        if (u == dest) break;
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !visited[v]) {
                visited[v] = 1;
                parent[v] = u;
                queue[rear++] = v;
            }
        }
    }
    printf("\nBFS Final Route: ");
    showRoute(parent, dest);
    return explored;
}

int dfsFound = 0, dfsExplored = 0;
void dfsRec(int u, int dest, int visited[], int parent[]) {
    visited[u] = 1;
    dfsExplored++;
    printf("%s ", loc[u]);
    if (u == dest) {
        dfsFound = 1;
        return;
    }
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !visited[v] && !dfsFound) {
            parent[v] = u;
            dfsRec(v, dest, visited, parent);
        }
    }
}

int runDFS(int src, int dest) {
    int visited[V] = {0}, parent[V];
    for (int i = 0; i < V; i++) parent[i] = -1;
    dfsFound = 0;
    dfsExplored = 0;

    printf("\nDFS Visited Locations: ");
    dfsRec(src, dest, visited, parent);
    printf("\nDFS Final Route: ");
    showRoute(parent, dest);
    return dfsExplored;
}

int main() {
    int src = 0, dest = 5;
    int bfsNodes = runBFS(src, dest);
    int dfsNodes = runDFS(src, dest);

    printf("\nComparison of Nodes Explored:\n");
    printf("BFS explored %d nodes.\n", bfsNodes);
    printf("DFS explored %d nodes.\n", dfsNodes);
    return 0;
}
```

---

## Problem 5: Municipal Water Supply Network Connectivity (DFS and BFS)

**Problem Statement:**
A municipal water supply network consists of several interconnected junctions. The municipality wants to determine whether water can reach a particular residential area from the main water reservoir. Implement DFS and BFS to identify connectivity between the reservoir and the target junction.

**Requirements:**
- Represent junctions and pipelines as a graph.
- Check whether a path exists.
- Display the path and visited junctions.
- Identify unreachable junctions.

```c
#include <stdio.h>

#define V 7

const char *junc[V] = {
    "Reservoir", "J1", "J2", "J3", "Residential_Area", "Isolated_J5", "Isolated_J6"
};

int adj[V][V] = {
    {0, 1, 1, 0, 0, 0, 0},
    {1, 0, 0, 1, 0, 0, 0},
    {1, 0, 0, 1, 0, 0, 0},
    {0, 1, 1, 0, 1, 0, 0},
    {0, 0, 0, 1, 0, 0, 0},
    {0, 0, 0, 0, 0, 0, 1},
    {0, 0, 0, 0, 0, 1, 0}
};

void printPath(int parent[], int target) {
    int path[V], len = 0, curr = target;
    while (curr != -1) {
        path[len++] = curr;
        curr = parent[curr];
    }
    for (int i = len - 1; i >= 0; i--) {
        printf("%s%s", junc[path[i]], i > 0 ? " -> " : "\n");
    }
}

void bfsCheck(int src, int target) {
    int visited[V] = {0}, parent[V], queue[V];
    int front = 0, rear = 0;
    for (int i = 0; i < V; i++) parent[i] = -1;

    visited[src] = 1;
    queue[rear++] = src;

    printf("BFS Visited Junctions: ");
    while (front < rear) {
        int u = queue[front++];
        printf("%s ", junc[u]);
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !visited[v]) {
                visited[v] = 1;
                parent[v] = u;
                queue[rear++] = v;
            }
        }
    }
    printf("\n");
    if (visited[target]) {
        printf("BFS Status: Water CAN reach %s.\nBFS Path: ", junc[target]);
        printPath(parent, target);
    } else {
        printf("BFS Status: Water CANNOT reach %s.\n", junc[target]);
    }

    printf("Unreachable Junctions from %s: ", junc[src]);
    int any = 0;
    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            printf("%s ", junc[i]);
            any = 1;
        }
    }
    if (!any) printf("None");
    printf("\n");
}

void dfsRec(int u, int visited[], int parent[]) {
    visited[u] = 1;
    printf("%s ", junc[u]);
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !visited[v]) {
            parent[v] = u;
            dfsRec(v, visited, parent);
        }
    }
}

void dfsCheck(int src, int target) {
    int visited[V] = {0}, parent[V];
    for (int i = 0; i < V; i++) parent[i] = -1;

    printf("\nDFS Visited Junctions: ");
    dfsRec(src, visited, parent);
    printf("\n");
    if (visited[target]) {
        printf("DFS Status: Water CAN reach %s.\nDFS Path: ", junc[target]);
        printPath(parent, target);
    } else {
        printf("DFS Status: Water CANNOT reach %s.\n", junc[target]);
    }
}

int main() {
    int src = 0, target = 4;
    bfsCheck(src, target);
    dfsCheck(src, target);
    return 0;
}
```

---

## Problem 6A: Smart City Navigation System using A* Search

**Problem Statement:**
A smart city navigation system must find the optimal route between a source location and a destination. Several roads connect different locations, and each road has a specific travel distance. The system also has estimated straight-line distances from each location to the destination. Implement the $A^*$ search algorithm to determine the optimal route. Show open and closed Lists after each iteration.

```c
#include <stdio.h>
#include <limits.h>

#define V 6

const char *places[V] = {"Hub", "Mall", "Park", "Station", "TechPark", "Airport"};
int h[V] = {14, 10, 9, 5, 4, 0};
int dist[V][V] = {
    {0, 4, 5, 0, 0, 0},
    {4, 0, 2, 6, 0, 0},
    {5, 2, 0, 5, 7, 0},
    {0, 6, 5, 0, 3, 6},
    {0, 0, 7, 3, 0, 4},
    {0, 0, 0, 6, 4, 0}
};

void showOpenClosed(int open[], int closed[], int f[]) {
    int first = 1;
    printf("  OPEN   : [");
    for (int i = 0; i < V; i++) {
        if (open[i]) {
            if (!first) printf(", ");
            printf("%s(f=%d)", places[i], f[i]);
            first = 0;
        }
    }
    printf("]\n  CLOSED : [");
    first = 1;
    for (int i = 0; i < V; i++) {
        if (closed[i]) {
            if (!first) printf(", ");
            printf("%s", places[i]);
            first = 0;
        }
    }
    printf("]\n");
}

int main() {
    int start = 0, goal = 5;
    int g[V], f[V], parent[V], open[V] = {0}, closed[V] = {0};

    for (int i = 0; i < V; i++) {
        g[i] = INT_MAX;
        f[i] = INT_MAX;
        parent[i] = -1;
    }

    g[start] = 0;
    f[start] = h[start];
    open[start] = 1;

    int iter = 1;
    while (1) {
        int curr = -1, minF = INT_MAX;
        for (int i = 0; i < V; i++) {
            if (open[i] && f[i] < minF) {
                minF = f[i];
                curr = i;
            }
        }
        if (curr == -1) {
            printf("No route available.\n");
            break;
        }
        open[curr] = 0;
        closed[curr] = 1;
        printf("Iteration %d (Expanded %s):\n", iter++, places[curr]);

        if (curr == goal) {
            showOpenClosed(open, closed, f);
            int path[V], len = 0, x = goal;
            while (x != -1) {
                path[len++] = x;
                x = parent[x];
            }
            printf("Optimal Route: ");
            for (int i = len - 1; i >= 0; i--)
                printf("%s%s", places[path[i]], i > 0 ? " -> " : "\n");
            printf("Total Distance: %d km\n", g[goal]);
            break;
        }

        for (int v = 0; v < V; v++) {
            if (dist[curr][v] > 0 && !closed[v]) {
                int tg = g[curr] + dist[curr][v];
                if (!open[v] || tg < g[v]) {
                    parent[v] = curr;
                    g[v] = tg;
                    f[v] = g[v] + h[v];
                    open[v] = 1;
                }
            }
        }
        showOpenClosed(open, closed, f);
    }
    return 0;
}
```

---

## Problem 6B: Autonomous Warehouse Robot Grid Pathfinding using A* Search

**Problem Statement:**
An autonomous robot in a warehouse must move from its starting position to a target storage location while avoiding obstacles. Implement $A^*$ search to find the shortest collision-free path.

**Expected output:** Grid representation with the optimal path. Show open and closed Lists after each iteration.

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

#define R 5
#define C 5

int grid[R][C] = {
    {0, 0, 0, 1, 0},
    {1, 1, 0, 1, 0},
    {0, 0, 0, 0, 0},
    {0, 1, 1, 1, 0},
    {0, 0, 0, 0, 0}
};

int dr[4] = {-1, 1, 0, 0};
int dc[4] = {0, 0, -1, 1};

int manhattan(int r1, int c1, int r2, int c2) {
    return abs(r1 - r2) + abs(c1 - c2);
}

void printLists(int open[R][C], int closed[R][C], int f[R][C]) {
    printf("  OPEN   : ");
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++)
            if (open[i][j]) printf("(%d,%d,f=%d) ", i, j, f[i][j]);
    printf("\n  CLOSED : ");
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++)
            if (closed[i][j]) printf("(%d,%d) ", i, j);
    printf("\n");
}

int main() {
    int sr = 0, sc = 0, gr = 4, gc = 4;
    int g[R][C], f[R][C], open[R][C] = {{0}}, closed[R][C] = {{0}};
    int pr[R][C], pc[R][C];

    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) {
            g[i][j] = INT_MAX;
            f[i][j] = INT_MAX;
            pr[i][j] = -1;
            pc[i][j] = -1;
        }

    g[sr][sc] = 0;
    f[sr][sc] = manhattan(sr, sc, gr, gc);
    open[sr][sc] = 1;

    int iter = 1, found = 0;
    while (1) {
        int cr = -1, cc = -1, minF = INT_MAX;
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++)
                if (open[i][j] && f[i][j] < minF) {
                    minF = f[i][j];
                    cr = i;
                    cc = j;
                }
        if (cr == -1) break;

        open[cr][cc] = 0;
        closed[cr][cc] = 1;
        printf("Iteration %d (Expanded (%d,%d)):\n", iter++, cr, cc);

        if (cr == gr && cc == gc) {
            printLists(open, closed, f);
            found = 1;
            break;
        }

        for (int d = 0; d < 4; d++) {
            int nr = cr + dr[d], nc = cc + dc[d];
            if (nr >= 0 && nr < R && nc >= 0 && nc < C && grid[nr][nc] == 0 && !closed[nr][nc]) {
                int tg = g[cr][cc] + 1;
                if (!open[nr][nc] || tg < g[nr][nc]) {
                    g[nr][nc] = tg;
                    f[nr][nc] = tg + manhattan(nr, nc, gr, gc);
                    pr[nr][nc] = cr;
                    pc[nr][nc] = cc;
                    open[nr][nc] = 1;
                }
            }
        }
        printLists(open, closed, f);
    }

    if (found) {
        char disp[R][C];
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++)
                disp[i][j] = grid[i][j] ? '#' : '.';
        int r = gr, c = gc;
        while (r != -1 && c != -1) {
            disp[r][c] = '*';
            int tr = pr[r][c], tc = pc[r][c];
            r = tr;
            c = tc;
        }
        disp[sr][sc] = 'S';
        disp[gr][gc] = 'G';
        printf("\nWarehouse Grid with Optimal Path (*):\n");
        for (int i = 0; i < R; i++) {
            for (int j = 0; j < C; j++) printf("%c ", disp[i][j]);
            printf("\n");
        }
        printf("Path Length: %d steps\n", g[gr][gc]);
    } else {
        printf("No collision-free path found.\n");
    }
    return 0;
}
```

---

## Problem 20: Logistics Delivery Vehicle Assignment System (CSP)

**Problem Statement:**
A logistics company has five delivery vehicles and ten delivery locations. Each vehicle has a limited carrying capacity, and certain delivery locations have time restrictions. Develop and implement a CSP-based delivery assignment system.

**Requirements:**
- Define delivery locations as variables.
- Define vehicles as domains.
- Ensure vehicle capacity constraints are satisfied.
- Ensure delivery time restrictions are followed.
- Generate a valid vehicle-to-delivery assignment.

```c
#include <stdio.h>

#define LOCS 10
#define VEHS 5

int vehCap[VEHS] = {40, 35, 50, 30, 45};
int vehAvailEnd[VEHS] = {12, 14, 16, 12, 18};

int demand[LOCS] = {15, 20, 10, 25, 15, 10, 20, 15, 10, 20};
int locDeadline[LOCS] = {11, 13, 15, 16, 12, 11, 17, 14, 15, 18};

int assign[LOCS];
int vehLoad[VEHS] = {0};

int solve(int loc) {
    if (loc == LOCS) return 1;
    for (int v = 0; v < VEHS; v++) {
        if (vehLoad[v] + demand[loc] <= vehCap[v] && vehAvailEnd[v] <= locDeadline[loc] + 4) {
            assign[loc] = v;
            vehLoad[v] += demand[loc];
            if (solve(loc + 1)) return 1;
            vehLoad[v] -= demand[loc];
            assign[loc] = -1;
        }
    }
    return 0;
}

int main() {
    for (int i = 0; i < LOCS; i++) assign[i] = -1;
    if (solve(0)) {
        printf("Valid Delivery Assignment (CSP):\n");
        for (int i = 0; i < LOCS; i++)
            printf("  Location %2d (Load: %2d, Deadline: %02d:00) -> Vehicle V%d\n",
                   i + 1, demand[i], locDeadline[i], assign[i] + 1);
        printf("\nVehicle Load Summary:\n");
        for (int v = 0; v < VEHS; v++)
            printf("  Vehicle V%d: %d / %d\n", v + 1, vehLoad[v], vehCap[v]);
    } else {
        printf("No valid delivery assignment found.\n");
    }
    return 0;
}
```

---

## Problem 21: University Student Project Group Allocation System (CSP)

**Problem Statement:**
A university needs to form student project groups based on students' skills and project requirements. Each project requires specific skills, and students can participate in only one project. Develop a CSP-based project allocation system.

**Requirements:**
- Define projects as variables.
- Define eligible student groups as domains.
- Ensure that every project receives the required skills.
- Ensure that no student is assigned to multiple projects.
- Generate a valid project allocation.

```c
#include <stdio.h>

#define PROJS 3
#define STUDS 6

const char *projName[PROJS] = {"AI_Chatbot", "Web_Portal", "IoT_Drone"};
int reqSkillMask[PROJS] = {3, 5, 6};

const char *studName[STUDS] = {"S1", "S2", "S3", "S4", "S5", "S6"};
int studSkill[STUDS] = {1, 2, 4, 1, 2, 4};

int team[PROJS][2];
int used[STUDS] = {0};

int solve(int p) {
    if (p == PROJS) return 1;
    for (int i = 0; i < STUDS; i++) {
        if (used[i]) continue;
        for (int j = i + 1; j < STUDS; j++) {
            if (used[j]) continue;
            if (((studSkill[i] | studSkill[j]) & reqSkillMask[p]) == reqSkillMask[p]) {
                used[i] = used[j] = 1;
                team[p][0] = i;
                team[p][1] = j;
                if (solve(p + 1)) return 1;
                used[i] = used[j] = 0;
            }
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Valid Student Project Allocation (CSP):\n");
        for (int p = 0; p < PROJS; p++) {
            printf("  %-12s -> %s, %s\n",
                   projName[p], studName[team[p][0]], studName[team[p][1]]);
        }
    } else {
        printf("No valid project group allocation found.\n");
    }
    return 0;
}
```

---

## Problem 22: N-Queens Problem using Constraint Satisfaction (CSP)

**Problem Statement:**
Implement N-Queens problem using CSP.

```c
#include <stdio.h>
#include <stdlib.h>

#define N 8

int colOfRow[N];

int isSafe(int row, int col) {
    for (int r = 0; r < row; r++) {
        if (colOfRow[r] == col || abs(colOfRow[r] - col) == abs(r - row))
            return 0;
    }
    return 1;
}

int solve(int row) {
    if (row == N) return 1;
    for (int col = 0; col < N; col++) {
        if (isSafe(row, col)) {
            colOfRow[row] = col;
            if (solve(row + 1)) return 1;
            colOfRow[row] = -1;
        }
    }
    return 0;
}

int main() {
    for (int i = 0; i < N; i++) colOfRow[i] = -1;
    if (solve(0)) {
        printf("%d-Queens Solution (CSP):\n", N);
        for (int r = 0; r < N; r++) {
            for (int c = 0; c < N; c++)
                printf("%c ", colOfRow[r] == c ? 'Q' : '.');
            printf("\n");
        }
    } else {
        printf("No solution exists.\n");
    }
    return 0;
}
```

---

## Problem 23: Logistics Delivery Route Optimization (TSP) using Genetic Algorithm

**Problem Statement:**
A logistics company has to deliver packages to 10 different customer locations from a central warehouse. The delivery vehicle must visit every customer exactly once and return to the warehouse. The objective is to minimize the total travelling distance. Develop a Genetic Algorithm to determine the optimal delivery route.

**Requirements:**
- Represent each chromosome as a permutation of customer locations.
- Generate an initial population of random routes.
- Define fitness based on total travelling distance.
- Implement selection, crossover and mutation.
- Use an appropriate permutation-based crossover operator.
- Display the best route and minimum distance.
- Plot the improvement in fitness over generations.

**Expected output:** Optimized delivery route and total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <time.h>

#define CUSTOMERS 10
#define POP 60
#define GENS 200

double coords[CUSTOMERS + 1][2] = {
    {50, 50},
    {10, 20}, {25, 80}, {40, 15}, {65, 85}, {80, 70},
    {90, 30}, {75, 10}, {35, 60}, {15, 55}, {60, 40}
};

double distMatrix[CUSTOMERS + 1][CUSTOMERS + 1];
int pop[POP][CUSTOMERS], nextPop[POP][CUSTOMERS];

double calcDist(int route[]) {
    double d = distMatrix[0][route[0]];
    for (int i = 0; i < CUSTOMERS - 1; i++)
        d += distMatrix[route[i]][route[i + 1]];
    d += distMatrix[route[CUSTOMERS - 1]][0];
    return d;
}

void shuffle(int arr[], int n) {
    for (int i = n - 1; i > 0; i--) {
        int j = rand() % (i + 1);
        int t = arr[i]; arr[i] = arr[j]; arr[j] = t;
    }
}

void orderCrossover(int p1[], int p2[], int child[]) {
    int a = rand() % CUSTOMERS;
    int b = rand() % CUSTOMERS;
    if (a > b) { int t = a; a = b; b = t; }
    int used[CUSTOMERS + 1] = {0};
    for (int i = 0; i < CUSTOMERS; i++) child[i] = -1;
    for (int i = a; i <= b; i++) {
        child[i] = p1[i];
        used[p1[i]] = 1;
    }
    int pos = (b + 1) % CUSTOMERS;
    for (int i = 0; i < CUSTOMERS; i++) {
        int gene = p2[(b + 1 + i) % CUSTOMERS];
        if (!used[gene]) {
            child[pos] = gene;
            pos = (pos + 1) % CUSTOMERS;
        }
    }
}

void mutate(int route[]) {
    if ((rand() % 100) < 20) {
        int i = rand() % CUSTOMERS;
        int j = rand() % CUSTOMERS;
        int t = route[i]; route[i] = route[j]; route[j] = t;
    }
}

int tournament() {
    int best = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int c = rand() % POP;
        if (calcDist(pop[c]) < calcDist(pop[best])) best = c;
    }
    return best;
}

int main() {
    srand(42);
    for (int i = 0; i <= CUSTOMERS; i++)
        for (int j = 0; j <= CUSTOMERS; j++) {
            double dx = coords[i][0] - coords[j][0];
            double dy = coords[i][1] - coords[j][1];
            distMatrix[i][j] = sqrt(dx * dx + dy * dy);
        }

    for (int i = 0; i < POP; i++) {
        for (int j = 0; j < CUSTOMERS; j++) pop[i][j] = j + 1;
        shuffle(pop[i], CUSTOMERS);
    }

    int bestRoute[CUSTOMERS];
    double bestDist = 1e9;
    printf("Generation vs Best Distance (ASCII Plot):\n");
    for (int g = 0; g < GENS; g++) {
        int elite = 0;
        double eliteDist = calcDist(pop[0]);
        for (int i = 1; i < POP; i++) {
            double d = calcDist(pop[i]);
            if (d < eliteDist) { eliteDist = d; elite = i; }
        }
        if (eliteDist < bestDist) {
            bestDist = eliteDist;
            for (int j = 0; j < CUSTOMERS; j++) bestRoute[j] = pop[elite][j];
        }
        if (g % 25 == 0 || g == GENS - 1) {
            int bars = (int)(bestDist / 10.0);
            printf("Gen %3d | %6.2f | ", g, bestDist);
            for (int b = 0; b < bars && b < 50; b++) printf("#");
            printf("\n");
        }
        for (int j = 0; j < CUSTOMERS; j++) nextPop[0][j] = pop[elite][j];
        for (int i = 1; i < POP; i++) {
            int p1 = tournament();
            int p2 = tournament();
            orderCrossover(pop[p1], pop[p2], nextPop[i]);
            mutate(nextPop[i]);
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < CUSTOMERS; j++) pop[i][j] = nextPop[i][j];
    }

    printf("\nBest Delivery Route: W -> ");
    for (int i = 0; i < CUSTOMERS; i++) printf("C%d -> ", bestRoute[i]);
    printf("W\nMinimum Total Distance: %.2f\n", bestDist);
    return 0;
}
```

---

## Problem 24: IT Employee-Task Assignment Optimization using Genetic Algorithm

**Problem Statement:**
An IT company has 8 employees and 8 software development tasks. Each employee has a different skill level, and each task has a specific skill requirement. The company wants to assign one task to each employee such that the overall productivity is maximized. Develop a Genetic Algorithm to find the optimal employee-task assignment.

**Requirements:**
- Represent each chromosome as an employee-task assignment.
- Define a fitness function based on employee-task compatibility.
- Apply selection, crossover and mutation.
- Ensure that every task is assigned to exactly one employee.
- Identify the assignment with maximum productivity.

**Expected output:** Optimal employee-task allocation and total productivity score.

```c
#include <stdio.h>
#include <stdlib.h>

#define N 8
#define POP 50
#define GENS 150

int prod[N][N] = {
    {82, 65, 70, 90, 60, 75, 88, 72},
    {60, 91, 78, 66, 85, 70, 62, 80},
    {75, 68, 94, 72, 64, 83, 71, 69},
    {88, 74, 62, 95, 79, 68, 84, 77},
    {67, 83, 71, 60, 92, 76, 65, 89},
    {79, 70, 86, 74, 68, 93, 72, 64},
    {85, 62, 77, 81, 73, 69, 96, 75},
    {71, 88, 69, 77, 84, 72, 66, 94}
};

int pop[POP][N], nextPop[POP][N];

int fitness(int c[]) {
    int sum = 0;
    for (int i = 0; i < N; i++) sum += prod[i][c[i]];
    return sum;
}

void shuffle(int a[]) {
    for (int i = N - 1; i > 0; i--) {
        int j = rand() % (i + 1);
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}

void crossover(int p1[], int p2[], int ch[]) {
    int cut = 1 + rand() % (N - 1);
    int used[N] = {0};
    for (int i = 0; i < cut; i++) {
        ch[i] = p1[i];
        used[p1[i]] = 1;
    }
    int idx = cut;
    for (int i = 0; i < N; i++) {
        if (!used[p2[i]]) ch[idx++] = p2[i];
    }
}

void mutate(int c[]) {
    if (rand() % 100 < 20) {
        int i = rand() % N, j = rand() % N;
        int t = c[i]; c[i] = c[j]; c[j] = t;
    }
}

int selectParent() {
    int best = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int r = rand() % POP;
        if (fitness(pop[r]) > fitness(pop[best])) best = r;
    }
    return best;
}

int main() {
    srand(42);
    for (int i = 0; i < POP; i++) {
        for (int j = 0; j < N; j++) pop[i][j] = j;
        shuffle(pop[i]);
    }

    int bestSol[N], bestFit = -1;
    for (int g = 0; g < GENS; g++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (fitness(pop[i]) > fitness(pop[elite])) elite = i;
        if (fitness(pop[elite]) > bestFit) {
            bestFit = fitness(pop[elite]);
            for (int j = 0; j < N; j++) bestSol[j] = pop[elite][j];
        }
        for (int j = 0; j < N; j++) nextPop[0][j] = pop[elite][j];
        for (int i = 1; i < POP; i++) {
            crossover(pop[selectParent()], pop[selectParent()], nextPop[i]);
            mutate(nextPop[i]);
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < N; j++) pop[i][j] = nextPop[i][j];
    }

    printf("Optimal Employee-Task Allocation (GA):\n");
    for (int i = 0; i < N; i++)
        printf("  Employee E%d -> Task T%d (Productivity: %d)\n", i + 1, bestSol[i] + 1, prod[i][bestSol[i]]);
    printf("Total Productivity Score: %d\n", bestFit);
    return 0;
}
```

---

## Problem 25: Examination Timetable Optimization using Genetic Algorithm

**Problem Statement:**
A university needs to schedule examinations for 10 subjects across five days with three available time slots per day. Some subjects have common students, and therefore they cannot be scheduled simultaneously. The objective is to minimize examination conflicts and distribute examinations efficiently. Develop a Genetic Algorithm for examination timetable optimization.

**Requirements:**
- Represent each chromosome as a timetable.
- Define a fitness function that penalizes examination conflicts.
- Apply selection, crossover and mutation.
- Ensure that conflicting subjects are not scheduled simultaneously.
- Display the optimized timetable and fitness score.

**Expected output:** Conflict-free or minimum-conflict examination timetable.

```c
#include <stdio.h>
#include <stdlib.h>

#define SUBS 10
#define SLOTS 15
#define POP 60
#define GENS 200

int conflict[SUBS][SUBS] = {
    {0,1,1,0,0,0,0,0,0,0},
    {1,0,1,1,0,0,0,0,0,0},
    {1,1,0,0,1,0,0,0,0,0},
    {0,1,0,0,1,1,0,0,0,0},
    {0,0,1,1,0,1,1,0,0,0},
    {0,0,0,1,1,0,1,1,0,0},
    {0,0,0,0,1,1,0,1,1,0},
    {0,0,0,0,0,1,1,0,1,1},
    {0,0,0,0,0,0,1,1,0,1},
    {0,0,0,0,0,0,0,1,1,0}
};

int pop[POP][SUBS], nextPop[POP][SUBS];

int countConflicts(int tt[]) {
    int c = 0;
    for (int i = 0; i < SUBS; i++)
        for (int j = i + 1; j < SUBS; j++)
            if (conflict[i][j] && tt[i] == tt[j]) c++;
    return c;
}

double fitness(int tt[]) {
    int conf = countConflicts(tt);
    return 100.0 / (1.0 + conf * 10.0);
}

int selectParent() {
    int b = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int r = rand() % POP;
        if (fitness(pop[r]) > fitness(pop[b])) b = r;
    }
    return b;
}

int main() {
    srand(42);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < SUBS; j++) pop[i][j] = rand() % SLOTS;

    int bestTT[SUBS], bestConf = 999;
    for (int g = 0; g < GENS; g++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (fitness(pop[i]) > fitness(pop[elite])) elite = i;
        int c = countConflicts(pop[elite]);
        if (c < bestConf) {
            bestConf = c;
            for (int j = 0; j < SUBS; j++) bestTT[j] = pop[elite][j];
        }
        if (bestConf == 0) break;
        for (int j = 0; j < SUBS; j++) nextPop[0][j] = pop[elite][j];
        for (int i = 1; i < POP; i++) {
            int p1 = selectParent(), p2 = selectParent();
            int pt = rand() % SUBS;
            for (int j = 0; j < SUBS; j++)
                nextPop[i][j] = (j < pt) ? pop[p1][j] : pop[p2][j];
            if (rand() % 100 < 25)
                nextPop[i][rand() % SUBS] = rand() % SLOTS;
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < SUBS; j++) pop[i][j] = nextPop[i][j];
    }

    printf("Optimized Examination Timetable (GA):\n");
    for (int i = 0; i < SUBS; i++)
        printf("  Subject S%02d -> Day %d, Slot %d\n", i + 1, bestTT[i] / 3 + 1, bestTT[i] % 3 + 1);
    printf("Conflicts: %d | Fitness Score: %.2f\n", bestConf, fitness(bestTT));
    return 0;
}
```

---

## Problem 29: Traffic Signal Green Duration Optimization using Genetic Algorithm

**Problem Statement:**
A city has four interconnected traffic signals. Each signal controls traffic movement in different directions, and each direction experiences different traffic volumes. Develop a Genetic Algorithm to optimize the green signal duration to minimize the average waiting time of vehicles.

**Requirements:**
- Represent signal durations as chromosomes.
- Define fitness based on average vehicle waiting time.
- Set minimum and maximum green signal duration constraints.
- Apply crossover and mutation.
- Compare optimized and initial signal timings.

**Expected output:** Optimized traffic signal timings and reduced waiting time.

```c
#include <stdio.h>
#include <stdlib.h>

#define SIGS 4
#define POP 50
#define GENS 150
#define MIN_G 15.0
#define MAX_G 90.0

double arrivalRate[SIGS] = {0.45, 0.30, 0.55, 0.25};
double satFlow[SIGS] = {1.0, 1.0, 1.0, 1.0};
double pop[POP][SIGS], nextPop[POP][SIGS];

double avgWaitTime(double g[]) {
    double cycle = 12.0;
    for (int i = 0; i < SIGS; i++) cycle += g[i];
    double totalWait = 0;
    for (int i = 0; i < SIGS; i++) {
        double ratio = g[i] / cycle;
        double redRatio = 1.0 - ratio;
        double degSat = arrivalRate[i] / (satFlow[i] * ratio);
        double wait = (0.5 * cycle * redRatio * redRatio) / (1.0 - arrivalRate[i] / satFlow[i]);
        if (degSat > 0.95) wait += (degSat - 0.95) * 200.0;
        totalWait += wait;
    }
    return totalWait / SIGS;
}

double randRange(double a, double b) {
    return a + (b - a) * ((double)rand() / RAND_MAX);
}

int selectParent() {
    int b = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int r = rand() % POP;
        if (avgWaitTime(pop[r]) < avgWaitTime(pop[b])) b = r;
    }
    return b;
}

int main() {
    srand(42);
    double initial[SIGS] = {30, 30, 30, 30};
    printf("Initial Signal Timings: [30, 30, 30, 30] sec | Avg Wait: %.2f sec\n", avgWaitTime(initial));

    for (int i = 0; i < POP; i++)
        for (int s = 0; s < SIGS; s++) pop[i][s] = randRange(MIN_G, MAX_G);

    double best[SIGS], bestWait = 1e9;
    for (int gen = 0; gen < GENS; gen++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (avgWaitTime(pop[i]) < avgWaitTime(pop[elite])) elite = i;
        double w = avgWaitTime(pop[elite]);
        if (w < bestWait) {
            bestWait = w;
            for (int s = 0; s < SIGS; s++) best[s] = pop[elite][s];
        }
        for (int s = 0; s < SIGS; s++) nextPop[0][s] = pop[elite][s];
        for (int i = 1; i < POP; i++) {
            int p1 = selectParent(), p2 = selectParent();
            double alpha = (double)rand() / RAND_MAX;
            for (int s = 0; s < SIGS; s++) {
                double val = alpha * pop[p1][s] + (1.0 - alpha) * pop[p2][s];
                if (rand() % 100 < 20) val += randRange(-5.0, 5.0);
                if (val < MIN_G) val = MIN_G;
                if (val > MAX_G) val = MAX_G;
                nextPop[i][s] = val;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int s = 0; s < SIGS; s++) pop[i][s] = nextPop[i][s];
    }

    printf("Optimized Signal Timings (GA): [");
    for (int s = 0; s < SIGS; s++) printf("%.1f%s", best[s], s < SIGS - 1 ? ", " : "");
    printf("] sec | Avg Wait: %.2f sec\n", bestWait);
    return 0;
}
```

---

## Problem 30: Economic Load Dispatch Optimization using Genetic Algorithm

**Problem Statement:**
A power generation company operates five generators with different generation capacities and operating costs. The objective is to determine the generation output of each generator to satisfy a specified electricity demand while minimizing the total generation cost. Develop a Genetic Algorithm for economic load dispatch.

**Requirements:**
- Represent generator outputs as chromosomes.
- Define fitness based on total generation cost.
- Ensure that total generation meets the required demand.
- Consider generator capacity constraints.
- Generate the minimum-cost generation schedule.

**Expected output:** Optimal generator output and total generation cost.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define GENS_NUM 5
#define POP 60
#define ITER 300
#define DEMAND 500.0

double pMin[GENS_NUM] = {50, 40, 60, 50, 30};
double pMax[GENS_NUM] = {150, 140, 160, 130, 120};
double aCoef[GENS_NUM] = {0.008, 0.009, 0.007, 0.010, 0.006};
double bCoef[GENS_NUM] = {7.0, 6.3, 6.8, 7.2, 6.5};
double cCoef[GENS_NUM] = {200, 180, 140, 160, 150};

double pop[POP][GENS_NUM], nextPop[POP][GENS_NUM];

double totalCost(double p[]) {
    double cost = 0, sum = 0;
    for (int i = 0; i < GENS_NUM; i++) {
        cost += aCoef[i] * p[i] * p[i] + bCoef[i] * p[i] + cCoef[i];
        sum += p[i];
    }
    cost += fabs(sum - DEMAND) * 100.0;
    return cost;
}

double randRange(double lo, double hi) {
    return lo + (hi - lo) * ((double)rand() / RAND_MAX);
}

int selectParent() {
    int b = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int r = rand() % POP;
        if (totalCost(pop[r]) < totalCost(pop[b])) b = r;
    }
    return b;
}

int main() {
    srand(42);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < GENS_NUM; j++) pop[i][j] = randRange(pMin[j], pMax[j]);

    double best[GENS_NUM], bestCost = 1e12;
    for (int it = 0; it < ITER; it++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (totalCost(pop[i]) < totalCost(pop[elite])) elite = i;
        double c = totalCost(pop[elite]);
        if (c < bestCost) {
            bestCost = c;
            for (int j = 0; j < GENS_NUM; j++) best[j] = pop[elite][j];
        }
        for (int j = 0; j < GENS_NUM; j++) nextPop[0][j] = pop[elite][j];
        for (int i = 1; i < POP; i++) {
            int p1 = selectParent(), p2 = selectParent();
            double alpha = (double)rand() / RAND_MAX;
            for (int j = 0; j < GENS_NUM; j++) {
                double val = alpha * pop[p1][j] + (1.0 - alpha) * pop[p2][j];
                if (rand() % 100 < 20) val += randRange(-10.0, 10.0);
                if (val < pMin[j]) val = pMin[j];
                if (val > pMax[j]) val = pMax[j];
                nextPop[i][j] = val;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < GENS_NUM; j++) pop[i][j] = nextPop[i][j];
    }

    double sumP = 0, realCost = 0;
    printf("Optimal Economic Load Dispatch (GA) for Demand %.1f MW:\n", DEMAND);
    for (int j = 0; j < GENS_NUM; j++) {
        double gc = aCoef[j] * best[j] * best[j] + bCoef[j] * best[j] + cCoef[j];
        printf("  Generator G%d: %6.2f MW (Limits %.0f-%.0f) | Cost: %.2f\n",
               j + 1, best[j], pMin[j], pMax[j], gc);
        sumP += best[j];
        realCost += gc;
    }
    printf("Total Output: %.2f MW | Total Generation Cost: %.2f\n", sumP, realCost);
    return 0;
}
```

---

## Problem 31: Communication Network Routing Optimization using Genetic Algorithm

**Problem Statement:**
A communication network consists of 10 routers interconnected through multiple links. Each link has a different transmission cost, and the objective is to identify a low-cost path between a source and destination. Implement a Genetic Algorithm to optimize network routing.

**Requirements:**
- Represent a candidate route as a chromosome.
- Define fitness using total routing cost.
- Ensure that routes contain valid connected links.
- Apply selection, crossover and mutation.
- Identify the route with minimum cost.

**Expected output:** Optimized network path and total routing cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 10
#define POP 40
#define GENS 100

int costMat[V][V] = {
    {0, 4, 2, 0, 0, 0, 0, 0, 0, 0},
    {4, 0, 1, 5, 0, 0, 0, 0, 0, 0},
    {2, 1, 0, 8, 10, 0, 0, 0, 0, 0},
    {0, 5, 8, 0, 2, 6, 0, 0, 0, 0},
    {0, 0, 10, 2, 0, 3, 5, 0, 0, 0},
    {0, 0, 0, 6, 3, 0, 2, 4, 0, 0},
    {0, 0, 0, 0, 5, 2, 0, 3, 6, 0},
    {0, 0, 0, 0, 0, 4, 3, 0, 2, 5},
    {0, 0, 0, 0, 0, 0, 6, 2, 0, 3},
    {0, 0, 0, 0, 0, 0, 0, 5, 3, 0}
};

typedef struct {
    int nodes[V];
    int len;
    int cost;
} Path;

int calcCost(Path *p) {
    int c = 0;
    for (int i = 0; i < p->len - 1; i++) {
        int w = costMat[p->nodes[i]][p->nodes[i + 1]];
        if (w == 0) return 99999;
        c += w;
    }
    return c;
}

void randomValidPath(Path *p, int src, int dst) {
    for (int attempt = 0; attempt < 200; attempt++) {
        int vis[V] = {0};
        p->nodes[0] = src;
        p->len = 1;
        vis[src] = 1;
        int curr = src;
        while (curr != dst && p->len < V) {
            int cand[V], cnt = 0;
            for (int v = 0; v < V; v++)
                if (costMat[curr][v] > 0 && !vis[v]) cand[cnt++] = v;
            if (cnt == 0) break;
            int nxt = cand[rand() % cnt];
            p->nodes[p->len++] = nxt;
            vis[nxt] = 1;
            curr = nxt;
        }
        if (curr == dst) {
            p->cost = calcCost(p);
            return;
        }
    }
    p->len = 2; p->nodes[0] = src; p->nodes[1] = dst; p->cost = 99999;
}

void crossover(Path *a, Path *b, Path *out) {
    for (int i = 1; i < a->len - 1; i++) {
        for (int j = 1; j < b->len - 1; j++) {
            if (a->nodes[i] == b->nodes[j]) {
                int len = 0, used[V] = {0}, valid = 1;
                for (int k = 0; k <= i; k++) {
                    out->nodes[len++] = a->nodes[k];
                    used[a->nodes[k]] = 1;
                }
                for (int k = j + 1; k < b->len; k++) {
                    if (used[b->nodes[k]] || len >= V) { valid = 0; break; }
                    out->nodes[len++] = b->nodes[k];
                    used[b->nodes[k]] = 1;
                }
                if (valid) {
                    out->len = len;
                    out->cost = calcCost(out);
                    return;
                }
            }
        }
    }
    *out = (a->cost < b->cost) ? *a : *b;
}

int main() {
    srand(42);
    int src = 0, dst = 9;
    Path pop[POP], nextPop[POP], best;
    best.cost = 99999;

    for (int i = 0; i < POP; i++) {
        randomValidPath(&pop[i], src, dst);
        if (pop[i].cost < best.cost) best = pop[i];
    }

    for (int g = 0; g < GENS; g++) {
        nextPop[0] = best;
        for (int i = 1; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = pop[a].cost < pop[b].cost ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = pop[a].cost < pop[b].cost ? a : b;
            crossover(&pop[p1], &pop[p2], &nextPop[i]);
            if (rand() % 100 < 25) randomValidPath(&nextPop[i], src, dst);
            if (nextPop[i].cost < best.cost) best = nextPop[i];
        }
        for (int i = 0; i < POP; i++) pop[i] = nextPop[i];
    }

    printf("Optimized Network Path (GA) from R%d to R%d:\n  ", src, dst);
    for (int i = 0; i < best.len; i++)
        printf("R%d%s", best.nodes[i], i < best.len - 1 ? " -> " : "\n");
    printf("Total Routing Cost: %d\n", best.cost);
    return 0;
}
```

---

## Problem 32: Feature Selection for Machine Learning using Genetic Algorithm

**Problem Statement:**
A machine learning dataset contains 20 input features. Some features are irrelevant or redundant, and using all features may increase computational complexity. Develop a Genetic Algorithm to identify an optimal subset of features that maximizes classification accuracy while minimizing the number of selected features.

**Requirements:**
- Represent each chromosome using a binary string of length 20.
- 1 indicates selected feature and 0 indicates excluded feature.
- Define fitness using classification accuracy and feature count.
- Apply selection, crossover and mutation.
- Compare model performance using all features and selected features.

**Expected output:** Optimal feature subset and classification performance.

```c
#include <stdio.h>
#include <stdlib.h>

#define FEATS 20
#define POP 50
#define GENS 120

double featRelevance[FEATS] = {
    0.12, 0.01, 0.14, 0.00, 0.11, 0.02, 0.15, 0.00, 0.10, 0.01,
    0.09, 0.00, 0.13, 0.02, 0.01, 0.08, 0.00, 0.01, 0.07, 0.00
};

int pop[POP][FEATS], nextPop[POP][FEATS];

double evalAccuracy(int mask[]) {
    double acc = 0.50;
    int noisy = 0;
    for (int i = 0; i < FEATS; i++) {
        if (mask[i]) {
            if (featRelevance[i] >= 0.05) acc += featRelevance[i] * 0.45;
            else noisy++;
        }
    }
    acc -= noisy * 0.012;
    if (acc > 0.99) acc = 0.99;
    if (acc < 0.40) acc = 0.40;
    return acc;
}

double fitness(int mask[]) {
    int count = 0;
    for (int i = 0; i < FEATS; i++) count += mask[i];
    if (count == 0) return 0.0;
    return evalAccuracy(mask) - 0.008 * count;
}

int selectParent() {
    int b = rand() % POP;
    for (int i = 0; i < 3; i++) {
        int r = rand() % POP;
        if (fitness(pop[r]) > fitness(pop[b])) b = r;
    }
    return b;
}

int main() {
    srand(42);
    int allMask[FEATS];
    for (int i = 0; i < FEATS; i++) allMask[i] = 1;
    printf("All Features (20/20) Accuracy: %.2f%%\n", evalAccuracy(allMask) * 100.0);

    for (int i = 0; i < POP; i++)
        for (int f = 0; f < FEATS; f++) pop[i][f] = rand() % 2;

    int best[FEATS];
    double bestFit = -1.0;
    for (int g = 0; g < GENS; g++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (fitness(pop[i]) > fitness(pop[elite])) elite = i;
        if (fitness(pop[elite]) > bestFit) {
            bestFit = fitness(pop[elite]);
            for (int f = 0; f < FEATS; f++) best[f] = pop[elite][f];
        }
        for (int f = 0; f < FEATS; f++) nextPop[0][f] = pop[elite][f];
        for (int i = 1; i < POP; i++) {
            int p1 = selectParent(), p2 = selectParent();
            int pt = rand() % FEATS;
            for (int f = 0; f < FEATS; f++) {
                nextPop[i][f] = (f < pt) ? pop[p1][f] : pop[p2][f];
                if (rand() % 100 < 5) nextPop[i][f] = 1 - nextPop[i][f];
            }
        }
        for (int i = 0; i < POP; i++)
            for (int f = 0; f < FEATS; f++) pop[i][f] = nextPop[i][f];
    }

    int count = 0;
    printf("Selected Feature Mask: ");
    for (int f = 0; f < FEATS; f++) {
        printf("%d", best[f]);
        count += best[f];
    }
    printf("\nSelected Feature Count: %d / %d\n", count, FEATS);
    printf("Selected Features Accuracy: %.2f%%\n", evalAccuracy(best) * 100.0);
    return 0;
}
```

---

## Problem 33: Neural Network Hyperparameter Optimization using Genetic Algorithm

**Problem Statement:**
A researcher wants to optimize the hyperparameters of a neural network to improve classification performance. The parameters include learning rate, number of hidden layers, number of neurons and batch size. Develop a Genetic Algorithm to identify an effective hyperparameter combination.

**Requirements:**
- Represent hyperparameters as chromosomes.
- Define fitness using validation accuracy or another suitable validation metric.
- Apply selection, crossover and mutation.
- Evaluate different generations.
- Identify the best hyperparameter combination.

**Expected output:** Optimized hyperparameters and corresponding model performance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define POP 40
#define GENS 80

typedef struct {
    double lr;
    int layers;
    int neurons;
    int batch;
} HyperParams;

double randRange(double a, double b) {
    return a + (b - a) * ((double)rand() / RAND_MAX);
}

double evalValAcc(HyperParams h) {
    double lrTerm = exp(-pow((log10(h.lr) + 2.7), 2) / 0.5);
    double layerTerm = exp(-pow(h.layers - 3.0, 2) / 2.5);
    double neuronTerm = exp(-pow((h.neurons - 128.0) / 64.0, 2));
    double batchTerm = exp(-pow((h.batch - 32.0) / 32.0, 2));
    return 0.55 + 0.42 * (0.35 * lrTerm + 0.25 * layerTerm + 0.25 * neuronTerm + 0.15 * batchTerm);
}

HyperParams randomHP() {
    int batches[4] = {16, 32, 64, 128};
    HyperParams h;
    h.lr = pow(10.0, randRange(-4.0, -1.0));
    h.layers = 1 + rand() % 5;
    h.neurons = 16 * (1 + rand() % 16);
    h.batch = batches[rand() % 4];
    return h;
}

int main() {
    srand(42);
    int batches[4] = {16, 32, 64, 128};
    HyperParams pop[POP], nextPop[POP], best;
    double bestAcc = -1.0;

    for (int i = 0; i < POP; i++) pop[i] = randomHP();

    for (int g = 0; g < GENS; g++) {
        int elite = 0;
        for (int i = 1; i < POP; i++)
            if (evalValAcc(pop[i]) > evalValAcc(pop[elite])) elite = i;
        double acc = evalValAcc(pop[elite]);
        if (acc > bestAcc) { bestAcc = acc; best = pop[elite]; }
        if (g % 20 == 0 || g == GENS - 1)
            printf("Gen %2d | Best Val Accuracy: %.2f%%\n", g, bestAcc * 100.0);
        nextPop[0] = pop[elite];
        for (int i = 1; i < POP; i++) {
            int p1 = rand() % POP, p2 = rand() % POP;
            if (evalValAcc(pop[p2]) > evalValAcc(pop[p1])) p1 = p2;
            int p3 = rand() % POP, p4 = rand() % POP;
            if (evalValAcc(pop[p4]) > evalValAcc(pop[p3])) p3 = p4;
            HyperParams c;
            c.lr = (rand() % 2) ? pop[p1].lr : pop[p3].lr;
            c.layers = (rand() % 2) ? pop[p1].layers : pop[p3].layers;
            c.neurons = (rand() % 2) ? pop[p1].neurons : pop[p3].neurons;
            c.batch = (rand() % 2) ? pop[p1].batch : pop[p3].batch;
            if (rand() % 100 < 20) c.lr = pow(10.0, randRange(-4.0, -1.0));
            if (rand() % 100 < 20) c.layers = 1 + rand() % 5;
            if (rand() % 100 < 20) c.neurons = 16 * (1 + rand() % 16);
            if (rand() % 100 < 20) c.batch = batches[rand() % 4];
            nextPop[i] = c;
        }
        for (int i = 0; i < POP; i++) pop[i] = nextPop[i];
    }

    printf("\nOptimized Hyperparameters (GA):\n");
    printf("  Learning Rate : %.5f\n", best.lr);
    printf("  Hidden Layers : %d\n", best.layers);
    printf("  Neurons/Layer : %d\n", best.neurons);
    printf("  Batch Size    : %d\n", best.batch);
    printf("  Val Accuracy  : %.2f%%\n", bestAcc * 100.0);
    return 0;
}
```

---

## Problem 45: Computer Network Routing Optimization using PSO

**Problem Statement:**
A computer network consists of 10 routers interconnected through communication links. Each link has a different transmission cost and delay. Develop a PSO-based optimization system to find an efficient path between a source router and destination router.

**Requirements:**
- Represent particles as candidate network paths.
- Define fitness using transmission cost and delay.
- Ensure that selected paths contain valid network links.
- Implement pBest and gBest.
- Identify the best routing path.

**Expected output:** Optimized network path with minimum routing cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 10
#define SWARM 35
#define ITERS 100

int costM[V][V] = {
    {0, 4, 2, 0, 0, 0, 0, 0, 0, 0},
    {4, 0, 1, 5, 0, 0, 0, 0, 0, 0},
    {2, 1, 0, 8, 9, 0, 0, 0, 0, 0},
    {0, 5, 8, 0, 2, 6, 0, 0, 0, 0},
    {0, 0, 9, 2, 0, 3, 5, 0, 0, 0},
    {0, 0, 0, 6, 3, 0, 2, 4, 0, 0},
    {0, 0, 0, 0, 5, 2, 0, 3, 6, 0},
    {0, 0, 0, 0, 0, 4, 3, 0, 2, 5},
    {0, 0, 0, 0, 0, 0, 6, 2, 0, 3},
    {0, 0, 0, 0, 0, 0, 0, 5, 3, 0}
};

int delayM[V][V] = {
    {0, 3, 5, 0, 0, 0, 0, 0, 0, 0},
    {3, 0, 2, 4, 0, 0, 0, 0, 0, 0},
    {5, 2, 0, 6, 7, 0, 0, 0, 0, 0},
    {0, 4, 6, 0, 2, 5, 0, 0, 0, 0},
    {0, 0, 7, 2, 0, 3, 4, 0, 0, 0},
    {0, 0, 0, 5, 3, 0, 2, 4, 0, 0},
    {0, 0, 0, 0, 4, 2, 0, 3, 5, 0},
    {0, 0, 0, 0, 0, 4, 3, 0, 2, 4},
    {0, 0, 0, 0, 0, 0, 5, 2, 0, 2},
    {0, 0, 0, 0, 0, 0, 0, 4, 2, 0}
};

double randU() { return (double)rand() / RAND_MAX; }

double decodePath(double prio[], int src, int dst, int path[], int *len) {
    int vis[V] = {0}, curr = src;
    *len = 0;
    path[(*len)++] = curr;
    vis[curr] = 1;
    double total = 0;
    while (curr != dst) {
        int nxt = -1;
        double bestP = -1e9;
        for (int v = 0; v < V; v++) {
            if (costM[curr][v] > 0 && !vis[v] && prio[v] > bestP) {
                bestP = prio[v];
                nxt = v;
            }
        }
        if (nxt == -1) return 1e6;
        total += costM[curr][nxt] + delayM[curr][nxt];
        curr = nxt;
        vis[curr] = 1;
        path[(*len)++] = curr;
    }
    return total;
}

int main() {
    srand(42);
    int src = 0, dst = 9;
    double pos[SWARM][V], vel[SWARM][V], pBest[SWARM][V], pVal[SWARM];
    double gBest[V], gVal = 1e9;
    int tmpPath[V], tmpLen;

    for (int i = 0; i < SWARM; i++) {
        for (int v = 0; v < V; v++) {
            pos[i][v] = randU() * 10.0;
            vel[i][v] = (randU() - 0.5) * 2.0;
            pBest[i][v] = pos[i][v];
        }
        pVal[i] = decodePath(pos[i], src, dst, tmpPath, &tmpLen);
        if (pVal[i] < gVal) {
            gVal = pVal[i];
            for (int v = 0; v < V; v++) gBest[v] = pos[i][v];
        }
    }

    for (int it = 0; it < ITERS; it++) {
        for (int i = 0; i < SWARM; i++) {
            for (int v = 0; v < V; v++) {
                vel[i][v] = 0.7 * vel[i][v]
                    + 1.5 * randU() * (pBest[i][v] - pos[i][v])
                    + 1.5 * randU() * (gBest[v] - pos[i][v]);
                pos[i][v] += vel[i][v];
            }
            double val = decodePath(pos[i], src, dst, tmpPath, &tmpLen);
            if (val < pVal[i]) {
                pVal[i] = val;
                for (int v = 0; v < V; v++) pBest[i][v] = pos[i][v];
                if (val < gVal) {
                    gVal = val;
                    for (int v = 0; v < V; v++) gBest[v] = pos[i][v];
                }
            }
        }
    }

    int bestPath[V], bestLen;
    decodePath(gBest, src, dst, bestPath, &bestLen);
    printf("Optimized Network Path (PSO) from R%d to R%d:\n  ", src, dst);
    for (int i = 0; i < bestLen; i++)
        printf("R%d%s", bestPath[i], i < bestLen - 1 ? " -> " : "\n");
    printf("Minimum Combined Routing Cost + Delay: %.2f\n", gVal);
    return 0;
}
```

---

## Problem 46: Medical Image Multi-Threshold Segmentation (Otsu) using PSO

**Problem Statement:**
A medical imaging application needs to segment an image into different regions based on pixel intensity. Develop a PSO-based image segmentation system to identify optimal intensity thresholds.

**Requirements:**
- Represent each particle as a set of image segmentation thresholds.
- Define fitness using Otsu's between-class variance or another suitable segmentation objective.
- Implement particle position and velocity updates.
- Identify optimal thresholds.
- Compare the original image and segmented image.

**Expected output:** Segmented image and optimal threshold values.

```c
#include <stdio.h>
#include <stdlib.h>

#define IMG_R 6
#define IMG_C 6
#define SWARM 25
#define ITERS 80

int image[IMG_R][IMG_C] = {
    {22, 28, 30, 120, 125, 220},
    {25, 32, 118, 130, 215, 230},
    {20, 115, 128, 135, 225, 240},
    {35, 122, 140, 210, 228, 235},
    {26, 30, 116, 124, 218, 222},
    {18, 24, 29, 119, 132, 238}
};

double hist[256];

double randU() { return (double)rand() / RAND_MAX; }

double otsuVariance(int t1, int t2) {
    if (t1 >= t2) return -1.0;
    double w0 = 0, w1 = 0, w2 = 0, u0 = 0, u1 = 0, u2 = 0;
    for (int i = 0; i <= t1; i++) { w0 += hist[i]; u0 += i * hist[i]; }
    for (int i = t1 + 1; i <= t2; i++) { w1 += hist[i]; u1 += i * hist[i]; }
    for (int i = t2 + 1; i < 256; i++) { w2 += hist[i]; u2 += i * hist[i]; }
    if (w0 == 0 || w1 == 0 || w2 == 0) return -1.0;
    u0 /= w0; u1 /= w1; u2 /= w2;
    double uT = w0 * u0 + w1 * u1 + w2 * u2;
    return w0 * (u0 - uT) * (u0 - uT) + w1 * (u1 - uT) * (u1 - uT) + w2 * (u2 - uT) * (u2 - uT);
}

int main() {
    srand(42);
    for (int i = 0; i < 256; i++) hist[i] = 0;
    for (int r = 0; r < IMG_R; r++)
        for (int c = 0; c < IMG_C; c++)
            hist[image[r][c]] += 1.0 / (IMG_R * IMG_C);

    double pos[SWARM][2], vel[SWARM][2], pBest[SWARM][2], pVal[SWARM];
    double gBest[2] = {80, 170}, gVal = -1.0;

    for (int i = 0; i < SWARM; i++) {
        pos[i][0] = 20 + randU() * 100;
        pos[i][1] = pos[i][0] + 20 + randU() * 100;
        if (pos[i][1] > 250) pos[i][1] = 250;
        vel[i][0] = (randU() - 0.5) * 10;
        vel[i][1] = (randU() - 0.5) * 10;
        pBest[i][0] = pos[i][0]; pBest[i][1] = pos[i][1];
        pVal[i] = otsuVariance((int)pos[i][0], (int)pos[i][1]);
        if (pVal[i] > gVal) { gVal = pVal[i]; gBest[0] = pos[i][0]; gBest[1] = pos[i][1]; }
    }

    for (int it = 0; it < ITERS; it++) {
        for (int i = 0; i < SWARM; i++) {
            for (int d = 0; d < 2; d++) {
                vel[i][d] = 0.7 * vel[i][d]
                    + 1.5 * randU() * (pBest[i][d] - pos[i][d])
                    + 1.5 * randU() * (gBest[d] - pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 1) pos[i][d] = 1;
                if (pos[i][d] > 254) pos[i][d] = 254;
            }
            if (pos[i][0] > pos[i][1]) {
                double t = pos[i][0]; pos[i][0] = pos[i][1]; pos[i][1] = t;
            }
            double val = otsuVariance((int)pos[i][0], (int)pos[i][1]);
            if (val > pVal[i]) {
                pVal[i] = val;
                pBest[i][0] = pos[i][0]; pBest[i][1] = pos[i][1];
                if (val > gVal) { gVal = val; gBest[0] = pos[i][0]; gBest[1] = pos[i][1]; }
            }
        }
    }

    int t1 = (int)gBest[0], t2 = (int)gBest[1];
    printf("Optimal Thresholds (PSO-Otsu): T1 = %d, T2 = %d (Variance: %.2f)\n\n", t1, t2, gVal);
    printf("Original Image:\n");
    for (int r = 0; r < IMG_R; r++) {
        for (int c = 0; c < IMG_C; c++) printf("%4d", image[r][c]);
        printf("\n");
    }
    printf("\nSegmented Image (Regions 0, 1, 2):\n");
    for (int r = 0; r < IMG_R; r++) {
        for (int c = 0; c < IMG_C; c++) {
            int reg = (image[r][c] <= t1) ? 0 : ((image[r][c] <= t2) ? 1 : 2);
            printf("%4d", reg);
        }
        printf("\n");
    }
    return 0;
}
```

---

## Problem 47: Logistics Delivery Route Optimization (TSP) using ACO

**Problem Statement:**
A logistics company has a central warehouse and 10 customer locations where packages must be delivered. A delivery vehicle must visit every customer exactly once and return to the warehouse. Each route between two locations has a different distance. Develop an ACO-based optimization system to identify the shortest delivery route.

**Requirements:**
- Represent the warehouse and customer locations as graph nodes.
- Define distances between locations using a distance matrix.
- Initialize pheromone values on all possible routes.
- Calculate transition probabilities using pheromone intensity and heuristic information.
- Implement ant tour construction.
- Apply pheromone evaporation and pheromone deposition.
- Identify the shortest delivery route.
- Plot the improvement in route distance over iterations.

**Expected output:** Optimal delivery route and minimum total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define N 11
#define ANTS 20
#define ITERS 80

double coords[N][2] = {
    {50, 50},
    {15, 25}, {20, 75}, {40, 15}, {65, 85}, {85, 65},
    {90, 25}, {70, 10}, {35, 60}, {10, 50}, {60, 40}
};

double distM[N][N], pher[N][N];

double randU() { return (double)rand() / RAND_MAX; }

int main() {
    srand(42);
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            double dx = coords[i][0] - coords[j][0];
            double dy = coords[i][1] - coords[j][1];
            distM[i][j] = sqrt(dx * dx + dy * dy);
            pher[i][j] = 1.0;
        }

    double alpha = 1.0, beta = 2.0, rho = 0.5, Q = 100.0;
    int bestTour[N];
    double bestLen = 1e9;

    printf("Iteration vs Shortest Delivery Distance (ASCII Plot):\n");
    for (int it = 0; it < ITERS; it++) {
        int tours[ANTS][N];
        double lens[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[N] = {0};
            tours[a][0] = 0;
            vis[0] = 1;
            double len = 0;
            for (int step = 1; step < N; step++) {
                int curr = tours[a][step - 1];
                double sumProb = 0, probs[N] = {0};
                for (int nxt = 0; nxt < N; nxt++) {
                    if (!vis[nxt]) {
                        probs[nxt] = pow(pher[curr][nxt], alpha) * pow(1.0 / (distM[curr][nxt] + 1e-6), beta);
                        sumProb += probs[nxt];
                    }
                }
                double r = randU() * sumProb, acc = 0;
                int chosen = -1;
                for (int nxt = 0; nxt < N; nxt++) {
                    if (!vis[nxt]) {
                        acc += probs[nxt];
                        if (acc >= r) { chosen = nxt; break; }
                    }
                }
                if (chosen == -1) {
                    for (int nxt = 0; nxt < N; nxt++) if (!vis[nxt]) { chosen = nxt; break; }
                }
                tours[a][step] = chosen;
                vis[chosen] = 1;
                len += distM[curr][chosen];
            }
            len += distM[tours[a][N - 1]][0];
            lens[a] = len;
            if (len < bestLen) {
                bestLen = len;
                for (int k = 0; k < N; k++) bestTour[k] = tours[a][k];
            }
        }
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++) pher[i][j] *= (1.0 - rho);
        for (int a = 0; a < ANTS; a++) {
            double dep = Q / lens[a];
            for (int step = 0; step < N; step++) {
                int u = tours[a][step];
                int v = tours[a][(step + 1) % N];
                pher[u][v] += dep;
                pher[v][u] += dep;
            }
        }
        if (it % 10 == 0 || it == ITERS - 1) {
            int bars = (int)(bestLen / 10.0);
            printf("Iter %2d | %6.2f | ", it, bestLen);
            for (int b = 0; b < bars && b < 45; b++) printf("#");
            printf("\n");
        }
    }

    printf("\nOptimal Delivery Route (ACO): W -> ");
    for (int i = 1; i < N; i++) printf("C%d -> ", bestTour[i]);
    printf("W\nMinimum Total Distance: %.2f\n", bestLen);
    return 0;
}
```

---

## Problem 48: Ambulance Shortest-Time Route Optimization using ACO

**Problem Statement:**
An ambulance service needs to transport patients from a hospital to different emergency locations in a city. The road network consists of several intersections, and each road has a different travelling time. Develop an ACO-based route optimization system to identify the shortest-time path from the hospital to an emergency location.

**Requirements:**
- Represent intersections as graph nodes.
- Assign travelling times to road connections.
- Initialize pheromone values.
- Calculate the probability of selecting the next intersection.
- Implement pheromone updating.
- Identify the minimum-time route.

**Expected output:** Optimized ambulance route and estimated travelling time.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define V 7
#define ANTS 20
#define ITERS 60

const char *nodes[V] = {"Hospital", "I1", "I2", "I3", "I4", "I5", "Emergency"};
double roadTime[V][V] = {
    {0, 4, 6, 0, 0, 0, 0},
    {4, 0, 3, 5, 0, 0, 0},
    {6, 3, 0, 4, 7, 0, 0},
    {0, 5, 4, 0, 3, 6, 0},
    {0, 0, 7, 3, 0, 2, 5},
    {0, 0, 0, 6, 2, 0, 4},
    {0, 0, 0, 0, 5, 4, 0}
};
double pher[V][V];

double randU() { return (double)rand() / RAND_MAX; }

int main() {
    srand(42);
    for (int i = 0; i < V; i++)
        for (int j = 0; j < V; j++) pher[i][j] = (roadTime[i][j] > 0) ? 1.0 : 0.0;

    int src = 0, dst = 6;
    int bestPath[V], bestLen = 0;
    double bestTime = 1e9;

    for (int it = 0; it < ITERS; it++) {
        int paths[ANTS][V], pLens[ANTS];
        double pTimes[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[V] = {0}, curr = src, len = 0;
            double t = 0;
            paths[a][len++] = curr;
            vis[curr] = 1;
            while (curr != dst && len < V) {
                double sumP = 0, prob[V] = {0};
                for (int nxt = 0; nxt < V; nxt++) {
                    if (roadTime[curr][nxt] > 0 && !vis[nxt]) {
                        prob[nxt] = pher[curr][nxt] * pow(1.0 / roadTime[curr][nxt], 2.0);
                        sumP += prob[nxt];
                    }
                }
                if (sumP == 0) { t = 1e9; break; }
                double r = randU() * sumP, acc = 0;
                int chosen = -1;
                for (int nxt = 0; nxt < V; nxt++) {
                    if (prob[nxt] > 0) {
                        acc += prob[nxt];
                        if (acc >= r) { chosen = nxt; break; }
                    }
                }
                if (chosen == -1) { t = 1e9; break; }
                t += roadTime[curr][chosen];
                curr = chosen;
                vis[curr] = 1;
                paths[a][len++] = curr;
            }
            pLens[a] = len;
            pTimes[a] = (curr == dst) ? t : 1e9;
            if (pTimes[a] < bestTime) {
                bestTime = pTimes[a];
                bestLen = len;
                for (int k = 0; k < len; k++) bestPath[k] = paths[a][k];
            }
        }
        for (int i = 0; i < V; i++)
            for (int j = 0; j < V; j++) pher[i][j] *= 0.6;
        for (int a = 0; a < ANTS; a++) {
            if (pTimes[a] < 1e8) {
                double dep = 50.0 / pTimes[a];
                for (int k = 0; k < pLens[a] - 1; k++) {
                    int u = paths[a][k], v = paths[a][k + 1];
                    pher[u][v] += dep;
                    pher[v][u] += dep;
                }
            }
        }
    }

    printf("Optimized Ambulance Route (ACO): ");
    for (int i = 0; i < bestLen; i++)
        printf("%s%s", nodes[bestPath[i]], i < bestLen - 1 ? " -> " : "\n");
    printf("Estimated Travelling Time: %.2f minutes\n", bestTime);
    return 0;
}
```

---

## Problem 49: Communication Network Routing Optimization using ACO

**Problem Statement:**
A communication network consists of 10 routers connected through multiple communication links. Each link has a different transmission cost and delay. Develop an ACO-based network routing system to identify an efficient path between a source router and a destination router.

**Requirements:**
- Represent routers as graph nodes.
- Define link costs and connectivity.
- Initialize pheromone levels on network links.
- Define heuristic information based on link cost.
- Implement ant-based route selection.
- Update pheromone levels based on successful paths.
- Identify the path with minimum routing cost.

**Expected output:** Optimized network path and total routing cost.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define V 10
#define ANTS 25
#define ITERS 70

int linkCost[V][V] = {
    {0, 4, 2, 0, 0, 0, 0, 0, 0, 0},
    {4, 0, 1, 5, 0, 0, 0, 0, 0, 0},
    {2, 1, 0, 8, 9, 0, 0, 0, 0, 0},
    {0, 5, 8, 0, 2, 6, 0, 0, 0, 0},
    {0, 0, 9, 2, 0, 3, 5, 0, 0, 0},
    {0, 0, 0, 6, 3, 0, 2, 4, 0, 0},
    {0, 0, 0, 0, 5, 2, 0, 3, 6, 0},
    {0, 0, 0, 0, 0, 4, 3, 0, 2, 5},
    {0, 0, 0, 0, 0, 0, 6, 2, 0, 3},
    {0, 0, 0, 0, 0, 0, 0, 5, 3, 0}
};
double pher[V][V];

double randU() { return (double)rand() / RAND_MAX; }

int main() {
    srand(42);
    for (int i = 0; i < V; i++)
        for (int j = 0; j < V; j++) pher[i][j] = (linkCost[i][j] > 0) ? 1.0 : 0.0;

    int src = 0, dst = 9;
    int bestPath[V], bestLen = 0, bestCost = 99999;

    for (int it = 0; it < ITERS; it++) {
        int paths[ANTS][V], pLen[ANTS], pCost[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[V] = {0}, curr = src, len = 0, cost = 0;
            paths[a][len++] = curr;
            vis[curr] = 1;
            while (curr != dst && len < V) {
                double sum = 0, prob[V] = {0};
                for (int nxt = 0; nxt < V; nxt++) {
                    if (linkCost[curr][nxt] > 0 && !vis[nxt]) {
                        prob[nxt] = pher[curr][nxt] * pow(1.0 / linkCost[curr][nxt], 2.0);
                        sum += prob[nxt];
                    }
                }
                if (sum == 0) { cost = 99999; break; }
                double r = randU() * sum, acc = 0;
                int chosen = -1;
                for (int nxt = 0; nxt < V; nxt++) {
                    if (prob[nxt] > 0) {
                        acc += prob[nxt];
                        if (acc >= r) { chosen = nxt; break; }
                    }
                }
                if (chosen == -1) { cost = 99999; break; }
                cost += linkCost[curr][chosen];
                curr = chosen;
                vis[curr] = 1;
                paths[a][len++] = curr;
            }
            pLen[a] = len;
            pCost[a] = (curr == dst) ? cost : 99999;
            if (pCost[a] < bestCost) {
                bestCost = pCost[a];
                bestLen = len;
                for (int k = 0; k < len; k++) bestPath[k] = paths[a][k];
            }
        }
        for (int i = 0; i < V; i++)
            for (int j = 0; j < V; j++) pher[i][j] *= 0.6;
        for (int a = 0; a < ANTS; a++) {
            if (pCost[a] < 99999) {
                double dep = 50.0 / pCost[a];
                for (int k = 0; k < pLen[a] - 1; k++) {
                    int u = paths[a][k], v = paths[a][k + 1];
                    pher[u][v] += dep;
                    pher[v][u] += dep;
                }
            }
        }
    }

    printf("Optimized Network Path (ACO) from R%d to R%d:\n  ", src, dst);
    for (int i = 0; i < bestLen; i++)
        printf("R%d%s", bestPath[i], i < bestLen - 1 ? " -> " : "\n");
    printf("Total Routing Cost: %d\n", bestCost);
    return 0;
}
```

---

## Problem 50: Tourist Attractions Itinerary Optimization using ACO

**Problem Statement:**
A tourist wants to visit eight tourist attractions in a city, starting and ending at the hotel. The distances between tourist locations are different. Develop an ACO-based tourist route recommendation system to minimize the total travelling distance.

**Requirements:**
- Represent tourist locations as graph nodes.
- Define a distance matrix.
- Implement pheromone-based route selection.
- Apply pheromone evaporation and deposition.
- Find the shortest visiting sequence.
- Display the optimized tourist itinerary.

**Expected output:** Shortest tourist route and total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define N 9
#define ANTS 20
#define ITERS 80

const char *placeNames[N] = {
    "Hotel", "Museum", "Fort", "Lake", "Palace", "Garden", "Temple", "Market", "Tower"
};
double coords[N][2] = {
    {50, 50}, {20, 30}, {25, 70}, {45, 85}, {75, 80},
    {85, 50}, {70, 20}, {40, 15}, {15, 55}
};
double distM[N][N], pher[N][N];

double randU() { return (double)rand() / RAND_MAX; }

int main() {
    srand(42);
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            double dx = coords[i][0] - coords[j][0];
            double dy = coords[i][1] - coords[j][1];
            distM[i][j] = sqrt(dx * dx + dy * dy);
            pher[i][j] = 1.0;
        }

    int bestTour[N];
    double bestDist = 1e9;
    for (int it = 0; it < ITERS; it++) {
        int tours[ANTS][N];
        double lens[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[N] = {0};
            tours[a][0] = 0;
            vis[0] = 1;
            double d = 0;
            for (int step = 1; step < N; step++) {
                int curr = tours[a][step - 1];
                double sum = 0, prob[N] = {0};
                for (int nxt = 0; nxt < N; nxt++) {
                    if (!vis[nxt]) {
                        prob[nxt] = pher[curr][nxt] * pow(1.0 / (distM[curr][nxt] + 1e-6), 2.0);
                        sum += prob[nxt];
                    }
                }
                double r = randU() * sum, acc = 0;
                int chosen = -1;
                for (int nxt = 0; nxt < N; nxt++) {
                    if (!vis[nxt]) {
                        acc += prob[nxt];
                        if (acc >= r) { chosen = nxt; break; }
                    }
                }
                if (chosen == -1) {
                    for (int nxt = 0; nxt < N; nxt++) if (!vis[nxt]) { chosen = nxt; break; }
                }
                tours[a][step] = chosen;
                vis[chosen] = 1;
                d += distM[curr][chosen];
            }
            d += distM[tours[a][N - 1]][0];
            lens[a] = d;
            if (d < bestDist) {
                bestDist = d;
                for (int k = 0; k < N; k++) bestTour[k] = tours[a][k];
            }
        }
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++) pher[i][j] *= 0.5;
        for (int a = 0; a < ANTS; a++) {
            double dep = 100.0 / lens[a];
            for (int k = 0; k < N; k++) {
                int u = tours[a][k], v = tours[a][(k + 1) % N];
                pher[u][v] += dep;
                pher[v][u] += dep;
            }
        }
    }

    printf("Optimized Tourist Itinerary (ACO):\n  ");
    for (int i = 0; i < N; i++) printf("%s -> ", placeNames[bestTour[i]]);
    printf("%s\nTotal Travelling Distance: %.2f km\n", placeNames[0], bestDist);
    return 0;
}
```

---

## Problem 51: Manufacturing Job Scheduling Optimization using ACO

**Problem Statement:**
A manufacturing company has five machines and ten production jobs. Each job requires processing on specific machines, and the objective is to minimize the total production time. Develop an ACO-based scheduling system to identify an efficient sequence of jobs.

**Requirements:**
- Represent jobs as nodes.
- Define processing times and job dependencies.
- Initialize pheromone values.
- Define heuristic information based on processing time.
- Implement ant-based job sequence construction.
- Apply pheromone updating.
- Identify the sequence with minimum completion time.

**Expected output:** Optimized job sequence and minimum production time.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define JOBS 10
#define MACHS 5
#define ANTS 20
#define ITERS 80

int proc[JOBS][MACHS] = {
    {3, 4, 2, 5, 3}, {2, 3, 5, 2, 4}, {5, 2, 3, 4, 2}, {4, 5, 3, 2, 3}, {3, 2, 4, 5, 4},
    {2, 4, 3, 3, 5}, {5, 3, 2, 4, 3}, {3, 5, 4, 2, 2}, {4, 2, 5, 3, 4}, {2, 3, 4, 5, 3}
};

double pher[JOBS][JOBS];

double randU() { return (double)rand() / RAND_MAX; }

int makespan(int seq[]) {
    int c[JOBS][MACHS];
    for (int i = 0; i < JOBS; i++) {
        int j = seq[i];
        for (int m = 0; m < MACHS; m++) {
            int p1 = (i > 0) ? c[i - 1][m] : 0;
            int p2 = (m > 0) ? c[i][m - 1] : 0;
            c[i][m] = (p1 > p2 ? p1 : p2) + proc[j][m];
        }
    }
    return c[JOBS - 1][MACHS - 1];
}

int main() {
    srand(42);
    double jobTotal[JOBS] = {0};
    for (int i = 0; i < JOBS; i++) {
        for (int m = 0; m < MACHS; m++) jobTotal[i] += proc[i][m];
        for (int j = 0; j < JOBS; j++) pher[i][j] = 1.0;
    }

    int bestSeq[JOBS], bestMS = 99999;
    for (int it = 0; it < ITERS; it++) {
        int seqs[ANTS][JOBS], ms[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[JOBS] = {0};
            for (int pos = 0; pos < JOBS; pos++) {
                double sum = 0, prob[JOBS] = {0};
                for (int j = 0; j < JOBS; j++) {
                    if (!vis[j]) {
                        prob[j] = pher[pos][j] * (1.0 / jobTotal[j]);
                        sum += prob[j];
                    }
                }
                double r = randU() * sum, acc = 0;
                int chosen = -1;
                for (int j = 0; j < JOBS; j++) {
                    if (!vis[j]) {
                        acc += prob[j];
                        if (acc >= r) { chosen = j; break; }
                    }
                }
                if (chosen == -1) {
                    for (int j = 0; j < JOBS; j++) if (!vis[j]) { chosen = j; break; }
                }
                seqs[a][pos] = chosen;
                vis[chosen] = 1;
            }
            ms[a] = makespan(seqs[a]);
            if (ms[a] < bestMS) {
                bestMS = ms[a];
                for (int k = 0; k < JOBS; k++) bestSeq[k] = seqs[a][k];
            }
        }
        for (int i = 0; i < JOBS; i++)
            for (int j = 0; j < JOBS; j++) pher[i][j] *= 0.6;
        for (int a = 0; a < ANTS; a++) {
            double dep = 100.0 / ms[a];
            for (int pos = 0; pos < JOBS; pos++) pher[pos][seqs[a][pos]] += dep;
        }
    }

    printf("Optimized Job Sequence (ACO): ");
    for (int i = 0; i < JOBS; i++)
        printf("J%d%s", bestSeq[i] + 1, i < JOBS - 1 ? " -> " : "\n");
    printf("Minimum Total Production Time (Makespan): %d units\n", bestMS);
    return 0;
}
```

---

## Problem 56: Medical Image Multi-Threshold Segmentation using ACO

**Problem Statement:**
A medical imaging application needs to segment an image into multiple regions based on pixel intensity. Develop an ACO-based image segmentation system to identify suitable intensity thresholds.

**Requirements:**
- Represent candidate threshold combinations as solutions.
- Define fitness using segmentation quality.
- Allow ants to construct threshold combinations.
- Update pheromone values based on segmentation performance.
- Display the original and segmented images.
- Compare segmentation results.

**Expected output:** Segmented image with optimized threshold values.

```c
#include <stdio.h>
#include <stdlib.h>

#define IMG_R 6
#define IMG_C 6
#define LEVELS 32
#define ANTS 20
#define ITERS 50

int image[IMG_R][IMG_C] = {
    {22, 28, 30, 120, 125, 220},
    {25, 32, 118, 130, 215, 230},
    {20, 115, 128, 135, 225, 240},
    {35, 122, 140, 210, 228, 235},
    {26, 30, 116, 124, 218, 222},
    {18, 24, 29, 119, 132, 238}
};

double hist[256];
double pher1[LEVELS], pher2[LEVELS];

double randU() { return (double)rand() / RAND_MAX; }

double otsu(int t1, int t2) {
    if (t1 >= t2) return 0.0;
    double w0 = 0, w1 = 0, w2 = 0, u0 = 0, u1 = 0, u2 = 0;
    for (int i = 0; i <= t1; i++) { w0 += hist[i]; u0 += i * hist[i]; }
    for (int i = t1 + 1; i <= t2; i++) { w1 += hist[i]; u1 += i * hist[i]; }
    for (int i = t2 + 1; i < 256; i++) { w2 += hist[i]; u2 += i * hist[i]; }
    if (w0 == 0 || w1 == 0 || w2 == 0) return 0.0;
    u0 /= w0; u1 /= w1; u2 /= w2;
    double uT = w0 * u0 + w1 * u1 + w2 * u2;
    return w0 * (u0 - uT) * (u0 - uT) + w1 * (u1 - uT) * (u1 - uT) + w2 * (u2 - uT) * (u2 - uT);
}

int pickLevel(double p[]) {
    double sum = 0;
    for (int i = 1; i < LEVELS - 1; i++) sum += p[i];
    double r = randU() * sum, acc = 0;
    for (int i = 1; i < LEVELS - 1; i++) {
        acc += p[i];
        if (acc >= r) return i;
    }
    return LEVELS / 2;
}

int main() {
    srand(42);
    for (int i = 0; i < 256; i++) hist[i] = 0;
    for (int r = 0; r < IMG_R; r++)
        for (int c = 0; c < IMG_C; c++) hist[image[r][c]] += 1.0 / (IMG_R * IMG_C);
    for (int i = 0; i < LEVELS; i++) { pher1[i] = 1.0; pher2[i] = 1.0; }

    int bestT1 = 80, bestT2 = 160;
    double bestVar = -1.0;
    for (int it = 0; it < ITERS; it++) {
        int s1[ANTS], s2[ANTS];
        double q[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int l1 = pickLevel(pher1), l2 = pickLevel(pher2);
            if (l1 > l2) { int t = l1; l1 = l2; l2 = t; }
            s1[a] = l1; s2[a] = l2;
            int t1 = l1 * 8, t2 = l2 * 8;
            q[a] = otsu(t1, t2);
            if (q[a] > bestVar) { bestVar = q[a]; bestT1 = t1; bestT2 = t2; }
        }
        for (int i = 0; i < LEVELS; i++) { pher1[i] *= 0.7; pher2[i] *= 0.7; }
        for (int a = 0; a < ANTS; a++) {
            pher1[s1[a]] += q[a] / 1000.0;
            pher2[s2[a]] += q[a] / 1000.0;
        }
    }

    printf("ACO Optimal Thresholds: T1 = %d, T2 = %d (Between-Class Variance: %.2f)\n\n",
           bestT1, bestT2, bestVar);
    printf("Original Image:\n");
    for (int r = 0; r < IMG_R; r++) {
        for (int c = 0; c < IMG_C; c++) printf("%4d", image[r][c]);
        printf("\n");
    }
    printf("\nSegmented Image (Regions 0, 1, 2):\n");
    for (int r = 0; r < IMG_R; r++) {
        for (int c = 0; c < IMG_C; c++) {
            int reg = (image[r][c] <= bestT1) ? 0 : ((image[r][c] <= bestT2) ? 1 : 2);
            printf("%4d", reg);
        }
        printf("\n");
    }
    return 0;
}
```

---

## Problem 57: Telecom Communication Tower Placement Optimization using ACO

**Problem Statement:**
A telecom company wants to install communication towers in a city to provide maximum geographical coverage at minimum installation cost. Develop an ACO-based tower placement system.

**Requirements:**
- Represent possible tower locations as nodes.
- Define coverage areas and installation costs.
- Define fitness based on coverage and cost.
- Apply pheromone-based solution construction.
- Update pheromone values based on solution quality.
- Identify suitable tower locations.

**Expected output:** Optimized tower placement and coverage percentage.

```c
#include <stdio.h>
#include <stdlib.h>

#define TOWERS 8
#define ZONES 12
#define ANTS 20
#define ITERS 60

double towerCost[TOWERS] = {45, 50, 40, 55, 48, 42, 60, 38};
int covMat[TOWERS][ZONES] = {
    {1,1,1,0,0,0,0,0,0,0,0,0},
    {0,1,1,1,1,0,0,0,0,0,0,0},
    {0,0,0,1,1,1,0,0,0,0,0,0},
    {0,0,0,0,1,1,1,1,0,0,0,0},
    {0,0,0,0,0,0,1,1,1,0,0,0},
    {0,0,0,0,0,0,0,1,1,1,0,0},
    {0,0,0,0,0,0,0,0,1,1,1,1},
    {1,0,0,0,0,0,0,0,0,0,1,1}
};
double pher[TOWERS][2];

double randU() { return (double)rand() / RAND_MAX; }

double evalTowers(int sel[], double *outCov, double *outCost) {
    int covered[ZONES] = {0};
    double cost = 0;
    for (int t = 0; t < TOWERS; t++) {
        if (sel[t]) {
            cost += towerCost[t];
            for (int z = 0; z < ZONES; z++)
                if (covMat[t][z]) covered[z] = 1;
        }
    }
    int cCnt = 0;
    for (int z = 0; z < ZONES; z++) cCnt += covered[z];
    double covPct = 100.0 * cCnt / ZONES;
    if (outCov) *outCov = covPct;
    if (outCost) *outCost = cost;
    return covPct * 2.5 - cost * 0.6;
}

int main() {
    srand(42);
    for (int t = 0; t < TOWERS; t++) { pher[t][0] = 1.0; pher[t][1] = 1.0; }

    int bestSel[TOWERS];
    double bestFit = -1e9;
    for (int it = 0; it < ITERS; it++) {
        int sols[ANTS][TOWERS];
        double fits[ANTS];
        for (int a = 0; a < ANTS; a++) {
            for (int t = 0; t < TOWERS; t++) {
                double p1 = pher[t][1], p0 = pher[t][0];
                sols[a][t] = (randU() < (p1 / (p1 + p0))) ? 1 : 0;
            }
            fits[a] = evalTowers(sols[a], NULL, NULL);
            if (fits[a] > bestFit) {
                bestFit = fits[a];
                for (int t = 0; t < TOWERS; t++) bestSel[t] = sols[a][t];
            }
        }
        for (int t = 0; t < TOWERS; t++) { pher[t][0] *= 0.7; pher[t][1] *= 0.7; }
        for (int a = 0; a < ANTS; a++) {
            double dep = (fits[a] > 0) ? fits[a] / 50.0 : 0.01;
            for (int t = 0; t < TOWERS; t++) pher[t][sols[a][t]] += dep;
        }
    }

    double cov, cost;
    evalTowers(bestSel, &cov, &cost);
    printf("Optimized Tower Placement (ACO): ");
    for (int t = 0; t < TOWERS; t++)
        if (bestSel[t]) printf("T%d ", t + 1);
    printf("\nGeographical Coverage: %.2f%% | Total Installation Cost: %.2f\n", cov, cost);
    return 0;
}
```

---

## Problem 58: Examination Timetable Optimization using ACO

**Problem Statement:**
A university needs to schedule examinations for multiple subjects across available time slots. Some subjects have common students and cannot be conducted simultaneously. Develop an ACO-based examination timetable optimization system.

**Requirements:**
- Represent subjects and available time slots.
- Allow ants to construct candidate timetables.
- Define a fitness function based on examination conflicts.
- Penalize simultaneous examinations for subjects having common students.
- Apply pheromone updating.
- Generate a timetable with minimum conflicts.

**Expected output:** Optimized examination timetable.

```c
#include <stdio.h>
#include <stdlib.h>

#define SUBS 8
#define SLOTS 5
#define ANTS 20
#define ITERS 60

int conflict[SUBS][SUBS] = {
    {0,1,1,0,0,0,0,0},
    {1,0,1,1,0,0,0,0},
    {1,1,0,0,1,0,0,0},
    {0,1,0,0,1,1,0,0},
    {0,0,1,1,0,1,1,0},
    {0,0,0,1,1,0,1,1},
    {0,0,0,0,1,1,0,1},
    {0,0,0,0,0,1,1,0}
};
double pher[SUBS][SLOTS];

double randU() { return (double)rand() / RAND_MAX; }

int countConflicts(int tt[]) {
    int c = 0;
    for (int i = 0; i < SUBS; i++)
        for (int j = i + 1; j < SUBS; j++)
            if (conflict[i][j] && tt[i] == tt[j]) c++;
    return c;
}

int main() {
    srand(42);
    for (int i = 0; i < SUBS; i++)
        for (int s = 0; s < SLOTS; s++) pher[i][s] = 1.0;

    int bestTT[SUBS], bestConf = 999;
    for (int it = 0; it < ITERS; it++) {
        int sols[ANTS][SUBS], confs[ANTS];
        for (int a = 0; a < ANTS; a++) {
            for (int sub = 0; sub < SUBS; sub++) {
                double sum = 0, prob[SLOTS];
                for (int s = 0; s < SLOTS; s++) {
                    int localConf = 0;
                    for (int prev = 0; prev < sub; prev++)
                        if (conflict[sub][prev] && sols[a][prev] == s) localConf++;
                    prob[s] = pher[sub][s] / (1.0 + localConf * 5.0);
                    sum += prob[s];
                }
                double r = randU() * sum, acc = 0;
                int chosen = SLOTS - 1;
                for (int s = 0; s < SLOTS; s++) {
                    acc += prob[s];
                    if (acc >= r) { chosen = s; break; }
                }
                sols[a][sub] = chosen;
            }
            confs[a] = countConflicts(sols[a]);
            if (confs[a] < bestConf) {
                bestConf = confs[a];
                for (int i = 0; i < SUBS; i++) bestTT[i] = sols[a][i];
            }
        }
        for (int i = 0; i < SUBS; i++)
            for (int s = 0; s < SLOTS; s++) pher[i][s] *= 0.7;
        for (int a = 0; a < ANTS; a++) {
            double dep = 10.0 / (1.0 + confs[a] * 3.0);
            for (int i = 0; i < SUBS; i++) pher[i][sols[a][i]] += dep;
        }
        if (bestConf == 0) break;
    }

    printf("Optimized Examination Timetable (ACO):\n");
    for (int i = 0; i < SUBS; i++)
        printf("  Subject S%d -> Slot %d\n", i + 1, bestTT[i] + 1);
    printf("Total Conflicts: %d\n", bestConf);
    return 0;
}
```

---

## Problem 59: 6x6 Warehouse Robot Navigation using A* Search

**Problem Statement:**
Real-world scenario: An autonomous robot must transport a package from a storage location to a dispatch station while avoiding obstacles.
A warehouse is represented as a $6\times6$ grid:
- `0` represents a free cell.
- `1` represents an obstacle.
- `S` represents the starting position.
- `G` represents the goal position.

The robot can move in four directions: up, down, left and right. Implement an $A^*$ search-based navigation system to find a path from `S` to `G`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

#define N 6

int grid[N][N] = {
    {0, 0, 0, 1, 0, 0},
    {1, 1, 0, 1, 0, 1},
    {0, 0, 0, 0, 0, 0},
    {0, 1, 1, 1, 1, 0},
    {0, 0, 0, 1, 0, 0},
    {1, 1, 0, 0, 0, 0}
};

int dr[4] = {-1, 1, 0, 0};
int dc[4] = {0, 0, -1, 1};

int hFunc(int r, int c, int gr, int gc) {
    return abs(r - gr) + abs(c - gc);
}

int main() {
    int sr = 0, sc = 0, gr = 5, gc = 5;
    int g[N][N], f[N][N], open[N][N] = {{0}}, closed[N][N] = {{0}};
    int pr[N][N], pc[N][N];

    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            g[i][j] = INT_MAX; f[i][j] = INT_MAX;
            pr[i][j] = -1; pc[i][j] = -1;
        }

    g[sr][sc] = 0;
    f[sr][sc] = hFunc(sr, sc, gr, gc);
    open[sr][sc] = 1;

    int found = 0;
    while (1) {
        int cr = -1, cc = -1, minF = INT_MAX;
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++)
                if (open[i][j] && f[i][j] < minF) {
                    minF = f[i][j]; cr = i; cc = j;
                }
        if (cr == -1) break;
        open[cr][cc] = 0;
        closed[cr][cc] = 1;
        if (cr == gr && cc == gc) { found = 1; break; }

        for (int d = 0; d < 4; d++) {
            int nr = cr + dr[d], nc = cc + dc[d];
            if (nr >= 0 && nr < N && nc >= 0 && nc < N && grid[nr][nc] == 0 && !closed[nr][nc]) {
                int tg = g[cr][cc] + 1;
                if (!open[nr][nc] || tg < g[nr][nc]) {
                    g[nr][nc] = tg;
                    f[nr][nc] = tg + hFunc(nr, nc, gr, gc);
                    pr[nr][nc] = cr;
                    pc[nr][nc] = cc;
                    open[nr][nc] = 1;
                }
            }
        }
    }

    if (found) {
        char disp[N][N];
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++) disp[i][j] = grid[i][j] ? '1' : '0';
        int r = gr, c = gc;
        while (r != -1 && c != -1) {
            disp[r][c] = '*';
            int tr = pr[r][c], tc = pc[r][c];
            r = tr; c = tc;
        }
        disp[sr][sc] = 'S'; disp[gr][gc] = 'G';
        printf("6x6 Warehouse A* Optimal Path (Steps: %d):\n", g[gr][gc]);
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++) printf("%c ", disp[i][j]);
            printf("\n");
        }
    } else {
        printf("No path found from S to G.\n");
    }
    return 0;
}
```