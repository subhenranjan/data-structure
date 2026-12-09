# Assignment 14: Airline Route and Flight Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 14
**Title:** Airline Route and Flight Management System

## 2. Problem Statement

An airline company requires a system to efficiently manage its network of airports and flight routes. The system should represent airports as vertices and flight connections as edges in a graph. It should allow users to explore all connected airports using graph traversal techniques, determine the shortest travel route between any two airports using Dijkstra's Algorithm, and identify the minimum-cost flight network connecting all airports using Prim's or Kruskal's Algorithm. Students should apply Greedy and Divide and Conquer algorithm design techniques to optimize route planning and network efficiency.

## 3. Theory

### Graph representation
A graph G = (V, E) is stored as an **adjacency list**: for every vertex a list of (neighbour, weight) pairs. It needs O(V + E) memory and is ideal for sparse networks such as road or flight maps. Edges are undirected and weighted. Here **airports are vertices** and **flight connections are edges** (weight = flight time in hours; every route is flown in both directions).

### Graph traversal
* **BFS** - explores level by level using a queue, O(V + E).
* **DFS** - goes as deep as possible using recursion, O(V + E).
Both visit every vertex reachable from the start vertex. Used here to list every airport reachable from the home airport.

### Dijkstra's algorithm (Greedy technique)
Finds the shortest path from a source to all vertices when weights are non-negative. Greedy choice: always settle the unvisited vertex with the smallest known distance, then *relax* its edges (`dist[v] = min(dist[v], dist[u] + w)`). With a min-heap the time is **O((V + E) log V)**. A parent array rebuilds the actual route.

### Minimum Spanning Tree (MST)
A spanning tree connects all V vertices with V-1 edges and no cycle; the MST has the smallest total weight.
* **Kruskal's algorithm** (Greedy): sort all edges by weight and add an edge if it does not form a cycle (checked with Union-Find / disjoint sets). O(E log E).
* **Prim's algorithm** (Greedy): grow one tree from a start vertex, always adding the cheapest edge leaving the tree (min-heap). O(E log V).
Both always give the same minimum total cost - verified in the output.

### Divide and Conquer
Kruskal's edge sorting uses **merge sort**: *divide* the edge list in two halves, *conquer* by sorting each half recursively, *combine* by merging the sorted halves. O(E log E).

### Algorithm design techniques used
| Technique | Where |
|---|---|
| Greedy | Dijkstra, Prim, Kruskal |
| Divide and Conquer | Merge sort of edges |

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <climits>
#include <algorithm>
#include <iomanip>
using namespace std;

struct Edge { int u, v, w; };

class Graph {
    int n;
    vector<string> name;                       // vertex names (airports)
    vector<vector<pair<int,int>>> adj;         // adjacency list: (neighbour, weight)
    vector<Edge> edges;                        // edge list (for Kruskal)

    // ---- Divide and Conquer: merge sort on the edge list ----
    void mergeSort(vector<Edge>& a, int l, int r) {
        if (l >= r) return;
        int m = (l + r) / 2;
        mergeSort(a, l, m);                    // divide
        mergeSort(a, m + 1, r);
        vector<Edge> tmp; int i = l, j = m + 1;   // conquer / combine
        while (i <= m && j <= r) tmp.push_back(a[i].w <= a[j].w ? a[i++] : a[j++]);
        while (i <= m) tmp.push_back(a[i++]);
        while (j <= r) tmp.push_back(a[j++]);
        for (int k = 0; k < (int)tmp.size(); k++) a[l + k] = tmp[k];
    }
    int findSet(vector<int>& p, int x) { return p[x] == x ? x : p[x] = findSet(p, p[x]); }   // path compression
    void dfsUtil(int u, vector<bool>& vis) {
        vis[u] = true; cout << name[u] << " ";
        for (auto& e : adj[u]) if (!vis[e.first]) dfsUtil(e.first, vis);
    }
    void printPath(const vector<int>& par, int v) { if (par[v] != -1) { printPath(par, par[v]); cout << " -> "; } cout << name[v]; }
public:
    Graph(const vector<string>& names) : n(names.size()), name(names), adj(names.size()) {}
    void addEdge(int u, int v, int w) { adj[u].push_back({v, w}); adj[v].push_back({u, w}); edges.push_back({u, v, w}); }

    void show() {
        cout << "Adjacency list:\n";
        for (int i = 0; i < n; i++) {
            cout << "  " << left << setw(18) << name[i] << ":";
            for (auto& e : adj[i]) cout << " " << name[e.first] << "(" << e.second << ")";
            cout << "\n";
        }
    }
    void bfs(int s) {
        vector<bool> vis(n, false); queue<int> q; q.push(s); vis[s] = true;
        while (!q.empty()) {
            int u = q.front(); q.pop(); cout << name[u] << " ";
            for (auto& e : adj[u]) if (!vis[e.first]) { vis[e.first] = true; q.push(e.first); }
        }
        cout << "\n";
    }
    void dfs(int s) { vector<bool> vis(n, false); dfsUtil(s, vis); cout << "\n"; }

    // ---- Dijkstra (Greedy): always settle the nearest unsettled vertex ----
    void dijkstra(int s, int t) {
        vector<int> dist(n, INT_MAX), par(n, -1);
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
        dist[s] = 0; pq.push({0, s});
        while (!pq.empty()) {
            auto [d, u] = pq.top(); pq.pop();
            if (d > dist[u]) continue;
            for (auto& e : adj[u])
                if (dist[u] + e.second < dist[e.first]) { dist[e.first] = dist[u] + e.second; par[e.first] = u; pq.push({dist[e.first], e.first}); }
        }
        if (dist[t] == INT_MAX) { cout << "No route from " << name[s] << " to " << name[t] << "\n"; return; }
        cout << "Shortest route " << name[s] << " to " << name[t] << ": "; printPath(par, t);
        cout << "\n  Total cost = " << dist[t] << " hours\n";
    }
    void allDistances(int s) {
        vector<int> dist(n, INT_MAX);
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
        dist[s] = 0; pq.push({0, s});
        while (!pq.empty()) {
            auto [d, u] = pq.top(); pq.pop();
            if (d > dist[u]) continue;
            for (auto& e : adj[u]) if (dist[u] + e.second < dist[e.first]) { dist[e.first] = dist[u] + e.second; pq.push({dist[e.first], e.first}); }
        }
        for (int i = 0; i < n; i++) cout << "  " << left << setw(18) << name[i] << (dist[i] == INT_MAX ? -1 : dist[i]) << " hours\n";
    }

    // ---- Kruskal (Greedy + Divide & Conquer sort) ----
    int kruskal() {
        vector<Edge> e = edges; mergeSort(e, 0, (int)e.size() - 1);
        vector<int> p(n); for (int i = 0; i < n; i++) p[i] = i;
        int total = 0, cnt = 0;
        for (auto& x : e) {
            int a = findSet(p, x.u), b = findSet(p, x.v);
            if (a != b) { p[a] = b; total += x.w; cnt++; cout << "  " << name[x.u] << " - " << name[x.v] << " (" << x.w << ")\n"; }
        }
        cout << "  Edges selected: " << cnt << ", total cost = " << total << " hours\n";
        return total;
    }
    // ---- Prim (Greedy): grow the tree by the cheapest crossing edge ----
    int prim(int s) {
        vector<bool> in(n, false);
        priority_queue<tuple<int,int,int>, vector<tuple<int,int,int>>, greater<tuple<int,int,int>>> pq;   // (w, to, from)
        pq.push({0, s, -1}); int total = 0, cnt = 0;
        while (!pq.empty()) {
            auto [w, u, from] = pq.top(); pq.pop();
            if (in[u]) continue;
            in[u] = true; total += w;
            if (from != -1) { cnt++; cout << "  " << name[from] << " - " << name[u] << " (" << w << ")\n"; }
            for (auto& e : adj[u]) if (!in[e.first]) pq.push({e.second, e.first, u});
        }
        cout << "  Edges selected: " << cnt << ", total cost = " << total << " hours\n";
        return total;
    }
};

int main() {
    vector<string> names = {"Pune", "Mumbai", "Delhi", "Bengaluru", "Chennai", "Kolkata", "Hyderabad"};
    Graph g(names);
    g.addEdge(0, 1, 1);   // Pune - Mumbai
    g.addEdge(0, 3, 2);   // Pune - Bengaluru
    g.addEdge(1, 2, 3);   // Mumbai - Delhi
    g.addEdge(1, 6, 2);   // Mumbai - Hyderabad
    g.addEdge(2, 5, 3);   // Delhi - Kolkata
    g.addEdge(2, 6, 4);   // Delhi - Hyderabad
    g.addEdge(3, 4, 1);   // Bengaluru - Chennai
    g.addEdge(3, 6, 2);   // Bengaluru - Hyderabad
    g.addEdge(4, 5, 4);   // Chennai - Kolkata
    g.addEdge(4, 6, 3);   // Chennai - Hyderabad
    g.addEdge(5, 1, 6);   // Kolkata - Mumbai
    cout << "=== Airline Route and Flight Management System ===\n\n";
    g.show();

    cout << "\n=== Graph traversal from Pune ===\n";
    cout << "BFS: "; g.bfs(0);
    cout << "DFS: "; g.dfs(0);

    cout << "\n=== Shortest path (Dijkstra's algorithm - Greedy) ===\n";
    g.dijkstra(0, 5);
    g.dijkstra(3, 2);
    cout << "\nShortest distance from Pune to every airport:\n";
    g.allDistances(0);

    cout << "\n=== Minimum-cost network ===\n";
    cout << "Kruskal's algorithm (edges sorted by Divide & Conquer merge sort):\n";
    int k = g.kruskal();
    cout << "Prim's algorithm (starting from Pune):\n";
    int p = g.prim(0);
    cout << "\nBoth algorithms give the same minimum cost: " << (k == p ? "YES" : "NO") << " (" << k << " vs " << p << ")\n";
    return 0;
}
```

## 5. Output

```text
=== Airline Route and Flight Management System ===

Adjacency list:
  Pune              : Mumbai(1) Bengaluru(2)
  Mumbai            : Pune(1) Delhi(3) Hyderabad(2) Kolkata(6)
  Delhi             : Mumbai(3) Kolkata(3) Hyderabad(4)
  Bengaluru         : Pune(2) Chennai(1) Hyderabad(2)
  Chennai           : Bengaluru(1) Kolkata(4) Hyderabad(3)
  Kolkata           : Delhi(3) Chennai(4) Mumbai(6)
  Hyderabad         : Mumbai(2) Delhi(4) Bengaluru(2) Chennai(3)

=== Graph traversal from Pune ===
BFS: Pune Mumbai Bengaluru Delhi Hyderabad Kolkata Chennai 
DFS: Pune Mumbai Delhi Kolkata Chennai Bengaluru Hyderabad 

=== Shortest path (Dijkstra's algorithm - Greedy) ===
Shortest route Pune to Kolkata: Pune -> Mumbai -> Kolkata
  Total cost = 7 hours
Shortest route Bengaluru to Delhi: Bengaluru -> Hyderabad -> Delhi
  Total cost = 6 hours

Shortest distance from Pune to every airport:
  Pune              0 hours
  Mumbai            1 hours
  Delhi             4 hours
  Bengaluru         2 hours
  Chennai           3 hours
  Kolkata           7 hours
  Hyderabad         3 hours

=== Minimum-cost network ===
Kruskal's algorithm (edges sorted by Divide & Conquer merge sort):
  Pune - Mumbai (1)
  Bengaluru - Chennai (1)
  Pune - Bengaluru (2)
  Mumbai - Hyderabad (2)
  Mumbai - Delhi (3)
  Delhi - Kolkata (3)
  Edges selected: 6, total cost = 12 hours
Prim's algorithm (starting from Pune):
  Pune - Mumbai (1)
  Pune - Bengaluru (2)
  Bengaluru - Chennai (1)
  Mumbai - Hyderabad (2)
  Mumbai - Delhi (3)
  Delhi - Kolkata (3)
  Edges selected: 6, total cost = 12 hours

Both algorithms give the same minimum cost: YES (12 vs 12)
```
