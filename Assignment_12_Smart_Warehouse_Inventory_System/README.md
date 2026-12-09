# Assignment 12: Smart Warehouse Inventory System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 12
**Title:** Smart Warehouse Inventory System

## 2. Problem Statement

A warehouse needs a system to organize inventory records efficiently. Product records should be maintained using a Binary Search Tree (BST) based on Product ID. Inventory reports should be generated using Preorder, Inorder, Postorder, and Level-order traversals, while urgent restocking requests should be managed using a Binary Heap.

## 3. Theory

### BST on Product ID
Each product (ID, name, quantity) is a node. Smaller IDs go left, larger IDs go right, so lookup of any product takes O(h).

### Inventory reports
* **Inorder** - products sorted by ID (the standard report).
* **Preorder** - root first; shows the tree structure.
* **Postorder** - children before parents.
* **Level-order** - breadth first using a queue.

### Binary heap for restocking
Whenever a product's quantity is below a threshold (20 units) a restocking request is created with **urgency = threshold - quantity**. Requests go into a **max-heap**, so the product with the biggest shortage is restocked first.

| Heap operation | Time |
|---|---|
| Insert (sift-up) | O(log n) |
| Extract max (sift-down) | O(log n) |
| Peek | O(1) |

## 4. Code

Language: C++ (compile with `g++ -std=c++17 main.cpp -o main`)

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <iomanip>
using namespace std;

struct Product { int id; string name; int qty; };
struct Node { Product p; Node *l = nullptr, *r = nullptr; Node(Product x) : p(x) {} };

Node* insert(Node* n, const Product& p) {
    if (!n) return new Node(p);
    if (p.id < n->p.id) n->l = insert(n->l, p); else if (p.id > n->p.id) n->r = insert(n->r, p);
    return n;
}
Node* search(Node* n, int id) { while (n && n->p.id != id) n = id < n->p.id ? n->l : n->r; return n; }
void pre(Node* n, vector<Product>& o)  { if (n) { o.push_back(n->p); pre(n->l, o); pre(n->r, o); } }
void in(Node* n, vector<Product>& o)   { if (n) { in(n->l, o); o.push_back(n->p); in(n->r, o); } }
void post(Node* n, vector<Product>& o) { if (n) { post(n->l, o); post(n->r, o); o.push_back(n->p); } }
void level(Node* r, vector<Product>& o) {
    queue<Node*> q; if (r) q.push(r);
    while (!q.empty()) { Node* c = q.front(); q.pop(); o.push_back(c->p); if (c->l) q.push(c->l); if (c->r) q.push(c->r); }
}
void report(const string& title, const vector<Product>& v) {
    cout << "\n--- " << title << " ---\n";
    for (auto& p : v) cout << "  " << setw(5) << p.id << "  " << left << setw(14) << p.name << right << " qty " << p.qty << "\n";
}

// ----- Restocking requests with a binary max-heap (urgency = shortage) -----
struct Restock { int productId; string name; int urgency; };
class RestockHeap {
    vector<Restock> h;
public:
    void push(Restock r) {
        h.push_back(r); int i = h.size() - 1;
        while (i > 0 && h[i].urgency > h[(i-1)/2].urgency) { swap(h[i], h[(i-1)/2]); i = (i-1)/2; }
    }
    bool pop(Restock& r) {
        if (h.empty()) return false;
        r = h[0]; h[0] = h.back(); h.pop_back();
        int i = 0, n = h.size();
        while (true) {
            int l = 2*i+1, rr = 2*i+2, b = i;
            if (l < n && h[l].urgency > h[b].urgency) b = l;
            if (rr < n && h[rr].urgency > h[b].urgency) b = rr;
            if (b == i) break;
            swap(h[i], h[b]); i = b;
        }
        return true;
    }
};

int main() {
    Node* root = nullptr;
    vector<Product> items = {{500, "Cement Bag", 300}, {250, "Steel Rod", 40}, {750, "Paint Can", 15},
                             {120, "Bricks", 5000}, {300, "Pipes", 8}, {600, "Tiles", 220}, {900, "Wires", 3}};
    cout << "=== Stocking warehouse (BST on Product ID) ===\n";
    for (auto& p : items) { root = insert(root, p); cout << "Stored " << p.id << " " << p.name << "\n"; }

    vector<Product> o;
    in(root, o);    report("Inorder report (sorted by Product ID)", o);   o.clear();
    pre(root, o);   report("Preorder report", o);                          o.clear();
    post(root, o);  report("Postorder report", o);                         o.clear();
    level(root, o); report("Level-order report", o);

    cout << "\n=== Product lookup ===\n";
    for (int id : {300, 111}) { Node* n = search(root, id); cout << "ID " << id << " : " << (n ? n->p.name + ", qty " + to_string(n->p.qty) : string("not found")) << "\n"; }

    cout << "\n=== Urgent restocking requests (Binary Heap) ===\n";
    RestockHeap heap;
    const int THRESHOLD = 20;
    vector<Product> all; in(root, all);
    for (auto& p : all)
        if (p.qty < THRESHOLD) { heap.push({p.id, p.name, THRESHOLD - p.qty}); cout << "Request raised for " << p.name << " (qty " << p.qty << " < " << THRESHOLD << ")\n"; }
    cout << "\nProcessing most urgent first:\n";
    Restock r;
    while (heap.pop(r)) cout << "  Restock " << r.name << " (ID " << r.productId << "), urgency " << r.urgency << "\n";
    return 0;
}
```

## 5. Output

```text
=== Stocking warehouse (BST on Product ID) ===
Stored 500 Cement Bag
Stored 250 Steel Rod
Stored 750 Paint Can
Stored 120 Bricks
Stored 300 Pipes
Stored 600 Tiles
Stored 900 Wires

--- Inorder report (sorted by Product ID) ---
    120  Bricks         qty 5000
    250  Steel Rod      qty 40
    300  Pipes          qty 8
    500  Cement Bag     qty 300
    600  Tiles          qty 220
    750  Paint Can      qty 15
    900  Wires          qty 3

--- Preorder report ---
    500  Cement Bag     qty 300
    250  Steel Rod      qty 40
    120  Bricks         qty 5000
    300  Pipes          qty 8
    750  Paint Can      qty 15
    600  Tiles          qty 220
    900  Wires          qty 3

--- Postorder report ---
    120  Bricks         qty 5000
    300  Pipes          qty 8
    250  Steel Rod      qty 40
    600  Tiles          qty 220
    900  Wires          qty 3
    750  Paint Can      qty 15
    500  Cement Bag     qty 300

--- Level-order report ---
    500  Cement Bag     qty 300
    250  Steel Rod      qty 40
    750  Paint Can      qty 15
    120  Bricks         qty 5000
    300  Pipes          qty 8
    600  Tiles          qty 220
    900  Wires          qty 3

=== Product lookup ===
ID 300 : Pipes, qty 8
ID 111 : not found

=== Urgent restocking requests (Binary Heap) ===
Request raised for Pipes (qty 8 < 20)
Request raised for Paint Can (qty 15 < 20)
Request raised for Wires (qty 3 < 20)

Processing most urgent first:
  Restock Wires (ID 900), urgency 17
  Restock Pipes (ID 300), urgency 12
  Restock Paint Can (ID 750), urgency 5
```
