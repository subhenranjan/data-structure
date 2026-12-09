# Assignment 13: Smart City Road Navigation & Connectivity System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 13
**Title:** Smart City Road Navigation & Connectivity System

## 2. Problem Statement

A smart city requires a navigation system to efficiently manage its road network. The system should represent locations as vertices and roads as edges in a graph. It should allow users to explore all connected locations using graph traversal techniques, determine the shortest path between two locations using Dijkstra's Algorithm, and identify the minimum-cost road network connecting all locations using Prim's or Kruskal's Algorithm. Students should also apply appropriate Greedy and Divide and Conquer algorithm design techniques to optimize route planning and network connectivity.

## 3. Theory

### Graph representation
A graph G = (V, E) is stored as an **adjacency list**: for every vertex a list of (neighbour, weight) pairs. It needs O(V + E) memory and is ideal for sparse networks such as road or flight maps. Edges are undirected and weighted. Here **locations are vertices** and **roads are edges** (weight = distance in km).

### Graph traversal
* **BFS** - explores level by level using a queue, O(V + E).
* **DFS** - goes as deep as possible using recursion, O(V + E).
Both visit every vertex reachable from the start vertex. Used here to explore all connected locations.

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
    vector<string> name;                       // vertex names (locations)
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
        cout << "\n  Total cost = " << dist[t] << " km\n";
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
        for (int i = 0; i < n; i++) cout << "  " << left << setw(18) << name[i] << (dist[i] == INT_MAX ? -1 : dist[i]) << " km\n";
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
        cout << "  Edges selected: " << cnt << ", total cost = " << total << " km\n";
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
        cout << "  Edges selected: " << cnt << ", total cost = " << total << " km\n";
        return total;
    }
};

int main() {
    vector<string> names = {"Central Station", "Airport", "City Hospital", "University", "Tech Park", "Old Market", "Stadium", "Lake Garden"};
    Graph g(names);
    g.addEdge(0, 1, 12);   // Central Station - Airport
    g.addEdge(0, 2, 4);   // Central Station - City Hospital
    g.addEdge(0, 5, 7);   // Central Station - Old Market
    g.addEdge(1, 4, 9);   // Airport - Tech Park
    g.addEdge(2, 3, 5);   // City Hospital - University
    g.addEdge(2, 5, 3);   // City Hospital - Old Market
    g.addEdge(3, 4, 6);   // University - Tech Park
    g.addEdge(3, 6, 8);   // University - Stadium
    g.addEdge(4, 6, 5);   // Tech Park - Stadium
    g.addEdge(5, 7, 6);   // Old Market - Lake Garden
    g.addEdge(6, 7, 4);   // Stadium - Lake Garden
    g.addEdge(1, 7, 15);   // Airport - Lake Garden
    cout << "=== Smart City Road Navigation & Connectivity System ===\n\n";
    g.show();

    cout << "\n=== Graph traversal from Central Station ===\n";
    cout << "BFS: "; g.bfs(0);
    cout << "DFS: "; g.dfs(0);

    cout << "\n=== Shortest path (Dijkstra's algorithm - Greedy) ===\n";
    g.dijkstra(0, 4);
    g.dijkstra(2, 7);
    cout << "\nShortest distance from Central Station to every location:\n";
    g.allDistances(0);

    cout << "\n=== Minimum-cost network ===\n";
    cout << "Kruskal's algorithm (edges sorted by Divide & Conquer merge sort):\n";
    int k = g.kruskal();
    cout << "Prim's algorithm (starting from Central Station):\n";
    int p = g.prim(0);
    cout << "\nBoth algorithms give the same minimum cost: " << (k == p ? "YES" : "NO") << " (" << k << " vs " << p << ")\n";
    return 0;
}
```

## 5. Output

```text
=== Smart City Road Navigation & Connectivity System ===

Adjacency list:
  Central Station   : Airport(12) City Hospital(4) Old Market(7)
  Airport           : Central Station(12) Tech Park(9) Lake Garden(15)
  City Hospital     : Central Station(4) University(5) Old Market(3)
  University        : City Hospital(5) Tech Park(6) Stadium(8)
  Tech Park         : Airport(9) University(6) Stadium(5)
  Old Market        : Central Station(7) City Hospital(3) Lake Garden(6)
  Stadium           : University(8) Tech Park(5) Lake Garden(4)
  Lake Garden       : Old Market(6) Stadium(4) Airport(15)

=== Graph traversal from Central Station ===
BFS: Central Station Airport City Hospital Old Market Tech Park Lake Garden University Stadium 
DFS: Central Station Airport Tech Park University City Hospital Old Market Lake Garden Stadium 

=== Shortest path (Dijkstra's algorithm - Greedy) ===
Shortest route Central Station to Tech Park: Central Station -> City Hospital -> University -> Tech Park
  Total cost = 15 km
Shortest route City Hospital to Lake Garden: City Hospital -> Old Market -> Lake Garden
  Total cost = 9 km

Shortest distance from Central Station to every location:
  Central Station   0 km
  Airport           12 km
  City Hospital     4 km
  University        9 km
  Tech Park         15 km
  Old Market        7 km
  Stadium           17 km
  Lake Garden       13 km

=== Minimum-cost network ===
Kruskal's algorithm (edges sorted by Divide & Conquer merge sort):
  City Hospital - Old Market (3)
  Central Station - City Hospital (4)
  Stadium - Lake Garden (4)
  City Hospital - University (5)
  Tech Park - Stadium (5)
  University - Tech Park (6)
  Airport - Tech Park (9)
  Edges selected: 7, total cost = 36 km
Prim's algorithm (starting from Central Station):
  Central Station - City Hospital (4)
  City Hospital - Old Market (3)
  City Hospital - University (5)
  University - Tech Park (6)
  Tech Park - Stadium (5)
  Stadium - Lake Garden (4)
  Tech Park - Airport (9)
  Edges selected: 7, total cost = 36 km

Both algorithms give the same minimum cost: YES (36 vs 36)
```
