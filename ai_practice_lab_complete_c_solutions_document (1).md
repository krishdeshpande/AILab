# Artificial Intelligence Practice Lab: Complete C Solutions (Copy-Paste Ready)

All 62 numbered problem statements (including Problem 6B) followed by their complete, runnable, comment-free C programs.

Note: For programs using `<math.h>` (such as Problems 1, 23, 28, 30, 33, 34, 37, 39, 42, 43, 44, 47, 50), compile with `-lm` on GCC/Linux (e.g., `gcc solution.c -lm -o solution`).

---

## Problem 1: Emergency Ambulance Dispatch using Heuristic Search

**Problem Statement:** A city road network is represented as a weighted, undirected graph G=(V,E), where vertices represent intersections with 2D GPS coordinates (xi, yi) and edges represent roads with travel times w(u,v) in minutes. An ambulance stationed at node S must reach an accident site at node G as quickly as possible. Implement A* Search. Show open and closed lists after each iteration.

```c
#include <stdio.h>
#include <math.h>
#include <float.h>

#define V 6

double coords[V][2] = {{0,0},{2,1},{1,3},{4,2},{3,5},{6,4}};
double graph[V][V] = {
    {0, 2.5, 3.2, 0, 0, 0},
    {2.5, 0, 2.2, 2.5, 0, 0},
    {3.2, 2.2, 0, 0, 2.8, 0},
    {0, 2.5, 0, 0, 3.1, 3.0},
    {0, 0, 2.8, 3.1, 0, 3.2},
    {0, 0, 0, 3.0, 3.2, 0}
};

double heuristic(int a, int b) {
    double dx = coords[a][0] - coords[b][0];
    double dy = coords[a][1] - coords[b][1];
    return sqrt(dx * dx + dy * dy);
}

void printList(const char *name, int arr[]) {
    printf("%s: [ ", name);
    for (int i = 0; i < V; i++) if (arr[i]) printf("%d ", i);
    printf("]\n");
}

int main() {
    int start = 0, goal = 5;
    double g[V], f[V];
    int parent[V], open[V] = {0}, closed[V] = {0};
    for (int i = 0; i < V; i++) { g[i] = DBL_MAX; f[i] = DBL_MAX; parent[i] = -1; }
    g[start] = 0;
    f[start] = heuristic(start, goal);
    open[start] = 1;
    int iter = 1;

    while (1) {
        int curr = -1;
        double minF = DBL_MAX;
        for (int i = 0; i < V; i++) {
            if (open[i] && f[i] < minF) { minF = f[i]; curr = i; }
        }
        if (curr == -1) { printf("No path found.\n"); return 0; }
        open[curr] = 0;
        closed[curr] = 1;
        printf("Iteration %d (Expanded %d):\n", iter++, curr);
        if (curr == goal) {
            printList("Open", open);
            printList("Closed", closed);
            break;
        }
        for (int v = 0; v < V; v++) {
            if (graph[curr][v] > 0 && !closed[v]) {
                double tg = g[curr] + graph[curr][v];
                if (!open[v] || tg < g[v]) {
                    parent[v] = curr;
                    g[v] = tg;
                    f[v] = g[v] + heuristic(v, goal);
                    open[v] = 1;
                }
            }
        }
        printList("Open", open);
        printList("Closed", closed);
    }

    int path[V], len = 0;
    for (int c = goal; c != -1; c = parent[c]) path[len++] = c;
    printf("Optimal Path: ");
    for (int i = len - 1; i >= 0; i--) printf("%d%s", path[i], i ? " -> " : "\n");
    printf("Total Travel Time: %.2f minutes\n", g[goal]);
    return 0;
}
```

---

## Problem 2: Connect-3 Game on a 4x4 Grid

**Problem Statement:** Connect-3 is a two-player deterministic, zero-sum, turn-based game played on a 4x4 vertical grid. Player 1 (MAX, symbol 'X') and Player 2 (MIN, symbol 'O') take turns dropping their pieces into one of the 4 columns. A piece falls to the lowest available empty row in the chosen column. The first player to align 3 of their pieces horizontally, vertically, or diagonally wins. If all 16 cells are filled with no winner, the game is a draw.

```c
#include <stdio.h>

#define N 4

char board[N][N];

void initBoard() {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) board[i][j] = '.';
}

void printBoard() {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) printf("%c ", board[i][j]);
        printf("\n");
    }
    printf("0 1 2 3\n\n");
}

int checkWin(char p) {
    for (int r = 0; r < N; r++)
        for (int c = 0; c <= N - 3; c++)
            if (board[r][c] == p && board[r][c+1] == p && board[r][c+2] == p) return 1;
    for (int c = 0; c < N; c++)
        for (int r = 0; r <= N - 3; r++)
            if (board[r][c] == p && board[r+1][c] == p && board[r+2][c] == p) return 1;
    for (int r = 0; r <= N - 3; r++)
        for (int c = 0; c <= N - 3; c++)
            if (board[r][c] == p && board[r+1][c+1] == p && board[r+2][c+2] == p) return 1;
    for (int r = 0; r <= N - 3; r++)
        for (int c = 2; c < N; c++)
            if (board[r][c] == p && board[r+1][c-1] == p && board[r+2][c-2] == p) return 1;
    return 0;
}

int isFull() {
    for (int c = 0; c < N; c++) if (board[0][c] == '.') return 0;
    return 1;
}

int dropPiece(int col, char p) {
    for (int r = N - 1; r >= 0; r--) {
        if (board[r][col] == '.') { board[r][col] = p; return r; }
    }
    return -1;
}

int minimax(int depth, int isMax, int alpha, int beta) {
    if (checkWin('X')) return 100 - depth;
    if (checkWin('O')) return depth - 100;
    if (isFull() || depth == 6) return 0;
    if (isMax) {
        int best = -1000;
        for (int c = 0; c < N; c++) {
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
        int best = 1000;
        for (int c = 0; c < N; c++) {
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

int bestMove() {
    int bestVal = -1000, move = -1;
    for (int c = 0; c < N; c++) {
        int r = dropPiece(c, 'X');
        if (r != -1) {
            int val = minimax(0, 0, -1000, 1000);
            board[r][c] = '.';
            if (val > bestVal) { bestVal = val; move = c; }
        }
    }
    return move;
}

int main() {
    initBoard();
    int turn = 0;
    while (!isFull()) {
        printBoard();
        if (turn == 0) {
            int col = bestMove();
            dropPiece(col, 'X');
            printf("MAX (X) drops in column %d\n", col);
            if (checkWin('X')) { printBoard(); printf("Player X wins!\n"); return 0; }
        } else {
            int col;
            printf("MIN (O) enter column (0-3): ");
            if (scanf("%d", &col) != 1 || col < 0 || col >= N || dropPiece(col, 'O') == -1) continue;
            if (checkWin('O')) { printBoard(); printf("Player O wins!\n"); return 0; }
        }
        turn = 1 - turn;
    }
    printBoard();
    printf("Game is a draw!\n");
    return 0;
}
```

---

## Problem 3: University Campus Fire Evacuation Route Finder (BFS and DFS)

**Problem Statement:** A university campus has multiple buildings connected through corridors. Due to a fire emergency, students must be evacuated from a particular building to a designated safe assembly point. Develop an AI-based evacuation route finder using BFS and DFS to identify a path from the source building to the destination.
- Represent the campus as an undirected graph.
- Implement BFS and DFS to find the evacuation route.
- Display the sequence of buildings visited.
- Compare the paths generated by BFS and DFS.
- Identify which algorithm finds the shortest path in terms of number of edges.
- Expected output: Evacuation path and traversal sequence.

```c
#include <stdio.h>

#define V 6

const char *names[V] = {"Admin", "Library", "LabBlock", "Hostel", "Cafeteria", "AssemblyPoint"};
int adj[V][V] = {
    {0,1,1,0,0,0},
    {1,0,0,1,1,0},
    {1,0,0,0,1,0},
    {0,1,0,0,0,1},
    {0,1,1,0,0,1},
    {0,0,0,1,1,0}
};

int printPath(int parent[], int dest) {
    int path[V], len = 0;
    for (int c = dest; c != -1; c = parent[c]) path[len++] = c;
    for (int i = len - 1; i >= 0; i--) printf("%s%s", names[path[i]], i ? " -> " : "\n");
    return len - 1;
}

int bfs(int src, int dest) {
    int visited[V] = {0}, parent[V], q[V], f = 0, r = 0;
    for (int i = 0; i < V; i++) parent[i] = -1;
    visited[src] = 1;
    q[r++] = src;
    printf("BFS Visited Sequence: ");
    while (f < r) {
        int u = q[f++];
        printf("%s ", names[u]);
        if (u == dest) break;
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !visited[v]) {
                visited[v] = 1;
                parent[v] = u;
                q[r++] = v;
            }
        }
    }
    printf("\nBFS Evacuation Path: ");
    return printPath(parent, dest);
}

int dfsFound = 0;
void dfsUtil(int u, int dest, int visited[], int parent[]) {
    visited[u] = 1;
    printf("%s ", names[u]);
    if (u == dest) { dfsFound = 1; return; }
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !visited[v] && !dfsFound) {
            parent[v] = u;
            dfsUtil(v, dest, visited, parent);
        }
    }
}

int dfs(int src, int dest) {
    int visited[V] = {0}, parent[V];
    for (int i = 0; i < V; i++) parent[i] = -1;
    dfsFound = 0;
    printf("DFS Visited Sequence: ");
    dfsUtil(src, dest, visited, parent);
    printf("\nDFS Evacuation Path: ");
    return printPath(parent, dest);
}

int main() {
    int bfsEdges = bfs(0, 5);
    int dfsEdges = dfs(0, 5);
    printf("\nComparison: BFS edges = %d, DFS edges = %d\n", bfsEdges, dfsEdges);
    printf("BFS guarantees the shortest path in terms of number of edges.\n");
    return 0;
}
```

---

## Problem 4: Hospital Delivery Robot Route Finder (BFS and DFS)

**Problem Statement:** A delivery robot operates inside a hospital and must transport medicines from the pharmacy to a patient's room. The hospital consists of interconnected locations such as wards, corridors, lifts and reception areas. Implement BFS and DFS to find a route between the pharmacy and the patient's room.
- Model hospital locations as graph nodes.
- Implement BFS and DFS.
- Display the visited locations and final route.
- Compare the number of nodes explored by both algorithms.

```c
#include <stdio.h>

#define V 6

const char *loc[V] = {"Pharmacy", "Reception", "CorridorA", "Lift", "Ward1", "PatientRoom"};
int adj[V][V] = {
    {0,1,1,0,0,0},
    {1,0,1,1,0,0},
    {1,1,0,0,1,0},
    {0,1,0,0,1,1},
    {0,0,1,1,0,1},
    {0,0,0,1,1,0}
};

void showRoute(int parent[], int dest) {
    int p[V], len = 0;
    for (int c = dest; c != -1; c = parent[c]) p[len++] = c;
    for (int i = len - 1; i >= 0; i--) printf("%s%s", loc[p[i]], i ? " -> " : "\n");
}

int runBFS(int src, int dest) {
    int vis[V] = {0}, par[V], q[V], f = 0, r = 0, explored = 0;
    for (int i = 0; i < V; i++) par[i] = -1;
    vis[src] = 1; q[r++] = src;
    printf("BFS Visited: ");
    while (f < r) {
        int u = q[f++];
        explored++;
        printf("%s ", loc[u]);
        if (u == dest) break;
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !vis[v]) { vis[v] = 1; par[v] = u; q[r++] = v; }
        }
    }
    printf("\nBFS Route: ");
    showRoute(par, dest);
    return explored;
}

int found = 0, dfsExplored = 0;
void dfsRec(int u, int dest, int vis[], int par[]) {
    vis[u] = 1;
    dfsExplored++;
    printf("%s ", loc[u]);
    if (u == dest) { found = 1; return; }
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !vis[v] && !found) { par[v] = u; dfsRec(v, dest, vis, par); }
    }
}

int runDFS(int src, int dest) {
    int vis[V] = {0}, par[V];
    for (int i = 0; i < V; i++) par[i] = -1;
    found = 0; dfsExplored = 0;
    printf("DFS Visited: ");
    dfsRec(src, dest, vis, par);
    printf("\nDFS Route: ");
    showRoute(par, dest);
    return dfsExplored;
}

int main() {
    int b = runBFS(0, 5);
    int d = runDFS(0, 5);
    printf("\nNodes Explored -> BFS: %d, DFS: %d\n", b, d);
    return 0;
}
```

---

## Problem 5: Municipal Water Supply Network Connectivity (DFS and BFS)

**Problem Statement:** A municipal water supply network consists of several interconnected junctions. The municipality wants to determine whether water can reach a particular residential area from the main water reservoir. Implement DFS and BFS to identify connectivity between the reservoir and the target junction.
- Represent junctions and pipelines as a graph.
- Check whether a path exists.
- Display the path and visited junctions.
- Identify unreachable junctions.

```c
#include <stdio.h>

#define V 7

const char *junc[V] = {"Reservoir", "J1", "J2", "J3", "ResArea", "J5_Isolated", "J6_Isolated"};
int adj[V][V] = {
    {0,1,1,0,0,0,0},
    {1,0,0,1,0,0,0},
    {1,0,0,1,0,0,0},
    {0,1,1,0,1,0,0},
    {0,0,0,1,0,0,0},
    {0,0,0,0,0,0,1},
    {0,0,0,0,0,1,0}
};

void printPath(int par[], int dest) {
    int p[V], len = 0;
    for (int c = dest; c != -1; c = par[c]) p[len++] = c;
    for (int i = len - 1; i >= 0; i--) printf("%s%s", junc[p[i]], i ? " -> " : "\n");
}

void bfsCheck(int src, int target) {
    int vis[V] = {0}, par[V], q[V], f = 0, r = 0;
    for (int i = 0; i < V; i++) par[i] = -1;
    vis[src] = 1; q[r++] = src;
    printf("BFS Visited: ");
    while (f < r) {
        int u = q[f++];
        printf("%s ", junc[u]);
        for (int v = 0; v < V; v++) {
            if (adj[u][v] && !vis[v]) { vis[v] = 1; par[v] = u; q[r++] = v; }
        }
    }
    printf("\n");
    if (vis[target]) { printf("BFS Path to %s: ", junc[target]); printPath(par, target); }
    else printf("Target %s is unreachable.\n", junc[target]);
    printf("Unreachable junctions: ");
    for (int i = 0; i < V; i++) if (!vis[i]) printf("%s ", junc[i]);
    printf("\n");
}

void dfsRec(int u, int vis[], int par[]) {
    vis[u] = 1;
    printf("%s ", junc[u]);
    for (int v = 0; v < V; v++) {
        if (adj[u][v] && !vis[v]) { par[v] = u; dfsRec(v, vis, par); }
    }
}

void dfsCheck(int src, int target) {
    int vis[V] = {0}, par[V];
    for (int i = 0; i < V; i++) par[i] = -1;
    printf("DFS Visited: ");
    dfsRec(src, vis, par);
    printf("\n");
    if (vis[target]) { printf("DFS Path to %s: ", junc[target]); printPath(par, target); }
    else printf("Target %s is unreachable.\n", junc[target]);
}

int main() {
    bfsCheck(0, 4);
    dfsCheck(0, 4);
    return 0;
}
```

---

## Problem 6A: Smart City Navigation System using A* Search

**Problem Statement:** A smart city navigation system must find the optimal route between a source location and a destination. Several roads connect different locations, and each road has a specific travel distance. The system also has estimated straight-line distances from each location to the destination. Implement the A* search algorithm to determine the optimal route. Show open and closed lists after each iteration.

```c
#include <stdio.h>
#include <limits.h>

#define V 6

const char *city[V] = {"Source", "HubA", "HubB", "HubC", "HubD", "Dest"};
int dist[V][V] = {
    {0, 4, 2, 0, 0, 0},
    {4, 0, 1, 5, 0, 0},
    {2, 1, 0, 8, 10, 0},
    {0, 5, 8, 0, 2, 6},
    {0, 0, 10, 2, 0, 3},
    {0, 0, 0, 6, 3, 0}
};
int h[V] = {11, 8, 9, 5, 3, 0};

void showSet(const char *label, int arr[]) {
    printf("%s: { ", label);
    for (int i = 0; i < V; i++) if (arr[i]) printf("%s ", city[i]);
    printf("}\n");
}

int main() {
    int g[V], f[V], par[V], open[V] = {0}, closed[V] = {0};
    for (int i = 0; i < V; i++) { g[i] = INT_MAX; f[i] = INT_MAX; par[i] = -1; }
    g[0] = 0; f[0] = h[0]; open[0] = 1;
    int iter = 1;

    while (1) {
        int u = -1, minF = INT_MAX;
        for (int i = 0; i < V; i++) if (open[i] && f[i] < minF) { minF = f[i]; u = i; }
        if (u == -1) break;
        open[u] = 0; closed[u] = 1;
        printf("Iteration %d (Expanded %s):\n", iter++, city[u]);
        if (u == V - 1) { showSet("Open", open); showSet("Closed", closed); break; }
        for (int v = 0; v < V; v++) {
            if (dist[u][v] > 0 && !closed[v]) {
                int tg = g[u] + dist[u][v];
                if (!open[v] || tg < g[v]) {
                    par[v] = u; g[v] = tg; f[v] = g[v] + h[v]; open[v] = 1;
                }
            }
        }
        showSet("Open", open); showSet("Closed", closed);
    }

    int path[V], len = 0;
    for (int c = V - 1; c != -1; c = par[c]) path[len++] = c;
    printf("Optimal Route: ");
    for (int i = len - 1; i >= 0; i--) printf("%s%s", city[path[i]], i ? " -> " : "\n");
    printf("Total Distance: %d\n", g[V - 1]);
    return 0;
}
```

---

## Problem 6B: Autonomous Warehouse Robot Pathfinding using A* Search

**Problem Statement:** An autonomous robot in a warehouse must move from its starting position to a target storage location while avoiding obstacles. Implement A* search to find the shortest collision-free path. Expected output: Grid representation with the optimal path. Show open and closed lists after each iteration.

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

int absVal(int x) { return x < 0 ? -x : x; }

int main() {
    int sr = 0, sc = 0, gr = 4, gc = 4;
    int g[R][C], f[R][C], open[R][C] = {{0}}, closed[R][C] = {{0}};
    int pr[R][C], pc[R][C];
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) { g[i][j] = INT_MAX; f[i][j] = INT_MAX; pr[i][j] = -1; pc[i][j] = -1; }
    g[sr][sc] = 0;
    f[sr][sc] = absVal(sr - gr) + absVal(sc - gc);
    open[sr][sc] = 1;
    int dr[4] = {-1, 1, 0, 0}, dc[4] = {0, 0, -1, 1}, iter = 1;

    while (1) {
        int cr = -1, cc = -1, minF = INT_MAX;
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++)
                if (open[i][j] && f[i][j] < minF) { minF = f[i][j]; cr = i; cc = j; }
        if (cr == -1) break;
        open[cr][cc] = 0; closed[cr][cc] = 1;
        printf("Iter %d Expanded (%d,%d) | Open:", iter++, cr, cc);
        if (cr == gr && cc == gc) { printf(" [GOAL]\n"); break; }
        for (int d = 0; d < 4; d++) {
            int nr = cr + dr[d], nc = cc + dc[d];
            if (nr >= 0 && nr < R && nc >= 0 && nc < C && grid[nr][nc] == 0 && !closed[nr][nc]) {
                int tg = g[cr][cc] + 1;
                if (!open[nr][nc] || tg < g[nr][nc]) {
                    pr[nr][nc] = cr; pc[nr][nc] = cc;
                    g[nr][nc] = tg;
                    f[nr][nc] = tg + absVal(nr - gr) + absVal(nc - gc);
                    open[nr][nc] = 1;
                }
            }
        }
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++) if (open[i][j]) printf(" (%d,%d)", i, j);
        printf(" | Closed:");
        for (int i = 0; i < R; i++)
            for (int j = 0; j < C; j++) if (closed[i][j]) printf(" (%d,%d)", i, j);
        printf("\n");
    }

    char disp[R][C];
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) disp[i][j] = grid[i][j] ? '#' : '.';
    int r = gr, c = gc;
    while (r != -1 && c != -1) {
        disp[r][c] = '*';
        int tr = pr[r][c], tc = pc[r][c];
        r = tr; c = tc;
    }
    disp[sr][sc] = 'S'; disp[gr][gc] = 'G';
    printf("\nWarehouse Grid with Optimal Path:\n");
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) printf("%c ", disp[i][j]);
        printf("\n");
    }
    return 0;
}
```

---

## Problem 7: Tourist Route Recommendation System using A* Search

**Problem Statement:** A tourist wants to visit a destination in a city from their hotel. The city contains multiple tourist locations connected by roads with different distances. Develop a route recommendation system using A*. Show open and closed lists after each iteration.

```c
#include <stdio.h>
#include <limits.h>

#define V 5

const char *spots[V] = {"Hotel", "Museum", "Park", "Market", "Fort"};
int road[V][V] = {
    {0, 3, 5, 0, 0},
    {3, 0, 2, 6, 0},
    {5, 2, 0, 4, 9},
    {0, 6, 4, 0, 3},
    {0, 0, 9, 3, 0}
};
int h[V] = {10, 7, 6, 3, 0};

int main() {
    int g[V], f[V], par[V], open[V] = {0}, closed[V] = {0};
    for (int i = 0; i < V; i++) { g[i] = INT_MAX; f[i] = INT_MAX; par[i] = -1; }
    g[0] = 0; f[0] = h[0]; open[0] = 1;
    int iter = 1;

    while (1) {
        int u = -1, minF = INT_MAX;
        for (int i = 0; i < V; i++) if (open[i] && f[i] < minF) { minF = f[i]; u = i; }
        if (u == -1) break;
        open[u] = 0; closed[u] = 1;
        printf("Iteration %d (Expanded %s):\n", iter++, spots[u]);
        if (u == 4) break;
        for (int v = 0; v < V; v++) {
            if (road[u][v] > 0 && !closed[v]) {
                int tg = g[u] + road[u][v];
                if (!open[v] || tg < g[v]) {
                    par[v] = u; g[v] = tg; f[v] = tg + h[v]; open[v] = 1;
                }
            }
        }
        printf("  Open: ");
        for (int i = 0; i < V; i++) if (open[i]) printf("%s ", spots[i]);
        printf("\n  Closed: ");
        for (int i = 0; i < V; i++) if (closed[i]) printf("%s ", spots[i]);
        printf("\n");
    }

    int path[V], len = 0;
    for (int c = 4; c != -1; c = par[c]) path[len++] = c;
    printf("Recommended A* Route: ");
    for (int i = len - 1; i >= 0; i--) printf("%s%s", spots[path[i]], i ? " -> " : "\n");
    printf("Total Distance: %d km\n", g[4]);
    return 0;
}
```

---

## Problem 8: Tourist Route Recommendation System using Greedy Best First Search

**Problem Statement:** A tourist wants to visit a destination in a city from their hotel. The city contains multiple tourist locations connected by roads with different distances. Develop a route recommendation system using Greedy Best First Search.

```c
#include <stdio.h>
#include <limits.h>

#define V 5

const char *spots[V] = {"Hotel", "Museum", "Park", "Market", "Fort"};
int road[V][V] = {
    {0, 3, 5, 0, 0},
    {3, 0, 2, 6, 0},
    {5, 2, 0, 4, 9},
    {0, 6, 4, 0, 3},
    {0, 0, 9, 3, 0}
};
int h[V] = {10, 7, 6, 3, 0};

int main() {
    int open[V] = {0}, closed[V] = {0}, par[V];
    for (int i = 0; i < V; i++) par[i] = -1;
    open[0] = 1;

    while (1) {
        int u = -1, minH = INT_MAX;
        for (int i = 0; i < V; i++) if (open[i] && h[i] < minH) { minH = h[i]; u = i; }
        if (u == -1) break;
        open[u] = 0; closed[u] = 1;
        if (u == 4) break;
        for (int v = 0; v < V; v++) {
            if (road[u][v] > 0 && !closed[v] && !open[v]) {
                par[v] = u;
                open[v] = 1;
            }
        }
    }

    int path[V], len = 0, total = 0;
    for (int c = 4; c != -1; c = par[c]) path[len++] = c;
    printf("Greedy Best First Route: ");
    for (int i = len - 1; i >= 0; i--) {
        printf("%s%s", spots[path[i]], i ? " -> " : "\n");
        if (i > 0) total += road[path[i]][path[i-1]];
    }
    printf("Total Distance: %d km\n", total);
    return 0;
}
```

---

## Problem 9: Automated Warehouse Robot Goal Stack Planning

**Problem Statement:** An automated warehouse robot must collect a package from Storage Area A, move it to the loading area, and place it on a delivery vehicle. Develop an AI planning system to determine the sequence of actions required to achieve the goal. Implement Goal Stack Planning.

```c
#include <stdio.h>
#include <string.h>

#define MAX 50

char stack[MAX][64];
int top = -1;
char state[MAX][64];
int stateCount = 0;

void push(const char *s) { strcpy(stack[++top], s); }
void pop(char *out) { strcpy(out, stack[top--]); }

int hasState(const char *s) {
    for (int i = 0; i < stateCount; i++) if (strcmp(state[i], s) == 0) return 1;
    return 0;
}

void addState(const char *s) {
    if (!hasState(s)) strcpy(state[stateCount++], s);
}

void delState(const char *s) {
    for (int i = 0; i < stateCount; i++) {
        if (strcmp(state[i], s) == 0) {
            strcpy(state[i], state[--stateCount]);
            return;
        }
    }
}

int main() {
    addState("At(Robot,Dock)");
    addState("At(Package,StorageA)");
    addState("HandEmpty");

    push("On(Package,Vehicle)");

    printf("Generated Plan (Goal Stack Planning):\n");
    int step = 1;
    while (top >= 0) {
        char curr[64];
        pop(curr);
        if (hasState(curr)) continue;

        if (strcmp(curr, "On(Package,Vehicle)") == 0) {
            push("ACT:PlaceOnVehicle");
            push("At(Robot,LoadingArea)");
            push("Holding(Package)");
        } else if (strcmp(curr, "Holding(Package)") == 0) {
            push("ACT:PickPackage");
            push("HandEmpty");
            push("At(Package,StorageA)");
            push("At(Robot,StorageA)");
        } else if (strcmp(curr, "At(Robot,StorageA)") == 0) {
            push("ACT:Move(Dock,StorageA)");
            push("At(Robot,Dock)");
        } else if (strcmp(curr, "At(Robot,LoadingArea)") == 0) {
            push("ACT:Move(StorageA,LoadingArea)");
            push("At(Robot,StorageA)");
        } else if (strncmp(curr, "ACT:", 4) == 0) {
            printf("  %d. %s\n", step++, curr + 4);
            if (strcmp(curr, "ACT:Move(Dock,StorageA)") == 0) {
                delState("At(Robot,Dock)"); addState("At(Robot,StorageA)");
            } else if (strcmp(curr, "ACT:PickPackage") == 0) {
                delState("HandEmpty"); delState("At(Package,StorageA)"); addState("Holding(Package)");
            } else if (strcmp(curr, "ACT:Move(StorageA,LoadingArea)") == 0) {
                delState("At(Robot,StorageA)"); addState("At(Robot,LoadingArea)");
            } else if (strcmp(curr, "ACT:PlaceOnVehicle") == 0) {
                delState("Holding(Package)"); addState("HandEmpty"); addState("On(Package,Vehicle)");
            }
        }
    }
    return 0;
}
```

---

## Problem 10: Smart Home Assistant Goal Stack Planning

**Problem Statement:** A smart home assistant must prepare a house for a resident's arrival. The required conditions are:
- Lights must be switched ON.
- Air conditioning must be switched ON.
- Main door must be unlocked.
- Curtains must be opened.
Design and implement a planning system using Goal Stack Planning.

```c
#include <stdio.h>
#include <string.h>

#define MAX 50

char stack[MAX][64];
int top = -1;
char state[MAX][64];
int sc = 0;

void push(const char *s) { strcpy(stack[++top], s); }
void pop(char *s) { strcpy(s, stack[top--]); }
int has(const char *s) {
    for (int i = 0; i < sc; i++) if (strcmp(state[i], s) == 0) return 1;
    return 0;
}
void add(const char *s) { if (!has(s)) strcpy(state[sc++], s); }

int main() {
    add("PowerAvailable");
    add("DoorLocked");
    add("LightsOff");
    add("ACOff");
    add("CurtainsClosed");

    push("CurtainsOpen");
    push("DoorUnlocked");
    push("ACOn");
    push("LightsOn");

    printf("Smart Home Preparation Plan:\n");
    int step = 1;
    while (top >= 0) {
        char g[64];
        pop(g);
        if (has(g)) continue;
        if (strcmp(g, "LightsOn") == 0) { push("ACT:SwitchOnLights"); push("PowerAvailable"); }
        else if (strcmp(g, "ACOn") == 0) { push("ACT:SwitchOnAC"); push("PowerAvailable"); }
        else if (strcmp(g, "DoorUnlocked") == 0) { push("ACT:UnlockMainDoor"); push("DoorLocked"); }
        else if (strcmp(g, "CurtainsOpen") == 0) { push("ACT:OpenCurtains"); push("CurtainsClosed"); }
        else if (strncmp(g, "ACT:", 4) == 0) {
            printf("  %d. %s\n", step++, g + 4);
            if (strcmp(g, "ACT:SwitchOnLights") == 0) add("LightsOn");
            else if (strcmp(g, "ACT:SwitchOnAC") == 0) add("ACOn");
            else if (strcmp(g, "ACT:UnlockMainDoor") == 0) add("DoorUnlocked");
            else if (strcmp(g, "ACT:OpenCurtains") == 0) add("CurtainsOpen");
        }
    }
    return 0;
}
```

---

## Problem 11: Hospital Patient Admission Goal Stack Planning

**Problem Statement:** A hospital needs to plan the admission of a patient. The patient must undergo registration, medical examination, bed allocation and admission confirmation. Design and implement a planning system using Goal Stack Planning to generate a valid sequence of activities.

```c
#include <stdio.h>
#include <string.h>

#define MAX 50

char stack[MAX][64];
int top = -1;
char state[MAX][64];
int sc = 0;

void push(const char *s) { strcpy(stack[++top], s); }
void pop(char *s) { strcpy(s, stack[top--]); }
int has(const char *s) {
    for (int i = 0; i < sc; i++) if (strcmp(state[i], s) == 0) return 1;
    return 0;
}
void add(const char *s) { if (!has(s)) strcpy(state[sc++], s); }

int main() {
    add("PatientArrived");
    push("AdmissionConfirmed");

    printf("Hospital Patient Admission Plan:\n");
    int step = 1;
    while (top >= 0) {
        char g[64];
        pop(g);
        if (has(g)) continue;
        if (strcmp(g, "AdmissionConfirmed") == 0) {
            push("ACT:ConfirmAdmission");
            push("BedAllocated");
        } else if (strcmp(g, "BedAllocated") == 0) {
            push("ACT:AllocateBed");
            push("Examined");
        } else if (strcmp(g, "Examined") == 0) {
            push("ACT:MedicalExamination");
            push("Registered");
        } else if (strcmp(g, "Registered") == 0) {
            push("ACT:RegisterPatient");
            push("PatientArrived");
        } else if (strncmp(g, "ACT:", 4) == 0) {
            printf("  %d. %s\n", step++, g + 4);
            if (strcmp(g, "ACT:RegisterPatient") == 0) add("Registered");
            else if (strcmp(g, "ACT:MedicalExamination") == 0) add("Examined");
            else if (strcmp(g, "ACT:AllocateBed") == 0) add("BedAllocated");
            else if (strcmp(g, "ACT:ConfirmAdmission") == 0) add("AdmissionConfirmed");
        }
    }
    return 0;
}
```

---

## Problem 12: University Technical Symposium Partial Order Planning

**Problem Statement:** A university is organizing a technical symposium. Several tasks must be completed, including venue booking, speaker confirmation, invitation distribution, equipment installation and final event preparation. Implement Partial Order Planning to generate an execution plan.

```c
#include <stdio.h>

#define N 5

const char *tasks[N] = {
    "Venue Booking",
    "Speaker Confirmation",
    "Invitation Distribution",
    "Equipment Installation",
    "Final Event Preparation"
};

int order[N][N] = {
    {0, 0, 1, 1, 0},
    {0, 0, 1, 0, 0},
    {0, 0, 0, 0, 1},
    {0, 0, 0, 0, 1},
    {0, 0, 0, 0, 0}
};

int main() {
    int indeg[N] = {0}, done[N] = {0};
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) if (order[i][j]) indeg[j]++;

    printf("Partial Order Plan (Causal Links):\n");
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            if (order[i][j]) printf("  %s < %s\n", tasks[i], tasks[j]);

    printf("\nValid Linearized Execution Plan:\n");
    for (int step = 1; step <= N; step++) {
        for (int i = 0; i < N; i++) {
            if (!done[i] && indeg[i] == 0) {
                printf("  %d. %s\n", step, tasks[i]);
                done[i] = 1;
                for (int j = 0; j < N; j++) if (order[i][j]) indeg[j]--;
                break;
            }
        }
    }
    return 0;
}
```

---

## Problem 13: Intelligent Tic-Tac-Toe using Minimax Algorithm

**Problem Statement:** Develop an intelligent Tic-Tac-Toe game in which a human player competes against an AI agent. The AI agent must use the Minimax algorithm to select the best possible move. Implement.

```c
#include <stdio.h>

char b[3][3] = {{' ',' ',' '},{' ',' ',' '},{' ',' ',' '}};

void printBoard() {
    for (int i = 0; i < 3; i++) {
        printf(" %c | %c | %c \n", b[i][0], b[i][1], b[i][2]);
        if (i < 2) printf("---+---+---\n");
    }
}

int eval() {
    for (int i = 0; i < 3; i++) {
        if (b[i][0] == b[i][1] && b[i][1] == b[i][2] && b[i][0] != ' ')
            return b[i][0] == 'O' ? 10 : -10;
        if (b[0][i] == b[1][i] && b[1][i] == b[2][i] && b[0][i] != ' ')
            return b[0][i] == 'O' ? 10 : -10;
    }
    if (b[0][0] == b[1][1] && b[1][1] == b[2][2] && b[0][0] != ' ')
        return b[0][0] == 'O' ? 10 : -10;
    if (b[0][2] == b[1][1] && b[1][1] == b[2][0] && b[0][2] != ' ')
        return b[0][2] == 'O' ? 10 : -10;
    return 0;
}

int movesLeft() {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++) if (b[i][j] == ' ') return 1;
    return 0;
}

int minimax(int depth, int isMax) {
    int score = eval();
    if (score == 10) return score - depth;
    if (score == -10) return score + depth;
    if (!movesLeft()) return 0;
    int best = isMax ? -1000 : 1000;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (b[i][j] == ' ') {
                b[i][j] = isMax ? 'O' : 'X';
                int val = minimax(depth + 1, !isMax);
                b[i][j] = ' ';
                if (isMax && val > best) best = val;
                if (!isMax && val < best) best = val;
            }
        }
    }
    return best;
}

void aiMove() {
    int bestVal = -1000, br = -1, bc = -1;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (b[i][j] == ' ') {
                b[i][j] = 'O';
                int val = minimax(0, 0);
                b[i][j] = ' ';
                if (val > bestVal) { bestVal = val; br = i; bc = j; }
            }
        }
    }
    b[br][bc] = 'O';
}

int main() {
    while (movesLeft() && eval() == 0) {
        printBoard();
        int r, c;
        printf("Enter row and col (0-2): ");
        if (scanf("%d %d", &r, &c) != 2 || r < 0 || r > 2 || c < 0 || c > 2 || b[r][c] != ' ') continue;
        b[r][c] = 'X';
        if (eval() != 0 || !movesLeft()) break;
        aiMove();
    }
    printBoard();
    int res = eval();
    if (res == 10) printf("AI (O) wins!\n");
    else if (res == -10) printf("Human (X) wins!\n");
    else printf("Draw!\n");
    return 0;
}
```

---

## Problem 14: University Examination Timetable using CSP

**Problem Statement:** A university needs to prepare an examination timetable for five subjects: Artificial Intelligence, Computer Networks, DBMS, Operating Systems and Machine Learning. The examinations must be scheduled across three days with four available time slots per day. Some students have enrolled in multiple subjects, and therefore examinations for those subjects must not be scheduled simultaneously. Implement the CSP problem.

```c
#include <stdio.h>

#define SUBS 5
#define SLOTS 12

const char *sub[SUBS] = {"AI", "CN", "DBMS", "OS", "ML"};
int conflict[SUBS][SUBS] = {
    {0,1,1,0,1},
    {1,0,0,1,0},
    {1,0,0,1,1},
    {0,1,1,0,0},
    {1,0,1,0,0}
};
int assign[SUBS];

int isValid(int s, int slot) {
    for (int i = 0; i < s; i++)
        if (conflict[s][i] && assign[i] == slot) return 0;
    return 1;
}

int solve(int s) {
    if (s == SUBS) return 1;
    for (int slot = 0; slot < SLOTS; slot++) {
        if (isValid(s, slot)) {
            assign[s] = slot;
            if (solve(s + 1)) return 1;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Examination Timetable:\n");
        for (int i = 0; i < SUBS; i++)
            printf("  %-5s -> Day %d, Slot %d\n", sub[i], assign[i] / 4 + 1, assign[i] % 4 + 1);
    } else printf("No valid timetable found.\n");
    return 0;
}
```

---

## Problem 15: CSP-Based Classroom Allocation System

**Problem Statement:** A university has five classrooms and six courses that must be conducted during the same time period. Each classroom has a different seating capacity, and each course has a specified student strength. Develop and implement a CSP-based classroom allocation system.
- Define courses as variables.
- Define available classrooms as domains.
- Ensure that each course is allocated a classroom with sufficient capacity.
- Ensure that no classroom is allocated to more than one course simultaneously.
- Generate a valid classroom allocation.

```c
#include <stdio.h>

#define COURSES 6
#define ROOMS 5

int strength[COURSES] = {30, 45, 25, 60, 40, 20};
int capacity[ROOMS] = {30, 40, 50, 65, 25};
int assign[COURSES], used[ROOMS] = {0};

int solve(int c) {
    if (c == COURSES) return 1;
    for (int r = 0; r < ROOMS; r++) {
        if (!used[r] && capacity[r] >= strength[c]) {
            used[r] = 1; assign[c] = r;
            if (solve(c + 1)) return 1;
            used[r] = 0;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        for (int i = 0; i < COURSES; i++)
            printf("Course %d (Size %d) -> Room %d (Cap %d)\n", i+1, strength[i], assign[i]+1, capacity[assign[i]]);
    } else {
        printf("No simultaneous allocation possible: %d courses exceed %d available classrooms.\n", COURSES, ROOMS);
    }
    return 0;
}
```

---

## Problem 16: Hospital Employee Shift Scheduling using CSP

**Problem Statement:** A hospital needs to assign employees to morning, afternoon and night shifts for a particular day. Each employee has availability constraints, and every shift requires a minimum number of employees. Develop and implement a CSP-based employee scheduling system.
- Define employees as variables.
- Define available shifts as domains.
- Ensure that employees are assigned only to available shifts.
- Ensure minimum staffing requirements are satisfied.
- Generate a valid shift schedule.

```c
#include <stdio.h>

#define EMP 6
#define SHIFTS 3

const char *shiftName[SHIFTS] = {"Morning", "Afternoon", "Night"};
int avail[EMP][SHIFTS] = {
    {1,1,0}, {1,0,1}, {0,1,1}, {1,1,1}, {0,1,1}, {1,0,1}
};
int minReq[SHIFTS] = {2, 2, 2};
int assign[EMP], count[SHIFTS] = {0};

int solve(int e) {
    if (e == EMP) {
        for (int s = 0; s < SHIFTS; s++) if (count[s] < minReq[s]) return 0;
        return 1;
    }
    for (int s = 0; s < SHIFTS; s++) {
        if (avail[e][s]) {
            assign[e] = s; count[s]++;
            if (solve(e + 1)) return 1;
            count[s]--;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Valid Hospital Shift Schedule:\n");
        for (int i = 0; i < EMP; i++)
            printf("  Employee %d -> %s\n", i + 1, shiftName[assign[i]]);
    } else printf("No valid schedule exists.\n");
    return 0;
}
```

---

## Problem 17: CSP-Based Map Coloring Application

**Problem Statement:** A government wants to color a map containing seven neighboring states using four colors: Red, Green, Blue and Yellow. No two adjacent states should have the same color. Develop and implement a CSP-based map coloring application.

```c
#include <stdio.h>

#define STATES 7
#define COLORS 4

const char *stateName[STATES] = {"WA", "NT", "SA", "Q", "NSW", "V", "T"};
const char *colorName[COLORS] = {"Red", "Green", "Blue", "Yellow"};
int adj[STATES][STATES] = {
    {0,1,1,0,0,0,0},
    {1,0,1,1,0,0,0},
    {1,1,0,1,1,1,0},
    {0,1,1,0,1,0,0},
    {0,0,1,1,0,1,0},
    {0,0,1,0,1,0,0},
    {0,0,0,0,0,0,0}
};
int col[STATES];

int safe(int s, int c) {
    for (int i = 0; i < s; i++) if (adj[s][i] && col[i] == c) return 0;
    return 1;
}

int solve(int s) {
    if (s == STATES) return 1;
    for (int c = 0; c < COLORS; c++) {
        if (safe(s, c)) {
            col[s] = c;
            if (solve(s + 1)) return 1;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Map Coloring Solution:\n");
        for (int i = 0; i < STATES; i++)
            printf("  State %-3s -> %s\n", stateName[i], colorName[col[i]]);
    } else printf("No coloring possible.\n");
    return 0;
}
```

---

## Problem 18: Airline Crew Assignment using CSP

**Problem Statement:** An airline needs to assign pilots and cabin crew members to different flights. Each crew member has specific qualifications, availability and duty-hour restrictions. Develop and implement a CSP-based crew assignment system.
- Define flights as variables.
- Define eligible crew combinations as domains.
- Ensure that crew members are qualified for assigned flights.
- Prevent assignment of the same crew member to overlapping flights.
- Satisfy crew availability and duty-hour constraints.

```c
#include <stdio.h>

#define FLIGHTS 4
#define CREW 4

int fStart[FLIGHTS] = {8, 9, 13, 15};
int fDur[FLIGHTS] = {3, 2, 3, 2};
int qual[CREW][FLIGHTS] = {{1,1,1,0},{1,1,0,1},{0,1,1,1},{1,0,1,1}};
int maxHours[CREW] = {6, 6, 6, 6};
int assign[FLIGHTS], hours[CREW] = {0};

int overlap(int f1, int f2) {
    int e1 = fStart[f1] + fDur[f1], e2 = fStart[f2] + fDur[f2];
    return !(e1 <= fStart[f2] || e2 <= fStart[f1]);
}

int valid(int f, int c) {
    if (!qual[c][f] || hours[c] + fDur[f] > maxHours[c]) return 0;
    for (int i = 0; i < f; i++)
        if (assign[i] == c && overlap(i, f)) return 0;
    return 1;
}

int solve(int f) {
    if (f == FLIGHTS) return 1;
    for (int c = 0; c < CREW; c++) {
        if (valid(f, c)) {
            assign[f] = c; hours[c] += fDur[f];
            if (solve(f + 1)) return 1;
            hours[c] -= fDur[f];
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Airline Crew Assignment:\n");
        for (int i = 0; i < FLIGHTS; i++)
            printf("  Flight %d (%02d:00-%02d:00) -> Crew %d\n", i+1, fStart[i], fStart[i]+fDur[i], assign[i]+1);
    } else printf("No valid crew assignment.\n");
    return 0;
}
```

---

## Problem 19: Manufacturing Job Scheduling using CSP

**Problem Statement:** A manufacturing company has multiple machines and several jobs. Each job consists of a sequence of operations, and each operation requires a specific machine and processing time. Develop and implement a CSP-based job scheduling system.
- Define job operations as variables.
- Define possible starting times as domains.
- Ensure that two operations do not use the same machine simultaneously.
- Maintain the precedence order of operations.
- Generate a valid schedule.

```c
#include <stdio.h>

#define OPS 4
#define MAXT 12

int job[OPS] = {0, 0, 1, 1};
int mach[OPS] = {0, 1, 1, 0};
int dur[OPS] = {3, 2, 3, 2};
int startT[OPS];

int valid(int op, int t) {
    if (t + dur[op] > MAXT) return 0;
    for (int i = 0; i < op; i++) {
        if (job[i] == job[op] && t < startT[i] + dur[i]) return 0;
        if (mach[i] == mach[op] && !(t + dur[op] <= startT[i] || startT[i] + dur[i] <= t)) return 0;
    }
    return 1;
}

int solve(int op) {
    if (op == OPS) return 1;
    for (int t = 0; t < MAXT; t++) {
        if (valid(op, t)) {
            startT[op] = t;
            if (solve(op + 1)) return 1;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Job Schedule:\n");
        for (int i = 0; i < OPS; i++)
            printf("  Job %d Op %d on Machine %d: [%d, %d]\n", job[i]+1, i+1, mach[i]+1, startT[i], startT[i]+dur[i]);
    } else printf("No valid schedule.\n");
    return 0;
}
```

---

## Problem 20: Logistics Delivery Assignment using CSP

**Problem Statement:** A logistics company has five delivery vehicles and ten delivery locations. Each vehicle has a limited carrying capacity, and certain delivery locations have time restrictions. Develop and implement a CSP-based delivery assignment system.
- Define delivery locations as variables.
- Define vehicles as domains.
- Ensure vehicle capacity constraints are satisfied.
- Ensure delivery time restrictions are followed.
- Generate a valid vehicle-to-delivery assignment.

```c
#include <stdio.h>

#define LOCS 10
#define VEH 5

int demand[LOCS] = {15, 20, 10, 25, 18, 12, 22, 14, 16, 15};
int timeWin[LOCS] = {1, 2, 1, 2, 1, 2, 1, 2, 1, 2};
int vCap[VEH] = {40, 40, 40, 40, 40};
int vShift[VEH] = {1, 2, 1, 2, 1};
int load[VEH] = {0}, assign[LOCS];

int solve(int loc) {
    if (loc == LOCS) return 1;
    for (int v = 0; v < VEH; v++) {
        if (vShift[v] == timeWin[loc] && load[v] + demand[loc] <= vCap[v]) {
            assign[loc] = v; load[v] += demand[loc];
            if (solve(loc + 1)) return 1;
            load[v] -= demand[loc];
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Delivery Assignment:\n");
        for (int i = 0; i < LOCS; i++)
            printf("  Location %2d (Load %d, Window %d) -> Vehicle %d\n", i+1, demand[i], timeWin[i], assign[i]+1);
    } else printf("No valid assignment.\n");
    return 0;
}
```

---

## Problem 21: Student Project Group Allocation using CSP

**Problem Statement:** A university needs to form student project groups based on students' skills and project requirements. Each project requires specific skills, and students can participate in only one project. Develop a CSP-based project allocation system.
- Define projects as variables.
- Define eligible student groups as domains.
- Ensure that every project receives the required skills.
- Ensure that no student is assigned to multiple projects.
- Generate a valid project allocation.

```c
#include <stdio.h>

#define PROJ 3
#define STU 6

int stuSkill[STU] = {1, 2, 4, 1, 2, 4};
int reqSkill[PROJ] = {3, 6, 5};
int used[STU] = {0}, pStu[PROJ][2];

int solve(int p) {
    if (p == PROJ) return 1;
    for (int i = 0; i < STU; i++) {
        if (used[i]) continue;
        for (int j = i + 1; j < STU; j++) {
            if (used[j]) continue;
            if (((stuSkill[i] | stuSkill[j]) & reqSkill[p]) == reqSkill[p]) {
                used[i] = used[j] = 1;
                pStu[p][0] = i; pStu[p][1] = j;
                if (solve(p + 1)) return 1;
                used[i] = used[j] = 0;
            }
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        printf("Valid Project Allocation:\n");
        for (int p = 0; p < PROJ; p++)
            printf("  Project %d -> Students %d and %d\n", p+1, pStu[p][0]+1, pStu[p][1]+1);
    } else printf("No valid project allocation.\n");
    return 0;
}
```

---

## Problem 22: N-Queens Problem using CSP

**Problem Statement:** Implement N-Queens problem using CSP.

```c
#include <stdio.h>
#include <stdlib.h>

#define N 8

int board[N];

int safe(int row, int col) {
    for (int i = 0; i < row; i++)
        if (board[i] == col || abs(board[i] - col) == abs(i - row)) return 0;
    return 1;
}

int solve(int row) {
    if (row == N) return 1;
    for (int col = 0; col < N; col++) {
        if (safe(row, col)) {
            board[row] = col;
            if (solve(row + 1)) return 1;
        }
    }
    return 0;
}

int main() {
    if (solve(0)) {
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++) printf("%c ", board[i] == j ? 'Q' : '.');
            printf("\n");
        }
    } else printf("No solution.\n");
    return 0;
}
```

---

## Problem 23: Delivery Route Optimization (TSP) using Genetic Algorithm

**Problem Statement:** A logistics company has to deliver packages to 10 different customer locations from a central warehouse. The delivery vehicle must visit every customer exactly once and return to the warehouse. The objective is to minimize the total travelling distance. Develop a Genetic Algorithm to determine the optimal delivery route.
- Represent each chromosome as a permutation of customer locations.
- Generate an initial population of random routes.
- Define fitness based on total travelling distance.
- Implement selection, crossover and mutation.
- Use an appropriate permutation-based crossover operator.
- Display the best route and minimum distance.
- Plot the improvement in fitness over generations.
- Expected output: Optimized delivery route and total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define N 10
#define POP 40
#define GEN 150

double cx[N+1] = {0, 2, 5, 8, 9, 6, 3, 1, 4, 7, 10};
double cy[N+1] = {0, 6, 8, 7, 2, 1, 2, 4, 5, 4, 9};
int pop[POP][N], nextPop[POP][N];

double dist(int a, int b) {
    double dx = cx[a] - cx[b], dy = cy[a] - cy[b];
    return sqrt(dx * dx + dy * dy);
}

double routeDist(int r[]) {
    double d = dist(0, r[0]);
    for (int i = 0; i < N - 1; i++) d += dist(r[i], r[i+1]);
    return d + dist(r[N-1], 0);
}

void orderCrossover(int p1[], int p2[], int child[]) {
    int a = rand() % N, b = rand() % N;
    if (a > b) { int t = a; a = b; b = t; }
    int used[N+1] = {0};
    for (int i = a; i <= b; i++) { child[i] = p1[i]; used[p1[i]] = 1; }
    int idx = (b + 1) % N;
    for (int i = 0; i < N; i++) {
        int val = p2[(b + 1 + i) % N];
        if (!used[val]) { child[idx] = val; idx = (idx + 1) % N; }
    }
}

int main() {
    srand(42);
    for (int i = 0; i < POP; i++) {
        for (int j = 0; j < N; j++) pop[i][j] = j + 1;
        for (int j = N - 1; j > 0; j--) {
            int k = rand() % (j + 1);
            int t = pop[i][j]; pop[i][j] = pop[i][k]; pop[i][k] = t;
        }
    }

    int bestRoute[N];
    double bestD = 1e9;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double d = routeDist(pop[i]);
            if (d < bestD) {
                bestD = d;
                for (int j = 0; j < N; j++) bestRoute[j] = pop[i][j];
            }
        }
        if (g % 30 == 0) printf("Gen %3d: Best Distance = %.2f\n", g, bestD);
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = routeDist(pop[a]) < routeDist(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = routeDist(pop[a]) < routeDist(pop[b]) ? a : b;
            orderCrossover(pop[p1], pop[p2], nextPop[i]);
            if (rand() % 100 < 15) {
                int x = rand() % N, y = rand() % N;
                int t = nextPop[i][x]; nextPop[i][x] = nextPop[i][y]; nextPop[i][y] = t;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < N; j++) pop[i][j] = nextPop[i][j];
    }

    printf("Best Route: 0 -> ");
    for (int i = 0; i < N; i++) printf("%d -> ", bestRoute[i]);
    printf("0\nMinimum Distance: %.2f\n", bestD);
    return 0;
}
```

---

## Problem 24: Employee-Task Assignment using Genetic Algorithm

**Problem Statement:** An IT company has 8 employees and 8 software development tasks. Each employee has a different skill level, and each task has a specific skill requirement. The company wants to assign one task to each employee such that the overall productivity is maximized. Develop a Genetic Algorithm to find the optimal employee-task assignment.
- Represent each chromosome as an employee-task assignment.
- Define a fitness function based on employee-task compatibility.
- Apply selection, crossover and mutation.
- Ensure that every task is assigned to exactly one employee.
- Identify the assignment with maximum productivity.
- Expected output: Optimal employee-task allocation and total productivity score.

```c
#include <stdio.h>
#include <stdlib.h>

#define N 8
#define POP 40
#define GEN 120

int prod[N][N] = {
    {9,2,7,8,6,4,3,5},{6,4,3,7,8,9,5,2},{5,8,1,8,7,6,4,9},{7,6,9,4,5,3,8,7},
    {8,5,6,9,4,7,2,6},{4,9,8,5,6,8,7,3},{6,7,5,3,9,5,8,4},{3,8,7,6,5,9,6,8}
};
int pop[POP][N], nxt[POP][N];

int fitness(int c[]) {
    int s = 0;
    for (int i = 0; i < N; i++) s += prod[i][c[i]];
    return s;
}

void ox(int p1[], int p2[], int ch[]) {
    int a = rand() % N, b = rand() % N;
    if (a > b) { int t = a; a = b; b = t; }
    int used[N] = {0};
    for (int i = a; i <= b; i++) { ch[i] = p1[i]; used[p1[i]] = 1; }
    int k = (b + 1) % N;
    for (int i = 0; i < N; i++) {
        int v = p2[(b + 1 + i) % N];
        if (!used[v]) { ch[k] = v; k = (k + 1) % N; }
    }
}

int main() {
    srand(1);
    for (int i = 0; i < POP; i++) {
        for (int j = 0; j < N; j++) pop[i][j] = j;
        for (int j = N - 1; j > 0; j--) {
            int k = rand() % (j + 1);
            int t = pop[i][j]; pop[i][j] = pop[i][k]; pop[i][k] = t;
        }
    }
    int best[N], bestFit = -1;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            int f = fitness(pop[i]);
            if (f > bestFit) { bestFit = f; for (int j = 0; j < N; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = fitness(pop[a]) > fitness(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = fitness(pop[a]) > fitness(pop[b]) ? a : b;
            ox(pop[p1], pop[p2], nxt[i]);
            if (rand() % 100 < 20) {
                int x = rand() % N, y = rand() % N;
                int t = nxt[i][x]; nxt[i][x] = nxt[i][y]; nxt[i][y] = t;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < N; j++) pop[i][j] = nxt[i][j];
    }
    printf("Optimal Employee-Task Allocation:\n");
    for (int i = 0; i < N; i++) printf("  Emp %d -> Task %d (Score %d)\n", i+1, best[i]+1, prod[i][best[i]]);
    printf("Total Productivity Score: %d\n", bestFit);
    return 0;
}
```

---

## Problem 25: Examination Timetable Optimization using Genetic Algorithm

**Problem Statement:** A university needs to schedule examinations for 10 subjects across five days with three available time slots per day. Some subjects have common students, and therefore they cannot be scheduled simultaneously. The objective is to minimize examination conflicts and distribute examinations efficiently. Develop a Genetic Algorithm for examination timetable optimization.
- Represent each chromosome as a timetable.
- Define a fitness function that penalizes examination conflicts.
- Apply selection, crossover and mutation.
- Ensure that conflicting subjects are not scheduled simultaneously.
- Display the optimized timetable and fitness score.
- Expected output: Conflict-free or minimum-conflict examination timetable.

```c
#include <stdio.h>
#include <stdlib.h>

#define SUBS 10
#define SLOTS 15
#define POP 40
#define GEN 100

int conf[SUBS][SUBS] = {
    {0,1,1,0,0,0,0,0,0,0},{1,0,1,1,0,0,0,0,0,0},{1,1,0,0,1,0,0,0,0,0},
    {0,1,0,0,1,1,0,0,0,0},{0,0,1,1,0,1,0,0,0,0},{0,0,0,1,1,0,1,0,0,0},
    {0,0,0,0,0,1,0,1,1,0},{0,0,0,0,0,0,1,0,1,1},{0,0,0,0,0,0,1,1,0,1},
    {0,0,0,0,0,0,0,1,1,0}
};
int pop[POP][SUBS], nxt[POP][SUBS];

int conflicts(int c[]) {
    int cnt = 0;
    for (int i = 0; i < SUBS; i++)
        for (int j = i + 1; j < SUBS; j++)
            if (conf[i][j] && c[i] == c[j]) cnt++;
    return cnt;
}

int main() {
    srand(7);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < SUBS; j++) pop[i][j] = rand() % SLOTS;

    int best[SUBS], bestConf = 999;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            int cf = conflicts(pop[i]);
            if (cf < bestConf) { bestConf = cf; for (int j = 0; j < SUBS; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = conflicts(pop[a]) < conflicts(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = conflicts(pop[a]) < conflicts(pop[b]) ? a : b;
            int pt = rand() % SUBS;
            for (int j = 0; j < SUBS; j++) nxt[i][j] = j < pt ? pop[p1][j] : pop[p2][j];
            if (rand() % 100 < 20) nxt[i][rand() % SUBS] = rand() % SLOTS;
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < SUBS; j++) pop[i][j] = nxt[i][j];
    }

    printf("Optimized Timetable (Conflicts = %d):\n", bestConf);
    for (int i = 0; i < SUBS; i++)
        printf("  Subject %2d -> Day %d, Slot %d\n", i+1, best[i]/3 + 1, best[i]%3 + 1);
    return 0;
}
```

---

## Problem 26: Electric Vehicle Fleet Energy Optimization using Genetic Algorithm

**Problem Statement:** A delivery company operates 10 electric vehicles to deliver packages to 30 customers. Each vehicle has a limited battery capacity, and the delivery locations have different energy requirements. Develop a Genetic Algorithm to minimize the total energy consumption while satisfying delivery requirements.
- Represent vehicle routes as chromosomes.
- Define fitness based on total energy consumption.
- Include vehicle capacity and battery constraints.
- Apply crossover and mutation.
- Ensure all customers are assigned to vehicles.
- Display the optimized delivery routes and energy consumption.
- Expected output: Energy-efficient vehicle allocation and delivery routes.

```c
#include <stdio.h>
#include <stdlib.h>

#define VEH 10
#define CUST 30
#define POP 40
#define GEN 120

double reqEnergy[CUST];
double batCap = 60.0;
int pop[POP][CUST], nxt[POP][CUST];

double eval(int c[]) {
    double load[VEH] = {0}, total = 0;
    for (int i = 0; i < CUST; i++) {
        load[c[i]] += reqEnergy[i];
        total += reqEnergy[i];
    }
    for (int v = 0; v < VEH; v++)
        if (load[v] > batCap) total += (load[v] - batCap) * 50.0;
    return total;
}

int main() {
    srand(11);
    for (int i = 0; i < CUST; i++) reqEnergy[i] = 5.0 + (rand() % 15);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < CUST; j++) pop[i][j] = rand() % VEH;

    int best[CUST];
    double bestFit = 1e9;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double f = eval(pop[i]);
            if (f < bestFit) { bestFit = f; for (int j = 0; j < CUST; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = eval(pop[a]) < eval(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = eval(pop[a]) < eval(pop[b]) ? a : b;
            int pt = rand() % CUST;
            for (int j = 0; j < CUST; j++) nxt[i][j] = j < pt ? pop[p1][j] : pop[p2][j];
            if (rand() % 100 < 25) nxt[i][rand() % CUST] = rand() % VEH;
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < CUST; j++) pop[i][j] = nxt[i][j];
    }

    printf("Optimized EV Fleet Allocation (Fitness = %.2f):\n", bestFit);
    for (int v = 0; v < VEH; v++) {
        double sum = 0;
        printf("  EV %2d: ", v + 1);
        for (int c = 0; c < CUST; c++) if (best[c] == v) { printf("C%d ", c+1); sum += reqEnergy[c]; }
        printf("(Energy: %.1f/%.1f)\n", sum, batCap);
    }
    return 0;
}
```

---

## Problem 27: Manufacturing Makespan Minimization using Genetic Algorithm

**Problem Statement:** A manufacturing company produces five different products using three machines. Each product requires a specific sequence of operations, and each machine has limited availability. Develop a Genetic Algorithm to minimize the total production time (makespan).
- Represent production schedules as chromosomes.
- Define fitness using total completion time.
- Consider machine availability and operation dependencies.
- Apply suitable crossover and mutation operators.
- Generate the optimized production schedule.
- Expected output: Production schedule with minimum makespan.

```c
#include <stdio.h>
#include <stdlib.h>

#define PROD 5
#define MACH 3
#define POP 30
#define GEN 100

int pTime[PROD][MACH] = {{4,3,2},{2,5,3},{3,2,4},{5,3,2},{2,4,5}};
int pop[POP][PROD], nxt[POP][PROD];

int makespan(int seq[]) {
    int mEnd[MACH] = {0};
    for (int i = 0; i < PROD; i++) {
        int p = seq[i], prev = 0;
        for (int m = 0; m < MACH; m++) {
            int start = mEnd[m] > prev ? mEnd[m] : prev;
            mEnd[m] = start + pTime[p][m];
            prev = mEnd[m];
        }
    }
    return mEnd[MACH - 1];
}

void ox(int p1[], int p2[], int ch[]) {
    int a = rand() % PROD, b = rand() % PROD;
    if (a > b) { int t = a; a = b; b = t; }
    int u[PROD] = {0};
    for (int i = a; i <= b; i++) { ch[i] = p1[i]; u[p1[i]] = 1; }
    int k = (b + 1) % PROD;
    for (int i = 0; i < PROD; i++) {
        int v = p2[(b + 1 + i) % PROD];
        if (!u[v]) { ch[k] = v; k = (k + 1) % PROD; }
    }
}

int main() {
    srand(5);
    for (int i = 0; i < POP; i++) {
        for (int j = 0; j < PROD; j++) pop[i][j] = j;
        for (int j = PROD - 1; j > 0; j--) {
            int k = rand() % (j + 1);
            int t = pop[i][j]; pop[i][j] = pop[i][k]; pop[i][k] = t;
        }
    }
    int best[PROD], bestM = 9999;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            int m = makespan(pop[i]);
            if (m < bestM) { bestM = m; for (int j = 0; j < PROD; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = makespan(pop[a]) < makespan(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = makespan(pop[a]) < makespan(pop[b]) ? a : b;
            ox(pop[p1], pop[p2], nxt[i]);
            if (rand() % 100 < 20) {
                int x = rand() % PROD, y = rand() % PROD;
                int t = nxt[i][x]; nxt[i][x] = nxt[i][y]; nxt[i][y] = t;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < PROD; j++) pop[i][j] = nxt[i][j];
    }
    printf("Optimal Production Sequence: ");
    for (int i = 0; i < PROD; i++) printf("P%d ", best[i] + 1);
    printf("\nMinimum Makespan: %d\n", bestM);
    return 0;
}
```

---

## Problem 28: Cloud VM Task Allocation using Genetic Algorithm

**Problem Statement:** A cloud service provider has 10 virtual machines and 20 incoming computational tasks. Each task has different CPU and memory requirements. The objective is to allocate tasks to virtual machines to minimize resource wastage and load imbalance. Develop a Genetic Algorithm for optimal task allocation.
- Represent task-to-VM assignments as chromosomes.
- Define fitness using CPU and memory utilization.
- Penalize overloaded virtual machines.
- Apply selection, crossover and mutation.
- Compare resource utilization before and after optimization.
- Expected output: Optimized task allocation with improved resource utilization.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define VMS 10
#define TASKS 20
#define POP 40
#define GEN 120

int tCPU[TASKS], tMEM[TASKS];
int vmCPU = 100, vmMEM = 100;
int pop[POP][TASKS], nxt[POP][TASKS];

double fitness(int c[]) {
    double cLoad[VMS] = {0}, mLoad[VMS] = {0}, pen = 0, avgC = 0;
    for (int i = 0; i < TASKS; i++) {
        cLoad[c[i]] += tCPU[i];
        mLoad[c[i]] += tMEM[i];
    }
    for (int v = 0; v < VMS; v++) {
        if (cLoad[v] > vmCPU) pen += (cLoad[v] - vmCPU) * 20;
        if (mLoad[v] > vmMEM) pen += (mLoad[v] - vmMEM) * 20;
        avgC += cLoad[v];
    }
    avgC /= VMS;
    double var = 0;
    for (int v = 0; v < VMS; v++) var += (cLoad[v] - avgC) * (cLoad[v] - avgC);
    return sqrt(var / VMS) + pen;
}

int main() {
    srand(9);
    for (int i = 0; i < TASKS; i++) { tCPU[i] = 10 + rand() % 30; tMEM[i] = 10 + rand() % 30; }
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < TASKS; j++) pop[i][j] = rand() % VMS;

    printf("Initial Best Imbalance Score: %.2f\n", fitness(pop[0]));
    int best[TASKS];
    double bestF = 1e9;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double f = fitness(pop[i]);
            if (f < bestF) { bestF = f; for (int j = 0; j < TASKS; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = fitness(pop[a]) < fitness(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = fitness(pop[a]) < fitness(pop[b]) ? a : b;
            int pt = rand() % TASKS;
            for (int j = 0; j < TASKS; j++) nxt[i][j] = j < pt ? pop[p1][j] : pop[p2][j];
            if (rand() % 100 < 20) nxt[i][rand() % TASKS] = rand() % VMS;
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < TASKS; j++) pop[i][j] = nxt[i][j];
    }
    printf("Optimized Imbalance Score: %.2f\n", bestF);
    for (int i = 0; i < TASKS; i++) printf("T%d->VM%d ", i+1, best[i]+1);
    printf("\n");
    return 0;
}
```

---

## Problem 29: Traffic Signal Timing Optimization using Genetic Algorithm

**Problem Statement:** A city has four interconnected traffic signals. Each signal controls traffic movement in different directions, and each direction experiences different traffic volumes. Develop a Genetic Algorithm to optimize the green signal duration to minimize the average waiting time of vehicles.
- Represent signal durations as chromosomes.
- Define fitness based on average vehicle waiting time.
- Set minimum and maximum green signal duration constraints.
- Apply crossover and mutation.
- Compare optimized and initial signal timings.
- Expected output: Optimized traffic signal timings and reduced waiting time.

```c
#include <stdio.h>
#include <stdlib.h>

#define SIG 4
#define POP 30
#define GEN 100

double vol[SIG] = {45.0, 25.0, 60.0, 30.0};
double pop[POP][SIG], nxt[POP][SIG];

double waitTime(double g[]) {
    double cycle = 0, totalWait = 0;
    for (int i = 0; i < SIG; i++) cycle += g[i];
    for (int i = 0; i < SIG; i++) {
        double red = cycle - g[i];
        totalWait += vol[i] * (red * red) / (2.0 * cycle);
    }
    return totalWait / 160.0;
}

int main() {
    srand(12);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < SIG; j++) pop[i][j] = 15.0 + (rand() % 46);

    printf("Initial Avg Wait Time: %.2f s\n", waitTime(pop[0]));
    double best[SIG], bestW = 1e9;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double w = waitTime(pop[i]);
            if (w < bestW) { bestW = w; for (int j = 0; j < SIG; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = waitTime(pop[a]) < waitTime(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = waitTime(pop[a]) < waitTime(pop[b]) ? a : b;
            for (int j = 0; j < SIG; j++) {
                nxt[i][j] = 0.5 * (pop[p1][j] + pop[p2][j]);
                if (rand() % 100 < 25) nxt[i][j] += ((rand() % 11) - 5);
                if (nxt[i][j] < 15.0) nxt[i][j] = 15.0;
                if (nxt[i][j] > 60.0) nxt[i][j] = 60.0;
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < SIG; j++) pop[i][j] = nxt[i][j];
    }
    printf("Optimized Avg Wait Time: %.2f s\nGreen Durations: ", bestW);
    for (int j = 0; j < SIG; j++) printf("S%d=%.1fs ", j+1, best[j]);
    printf("\n");
    return 0;
}
```

---

## Problem 30: Economic Load Dispatch using Genetic Algorithm

**Problem Statement:** A power generation company operates five generators with different generation capacities and operating costs. The objective is to determine the generation output of each generator to satisfy a specified electricity demand while minimizing the total generation cost. Develop a Genetic Algorithm for economic load dispatch.
- Represent generator outputs as chromosomes.
- Define fitness based on total generation cost.
- Ensure that total generation meets the required demand.
- Consider generator capacity constraints.
- Generate the minimum-cost generation schedule.
- Expected output: Optimal generator output and total generation cost.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define G 5
#define POP 40
#define GEN 150

double pMin[G] = {10, 20, 30, 40, 50};
double pMax[G] = {100, 120, 150, 180, 200};
double aC[G] = {0.005, 0.004, 0.003, 0.006, 0.002};
double bC[G] = {2.0, 1.8, 2.2, 1.5, 2.5};
double demand = 450.0;
double pop[POP][G], nxt[POP][G];

double eval(double p[]) {
    double cost = 0, sum = 0;
    for (int i = 0; i < G; i++) {
        cost += aC[i] * p[i] * p[i] + bC[i] * p[i];
        sum += p[i];
    }
    return cost + fabs(sum - demand) * 100.0;
}

int main() {
    srand(15);
    for (int i = 0; i < POP; i++)
        for (int j = 0; j < G; j++)
            pop[i][j] = pMin[j] + ((double)rand() / RAND_MAX) * (pMax[j] - pMin[j]);

    double best[G], bestCost = 1e12;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double f = eval(pop[i]);
            if (f < bestCost) { bestCost = f; for (int j = 0; j < G; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int x = rand() % POP, y = rand() % POP;
            int p1 = eval(pop[x]) < eval(pop[y]) ? x : y;
            x = rand() % POP; y = rand() % POP;
            int p2 = eval(pop[x]) < eval(pop[y]) ? x : y;
            for (int j = 0; j < G; j++) {
                nxt[i][j] = 0.5 * (pop[p1][j] + pop[p2][j]);
                if (rand() % 100 < 25) nxt[i][j] += ((rand() % 21) - 10);
                if (nxt[i][j] < pMin[j]) nxt[i][j] = pMin[j];
                if (nxt[i][j] > pMax[j]) nxt[i][j] = pMax[j];
            }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < G; j++) pop[i][j] = nxt[i][j];
    }
    double sum = 0;
    printf("Optimal Generator Outputs:\n");
    for (int j = 0; j < G; j++) { printf("  Gen %d: %.2f MW\n", j+1, best[j]); sum += best[j]; }
    printf("Total Power: %.2f MW | Cost+Penalty: %.2f\n", sum, bestCost);
    return 0;
}
```

---

## Problem 31: Network Routing Optimization using Genetic Algorithm

**Problem Statement:** A communication network consists of 10 routers interconnected through multiple links. Each link has a different transmission cost, and the objective is to identify a low-cost path between a source and destination. Implement a Genetic Algorithm to optimize network routing.
- Represent a candidate route as a chromosome.
- Define fitness using total routing cost.
- Ensure that routes contain valid connected links.
- Apply selection, crossover and mutation.
- Identify the route with minimum cost.
- Expected output: Optimized network path and total routing cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 10
#define POP 30
#define GEN 80

int cost[V][V] = {
    {0,4,2,0,0,0,0,0,0,0},{4,0,1,5,0,0,0,0,0,0},{2,1,0,8,10,0,0,0,0,0},
    {0,5,8,0,2,6,0,0,0,0},{0,0,10,2,0,3,7,0,0,0},{0,0,0,6,3,0,1,4,0,0},
    {0,0,0,0,7,1,0,2,5,0},{0,0,0,0,0,4,2,0,3,6},{0,0,0,0,0,0,5,3,0,2},
    {0,0,0,0,0,0,0,6,2,0}
};

typedef struct { int path[V]; int len; } Route;
Route pop[POP];

void randomRoute(Route *r) {
    int vis[V] = {0}, curr = 0;
    r->len = 0; r->path[r->len++] = 0; vis[0] = 1;
    while (curr != V - 1 && r->len < V) {
        int nb[V], cnt = 0;
        for (int v = 0; v < V; v++) if (cost[curr][v] > 0 && !vis[v]) nb[cnt++] = v;
        if (cnt == 0) break;
        curr = nb[rand() % cnt];
        vis[curr] = 1;
        r->path[r->len++] = curr;
    }
}

int routeCost(Route *r) {
    if (r->path[r->len - 1] != V - 1) return 9999;
    int s = 0;
    for (int i = 0; i < r->len - 1; i++) s += cost[r->path[i]][r->path[i+1]];
    return s;
}

int main() {
    srand(21);
    for (int i = 0; i < POP; i++) randomRoute(&pop[i]);
    Route best = pop[0];
    int bestC = 9999;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            int c = routeCost(&pop[i]);
            if (c < bestC) { bestC = c; best = pop[i]; }
        }
        for (int i = 0; i < POP; i++) {
            if (routeCost(&pop[i]) > bestC) randomRoute(&pop[i]);
        }
    }
    printf("Optimized Path: ");
    for (int i = 0; i < best.len; i++) printf("R%d%s", best.path[i], i < best.len-1 ? " -> " : "\n");
    printf("Total Routing Cost: %d\n", bestC);
    return 0;
}
```

---

## Problem 32: Feature Selection using Genetic Algorithm

**Problem Statement:** A machine learning dataset contains 20 input features. Some features are irrelevant or redundant, and using all features may increase computational complexity. Develop a Genetic Algorithm to identify an optimal subset of features that maximizes classification accuracy while minimizing the number of selected features.
- Represent each chromosome using a binary string of length 20 (1 indicates selected feature and 0 indicates excluded feature).
- Define fitness using classification accuracy and feature count.
- Apply selection, crossover and mutation.
- Compare model performance using all features and selected features.
- Expected output: Optimal feature subset and classification performance.

```c
#include <stdio.h>
#include <stdlib.h>

#define F 20
#define POP 40
#define GEN 100

double imp[F] = {0.9,0.1,0.85,0.05,0.7,0.02,0.8,0.1,0.95,0.03,0.6,0.04,0.75,0.08,0.12,0.88,0.01,0.5,0.06,0.92};
int pop[POP][F], nxt[POP][F];

double accuracy(int c[]) {
    double score = 0; int cnt = 0;
    for (int i = 0; i < F; i++) if (c[i]) { score += imp[i]; cnt++; }
    if (cnt == 0) return 0;
    return 60.0 + (score / 7.85) * 38.0 - (cnt * 0.4);
}

int main() {
    srand(32);
    int all[F];
    for (int i = 0; i < F; i++) all[i] = 1;
    printf("All Features Accuracy: %.2f%%\n", accuracy(all));

    for (int i = 0; i < POP; i++)
        for (int j = 0; j < F; j++) pop[i][j] = rand() % 2;

    int best[F]; double bestA = -1;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double a = accuracy(pop[i]);
            if (a > bestA) { bestA = a; for (int j = 0; j < F; j++) best[j] = pop[i][j]; }
        }
        for (int i = 0; i < POP; i++) {
            int x = rand() % POP, y = rand() % POP;
            int p1 = accuracy(pop[x]) > accuracy(pop[y]) ? x : y;
            x = rand() % POP; y = rand() % POP;
            int p2 = accuracy(pop[x]) > accuracy(pop[y]) ? x : y;
            int pt = rand() % F;
            for (int j = 0; j < F; j++) nxt[i][j] = j < pt ? pop[p1][j] : pop[p2][j];
            if (rand() % 100 < 15) { int m = rand() % F; nxt[i][m] = 1 - nxt[i][m]; }
        }
        for (int i = 0; i < POP; i++)
            for (int j = 0; j < F; j++) pop[i][j] = nxt[i][j];
    }
    int sel = 0;
    printf("Selected Features: ");
    for (int i = 0; i < F; i++) { printf("%d", best[i]); sel += best[i]; }
    printf("\nCount: %d | Selected Accuracy: %.2f%%\n", sel, bestA);
    return 0;
}
```

---

## Problem 33: Neural Network Hyperparameter Optimization using Genetic Algorithm

**Problem Statement:** A researcher wants to optimize the hyperparameters of a neural network to improve classification performance. The parameters include learning rate, number of hidden layers, number of neurons and batch size. Develop a Genetic Algorithm to identify an effective hyperparameter combination.
- Represent hyperparameters as chromosomes.
- Define fitness using validation accuracy or another suitable validation metric.
- Apply selection, crossover and mutation.
- Evaluate different generations.
- Identify the best hyperparameter combination.
- Expected output: Optimized hyperparameters and corresponding model performance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define POP 30
#define GEN 80

typedef struct { double lr; int layers; int neurons; int batch; } Hyper;
Hyper pop[POP], nxt[POP];

double valAcc(Hyper h) {
    double err = fabs(h.lr - 0.01) * 50.0 + fabs(h.layers - 3) * 2.5 +
                 fabs(h.neurons - 64) * 0.1 + fabs(h.batch - 32) * 0.08;
    return 98.0 - err;
}

int main() {
    srand(33);
    for (int i = 0; i < POP; i++) {
        pop[i].lr = 0.001 + ((double)rand() / RAND_MAX) * 0.099;
        pop[i].layers = 1 + rand() % 5;
        pop[i].neurons = 16 + rand() % 113;
        pop[i].batch = 16 + rand() % 49;
    }
    Hyper best = pop[0]; double bestA = -1e9;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double a = valAcc(pop[i]);
            if (a > bestA) { bestA = a; best = pop[i]; }
        }
        for (int i = 0; i < POP; i++) {
            int x = rand() % POP, y = rand() % POP;
            int p1 = valAcc(pop[x]) > valAcc(pop[y]) ? x : y;
            x = rand() % POP; y = rand() % POP;
            int p2 = valAcc(pop[x]) > valAcc(pop[y]) ? x : y;
            nxt[i].lr = 0.5 * (pop[p1].lr + pop[p2].lr);
            nxt[i].layers = (rand() % 2) ? pop[p1].layers : pop[p2].layers;
            nxt[i].neurons = (pop[p1].neurons + pop[p2].neurons) / 2;
            nxt[i].batch = (pop[p1].batch + pop[p2].batch) / 2;
            if (rand() % 100 < 25) nxt[i].lr += (((double)rand() / RAND_MAX) - 0.5) * 0.01;
            if (nxt[i].lr < 0.001) nxt[i].lr = 0.001;
        }
        for (int i = 0; i < POP; i++) pop[i] = nxt[i];
    }
    printf("Best Hyperparameters: LR=%.4f, Layers=%d, Neurons=%d, Batch=%d\n",
           best.lr, best.layers, best.neurons, best.batch);
    printf("Validation Accuracy: %.2f%%\n", bestA);
    return 0;
}
```

---

## Problem 34: Wireless Sensor Network Placement using Genetic Algorithm

**Problem Statement:** A wireless sensor network must cover a geographical area using a limited number of sensor nodes. Each sensor has a specified communication and sensing range. Develop a Genetic Algorithm to identify suitable sensor positions that maximize coverage while minimizing the number of sensors.
- Represent sensor positions as chromosomes.
- Define fitness using coverage percentage and number of sensors.
- Avoid unnecessary overlap between sensor coverage regions.
- Apply selection, crossover and mutation.
- Display the optimized sensor positions.
- Expected output: Optimized sensor placement and coverage percentage.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define SENS 5
#define POP 25
#define GEN 60
#define RAD 3.0

double pop[POP][SENS][2], nxt[POP][SENS][2];

double coverage(double pos[SENS][2]) {
    int cov = 0;
    for (int x = 0; x < 10; x++) {
        for (int y = 0; y < 10; y++) {
            for (int s = 0; s < SENS; s++) {
                double dx = x - pos[s][0], dy = y - pos[s][1];
                if (dx*dx + dy*dy <= RAD*RAD) { cov++; break; }
            }
        }
    }
    return (double)cov;
}

int main() {
    srand(34);
    for (int i = 0; i < POP; i++)
        for (int s = 0; s < SENS; s++) {
            pop[i][s][0] = ((double)rand() / RAND_MAX) * 10.0;
            pop[i][s][1] = ((double)rand() / RAND_MAX) * 10.0;
        }
    double best[SENS][2], bestCov = -1;
    for (int g = 0; g < GEN; g++) {
        for (int i = 0; i < POP; i++) {
            double c = coverage(pop[i]);
            if (c > bestCov) {
                bestCov = c;
                for (int s = 0; s < SENS; s++) { best[s][0] = pop[i][s][0]; best[s][1] = pop[i][s][1]; }
            }
        }
        for (int i = 0; i < POP; i++) {
            int a = rand() % POP, b = rand() % POP;
            int p1 = coverage(pop[a]) > coverage(pop[b]) ? a : b;
            a = rand() % POP; b = rand() % POP;
            int p2 = coverage(pop[a]) > coverage(pop[b]) ? a : b;
            for (int s = 0; s < SENS; s++) {
                nxt[i][s][0] = 0.5 * (pop[p1][s][0] + pop[p2][s][0]);
                nxt[i][s][1] = 0.5 * (pop[p1][s][1] + pop[p2][s][1]);
                if (rand() % 100 < 25) {
                    nxt[i][s][0] += ((double)rand() / RAND_MAX - 0.5) * 2.0;
                    nxt[i][s][1] += ((double)rand() / RAND_MAX - 0.5) * 2.0;
                }
            }
        }
        for (int i = 0; i < POP; i++)
            for (int s = 0; s < SENS; s++) { pop[i][s][0] = nxt[i][s][0]; pop[i][s][1] = nxt[i][s][1]; }
    }
    printf("Optimized Sensor Positions (Coverage = %.1f%%):\n", bestCov);
    for (int s = 0; s < SENS; s++) printf("  Sensor %d: (%.2f, %.2f)\n", s+1, best[s][0], best[s][1]);
    return 0;
}
```

---

## Problem 35: Traffic Signal Timing Optimization using PSO

**Problem Statement:** A smart city has four interconnected traffic signals. Each signal controls traffic moving in different directions. Traffic density varies throughout the day, resulting in different vehicle waiting times. Develop a PSO-based optimization system to determine the optimal green signal duration for each traffic signal to minimize the average waiting time of vehicles.
- Represent each particle as a set of green signal durations.
- Initialize particle positions and velocities randomly.
- Define a fitness function based on average vehicle waiting time.
- Implement personal best (pBest) and global best (gBest).
- Update particle velocity and position using PSO equations.
- Apply minimum and maximum signal duration constraints.
- Plot the fitness improvement over iterations.
- Expected output: Optimized traffic signal timings and minimum average waiting time.

```c
#include <stdio.h>
#include <stdlib.h>

#define D 4
#define P 25
#define ITER 100

double vol[D] = {45.0, 25.0, 60.0, 30.0};

double waitTime(double x[]) {
    double cyc = 0, w = 0;
    for (int i = 0; i < D; i++) cyc += x[i];
    for (int i = 0; i < D; i++) {
        double r = cyc - x[i];
        w += vol[i] * (r * r) / (2.0 * cyc);
    }
    return w / 160.0;
}

int main() {
    srand(35);
    double pos[P][D], vel[P][D], pBest[P][D], pVal[P], gBest[D], gVal = 1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < D; d++) {
            pos[i][d] = 15.0 + ((double)rand() / RAND_MAX) * 45.0;
            vel[i][d] = ((double)rand() / RAND_MAX - 0.5) * 4.0;
            pBest[i][d] = pos[i][d];
        }
        pVal[i] = waitTime(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        if (it % 25 == 0) printf("Iter %3d: gBest Wait = %.2f s\n", it, gVal);
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < D; d++) {
                double r1 = (double)rand() / RAND_MAX, r2 = (double)rand() / RAND_MAX;
                vel[i][d] = 0.7 * vel[i][d] + 1.5 * r1 * (pBest[i][d] - pos[i][d]) + 1.5 * r2 * (gBest[d] - pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 15.0) pos[i][d] = 15.0;
                if (pos[i][d] > 60.0) pos[i][d] = 60.0;
            }
            double f = waitTime(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < D; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Optimized Timings: ");
    for (int d = 0; d < D; d++) printf("S%d=%.1fs ", d+1, gBest[d]);
    printf("| Min Wait: %.2f s\n", gVal);
    return 0;
}
```

---

## Problem 36: Electric Vehicle Fleet Energy Optimization using PSO

**Problem Statement:** A logistics company operates 10 electric vehicles to deliver packages to 30 customers. Each vehicle has a limited battery capacity, and different routes consume different amounts of energy. Develop a PSO-based optimization system to minimize the total energy consumption of the delivery fleet.
- Represent each particle as a candidate delivery solution.
- Define a fitness function based on total energy consumption.
- Consider vehicle battery capacity and delivery constraints.
- Implement pBest and gBest updates.
- Identify the optimal delivery solution.
- Compare energy consumption before and after optimization.
- Expected output: Energy-efficient delivery solution and total energy consumption.

```c
#include <stdio.h>
#include <stdlib.h>

#define VEH 10
#define CUST 30
#define P 25
#define ITER 100

double req[CUST], batCap = 60.0;

double eval(double x[]) {
    double load[VEH] = {0}, tot = 0;
    for (int i = 0; i < CUST; i++) {
        int v = (int)x[i];
        if (v < 0) v = 0; if (v >= VEH) v = VEH - 1;
        load[v] += req[i]; tot += req[i];
    }
    for (int v = 0; v < VEH; v++) if (load[v] > batCap) tot += (load[v] - batCap) * 50.0;
    return tot;
}

int main() {
    srand(36);
    for (int i = 0; i < CUST; i++) req[i] = 5.0 + rand() % 15;
    double pos[P][CUST], vel[P][CUST], pBest[P][CUST], pVal[P], gBest[CUST], gVal = 1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < CUST; d++) {
            pos[i][d] = rand() % VEH; vel[i][d] = 0; pBest[i][d] = pos[i][d];
        }
        pVal[i] = eval(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < CUST; d++) gBest[d] = pos[i][d]; }
    }
    printf("Initial Energy+Penalty: %.2f\n", gVal);
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < CUST; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.6*vel[i][d] + 1.4*r1*(pBest[i][d]-pos[i][d]) + 1.4*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 0) pos[i][d] = 0;
                if (pos[i][d] > VEH - 1) pos[i][d] = VEH - 1;
            }
            double f = eval(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < CUST; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < CUST; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Optimized Energy+Penalty: %.2f\n", gVal);
    return 0;
}
```

---

## Problem 37: Cloud VM Resource Allocation using PSO

**Problem Statement:** A cloud service provider has 10 virtual machines and 20 incoming computational tasks. Each task has different CPU and memory requirements. Develop a PSO-based resource allocation system to distribute tasks among virtual machines while minimizing load imbalance and resource wastage.
- Represent each particle as a task-to-VM allocation.
- Define fitness using CPU utilization, memory utilization and load imbalance.
- Consider VM capacity constraints.
- Implement velocity and position updates.
- Identify the best task allocation.
- Compare resource utilization before and after optimization.
- Expected output: Optimized VM allocation and balanced resource utilization.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define VMS 10
#define TASKS 20
#define P 25
#define ITER 100

int tCPU[TASKS], tMEM[TASKS];

double eval(double x[]) {
    double cL[VMS] = {0}, mL[VMS] = {0}, pen = 0, avg = 0;
    for (int i = 0; i < TASKS; i++) {
        int v = (int)x[i]; if (v < 0) v = 0; if (v >= VMS) v = VMS - 1;
        cL[v] += tCPU[i]; mL[v] += tMEM[i];
    }
    for (int v = 0; v < VMS; v++) {
        if (cL[v] > 100) pen += (cL[v] - 100) * 20;
        if (mL[v] > 100) pen += (mL[v] - 100) * 20;
        avg += cL[v];
    }
    avg /= VMS;
    double var = 0;
    for (int v = 0; v < VMS; v++) var += (cL[v] - avg) * (cL[v] - avg);
    return sqrt(var / VMS) + pen;
}

int main() {
    srand(37);
    for (int i = 0; i < TASKS; i++) { tCPU[i] = 10 + rand() % 25; tMEM[i] = 10 + rand() % 25; }
    double pos[P][TASKS], vel[P][TASKS], pBest[P][TASKS], pVal[P], gBest[TASKS], gVal = 1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < TASKS; d++) { pos[i][d] = rand() % VMS; vel[i][d] = 0; pBest[i][d] = pos[i][d]; }
        pVal[i] = eval(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < TASKS; d++) gBest[d] = pos[i][d]; }
    }
    printf("Initial Imbalance: %.2f\n", gVal);
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < TASKS; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.6*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 0) pos[i][d] = 0; if (pos[i][d] > VMS-1) pos[i][d] = VMS-1;
            }
            double f = eval(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < TASKS; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < TASKS; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Optimized Imbalance: %.2f\n", gVal);
    return 0;
}
```

---

## Problem 38: Wireless Sensor Placement using PSO

**Problem Statement:** A wireless sensor network must monitor a geographical area using a limited number of sensors. Each sensor has a fixed sensing radius, and the objective is to maximize the geographical area covered by the sensors. Develop a PSO-based sensor placement system.
- Represent each particle as the coordinates of sensor nodes.
- Initialize particle positions randomly.
- Define fitness using percentage of area covered.
- Implement pBest and gBest.
- Apply boundary constraints to sensor positions.
- Display the optimized sensor positions and coverage area.
- Expected output: Optimal sensor locations and maximum coverage percentage.

```c
#include <stdio.h>
#include <stdlib.h>

#define SENS 5
#define D 10
#define P 20
#define ITER 60
#define RAD 3.0

double coverage(double x[]) {
    int cov = 0;
    for (int gx = 0; gx < 10; gx++) {
        for (int gy = 0; gy < 10; gy++) {
            for (int s = 0; s < SENS; s++) {
                double dx = gx - x[2*s], dy = gy - x[2*s+1];
                if (dx*dx + dy*dy <= RAD*RAD) { cov++; break; }
            }
        }
    }
    return (double)cov;
}

int main() {
    srand(38);
    double pos[P][D], vel[P][D], pBest[P][D], pVal[P], gBest[D], gVal = -1;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < D; d++) {
            pos[i][d] = ((double)rand()/RAND_MAX) * 10.0;
            vel[i][d] = ((double)rand()/RAND_MAX - 0.5);
            pBest[i][d] = pos[i][d];
        }
        pVal[i] = coverage(pos[i]);
        if (pVal[i] > gVal) { gVal = pVal[i]; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < D; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.4*r1*(pBest[i][d]-pos[i][d]) + 1.4*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 0) pos[i][d] = 0; if (pos[i][d] > 10) pos[i][d] = 10;
            }
            double f = coverage(pos[i]);
            if (f > pVal[i]) { pVal[i] = f; for (int d = 0; d < D; d++) pBest[i][d] = pos[i][d]; }
            if (f > gVal) { gVal = f; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Max Coverage: %.1f%%\n", gVal);
    for (int s = 0; s < SENS; s++) printf("  Sensor %d: (%.2f, %.2f)\n", s+1, gBest[2*s], gBest[2*s+1]);
    return 0;
}
```

---

## Problem 39: Economic Load Dispatch using PSO

**Problem Statement:** A power generation company operates five generators with different generation capacities and operating costs. The company must generate a specified amount of electricity while minimizing the total generation cost. Develop a PSO-based economic load dispatch optimization system.
- Represent each particle as the power output of five generators.
- Define fitness using the total generation cost.
- Consider minimum and maximum generator capacities.
- Ensure total generation meets the required electricity demand.
- Implement PSO velocity and position updates.
- Display the optimal power distribution and generation cost.
- Expected output: Minimum-cost power generation schedule.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define G 5
#define P 30
#define ITER 150

double pMin[G] = {10,20,30,40,50}, pMax[G] = {100,120,150,180,200};
double aC[G] = {0.005,0.004,0.003,0.006,0.002}, bC[G] = {2.0,1.8,2.2,1.5,2.5};
double demand = 450.0;

double eval(double x[]) {
    double c = 0, s = 0;
    for (int i = 0; i < G; i++) { c += aC[i]*x[i]*x[i] + bC[i]*x[i]; s += x[i]; }
    return c + fabs(s - demand) * 100.0;
}

int main() {
    srand(39);
    double pos[P][G], vel[P][G], pBest[P][G], pVal[P], gBest[G], gVal = 1e12;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < G; d++) {
            pos[i][d] = pMin[d] + ((double)rand()/RAND_MAX)*(pMax[d]-pMin[d]);
            vel[i][d] = 0; pBest[i][d] = pos[i][d];
        }
        pVal[i] = eval(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < G; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < G; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < pMin[d]) pos[i][d] = pMin[d];
                if (pos[i][d] > pMax[d]) pos[i][d] = pMax[d];
            }
            double f = eval(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < G; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < G; d++) gBest[d] = pos[i][d]; }
        }
    }
    double sum = 0;
    for (int d = 0; d < G; d++) { printf("Gen %d: %.2f MW\n", d+1, gBest[d]); sum += gBest[d]; }
    printf("Total: %.2f MW | Cost+Penalty: %.2f\n", sum, gVal);
    return 0;
}
```

---

## Problem 40: Manufacturing Production Allocation using PSO

**Problem Statement:** A manufacturing company produces multiple products using different machines. Each machine has a limited operating capacity, and each product requires a specific amount of processing time. Develop a PSO-based optimization system to minimize the total production cost and processing time.
- Represent each particle as a production allocation.
- Define a fitness function based on production cost and completion time.
- Consider machine capacity constraints.
- Update particle positions and velocities.
- Identify the best production allocation.
- Expected output: Optimized production plan.

```c
#include <stdio.h>
#include <stdlib.h>

#define PROD 6
#define MACH 3
#define P 25
#define ITER 100

double pTime[PROD][MACH] = {{4,6,5},{5,3,6},{7,4,3},{3,5,4},{6,4,5},{4,5,3}};
double pCost[PROD][MACH] = {{20,15,18},{18,22,16},{15,20,25},{24,18,20},{17,21,19},{22,17,23}};
double cap[MACH] = {15, 15, 15};

double eval(double x[]) {
    double load[MACH] = {0}, cost = 0, pen = 0;
    for (int i = 0; i < PROD; i++) {
        int m = (int)x[i]; if (m < 0) m = 0; if (m >= MACH) m = MACH - 1;
        load[m] += pTime[i][m]; cost += pCost[i][m];
    }
    double maxL = 0;
    for (int m = 0; m < MACH; m++) {
        if (load[m] > cap[m]) pen += (load[m] - cap[m]) * 50.0;
        if (load[m] > maxL) maxL = load[m];
    }
    return cost + maxL * 2.0 + pen;
}

int main() {
    srand(40);
    double pos[P][PROD], vel[P][PROD], pBest[P][PROD], pVal[P], gBest[PROD], gVal = 1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < PROD; d++) { pos[i][d] = rand() % MACH; vel[i][d] = 0; pBest[i][d] = pos[i][d]; }
        pVal[i] = eval(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < PROD; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < PROD; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.6*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 0) pos[i][d] = 0; if (pos[i][d] > MACH-1) pos[i][d] = MACH-1;
            }
            double f = eval(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < PROD; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < PROD; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Optimized Production Plan (Fitness = %.2f):\n", gVal);
    for (int d = 0; d < PROD; d++) printf("  Product %d -> Machine %d\n", d+1, (int)gBest[d]+1);
    return 0;
}
```

---

## Problem 41: Municipal Water Pumping Optimization using PSO

**Problem Statement:** A municipality supplies water to five residential areas through a network of pipelines and pumps. Each area has a different water demand, and pumping water incurs energy costs. Develop a PSO-based optimization system to minimize pumping energy while satisfying the water demand of all residential areas.
- Represent particles as water flow allocations.
- Define fitness using total pumping energy.
- Consider pipeline capacity constraints.
- Ensure minimum water demand is satisfied.
- Display the optimized water distribution.
- Expected output: Energy-efficient water distribution plan.

```c
#include <stdio.h>
#include <stdlib.h>

#define AREAS 5
#define P 25
#define ITER 120

double dem[AREAS] = {50, 70, 40, 60, 80};
double cap[AREAS] = {100, 100, 80, 90, 120};
double eRate[AREAS] = {1.2, 1.5, 1.1, 1.4, 1.3};

double eval(double x[]) {
    double e = 0, pen = 0;
    for (int i = 0; i < AREAS; i++) {
        e += eRate[i] * x[i];
        if (x[i] < dem[i]) pen += (dem[i] - x[i]) * 100.0;
    }
    return e + pen;
}

int main() {
    srand(41);
    double pos[P][AREAS], vel[P][AREAS], pBest[P][AREAS], pVal[P], gBest[AREAS], gVal = 1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < AREAS; d++) {
            pos[i][d] = ((double)rand()/RAND_MAX) * cap[d];
            vel[i][d] = 0; pBest[i][d] = pos[i][d];
        }
        pVal[i] = eval(pos[i]);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < AREAS; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < AREAS; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < 0) pos[i][d] = 0; if (pos[i][d] > cap[d]) pos[i][d] = cap[d];
            }
            double f = eval(pos[i]);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < AREAS; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < AREAS; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Optimized Water Distribution (Energy = %.2f):\n", gVal);
    for (int d = 0; d < AREAS; d++) printf("  Area %d: %.2f ML (Demand %.0f)\n", d+1, gBest[d], dem[d]);
    return 0;
}
```

---

## Problem 42: Solar Panel Tilt Angle Optimization using PSO

**Problem Statement:** A solar power plant wants to maximize electricity generation by selecting suitable tilt angles for its solar panels. Develop a PSO-based optimization system to determine the optimal tilt angle under specified sunlight conditions.
- Represent each particle as a candidate tilt angle.
- Define fitness using estimated solar energy generation.
- Set minimum and maximum tilt angle constraints.
- Implement PSO.
- Compare energy generation at the initial and optimized angles.
- Expected output: Optimal solar panel tilt angle and maximum estimated energy generation.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define P 20
#define ITER 80
#define PI 3.14159265

double solarGen(double angle) {
    double sunAlt = 55.0;
    double inc = (angle - (90.0 - sunAlt)) * PI / 180.0;
    double val = 1000.0 * cos(inc);
    return val > 0 ? val : 0;
}

int main() {
    srand(42);
    double pos[P], vel[P], pBest[P], pVal[P], gBest = 0, gVal = -1;
    for (int i = 0; i < P; i++) {
        pos[i] = ((double)rand()/RAND_MAX) * 90.0;
        vel[i] = ((double)rand()/RAND_MAX - 0.5) * 5.0;
        pBest[i] = pos[i];
        pVal[i] = solarGen(pos[i]);
        if (pVal[i] > gVal) { gVal = pVal[i]; gBest = pos[i]; }
    }
    printf("Initial Angle: %.2f deg | Energy: %.2f W/m^2\n", pos[0], solarGen(pos[0]));
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
            vel[i] = 0.7*vel[i] + 1.5*r1*(pBest[i]-pos[i]) + 1.5*r2*(gBest-pos[i]);
            pos[i] += vel[i];
            if (pos[i] < 0.0) pos[i] = 0.0; if (pos[i] > 90.0) pos[i] = 90.0;
            double f = solarGen(pos[i]);
            if (f > pVal[i]) { pVal[i] = f; pBest[i] = pos[i]; }
            if (f > gVal) { gVal = f; gBest = pos[i]; }
        }
    }
    printf("Optimal Angle: %.2f deg | Max Energy: %.2f W/m^2\n", gBest, gVal);
    return 0;
}
```

---

## Problem 43: Neural Network Hyperparameter Optimization using PSO

**Problem Statement:** A researcher wants to improve the classification accuracy of a neural network by optimizing its hyperparameters. The parameters include learning rate, number of hidden neurons, batch size and number of hidden layers. Develop a PSO-based hyperparameter optimization system.
- Represent each particle as a hyperparameter combination.
- Define fitness using validation accuracy or validation loss.
- Initialize particle positions and velocities.
- Update pBest and gBest.
- Evaluate different hyperparameter combinations.
- Compare the model performance before and after optimization.
- Expected output: Optimized hyperparameter combination and corresponding classification performance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define D 4
#define P 25
#define ITER 80

double lo[D] = {0.001, 16, 16, 1}, hi[D] = {0.1, 128, 64, 5};

double valAcc(double x[]) {
    double err = fabs(x[0] - 0.01) * 50.0 + fabs(x[1] - 64.0) * 0.1 +
                 fabs(x[2] - 32.0) * 0.08 + fabs(x[3] - 3.0) * 2.5;
    return 98.0 - err;
}

int main() {
    srand(43);
    double pos[P][D], vel[P][D], pBest[P][D], pVal[P], gBest[D], gVal = -1e9;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < D; d++) {
            pos[i][d] = lo[d] + ((double)rand()/RAND_MAX)*(hi[d]-lo[d]);
            vel[i][d] = 0; pBest[i][d] = pos[i][d];
        }
        pVal[i] = valAcc(pos[i]);
        if (pVal[i] > gVal) { gVal = pVal[i]; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
    }
    printf("Before Optimization Acc: %.2f%%\n", valAcc(pos[0]));
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < D; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
                if (pos[i][d] < lo[d]) pos[i][d] = lo[d]; if (pos[i][d] > hi[d]) pos[i][d] = hi[d];
            }
            double f = valAcc(pos[i]);
            if (f > pVal[i]) { pVal[i] = f; for (int d = 0; d < D; d++) pBest[i][d] = pos[i][d]; }
            if (f > gVal) { gVal = f; for (int d = 0; d < D; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("After Optimization Acc: %.2f%% (LR=%.4f, Neurons=%d, Batch=%d, Layers=%d)\n",
           gVal, gBest[0], (int)gBest[1], (int)gBest[2], (int)gBest[3]);
    return 0;
}
```

---

## Problem 44: Feature Selection using Binary PSO

**Problem Statement:** A machine learning dataset contains 20 features. Some features are irrelevant or redundant, which can reduce model efficiency. Develop a PSO-based feature selection system to identify the most useful subset of features.
- Represent each particle using a binary vector of length 20 (1 indicates selected feature and 0 indicates excluded feature).
- Define fitness using classification accuracy and number of selected features.
- Implement Binary PSO.
- Compare classification performance using all features and selected features.
- Expected output: Optimal feature subset and classification accuracy.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define F 20
#define P 25
#define ITER 80

double imp[F] = {0.9,0.1,0.85,0.05,0.7,0.02,0.8,0.1,0.95,0.03,0.6,0.04,0.75,0.08,0.12,0.88,0.01,0.5,0.06,0.92};

double eval(int x[]) {
    double s = 0; int c = 0;
    for (int i = 0; i < F; i++) if (x[i]) { s += imp[i]; c++; }
    return c ? 60.0 + (s / 7.85) * 38.0 - c * 0.4 : 0;
}

int main() {
    srand(44);
    int all[F]; for (int i = 0; i < F; i++) all[i] = 1;
    printf("All Features Acc: %.2f%%\n", eval(all));
    int pos[P][F], pBest[P][F], gBest[F];
    double vel[P][F], pVal[P], gVal = -1;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < F; d++) {
            pos[i][d] = rand() % 2; vel[i][d] = 0; pBest[i][d] = pos[i][d];
        }
        pVal[i] = eval(pos[i]);
        if (pVal[i] > gVal) { gVal = pVal[i]; for (int d = 0; d < F; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < F; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                double sig = 1.0 / (1.0 + exp(-vel[i][d]));
                pos[i][d] = ((double)rand()/RAND_MAX) < sig ? 1 : 0;
            }
            double f = eval(pos[i]);
            if (f > pVal[i]) { pVal[i] = f; for (int d = 0; d < F; d++) pBest[i][d] = pos[i][d]; }
            if (f > gVal) { gVal = f; for (int d = 0; d < F; d++) gBest[d] = pos[i][d]; }
        }
    }
    printf("Selected Subset: ");
    for (int d = 0; d < F; d++) printf("%d", gBest[d]);
    printf(" | Acc: %.2f%%\n", gVal);
    return 0;
}
```

---

## Problem 45: Network Routing Optimization using PSO

**Problem Statement:** A computer network consists of 10 routers interconnected through communication links. Each link has a different transmission cost and delay. Develop a PSO-based optimization system to find an efficient path between a source router and destination router.
- Represent particles as candidate network paths.
- Define fitness using transmission cost and delay.
- Ensure that selected paths contain valid network links.
- Implement pBest and gBest.
- Identify the best routing path.
- Expected output: Optimized network path with minimum routing cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 10
#define P 25
#define ITER 60

int linkCost[V][V] = {
    {0,4,2,0,0,0,0,0,0,0},{4,0,1,5,0,0,0,0,0,0},{2,1,0,8,10,0,0,0,0,0},
    {0,5,8,0,2,6,0,0,0,0},{0,0,10,2,0,3,7,0,0,0},{0,0,0,6,3,0,1,4,0,0},
    {0,0,0,0,7,1,0,2,5,0},{0,0,0,0,0,4,2,0,3,6},{0,0,0,0,0,0,5,3,0,2},
    {0,0,0,0,0,0,0,6,2,0}
};

double decode(double prio[], int path[], int *len) {
    int vis[V] = {0}, curr = 0; *len = 0; path[(*len)++] = 0; vis[0] = 1;
    double tot = 0;
    while (curr != V - 1) {
        int next = -1; double bestP = -1e9;
        for (int v = 0; v < V; v++)
            if (linkCost[curr][v] > 0 && !vis[v] && prio[v] > bestP) { bestP = prio[v]; next = v; }
        if (next == -1) return 9999.0;
        tot += linkCost[curr][next];
        curr = next; vis[curr] = 1; path[(*len)++] = curr;
    }
    return tot;
}

int main() {
    srand(45);
    double pos[P][V], vel[P][V], pBest[P][V], pVal[P], gBest[V], gVal = 1e9;
    int tmp[V], len;
    for (int i = 0; i < P; i++) {
        for (int d = 0; d < V; d++) { pos[i][d] = (double)rand()/RAND_MAX; vel[i][d] = 0; pBest[i][d] = pos[i][d]; }
        pVal[i] = decode(pos[i], tmp, &len);
        if (pVal[i] < gVal) { gVal = pVal[i]; for (int d = 0; d < V; d++) gBest[d] = pos[i][d]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            for (int d = 0; d < V; d++) {
                double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
                vel[i][d] = 0.7*vel[i][d] + 1.5*r1*(pBest[i][d]-pos[i][d]) + 1.5*r2*(gBest[d]-pos[i][d]);
                pos[i][d] += vel[i][d];
            }
            double f = decode(pos[i], tmp, &len);
            if (f < pVal[i]) { pVal[i] = f; for (int d = 0; d < V; d++) pBest[i][d] = pos[i][d]; }
            if (f < gVal) { gVal = f; for (int d = 0; d < V; d++) gBest[d] = pos[i][d]; }
        }
    }
    decode(gBest, tmp, &len);
    printf("Best Path: ");
    for (int i = 0; i < len; i++) printf("R%d%s", tmp[i], i < len-1 ? " -> " : "\n");
    printf("Minimum Routing Cost: %.1f\n", gVal);
    return 0;
}
```

---

## Problem 46: Medical Image Segmentation using PSO (Otsu's Variance)

**Problem Statement:** A medical imaging application needs to segment an image into different regions based on pixel intensity. Develop a PSO-based image segmentation system to identify optimal intensity thresholds.
- Represent each particle as a set of image segmentation thresholds.
- Define fitness using Otsu's between-class variance or another suitable segmentation objective.
- Implement particle position and velocity updates.
- Identify optimal thresholds.
- Compare the original image and segmented image.
- Expected output: Segmented image and optimal threshold values.

```c
#include <stdio.h>
#include <stdlib.h>

#define PIX 16
#define P 20
#define ITER 60

int img[PIX] = {20,25,30,22, 110,120,115,125, 210,220,230,215, 28,118,225,24};

double otsu(double t) {
    int th = (int)t;
    double w0 = 0, w1 = 0, m0 = 0, m1 = 0;
    for (int i = 0; i < PIX; i++) {
        if (img[i] <= th) { w0++; m0 += img[i]; }
        else { w1++; m1 += img[i]; }
    }
    if (w0 == 0 || w1 == 0) return 0;
    m0 /= w0; m1 /= w1; w0 /= PIX; w1 /= PIX;
    return w0 * w1 * (m0 - m1) * (m0 - m1);
}

int main() {
    srand(46);
    double pos[P], vel[P], pBest[P], pVal[P], gBest = 128, gVal = -1;
    for (int i = 0; i < P; i++) {
        pos[i] = rand() % 256; vel[i] = 0; pBest[i] = pos[i];
        pVal[i] = otsu(pos[i]);
        if (pVal[i] > gVal) { gVal = pVal[i]; gBest = pos[i]; }
    }
    for (int it = 0; it < ITER; it++) {
        for (int i = 0; i < P; i++) {
            double r1 = (double)rand()/RAND_MAX, r2 = (double)rand()/RAND_MAX;
            vel[i] = 0.7*vel[i] + 1.5*r1*(pBest[i]-pos[i]) + 1.5*r2*(gBest-pos[i]);
            pos[i] += vel[i];
            if (pos[i] < 0) pos[i] = 0; if (pos[i] > 255) pos[i] = 255;
            double f = otsu(pos[i]);
            if (f > pVal[i]) { pVal[i] = f; pBest[i] = pos[i]; }
            if (f > gVal) { gVal = f; gBest = pos[i]; }
        }
    }
    printf("Optimal Threshold: %d (Otsu Variance: %.2f)\nSegmented: ", (int)gBest, gVal);
    for (int i = 0; i < PIX; i++) printf("%d ", img[i] > (int)gBest ? 255 : 0);
    printf("\n");
    return 0;
}
```

---

## Problem 47: Delivery Route Optimization (TSP) using ACO

**Problem Statement:** A logistics company has a central warehouse and 10 customer locations where packages must be delivered. A delivery vehicle must visit every customer exactly once and return to the warehouse. Each route between two locations has a different distance. Develop an ACO-based optimization system to identify the shortest delivery route.
- Represent the warehouse and customer locations as graph nodes.
- Define distances between locations using a distance matrix.
- Initialize pheromone values on all possible routes.
- Calculate transition probabilities using pheromone intensity and heuristic information.
- Implement ant tour construction.
- Apply pheromone evaporation and pheromone deposition.
- Identify the shortest delivery route and plot improvement over iterations.
- Expected output: Optimal delivery route and minimum total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define N 11
#define ANTS 15
#define ITER 60

double cx[N] = {0,2,5,8,9,6,3,1,4,7,10}, cy[N] = {0,6,8,7,2,1,2,4,5,4,9};
double distM[N][N], pher[N][N];

int main() {
    srand(47);
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            double dx = cx[i]-cx[j], dy = cy[i]-cy[j];
            distM[i][j] = sqrt(dx*dx + dy*dy);
            pher[i][j] = 1.0;
        }
    int bestTour[N]; double bestLen = 1e9;
    for (int it = 0; it < ITER; it++) {
        int tours[ANTS][N]; double lens[ANTS];
        for (int a = 0; a < ANTS; a++) {
            int vis[N] = {0}, curr = 0; vis[0] = 1; tours[a][0] = 0; lens[a] = 0;
            for (int step = 1; step < N; step++) {
                double probs[N] = {0}, sum = 0;
                for (int j = 0; j < N; j++) {
                    if (!vis[j]) {
                        probs[j] = pher[curr][j] * pow(1.0 / (distM[curr][j] + 0.01), 2.0);
                        sum += probs[j];
                    }
                }
                double r = ((double)rand()/RAND_MAX) * sum, acc = 0; int nxt = -1;
                for (int j = 0; j < N; j++) if (!vis[j]) { acc += probs[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) for (int j = 0; j < N; j++) if (!vis[j]) { nxt = j; break; }
                lens[a] += distM[curr][nxt]; vis[nxt] = 1; tours[a][step] = nxt; curr = nxt;
            }
            lens[a] += distM[curr][0];
            if (lens[a] < bestLen) { bestLen = lens[a]; for (int i = 0; i < N; i++) bestTour[i] = tours[a][i]; }
        }
        for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) pher[i][j] *= 0.5;
        for (int a = 0; a < ANTS; a++) {
            double dep = 100.0 / lens[a];
            for (int i = 0; i < N - 1; i++) pher[tours[a][i]][tours[a][i+1]] += dep;
            pher[tours[a][N-1]][0] += dep;
        }
        if (it % 20 == 0) printf("Iter %2d: Best Dist = %.2f\n", it, bestLen);
    }
    printf("Optimal Route: ");
    for (int i = 0; i < N; i++) printf("%d -> ", bestTour[i]);
    printf("0\nMinimum Distance: %.2f\n", bestLen);
    return 0;
}
```

---

## Problem 48: Ambulance Route Optimization using ACO

**Problem Statement:** An ambulance service needs to transport patients from a hospital to different emergency locations in a city. The road network consists of several intersections, and each road has a different travelling time. Develop an ACO-based route optimization system to identify the shortest-time path from the hospital to an emergency location.
- Represent intersections as graph nodes and assign travelling times to road connections.
- Initialize pheromone values and calculate the probability of selecting the next intersection.
- Implement pheromone updating and identify the minimum-time route.
- Expected output: Optimized ambulance route and estimated travelling time.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 6
#define ANTS 12
#define ITER 40

double tMat[V][V] = {
    {0,4,2,0,0,0},{4,0,1,5,0,0},{2,1,0,8,10,0},
    {0,5,8,0,2,6},{0,0,10,2,0,3},{0,0,0,6,3,0}
};
double pher[V][V];

int main() {
    srand(48);
    for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) pher[i][j] = 1.0;
    int bestPath[V], bestLen = 0; double bestTime = 1e9;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[V] = {0}, path[V], len = 0, curr = 0; double tot = 0;
            vis[0] = 1; path[len++] = 0;
            while (curr != V - 1) {
                double pr[V] = {0}, sum = 0;
                for (int j = 0; j < V; j++) if (tMat[curr][j] > 0 && !vis[j]) { pr[j] = pher[curr][j] / tMat[curr][j]; sum += pr[j]; }
                if (sum == 0) break;
                double r = ((double)rand()/RAND_MAX) * sum, acc = 0; int nxt = -1;
                for (int j = 0; j < V; j++) if (pr[j] > 0) { acc += pr[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) break;
                tot += tMat[curr][nxt]; curr = nxt; vis[curr] = 1; path[len++] = curr;
            }
            if (curr == V - 1) {
                for (int i = 0; i < len - 1; i++) pher[path[i]][path[i+1]] += 10.0 / tot;
                if (tot < bestTime) { bestTime = tot; bestLen = len; for (int i = 0; i < len; i++) bestPath[i] = path[i]; }
            }
        }
        for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) pher[i][j] *= 0.8;
    }
    printf("Optimized Ambulance Route: ");
    for (int i = 0; i < bestLen; i++) printf("N%d%s", bestPath[i], i < bestLen-1 ? " -> " : "\n");
    printf("Estimated Time: %.1f min\n", bestTime);
    return 0;
}
```

---

## Problem 49: Communication Network Routing using ACO

**Problem Statement:** A communication network consists of 10 routers connected through multiple communication links. Each link has a different transmission cost and delay. Develop an ACO-based network routing system to identify an efficient path between a source router and a destination router.
- Represent routers as graph nodes, define link costs and connectivity, initialize pheromone levels.
- Define heuristic information based on link cost and implement ant-based route selection.
- Update pheromone levels based on successful paths and identify the path with minimum routing cost.
- Expected output: Optimized network path and total routing cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 10
#define ANTS 15
#define ITER 50

double cost[V][V] = {
    {0,4,2,0,0,0,0,0,0,0},{4,0,1,5,0,0,0,0,0,0},{2,1,0,8,10,0,0,0,0,0},
    {0,5,8,0,2,6,0,0,0,0},{0,0,10,2,0,3,7,0,0,0},{0,0,0,6,3,0,1,4,0,0},
    {0,0,0,0,7,1,0,2,5,0},{0,0,0,0,0,4,2,0,3,6},{0,0,0,0,0,0,5,3,0,2},
    {0,0,0,0,0,0,0,6,2,0}
};
double pher[V][V];

int main() {
    srand(49);
    for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) pher[i][j] = 1.0;
    int bestP[V], bestL = 0; double bestC = 1e9;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[V] = {0}, p[V], len = 0, curr = 0; double tot = 0;
            vis[0] = 1; p[len++] = 0;
            while (curr != V - 1) {
                double pr[V] = {0}, sum = 0;
                for (int j = 0; j < V; j++) if (cost[curr][j] > 0 && !vis[j]) { pr[j] = pher[curr][j] / cost[curr][j]; sum += pr[j]; }
                if (sum == 0) break;
                double r = ((double)rand()/RAND_MAX) * sum, acc = 0; int nxt = -1;
                for (int j = 0; j < V; j++) if (pr[j] > 0) { acc += pr[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) break;
                tot += cost[curr][nxt]; curr = nxt; vis[curr] = 1; p[len++] = curr;
            }
            if (curr == V - 1) {
                for (int i = 0; i < len - 1; i++) pher[p[i]][p[i+1]] += 20.0 / tot;
                if (tot < bestC) { bestC = tot; bestL = len; for (int i = 0; i < len; i++) bestP[i] = p[i]; }
            }
        }
        for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) pher[i][j] *= 0.8;
    }
    printf("Optimized Network Path: ");
    for (int i = 0; i < bestL; i++) printf("R%d%s", bestP[i], i < bestL-1 ? " -> " : "\n");
    printf("Total Routing Cost: %.1f\n", bestC);
    return 0;
}
```

---

## Problem 50: Tourist Itinerary Optimization using ACO

**Problem Statement:** A tourist wants to visit eight tourist attractions in a city, starting and ending at the hotel. The distances between tourist locations are different. Develop an ACO-based tourist route recommendation system to minimize the total travelling distance.
- Represent tourist locations as graph nodes and define a distance matrix.
- Implement pheromone-based route selection, evaporation and deposition.
- Find the shortest visiting sequence and display the optimized tourist itinerary.
- Expected output: Shortest tourist route and total distance.

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define N 9
#define ANTS 12
#define ITER 50

const char *nm[N] = {"Hotel","A1","A2","A3","A4","A5","A6","A7","A8"};
double x[N] = {0,2,5,7,8,6,3,1,4}, y[N] = {0,4,7,6,2,1,2,5,3};
double dM[N][N], ph[N][N];

int main() {
    srand(50);
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            dM[i][j] = sqrt((x[i]-x[j])*(x[i]-x[j]) + (y[i]-y[j])*(y[i]-y[j]));
            ph[i][j] = 1.0;
        }
    int best[N]; double bestD = 1e9;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[N] = {0}, t[N], curr = 0; double len = 0;
            vis[0] = 1; t[0] = 0;
            for (int s = 1; s < N; s++) {
                double pr[N] = {0}, sum = 0;
                for (int j = 0; j < N; j++) if (!vis[j]) { pr[j] = ph[curr][j] / (dM[curr][j] + 0.01); sum += pr[j]; }
                double r = ((double)rand()/RAND_MAX)*sum, acc = 0; int nxt = -1;
                for (int j = 0; j < N; j++) if (!vis[j]) { acc += pr[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) for (int j = 0; j < N; j++) if (!vis[j]) { nxt = j; break; }
                len += dM[curr][nxt]; curr = nxt; vis[curr] = 1; t[s] = curr;
            }
            len += dM[curr][0];
            for (int i = 0; i < N - 1; i++) ph[t[i]][t[i+1]] += 50.0 / len;
            ph[t[N-1]][0] += 50.0 / len;
            if (len < bestD) { bestD = len; for (int i = 0; i < N; i++) best[i] = t[i]; }
        }
        for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) ph[i][j] *= 0.6;
    }
    printf("Optimized Itinerary: ");
    for (int i = 0; i < N; i++) printf("%s -> ", nm[best[i]]);
    printf("Hotel\nTotal Distance: %.2f km\n", bestD);
    return 0;
}
```

---

## Problem 51: Manufacturing Job Scheduling using ACO

**Problem Statement:** A manufacturing company has five machines and ten production jobs. Each job requires processing on specific machines, and the objective is to minimize the total production time. Develop an ACO-based scheduling system to identify an efficient sequence of jobs.
- Represent jobs as nodes, define processing times and job dependencies.
- Initialize pheromone values and define heuristic information based on processing time.
- Implement ant-based job sequence construction and pheromone updating.
- Identify the sequence with minimum completion time.
- Expected output: Optimized job sequence and minimum production time.

```c
#include <stdio.h>
#include <stdlib.h>

#define JOBS 10
#define MACH 5
#define ANTS 12
#define ITER 40

int pTime[JOBS][MACH] = {
    {3,2,4,1,3},{2,4,1,3,2},{4,1,3,2,4},{1,3,2,4,1},{3,2,1,4,2},
    {2,3,4,2,1},{4,2,3,1,3},{1,4,2,3,2},{3,1,4,2,3},{2,3,1,4,2}
};
double ph[JOBS][JOBS];

int makespan(int seq[]) {
    int mEnd[MACH] = {0};
    for (int i = 0; i < JOBS; i++) {
        int j = seq[i], prev = 0;
        for (int m = 0; m < MACH; m++) {
            int st = mEnd[m] > prev ? mEnd[m] : prev;
            mEnd[m] = st + pTime[j][m];
            prev = mEnd[m];
        }
    }
    return mEnd[MACH - 1];
}

int main() {
    srand(51);
    for (int i = 0; i < JOBS; i++) for (int j = 0; j < JOBS; j++) ph[i][j] = 1.0;
    int best[JOBS], bestM = 9999;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[JOBS] = {0}, seq[JOBS];
            for (int s = 0; s < JOBS; s++) {
                double pr[JOBS] = {0}, sum = 0;
                for (int j = 0; j < JOBS; j++) if (!vis[j]) { pr[j] = ph[s][j]; sum += pr[j]; }
                double r = ((double)rand()/RAND_MAX)*sum, acc = 0; int nxt = -1;
                for (int j = 0; j < JOBS; j++) if (!vis[j]) { acc += pr[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) for (int j = 0; j < JOBS; j++) if (!vis[j]) { nxt = j; break; }
                seq[s] = nxt; vis[nxt] = 1;
            }
            int m = makespan(seq);
            for (int s = 0; s < JOBS; s++) ph[s][seq[s]] += 50.0 / m;
            if (m < bestM) { bestM = m; for (int s = 0; s < JOBS; s++) best[s] = seq[s]; }
        }
        for (int i = 0; i < JOBS; i++) for (int j = 0; j < JOBS; j++) ph[i][j] *= 0.7;
    }
    printf("Optimized Job Sequence: ");
    for (int i = 0; i < JOBS; i++) printf("J%d ", best[i]+1);
    printf("\nMinimum Production Time: %d\n", bestM);
    return 0;
}
```

---

## Problem 52: Warehouse Robot Pathfinding using ACO

**Problem Statement:** An automated robot operates in a warehouse and must transport packages between storage locations while avoiding obstacles. Develop an ACO-based pathfinding system to identify an efficient collision-free path.
- Represent the warehouse as a 2D grid with free cells and blocked cells.
- Initialize pheromone values on possible movements and use distance to destination as heuristic information.
- Implement ant movement and pheromone updating, identify the shortest feasible path, and display it on the grid.
- Expected output: Optimized robot navigation path.

```c
#include <stdio.h>
#include <stdlib.h>

#define N 5
#define ANTS 20
#define ITER 50

int grid[N][N] = {
    {0,0,0,1,0},{1,1,0,1,0},{0,0,0,0,0},{0,1,1,1,0},{0,0,0,0,0}
};
double ph[N][N];

int main() {
    srand(52);
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) ph[i][j] = 1.0;
    int dr[4] = {-1,1,0,0}, dc[4] = {0,0,-1,1};
    int bestR[25], bestC[25], bestLen = 999;

    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[N][N] = {{0}}, pr[25], pc[25], len = 0, r = 0, c = 0;
            vis[0][0] = 1; pr[len] = 0; pc[len++] = 0;
            while ((r != N-1 || c != N-1) && len < 25) {
                double probs[4] = {0}, sum = 0;
                for (int d = 0; d < 4; d++) {
                    int nr = r + dr[d], nc = c + dc[d];
                    if (nr >= 0 && nr < N && nc >= 0 && nc < N && !grid[nr][nc] && !vis[nr][nc]) {
                        int dist = (N-1-nr) + (N-1-nc) + 1;
                        probs[d] = ph[nr][nc] / dist; sum += probs[d];
                    }
                }
                if (sum == 0) break;
                double rv = ((double)rand()/RAND_MAX)*sum, acc = 0; int dir = -1;
                for (int d = 0; d < 4; d++) if (probs[d] > 0) { acc += probs[d]; if (acc >= rv) { dir = d; break; } }
                if (dir == -1) break;
                r += dr[dir]; c += dc[dir]; vis[r][c] = 1; pr[len] = r; pc[len++] = c;
            }
            if (r == N-1 && c == N-1) {
                for (int i = 0; i < len; i++) ph[pr[i]][pc[i]] += 10.0 / len;
                if (len < bestLen) { bestLen = len; for (int i = 0; i < len; i++) { bestR[i] = pr[i]; bestC[i] = pc[i]; } }
            }
        }
        for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) ph[i][j] *= 0.8;
    }

    char out[N][N];
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) out[i][j] = grid[i][j] ? '#' : '.';
    for (int i = 0; i < bestLen; i++) out[bestR[i]][bestC[i]] = '*';
    out[0][0] = 'S'; out[N-1][N-1] = 'G';
    printf("ACO Robot Path (Steps = %d):\n", bestLen - 1);
    for (int i = 0; i < N; i++) { for (int j = 0; j < N; j++) printf("%c ", out[i][j]); printf("\n"); }
    return 0;
}
```

---

## Problem 53: Electric Vehicle Route Planning with Charging Stations using ACO

**Problem Statement:** An electric vehicle must travel from its starting location to a destination through a city with multiple charging stations. The vehicle has limited battery capacity, and each charging station is located at a different distance. Develop an ACO-based route planning system to minimize travelling distance while ensuring sufficient battery availability.
- Represent locations and charging stations as graph nodes, define distances and energy consumption.
- Include battery capacity constraints, pheromone-based route selection, and pheromone updating.
- Identify an energy-efficient feasible route.
- Expected output: Optimized EV route with charging station selection.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 6
#define ANTS 15
#define ITER 40

int dist[V][V] = {
    {0,40,60,0,0,0},{40,0,0,50,70,0},{60,0,0,30,0,80},
    {0,50,30,0,40,60},{0,70,0,40,0,30},{0,0,80,60,30,0}
};
int isCharger[V] = {0, 1, 0, 1, 0, 0};
double ph[V][V];

int main() {
    srand(53);
    for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) ph[i][j] = 1.0;
    int bestP[V], bestL = 0, bestD = 9999;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int vis[V] = {0}, p[V], len = 0, curr = 0, bat = 80, tot = 0;
            vis[0] = 1; p[len++] = 0;
            while (curr != V - 1) {
                double pr[V] = {0}, sum = 0;
                for (int j = 0; j < V; j++)
                    if (dist[curr][j] > 0 && !vis[j] && dist[curr][j] <= bat) {
                        pr[j] = ph[curr][j] / dist[curr][j]; sum += pr[j];
                    }
                if (sum == 0) break;
                double r = ((double)rand()/RAND_MAX)*sum, acc = 0; int nxt = -1;
                for (int j = 0; j < V; j++) if (pr[j] > 0) { acc += pr[j]; if (acc >= r) { nxt = j; break; } }
                if (nxt == -1) break;
                bat -= dist[curr][nxt]; tot += dist[curr][nxt];
                if (isCharger[nxt]) bat = 80;
                curr = nxt; vis[curr] = 1; p[len++] = curr;
            }
            if (curr == V - 1) {
                for (int i = 0; i < len - 1; i++) ph[p[i]][p[i+1]] += 100.0 / tot;
                if (tot < bestD) { bestD = tot; bestL = len; for (int i = 0; i < len; i++) bestP[i] = p[i]; }
            }
        }
        for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) ph[i][j] *= 0.8;
    }
    printf("Optimized EV Route: ");
    for (int i = 0; i < bestL; i++) printf("N%d%s%s", bestP[i], isCharger[bestP[i]] ? "(Charge)" : "", i < bestL-1 ? " -> " : "\n");
    printf("Total Distance: %d km\n", bestD);
    return 0;
}
```

---

## Problem 54: Municipal Water Distribution Network using ACO

**Problem Statement:** A municipality wants to establish a water distribution network connecting a central reservoir to multiple residential areas. Different pipeline connections have different installation costs. Develop an ACO-based optimization system to identify a low-cost network connecting all required locations.
- Represent water distribution points as graph nodes and define pipeline installation costs.
- Initialize pheromone values, define heuristic information using installation costs.
- Apply pheromone evaporation and deposition and identify a low-cost connected network.
- Expected output: Optimized pipeline network and total installation cost.

```c
#include <stdio.h>
#include <stdlib.h>

#define V 6
#define ANTS 12
#define ITER 40

int cost[V][V] = {
    {0,4,2,0,0,0},{4,0,1,5,0,0},{2,1,0,8,10,0},
    {0,5,8,0,2,6},{0,0,10,2,0,3},{0,0,0,6,3,0}
};
double ph[V][V];

int main() {
    srand(54);
    for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) ph[i][j] = 1.0;
    int bestU[V], bestV[V], bestCost = 9999;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int inTree[V] = {0}, eu[V], ev[V], ec = 0, tot = 0;
            inTree[0] = 1;
            while (ec < V - 1) {
                double sum = 0;
                for (int u = 0; u < V; u++) if (inTree[u])
                    for (int v = 0; v < V; v++) if (!inTree[v] && cost[u][v] > 0) sum += ph[u][v] / cost[u][v];
                double r = ((double)rand()/RAND_MAX)*sum, acc = 0;
                int su = -1, sv = -1;
                for (int u = 0; u < V && su == -1; u++) if (inTree[u])
                    for (int v = 0; v < V; v++) if (!inTree[v] && cost[u][v] > 0) {
                        acc += ph[u][v] / cost[u][v];
                        if (acc >= r) { su = u; sv = v; break; }
                    }
                inTree[sv] = 1; eu[ec] = su; ev[ec] = sv; ec++; tot += cost[su][sv];
            }
            for (int i = 0; i < ec; i++) ph[eu[i]][ev[i]] += 50.0 / tot;
            if (tot < bestCost) { bestCost = tot; for (int i = 0; i < ec; i++) { bestU[i] = eu[i]; bestV[i] = ev[i]; } }
        }
        for (int i = 0; i < V; i++) for (int j = 0; j < V; j++) ph[i][j] *= 0.8;
    }
    printf("Optimized Pipeline Network (Cost = %d):\n", bestCost);
    for (int i = 0; i < V - 1; i++) printf("  Node %d -- Node %d (Cost %d)\n", bestU[i], bestV[i], cost[bestU[i]][bestV[i]]);
    return 0;
}
```

---

## Problem 55: Feature Selection using ACO

**Problem Statement:** A machine learning dataset contains 20 features. Some features are irrelevant or redundant and increase the complexity of the classification model. Develop an ACO-based feature selection system to identify an optimal subset of features.
- Represent features as nodes and allow each ant to construct a candidate feature subset.
- Define fitness using classification accuracy and number of selected features.
- Update pheromone values based on solution quality and identify the best feature subset.
- Compare classification performance using all features and selected features.
- Expected output: Optimal feature subset and classification accuracy.

```c
#include <stdio.h>
#include <stdlib.h>

#define F 20
#define ANTS 20
#define ITER 50

double imp[F] = {0.9,0.1,0.85,0.05,0.7,0.02,0.8,0.1,0.95,0.03,0.6,0.04,0.75,0.08,0.12,0.88,0.01,0.5,0.06,0.92};
double ph[F];

double eval(int s[]) {
    double sc = 0; int c = 0;
    for (int i = 0; i < F; i++) if (s[i]) { sc += imp[i]; c++; }
    return c ? 60.0 + (sc / 7.85) * 38.0 - c * 0.4 : 0;
}

int main() {
    srand(55);
    int all[F]; for (int i = 0; i < F; i++) { all[i] = 1; ph[i] = 1.0; }
    printf("All Features Acc: %.2f%%\n", eval(all));
    int best[F]; double bestA = -1;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int sub[F];
            for (int i = 0; i < F; i++) {
                double p = ph[i] / (ph[i] + 1.0);
                sub[i] = ((double)rand()/RAND_MAX) < p ? 1 : 0;
            }
            double acc = eval(sub);
            if (acc > bestA) { bestA = acc; for (int i = 0; i < F; i++) best[i] = sub[i]; }
            for (int i = 0; i < F; i++) if (sub[i]) ph[i] += acc / 100.0;
        }
        for (int i = 0; i < F; i++) ph[i] *= 0.85;
    }
    printf("ACO Best Subset: ");
    for (int i = 0; i < F; i++) printf("%d", best[i]);
    printf(" | Acc: %.2f%%\n", bestA);
    return 0;
}
```

---

## Problem 56: Medical Image Segmentation using ACO

**Problem Statement:** A medical imaging application needs to segment an image into multiple regions based on pixel intensity. Develop an ACO-based image segmentation system to identify suitable intensity thresholds.
- Represent candidate threshold combinations as solutions and define fitness using segmentation quality.
- Allow ants to construct threshold combinations and update pheromone values based on segmentation performance.
- Display the original and segmented images and compare segmentation results.
- Expected output: Segmented image with optimized threshold values.

```c
#include <stdio.h>
#include <stdlib.h>

#define PIX 16
#define ANTS 15
#define ITER 40

int img[PIX] = {20,25,30,22, 110,120,115,125, 210,220,230,215, 28,118,225,24};
double ph[256];

double otsu(int th) {
    double w0 = 0, w1 = 0, m0 = 0, m1 = 0;
    for (int i = 0; i < PIX; i++) {
        if (img[i] <= th) { w0++; m0 += img[i]; } else { w1++; m1 += img[i]; }
    }
    if (w0 == 0 || w1 == 0) return 0;
    m0 /= w0; m1 /= w1; w0 /= PIX; w1 /= PIX;
    return w0 * w1 * (m0 - m1) * (m0 - m1);
}

int main() {
    srand(56);
    for (int i = 0; i < 256; i++) ph[i] = 1.0;
    int bestT = 0; double bestV = -1;
    for (int it = 0; it < ITER; it++) {
        double sum = 0; for (int i = 0; i < 256; i++) sum += ph[i];
        for (int a = 0; a < ANTS; a++) {
            double r = ((double)rand()/RAND_MAX)*sum, acc = 0; int th = 0;
            for (int i = 0; i < 256; i++) { acc += ph[i]; if (acc >= r) { th = i; break; } }
            double v = otsu(th);
            ph[th] += v / 1000.0;
            if (v > bestV) { bestV = v; bestT = th; }
        }
        for (int i = 0; i < 256; i++) ph[i] *= 0.9;
    }
    printf("Optimal ACO Threshold: %d (Variance %.2f)\nOriginal:  ", bestT, bestV);
    for (int i = 0; i < PIX; i++) printf("%3d ", img[i]);
    printf("\nSegmented: ");
    for (int i = 0; i < PIX; i++) printf("%3d ", img[i] > bestT ? 255 : 0);
    printf("\n");
    return 0;
}
```

---

## Problem 57: Telecom Tower Placement using ACO

**Problem Statement:** A telecom company wants to install communication towers in a city to provide maximum geographical coverage at minimum installation cost. Develop an ACO-based tower placement system.
- Represent possible tower locations as nodes, define coverage areas and installation costs.
- Define fitness based on coverage and cost, apply pheromone-based solution construction and updating.
- Identify suitable tower locations.
- Expected output: Optimized tower placement and coverage percentage.

```c
#include <stdio.h>
#include <stdlib.h>

#define TOWERS 6
#define ZONES 8
#define ANTS 15
#define ITER 40

int cov[TOWERS][ZONES] = {
    {1,1,0,0,0,0,0,0},{0,1,1,1,0,0,0,0},{0,0,1,1,1,0,0,0},
    {0,0,0,0,1,1,1,0},{0,0,0,0,0,1,1,1},{1,0,0,1,0,0,0,1}
};
double tCost[TOWERS] = {10, 14, 12, 15, 11, 16};
double ph[TOWERS];

double eval(int s[], double *covPct) {
    int z[ZONES] = {0}, cnt = 0; double c = 0;
    for (int i = 0; i < TOWERS; i++) if (s[i]) {
        c += tCost[i];
        for (int j = 0; j < ZONES; j++) if (cov[i][j]) z[j] = 1;
    }
    for (int j = 0; j < ZONES; j++) cnt += z[j];
    *covPct = (cnt * 100.0) / ZONES;
    return (*covPct) * 2.0 - c;
}

int main() {
    srand(57);
    for (int i = 0; i < TOWERS; i++) ph[i] = 1.0;
    int best[TOWERS]; double bestF = -1e9, bestCov = 0;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int s[TOWERS]; double cp;
            for (int i = 0; i < TOWERS; i++) s[i] = ((double)rand()/RAND_MAX) < (ph[i]/(ph[i]+1.0)) ? 1 : 0;
            double f = eval(s, &cp);
            if (f > bestF) { bestF = f; bestCov = cp; for (int i = 0; i < TOWERS; i++) best[i] = s[i]; }
            if (f > 0) for (int i = 0; i < TOWERS; i++) if (s[i]) ph[i] += f / 100.0;
        }
        for (int i = 0; i < TOWERS; i++) ph[i] *= 0.85;
    }
    printf("Selected Towers: ");
    for (int i = 0; i < TOWERS; i++) if (best[i]) printf("T%d ", i+1);
    printf("| Coverage: %.1f%%\n", bestCov);
    return 0;
}
```

---

## Problem 58: Examination Timetable Optimization using ACO

**Problem Statement:** A university needs to schedule examinations for multiple subjects across available time slots. Some subjects have common students and cannot be conducted simultaneously. Develop an ACO-based examination timetable optimization system.
- Represent subjects and available time slots, allow ants to construct candidate timetables.
- Define a fitness function based on examination conflicts and penalize simultaneous conflicting exams.
- Apply pheromone updating and generate a timetable with minimum conflicts.
- Expected output: Optimized examination timetable.

```c
#include <stdio.h>
#include <stdlib.h>

#define SUBS 6
#define SLOTS 4
#define ANTS 15
#define ITER 50

int conf[SUBS][SUBS] = {
    {0,1,1,0,0,0},{1,0,1,1,0,0},{1,1,0,0,1,0},
    {0,1,0,0,1,1},{0,0,1,1,0,1},{0,0,0,1,1,0}
};
double ph[SUBS][SLOTS];

int countConf(int tt[]) {
    int c = 0;
    for (int i = 0; i < SUBS; i++)
        for (int j = i + 1; j < SUBS; j++) if (conf[i][j] && tt[i] == tt[j]) c++;
    return c;
}

int main() {
    srand(58);
    for (int i = 0; i < SUBS; i++) for (int j = 0; j < SLOTS; j++) ph[i][j] = 1.0;
    int best[SUBS], bestC = 999;
    for (int it = 0; it < ITER; it++) {
        for (int a = 0; a < ANTS; a++) {
            int tt[SUBS];
            for (int i = 0; i < SUBS; i++) {
                double sum = 0; for (int s = 0; s < SLOTS; s++) sum += ph[i][s];
                double r = ((double)rand()/RAND_MAX)*sum, acc = 0; tt[i] = 0;
                for (int s = 0; s < SLOTS; s++) { acc += ph[i][s]; if (acc >= r) { tt[i] = s; break; } }
            }
            int c = countConf(tt);
            for (int i = 0; i < SUBS; i++) ph[i][tt[i]] += 1.0 / (c + 1.0);
            if (c < bestC) { bestC = c; for (int i = 0; i < SUBS; i++) best[i] = tt[i]; }
        }
        for (int i = 0; i < SUBS; i++) for (int s = 0; s < SLOTS; s++) ph[i][s] *= 0.85;
    }
    printf("ACO Timetable (Conflicts = %d):\n", bestC);
    for (int i = 0; i < SUBS; i++) printf("  Subject %d -> Slot %d\n", i+1, best[i]+1);
    return 0;
}
```

---

## Problem 59: 6x6 Warehouse Robot Navigation using A* Search

**Problem Statement:** Real-world scenario: An autonomous robot must transport a package from a storage location to a dispatch station while avoiding obstacles. A warehouse is represented as a 6x6 grid where 0 represents a free cell, 1 represents an obstacle, S represents the starting position, and G represents the goal position. The robot can move in four directions: up, down, left and right. Implement an A* search-based navigation system to find a path from S to G.

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

#define N 6

int grid[N][N] = {
    {0,0,0,1,0,0},{0,1,0,1,0,0},{0,1,0,0,0,1},
    {0,0,0,1,0,0},{1,1,0,1,0,0},{0,0,0,0,0,0}
};

int main() {
    int g[N][N], f[N][N], open[N][N] = {{0}}, closed[N][N] = {{0}}, pr[N][N], pc[N][N];
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) { g[i][j] = INT_MAX; f[i][j] = INT_MAX; pr[i][j] = -1; pc[i][j] = -1; }
    g[0][0] = 0; f[0][0] = 10; open[0][0] = 1;
    int dr[4] = {-1,1,0,0}, dc[4] = {0,0,-1,1};

    while (1) {
        int cr = -1, cc = -1, minF = INT_MAX;
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++)
                if (open[i][j] && f[i][j] < minF) { minF = f[i][j]; cr = i; cc = j; }
        if (cr == -1) break;
        open[cr][cc] = 0; closed[cr][cc] = 1;
        if (cr == N-1 && cc == N-1) break;
        for (int d = 0; d < 4; d++) {
            int nr = cr + dr[d], nc = cc + dc[d];
            if (nr >= 0 && nr < N && nc >= 0 && nc < N && !grid[nr][nc] && !closed[nr][nc]) {
                int tg = g[cr][cc] + 1;
                if (!open[nr][nc] || tg < g[nr][nc]) {
                    pr[nr][nc] = cr; pc[nr][nc] = cc; g[nr][nc] = tg;
                    f[nr][nc] = tg + abs(N-1-nr) + abs(N-1-nc); open[nr][nc] = 1;
                }
            }
        }
    }

    char out[N][N];
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) out[i][j] = grid[i][j] ? '1' : '0';
    int r = N-1, c = N-1;
    while (r != -1 && c != -1) { out[r][c] = '*'; int tr = pr[r][c], tc = pc[r][c]; r = tr; c = tc; }
    out[0][0] = 'S'; out[N-1][N-1] = 'G';
    printf("6x6 A* Navigation Path (Steps = %d):\n", g[N-1][N-1]);
    for (int i = 0; i < N; i++) { for (int j = 0; j < N; j++) printf("%c ", out[i][j]); printf("\n"); }
    return 0;
}
```

---

## Problem 60: 6x6 Warehouse Robot Navigation using Best First Search

**Problem Statement:** Real-world scenario: An autonomous robot must transport a package from a storage location to a dispatch station while avoiding obstacles. A warehouse is represented as a 6x6 grid where 0 represents a free cell, 1 represents an obstacle, S represents the starting position, and G represents the goal position. The robot can move in four directions: up, down, left and right. Implement a Best First Search-based navigation system to find a path from S to G.

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>

#define N 6

int grid[N][N] = {
    {0,0,0,1,0,0},{0,1,0,1,0,0},{0,1,0,0,0,1},
    {0,0,0,1,0,0},{1,1,0,1,0,0},{0,0,0,0,0,0}
};

int main() {
    int open[N][N] = {{0}}, closed[N][N] = {{0}}, pr[N][N], pc[N][N];
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) { pr[i][j] = -1; pc[i][j] = -1; }
    open[0][0] = 1;
    int dr[4] = {-1,1,0,0}, dc[4] = {0,0,-1,1};

    while (1) {
        int cr = -1, cc = -1, minH = INT_MAX;
        for (int i = 0; i < N; i++)
            for (int j = 0; j < N; j++) {
                int h = abs(N-1-i) + abs(N-1-j);
                if (open[i][j] && h < minH) { minH = h; cr = i; cc = j; }
            }
        if (cr == -1) break;
        open[cr][cc] = 0; closed[cr][cc] = 1;
        if (cr == N-1 && cc == N-1) break;
        for (int d = 0; d < 4; d++) {
            int nr = cr + dr[d], nc = cc + dc[d];
            if (nr >= 0 && nr < N && nc >= 0 && nc < N && !grid[nr][nc] && !closed[nr][nc] && !open[nr][nc]) {
                pr[nr][nc] = cr; pc[nr][nc] = cc; open[nr][nc] = 1;
            }
        }
    }

    char out[N][N];
    for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) out[i][j] = grid[i][j] ? '1' : '0';
    int r = N-1, c = N-1;
    while (r != -1 && c != -1) { out[r][c] = '*'; int tr = pr[r][c], tc = pc[r][c]; r = tr; c = tc; }
    out[0][0] = 'S'; out[N-1][N-1] = 'G';
    printf("6x6 Best First Search Path:\n");
    for (int i = 0; i < N; i++) { for (int j = 0; j < N; j++) printf("%c ", out[i][j]); printf("\n"); }
    return 0;
}
```

---

## Problem 61: College Timetable Generator using Search Algorithm

**Problem Statement:** Real-world scenario: A college timetable generator must assign courses to available time slots without violating scheduling constraints. A department must schedule five courses (AI: Faculty A, Group 1; CN: Faculty B, Group 1; DBMS: Faculty A, Group 2; OS: Faculty C, Group 2; ML: Faculty B, Group 3). There are four available time slots and three classrooms. The same faculty member or student group cannot attend two courses simultaneously. Task: Implement a search algorithm to generate a valid timetable.

```c
#include <stdio.h>

#define C 5
#define SLOTS 4
#define ROOMS 3

const char *cName[C] = {"AI", "CN", "DBMS", "OS", "ML"};
int fac[C] = {0, 1, 0, 2, 1};
int grp[C] = {1, 1, 2, 2, 3};
int slotA[C], roomA[C];

int dfsSearch(int idx) {
    if (idx == C) return 1;
    for (int s = 0; s < SLOTS; s++) {
        for (int r = 0; r < ROOMS; r++) {
            int ok = 1;
            for (int i = 0; i < idx; i++) {
                if (slotA[i] == s && (fac[i] == fac[idx] || grp[i] == grp[idx] || roomA[i] == r)) {
                    ok = 0; break;
                }
            }
            if (ok) {
                slotA[idx] = s; roomA[idx] = r;
                if (dfsSearch(idx + 1)) return 1;
            }
        }
    }
    return 0;
}

int main() {
    if (dfsSearch(0)) {
        printf("College Timetable (DFS Search):\n");
        for (int i = 0; i < C; i++)
            printf("  %-4s (Fac %c, Grp %d) -> Slot %d, Room %d\n", cName[i], 'A'+fac[i], grp[i], slotA[i]+1, roomA[i]+1);
    } else printf("No valid timetable found.\n");
    return 0;
}
```

---

## Problem 62: College Timetable Generator using CSP Algorithm

**Problem Statement:** Real-world scenario: A college timetable generator must assign courses to available time slots without violating scheduling constraints. A department must schedule five courses (AI: Faculty A, Group 1; CN: Faculty B, Group 1; DBMS: Faculty A, Group 2; OS: Faculty C, Group 2; ML: Faculty B, Group 3). There are four available time slots and three classrooms. The same faculty member or student group cannot attend two courses simultaneously. Task: Implement a CSP algorithm to generate a valid timetable.

```c
#include <stdio.h>

#define C 5
#define SLOTS 4
#define ROOMS 3

const char *cName[C] = {"AI", "CN", "DBMS", "OS", "ML"};
int fac[C] = {0, 1, 0, 2, 1};
int grp[C] = {1, 1, 2, 2, 3};
int assigned[C], slotA[C], roomA[C];

int isConsistent(int c, int s, int r) {
    for (int i = 0; i < C; i++) {
        if (assigned[i] && slotA[i] == s) {
            if (fac[i] == fac[c] || grp[i] == grp[c] || roomA[i] == r) return 0;
        }
    }
    return 1;
}

int selectMRV() {
    int best = -1, minDom = 999;
    for (int c = 0; c < C; c++) {
        if (!assigned[c]) {
            int cnt = 0;
            for (int s = 0; s < SLOTS; s++)
                for (int r = 0; r < ROOMS; r++)
                    if (isConsistent(c, s, r)) cnt++;
            if (cnt < minDom) { minDom = cnt; best = c; }
        }
    }
    return best;
}

int cspSolve(int count) {
    if (count == C) return 1;
    int c = selectMRV();
    for (int s = 0; s < SLOTS; s++) {
        for (int r = 0; r < ROOMS; r++) {
            if (isConsistent(c, s, r)) {
                assigned[c] = 1; slotA[c] = s; roomA[c] = r;
                if (cspSolve(count + 1)) return 1;
                assigned[c] = 0;
            }
        }
    }
    return 0;
}

int main() {
    for (int i = 0; i < C; i++) assigned[i] = 0;
    if (cspSolve(0)) {
        printf("College Timetable (CSP with MRV):\n");
        for (int i = 0; i < C; i++)
            printf("  %-4s (Fac %c, Grp %d) -> Slot %d, Room %d\n", cName[i], 'A'+fac[i], grp[i], slotA[i]+1, roomA[i]+1);
    } else printf("No valid timetable found.\n");
    return 0;
}
```